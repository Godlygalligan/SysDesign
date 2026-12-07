# 8.7 Interview Practice Bank & L4 / Low L5 Grading Rubric

#module-8 #interviews #practice #rubric #l4 #l5

> **How to Use This Bank**: Pick 1 prompt per mock session. Set a strict **45-minute timer**. Use the Foam `NALSD Case Study Worksheet` template (or Excalidraw), narrate every calculation and trade-off out loud, then grade yourself honestly using the rubric at the bottom and log your gaps with the `Mock Interview Retro` template.

---

## 1. Twenty Curated Google L4 / Low L5 Practice Prompts

### Category A: Core Web & Global Scale (Foundational L4)
1. **Pastebin / Code Snippet Sharing Service**
   - *Key Hints*: Read-heavy + CDN, immutable object storage (GCS/S3) vs metadata DB, custom expiration TTL cleanup, abuse/DMCA takedown & secret scanning.
2. **Global Ticket Booking System (Concert / Airline Seats)**
   - *Key Hints*: Extreme spiky flash traffic (virtual waiting room / queue!), **strong consistency** on seat locks (optimistic concurrency / distributed lease with 10-min TTL expiration!), idempotent payment checkout.
3. **E-Commerce Flash Sale & Inventory Checkout**
   - *Key Hints*: Read-heavy browsing (CDN/Redis) vs strongly consistent inventory decrement (`UPDATE ... WHERE stock >= 1` or Redis atomic reservation + async order Saga), overload protection via criticality shedding.
4. **Autocomplete / Typeahead Search Bar**
   - *Key Hints*: Ultra-low latency (<50 ms p99), prefix Trie cached in memory / CDN edge, async log aggregation pipeline to update top-K frequencies, debouncing on client, offensive-term blocklist.
5. **Web Crawler (Googlebot Scale)**
   - *Key Hints*: Politeness (per-domain rate limiting & `robots.txt` cache), URL frontier priority queues, DNS caching bottleneck, Bloom Filter / SimHash content deduplication, spider-trap protection.

### Category B: Google SRE NALSD Classics (Infrastructure & Resource Math)
6. **Distributed Cron / Scheduled Job Execution Service (Millions of Jobs)**
   - *Key Hints*: Time-bucketed DB partitioning, leader election / lease claiming with **fencing tokens**, at-least-once execution + idempotency keys, handling clock skew & thundering herds at `00:00:00 UTC`!
7. **Global Software Package / Container Image Distribution (e.g., Docker Registry / Chrome Updates)**
   - *Key Hints*: Huge egress math (Tbps!), Push vs Pull CDN, content-addressed immutable layers (SHA-256 deduplication), regional P2P/mirror caches inside datacenters, cryptographic signature verification (supply chain security).
8. **Distributed Key-Value Store (Mini-Dynamo / Mini-Bigtable)**
   - *Key Hints*: Consistent hashing + virtual nodes, LSM-Tree + WAL, quorum replication ($R+W>N$), hinted handoff, read repair, Merkle-tree anti-entropy, failure detection (gossip).
9. **Multi-Tenant Cloud Log Ingestion & Search Platform**
   - *Key Hints*: Massive write throughput (GB/s), Kafka shock-absorber, hot-tier (Elasticsearch inverted index for 7 days) vs cold-tier (compressed Parquet on GCS for 1 year), tenant quota/rate limits, PII scrubbing.
10. **Global DNS Resolution Service (e.g., Google Public DNS `8.8.8.8` or Cloud DNS)**
    - *Key Hints*: Anycast BGP global PoPs, UDP vs TCP/DoH/DoT, multi-level RAM caching with negative caching, TTL propagation, DNS amplification DDoS defense (Response Rate Limiting).

### Category C: Real-Time, Messaging & Collaboration (Strong L4 / Low L5)
11. **1-on-1 & Group Chat Application (WhatsApp / Slack)**
    - *Key Hints*: Stateful WebSocket gateway fleet + session directory, message ordering per conversation (sequence IDs), offline push notifications (APNs/FCM), wide-column storage (`channel_id#msg_id`), end-to-end encryption & large-group fan-out limits.
12. **Collaborative Document Editor (Google Docs — Architecture Focus)**
    - *Key Hints*: WebSocket session affinity (routing all editors of `doc_42` to the same stateful collaboration server via consistent hashing!), Operational Transformation (OT) or CRDTs, periodic snapshots to object storage + operation log, Google Zanzibar ReBAC permissions.
13. **Live Video Streaming Platform (Twitch / YouTube Live)**
    - *Key Hints*: RTMP/WebRTC ingest → edge transcode into multi-bitrate HLS/DASH segments (2s chunks) → Origin Shield + Global CDN fan-out for 1M+ concurrent viewers, separate decoupled chat pipeline.
14. **Real-Time Ride-Sharing Dispatch & Location Tracking (Uber / Lyft)**
    - *Key Hints*: High-frequency GPS write ingestion (millions of drivers every 4s), geospatial indexing (**Geohash / S2 / H3** in RAM/Redis), matching service atomicity (no double-dispatching 1 driver!), dynamic surge isolation.
15. **Webhook Delivery Platform (Stripe / GitHub Webhooks)**
    - *Key Hints*: Async Kafka/queue fan-out, per-customer isolation (bulkhead queues so 1 slow customer endpoint doesn't stall everyone!), exponential backoff + jitter + DLQ + circuit breaker per target URL, **SSRF prevention**, HMAC payload signing!

### Category D: Data, Payments & Security Systems (Low L5 Stretch)
16. **Payment Ledger & Digital Wallet System**
    - *Key Hints*: **Double-entry immutable ledger** (never `UPDATE balance` without an append-only ledger entry!), strict serializability (Spanner/Postgres), idempotency keys everywhere, external PSP reconciliation batch job, audit logging & PCI encryption.
17. **Global Feature Flag & Dynamic Configuration Service**
    - *Key Hints*: Read-heavy ultra-high availability (if flag service dies, **apps must still boot and serve using local cached defaults!**), progressive regional rollouts, CDN/streaming push (SSE/gRPC), instant kill-switch propagation (<5s), schema validation to prevent global outages!
18. **Distributed File Sync & Storage (Google Drive / Dropbox)**
    - *Key Hints*: Chunking large files (4 MB blocks) + content hashing (deduplication + delta sync!), metadata DB vs blob storage, conflict resolution (branching versions), long-poll/SSE change notifications.
19. **Ad Click Attribution & Fraud Detection Pipeline**
    - *Key Hints*: Exact-once-like deduplication (sliding window by `impression_id`), real-time stream aggregation (Flink) + late-arriving event watermarks, Lambda/Kappa reconciliation batch accuracy for billing, click-farm bot detection.
20. **API Gateway & Zero-Trust Service Mesh Control Plane**
    - *Key Hints*: Separating **Control Plane** (config/cert issuance) from **Data Plane** (Envoy proxies keep running seamlessly even if Control Plane goes down for 1 hour!), xDS incremental config push, short-lived mTLS SPIFFE cert rotation, blast-radius canary config pushes.

---

## 2. Self-Grading L4 / Low L5 Interview Rubric

Score yourself **1–4** on each row after every mock:
- **1 (Below Bar / L3)**: Missed major piece or needed constant interviewer rescue.
- **2 (Borderline L4)**: Covered basics, but hand-waved math, trade-offs, or failure modes.
- **3 (Solid L4 — Hire)**: Clear, quantitative, complete end-to-end design with solid reliability, security, and observability.
- **4 (Low L5 — Strong Hire)**: Led the conversation effortlessly, predicted subtle failure modes (cascading failures, hot shards, replication lag, blast radius), and explicitly weighed competing trade-offs.

| # | Dimension | What Earns a 3 (Solid L4) | What Earns a 4 (Low L5) |
| :-: | :--- | :--- | :--- |
| **1** | **Scoping & SLOs** | Clarified core features, read/write ratio, latency, availability, consistency. | Proactively scoped out non-goals, translated SLOs into error budgets/architecture constraints (e.g., 4 nines → automated failover). |
| **2** | **Quantitative Math** | Computed QPS, storage, bandwidth, and RAM within an order of magnitude. | Actively **used** the numbers to identify exact hardware bottlenecks (NIC, IOPS, RAM, fan-out) and justify every box added. |
| **3** | **Core Architecture & Data** | Clean APIs, stateless compute, appropriate DB + cache + queue, traced read & write paths. | Crisp schema/partition keys, addressed hot keys, cache invalidation, replication lag, and consistency nuances cleanly. |
| **4** | **Scaling & Performance** | Added CDN, caching, replicas, sharding, or async queues logically. | Addressed tail latency (p99), request coalescing, connection pooling, and cost/storage tiering. |
| **5** | **SRE Reliability & Failures** | Eliminated SPOFs, added multi-AZ/region, timeouts, jittered retries, rate limits. | Explicitly defended against **cascading failures** (load shedding, bulkheads, retry budgets), defined RPO/RTO, and addressed safe rollouts/cells. |
| **6** | **Security & Observability** | Covered TLS, AuthN/AuthZ, basic abuse protection, RED metrics, and alerting. | Integrated Zero Trust/mTLS, domain-specific threats (SSRF/IDOR/PII/crypto-shredding), burn-rate alerts, and distributed tracing without high-cardinality bugs. |
| **7** | **Communication & Trade-offs** | Structured pacing; responded well to hints. | Owned the whiteboard, stated 2+ options with explicit pros/cons before choosing, invited interviewer input at natural checkpoints. |

> **Readiness Threshold**: You are interview-ready for Google L4 when you consistently score **$\ge 3$ on all 7 dimensions** across 3 consecutive unseen prompts — and ready for **Low L5** when at least 3–4 dimensions hit **4** with zero 2s!

---

## 3. Pre-Interview Night-Before Checklist (15-Minute Review)

- [ ] Glance through [[numbers-cheat-sheet]] (latency, nines, NIC Gbps, $1\text{ day} \approx 10^5\text{ s}$).
- [ ] Glance through [[tradeoff-matrix]] (SQL vs NoSQL, L4 vs L7, Push vs Pull, Queue vs Log, Session vs JWT).
- [ ] Remind yourself of the **4-Phase Timebox** from [[nalsd-framework-playbook]] (`0–7`, `7–17`, `17–32`, `32–42`, `42–45`).
- [ ] Remember the Golden NALSD Habit: **Start simple → calculate physical limits → break it → scale it → harden it!**

---

**Quick Reference**: [[numbers-cheat-sheet]] | [[tradeoff-matrix]] | [[glossary]] | **Home**: [[README]]
