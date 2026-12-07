# Recommended Study Schedule

#schedule #planning

Choose the track that fits your current timeline:
- **Track A — 12-Week Core Mastery Track (Recommended for Apprentice SREs)**: ~6–8 hours/week alongside your day job. Builds deep intuition without burnout.
- **Track B — 6-Week Interview Sprint**: ~12–15 hours/week when you have a conversion or L4/L5 interview loop scheduled soon.

> **Golden Study Rule**: Never just passively read. After every module, **close the notes and redraw the architecture diagram from memory** (in Mermaid or on paper/Excalidraw), then perform one back-of-the-envelope calculation out loud.

---

## Weekly Study Rhythm (Track A: ~7 Hours/Week)

| Day | Time | Activity |
| :--- | :--- | :--- |
| **Mon / Tue** | 1.5 hrs each | Read the week's lessons, follow `[[wikilinks]]`, and create 2–3 personal notes using the Foam `Concept Note` template. |
| **Wed** | 1 hr | Hands-on mini-drill: run `curl -v`, `dig`, inspect headers, or calculate capacity math by hand. |
| **Thu** | 1.5 hrs | Draw the week's target architecture from scratch in Mermaid/Excalidraw and list 5 failure modes. |
| **Sat / Sun** | 1.5 hrs | Timed practice problem (or review a Case Study), then log gaps using the `Mock Interview Retro` template. |

---

## Track A: 12-Week Core Mastery Schedule

### Phase 1: Web Foundations & Mental Models (Weeks 1–2)
| Week | Focus | Required Reading | Deliverable / Checkpoint |
| :---: | :--- | :--- | :--- |
| **Week 1** | Interview Calibration & Estimation Math | [[setup-and-tooling]], [[nalsd-and-google-interviews]], [[back-of-the-envelope-math]], [[numbers-cheat-sheet]] | Memorize core latency & storage numbers; solve 5 QPS/storage/bandwidth sizing drills without a calculator. |
| **Week 2** | How Web Apps Actually Work | [[request-lifecycle]], [[web-architecture-patterns]], [[stateless-vs-stateful]] | Trace `https://example.com/api/orders` end-to-end from keyboard to SQL response and back, including TCP/TLS/HTTP/2 and session auth. |

### Phase 2: Traffic, Speed & Scaling (Weeks 3–5)
| Week | Focus | Required Reading | Deliverable / Checkpoint |
| :---: | :--- | :--- | :--- |
| **Week 3** | DNS, Load Balancing & CDNs | [[dns-and-global-routing]], [[load-balancing-deep-dive]], [[cdn-and-edge-caching]] | Diagram a global multi-PoP edge layer (Anycast → L4 LB → L7 LB → App) and explain how a bad backend is drained with zero dropped requests. |
| **Week 4** | Compute Scaling & Caching | [[compute-and-autoscaling]], [[caching-architecture]] | Design a 3-tier caching strategy and write mitigations for Hot Keys, Cache Stampede, and Cache Penetration. |
| **Week 5** | Async Systems & Tail Latency | [[async-messaging-and-queues]], [[latency-and-tail-engineering]] | Compute tail latency amplification for a 20-way fan-out; design an idempotent async worker pipeline with a DLQ and transactional outbox. |

### Phase 3: Data & Distributed Systems (Weeks 6–7)
| Week | Focus | Required Reading | Deliverable / Checkpoint |
| :---: | :--- | :--- | :--- |
| **Week 6** | Databases: SQL & NoSQL | [[relational-databases-at-scale]], [[nosql-and-specialized-stores]], [[tradeoff-matrix]] | Choose storage engines for 6 sample workloads and justify indexing, sharding keys, and replication lag trade-offs. |
| **Week 7** | Distributed Systems Primitives | [[distributed-systems-primitives]] | Explain Raft leader election, split-brain with fencing tokens, quorum math ($R+W>N$), consistent hashing virtual nodes, and Sagas in plain English. |

### Phase 4: SRE Reliability, Security & Observability (Weeks 8–10)
| Week | Focus | Required Reading | Deliverable / Checkpoint |
| :---: | :--- | :--- | :--- |
| **Week 8** | SLOs & Overload Defense | [[slis-slos-and-error-budgets]], [[overload-and-cascading-failures]] | Write SLIs/SLOs + burn-rate alerts for a checkout API; diagram cascading failure from a slow DB and show 4 defenses. |
| **Week 9** | Multi-Region DR & Safe Rollouts | [[multi-region-and-disaster-recovery]], [[safe-rollouts-and-operations]] | Design an Active-Active failover plan with RPO/RTO targets and a zero-downtime column rename migration. |
| **Week 10** | Security, Privacy & Observability | [[network-and-transport-security]], [[authn-authz-and-identity]], [[app-security-and-data-protection]], [[observability-pillars]], [[debugging-production-systems]] | Threat-model a web API (DDoS, SSRF, JWT theft, PII leak) and design its RED/USE dashboard + OpenTelemetry trace strategy. |

### Phase 5: NALSD Synthesis & Mock Interviews (Weeks 11–12)
| Week | Focus | Required Reading | Deliverable / Checkpoint |
| :---: | :--- | :--- | :--- |
| **Week 11** | Guided NALSD Case Studies | [[nalsd-framework-playbook]], [[case-study-url-shortener]], [[case-study-distributed-rate-limiter]], [[case-study-global-media-platform]] | Attempt each case study solo for 45 mins using the Foam `Case Study` template *before* reading the reference solution; diff your gaps. |
| **Week 12** | Advanced Cases & Live Mocks | [[case-study-metrics-monitoring]], [[case-study-realtime-feed]], [[interview-practice-bank]] | Complete **3 full timed 45-minute mock interviews** (ideally with a peer or Google mentor/SRE) and score yourself against the L4/L5 rubric. |

---

## Track B: 6-Week Intensive Interview Sprint

Use this if your interview loop is 4–6 weeks away (~2 hrs/weekday + 4 hrs/weekend):

| Week | Modules Covered | Practice Quota |
| :---: | :--- | :--- |
| **Week 1** | Module 0 + Module 1 (Math, Web Anatomy, Statelessness) | 5 math drills + 1 baseline single-region design |
| **Week 2** | Module 2 + Module 3 (DNS/LB/CDN, Caching, Queues, Tail Latency) | [[case-study-url-shortener]] (timed 45m) |
| **Week 3** | Module 4 (SQL Scaling, NoSQL, Distributed Primitives) | [[case-study-global-media-platform]] (timed 45m) |
| **Week 4** | Module 5 (SLOs, Overload, Multi-Region, Rollouts) | [[case-study-distributed-rate-limiter]] (timed 45m) |
| **Week 5** | Module 6 + Module 7 (Security, Auth, Observability) | [[case-study-metrics-monitoring]] + [[case-study-realtime-feed]] |
| **Week 6** | Full Mock Loop + Weak-Spot Repair | 4 live timed mocks from [[interview-practice-bank]] + retros |

---

## Daily 15-Minute Retention Habits

1. **Numbers Flashcards**: Drill [[numbers-cheat-sheet]] (e.g., SSD vs RAM vs cross-continent RTT, 1 day = 86,400s $\approx 10^5$s, 99.99% = 52.6 min/year).
2. **Graph Walk in Foam**: Open Foam Graph (`Ctrl+Shift+P` → `Foam: Show Graph`), click a random node, and explain its connection to every neighboring node out loud.
3. **Production Observation (Google Apprentice Superpower)**: Look at one internal service or design doc your team owns each week and ask: *What is its SLI? Where does it cache? What happens if one zone dies?*

---

**Next**: [[learning-roadmap]] | **Back**: [[README]]
