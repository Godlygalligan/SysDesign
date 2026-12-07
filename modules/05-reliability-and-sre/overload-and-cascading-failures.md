# 5.2 Overload Protection & Cascading Failure Defense

#module-5 #sre #reliability #overload #rate-limiting

> **Learning Goal**: Understand how a minor slowdown snowballs into a total global outage (**cascading failure**), and master the 6 concrete architectural shields (Rate Limiting, Load Shedding, Adaptive Concurrency, Circuit Breakers, Bulkheads, Retry Budgets) that keep Google-scale systems standing under 10x overload.

---

## 1. Anatomy of a Cascading Failure (The Death Spiral)

A cascading failure happens when **positive feedback loops** turn a small partial fault into a total collapse — *even after the original trigger goes away!*

```mermaid
flowchart TD
    T["Trigger: 1 of 3 Zones Dies<br/>(or Slow DB Query Deployed)"] --> L["Remaining Servers Jump<br/>from 60% to 95% Load"]
    L --> Q["Queues Fill Up -> Latency Spikes<br/>(Little's Law!)"]
    Q --> TO["Upstream Callers Time Out<br/>& Retry Immediately!"]
    TO --> R["Effective Traffic Doubles/Triples<br/>(Retry Storm)"]
    R --> OOM["Servers Spend 100% CPU on GC /<br/>Expired Requests -> OOMKill!"]
    OOM -->|"Even Fewer Servers Left!"| L
```

**Notice the cruelest part**: Once you enter this death spiral, **even when traffic returns to normal**, the backlog of retries + cold restarts + slow health checks keeps the system dead until an SRE manually sheds traffic!

---

## 2. Rate Limiting (Protecting Against Abusive / Noisy Clients)

Rate limiting caps how many requests a specific client/tenant/API key can make over a window (returning **`429 Too Many Requests`** + `Retry-After` header).

### The 4 Core Rate Limiting Algorithms

| Algorithm | How It Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Token Bucket** *(Most Popular)* | Bucket holds max $B$ tokens; refills at steady rate $r$/sec. Each request consumes 1 token. | Allows controlled short **bursts** up to $B$ while capping long-term average $r$; tiny memory (2 numbers per key!). | Tuning burst size $B$ vs rate $r$. |
| **Leaky Bucket** | Requests enter a fixed-size FIFO queue and drain out at a **strictly constant** rate. | Smooths bursts into perfectly steady downstream traffic. | Bursts get delayed in queue or dropped; stale requests sit in queue. |
| **Fixed Window Counter** | Increment counter for bucket `floor(time / 60s)`. | Trivial to implement (`INCR` + `EXPIRE` in Redis). | **Boundary Spike Bug**: Client sends 100 reqs at `00:59` and 100 reqs at `01:01` → **2x limit in 2 seconds!** |
| **Sliding Window Log / Sliding Window Counter** | Tracks exact timestamps (Log) or weighted average of previous + current fixed window (Counter). | Eliminates boundary spike; Sliding Window Counter uses only 2 integers per user! | Log uses $O(\text{limit})$ RAM per user (expensive at high limits). |

*(Deep-dive architecture for scaling rate limiters globally is in [[case-study-distributed-rate-limiter]]!)*

---

## 3. Load Shedding (Protecting the Server Itself!)

**Crucial SRE Distinction**:
- **Rate Limiting** = *Per-client* quota ("User X can't exceed 100 RPS"). What if 1,000,000 legitimate users all send 1 RPS at the exact same second? Every client is within their rate limit, yet your server melts!
- **Load Shedding** = *Server-side self-defense*: When a server approaches saturation, it **intentionally rejects excess requests immediately (`503 Service Unavailable`)** so it continues serving 100% of its healthy capacity cleanly instead of crashing and serving 0%!

### Google-Grade Load Shedding Best Practices
1. **Criticality-Based Shedding (Priority Tiers)**: Tag every RPC with a criticality level:
   - `CRITICAL_PLUS` (auth, payments, checkout)
   - `CRITICAL` (core page read)
   - `SHEDDABLE_PLUS` (search autocomplete, recommendations)
   - `SHEDDABLE` (batch analytics, prefetching, background sync)
   When overloaded, **shed `SHEDDABLE` first** so users still complete checkouts cleanly!
2. **LIFO Queuing + Queue Timeouts (CoDel)**: When a short queue backs up, requests sitting at the front (FIFO) have often *already timed out* at the caller! Serving **LIFO (newest first)** and dropping anything queued longer than its remaining deadline maximizes *useful* work completed!
3. **Adaptive Concurrency Limits (Little's Law Auto-Tuning)**: Instead of guessing a static max concurrency (which goes stale when DB speed changes), libraries like Netflix Concurrency Limits / Envoy Adaptive Concurrency continuously measure baseline minimum latency ($RTT_{\text{min}}$) vs current latency ($RTT_{\text{now}}$) and dynamically shrink the concurrency cap the instant queuing starts (just like TCP Vegas/BBR congestion control!).

---

## 4. Circuit Breakers & Bulkheads

### Circuit Breaker (Fail Fast, Don't Wait 30 Seconds on a Dead Dependency)
```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : Error rate / timeouts exceed threshold
    Open --> HalfOpen : Cooldown timer expires (e.g., 30s)
    HalfOpen --> Closed : Trial probe requests succeed
    HalfOpen --> Open : Trial probe fails
```
- **Closed**: Normal traffic flows.
- **Open**: Dependency is known unhealthy → **fail fast in 0.1 ms** (return cached fallback or degraded response) instead of tying up worker threads waiting for 5-second timeouts!
- **Half-Open**: Allow a small trickle of probe requests through to test recovery without triggering a thundering herd.

### Bulkhead Pattern (Compartmentalization)
Named after watertight ship compartments: if one section floods, the whole ship doesn't sink!
- Give each downstream dependency (or high-risk tenant) its **own bounded thread pool / connection pool / worker queue**.
- If the slow `ImageResizeService` hangs, only the 20 threads allocated to `ImageResizeService` fill up — the remaining 180 threads serving `Checkout` and `Login` stay 100% unaffected!

---

## 5. Stopping Retry Storms (Client-Side Throttling)

Recall from [[latency-and-tail-engineering]]: retries without guardrails multiply outages!
1. **Client-Side Adaptive Throttling (Google SRE Book Ch. 21)**: Every client tracks its recent `requests` vs `accepts` for a backend. When the backend starts rejecting >50% of requests, the client **probabilistically drops requests locally before even sending them over the wire**, saving backend CPU from even parsing rejected packets!
2. **Retry Budgets**: Cap retries globally to **$\le 10\%$ of normal request volume** (and max 2–3 attempts, exponential backoff + full jitter, retry at **one layer only**).

---

## 6. Check Your Understanding

1. Explain the difference between **Rate Limiting** and **Load Shedding** — and give a real scenario where Rate Limiting passes every request yet the service still crashes without Load Shedding.
2. Why does a **Fixed Window** rate limiter allow a 2x burst right at the minute boundary, and how does **Sliding Window Counter** fix it in $O(1)$ memory?

---

**Next**: [[multi-region-and-disaster-recovery]] | **Related**: [[case-study-distributed-rate-limiter]], [[slis-slos-and-error-budgets]]
