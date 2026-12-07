# Quick Reference: Architectural Trade-Off Matrix

#reference #tradeoffs #cheat-sheet #l4 #l5

In L4/L5 interviews, **there are no "always right" technologies — only trade-offs aligned to constraints**. Use this matrix to articulate crisp comparisons on the fly.

---

## 1. Networking, APIs & Edge

| Decision | Option A | Option B | How to Decide |
| :--- | :--- | :--- | :--- |
| **Global Routing** | **GeoDNS / GSLB**: Granular weighted/load steering; slow failover (DNS TTLs). | **Anycast BGP**: Instant failover, DDoS absorption, nearest PoP; blind to server CPU load. | Use **Anycast Edge** to terminate TCP/TLS close to users + **L7 software routing** behind it ([[dns-and-global-routing]]). |
| **Load Balancing** | **L4 (Maglev/NLB)**: Ultra-high PPS, no TLS decrypt, supports DSR; can't inspect HTTP or split gRPC streams. | **L7 (Envoy/GFE/ALB)**: Path routing, gRPC balancing, retries, WAF, rate limits; higher CPU cost. | Use **ECMP → L4 → L7** funnel externally; **L7 client/mesh** internally for gRPC ([[load-balancing-deep-dive]]). |
| **API Protocol** | **REST (HTTP/JSON)**: Public, browser-friendly, CDN-cacheable; verbose & weakly typed. | **gRPC (HTTP/2 + Protobuf)**: Fast binary, strict schemas, streaming, deadlines; poor native browser support. | **REST/GraphQL** externally to browsers/3rd parties; **gRPC** internally between microservices ([[web-architecture-patterns]]). |
| **Real-Time Push** | **SSE**: Unidirectional (server → client), plain HTTP/2, auto-reconnect, proxy-friendly. | **WebSockets**: Full-duplex bidirectional, low framing overhead; stateful scaling complexity. | Pick **SSE** for notifications/feeds/LLM streams; **WebSockets** for chat/collaborative editing/games. |

---

## 2. Caching, Messaging & Compute

| Decision | Option A | Option B | How to Decide |
| :--- | :--- | :--- | :--- |
| **Cache Engine** | **Memcached**: Multi-threaded simplicity, raw KV bytes, no persistence. | **Redis / Valkey**: Rich types (Sorted Sets, Hashes), atomic Lua scripts, replication; single-threaded command loop. | Pick **Redis** for rate limiters, leaderboards, sessions, locks; **Memcached** for huge simple read-only caches ([[caching-architecture]]). |
| **Cache Write Pattern** | **Cache-Aside**: Simple, resilient to cache death, caches only read keys; brief staleness window. | **Write-Through / Write-Behind**: Always warm (WT) or ultra-fast writes (WB); WT slows writes, WB risks data loss. | Default to **Cache-Aside + Delete on Write + TTL Jitter**; Write-Behind *only* for loss-tolerant counters. |
| **Async Broker** | **Task Queue (SQS/Cloud Tasks)**: Per-message ACK, competing workers, deletes on completion. | **Event Log (Kafka/PubSub)**: Partitioned immutable log, multi-consumer fan-out, time-travel replay. | Pick **Task Queue** for independent background jobs (send email); **Event Log** for multi-consumer streams & replayability ([[async-messaging-and-queues]]). |
| **Feed Fan-Out** | **Fan-Out-on-Write (Push)**: $O(1)$ ultra-fast reads; melts on celebrities. | **Fan-Out-on-Read (Pull)**: $O(1)$ writes; slow scatter-gather reads. | Use **Hybrid**: Push for normal accounts, Pull-and-Merge for celebrities ([[case-study-realtime-feed]]). |

---

## 3. Storage & Distributed Systems

| Decision | Option A | Option B | How to Decide |
| :--- | :--- | :--- | :--- |
| **Storage Engine** | **B+Tree (Postgres/MySQL)**: Predictable fast reads & range queries; slower random writes. | **LSM-Tree (Bigtable/Cassandra)**: Massive sequential write throughput; compaction tail spikes & multi-level reads. | Pick **B+Tree** for OLTP relational workloads; **LSM-Tree** for write-heavy logs, telemetry, chat history ([[nosql-and-specialized-stores]]). |
| **Database Scaling** | **Single Regional SQL + Replicas**: Simple ACID, low write latency, cheap; single primary write ceiling. | **Spanner / Sharded SQL / NoSQL**: Global scale & multi-region HA; higher write latency or lost cross-shard joins. | Climb the **SQL Scaling Ladder** first; adopt **Spanner/Sharding** only when math proves single-primary ceiling or global strong consistency is needed ([[relational-databases-at-scale]]). |
| **Consistency** | **Strong / Linearizable (CP)**: Zero stale reads/double-spends; higher latency & unavailable on minority partition. | **Eventual / Causal (AP)**: Ultra-low latency & high availability; requires conflict handling / stale UX tolerance. | **Strong** for money, inventory, auth/locks; **Eventual** for likes, view counts, feeds, analytics ([[distributed-systems-primitives]]). |
| **Distributed Tx** | **2PC**: Strong atomicity; locks resources, blocks on coordinator crash. | **Saga Pattern**: Non-blocking, high availability; lacks isolation & requires idempotent compensations. | **2PC** inside a DB engine; **Sagas + Outbox** across independent microservices. |

---

## 4. Reliability, Security & Observability

| Decision | Option A | Option B | How to Decide |
| :--- | :--- | :--- | :--- |
| **Multi-Region DR** | **Active-Passive**: Simpler writes, cheaper; slower RTO & risky untested failover. | **Active-Active**: Sub-second RTO, low global latency; hard write consistency & requires $\le 50\text{–}60\%$ steady load per region. | Use **Active-Passive** for 99.9%; **Active-Active** for 99.99%+ or strict global latency SLOs ([[multi-region-and-disaster-recovery]]). |
| **Auth Tokens** | **Opaque Cookie + Redis Session**: Instant logout/revocation, tiny cookie; extra ~0.5 ms lookup. | **Stateless JWT**: Zero DB lookup; cannot easily revoke before expiry! | Combine **Short-Lived JWT (5–15m)** + **Revocable Stateful Refresh Token** in `HttpOnly` cookies ([[authn-authz-and-identity]]). |
| **Rate Limiter Failure** | **Fail-Open (+ Local Fallback)**: Never breaks core app if Redis dies; briefly looser global cap. | **Fail-Closed**: Strict protection; Redis outage blocks legitimate users. | **Local-Fallback Fail-Open** for normal APIs; **Fail-Closed** for login brute-force / costly SMS/billing endpoints ([[case-study-distributed-rate-limiter]]). |
| **Trace Sampling** | **Head-Based**: Zero collector memory, trivial; drops 99% of rare errors! | **Tail-Based**: Keeps 100% of errors & slow p99 traces; requires stateful collector routing by `trace_id`. | Start Head-Based at small scale; adopt **Tail-Based** for high-QPS microservices ([[debugging-production-systems]]). |

---

**See Also**: [[numbers-cheat-sheet]] | [[glossary]] | [[nalsd-framework-playbook]]
