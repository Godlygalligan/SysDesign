# Quick Reference: Numbers & Formulas Cheat Sheet

#reference #math #cheat-sheet #nalsd

Keep this sheet handy during drills until every row is second nature. (Full explanations in [[back-of-the-envelope-math]] and [[slis-slos-and-error-budgets]].)

---

## 1. Latency Numbers (Modern Hardware)

| Operation | Latency | Order of Magnitude |
| :--- | :---: | :---: |
| L1 cache reference | 1 ns | $10^{-9}\text{ s}$ |
| Mutex lock/unlock (uncontended) | 20 ns | $10^{-8}\text{ s}$ |
| Main memory (RAM) reference | 100 ns | $10^{-7}\text{ s}$ |
| Compress 1 KB (Snappy/LZ4) | 3 µs | $10^{-6}\text{ s}$ |
| NVMe SSD random 4 KB read | 50–100 µs | $10^{-4}\text{ s}$ |
| Same-datacenter network RTT | 0.5 ms | $5 \times 10^{-4}\text{ s}$ |
| Redis / Memcached LAN lookup | 0.5–1 ms | $10^{-3}\text{ s}$ |
| Read 1 MB sequentially from NVMe SSD | 0.5–1 ms | $10^{-3}\text{ s}$ |
| Spinning HDD seek (cold storage) | 10 ms | $10^{-2}\text{ s}$ |
| Cross-coast RTT (US East ↔ US West) | ~65 ms | $10^{-1}\text{ s}$ |
| Transatlantic RTT (US ↔ Europe) | ~100–150 ms | $10^{-1}\text{ s}$ |
| Transpacific RTT (US ↔ Asia/AU) | ~150–250 ms | $2 \times 10^{-1}\text{ s}$ |

---

## 2. Powers of 10, Storage & Time Conversions

| Unit | Value | Quick Equivalence |
| :--- | :---: | :--- |
| 1 KB / MB / GB / TB / PB | $10^3 / 10^6 / 10^9 / 10^{12} / 10^{15}\text{ B}$ | $1\text{M} \times 1\text{ KB} = 1\text{ GB}$; $1\text{B} \times 1\text{ KB} = 1\text{ TB}$ |
| 1 Day in seconds | $86{,}400\text{ s}$ | **$\approx 10^5\text{ s}$** (divide daily total by $10^5$ for avg QPS!) |
| 1 Month in seconds | $2.59 \times 10^6\text{ s}$ | $\approx 2.5 \times 10^6\text{ s}$ |
| 1 Year in seconds | $3.15 \times 10^7\text{ s}$ | $\approx 3 \times 10^7\text{ s}$ |
| 1 Gbps NIC | $125\text{ MB/s}$ raw | **$\approx 100\text{ MB/s}$ usable** (use 10 bits/Byte!) |
| 10 Gbps NIC | $1.25\text{ GB/s}$ raw | **$\approx 1\text{ GB/s}$ usable** |
| 100 Gbps NIC | $12.5\text{ GB/s}$ raw | **$\approx 10\text{ GB/s}$ usable** |

### Common Payload Sizes
- Integer (64-bit) / Timestamp / UUID: **8 B / 8 B / 16 B**
- Short text / Tweet / Metadata row: **300 B – 1 KB**
- Thumbnail image (WebP): **20 – 50 KB**
- High-res web photo (JPEG/WebP): **300 KB – 2 MB**
- 1 minute of 1080p compressed video (H.264/VP9): **~30 – 50 MB** (~5 Mbps)

---

## 3. Single-Node Throughput Rules of Thumb

| Component | Safe Production Throughput / Node | Notes |
| :--- | :---: | :--- |
| Stateless Web / gRPC Server | 10k – 50k RPS | Depends on TLS/JSON/business logic |
| L7 Reverse Proxy (Envoy/Nginx) | 50k – 200k RPS | Keep CPU < 60% for burst headroom |
| Redis (Single Shard) | 50k – 100k QPS | Single-threaded command loop! |
| PostgreSQL / MySQL Indexed Reads | 10k – 30k QPS | When hot working set fits in RAM |
| PostgreSQL / MySQL Durable Writes | 3k – 15k writes/sec | Bound by WAL fsync IOPS & locks |
| Kafka Partition | 50 – 100 MB/s | Sequential disk I/O + zero-copy |
| Persistent WebSocket Server | 50k – 200k idle sockets | Bound by RAM (~10–20 KB/socket) & fd limits |

---

## 4. Availability "Nines" & Error Budgets

| SLO | Error Budget | Downtime / 30-Day Month | Downtime / Year |
| :---: | :---: | :---: | :---: |
| **99%** | 1% | 7.2 hours | 3.65 days |
| **99.9%** | 0.1% | **43.2 minutes** | 8.76 hours |
| **99.95%** | 0.05% | **21.6 minutes** | 4.38 hours |
| **99.99%** | 0.01% | **4.32 minutes** | 52.6 minutes |
| **99.999%** | 0.001% | **26 seconds** | 5.26 minutes |

---

## 5. Essential Formulas

- **Little's Law**: $L = \lambda \times W$ *(Concurrent Requests = QPS $\times$ Latency in seconds)*
- **Peak QPS**: $\text{Peak} \approx (3\times \text{to } 5\times) \times \text{Average QPS}$
- **Cache-Miss DB Amplification**: $\text{DB QPS} = \text{Total QPS} \times (1 - \text{HitRate})$
- **Tail Fan-Out Probability**: $P(\text{slow}) = 1 - (1 - p)^N$ *(For $p = 0.01$ and $N = 50$, $P \approx 39.5\%$!)*
- **Serial Availability**: $A_{\text{total}} = \prod_{i=1}^k A_i$
- **Parallel Availability**: $A_{\text{total}} = 1 - \prod_{i=1}^k (1 - A_i)$
- **Raft/Paxos Quorum**: $Q = \lfloor N / 2 \rfloor + 1$ *(3 nodes → tolerate 1 loss; 5 nodes → tolerate 2 losses)*
- **Leaderless Strong Overlap**: $R + W > N$ *(e.g., $N=3, W=2, R=2$)*
- **Base62 Key Space**: $62^6 \approx 56.8\text{B}$; **$62^7 \approx 3.52\text{T}$**; $62^8 \approx 218\text{T}$

---

**See Also**: [[tradeoff-matrix]] | [[glossary]] | [[back-of-the-envelope-math]]
