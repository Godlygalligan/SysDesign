# 5.3 High Availability, Multi-Region & Disaster Recovery

#module-5 #sre #multi-region #disaster-recovery #l5

> **Learning Goal**: Design systems that survive anything from a single server crash to an entire regional cloud outage. Master RPO/RTO trade-offs, Active-Passive vs. Active-Active topologies, Cell-Based Architecture, Shuffle Sharding, and Disaster Recovery Testing (DiRT).

---

## 1. Failure Domains: Knowing What Fails Together

Always map your **blast radius** across nested failure domains:
1. **Process / Host** (crashes hourly across large fleets)
2. **Rack / Power Distribution Unit (PDU) / Top-of-Rack Switch** (fails weekly/monthly)
3. **Availability Zone (AZ / Datacenter Cluster)** — independent power, cooling, network (fails yearly)
4. **Region (Metro Area)** — shared control plane, regional fiber, power grid, regional config push (rare, high impact)
5. **Global Control Plane / Bad Config Push** — **the #1 cause of global outages!** Multi-region replication *cannot* save you if you push a broken regex or bad DB migration to every region at the exact same second!

---

## 2. RPO & RTO: The Two Numbers That Define Disaster Recovery

- **RPO (Recovery Point Objective)**: Maximum acceptable **data loss** measured in time (*"How far back in time can we lose writes?"*).
  - $RPO = 0$ requires synchronous multi-zone/multi-region replication (costs write latency!).
  - $RPO = 5\text{ minutes}$ allows asynchronous WAL replication or frequent snapshots (low write latency!).
- **RTO (Recovery Time Objective)**: Maximum acceptable **downtime** until service is restored (*"How fast must we be back online?"*).

| DR Strategy | Typical RPO | Typical RTO | Cost | Architecture |
| :--- | :--- | :--- | :---: | :--- |
| **Backup & Restore** | Hours (last snapshot) | Hours | $ | Cold backups in cross-region GCS/S3 |
| **Pilot Light** | Seconds–Minutes | 15–60 min | $$ | Core DB asynchronously replicated to Region B; compute scaled to 0 until disaster |
| **Warm Standby (Active-Passive)** | Seconds (async) or 0 (sync) | 1–10 min | $$$ | Scaled-down copy always running in Region B; scale up & shift DNS/traffic on failover |
| **Multi-Region Active-Active** | 0 (Spanner) or Seconds (conflict-resolved) | **Seconds** (automated edge reroute) | $$$$ | Both regions serve live traffic simultaneously; each sized with headroom to absorb failover! |

---

## 3. Multi-Region Topologies: Active-Passive vs. Active-Active

```mermaid
flowchart TB
    Edge["Global Edge / Anycast / GSLB"]
    subgraph R1["Region A (US-East)"]
        A1["App Tier A"] --> DB1[("DB Primary / Spanner Split")]
    end
    subgraph R2["Region B (US-West)"]
        A2["App Tier B"] --> DB2[("DB Replica / Spanner Split")]
    end
    Edge -->|"50% Traffic"| A1
    Edge -->|"50% Traffic"| A2
    DB1 <-->|"Cross-Region Replication<br/>(65 ms RTT)"| DB2
```

### The Hard Problem in Multi-Region Active-Active: **Writes!**
Serving stateless compute Active-Active is easy. Serving **mutable data** Active-Active across regions hits the speed of light (~65–150 ms RTT):
1. **Home-Region (Geo-Pinned) Data**: User Alice lives in Europe → her data's Primary lives in `europe-west` (also satisfies **GDPR data residency**!). Reads/writes in Europe are 10 ms; if `europe-west` dies, promote async replica in `europe-north`.
2. **Global Strongly Consistent DB (Spanner / CockroachDB)**: Paxos/Raft consensus across 3+ regions gives $RPO = 0$ and automatic failover, paying ~80–150 ms per write and local ~5 ms stale/consistent reads.
3. **Multi-Master Eventual Consistency (CRDTs / Last-Write-Wins)**: Both regions accept local writes in 5 ms and replicate asynchronously. **Trap**: Two concurrent writes to the same bank account or seat reservation create **write conflicts**! Only use when conflicts can be merged cleanly (shopping carts, likes, collaborative text via CRDTs).

> **SRE Capacity Rule for Active-Active**: If Region A and Region B each run at **80% capacity** during normal peak, and Region A dies, Region B suddenly receives **160% load** and dies too! For 2-region failover, each region must run at **$\le 45\%$** utilization (or run **3+ regions** at $\le 60\%$ so losing 1 region shifts +50% load safely — **$N+1$ / $N+2$ capacity planning**!).

---

## 4. Blast Radius Isolation: Cell-Based Architecture & Shuffle Sharding (L5 Gold!)

How do hyperscale services (AWS, Google, Slack) guarantee that a poison-pill tenant or bug cannot take down 100% of users?

### Cell-Based Architecture
Instead of one giant global cluster serving 100M users, divide the service into **independent, identical, fixed-size Cells** (e.g., 10 cells, each holding 10M users with its own stateless tier, cache, and DB shard):
- A tiny, ultra-simple **Cell Router** maps `tenant_id → Cell #k`.
- **No cross-cell dependencies!**
- Rollouts deploy to **Cell 1 (Canary Cell)** first → if a bug kills Cell 1, blast radius is strictly capped at **10%** (or 1%) instead of 100%!

### Shuffle Sharding (Defeating Noisy Neighbors)
Suppose you have 8 worker nodes and 100 tenants.
- Normal sharding (4 shards of 2 nodes): If Tenant A triggers a poison-pill crash, **25% of all other tenants** share those exact 2 nodes and suffer an outage!
- **Shuffle Sharding**: Assign each tenant a unique random combination of **2 out of 8 nodes** ($\binom{8}{2} = 28$ combinations — and with 100 nodes choosing 4, $\binom{100}{4} = \mathbf{3.9\text{ million}}$ unique virtual shards!).
- Even if a malicious tenant crashes both of its assigned nodes, almost **zero** other tenants share *both* of those dead nodes — every other tenant still has healthy nodes serving them!

---

## 5. Graceful Degradation & Chaos Engineering (DiRT)

### Graceful Degradation (Design "Degraded Modes" Ahead of Time!)
When a non-critical subsystem fails or traffic spikes 5x, degrade intentionally:
- **ML Recommendations down** → fall back to static "Top 20 Popular Items" cached in RAM.
- **Personalization / Auth DB slow** → serve anonymous cached homepage (`stale-if-error`).
- **Real-time analytics down** → drop non-critical telemetry, protect checkout!

### Disaster Recovery Testing (Google DiRT — Disaster Recovery Testing)
> **SRE Maxim**: *"An untested failover plan is not a failover plan — it is a hope."*

Why untested Active-Passive failovers fail in real emergencies:
- Passive region has stale config, expired TLS certs, cold caches, unprovisioned quota, or hidden hard-coded dependencies pointing back to Region A!
- **Fix**: Practice **regular live traffic drains** (shift 100% of traffic out of Region A for 2 hours every quarter during business hours — Google's DiRT / Netflix Chaos Monkey) so failover is boring muscle memory!

---

## 6. Check Your Understanding

1. You run Active-Active across 2 regions (`us-east` and `us-west`). What is the maximum safe steady-state peak CPU utilization per region if you must survive a full regional outage without shedding traffic? Now calculate the same number if you run across **4 regions**. *(Answers: <50% for 2 regions; <75% for 4 regions — see why 3–4 regions are far cheaper per spare capacity unit!)*
2. Why does Multi-Region Active-Active **not** automatically protect you from a bad feature-flag config pushed globally?

---

**Next**: [[safe-rollouts-and-operations]] | **Related**: [[dns-and-global-routing]], [[distributed-systems-primitives]]
