# System Architecture & Design for Apprentice SREs (Google L4 / Low L5)

#index #toc #course

> **Target Learner**: Software-literate Apprentice SRE at Google who can write code and debug programs, but has not yet designed, scaled, secured, or operated production web applications.
> **Target Competency**: Confident **Google L4** (and **Low L5** stretch) performance in real-world architecture reviews, production reliability work, and **Google NALSD (Non-Abstract Large System Design)** / SWE-SRE System Design interviews.

---

## Quick Start

1. Read [[setup-and-tooling]] to configure **VS Code + Foam + Mermaid** so every `[[wikilink]]` and diagram renders interactively.
2. Review [[learning-roadmap]] to understand how modules depend on each other and what differentiates **L3 vs L4 vs L5** design signals.
3. Pick your pace in [[recommended-schedule]] (**12-Week Core Track** or **6-Week Interview Sprint**).
4. Start with Module 0: [[nalsd-and-google-interviews]] and [[back-of-the-envelope-math]].

---

## Course Architecture Overview

```mermaid
flowchart TD
    M0["Module 0: Foundations & Math"] --> M1["Module 1: Web App Anatomy"]
    M1 --> M2["Module 2: Networking & Edge"]
    M1 --> M3["Module 3: Scaling & Speed"]
    M1 --> M4["Module 4: Data & Distributed State"]
    M2 --> M5["Module 5: Reliability & SRE"]
    M3 --> M5
    M4 --> M5
    M2 --> M6["Module 6: Security & Privacy"]
    M4 --> M6
    M5 --> M7["Module 7: Observability"]
    M5 --> M8["Module 8: NALSD & Case Studies"]
    M6 --> M8
    M7 --> M8
```

---

## Master Table of Contents

### Course Guides & Planning
| Document | Foam Link | Purpose |
| :--- | :--- | :--- |
| **Table of Contents** | [[README]] | Course hub and navigation |
| **Recommended Schedule** | [[recommended-schedule]] | 12-week steady track & 6-week interview sprint |
| **Learning Roadmap** | [[learning-roadmap]] | Visual prerequisite map & L3→L4→L5 competency gates |
| **Setup & Tooling** | [[setup-and-tooling]] | Foam, Mermaid, whiteboarding, and hands-on lab tips |

---

### Module 0: Foundations, Interview Calibration & Quantitative Math
*Goal: Understand how Google evaluates system design and acquire the back-of-the-envelope math needed to reason quantitatively instead of hand-waving.*

- **0.1** [[nalsd-and-google-interviews]] — [nalsd-and-google-interviews.md](modules/00-foundations/nalsd-and-google-interviews.md)
  - What NALSD is, how Google SRE vs SWE interviews differ, L3/L4/L5 rubrics, and common apprentice pitfalls.
- **0.2** [[back-of-the-envelope-math]] — [back-of-the-envelope-math.md](modules/00-foundations/back-of-the-envelope-math.md)
  - Latency numbers every engineer must know, powers-of-two estimation, QPS/storage/bandwidth sizing, Little's Law, Amdahl's Law, and Universal Scalability Law.

---

### Module 1: Anatomy of a Web Application
*Goal: Bridge the gap from writing local code to understanding every hop a web request takes through browsers, networks, proxies, app servers, and databases.*

- **1.1** [[request-lifecycle]] — [request-lifecycle.md](modules/01-web-app-anatomy/request-lifecycle.md)
  - Full request walk from URL bar to pixels: DNS, TCP 3-way handshake, TLS 1.3, HTTP/1.1 vs HTTP/2 vs HTTP/3 (QUIC), reverse proxies, WSGI/JVM/Go app servers, and database queries.
- **1.2** [[web-architecture-patterns]] — [web-architecture-patterns.md](modules/01-web-app-anatomy/web-architecture-patterns.md)
  - Monolith vs Modular Monolith vs Microservices, N-tier apps, API Gateways, BFF, and choosing REST vs gRPC vs GraphQL vs WebSockets/SSE.
- **1.3** [[stateless-vs-stateful]] — [stateless-vs-stateful.md](modules/01-web-app-anatomy/stateless-vs-stateful.md)
  - Why stateless app tiers unlock horizontal scaling, session management (cookies, Redis stores, JWTs), sticky sessions (and why they hurt), and externalizing state.

---

### Module 2: Networking, Global Traffic Management & Edge Architecture
*Goal: Route global traffic safely and quickly to the nearest healthy serving cluster.*

- **2.1** [[dns-and-global-routing]] — [dns-and-global-routing.md](modules/02-networking-and-edge/dns-and-global-routing.md)
  - Recursive vs authoritative DNS, GeoDNS, Latency-based routing, Anycast BGP, TTL trade-offs, and DNS failover traps.
- **2.2** [[load-balancing-deep-dive]] — [load-balancing-deep-dive.md](modules/02-networking-and-edge/load-balancing-deep-dive.md)
  - L4 (TCP/UDP, ECMP, Maglev, DSR) vs L7 (HTTP/gRPC, Envoy/GFE), load balancing algorithms, consistent hashing, active/passive health checks, and graceful connection draining.
- **2.3** [[cdn-and-edge-caching]] — [cdn-and-edge-caching.md](modules/02-networking-and-edge/cdn-and-edge-caching.md)
  - Pull vs push CDNs, Edge PoPs, Origin Shielding, `Cache-Control` / `ETag` / `Vary`, cache invalidation patterns, and serving dynamic content at the edge.

---

### Module 3: Scaling Compute & Making Systems Fast
*Goal: Handle 10x–1000x load spikes while keeping p99 latency tight.*

- **3.1** [[compute-and-autoscaling]] — [compute-and-autoscaling.md](modules/03-scaling-and-performance/compute-and-autoscaling.md)
  - Vertical vs horizontal scaling, containers/Kubernetes/Borg intuition, reactive vs predictive autoscaling, HPA/VPA, warm pools, and cold-start mitigation.
- **3.2** [[caching-architecture]] — [caching-architecture.md](modules/03-scaling-and-performance/caching-architecture.md)
  - Multi-layer caching, cache-aside / read-through / write-through / write-behind, LRU/LFU eviction, Redis vs Memcached, hot keys, cache stampede (thundering herd), penetration, and avalanche.
- **3.3** [[async-messaging-and-queues]] — [async-messaging-and-queues.md](modules/03-scaling-and-performance/async-messaging-and-queues.md)
  - Decoupling with task queues vs append-only logs (Kafka / Cloud Pub/Sub), consumer groups, partitioning, backpressure, dead-letter queues, idempotency, and the transactional outbox pattern.
- **3.4** [[latency-and-tail-engineering]] — [latency-and-tail-engineering.md](modules/03-scaling-and-performance/latency-and-tail-engineering.md)
  - Why p99 dominates distributed fan-out ("The Tail at Scale"), hedged requests, tied requests, timeouts, retries with exponential backoff + jitter, connection pooling, compression, and serialization (JSON vs Protobuf).

---

### Module 4: Data Storage & Distributed State at Scale
*Goal: Choose the right database, scale it beyond one machine, and reason clearly about consistency, replication, and partitioning.*

- **4.1** [[relational-databases-at-scale]] — [relational-databases-at-scale.md](modules/04-data-and-distributed-state/relational-databases-at-scale.md)
  - ACID, isolation levels & MVCC, B+Trees & indexing, connection pooling (PgBouncer), read replicas & replication lag, vertical partitioning, horizontal sharding, resharding, and NewSQL/Spanner concepts.
- **4.2** [[nosql-and-specialized-stores]] — [nosql-and-specialized-stores.md](modules/04-data-and-distributed-state/nosql-and-specialized-stores.md)
  - LSM-Trees vs B+Trees, Key-Value, Wide-Column (Bigtable/Cassandra), Document, Inverted Index (Search), Object/Blob Storage (GCS/S3), and Time-Series DBs.
- **4.3** [[distributed-systems-primitives]] — [distributed-systems-primitives.md](modules/04-data-and-distributed-state/distributed-systems-primitives.md)
  - CAP & PACELC, Consensus (Paxos/Raft intuition), Leader Election, Split-Brain & Fencing Tokens, Clocks & TrueTime intuition, Quorums ($R + W > N$), Consistent Hashing with Virtual Nodes, 2PC vs Sagas.

---

### Module 5: Reliability, Resilience & SRE Engineering
*Goal: Engineer systems that survive hardware failure, traffic surges, bad rollouts, and regional outages without waking up the on-call engineer every night.*

- **5.1** [[slis-slos-and-error-budgets]] — [slis-slos-and-error-budgets.md](modules/05-reliability-and-sre/slis-slos-and-error-budgets.md)
  - Designing user-centric SLIs, realistic SLOs, composite availability math (series vs parallel), error budget policies, and multi-window burn-rate alerting.
- **5.2** [[overload-and-cascading-failures]] — [overload-and-cascading-failures.md](modules/05-reliability-and-sre/overload-and-cascading-failures.md)
  - How systems enter death spirals, rate limiting algorithms (Token Bucket, Leaky Bucket, Sliding Window), criticality-based load shedding, adaptive concurrency limits, circuit breakers, bulkheads, and retry budgets.
- **5.3** [[multi-region-and-disaster-recovery]] — [multi-region-and-disaster-recovery.md](modules/05-reliability-and-sre/multi-region-and-disaster-recovery.md)
  - Active-Passive vs Active-Active, RPO & RTO, Cell-based architecture, Shuffle Sharding, graceful degradation, N+2 capacity planning, and Chaos Engineering / DiRT.
- **5.4** [[safe-rollouts-and-operations]] — [safe-rollouts-and-operations.md](modules/05-reliability-and-sre/safe-rollouts-and-operations.md)
  - Rolling, Canary, Blue-Green, Feature Flags, Dark Launches, expand-and-contract database migrations, config safety, and operational readiness reviews (PRR).

---

### Module 6: Security & Privacy by Design
*Goal: Build defense-in-depth into every layer of a web system — transport, network, identity, application, and stored data.*

- **6.1** [[network-and-transport-security]] — [network-and-transport-security.md](modules/06-security-and-privacy/network-and-transport-security.md)
  - TLS 1.3 handshake & certificate rotation, mTLS, Zero Trust (BeyondCorp & BeyondProd), VPC isolation, WAF, and multi-layer DDoS mitigation (L3/L4 SYN/UDP floods vs L7 HTTP floods).
- **6.2** [[authn-authz-and-identity]] — [authn-authz-and-identity.md](modules/06-security-and-privacy/authn-authz-and-identity.md)
  - Cookies/Sessions vs JWTs (and revocation traps), OAuth 2.0 & OIDC flows, RBAC vs ABAC vs ReBAC (Zanzibar intuition), API keys, and workload identity (SPIFFE/ALTS).
- **6.3** [[app-security-and-data-protection]] — [app-security-and-data-protection.md](modules/06-security-and-privacy/app-security-and-data-protection.md)
  - Architectural view of OWASP Top 10 (SQLi, XSS, CSRF, SSRF, IDOR), encryption at rest vs in transit, KMS & Envelope Encryption, Secrets Management, Audit Logging, and Data Residency / GDPR deletion.

---

### Module 7: Observability & Production Debugging
*Goal: Make systems explain themselves when latency spikes or errors surge at 3 AM.*

- **7.1** [[observability-pillars]] — [observability-pillars.md](modules/07-observability/observability-pillars.md)
  - Metrics (RED & USE methods, histograms vs gauges), structured logging, distributed tracing (OpenTelemetry, context propagation, W3C Trace Context), and continuous profiling.
- **7.2** [[debugging-production-systems]] — [debugging-production-systems.md](modules/07-observability/debugging-production-systems.md)
  - High-cardinality explosions, tail-based vs head-based trace sampling, symptom-based alerting, actionable runbooks, and systematic latency/saturation triage.

---

### Module 8: Google NALSD & System Design Interview Mastery
*Goal: Synthesize every module into fluent 45-minute designs under interview pressure.*

- **8.1** [[nalsd-framework-playbook]] — [nalsd-framework-playbook.md](modules/08-case-studies-and-interviews/nalsd-framework-playbook.md)
  - Minute-by-minute 45-minute execution script, whiteboarding habits, and phrases that unlock L4/L5 signal.
- **8.2** [[case-study-url-shortener]] — [case-study-url-shortener.md](modules/08-case-studies-and-interviews/case-study-url-shortener.md)
  - *Foundational Web Scale*: 100M URLs/day, read-heavy redirects, ID generation, caching, abuse prevention, click analytics.
- **8.3** [[case-study-distributed-rate-limiter]] — [case-study-distributed-rate-limiter.md](modules/08-case-studies-and-interviews/case-study-distributed-rate-limiter.md)
  - *Control Plane & Precision*: Multi-region API rate limiting, Redis Lua atomicity, fail-open vs fail-closed, gossip/local quota sync.
- **8.4** [[case-study-global-media-platform]] — [case-study-global-media-platform.md](modules/08-case-studies-and-interviews/case-study-global-media-platform.md)
  - *Classic Google NALSD*: Global image/video hosting, iterative 4-pass scaling from 1 server to global multi-region CDN + object storage + transcoding pipeline.
- **8.5** [[case-study-metrics-monitoring]] — [case-study-metrics-monitoring.md](modules/08-case-studies-and-interviews/case-study-metrics-monitoring.md)
  - *Write-Heavy SRE Native*: Millions of time-series points/sec ingestion, downsampling, alert evaluation engine, avoiding circular dependencies.
- **8.6** [[case-study-realtime-feed]] — [case-study-realtime-feed.md](modules/08-case-studies-and-interviews/case-study-realtime-feed.md)
  - *Fan-out & Consistency*: Hybrid fan-out-on-write / fan-out-on-read (celebrity problem), ranking, real-time delivery, cursor pagination.
- **8.7** [[interview-practice-bank]] — [interview-practice-bank.md](modules/08-case-studies-and-interviews/interview-practice-bank.md)
  - 20 curated L4/L5 interview prompts with target hints, L3/L4/L5 grading rubric, and pre-interview checklist.

---

### Quick Reference & Knowledge Graph Hubs
- [[numbers-cheat-sheet]] — [numbers-cheat-sheet.md](reference/numbers-cheat-sheet.md): Latency, hardware, availability nines, and storage formulas.
- [[tradeoff-matrix]] — [tradeoff-matrix.md](reference/tradeoff-matrix.md): Side-by-side comparison tables for rapid architectural decision-making.
- [[glossary]] — [glossary.md](reference/glossary.md): Core terms linked across the entire Foam graph.
