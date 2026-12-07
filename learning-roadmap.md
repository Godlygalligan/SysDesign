# Learning Roadmap & L3 → L4 → L5 Progression

#roadmap #career #l4 #l5

This roadmap visualizes **what to learn, in what order**, and **how your architectural maturity evolves** from Apprentice (L3) to solid Google L4 and Low L5.

---

## Visual Prerequisite Map

```mermaid
flowchart TB
    subgraph S0["Stage 0: Quantitative Thinking"]
        A0["NALSD & Interview Rubric"]
        A1["Back-of-the-Envelope Math"]
    end

    subgraph S1["Stage 1: Single-Machine to Web Tier"]
        B0["Request Lifecycle (DNS/TCP/TLS/HTTP)"]
        B1["Web Patterns & API Protocols"]
        B2["Stateless Services & Sessions"]
    end

    subgraph S2["Stage 2: Traffic & Speed"]
        C0["DNS & Global Routing"]
        C1["L4/L7 Load Balancing"]
        C2["CDNs & Edge Caching"]
        C3["Compute & Autoscaling"]
        C4["Distributed Caching"]
        C5["Async Queues & Streams"]
        C6["Tail Latency Engineering"]
    end

    subgraph S3["Stage 3: Data at Scale"]
        D0["SQL Internals, Replicas & Sharding"]
        D1["NoSQL, Search, Blob & TSDB"]
        D2["Distributed Primitives (CAP, Raft, Quorums)"]
    end

    subgraph S4["Stage 4: Production Hardening"]
        E0["SLIs, SLOs & Error Budgets"]
        E1["Overload & Cascading Failures"]
        E2["Multi-Region & Disaster Recovery"]
        E3["Safe Rollouts & Migrations"]
        F0["Transport & Network Security"]
        F1["AuthN, AuthZ & Identity"]
        F2["App Security & Data Protection"]
        G0["Observability & Debugging"]
    end

    subgraph S5["Stage 5: NALSD Interview Synthesis"]
        H0["45-Min Iterative Design Playbook"]
        H1["5 Worked End-to-End Case Studies"]
        H2["Timed Mocks & L4/L5 Calibration"]
    end

    A0 --> B0
    A1 --> B0
    B0 --> B1 --> B2
    B2 --> C0 --> C1 --> C2
    B2 --> C3 --> C4 --> C6
    B2 --> C5 --> C6
    B2 --> D0 --> D1 --> D2
    C1 --> E1
    C4 --> E1
    C6 --> E0
    D2 --> E2
    E0 --> E1 --> E2 --> E3
    C1 --> F0 --> F1 --> F2
    E1 --> G0
    E3 --> H0
    F2 --> H0
    G0 --> H0
    H0 --> H1 --> H2
```

---

## Competency Gates: L3 vs L4 vs Low L5

At Google, leveling in System Design / NALSD is **not** about memorizing more buzzwords — it is about **autonomy, quantitative rigor, failure-mode foresight, and trade-off clarity**.

| Dimension | L3 (Apprentice / Junior) | L4 (Target Core Level) | Low L5 (Strong Stretch Target) |
| :--- | :--- | :--- | :--- |
| **Scoping & Ambiguity** | Jumps straight into drawing boxes without clarifying QPS, consistency, or constraints. | Clarifies core functional & non-functional requirements, defines explicit SLIs/SLOs, and scopes out non-essentials cleanly. | Proactively uncovers hidden constraints (multi-tenancy, regulatory/GDPR, blast radius, cost vs latency budgets) and anchors design decisions directly to them. |
| **Quantitative Math** | Guesses ("we'll use a big database" or "add Redis"). | Computes QPS, peak-to-average ratios, storage over 3–5 years, network bandwidth, and RAM footprint; uses numbers to pick hardware/architecture. | Checks **physical limits** (NIC bandwidth, disk IOPS, lock contention, p99 tail amplification) and spots the exact bottleneck before scaling blindly. |
| **Architecture & Data** | Draws a textbook 3-tier app; unsure how DBs scale or how caches stay consistent. | Designs stateless compute + sharded/replicated storage + layered caching + async queues with clear APIs, schemas, and partition keys. | Articulates subtle data mechanics: replication lag anomalies, hot-shard mitigation, rebalancing/resharding without downtime, idempotent consumers, and consistency models (linearizable vs eventual). |
| **Reliability & Failure Modes** | Mentions "add a load balancer" when prompted about failures. | Proactively identifies SPOFs, adds multi-AZ/multi-region redundancy, timeouts, retries with jitter, rate limiting, and graceful degradation. | Reasons about **cascading failures** (retry storms, thundering herds, control-plane vs data-plane isolation, gray failures), cell/shuffle-sharding blast radius, and concrete RPO/RTO recovery paths. |
| **Security & Operations** | Treats security and monitoring as an afterthought ("use HTTPS and logs"). | Integrates TLS/mTLS, AuthN/AuthZ, input/abuse protection, encryption at rest, RED/USE metrics, canary rollouts, and alerting. | Designs Zero-Trust boundaries, secrets/key rotation, DDoS defense layers, PII deletion pipelines, high-cardinality telemetry limits, and zero-downtime schema/protocol evolution. |
| **Driving the Conversation** | Needs frequent interviewer steering to move forward. | Drives the 45-minute structure smoothly with minimal nudges; responds well to hints and pivots cleanly when requirements change. | Leads like a senior peer: proposes 2–3 viable options, explicitly weighs trade-offs, chooses one with rationale, and invites feedback on key risk areas. |

---

## Milestone Checkpoints (Do Not Skip Ahead Until You Pass)

### Gate 1 — End of Stage 1 (Web Fluency)
- [ ] I can draw every network hop from a browser typing a URL to a database returning rows.
- [ ] I can explain why storing session data in server RAM breaks horizontal autoscaling.
- [ ] I can justify choosing gRPC vs REST vs WebSockets for a concrete feature.

### Gate 2 — End of Stage 2 (Scale & Speed)
- [ ] I can explain L4 vs L7 load balancing and how TLS termination + health checks work.
- [ ] I can calculate how much origin traffic a 95% CDN + Redis cache hit rate eliminates — and what happens if that cache goes cold.
- [ ] I can explain why p99 latency blows up with fan-out and how hedged requests + jittered retries mitigate it.

### Gate 3 — End of Stage 3 (Data & Distributed State)
- [ ] I can pick a shard key that avoids hot partitions and explain how to handle cross-shard queries.
- [ ] I can explain when an LSM-Tree (Bigtable/Cassandra) beats a B+Tree (PostgreSQL/MySQL).
- [ ] I can explain CAP/PACELC, Raft leader election, and why distributed locks require fencing tokens.

### Gate 4 — End of Stage 4 (SRE, Security & Observability)
- [ ] I can write an SLI/SLO spec and compute composite availability across 3 serial dependencies.
- [ ] I can design load shedding + circuit breaking + retry budgets to stop a cascading failure.
- [ ] I can explain mTLS, OAuth2/OIDC, envelope encryption with KMS, and how to debug a p99 spike using distributed traces.

### Gate 5 — End of Stage 5 (Interview Ready)
- [ ] I have completed all 5 worked case studies in Module 8.
- [ ] I have completed at least 3 timed 45-minute mock interviews and scored **Strong L4 or above** on every rubric dimension in [[interview-practice-bank]].

---

**Next**: [[setup-and-tooling]] | **Schedule**: [[recommended-schedule]] | **Home**: [[README]]
