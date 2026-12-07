# 0.2 Back-of-the-Envelope Math & Resource Estimation

#module-0 #math #nalsd #performance

> **Learning Goal**: Estimate QPS, storage, RAM, disk IOPS, and network bandwidth in under 3 minutes using rough powers of 10, and apply Little's Law and Amdahl's Law to find real bottlenecks.

In NALSD, **order-of-magnitude accuracy** (within 2x–3x) beats false precision. Nobody cares whether storage is 43.2 TB or 50 TB; everyone cares whether it is **50 GB** (fits in RAM on one machine), **50 TB** (fits in a small cluster), or **50 PB** (needs distributed object/wide-column storage).

---

## 1. Latency Numbers Every SRE Must Know (2020s Modern Hardware)

Keep [[numbers-cheat-sheet]] pinned while studying until these are automatic:

| Operation | Typical Latency | Human-Scale Analogy (1 ns = 1 sec) |
| :--- | :---: | :--- |
| L1 cache reference | ~1 ns | 1 second |
| Main memory (RAM) reference | ~100 ns | ~1.5 minutes |
| Mutex lock/unlock (uncontended) | ~20 ns | 20 seconds |
| NVMe SSD random 4 KB read | ~50–100 µs (0.05–0.1 ms) | ~1 day |
| Compress 1 KB (Snappy/LZ4) | ~2–5 µs | ~1 hour |
| Send 1 KB over 10 Gbps LAN | ~10–50 µs | ~12 hours |
| Round trip within same datacenter | ~0.5 ms | ~6 days |
| Read 1 MB sequentially from RAM | ~50–100 µs | ~1 day |
| Read 1 MB sequentially from NVMe SSD | ~0.3–1 ms | ~1 week |
| Spinning HDD seek (legacy/cold storage) | ~10 ms | ~4 months |
| Cross-region RTT (US East ↔ US West) | ~60–75 ms | ~2 years |
| Cross-continent RTT (US ↔ Europe) | ~80–150 ms | ~4 years |
| Global round trip (US ↔ Asia/Australia) | ~150–250 ms | ~7 years |

### Three Architectural Lessons Hidden in This Table
1. **Speed of light is undefeated**: A single cross-continent round trip (~100 ms) costs as much as **1,000,000 RAM lookups**. Avoid chatty cross-region RPCs at all costs!
2. **Network hops dominate CPU**: Making 10 sequential microservices RPCs inside a datacenter (~5–10 ms total + serialization) costs far more than doing the same computation in-process.
3. **RAM is ~1,000x faster than NVMe SSD and ~100,000x faster than HDD**: This is why [[caching-architecture]] works.

---

## 2. Fast Mental Math Shortcuts

### Time Conversions
- 1 day = $86{,}400 \text{ s} \approx \mathbf{10^5 \text{ s}}$ (actually $8.64 \times 10^4$; always round to $10^5$ for quick math, or $8.6 \times 10^4$ if refining).
- 1 month $\approx 2.5 \times 10^6 \text{ s}$.
- 1 year $\approx 3.15 \times 10^7 \text{ s} \approx \mathbf{3 \times 10^7 \text{ s}}$ ($\sim 365 \text{ days} \approx 400 \text{ days}$ for conservative headroom).

### Storage & Powers of 10
- $10^3 = 1\text{ KB}$ (kilobyte)
- $10^6 = 1\text{ MB}$ (megabyte)
- $10^9 = 1\text{ GB}$ (gigabyte)
- $10^{12} = 1\text{ TB}$ (terabyte)
- $10^{15} = 1\text{ PB}$ (petabyte)

> **Rule of Thumb**: $1\text{ million items} \times 1\text{ KB} = 1\text{ GB}$. $1\text{ billion items} \times 1\text{ KB} = 1\text{ TB}$.

### Network Units (Don't Mix Bits and Bytes!)
Network links are measured in **bits/sec (bps)**; payloads are measured in **Bytes (B)**:
- $1\text{ Byte} = 8\text{ bits}$ (use $\mathbf{10\text{ bits/Byte}}$ in quick math to account for TCP/IP/TLS framing overhead!).
- **1 Gbps NIC** $\approx 100\text{ MB/s}$ usable payload.
- **10 Gbps NIC** $\approx 1\text{ GB/s}$ usable payload.
- **100 Gbps NIC** $\approx 10\text{ GB/s}$ usable payload.

---

## 3. Single-Machine Capacity Rules of Thumb (Modern Cloud/Datacenter Server)

Know what **one reasonable commodity server** (e.g., 32–64 vCPU, 128–256 GB RAM, NVMe SSD, 10–25 Gbps NIC) can roughly handle so your NALSD math stays realistic:

| Component / Workload | Rough Single-Node Throughput | Typical Bottleneck |
| :--- | :--- | :--- |
| Stateless HTTP/gRPC web server (light logic) | 10,000 – 50,000 RPS | CPU (TLS/JSON) or NIC |
| In-memory cache (Redis single shard / Memcached) | 50,000 – 150,000 QPS | Single-threaded CPU (Redis) or NIC PPS |
| Relational DB (Postgres/MySQL) simple indexed reads | 10,000 – 30,000 QPS | CPU / RAM working set |
| Relational DB durable writes (fsync WAL) | 3,000 – 15,000 writes/sec | Disk IOPS / Lock contention |
| Kafka / Log Broker partition | ~50–100 MB/s per partition | Disk sequential bandwidth / NIC |
| NVMe SSD random IOPS | 100,000 – 500,000 IOPS | Controller / queue depth |
| Spinning HDD random IOPS | ~100 – 200 IOPS | Mechanical head seek |

> **SRE Headroom Rule**: Never plan to run servers at 100% utilization! Target **50–70% peak utilization** (and **$N+2$** redundancy for maintenance + sudden failures) because queuing latency explodes nonlinearly above ~70–80% utilization.

---

## 4. Core Capacity Estimation Workflow (4 Steps)

Whenever you get a prompt like *"Design a photo-sharing app with 100M DAU"*, run these 4 calculations in order:

### Step 1: Traffic (Average QPS & Peak QPS)
- Suppose **100M DAU** each make **20 reads/day** and **1 write/day**.
- Average Write QPS: $\frac{100 \times 10^6}{10^5\text{ s}} = \mathbf{1{,}000\text{ writes/s}}$.
- Average Read QPS: $1{,}000 \times 20 = \mathbf{20{,}000\text{ reads/s}}$.
- **Peak QPS**: Traffic is never flat (time-of-day peaks, breaking news, viral events). Multiply average by **3x–5x** (or 10x for spiky workloads):
  - Peak Writes $\approx 3{,}000\text{–}5{,}000\text{ /s}$.
  - Peak Reads $\approx 60{,}000\text{–}100{,}000\text{ /s}$.

### Step 2: Storage (1 Day → 5 Years + Replication Factor)
- Suppose each photo is **1 MB** raw (plus thumbnails $\approx 1.5\text{ MB}$ total) and metadata is **1 KB**.
- **Metadata/day**: $100\text{M} \times 1\text{ KB} = 100\text{ GB/day} \rightarrow \sim 36\text{ TB/yr} \rightarrow \sim 180\text{ TB over 5 years}$.
- **Media/day**: $100\text{M} \times 1.5\text{ MB} = 150\text{ TB/day} \rightarrow \sim 55\text{ PB/yr} \rightarrow \sim 275\text{ PB over 5 years}$.
- **Don't forget Replication**: Multiply raw storage by replication factor (**3x** for standard durability, or **~1.5x** with Reed-Solomon erasure coding for cold blobs).

### Step 3: Bandwidth (Ingress & Egress)
- **Ingress (Writes)**: $5{,}000\text{ writes/s} \times 1\text{ MB} = 5\text{ GB/s} \approx \mathbf{50\text{ Gbps}}$ peak ingress.
- **Egress (Reads)**: $100{,}000\text{ reads/s} \times 500\text{ KB (avg image)} = 50\text{ GB/s} \approx \mathbf{500\text{ Gbps}}$ peak egress!
- **Architectural Implication**: 500 Gbps of egress directly from one datacenter is massive and expensive — this math **immediately proves** we need a [[cdn-and-edge-caching|CDN]]!

### Step 4: Memory / Cache Sizing (80/20 Rule)
- Frequently, **20% of objects serve 80% of traffic** (Zipf/power-law distribution).
- Caching the hot 20% of *daily metadata* ($0.2 \times 100\text{ GB} = 20\text{ GB}$) easily fits in a single small Redis cluster!

---

## 5. Three Laws Every SRE Uses to Diagnose Bottlenecks

### 1. Little's Law (Queuing & Concurrency)
$$L = \lambda \times W$$
- $L$: Average number of concurrent requests in the system (in-flight workers/threads/connections).
- $\lambda$: Arrival rate (QPS).
- $W$: Average time a request spends in the system (latency in seconds).

**Example**: Your API receives $\lambda = 2{,}000\text{ QPS}$ and each request takes $W = 0.05\text{ s}$ (50 ms).
- Concurrent in-flight requests: $L = 2{,}000 \times 0.05 = \mathbf{100\text{ concurrent requests}}$.
- **Why this causes outages**: If the database slows down 10x ($W = 0.5\text{ s}$), in-flight requests jump to $L = 1{,}000$! If your app server only has 200 worker threads or 200 DB connections, requests queue up, latency explodes, timeouts trigger retries, and the system enters a **cascading failure** (see [[overload-and-cascading-failures]]).

### 2. Amdahl's Law (Speedup Ceiling)
If a fraction $p$ of a task can be parallelized across $N$ processors, and $(1 - p)$ is strictly serial (e.g., acquiring a global lock or writing to a single primary DB):
$$\text{Speedup}(N) = \frac{1}{(1 - p) + \frac{p}{N}}$$
Even if $N \to \infty$, if **10%** of your request hits a single serial bottleneck, your maximum possible speedup is **10x** — adding 1,000 more web servers won't help!

### 3. Universal Scalability Law (USL — Why Adding Nodes Can Make Systems *Slower*)
Real distributed systems suffer from **two** taxes as you add nodes ($N$):
- **Contention ($\alpha$)**: Waiting for shared resources (locks, primary DB).
- **Coherency ($\beta$)**: Cross-node coordination overhead (cache invalidation broadcasts, distributed consensus, gossip chatter).

```mermaid
xychart-beta
    title "Throughput vs Nodes (Linear vs Contention vs Coherency)"
    x-axis [1, 2, 4, 8, 16, 32, 64]
    y-axis "Relative Throughput" 0 --> 65
    line [1, 2, 4, 8, 16, 32, 64]
    line [1, 1.9, 3.5, 6.0, 9.5, 13.0, 15.5]
    line [1, 1.9, 3.4, 5.5, 7.2, 6.0, 3.8]
```
*(Top: Ideal linear scaling; Middle: Amdahl contention plateau; Bottom: USL retrograde scaling where cross-node coordination makes throughput drop as you add more servers!)*

---

## 6. Drill: Do These 3 Calculations by Hand

1. A telemetry service ingests **500,000 events/sec**, each **200 Bytes** uncompressed. What is the daily storage (uncompressed), and how many 10 Gbps NICs are needed just for ingress?
2. Your microservice handles **4,000 QPS** with an average latency of **25 ms**. How many concurrent requests are in flight? What happens if latency degrades to **250 ms** and your connection pool cap is 500?
3. You need **99.99% availability** over a 30-day month. How many minutes of total downtime is your error budget? *(Check your answer in [[numbers-cheat-sheet]]!)*

---

**Next**: [[request-lifecycle]] | **Reference**: [[numbers-cheat-sheet]]
