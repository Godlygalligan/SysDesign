# 1.3 Stateless vs. Stateful Services & Session Management

#module-1 #architecture #scaling #sessions

> **Learning Goal**: Understand *the single most important prerequisite for scaling web applications* — keeping the application tier stateless — and know where state actually goes when you evict it from your app servers.

---

## 1. Why Stateful App Servers Break Horizontal Scaling

Suppose you write a simple login handler that stores logged-in user sessions in an in-memory dictionary (`sessions[cookie_id] = user_id`) inside your web server process.

It works fine on 1 machine. Now traffic doubles, so you put a Load Balancer in front of **2 servers** (`App-1` and `App-2`):

```mermaid
sequenceDiagram
    participant U as User Browser
    participant LB as Load Balancer
    participant A1 as App Server 1 (RAM)
    participant A2 as App Server 2 (RAM)

    U->>LB: POST /login
    LB->>A1: Route to App-1
    Note over A1: Saves session_abc in local RAM
    A1-->>U: 200 OK (Set-Cookie: sid=session_abc)

    U->>LB: GET /profile (Cookie: sid=session_abc)
    LB->>A2: Round-robin routes to App-2
    Note over A2: session_abc NOT FOUND in local RAM!
    A2-->>U: 401 Unauthorized (User logged out!)
```

### Why "Sticky Sessions" (Session Affinity) Are Usually a Trap
A tempting band-aid is configuring the Load Balancer to always send `sid=session_abc` back to `App-1` (**Sticky Sessions**). Why do SREs avoid sticky sessions for general web traffic?
1. **Broken Failover**: If `App-1` crashes, reboots, or gets deployed, every user pinned to `App-1` loses their session/cart instantly.
2. **Hot Spots / Skewed Load**: Power users or NAT'd corporate offices pinned to one backend overload `App-1` while `App-2` sits idle.
3. **Painful Autoscaling**: When you scale up from 10 to 20 servers during a traffic spike, existing sticky connections stay stuck on the original 10 overloaded servers!

*(Exception: Legitimate stateful workloads like WebSockets, multiplayer game servers, or local-disk caches — where sticky routing is managed deliberately with consistent hashing and graceful handoff.)*

---

## 2. The Stateless Pattern: Externalizing State

A **Stateless Service** holds **zero durable user/session state between requests** in local RAM or local disk. Any request can hit *any* replica and produce the exact same result.

```mermaid
flowchart LR
    Client["Client"] --> LB["Load Balancer"]
    LB --> A1["App Replica 1<br/>(Stateless)"]
    LB --> A2["App Replica 2<br/>(Stateless)"]
    LB --> A3["App Replica 3<br/>(Stateless)"]
    A1 & A2 & A3 --> SessionStore[("Shared Session Store<br/>(Redis Cluster)")]
    A1 & A2 & A3 --> DB[("Database<br/>(Postgres / Spanner)")]
    A1 & A2 & A3 --> Blob[("Object Storage<br/>(GCS / S3)")]
```

### Where Every Piece of State Must Go
| Type of State | Never Store Here | Store Here Instead |
| :--- | :--- | :--- |
| User login sessions | App server RAM | [[caching-architecture|Redis/Memcached]] or signed [[authn-authz-and-identity|JWT]] |
| User uploaded photos/PDFs | Local server `/tmp` or disk | Object Storage (GCS / AWS S3) |
| Shopping cart / workflow state | App server RAM | Database or replicated KV store |
| Background cron / scheduled jobs | In-process `setInterval` on every replica (runs $N$ times!) | Distributed scheduler / [[async-messaging-and-queues|Queue]] with leader lock |
| Application logs | Local disk only (lost when VM dies) | Shipped off-host to centralized logging ([[observability-pillars]]) |

---

## 3. Session Management: Server-Side Session Store vs. Stateless JWT

Both keep the **app tier stateless**, with different trade-offs (covered deeper in [[authn-authz-and-identity]]):

| Approach | How It Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Opaque Session Cookie + Redis** | Cookie contains random 128-bit ID (`sid=9f8a...`); app looks up user & roles in Redis on each request. | **Instant revocation** (logout / ban deletes Redis key immediately); tiny cookie; sensitive roles never leave backend. | Extra ~0.5 ms Redis lookup per request; Redis becomes a critical availability dependency. |
| **Self-Contained JWT (Signed Token)** | Token carries signed JSON claims (`{sub, role, exp}`) verified locally using public key crypto (no DB/Redis call!). | Zero lookup latency; scales effortlessly across microservices. | **Cannot easily revoke before expiry!** (Must use short 5–15 min TTL + refresh tokens, or a revocation denylist which re-introduces state.) Larger header size. |

> **L4/L5 Best Practice**: Combine them — **short-lived JWT access tokens (5–15 min)** for fast stateless verification + **stateful opaque Refresh Tokens** stored in DB/Redis so you can revoke sessions cleanly when a user changes their password or reports a stolen device.

---

## 4. "Pets vs. Cattle" — The SRE Payoff of Statelessness

Once your compute tier is stateless:
- **Zero-downtime rolling deploys**: Spin up new version replicas, shift traffic via LB, drain old ones.
- **Instant crash recovery**: If a VM catches fire, the load balancer stops sending traffic within seconds and the orchestrator (Borg / Kubernetes) spawns a fresh identical replica.
- **Elastic autoscaling**: Traffic spikes 5x? Add 4x more replicas in minutes without moving data or breaking user sessions.

> **Important Nuance**: Statelessness doesn't mean state *disappears* — it means you **concentrate state into specialized, battle-tested stateful systems** (Spanner, Postgres, Redis, Kafka, GCS) that are engineered specifically for replication, durability, and consensus!

---

## 5. Check Your Understanding

1. You deploy an app on 10 stateless containers. Users report that uploaded profile pictures work for 10 seconds and then return `404 Not Found` on page refresh. What architectural mistake did the developer make?
2. Why does a stateless app tier *still* need careful connection draining when a replica shuts down?

---

**Next**: Module 2 — [[dns-and-global-routing]] | **Related**: [[compute-and-autoscaling]], [[authn-authz-and-identity]]
