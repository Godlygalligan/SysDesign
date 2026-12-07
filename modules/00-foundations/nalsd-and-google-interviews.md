# 0.1 Google NALSD & System Design Interviews (L4 / Low L5)

#module-0 #nalsd #interviews #l4 #l5

> **Learning Goal**: Understand *how* Google evaluates system design for SREs (**NALSD**) vs SWEs, what distinguishes **L4** from **L3** and **Low L5**, and how to structure your thinking before you learn a single distributed-systems component.

---

## 1. What is NALSD?

**NALSD** stands for **Non-Abstract Large System Design** — Google SRE's signature architecture interview (documented in the *Google Site Reliability Workbook*).

Why **"Non-Abstract"**?
Many generic system design guides let you draw magical boxes labeled `Load Balancer`, `Cache`, `Database`, and `Queue` without ever asking:
- *How many network packets per second can one NIC push?*
- *How many bytes of RAM does that cache actually require?*
- *What happens at the exact second the primary database's power supply fails?*
- *How does traffic drain when we push a broken config?*

NALSD forbids hand-waving. It tests your ability to **ground an abstract design in real physical resources** (CPU, RAM, disk IOPS, network bandwidth, speed-of-light latency) and **iteratively evolve** a simple working design until it meets global scale and reliability requirements.

```mermaid
flowchart LR
    P1["1. Clarify & Scope<br/>(SLOs + Math)"] --> P2["2. Minimal Working Design<br/>(1 Machine / 1 Region)"]
    P2 --> P3["3. Find First Bottleneck<br/>(CPU, RAM, Disk, Net)"]
    P3 --> P4["4. Scale & Partition<br/>(Cache, Replicas, Shards)"]
    P4 --> P5["5. Break & Harden<br/>(SPOFs, Failover, Overload, Security)"]
    P5 -.->|"New constraint / 10x scale"| P3
```

---

## 2. SRE NALSD vs. SWE System Design

If you are interviewing as an **SRE-SWE** or **SRE-SE**, expect **both** product/API clarity *and* deep operational/resource realism:

| Dimension | Classic SWE System Design | Google SRE NALSD |
| :--- | :--- | :--- |
| **Starting Point** | APIs, data model, high-level boxes | Concrete workload numbers + simplest possible system that works |
| **Primary Emphasis** | Features, schema, distributed algorithms | Resource math (RAM/disk/NIC/CPU), failure modes, SLOs, multi-region resilience |
| **Bottleneck Analysis** | "DB gets slow, let's shard" | "At 50k writes/s × 4 KB = 200 MB/s, single primary hits WAL IOPS limit; here is the shard key & replica strategy" |
| **Operational Depth** | Often light | Heavy: overload protection, graceful degradation, rollouts, observability, disaster recovery |
| **Interviewer Style** | Collaborative whiteboard | Iterative adversarial probing ("Okay, now that data center loses fiber. What happens?") |

> **Key Takeaway**: If you master NALSD rigor **plus** clean API/data modeling, you will crush **both** SRE and SWE system design interviews.

---

## 3. What Interviewers Score for L4 vs. Low L5

### Strong L4 Signal (Your Core Target)
1. **Structured & Self-Driven**: You clarify functional scope, non-functional requirements (latency, availability, consistency), and compute back-of-the-envelope estimates before drawing.
2. **End-to-End Working Architecture**: Every component has a clear responsibility; data flows cleanly on both read and write paths.
3. **Quantitatively Grounded**: You know *why* you added a cache, CDN, or shard — backed by QPS, storage, or bandwidth numbers (see [[back-of-the-envelope-math]]).
4. **Proactive Reliability**: Without waiting to be asked, you eliminate SPOFs, add timeouts/retries with backoff+jitter, rate limiting, and basic multi-zone redundancy.
5. **Security & Observability Basics**: You cover TLS, auth, abuse mitigation, and concrete SLIs/metrics.

### Low L5 Stretch Signal (What Separates "Strong Hire L4" from "L5")
1. **Explicit Trade-Off Ownership**: Instead of saying "We use Kafka," you say: *"We could use a task queue like Cloud Tasks for per-message acks, or an append-only log like Pub/Sub/Kafka for replayability and multi-consumer fan-out. Since we need both analytics and billing consumers, I choose a log — accepting slightly more operational complexity around partition ordering."*
2. **Subtle Failure Modes**: You proactively address **cascading failures**, **retry storms**, **cache stampedes**, **hot partitions**, **replication lag**, and **control-plane vs data-plane separation**.
3. **Multi-Region & Consistency Nuance**: You explicitly trade off latency vs consistency (e.g., local reads with bounded staleness vs cross-region synchronous writes) and define concrete RPO/RTO targets.
4. **Operational Lifecycle**: You think about safe rollouts, zero-downtime schema changes, capacity headroom ($N+2$), and cost efficiency.

---

## 4. The 6 Most Common Apprentice Pitfalls (Avoid These!)

| Pitfall | What It Looks Like | How to Fix It |
| :--- | :--- | :--- |
| **1. Buzzword Bingo** | Dropping Kubernetes, Kafka, Redis, GraphQL, Cassandra on the board in minute 2 without justification. | Start with the **simplest architecture** that works, then add each component *only* to solve a proven bottleneck. |
| **2. Orphan Math** | Calculating "10 TB/year" at the start and never referencing that number again. | Use every calculation to make a decision (e.g., "10 TB fits in 1 sharded SQL cluster; hot 10% = 1 TB fits across 16 × 64 GB Redis nodes"). |
| **3. Ignoring the Write Path or Read Path** | Designing a beautiful read cache and forgetting how updates invalidate it. | Always trace **both** a full write request and a full read request step-by-step through your diagram. |
| **4. Magic Databases** | Treating "the DB" as infinitely fast, strongly consistent, globally replicated, and immune to failure. | Know concrete limits (e.g., single Postgres node ~5k–20k simple writes/sec, replication lag milliseconds to seconds). |
| **5. Silent Thinking** | Going quiet for 3 minutes while thinking. | Narrate your hypotheses aloud: *"I'm checking if network egress is the bottleneck here..."* |
| **6. Ignoring the Interviewer's Pivot** | Sticking rigidly to a memorized script when the interviewer says "Actually, assume writes are 100x higher." | Treat every interviewer question as a **gift** showing where they want signal. Pivot immediately. |

---

## 5. Practice Exercise

Before moving to [[back-of-the-envelope-math]], answer these aloud in 2 minutes:
1. Why is starting with a single-machine design often *better* in a Google NALSD interview than starting with a 15-box microservices diagram?
2. What is the difference between a *functional requirement* and a *non-functional requirement (SLO)* for an image-hosting website?

---

**Next**: [[back-of-the-envelope-math]] | **See Also**: [[nalsd-framework-playbook]], [[interview-practice-bank]]
