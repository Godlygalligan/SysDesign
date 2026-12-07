# 3.1 Compute Scaling & Autoscaling Architecture

#module-3 #scaling #compute #autoscaling

> **Learning Goal**: Understand when to scale up vs. scale out, how modern orchestrators (Borg / Kubernetes) schedule and autoscale stateless compute, and why naive autoscaling fails during sudden viral spikes.

---

## 1. Vertical Scaling (Scale Up) vs. Horizontal Scaling (Scale Out)

| Dimension | Vertical Scaling (Bigger Box) | Horizontal Scaling (More Boxes) |
| :--- | :--- | :--- |
| **Mechanism** | Upgrade 8 vCPU / 32 GB RAM → 128 vCPU / 1 TB RAM | Run 50 × (4 vCPU / 16 GB) replicas behind an LB |
| **Complexity** | Very low (no distributed state, no network partitions) | Higher (requires [[stateless-vs-stateful|stateless]] design, LB, orchestration) |
| **Hard Ceiling** | Hits single-machine hardware/cost wall fast | Practically unbounded |
| **Availability** | Single Point of Failure (SPOF); upgrades often require reboot | High availability across racks, zones, and regions |
| **Best Use Case** | Primary SQL DBs before sharding, in-memory graph engines, early-stage MVP | Stateless APIs, workers, read replicas, sharded datastores |

> **L4/L5 Pragmatism**: Don't despise vertical scaling! Moving a Postgres primary from 8 vCPU to 64 vCPU buys you 2 years of engineering time without sharding complexity. Use vertical scaling *until* you hit hardware limits or availability requirements, then scale horizontally.

---

## 2. How Orchestrators (Borg & Kubernetes) Run Your Fleet

At Google (**Borg**) and in cloud environments (**Kubernetes**), you don't SSH into VMs and start processes manually. You declare a **desired state**:
- *"Run 40 replicas of `order-api:v1.42`, each requesting `2 CPU, 4 GiB RAM`, spread evenly across at least 3 Availability Zones (`TopologySpreadConstraints`), with at least 85% available during maintenance (`PodDisruptionBudget`)."*

The control plane continuously reconciles actual state → desired state:
- **Scheduler**: Packs containers onto physical hosts considering CPU, RAM, NUMA locality, and anti-affinity (don't put all replicas on the same rack/power domain!).
- **Resource Limits & Noisy Neighbors**: Linux `cgroups` enforce CPU/memory boundaries.
  - **OOMKill Trap**: Exceeding memory limit kills your container immediately (`SIGKILL`).
  - **CPU Throttling Trap**: Setting tight CFS CPU limits can cause mysterious 100 ms+ p99 latency spikes even when average CPU is only 30% (because short burst threads burn their 100 ms quota in 10 ms and freeze for 90 ms!).

---

## 3. Autoscaling Mechanics (HPA, VPA & Cluster Autoscaling)

```mermaid
flowchart LR
    Traffic["Incoming Traffic Surge"] --> Metrics["Metrics Pipeline<br/>(CPU, RPS, Queue Depth)"]
    Metrics --> HPA["Horizontal Pod Autoscaler<br/>(HPA)"]
    HPA -->|"Add Pods"| Sched["Scheduler"]
    Sched -->|"Insufficient VM Capacity"| CA["Cluster / Node Autoscaler"]
    CA -->|"Provision VMs (2–5 min)"| Pool["Node Pool"]
    Pool --> Sched
```

### Picking the Right Scaling Signal
1. **CPU Utilization** (e.g., target 60%): Works for CPU-bound services (image resizing, TLS, JSON serialization). **Fails** for I/O-bound services waiting on slow DBs or external APIs!
2. **In-Flight Concurrency / RPS per Pod**: Directly tracks saturation via Little's Law ($L = \lambda W$). Much better for web APIs.
3. **Queue Depth / Consumer Lag** (e.g., KEDA scaling workers on Kafka lag or Pub/Sub backlog): Gold standard for async workers!

### Vertical Pod Autoscaler (VPA / Autopilot)
Automatically right-sizes CPU/RAM requests per container based on historical usage so you don't overpay by 3x or crash with OOMs. (Avoid running VPA and HPA on the *exact same* CPU metric simultaneously — they will fight each other!)

---

## 4. Why Reactive Autoscaling Fails on Sudden Spikes (SRE Reality!)

Suppose your app receives a **5x traffic spike in 10 seconds** (a push notification goes out to 10M phones, or a Super Bowl ad airs). Count the **autoscaling lag**:
1. Metrics scraping + smoothing window: **30–60 seconds**
2. HPA decision + cooldown check: **15–30 seconds**
3. New VM boot (if cluster is full): **90–180 seconds**
4. Pulling a 1.5 GB Docker image: **20–60 seconds**
5. App startup + JIT warmup (Java/JVM) + DB pool init + readiness probes: **30–60 seconds**
- **Total lag = 3 to 6 minutes!** By minute 1, your existing pods are OOMing and shedding traffic!

### How Google-Grade Systems Beat Autoscaling Lag
1. **Buffer Headroom ($N+2$ / Over-provisioning)**: Run steady-state at 50–60% utilization (not 90%) so existing pods absorb the first 2x surge immediately.
2. **Over-provisioned "Pause" / Warm Node Pools**: Keep low-priority placeholder pods running on extra VMs that get evicted instantly when real prod pods need space → eliminates the 3-minute VM boot delay!
3. **Predictive / Scheduled Scaling**: Pre-scale 15 minutes *before* known traffic events (9 AM market open, nightly batch jobs, scheduled push notifications).
4. **Fast Cold Starts**: Keep container images tiny (distroless/Go binaries < 30 MB), pre-warm caches/JIT before passing `/readyz`, and tune connection pools.
5. **Load Shedding as the Safety Net**: If a 20x surprise spike hits before autoscaling finishes, shed excess traffic cleanly ([[overload-and-cascading-failures]]) rather than letting every pod die!

### Scale-Down Flapping (Thrashing)
Never scale down aggressively the second traffic dips — use a **stabilization window** (e.g., 5–10 minutes) so oscillating traffic doesn't constantly spin pods up and down while warming/dropping connections.

---

## 5. Serverless / Functions-as-a-Service (Cloud Run, Lambda) Trade-Offs

- **Great for**: Spiky/unpredictable low-volume workloads, event-driven glue code (thumbnail generation on GCS upload), webhooks.
- **Watch out for at L4/L5 scale**:
  - **Cold start latency** (100 ms – 2s on scale-from-zero → fix with `min-instances > 0`).
  - **Database connection storms**: 5,000 ephemeral serverless instances opening 5 DB connections each = 25,000 connections, instantly crushing PostgreSQL! Always place a connection pooler (PgBouncer / RDS Proxy) in front of SQL DBs.
  - **Cost crossover**: At high, steady 24/7 QPS, dedicated containers/VMs are usually 2x–5x cheaper than per-request serverless billing.

---

## 6. Check Your Understanding

1. Your Java microservice has a 45-second cold start and scales based on 70% CPU. Marketing sends a flash-sale push notification to 5M users at 12:00:00. Walk through what happens from 12:00:00 to 12:03:00 and propose 3 concrete architectural fixes.
2. Why is Kafka consumer lag a better autoscaling metric than CPU for an email-sending worker fleet?

---

**Next**: [[caching-architecture]] | **Related**: [[overload-and-cascading-failures]], [[safe-rollouts-and-operations]]
