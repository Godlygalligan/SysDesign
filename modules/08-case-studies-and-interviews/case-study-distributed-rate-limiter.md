# 8.3 Case Study 2: Distributed Global Rate Limiter

#module-8 #case-study #nalsd #rate-limiting #distributed-systems

> **Difficulty**: Strong L4 / Low L5 (classic SRE & Infrastructure Systems interview testing atomicity, sub-millisecond latency overhead, multi-region consistency vs. latency, and fail-open/fail-closed trade-offs).

---

## Phase 1: Requirements, SLOs & Estimation Math

### Functional Scope
1. Enforce configurable rate limit rules per `client_id` / `api_key` / `ip` / `endpoint` (e.g., `100 req/min` on `/v1/login`, `10,000 req/min` on `/v1/search`).
2. Return `ALLOW` or `DENY` (`429 Too Many Requests`) along with standard headers (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `Retry-After`).
3. Dynamic rule updates propagated globally within **< 30 seconds** (no service restart).

### Non-Functional SLOs
- **Latency Overhead**: **< 2 ms p99** added to every API call! (Sits on the **hot path** of *every* single request!)
- **Availability**: **99.99%** — the rate limiter must NEVER be a single point of failure that takes down the API it is supposed to protect!
- **Accuracy**: High precision within a region; **bounded slight over-admission (e.g., 1–5%)** acceptable globally in exchange for zero cross-continent RTTs!

### Back-of-the-Envelope Math
- **Scale**: **1,000,000 API requests/sec** globally across 4 regions (~250k RPS/region).
- **Active Keys**: 50M active `user_id / ip` buckets at any time.
- **Memory per Key** (Token Bucket or Sliding Window Counter): Key (~40 B) + tokens (8 B) + last_refill_ts (8 B) + Redis overhead (~64 B) $\approx \mathbf{120\text{ Bytes/key}}$.
- **Total RAM**: $50\text{M} \times 120\text{ B} = \mathbf{6\text{ GB}}$ total RAM!
- **Throughput Math**: 1 Redis shard handles ~80k–100k Lua ops/sec safely. At 250k RPS/region (500k peak), we need **~8–10 Redis shards per region** (easily fits in RAM — CPU/network PPS is the bottleneck, not memory!).

---

## Phase 2: Where Does It Live & High-Level Architecture

**Placement**: As a **middleware/filter inside the L7 API Gateway / Envoy Sidecar** (NEVER inside every backend app's business logic!).

```mermaid
flowchart LR
    Client["Clients"] --> GW["API Gateway / Envoy Fleet<br/>(Local Rule Cache + Local Quota Batch)"]
    GW -->|"Fast Path: Local RAM Token Check<br/>(0.01 ms)"| Backend["Upstream API Services"]
    GW <-->|"Async / Batched Quota Sync (gRPC)"| RL["Stateless Rate Limiter Service"]
    RL <-->|"Atomic Lua Script (0.5 ms)"| Redis[("Regional Redis Cluster<br/>Sharded by client_key")]
    Admin["Admin / Config UI"] --> ConfigDB[("Config Store (Spanner/etcd)")]
    ConfigDB -->|"Push / Watch Stream (xDS)"| GW
    ConfigDB -->|"Push / Watch"| RL
```

---

## Phase 3: Deep Dives & Scaling Bottlenecks

### Deep Dive 1: Algorithm Choice & Redis Atomicity (Preventing Race Conditions!)
- **Algorithm**: **Token Bucket** (allows controlled short bursts, $O(1)$ RAM = 2 numbers) or **Sliding Window Counter** (prevents fixed-window 2x boundary spikes, $O(1)$ RAM).
- **The Concurrency Race Condition**:
  If App 1 and App 2 both run `GET tokens` (both read `1`) → both compute `1 - 1 = 0` → both run `SET tokens 0` → **both allow the request** when only 1 token remained!
- **Fix — Single Atomic Redis Lua Script**:
  Because Redis executes Lua scripts atomically on its single command thread, `read → refill → check → decrement → set TTL` happens with **zero race conditions** in **1 single network RTT (~0.5 ms)**!

```lua
-- Simplified Atomic Token Bucket in Redis Lua
local key = KEYS[1]
local capacity = tonumber(ARGV[1])
local refill_rate = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local data = redis.call("HMGET", key, "tokens", "ts")
local tokens = tonumber(data[1]) or capacity
local last_ts = tonumber(data[2]) or now
tokens = math.min(capacity, tokens + (now - last_ts) * refill_rate)
if tokens >= 1 then
  redis.call("HMSET", key, "tokens", tokens - 1, "ts", now)
  redis.call("EXPIRE", key, math.ceil(capacity / refill_rate) * 2)
  return {1, math.floor(tokens - 1)}
else
  return {0, 0}
end
```

### Deep Dive 2: Scaling to 1M+ RPS Without Melting Redis — Local Quota Leasing (L5 Gold!)
Calling Redis synchronously on every single request for a giant enterprise client doing **50,000 RPS** creates a **Hot Key** on 1 Redis shard!
- **Fix — Local Token Batching / Quota Leasing (used by Google's Global Quota System / Envoy)**:
  1. Instead of requesting **1 token** from Redis per request, each API Gateway pod requests a **batch lease of $K$ tokens** (e.g., 50 tokens valid for 1s) from Redis and caches them in **local RAM**.
  2. The next 50 requests are approved in **100 nanoseconds** with **zero network calls** — slashing Redis QPS by **50x**!
  3. **Trade-off**: Slightly coarser accuracy for tiny limits (for strict low limits like `5 login attempts/min`, bypass batching and check Redis directly!).

### Deep Dive 3: Multi-Region Global Limits (Speed of Light vs. Accuracy!)
Suppose a user has a global limit of `1,000 req/min` and sends traffic to both `us-east` and `europe-west` simultaneously.
- **Bad**: Synchronous cross-region Redis/Spanner check → adds **100 ms RTT** to every API call (violates our `< 2 ms` SLO!).
- **L5 Solution — Regional Quota Allocation + Async Gossip/Rebalancing**:
  1. Each region enforces limits against its **local regional Redis** (< 1 ms).
  2. A background **Global Quota Coordinator** aggregates usage counters across regions every **1–5 seconds** via Kafka/gRPC and dynamically splits each tenant's global budget across regions proportional to where traffic is actually landing (e.g., 70% US, 30% EU).
  3. **Trade-off**: During a sudden cross-region switch, a user might briefly exceed their global quota by ~5% for 2 seconds — completely acceptable to preserve `< 2 ms` latency and 99.99% availability!

---

## Phase 4: Failure Modes, Security & Observability

### The Crucial SRE Question: Fail-Open vs. Fail-Closed?
What happens if the regional Redis cluster becomes completely unreachable?
- **Fail-Open (Allow traffic through — with local fallback!)**: Best for general user-facing APIs (search, catalog) so a rate-limiter outage doesn't cause a total site outage! **Critical refinement**: Don't fail *completely* open — fall back to a **per-pod in-memory emergency rate limit** (e.g., `rule_limit / num_pods * 1.5`) inside Envoy/Gateway so you still block abusive bots during a Redis outage!
- **Fail-Closed (Reject traffic)**: Required *only* for high-security or high-cost endpoints (e.g., password login brute-force protection, SMS OTP sending that costs \$0.05/message, LLM billing quotas).
- Make `fail_mode: OPEN | CLOSED | LOCAL_FALLBACK` configurable **per rule**!

### Security & Edge Cases
- **Header Spoofing**: Never trust raw `X-Forwarded-For` blindly — attackers will spoof random IPs on every request to bypass IP limits! Strip untrusted headers at the outermost trusted Edge proxy and append the real TCP peer IP.
- **Shared NAT / Corporate Proxies**: Don't rate-limit authenticated APIs solely by IP (an entire university or office shares 1 NAT IP!). Rate-limit by authenticated `user_id / api_key` when logged in, and IP + TLS fingerprint only for unauthenticated endpoints.

### Observability
- **Metrics**: Rate-limiter check latency (p50/p99), Redis error rate, fallback-mode activation gauge, `429` rejections broken down by `rule_id` (NEVER by raw `ip` or `user_id` — high cardinality!).
- **Shadow / Dry-Run Mode**: Before activating a strict new rule, deploy it in `SHADOW` mode for 24 hours (logs what *would* have been blocked without returning `429`) so a typo (`10 req/min` instead of `10,000 req/min`) never blocks legitimate production users!

---

**Next**: [[case-study-global-media-platform]] | **Related**: [[overload-and-cascading-failures]], [[caching-architecture]]
