# 7.2 Observability at Scale & Production Debugging Playbook

#module-7 #observability #debugging #sre #l5

> **Learning Goal**: Avoid the observability traps that break production monitoring pipelines (high-cardinality explosions, naive trace sampling, alert fatigue, circular monitoring dependencies), and follow a crisp SRE triage mental model when debugging slow or failing distributed architectures.

---

## 1. The 4 Observability Traps at Scale (L5 Signal!)

### Trap 1: High-Cardinality Metric Explosion
Every unique combination of metric label values creates a **brand-new time series in RAM** inside your TSDB (Prometheus/Monarch).
- Safe labels (bounded): `status_code` (5 values), `region` (4 values), `endpoint` (20 values) → $5 \times 4 \times 20 = 400$ series.
- **Fatal mistake**: Putting `user_id`, `request_id`, `ip_address`, or raw `url_path` (`/users/12345`) as a **metric label** → 10 million unique series → **instantly OOMs your monitoring system!**
- **Rule**: High-cardinality IDs (`user_id`, `trace_id`, `order_id`) belong in **Traces and Logs**, **NEVER** in Metric labels!

### Trap 2: Head-Based vs. Tail-Based Trace Sampling
At 100,000 QPS, storing 100% of traces is wildly too expensive, so you sample (e.g., 1%).
- **Head-Based Sampling**: Decide randomly at the Edge whether to trace 1% of requests. Fast and simple, **but you throw away 99% of your rare 500 errors and p99.9 outliers!**
- **Tail-Based Sampling**: Buffer spans briefly (10–30s) in a Trace Collector tier; **keep 100% of error traces and slow (>500 ms) traces**, and randomly sample only 0.5% of boring fast `200 OK` traces!
  - *Trade-off*: Much higher signal for debugging, requires stateful collector routing by `trace_id` so all spans of a trace land on the same collector!

### Trap 3: Alert Fatigue (Paging on Causes Instead of Symptoms)
- **Bad Alert**: *"Host `app-42` CPU > 85% for 5 min"* → wakes up on-call at 3 AM when users aren't impacted at all (autoscaler handles it!).
- **Good Alert (Symptom-Based)**: *"Checkout 5xx error budget burning > 14.4x over 1h & 5m"* → directly reflects user pain! Keep cause metrics (CPU, disk IOPS, queue depth) on **dashboards** for diagnosis once paged!

### Trap 4: Circular Dependencies in Monitoring (Classic SRE Question!)
Never host your monitoring & alerting system **inside the exact same cluster, network, or database** as the production app it monitors! If `us-east` goes down and your alerting engine lives in `us-east`, you will get **zero pages during your worst outage**.
- **Fix**: Run independent **out-of-band external black-box probers** from multiple regions + an isolated monitoring stack + a "dead man's switch" watchdog alert!

---

## 2. Systematic SRE Debugging Flow (When Latency or Errors Spike)

When an interviewer says *"Great design — now imagine at 2 AM p99 latency jumps from 80 ms to 4 seconds. How do you debug it?"*, walk through this disciplined 5-step sequence:

```mermaid
flowchart TD
    S1["1. Scope & Mitigate First!<br/>Is it 1 endpoint, 1 zone, 1 tenant, or global?<br/>Did a deploy/config push happen 10 min ago? -> ROLLBACK!"] --> S2["2. Check Recent Changes & Dependencies<br/>Check deploy log, flag changes, traffic surge (RED metrics)"]
    S2 --> S3["3. Isolate the Bottleneck Hop<br/>Compare Edge vs App vs DB latency via Distributed Traces"]
    S3 --> S4["4. Check USE Saturation on Suspect Tier<br/>CPU throttling? GC pauses? DB connection pool full? Disk IOPS? NIC?"]
    S4 --> S5["5. Drill into Exact Cause<br/>EXPLAIN ANALYZE slow query, lock waits, hot key in Redis, continuous profiler"]
```

### Top 5 Real-World Root Causes of Sudden Latency Spikes
1. **Recent code/config push** (missing index, N+1 query loop, bad regex, disabled cache) → *Mitigate immediately via rollback!*
2. **Traffic spike or Hot Key** (viral event, bot attack, celebrity tenant hitting 1 shard) → *Rate limit / shed load / enable local cache.*
3. **Downstream saturation / Connection pool exhaustion** (slow DB locks filling app threads per Little's Law) → *Trip circuit breaker, kill rogue query, scale read replicas.*
4. **Garbage Collection / Compaction / CPU Throttling** (memory leak triggering full GC pauses or cgroup CFS quota throttling) → *Heap dump / profiler, raise limits, drain bad host.*
5. **Gray Failure / Partial Network Loss** (one flaky switch dropping 3% of packets → TCP retransmits spike p99 while health checks still pass!) → *Drain the suspect zone/host!*

---

## 3. Check Your Understanding

1. A developer adds `customer_email` as a label to `http_request_duration_seconds` in Prometheus so they can debug VIP users. What happens to the monitoring cluster within 10 minutes, and where should `customer_email` (or `customer_id`) have been recorded instead?
2. Why is **MITIGATE FIRST (rollback / drain / shed load)** more important than finding the exact root cause during a live P0 outage?

---

**Next**: Module 8 — [[nalsd-framework-playbook]] | **Related**: [[case-study-metrics-monitoring]], [[slis-slos-and-error-budgets]]
