# System Architecture & SRE Glossary (Knowledge Graph Hub)

#reference #glossary #index

An alphabetized Foam hub connecting every core concept back to its deep-dive lesson.

---

## A–C
- **ACID**: Atomicity, Consistency, Isolation, Durability — transactional guarantees of relational databases. → [[relational-databases-at-scale]]
- **Active-Active / Active-Passive**: Multi-region serving topologies trading off RTO speed, capacity cost, and write consistency. → [[multi-region-and-disaster-recovery]]
- **Amdahl's Law**: Theoretical maximum parallel speedup capped by the strictly serial fraction of a workload. → [[back-of-the-envelope-math]]
- **Anycast BGP**: Advertising the same IP prefix from multiple global PoPs so routers send users to the nearest edge. → [[dns-and-global-routing]]
- **Backpressure**: Signaling upstream producers to slow down or shed load when downstream queues/workers saturate. → [[async-messaging-and-queues]], [[overload-and-cascading-failures]]
- **Bloom Filter**: Compact probabilistic bit-array used to test set non-membership quickly (prevents cache penetration & unnecessary SSTable reads). → [[caching-architecture]], [[nosql-and-specialized-stores]]
- **B+Tree vs. LSM-Tree**: The two primary database disk storage engines (read-optimized in-place pages vs. write-optimized sequential SSTables). → [[nosql-and-specialized-stores]]
- **Bulkhead Pattern**: Isolating thread pools, connection pools, or queues per dependency/tenant so one fault cannot sink the whole service. → [[overload-and-cascading-failures]]
- **Burn Rate (Error Budget)**: Rate at which errors consume an SLO's error budget relative to the rolling window length. → [[slis-slos-and-error-budgets]]
- **Cache Stampede (Thundering Herd)**: Simultaneous misses on an expired hot key overwhelming the database; mitigated via singleflight/coalescing. → [[caching-architecture]]
- **Canary Release**: Rolling out code or config to 1–5% of traffic first and verifying metrics before full expansion. → [[safe-rollouts-and-operations]]
- **CAP / PACELC Theorem**: Fundamental distributed datastore trade-offs between Consistency, Availability, Partition tolerance, and Latency. → [[distributed-systems-primitives]]
- **Cell-Based Architecture**: Partitioning a global service into independent fixed-size cells to strictly bound blast radius. → [[multi-region-and-disaster-recovery]]
- **Circuit Breaker**: State machine (`Closed → Open → Half-Open`) that fails fast when a downstream dependency is unhealthy. → [[overload-and-cascading-failures]]
- **Consistent Hashing (with Virtual Nodes)**: Ring-based partitioning that moves only $1/N$ keys when nodes join or leave. → [[distributed-systems-primitives]]

## D–L
- **Dead-Letter Queue (DLQ)**: Holding queue for poison-pill messages that fail processing after max retries. → [[async-messaging-and-queues]]
- **Direct Server Return (DSR)**: L4 load balancing optimization where huge response packets bypass the LB and flow straight to clients. → [[load-balancing-deep-dive]]
- **DiRT (Disaster Recovery Testing)**: Regular live production failover/chaos drills ensuring DR plans actually work. → [[multi-region-and-disaster-recovery]]
- **ECMP (Equal-Cost Multi-Path)**: Hardware router packet hashing across multiple L4 load balancers at line rate. → [[load-balancing-deep-dive]]
- **Envelope Encryption**: Encrypting payloads locally with a DEK and wrapping only the tiny DEK via KMS/HSM. → [[app-security-and-data-protection]]
- **Expand-and-Contract**: Four-phase zero-downtime database schema migration pattern supporting `N` and `N+1` versions simultaneously. → [[safe-rollouts-and-operations]]
- **Fencing Token**: Monotonically increasing integer issued with a distributed lock to prevent stale GC-paused holders from corrupting storage. → [[distributed-systems-primitives]]
- **Hedged Requests**: Speculatively sending a duplicate read request after the p95 latency passes to slash p99.9 tail latency. → [[latency-and-tail-engineering]]
- **Idempotency Key**: Client-supplied unique key ensuring retried mutating requests (e.g., payments) apply side effects at most once. → [[web-architecture-patterns]], [[async-messaging-and-queues]]
- **IDOR / BOLA**: Authorization flaw where an authenticated user accesses another user's object by guessing its ID. → [[app-security-and-data-protection]]
- **JWT (JSON Web Token)**: Signed self-contained identity token verified locally via public keys (JWKS). → [[authn-authz-and-identity]]
- **Little's Law ($L = \lambda W$)**: Concurrency equals throughput times latency — explains how slow DBs exhaust thread pools. → [[back-of-the-envelope-math]]
- **Load Shedding**: Intentionally rejecting excess/low-priority requests (`503`) to prevent a server from entering a cascading death spiral. → [[overload-and-cascading-failures]]

## M–S
- **Maglev**: Google's software L4 load balancer using consistent-hashing permutation tables and DSR. → [[load-balancing-deep-dive]]
- **mTLS (Mutual TLS)**: Bidirectional TLS where both client and server verify cryptographic workload certificates. → [[network-and-transport-security]]
- **MVCC (Multi-Version Concurrency Control)**: Keeping multiple row snapshots in SQL DBs so readers don't block writers. → [[relational-databases-at-scale]]
- **NALSD**: Google SRE's *Non-Abstract Large System Design* iterative design methodology grounded in physical hardware limits. → [[nalsd-and-google-interviews]], [[nalsd-framework-playbook]]
- **Origin Shield**: Mid-tier CDN cache layer that collapses misses from hundreds of edge PoPs into a single origin fetch. → [[cdn-and-edge-caching]]
- **Outbox Pattern (Transactional Outbox)**: Writing DB rows and event messages in the same local ACID transaction to solve the dual-write problem. → [[async-messaging-and-queues]]
- **Power of Two Choices (P2C)**: L7 load balancing algorithm comparing 2 random backends and picking the less loaded one. → [[load-balancing-deep-dive]]
- **Quorum ($R + W > N$)**: Overlapping read/write replica sets in leaderless stores, or majority $\lfloor N/2 \rfloor + 1$ in Raft/Paxos. → [[distributed-systems-primitives]]
- **Raft / Paxos**: Distributed consensus algorithms electing a leader and replicating logs safely across failures without split-brain. → [[distributed-systems-primitives]]
- **RED / USE Methods**: Core observability metric frameworks (Rate/Errors/Duration for services; Utilization/Saturation/Errors for hardware). → [[observability-pillars]]
- **RPO / RTO**: Recovery Point Objective (max acceptable data loss) and Recovery Time Objective (max acceptable downtime). → [[multi-region-and-disaster-recovery]]
- **Saga Pattern**: Sequence of local microservice transactions paired with compensating transactions for rollback without distributed locks. → [[distributed-systems-primitives]]
- **Shuffle Sharding**: Assigning each tenant a unique random subset of worker nodes to mathematically neutralize noisy-neighbor blast radius. → [[multi-region-and-disaster-recovery]]
- **SLI / SLO / SLA**: Quantitative indicator, internal reliability target, and external customer contract. → [[slis-slos-and-error-budgets]]
- **SSRF (Server-Side Request Forgery)**: Tricking a server into making HTTP requests to internal metadata/private network IPs. → [[app-security-and-data-protection]]
- **Stateless Service**: Compute tier holding zero durable user/session state locally, enabling elastic horizontal scaling and zero-downtime deploys. → [[stateless-vs-stateful]]

## T–Z
- **Tail-Based Sampling**: Retaining 100% of error and high-latency distributed traces while sampling down normal fast traces. → [[debugging-production-systems]]
- **Token Bucket / Sliding Window**: Primary $O(1)$-memory rate-limiting algorithms. → [[overload-and-cascading-failures]], [[case-study-distributed-rate-limiter]]
- **TrueTime**: Google's GPS + atomic clock API with bounded uncertainty powering Spanner's global external consistency. → [[relational-databases-at-scale]]
- **Universal Scalability Law (USL)**: Models how contention ($\alpha$) and cross-node coherency ($\beta$) eventually cause retrograde scaling. → [[back-of-the-envelope-math]]
- **Write-Ahead Log (WAL)**: Sequential append-only durability log written before database page mutations; also streams replication. → [[relational-databases-at-scale]]
- **Zanzibar (ReBAC)**: Google's global relationship-based authorization system using graph checks and consistency Zookies. → [[authn-authz-and-identity]]
- **Zero Trust (BeyondCorp / BeyondProd)**: Security architecture authenticating, authorizing, and encrypting every request regardless of network location. → [[network-and-transport-security]]

---

**Home**: [[README]] | **Numbers**: [[numbers-cheat-sheet]] | **Trade-Offs**: [[tradeoff-matrix]]
