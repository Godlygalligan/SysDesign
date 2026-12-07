# 8.5 Case Study 4: Global Metrics Monitoring & Alerting Pipeline

#module-8 #case-study #nalsd #observability #tsdb

> **Difficulty**: Low L5 / Classic **Google SRE-Native** design problem (inspired by Google **Monarch** / **Prometheus + Thanos/Mimir**). Tests **write-heavy** ingestion, time-series compression, downsampling, high-cardinality defense, and avoiding circular failure dependencies!

---

## Phase 1: Requirements, SLOs & Estimation Math

### Functional Scope
1. **Ingest Metrics**: Collect time-series counters, gauges, and histograms from 100,000 hosts/pods worldwide every 15 seconds.
2. **Query & Dashboards**: PromQL-like aggregations (`rate`, `histogram_quantile`, `sum by (region)`) over the last 1 hour (raw) up to 13 months (downsampled).
3. **Real-Time Alerting**: Evaluate thousands of SLO burn-rate alert rules every 30 seconds and dispatch pages (PagerDuty/Email/Webhook).

### Non-Functional SLOs
- **Write Ingestion Availability**: **99.99%** (losing monitoring during an outage means flying blind!).
- **Alert Evaluation Latency**: Alert triggers within **< 60 seconds** of threshold breach.
- **Query Latency**: Recent 1-hour dashboard p99 **< 500 ms**; 90-day trend query **< 3 seconds**.
- **Isolation**: Must remain operational even when the production apps it monitors are completely broken!

### Back-of-the-Envelope Math (Write-Heavy!)
- **Scale**: 100,000 servers × 500 active time series/server = **50,000,000 (50M) active time series**.
- **Write Rate**: 1 sample per series every 15s $\rightarrow \frac{50\text{M}}{15} \approx \mathbf{3.3\text{ million data points / sec}}$ (Peak **~10M points/sec** during deploys/churn!).
- **Storage Size**:
  - Uncompressed: `(timestamp 8B + value 8B)` = 16 B/sample → $3.3\text{M} \times 16\text{ B} \approx 53\text{ MB/s} \approx 4.6\text{ TB/day}$.
  - **With TSDB Compression** (Delta-of-Delta timestamps + Gorilla XOR float compression $\approx \mathbf{1.5\text{–}2\text{ Bytes/sample}}$!):
    - $3.3\text{M} \times 2\text{ B} \approx 6.6\text{ MB/s} \approx \mathbf{570\text{ GB/day}}$!
  - 30 days raw = **~17 TB**; 13 months downsampled (5-min + 1-hour rollups) = **~5 TB** additional!
- **Read/Write Ratio**: Extremely **write-heavy** (millions of writes/sec vs only hundreds/thousands of dashboard & alert queries/sec!).

---

## Phase 2: Push vs. Pull Collection & High-Level Architecture

### Push vs. Pull Trade-Off (Discuss Explicitly!)
- **Pull (Prometheus model)**: Collectors scrape `/metrics` HTTP endpoints via Service Discovery.
  - *Pros*: Built-in up/down liveness signal (`up == 0`), easy backpressure, targets don't need monitoring creds.
  - *Cons*: Doesn't work cleanly for short-lived batch jobs / serverless functions / NAT'd edge devices.
- **Push (OpenTelemetry / Monarch model)**: Agents push batched compressed metrics to Ingestion Gateways.
  - *Pros*: Works across firewalls, ephemeral jobs, and massive multi-tenant fleets.
  - *Cons*: Risk of retry storms flooding ingestion during network blips (needs jitter + drop-oldest ring buffers!).
- **L5 Architecture**: **Hybrid** — Local node agent scrapes pods locally (Pull) and batches/compresses pushes via gRPC to Regional Ingestion Gateways (Push)!

### System Architecture Diagram

```mermaid
flowchart LR
    Pods["100k Prod Hosts / Pods"] -->|"Local Scrape (15s)"| Agent["Node Telemetry Agent<br/>(Batch + Snappy Compress)"]
    Agent -->|"gRPC Push"| Ingest["Stateless Ingestion Gateway<br/>(Auth + Cardinality Guard)"]
    Ingest -->|"Consistent Hash by<br/>tenant + metric + labels"| TSDB["Regional Sharded Ingesters<br/>(RAM Head Block + WAL)"]
    TSDB -->|"Flush 2-hr Compressed<br/>Immutable Blocks"| Obj[("Object Storage (GCS/S3)<br/>Raw + 5m/1h Downsampled Blocks")]
    Compactor["Background Compactor &<br/>Downsampler"] <--> Obj

    Dash["Grafana / Dashboards"] --> QF["Query Frontend<br/>(Result Cache + Query Splitter)"]
    QF -->|"Last 2h"| TSDB
    QF -->|"Historical > 2h"| StoreGW["Store Gateway<br/>(Indexed Object Cache)"] --> Obj

    Alert["Isolated Alerting Engine<br/>(Multi-Region HA Pair)"] -->|"Eval Every 30s"| QF
    Alert --> Notif["Alertmanager (Dedupe/Silence)<br/>-> PagerDuty / On-Call"]
```

---

## Phase 3: Deep Dives & Scaling Bottlenecks

### Deep Dive 1: Handling 10M Writes/sec (LSM / Block Storage Architecture)
Why does a traditional B+Tree SQL DB die immediately here? Random updates across 50M rows would require millions of IOPS!
Instead, TSDB Ingesters use a **time-partitioned LSM-like architecture**:
1. Incoming samples append sequentially to an in-memory **Head Block** (Gorilla compressed) + local NVMe **WAL** (for crash recovery).
2. Replicated across **3 Ingester shards** using quorum ($N=3, W=2, R=2$) via consistent hashing so losing 1 ingester loses zero recent data!
3. Every **2 hours**, the immutable block (compressed time-series chunks + inverted label index) is flushed to cheap, durable **Object Storage (GCS/S3)**.

### Deep Dive 2: Fast Queries Across 13 Months (Downsampling + Query Splitting)
Querying 90 days of 15-second raw data scans **518,400 samples per series** — too slow!
1. **Background Compactor / Downsampler**: Continuously rolls up 2-hour raw blocks into **5-minute** and **1-hour** rollups storing `(min, max, sum, count)` (note: never store raw `avg` alone — store `sum` + `count` so rollups stay mathematically composable!).
2. **Query Frontend**: Splits a 30-day query into 30 parallel 1-day sub-queries, checks **Query Result Cache** (immutable historical days are cached indefinitely!), and merges only today's live hours from the Ingesters!

### Deep Dive 3: Surviving Cardinality Bombs (Multi-Tenant Safety!)
Recall [[debugging-production-systems]]: One buggy team accidentally adds `request_uuid` as a metric label and explodes from 500 series → 5,000,000 series in 60 seconds!
- **Per-Tenant Cardinality Caps at Ingestion Gateway**: Track active series count per `tenant_id`. If Team X exceeds their quota (e.g., 500k active series), **reject ONLY Team X's new series** with `429` + emit a meta-alert to Team X — isolating every other team on the platform (**Bulkhead**)!

---

## Phase 4: SRE Hardening & Avoiding Circular Dependencies

1. **Zero Circular Dependencies**:
   - Run the Monitoring & Alerting stack in a **completely separate GCP Project / Cluster / VPC** from the production workloads it monitors!
   - Run **Independent External Black-Box Probers** in other cloud regions/providers hitting your public endpoints directly.
2. **Dead Man's Switch ("Watchdog Alert")**:
   - Alerting engine sends a heartbeat every 1 minute to an external pager service (e.g., PagerDuty Dead Man's Snitch). If the monitoring system itself completely dies, the heartbeat stops and **on-call gets paged within 3 minutes**!
3. **Alert Deduplication & Grouping (Prevent Pager Storms!)**:
   - If a top-of-rack switch kills 40 servers, **Alertmanager** groups all 40 alerts by `(cluster, rack)` into **1 single actionable page** instead of waking on-call up with 40 simultaneous phone calls!
4. **HA Alerting Without Duplicate Pages**:
   - Run 2 Alerting/Alertmanager replicas in separate zones using a gossip protocol to deduplicate notifications so on-call gets 1 page normally, yet still gets paged if Zone A dies!

---

**Next**: [[case-study-realtime-feed]] | **Related**: [[observability-pillars]], [[debugging-production-systems]], [[nosql-and-specialized-stores]]
