# 4.3 Distributed Systems Primitives for L4 / L5

#module-4 #distributed-systems #consensus #l5

> **Learning Goal**: Build razor-sharp intuition for the core theoretical and practical mechanisms that keep distributed systems correct when networks partition, clocks drift, and servers crash.

You do not need to prove Paxos on a whiteboard for L4/L5 — **you DO need to know what guarantees these primitives provide, what they cost in latency/availability, and when to reach for them.**

---

## 1. CAP Theorem & PACELC (Stop Misquoting CAP!)

**CAP Theorem**: During a **Network Partition (P)** — which *will* happen in real networks (cut fiber, top-of-rack switch crash, GC pause) — a distributed datastore must choose between:
- **Consistency (C — Linearizability)**: Every read sees the most recent write or returns an error (refuse requests on the minority side of the partition).
- **Availability (A)**: Every non-failing node returns a non-error response (even if stale!).

**Why PACELC is More Useful in Interviews**: Networks are healthy 99.9% of the time! **PACELC** adds what happens when there is **no** partition:
- *If **P**artition, trade off **A**vailability vs **C**onsistency; **E**lse (normal operation!), trade off **L**atency vs **C**onsistency!*
  - **PA/EL** (DynamoDB eventual reads, Cassandra `ONE`): Low latency & always available, eventual consistency.
  - **PC/EC** (Spanner, ZooKeeper, etcd, Raft): Strong consistency always, pays consensus RTT latency even when healthy!

---

## 2. Consistency Models (Know the Spectrum!)

From **strongest (slowest/hardest)** to **weakest (fastest/most available)**:
1. **Linearizability (Strong Consistency)**: System behaves like a single copy of data; once a write completes, *every* subsequent read globally sees it immediately. (Required for: account balances, leader election, unique username locks, inventory seats.)
2. **Sequential / Causal Consistency**: Causally related events (e.g., a comment replying to a post) are seen in order by everyone, even if unrelated events appear in different orders.
3. **Read-Your-Own-Writes**: A user always sees their own updates immediately, even if other users see them 500 ms later.
4. **Eventual Consistency**: If writes stop, all replicas *eventually* converge. (Fine for: YouTube view counts, social likes, DNS propagation, analytics dashboards.)

---

## 3. Consensus, Leader Election & Split-Brain (Raft / Paxos / Chubby / etcd)

How do 5 servers agree on *who is the primary leader* or *which value committed* when any 2 servers might crash or lose network connectivity?

### Raft Intuition (Majority Quorum)
- Cluster has an odd number of nodes: **3 nodes** (tolerates 1 failure) or **5 nodes** (tolerates 2 failures).
- **Quorum** = $\lfloor N/2 \rfloor + 1$ (2 of 3, or 3 of 5).
- Every write goes to the **Leader**, who appends it to its log and replicates to followers. Once a **majority** confirm, the write is **committed**!
- **Why Majority Prevents Split-Brain**: If the network splits 5 nodes into `{A, B}` and `{C, D, E}`, only `{C, D, E}` has a majority (3/5) and can elect a leader and commit writes. `{A, B}` cannot reach quorum and stops accepting writes!

```mermaid
flowchart LR
    subgraph Minor["Minority Partition (2/5): CANNOT COMMIT"]
        N1["Node A"]
        N2["Node B"]
    end
    subgraph Major["Majority Partition (3/5): ELECTS LEADER & COMMITS"]
        N3["Node C (Leader)"] --> N4["Node D"]
        N3 --> N5["Node E"]
    end
    N2 x--x|"Network Cut"| N3
```

### The Distributed Lock & Fencing Token Trap (Classic L5 Signal!)
Suppose Worker 1 acquires a distributed lock (lease TTL = 10s) from Redis/etcd to write to a storage server.
1. Worker 1 hits a **15-second Stop-The-World GC pause** right before sending its write!
2. At $t = 10\text{ s}$, the lock expires; Worker 2 acquires the lock and writes cleanly.
3. At $t = 15\text{ s}$, Worker 1 wakes up, *still thinks it holds the lock*, and overwrites Worker 2's data!

**Fix — Fencing Tokens**: Every time the lock service (Chubby/ZooKeeper/etcd) grants a lock, it issues a **strictly monotonically increasing token number** (e.g., Token `33` to Worker 1, Token `34` to Worker 2). The storage server rejects any write with a token smaller than the highest token it has already seen (`33 < 34 → REJECT!`).

---

## 4. Leaderless Replication & Quorum Math ($R + W > N$)

Systems like DynamoDB and Cassandra replicate each key to $N$ nodes (typically $N = 3$) without a single leader:
- **$W$**: Number of nodes that must confirm a write.
- **$R$**: Number of nodes queried on a read (returning the newest timestamp/version).
- **Strong Overlap Condition**: If **$W + R > N$** (e.g., $N=3, W=2, R=2$), at least one node in the read set overlaps with the write set!
  - Fast reads, slower writes: $N=3, W=3, R=1$.
  - Fast writes, slower reads: $N=3, W=1, R=3$.
- **Background Healing**: **Read Repair** (client fixes stale replica when it detects an older version during a read) + **Anti-Entropy (Merkle Trees)** to sync diverged replicas.
- **Caution**: Even with $R + W > N$, sloppy quorums, concurrent write conflicts (Last-Write-Wins clock skew), or partial failures can violate strict linearizability!

---

## 5. Consistent Hashing & Virtual Nodes

Suppose you shard a cache across $N = 4$ Redis nodes using `hash(key) % 4`. If 1 node dies ($N = 3$), **`hash(key) % 3` remaps ~75% of ALL keys**, causing a massive cache miss storm!

### How Consistent Hashing Solves This
1. Hash both **server IDs** and **keys** onto a logical ring ($0$ to $2^{32} - 1$).
2. Each key is owned by the **first server clockwise** on the ring.
3. When a node is added or removed, **only $1/N$ of keys move** (those belonging to its immediate neighbor)!
4. **Virtual Nodes (Vnodes)**: Placing only 4 physical points on a ring creates uneven arc lengths (one server gets 45% of keys!) and dumps 100% of a dead node's load onto a *single* neighbor. By giving each physical server **100–200 virtual positions** around the ring:
   - Load distributes evenly (and bigger servers can hold more Vnodes!).
   - If 1 server dies, its keys spread smoothly across **all** remaining servers!

---

## 6. Clocks, Time & Distributed Transactions (2PC vs. Sagas)

### Never Trust Wall Clocks (`System.currentTimeMillis()`) for Ordering!
Physical quartz clocks drift and NTP jumps backward/forward by tens of milliseconds.
- **For durations/timeouts**: Always use **monotonic clocks** (`CLOCK_MONOTONIC` / `time.monotonic()`).
- **For distributed causality**: Use **Logical Clocks / Lamport Timestamps / Vector Clocks** or **Hybrid Logical Clocks (HLC)** (or Google's atomic-clock **TrueTime**).

### Multi-Service Transactions: 2PC vs. Sagas
When an action spans two separate databases (`Payment DB` + `Flight Booking DB`):
- **Two-Phase Commit (2PC)**: Coordinator asks all participants to `PREPARE` (locking rows!) → then `COMMIT`.
  - **Trade-off**: Strong atomicity, **but** blocking (if coordinator crashes mid-protocol, locks stay held!) and terrible cross-microservice latency/coupling. Used inside distributed DBs (Spanner), rarely across microservices.
- **Saga Pattern (Eventual Atomicity)**: Break the workflow into local ACID transactions chained by events/orchestrator. If Step 3 (`Reserve Hotel`) fails, execute explicit **Compensating Transactions** (`Refund Card`, `Cancel Flight`).
  - **Trade-off**: High availability and loose coupling, **but** lacks Isolation (users briefly see intermediate states) and requires careful idempotent compensation logic.

---

## 7. Check Your Understanding

1. Why do Raft/etcd clusters almost always have **3 or 5 nodes**, and almost never **4 nodes**? *(Hint: Compare how many node failures 3 nodes vs 4 nodes can tolerate before losing majority quorum!)*
2. Explain in 30 seconds why `Redis SETNX` alone is *not* a 100% safe lock for preventing duplicate financial ledger writes, and how a **Fencing Token** fixes it.

---

**Next**: Module 5 — [[slis-slos-and-error-budgets]] | **Related**: [[multi-region-and-disaster-recovery]], [[case-study-distributed-rate-limiter]]
