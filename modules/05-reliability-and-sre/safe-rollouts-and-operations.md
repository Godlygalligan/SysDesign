# 5.4 Safe Rollouts, Zero-Downtime Migrations & Operational Readiness

#module-5 #sre #deployments #operations

> **Learning Goal**: Prevent the #1 real-world cause of production outages — **changes** (code deploys, config pushes, and database schema migrations). Know every deployment strategy, zero-downtime DB migration mechanics, and Google's Production Readiness Review (PRR) mindset.

Roughly **70% of major production outages** are triggered not by failing hardware, but by intentional software or configuration changes!

---

## 1. Deployment & Release Strategies

| Strategy | How It Works | Rollback Speed | Cost / Complexity | Best For |
| :--- | :--- | :---: | :---: | :--- |
| **Rolling Update** | Replace pods in batches (e.g., 10% at a time), waiting for `/readyz` before moving on. | Medium (must roll forward/back batch by batch) | Low | Standard stateless services with backward-compatible changes |
| **Canary Release** *(Google Default)* | Deploy new version to **1%–5% of traffic** in 1 canary zone; compare error rate & p99 latency automatically against baseline before expanding `1% → 5% → 25% → 100%` across regions over hours/days. | **Instant** (shift 1% back to 0%) | Medium (needs good telemetry & automated canary analysis) | High-availability production services! |
| **Blue-Green Deployment** | Spin up a full 100% parallel "Green" environment alongside "Blue", run smoke tests, flip LB pointer atomically from Blue → Green. | **Instant** (flip LB back to Blue) | High (requires 2x compute during deploy) | Risky major upgrades, stateful cutovers |
| **Feature Flags (Decouple Deploy from Release)** | Ship code dark (`flag=off`), then progressively enable for internal staff → 1% users → 100% users dynamically. | **Sub-second** (toggle flag off without redeploying binaries!) | Low–Medium (flag debt must be cleaned up!) | New user features, risky algorithm rewrites |
| **Dark Launch / Traffic Shadowing** | Mirror/replay a copy of live production requests asynchronously to the new backend and discard its responses while verifying latency, errors, and output parity. | Zero user impact! | Medium (must **never** trigger side effects like double billing!) | Rewriting a critical backend or migrating databases |

> **SRE Config Push Rule**: Treat **configuration and feature flags exactly like binary code**! Version-control them, review them, validate schemas automatically, and roll them out **progressively** (canary zone → region 1 → region 2), NEVER globally in 1 second!

---

## 2. Backward Compatibility & Zero-Downtime Database Migrations (L4/L5 Classic!)

During a rolling or canary deployment, **`Version N` and `Version N+1` run side-by-side in production simultaneously**!
- If `Version N+1` immediately runs `ALTER TABLE users RENAME COLUMN name TO full_name`, every remaining `Version N` pod instantly crashes with `column "name" does not exist`!
- Worse: On Postgres/MySQL, naive `ALTER TABLE` statements (like adding a column with a non-null table rewrite or building a non-concurrent index) acquire an **`ACCESS EXCLUSIVE` table lock**, freezing *all* production reads and writes for 20 minutes!

### The Expand-and-Contract Pattern (Zero-Downtime Schema Evolution)
To safely rename `name` → `full_name` (or change a column type) with **zero downtime**:

```mermaid
flowchart LR
    P1["Phase 1: EXPAND<br/>Add nullable full_name col.<br/>App dual-writes name + full_name.<br/>App reads name."] --> P2["Phase 2: BACKFILL<br/>Throttled background job<br/>copies old name -> full_name.<br/>Verify 100% parity."]
    P2 --> P3["Phase 3: SWITCH READS<br/>App reads full_name<br/>(still dual-writes both<br/>for instant rollback!)."]
    P3 --> P4["Phase 4: CONTRACT<br/>Stop writing old name.<br/>After soak period,<br/>DROP COLUMN name."]
```

**Three Golden DB Migration Rules for SREs**:
1. Always create indexes **non-blocking** (`CREATE INDEX CONCURRENTLY` in Postgres; `pt-online-schema-change` / `gh-ost` in MySQL).
2. Always **throttle backfills** (e.g., 1,000 rows/batch with 50 ms sleep) so you don't saturate primary disk IOPS or cause massive read-replica lag!
3. Apply the same **N / N+1 wire compatibility rule** to Protobuf/JSON/Redis cache schemas (e.g., never change a cached struct's binary layout under the same Redis key — bump the key version `user:v2:123`!).

---

## 3. Capacity Planning & Production Readiness Review (PRR)

Before launching a major service at Google, SREs run a **PRR (Production Readiness Review)**. Walking through these 6 checks in the last 3 minutes of an interview signals strong L4/L5 maturity:

1. **Capacity Planning ($N+2$)**: Forecast organic growth + peak seasonal events (Black Friday) + headroom to survive losing 1 full zone/region **plus** 1 zone in maintenance ($N+2$).
2. **Load Testing**: Regularly run load tests against staging/prod (e.g., draining traffic into one cluster to verify its actual breaking point and confirm load shedding engages cleanly!).
3. **Automated Rollback**: Canary deployment automatically aborts and rolls back if 5xx error rate or p99 latency breaches threshold.
4. **Backup & Restore Verification**: Automated periodic restore drills (backups you've never restored are Schrödinger's backups!).
5. **Runbooks & Playbooks**: Every paging alert links directly to a clear runbook with exact mitigation commands (rollback, drain region, toggle kill-switch).
6. **Kill Switches**: High-risk expensive features have a single config flag to turn them off in seconds under attack or overload.

---

## 4. Check Your Understanding

1. Your team wants to migrate 500M rows from `MySQL` to `Spanner` with zero downtime. Outline the 4-step **dual-write + backfill + shadow-read + cutover** strategy and explain how you would safely roll back if Spanner shows a bug 10 minutes after cutover.
2. Why does running `CREATE INDEX idx_email ON users(email);` directly on a 100 GB live PostgreSQL table cause a major outage, and what single keyword prevents it?

---

**Next**: Module 6 — [[network-and-transport-security]] | **Related**: [[load-balancing-deep-dive]], [[multi-region-and-disaster-recovery]]
