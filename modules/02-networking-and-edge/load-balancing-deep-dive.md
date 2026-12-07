# 2.2 Load Balancing Deep Dive (L4, L7, ECMP, Maglev & Draining)

#module-2 #networking #load-balancing #sre

> **Learning Goal**: Move far beyond drawing a generic "LB" box. Understand how production traffic actually fans out from edge routers (ECMP) → L4 software load balancers (Maglev) → L7 reverse proxies (Envoy/GFE) → backend tasks, and how health checks and graceful draining prevent dropped requests.

---

## 1. The Multi-Tier Load Balancing Stack

At Google scale, a single load balancer cannot handle millions of packets per second. Production load balancing is a **tiered funnel**:

```mermaid
flowchart LR
    Client["Clients"] --> Router["Edge Routers<br/>(BGP + ECMP)"]
    Router --> L4A["L4 LB (Maglev) #1"]
    Router --> L4B["L4 LB (Maglev) #2"]
    L4A & L4B --> L7A["L7 Proxy (Envoy/GFE) #1<br/>(TLS + HTTP/2)"]
    L4A & L4B --> L7B["L7 Proxy (Envoy/GFE) #2<br/>(TLS + HTTP/2)"]
    L7A & L7B --> B1["App Backend 1"]
    L7A & L7B --> B2["App Backend 2"]
    L7A & L7B --> B3["App Backend 3"]
```

### Why Both L4 and L7?
| Layer | OSI Layer | Inspects | Typical Role | Throughput / Node |
| :--- | :--- | :--- | :--- | :--- |
| **ECMP** | L3 (IP) | IP/Port 5-tuple hash in router ASIC hardware | Spreads packets across a fleet of L4 LBs at line rate | Terabits/sec (hardware) |
| **L4 Load Balancer** (e.g., Maglev, IPVS, AWS NLB) | L4 (TCP/UDP) | Source/Dest IP & Port only (does **not** decrypt TLS!) | Ultra-fast packet forwarding, connection-preserving consistent hashing across L7 proxies | Millions of packets/sec |
| **L7 Load Balancer** (e.g., Envoy, Nginx, HAProxy, GFE, AWS ALB) | L7 (HTTP/gRPC) | Decrypted URL path, headers, cookies, gRPC metadata, body | TLS termination, path routing (`/api` vs `/static`), rate limiting, retries, canary splits, HTTP/2 multiplexing | 50k–200k RPS/node |

---

## 2. How L4 Load Balancing Scales: ECMP, Maglev & DSR

### The ECMP Problem
Hardware routers use **ECMP (Equal-Cost Multi-Path)** hashing on `(src_ip, src_port, dst_ip, dst_port, protocol)` to spray packets evenly across L4 nodes.
- **Problem**: If an L4 node crashes or a new one is added, simple `hash(5-tuple) % N` remaps *almost all* active TCP flows to different L4 nodes, resetting millions of live TCP connections!

### Maglev (Google's L4 Software Load Balancer)
**Maglev** solves this using two key ideas:
1. **Consistent Hashing Lookup Table**: Builds a fast permutation table so if an L7 backend dies, *only* flows belonging to that dead backend move — existing connections to healthy L7 nodes stay unbroken!
2. **Direct Server Return (DSR)**:
   - Inbound request packets (small, e.g., 500 B HTTP GET) go `Client → L4 LB → L7/Backend` (encapsulated via GRE/IPIP).
   - Outbound response packets (huge, e.g., 5 MB video chunk!) go **directly from Backend → Router → Client**, bypassing the L4 LB completely!
   - **Why SREs love DSR**: Response bandwidth is often 10x–100x larger than request bandwidth. DSR lets a small L4 LB fleet front a massive egress workload without becoming a NIC bottleneck.

---

## 3. L7 Load Balancing Algorithms (Choosing Which Backend Gets the Request)

| Algorithm | How It Works | Best For | Pitfall |
| :--- | :--- | :--- | :--- |
| **Round Robin** | Cycles `1 → 2 → 3 → 1` | Uniform servers & uniform request cost | Sends equal traffic to a slow/overloaded backend! |
| **Weighted Round Robin** | Assigns weight proportional to CPU/capacity | Heterogeneous fleets (e.g., mixed VM sizes) or canary (1% weight) | Static weights don't react to sudden per-node latency spikes |
| **Least Connections / Least Requests** | Picks backend with fewest active in-flight requests | Variable request durations (e.g., fast reads + slow search queries) | **Herd bug**: A brand-new or fast-failing backend returning `500` in 0.1 ms has 0 active connections and gets flooded with 100% of traffic! |
| **Power of Two Choices (P2C)** | Picks 2 backends at random, sends to the one with fewer active requests / lower latency | **Modern gold standard** (used by Envoy, Nginx, Finagle) | Nearly as good as global Least-Requests without needing synchronized global state across LBs |
| **Consistent Hashing (Ring Hash)** | Hashes `user_id` or `cache_key` to a specific backend | Stateful caches / sharded in-memory workers to maximize cache hit rate | Vulnerable to hot keys unless bounded-load consistent hashing is used |

> **L5 Insight (The "Fast-Failure Black Hole")**: Always watch out for **Least-Connections** or **Lowest-Latency** routing sending 100% of traffic to a broken server returning `500 Internal Server Error` in 0.2 ms! Combine with **outlier detection / passive health checks** that eject backends with elevated 5xx rates.

---

## 4. Health Checks & Graceful Connection Draining

### Active vs. Passive Health Checks
- **Active Health Checks**: LB periodically sends `GET /healthz` (every 2–5s). Backend marked unhealthy after $K$ consecutive failures.
  - **Liveness (`/livez`)**: Is the process deadlocked? (If it fails, orchestrator restarts container.)
  - **Readiness (`/readyz`)**: Can this replica serve traffic right now? (If it fails, LB stops sending traffic, *without* killing the container.)
  - **Classic SRE Anti-Pattern**: Making `/readyz` check if the *global database* is up! If the DB blips for 2 seconds, *every* app server fails `/readyz`, the LB ejects 100% of your fleet, and recovery causes a massive restart storm!
- **Passive Health Checks (Outlier Detection)**: LB watches live traffic; if Backend #7 returns 5 consecutive `502/503`s or timeouts, LB immediately sidelines it for 30s without waiting for the next active poll.

### Graceful Shutdown & Connection Draining (Zero-Downtime Deploys)
When Kubernetes/Borg terminates a pod during a rollout, sending `SIGKILL` immediately drops every in-flight HTTP request and produces a spike of `502 Bad Gateway` errors. Proper graceful draining sequence:

```mermaid
sequenceDiagram
    participant Orch as Orchestrator (K8s/Borg)
    participant App as App Pod (Shutting Down)
    participant LB as L7 Load Balancer

    Orch->>App: Send SIGTERM
    App->>App: Mark /readyz = 503 (NOT READY)
    Note over App: Keep serving existing + arriving requests during propagation delay (5–15s)!
    LB->>App: GET /readyz -> 503
    LB->>LB: Remove App from healthy pool
    Note over App: Wait for in-flight requests to finish (drain timeout e.g., 30s)
    App->>App: Close DB pools cleanly & exit(0)
```

> **The Race Condition Many Engineers Miss**: Between `SIGTERM` and the LB actually noticing `/readyz` failed, **new requests will still arrive for several seconds**! If your app stops accepting connections the instant it receives `SIGTERM`, you will drop traffic on every deploy. Always include a **pre-stop / drain sleep** before closing the listening socket.

---

## 5. Client-Side Load Balancing (Internal Microservices & gRPC)

Inside a datacenter (like Google's internal Stubby/gRPC mesh), routing every internal microservice call through a central hardware LB adds extra hops and SPOFs. Instead:
- **Client-Side LB (or Sidecar Mesh like Envoy/Istio)**: Clients query a **Service Discovery** registry (e.g., Chubby/BNS, Consul, Kubernetes Endpoints, xDS) to get the list of healthy backend IPs and load-balance directly using P2C + mTLS.
- **Why gRPC Needs L7 LB**: Because HTTP/2 multiplexes 1,000 requests over **one long-lived TCP connection**, an **L4 LB** pins all 1,000 requests to a single backend! To balance gRPC across pods, you **must** use L7 (Envoy/client-side) load balancing!

---

## 6. Check Your Understanding

1. You migrated an internal service from REST (HTTP/1.1) to gRPC (HTTP/2) behind an AWS Network Load Balancer (L4). Suddenly 1 pod is at 100% CPU while 9 other pods sit at 0%. Why?
2. Why is checking `SELECT 1` against the primary database inside `/healthz` dangerous for availability?

---

**Next**: [[cdn-and-edge-caching]] | **Related**: [[overload-and-cascading-failures]], [[safe-rollouts-and-operations]]
