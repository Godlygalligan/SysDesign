# 8.1 The 45-Minute Google NALSD & System Design Playbook

#module-8 #nalsd #interviews #playbook #l4 #l5

> **Learning Goal**: Execute any 45-minute Google NALSD or SWE System Design interview with calm, predictable structure — hitting every L4 requirement and organically weaving in Low L5 signals without rushing or freezing.

---

## 1. The 45-Minute Timebox Blueprint

```mermaid
flowchart LR
    P1["0–7 min<br/>Phase 1: Scope, SLOs<br/>& Back-of-Envelope Math"] --> P2["7–17 min<br/>Phase 2: APIs, Data Model<br/>& Baseline Architecture"]
    P2 --> P3["17–32 min<br/>Phase 3: Bottlenecks,<br/>Scaling & Deep Dives"]
    P3 --> P4["32–42 min<br/>Phase 4: Reliability, Failure<br/>Modes, Security & Ops"]
    P4 --> P5["42–45 min<br/>Wrap-Up &<br/>Trade-Off Recap"]
```

---

## 2. Minute-by-Minute Execution Script

### Phase 1: Clarify Scope, SLOs & Quantitative Math (Minutes 0–7)
Never draw a single box before anchoring the problem!
1. **Functional Requirements (2–3 core flows only)**:
   - *"Let's make sure we align on scope. Should we focus on [Core Write] and [Core Read], and treat [Secondary Feature] as out-of-scope unless we have time?"*
2. **Non-Functional Requirements & SLOs**:
   - Read/Write ratio? Global or regional?
   - Availability SLO (99.9% vs 99.99%)?
   - Latency SLO (p99 < 100 ms)?
   - Consistency (Strong/Linearizable vs Eventual / Read-your-own-writes)?
   - Durability (RPO/RTO)?
3. **Back-of-the-Envelope Math** ([[back-of-the-envelope-math]]):
   - Compute **Average & Peak QPS** (Read & Write), **5-Year Storage**, **Ingress/Egress Bandwidth**, and **Hot Working Set RAM**.
   - **CRITICAL**: Immediately state *what your math proves!* Example: *"Peak egress is 400 Gbps, so we immediately know we need a CDN; peak writes are only 2,000/sec, so a single sharded SQL or Spanner cluster easily handles writes."*

### Phase 2: APIs, Data Model & Simplest Working Design (Minutes 7–17)
1. **Define 2–3 Crisp API Endpoints** (method, path, request/response, idempotency key if mutating).
2. **Sketch Core Schema / Storage Choice** (primary key, partition key, access patterns).
3. **Draw the Clean Baseline Architecture** (Client → Edge/LB → Stateless App Tier → Cache + Primary DB) and **walk one Write and one Read end-to-end** to verify completeness.
4. **Pause & Check-In**: *"Does this baseline capture the core flow before I look for bottlenecks and scale it to our peak numbers?"*

### Phase 3: Bottleneck Analysis & Iterative Scaling (Minutes 17–32)
This is where L4/L5 signal shines! Look at your Phase 2 diagram and attack the **tightest physical bottleneck first**:
- **Bandwidth / Global Latency bottleneck?** → Add [[cdn-and-edge-caching|CDN + Origin Shield + Anycast]].
- **Read QPS bottleneck?** → Add [[caching-architecture|Redis/Memcached]] (specify cache-aside vs write-through, TTL jitter, invalidation, hot-key L1 mitigation) + Read Replicas.
- **Write QPS / Storage ceiling?** → Partition/Shard (justify **exact shard key** + handle hot shards & secondary lookups) or choose [[nosql-and-specialized-stores|Bigtable/Spanner/Object Storage]].
- **Slow synchronous side effects or bursty writes?** → Decouple via [[async-messaging-and-queues|Kafka/PubSub + Idempotent Workers + DLQ + Outbox]].
- **Ask the interviewer**: *"I see two interesting deep dives here: (A) how we prevent hot-partition skew during viral events, or (B) how we handle multi-region write consistency. Which would you prefer I dive into first?"*

### Phase 4: SRE Hardening — Failures, Security & Observability (Minutes 32–42)
Don't wait to be asked — proactively harden your system!
1. **Failure Modes & Overload**:
   - Eliminate SPOFs (multi-AZ / multi-region, $N+2$ headroom).
   - What happens if Redis dies? What happens if a DB primary dies? What happens if a region loses fiber?
   - Protect against cascading failures: [[overload-and-cascading-failures|rate limiting, criticality load shedding, circuit breakers, timeouts + jittered retries with retry budget]].
2. **Security & Abuse**:
   - TLS 1.3 + mTLS internally, AuthN/AuthZ, DDoS/WAF at edge, KMS encryption at rest, abuse/spam/SSRF check specific to this domain!
3. **Observability & Safe Rollouts**:
   - Name the exact **SLIs/SLOs** (RED metrics at LB, USE saturation on DB/Cache), OpenTelemetry distributed tracing, burn-rate alerts, and progressive **canary rollouts**.

### Phase 5: Summary & Trade-Offs (Minutes 42–45)
- Summarize the biggest intentional trade-off you made (e.g., *"We chose eventual consistency on analytics counters to keep the redirect path p99 under 20 ms"*).
- State what you would improve next if traffic grew another 10x.

---

## 3. High-Signal Phrases That Distinguish L4 / Low L5 Candidates

| Instead of Saying (L3)... | Say This (L4 / Low L5)... |
| :--- | :--- |
| "We'll put a Redis cache here." | "Reads are 100:1 and follow a power-law distribution; 20% of daily items = 20 GB, which fits in a 3-node Redis cluster with cache-aside + TTL jitter. To guard against hot keys melting one shard, I'll add a 5s in-process L1 cache on app pods." |
| "We'll use Kafka." | "I'll decouple click analytics from the synchronous redirect path using Pub/Sub/Kafka so analytics slowdowns never impact our redirect p99 SLO, accepting eventual consistency of ~1–5s on dashboards." |
| "We'll add retries if it fails." | "We'll retry idempotent reads up to 2 times with exponential backoff and full jitter, capped by a 10% retry budget so a backend brownout doesn't trigger a retry storm." |
| "We'll make it multi-region." | "To hit 99.99% (4.3 min/month), we can't rely on manual failover. I'll run Active-Active across 3 regions at $\le 60\%$ peak utilization so losing one full region shifts load safely without shedding critical traffic." |

---

**Next**: Study the 5 Worked Case Studies starting with [[case-study-url-shortener]]!
