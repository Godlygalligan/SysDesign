# 4.1 Relational Databases Internals & Scaling at Web Scale

#module-4 #data #sql #sharding #spanner

> **Learning Goal**: Understand how PostgreSQL/MySQL work under the hood (WAL, B+Trees, MVCC, connection limits) and master the exact scaling ladder from 1 SQL server → read replicas → connection pooling → vertical partitioning → horizontal sharding → globally distributed NewSQL (Google Spanner).

---

## 1. How a Relational Database Works Internally (The 4 Things Every SRE Needs)

1. **Write-Ahead Log (WAL)**: Before modifying data pages on disk, the DB appends changes sequentially to the WAL and calls `fsync()`. Sequential disk writes are 100x faster than random seeks, and the WAL guarantees **Durability** across crashes (and powers replication!).
2. **B+Tree Indexes**: Relational DBs store tables and indexes as balanced **B+Trees** (~3–4 levels deep even for 100 million rows → 3–4 disk/RAM page reads = $O(\log N)$).
   - **Composite Index Rule (Leftmost Prefix)**: An index on `(user_id, created_at)` speeds up `WHERE user_id = ?` and `WHERE user_id = ? ORDER BY created_at`, but is **useless** for `WHERE created_at > ?` alone!
   - **Index Trade-Off**: Indexes speed up reads dramatically, **but slow down writes** (every `INSERT`/`UPDATE` must update every index) and consume extra RAM/disk.
3. **ACID & MVCC (Multi-Version Concurrency Control)**:
   - Instead of blocking readers while a writer updates a row, Postgres/MySQL keep multiple row versions (**MVCC**) so **readers never block writers, and writers never block readers**!
   - **SRE Gotcha (Vacuum / Table Bloat)**: Old dead row versions must be cleaned up (`autovacuum` in Postgres). A forgotten long-running open transaction (`IDLE IN TRANSACTION` for 6 hours) prevents vacuuming, bloats the table, and degrades queries across the entire database!
4. **Connection Overhead**: Each PostgreSQL connection spawns a separate OS process (~5–10 MB RAM + lock contention). Opening 5,000 direct app connections will crash Postgres!
   - **Mandatory Fix**: Place a **Connection Pooler** (e.g., **PgBouncer** in transaction pooling mode, or Cloud SQL Auth Proxy) between stateless app pods and the database so 5,000 app sockets multiplex over ~100–300 actual DB connections.

---

## 2. The SQL Scaling Ladder (Use in Exact Order!)

Never jump straight to sharding in an interview! Climb this ladder deliberately as your math justifies each step:

```mermaid
flowchart TD
    S1["1. Query Optimization & Indexing<br/>(EXPLAIN ANALYZE, Composite/Covering Indexes)"] --> S2["2. Vertical Scaling + Connection Pooling<br/>(Bigger CPU/RAM/NVMe + PgBouncer)"]
    S2 --> S3["3. Caching Layer<br/>(Redis/Memcached offloads 80–95% reads)"]
    S3 --> S4["4. Read Replicas<br/>(Scale read QPS horizontally)"]
    S4 --> S5["5. Vertical Partitioning (Federation)<br/>(Split Users DB, Orders DB, Analytics DB)"]
    S5 --> S6["6. Horizontal Sharding / NewSQL<br/>(Partition rows across N DB clusters or use Spanner)"]
```

---

## 3. Read Replicas & The Replication Lag Trap

Most web apps are **read-heavy (10:1 to 100:1 reads-to-writes)**.
- **How it works**: All writes go to the **Primary**; the Primary streams its WAL asynchronously to $N$ **Read Replicas**; app routes read queries to replicas.
- **Sync vs. Async Replication**:
  - **Asynchronous (Default)**: Primary commits immediately without waiting for replicas → lowest write latency, **but** risks small data loss ($RPO > 0$) if Primary explodes before shipping its last WAL bytes, AND creates **Replication Lag** (milliseconds normally, seconds/minutes under heavy batch writes!).
  - **Synchronous (Semi-Sync)**: Primary waits for at least 1 replica to confirm WAL receipt before returning `OK` → $RPO = 0$, **but** adds 1 network RTT to every write and stalls writes if the sync replica dies!

### The "Read-Your-Own-Writes" Bug (Classic L4/L5 Interview Probe!)
A user updates their profile picture (`POST /profile` → Primary), the browser immediately refreshes (`GET /profile` → Read Replica lagging by 800 ms), and the user sees their **old picture**!
- **Fixes**:
  1. **Route user's own recent reads to Primary** (e.g., set a `last_write_ts` cookie/Redis marker: if user wrote within the last 5 seconds, read from Primary).
  2. **Causal / LSN Tracking**: Return the WAL Log Sequence Number (LSN) on write; replica waits briefly until its applied LSN $\ge$ required LSN (or fall back to Primary).
  3. **Read from Primary for critical mutable flows** (checkout, password change), replicas for feeds/catalogs/analytics.

---

## 4. Horizontal Sharding (Partitioning Rows Across Machines)

When a single Primary exceeds **~10k–20k writes/sec** or **terabytes of hot working set**, you split rows horizontally across $K$ independent database shards.

### Choosing a Shard Key (The Most Important Decision!)
A good shard key has **high cardinality**, **even write distribution**, and **aligns with your primary query pattern**!

| Sharding Strategy | How It Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Range Sharding** (e.g., `created_at` or `A-M / N-Z`) | Contiguous key ranges per shard | Fast range queries (`BETWEEN`) | **Severe write hot-spotting!** (All "today's" inserts hit the single latest time shard!) |
| **Hash Sharding** (e.g., `hash(user_id) % N` or [[distributed-systems-primitives|Consistent Hashing]]) | Uniformly hashes key across shards | Even distribution, avoids time hot spots | Range queries require **scatter-gather** across *all* shards! |
| **Directory / Lookup Sharding** | Central lookup table maps `tenant_id → shard_id` | Flexible (can move big enterprise tenants to dedicated shards) | Lookup service becomes an extra hop & potential SPOF (must cache heavily!) |

### The 4 Hard Costs of Sharding (Always Mention in Interviews!)
1. **Cross-Shard Joins & Transactions**: You lose simple SQL `JOIN`s and ACID transactions across shards (must denormalize data or use [[distributed-systems-primitives|Sagas / 2PC]]).
2. **Global Secondary Indexes**: If sharded by `user_id`, looking up a user by `email` requires either scatter-gathering all shards or maintaining a separate lookup table/index sharded by `email`.
3. **Celebrity / Hot Shard Problem**: Even with `hash(user_id)`, a giant enterprise tenant or celebrity still melts 1 shard → solve with compound keys / salting or tenant isolation.
4. **Resharding**: Growing from 8 shards to 16 shards requires live data migration (use **virtual shards / logical buckets**, e.g., 1,024 logical shards mapped onto 8 physical servers, like **Vitess**, so you move whole buckets cleanly without rehashing every row!).

---

## 5. Globally Distributed NewSQL (Google Spanner Mental Model)

At Google, **Cloud Spanner** (and open-source inspired systems like CockroachDB / TiDB) eliminates manual sharding while preserving SQL + ACID:
- Automatically splits tables into **Splits (Ranges)** and replicates each split across zones/regions using **Paxos / Raft consensus**.
- Uses **TrueTime** (atomic clocks + GPS receivers in Google datacenters with bounded clock uncertainty $\epsilon < 7\text{ ms}$) to achieve **External Consistency (Strict Serializability)** globally — allowing lock-free, globally consistent snapshot reads from local replicas!
- **Trade-off**: Write latency pays cross-zone/cross-region Paxos RTT + TrueTime commit-wait (~10–15 ms regional, ~80–150 ms multi-region) and costs more than a single Postgres node. Don't use Spanner if a single regional Postgres covers your needs for 5 years!

---

## 6. Check Your Understanding

1. You shard a multi-tenant SaaS app by `org_id`. Most orgs have 50 users, but Enterprise Corp has 2,000,000 users and generates 40% of all DB writes. What happens to your cluster and how do you fix it?
2. Why does adding 10 indexes to a write-heavy `events` table make `INSERT` latency spike dramatically?

---

**Next**: [[nosql-and-specialized-stores]] | **Related**: [[distributed-systems-primitives]], [[safe-rollouts-and-operations]]
