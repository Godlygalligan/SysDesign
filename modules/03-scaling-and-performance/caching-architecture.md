# 3.2 Caching Architecture & Cache Failure Modes

#module-3 #caching #performance #reliability

> **Learning Goal**: Design multi-layer caching architectures, pick the right read/write caching pattern and eviction policy, choose between Redis and Memcached, and defend against the 4 catastrophic cache failure modes that take down real production sites.

---

## 1. Multi-Layer Caching Hierarchy

Caching trades **memory and freshness (consistency)** for **massive latency reduction and DB offload**. Look for caching opportunities at every layer:

```mermaid
flowchart LR
    B["1. Browser / Client Cache<br/>(0 ms network)"] --> CDN["2. CDN / Edge Cache<br/>(10–20 ms)"]
    CDN --> AppL1["3. In-Process Local Cache<br/>(0.01 ms, Tiny RAM)"]
    AppL1 --> Dist["4. Distributed Cache<br/>(Redis/Memcached, 0.5–1 ms)"]
    Dist --> DB["5. Database Buffer Pool + Disk<br/>(2–20 ms)"]
```

> **In-Process (Local) vs. Distributed Cache**:
> - **In-Process (e.g., Guava/Caffeine in app RAM)**: Zero network hops (~100 ns!). Best for tiny, rarely changing hot keys (feature flags, exchange rates, celebrity profiles). Downside: each app replica has its own copy → harder invalidation and memory duplicated $N$ times.
> - **Distributed (Redis / Memcached)**: Shared across all app replicas (~0.5–1 ms LAN RTT), scales horizontally to terabytes of RAM, single place to invalidate.

---

## 2. Caching Read & Write Patterns

### 1. Cache-Aside (Lazy Loading) — *The Default Workhorse (90% of Web Apps)*
- **Read**: App checks Cache → if HIT, return; if MISS, read DB → write to Cache with TTL → return.
- **Write**: App writes to DB → **deletes (invalidates)** the key in Cache.
- **Why Delete Instead of Update Cache on Write?**
  - Two concurrent writes (`W1`, `W2`) can update the DB in order `W1 → W2`, yet race to update the cache in reverse order `W2 → W1`, leaving stale `W1` stuck in cache! Deleting the key reduces race windows and avoids caching data that is never read again.
- **Pros**: Resilient to cache outage (falls back to DB, assuming DB can survive the load!), only caches actually requested data.
- **Cons**: Cold miss penalty (3 hops: cache miss + DB read + cache set); brief staleness window possible.

### 2. Read-Through / Write-Through
- App talks *only* to the Cache abstraction; the Cache itself synchronously reads from or writes to the DB.
- **Pros**: Simplifies app code; Write-Through keeps cache always warm and consistent with DB.
- **Cons**: Higher write latency (must write to both Cache + DB); caches infrequently read writes.

### 3. Write-Behind (Write-Back)
- App writes to Cache and returns `200 OK` immediately; Cache asynchronously flushes batched writes to DB later.
- **Pros**: Blazing write throughput, coalesces rapid updates to the same key (e.g., view counters, live game scores).
- **Cons**: **Data loss risk** if the cache node crashes before flushing! Never use for financial balances or orders.

---

## 3. Eviction Policies & Expiration

Memory is finite. Always set a **TTL (Time-To-Live)** *and* configure an eviction policy (`maxmemory-policy`):
- **LRU (Least Recently Used)**: Evicts item untouched the longest. Great general default.
- **LFU (Least Frequently Used / W-TinyLFU)**: Evicts items with lowest access frequency. Much better than LRU when a one-time batch scan sweeps through keys and would otherwise flush your entire hot working set!
- **TTL Jitter (Mandatory SRE Habit!)**: Never set an exact `TTL = 3600s` on 100,000 keys loaded at startup — add random jitter (`3600 + rand(0, 300)`) so they don't all expire at the exact same second!

---

## 4. Redis vs. Memcached (Classic Interview Comparison)

| Dimension | Memcached | Redis / Valkey |
| :--- | :--- | :--- |
| **Data Structures** | Simple Strings (key → raw bytes) | Rich structures: Strings, Hashes, Lists, Sets, **Sorted Sets (Leaderboards)**, Streams, Bitmaps, HyperLogLog |
| **Threading** | Multi-threaded (scales cleanly across CPU cores on one box) | Single-threaded command execution (multi-threaded network I/O) — **atomic operations & Lua scripts**, but 1 slow `KEYS *` command blocks everyone! |
| **Persistence & Replication** | None (pure volatile cache) | Optional RDB snapshots, AOF logs, Primary-Replica replication, Redis Cluster sharding |
| **Memory Efficiency** | Very clean slab allocator for small static KVs | Slightly more overhead, but rich structures save client round trips |
| **When to Pick** | Pure, dead-simple, ultra-high-throughput stateless caching | Rate limiters, leaderboards, sessions, distributed locks, atomic counters, pub/sub, general caching |

---

## 5. The 4 Catastrophic Cache Failure Modes (L4/L5 Must-Know!)

Every interviewer *will* probe how your caching layer breaks under stress. Memorize these four and their exact fixes:

```mermaid
flowchart TD
    F1["1. Cache Stampede<br/>(Thundering Herd)"] --> M1["Fix: Singleflight / Request Coalescing,<br/>Mutex Lock, Early Probabilistic Refresh"]
    F2["2. Hot Key<br/>(Celebrity Skew)"] --> M2["Fix: Local In-Process L1 Cache,<br/>Key Salting (key#0..key#9), Read Replicas"]
    F3["3. Cache Penetration<br/>(Non-Existent Keys)"] --> M3["Fix: Cache Null/404 Sentinel (Short TTL),<br/>Bloom Filter in Front of DB"]
    F4["4. Cache Avalanche<br/>(Mass Expiry / Cluster Outage)"] --> M4["Fix: TTL Jitter, Circuit Breaker + Load Shedding,<br/>Serve Stale / Multi-AZ Replicas"]
```

### 1. Cache Stampede (Thundering Herd)
- **What happens**: A super-hot key (`homepage_feed`) expires at 12:00:00. Within 10 ms, 5,000 concurrent requests get a cache miss and **all 5,000 slam the database with the exact same heavy query**, killing the DB.
- **Fixes**:
  - **Request Coalescing (`singleflight`) / Distributed Lease**: Only 1 request queries the DB; the other 4,999 wait a few milliseconds and share its result.
  - **Probabilistic Early Expiration (PER / XFetch)** or background refresh: Refresh hot keys *before* their TTL actually hits zero.

### 2. Hot Key (Partition Skew)
- **What happens**: Your Redis Cluster has 50 shards, so capacity is 5M QPS — **but** Taylor Swift posts a photo, and 500,000 QPS all hash to **Shard #17**, melting that single shard's CPU/NIC while the other 49 shards sit at 2%!
- **Fixes**:
  - **Local L1 in-process cache** on each app server with a short 5–10s TTL (absorbs 99% of hot reads locally!).
  - **Key Duplication / Salting**: Write `post:999#0` through `post:999#9` across 10 shards; readers pick a random suffix `0..9`. (Trades 10x write amplification for 10x read fan-out.)
  - **Dedicated Read Replicas** for the hot shard.

### 3. Cache Penetration (Non-Existent Key Attack)
- **What happens**: An attacker (or bug) requests millions of random invalid IDs (`GET /users/999999999`). Every request misses the cache and hits the DB — cache hit rate drops to 0%!
- **Fixes**:
  - **Negative Caching**: Cache `"NOT_FOUND"` for missing keys with a short TTL (e.g., 30–60s).
  - **Bloom Filter**: Space-efficient probabilistic structure in memory that instantly says *"definitely does not exist"* with zero DB queries (small configurable false-positive rate, zero false negatives).

### 4. Cache Avalanche (Mass Expiry or Full Cache Cluster Death)
- **What happens**: Either 1M keys expire simultaneously (no TTL jitter), OR your Redis cluster loses power. Instantly, DB traffic jumps **20x** (from 5% cache-miss rate to 100% miss rate!) and the DB collapses.
- **Fixes**:
  - **TTL Jitter** on every key.
  - **SRE Cold-Cache Rule**: Always know your **DB survival ceiling**! If your DB cannot handle 100% cache-miss load, you **must** have **rate limiting / load shedding** in front of the DB + **multi-AZ cache replicas** + **cache warming** before shifting traffic to a new region!

---

## 6. Check Your Understanding

1. Your service gets 100,000 QPS with a **98% cache hit rate**, so your database handles 2,000 QPS comfortably. Your cache hit rate drops slightly from **98% to 90%**. By what **factor** did your database load just multiply? *(Answer: From 2% to 10% = **5x increase** to 10,000 QPS! Small drops in high hit rates cause huge backend amplification!)*
2. Why can running `KEYS user:*` in production Redis cause a site-wide outage?

---

**Next**: [[async-messaging-and-queues]] | **Related**: [[cdn-and-edge-caching]], [[case-study-distributed-rate-limiter]]
