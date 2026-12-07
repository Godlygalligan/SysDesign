# 7.1 Observability Pillars (Metrics, Logs, Traces & Profiling)

#module-7 #observability #sre #monitoring

> **Learning Goal**: Design systems that explain *what* is broken and *why* within minutes. Master the 3 classic pillars (Metrics, Structured Logs, Distributed Tracing) plus Continuous Profiling, and apply the RED and USE frameworks to every architecture you design.

> **Monitoring vs. Observability**: *Monitoring* tells you whether known failure modes are happening ("is p99 > 200 ms?"). *Observability* lets you ask **arbitrary new questions** about unknown failure modes in production without shipping new code!

---

## 1. The Four Signals & When to Use Each

| Signal | What It Captures | Best Used For | Storage Cost |
| :--- | :--- | :--- | :---: |
| **Metrics** (Prometheus, Google Monarch) | Aggregated numeric time-series `(name, labels, ts, value)` | Dashboards, **SLI/SLO burn-rate alerting**, trend & capacity planning | **Low** (cheap to query across years) |
| **Structured Logs** (JSON logs → Cloud Logging / Loki / ELK) | Discrete timestamped events with rich context | Auditing, exact stack traces, debugging specific failed request payloads | **High** (volume grows linearly with QPS!) |
| **Distributed Traces** (OpenTelemetry, Google Dapper, Jaeger) | End-to-end causal waterfall of spans across microservices for 1 request | Finding *which* downstream hop, lock, or N+1 query caused a p99 latency spike! | **Medium** (controlled via sampling) |
| **Continuous Profiling** (Cloud Profiler, Pyroscope, eBPF) | Low-overhead (~1% CPU) flamegraphs of CPU, heap allocations, mutex locks in prod | Finding exact hot functions, memory leaks, and GC bottlenecks at scale | **Low** |

```mermaid
flowchart LR
    Alert["1. Metric Alert Fires<br/>(Checkout p99 > 500ms)"] --> Trace["2. Inspect Slow Traces<br/>(Span shows Inventory DB took 460ms)"]
    Trace --> Log["3. Filter Structured Logs by trace_id<br/>(Lock wait timeout on SKU #991)"]
    Log --> Prof["4. Check Continuous Profiler<br/>(Confirm CPU/Lock hotspot)"]
```

---

## 2. Metrics Mastery: Types, RED & USE Frameworks

### Metric Types (Know Why Histograms Beat Averages!)
- **Counter**: Monotonically increasing integer (`http_requests_total`, `errors_total`). Always query using `rate()`.
- **Gauge**: Point-in-time snapshot that goes up or down (`active_db_connections`, `queue_depth`, `memory_bytes`).
- **Histogram**: Buckets observations (`<10ms`, `<50ms`, `<200ms`, `<1s`) so you can **aggregate percentiles (p50/p95/p99) accurately across 500 pods!** *(You can NEVER average pre-computed p99s across servers — mathematically invalid! Histograms are mergeable!)*

### Two Frameworks to Name in Every Interview
1. **RED Method (For Request-Driven Microservices & APIs)** — *User-facing symptoms*:
   - **R**ate (requests/sec)
   - **E**rrors (failed requests/sec, split by 4xx vs 5xx)
   - **D**uration (latency histogram: p50, p95, p99)
2. **USE Method (For Infrastructure Resources: CPU, RAM, Disk, NIC, Connection Pools)** — *Resource causes*:
   - **U**tilization (% busy)
   - **S**aturation (queue length / waiting threads / dropped packets)
   - **E**rrors (hardware/I/O/OOM errors)

### Google's Four Golden Signals (SRE Book)
**Latency**, **Traffic**, **Errors**, and **Saturation** (essentially RED + Saturation!).

---

## 3. Distributed Tracing & Context Propagation (OpenTelemetry / Dapper)

When 1 user request fans out across 15 microservices, how do you stitch logs and timing together?
1. Edge Proxy generates a globally unique `trace_id` and injects standard **W3C Trace Context** HTTP/gRPC headers (`traceparent: 00-<trace_id>-<span_id>-01`).
2. Every downstream microservice propagates `traceparent` to all outgoing RPCs and async queue messages, recording its own **Span** (`start_ts`, `duration`, `parent_span_id`, `status`, `attributes`).
3. Structured logs automatically include `trace_id` so one click jumps from a slow trace span directly to the exact error log line!

```mermaid
gantt
    title Example Distributed Trace Waterfall (Total = 185 ms)
    dateFormat x
    axisFormat %L ms
    section Edge
    API Gateway (185ms)         :a1, 0, 185
    section Services
    Auth Service (15ms)         :a2, 5, 20
    Order Service (160ms)       :a3, 20, 180
    Redis Cache Miss (2ms)      :a4, 25, 27
    Postgres Query (120ms!)     :crit, a5, 28, 148
    Inventory RPC (25ms)        :a6, 150, 175
```
*In 2 seconds, this trace proves the slowdown isn't Auth, Redis, or Inventory — it's a 120 ms Postgres query inside Order Service!*

---

## 4. Structured Logging Best Practices

- **Log JSON, not unstructured strings**: `{"ts":"...","level":"ERROR","trace_id":"abc","service":"order","order_id":"99","err":"db_timeout"}` — enables instant structured filtering without fragile regexes.
- **Never log at `DEBUG` in high-QPS production**: Logging 1 KB per request at 100,000 QPS = **100 MB/s = 8.6 TB/day** of logs (more expensive than your actual app servers and can fill disk / saturate CPU!).
- **Strict PII Scrubbing**: Redact `Authorization` headers, cookies, passwords, credit cards, and emails at the logging middleware layer before bytes ever leave the process!

---

## 5. Check Your Understanding

1. Why is taking the mean of `p99_latency` reported by 50 separate pods mathematically wrong, and what metric type fixes it?
2. You are asked to design observability for a new Checkout API in the last 3 minutes of an interview. Name the exact metrics (RED + USE), trace integration, and top 2 paging alerts you would set up.

---

**Next**: [[debugging-production-systems]] | **Related**: [[slis-slos-and-error-budgets]], [[case-study-metrics-monitoring]]
