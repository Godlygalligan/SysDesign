# 8.2 Case Study 1: Global URL Shortener & Click Analytics

#module-8 #case-study #nalsd #web-scale

> **Difficulty**: Foundational L4 (with Low L5 deep dives on ID generation, hot-link caching, abuse security, and async click counting).
> **Try It Solo First**: Use the Foam `NALSD Case Study Worksheet` template for 45 minutes *before* reading below!

---

## Phase 1: Requirements, SLOs & Estimation Math

### Functional Scope
1. **Shorten URL**: `POST /v1/urls` → takes `long_url`, optional `custom_alias` & `expires_at`, returns `short_url` (e.g., `https://sho.rt/aB3x9K1`).
2. **Redirect**: `GET /{short_code}` → HTTP redirect to `long_url`.
3. **Click Analytics (Async)**: Show total clicks per short link (eventual consistency OK, ~1 min freshness).
4. *Out of Scope*: User billing, A/B link routing.

### Non-Functional SLOs
- **Availability**: Redirects = **99.99%** (4.3 min/mo — broken links break the internet!); Creation = **99.9%**.
- **Latency**: Redirect p99 **< 30 ms** globally; Creation p99 **< 200 ms**.
- **Read/Write Ratio**: Heavily read-dominated (**100:1**).
- **Security**: Must block phishing/malware URLs and prevent open-redirect / enumeration abuse.

### Back-of-the-Envelope Math
- **Writes**: 100M new URLs/day $\approx \frac{10^8}{10^5} = \mathbf{1{,}000\text{ writes/sec}}$ avg ($\mathbf{3{,}000\text{–}5{,}000\text{ writes/sec}}$ peak).
- **Reads**: 100:1 ratio $\rightarrow \mathbf{100{,}000\text{ reads/sec}}$ avg ($\mathbf{300{,}000\text{–}500{,}000\text{ reads/sec}}$ peak!).
- **Storage (5 years)**:
  - $100\text{M/day} \times 365 \times 5 \approx \mathbf{180\text{ billion URLs}}$.
  - ~500 Bytes per record (`short_code`, `long_url`, `created_at`, `expires_at`, `user_id`) → $180 \times 10^9 \times 500\text{ B} = \mathbf{90\text{ TB}}$ raw ($\sim 270\text{ TB}$ with 3x replication).
- **Key Space Size**: Base62 (`a-z, A-Z, 0-9`) with **7 characters** = $62^7 \approx \mathbf{3.5\text{ trillion}}$ unique codes (covers 180B URLs with ~20x headroom!).
- **Cache Footprint**: 20% of daily active links (~20M hot links × 500 B) = **~10 GB RAM** — easily fits in a tiny Redis cluster + Edge CDN!

---

## Phase 2: APIs, HTTP Redirect Choice & High-Level Architecture

### Critical HTTP Detail: `301` vs. `302` Redirect!
- **`301 Moved Permanently`**: Browsers cache the redirect locally *forever*. Slashes server QPS, **but bypasses your server so click analytics stop counting** and you can't revoke a malicious link!
- **`302 Found` (or `307`)**: Browser asks your server/edge every time (or honors short `Cache-Control: max-age=60`). Allows accurate click analytics and instant link takedown.
- **L5 Choice**: Use **`302 Found`** with short Edge CDN caching (or Edge Worker beacon) for links with analytics enabled!

### Architecture Diagram

```mermaid
flowchart LR
    User["Global Users"] --> Edge["Anycast Edge / CDN + WAF<br/>(L1 Edge Cache + Rate Limit)"]
    Edge -->|"GET /code (Cache Miss)"| ReadAPI["Stateless Redirect Service<br/>(In-Process L1 Cache)"]
    Edge -->|"POST /v1/urls"| WriteAPI["Stateless Shortener Service"]

    WriteAPI --> KGS["ID / Range Allocator<br/>(Snowflake / Token Range)"]
    WriteAPI --> Safe["Safe Browsing Check<br/>(Phishing/Malware Filter)"]
    WriteAPI --> DB[("Distributed KV / Spanner<br/>Sharded by short_code")]

    ReadAPI --> Redis[("Regional Redis Cache<br/>(Cache-Aside + Bloom Filter)")]
    ReadAPI -->|"Miss"| DB
    ReadAPI -.->|"Async Fire-and-Forget"| Kafka[["Kafka / PubSub<br/>click_events"]]
    Kafka --> Flink["Stream Aggregator<br/>(1-min Tumbling Window)"]
    Flink --> AnalyticsDB[("ClickHouse / Bigtable<br/>Click Counts")]
```

---

## Phase 3: Deep Dives & Scaling Bottlenecks

### Deep Dive 1: Collision-Free Short Code Generation (No Central Lock!)
- **Bad Approach**: Auto-incrementing SQL primary key `1, 2, 3...` → single DB bottleneck AND **security flaw** (attackers enumerate every private link by requesting `/a`, `/b`, `/c`!).
- **Bad Approach**: `MD5(long_url)[:7]` → collisions require DB check-and-retry loops under high write concurrency, and two users shortening the same URL collide on separate analytics!
- **L4/L5 Approach — Pre-Allocated Counter Ranges + Bijective Permutation (or Feistel Cipher)**:
  1. A tiny ZooKeeper/etcd/Spanner **Range Allocator** hands each `WriteAPI` pod a block of **1,000,000 sequential 42-bit integers** (e.g., Pod 1 owns `[1M..2M)`, Pod 2 owns `[2M..3M)`).
  2. Each pod increments locally in RAM (**zero network calls, 0% collision rate, millions of IDs/sec!**).
  3. Pass the integer through a fast reversible **Feistel permutation / XOR-shuffle** (secret key) before Base62 encoding → output looks completely random and **unpredictable** (prevents enumeration) while staying **mathematically 100% collision-free**!

### Deep Dive 2: Scaling 500,000 Peak Redirects/sec & Surviving Viral Links
1. **Three-Tier Caching**:
   - **Edge CDN / Edge KV** absorbs 70–85% of global redirects in ~10–15 ms (with Edge logging streaming clicks asynchronously to Kafka!).
   - **In-Process L1 Cache** (e.g., 100 MB LRU with 30s TTL) inside `RedirectService` absorbs celebrity viral links so a single hot key **never** melts one Redis shard!
   - **Regional Redis Cluster** (with TTL jitter + **Negative Caching / Bloom Filter** for 404 random-code scraping attacks!).
2. **Database Choice**:
   - Access pattern is pure key-value (`short_code → record`, 90 TB, global multi-region reads).
   - **Choice**: **DynamoDB Global Tables**, **Cloud Spanner**, or **Cassandra/Bigtable** partitioned by `short_code` (which is already uniformly random!).

### Deep Dive 3: High-Throughput Click Analytics Without Slowing Redirects
- Never `UPDATE urls SET clicks = clicks + 1` on the primary DB on every redirect — 500k writes/sec to one viral row would lock and crash the DB!
- Instead, `RedirectService` buffers click events in memory (batch every 100 ms or 500 events) and publishes asynchronously to **Kafka/PubSub** (`click_events`).
- A stream processor (**Flink / Dataflow**) aggregates counts in 1-minute windows (`(short_code, minute_bucket) → count`) and writes compacted deltas to ClickHouse/Bigtable!

---

## Phase 4: SRE Hardening, Security & Observability

### Failure Modes & Mitigations
- **Redis Cluster Dies**: Redirect pods still serve hot links via L1 in-process cache; DB has strict **concurrency limits / load shedding**; Edge CDN continues serving cached redirects (`stale-if-error`).
- **Kafka Down**: Drop or spool analytics events to local ring buffer — **NEVER block or fail a `302` redirect because analytics is down!** (Graceful degradation!)
- **Expired Links Cleanup**: Enforce `if now > expires_at: return 404` on read (lazy expiration) + background TTL compaction in KV store.

### Security & Abuse (Essential for URL Shorteners!)
- **Malware / Phishing**: Check `long_url` against Google Safe Browsing API synchronously at creation AND re-scan periodically asynchronously; support instant kill-switch purge (`status = BLOCKED` propagated to Edge/Redis within seconds).
- **Creation Spam**: Rate limit `POST /v1/urls` strictly per IP/API key (e.g., 10/min anonymous, higher authenticated).
- **SSRF / Open Redirect Loop**: Reject `javascript:`, `data:`, private IPs (`127.0.0.1`, `169.254.169.254`), and recursive redirects pointing back to `sho.rt`.

### Observability
- **SLIs**: Redirect availability (non-5xx at Edge LB, target 99.99%), Redirect p99 latency (<30 ms), Creation availability (99.9%), Analytics freshness (<5 min lag).
- **Top Alerts**: Multi-window burn-rate alert on Redirect 5xx/latency, Redis hit-rate drop below 90%, Kafka consumer lag > 5 min.

---

**Next**: [[case-study-distributed-rate-limiter]] | **Playbook**: [[nalsd-framework-playbook]]
