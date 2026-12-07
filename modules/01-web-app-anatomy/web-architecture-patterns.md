# 1.2 Web Application Architecture Patterns & API Protocols

#module-1 #architecture #apis #microservices

> **Learning Goal**: Understand how web applications are structured from small startups to hyperscale Google-sized services, and choose the right communication protocol (REST, gRPC, GraphQL, WebSockets, SSE) with clear L4/L5 trade-offs.

---

## 1. Evolution of Web Application Topology

### Pattern A: Layered N-Tier Monolith (Where Most Systems Should Start)
All business domains (Users, Orders, Payments, Inventory) live in **one deployable binary** backed by **one database**.
- **Strengths**: Zero network hops between modules (function calls take nanoseconds!), ACID database transactions across domains, trivial local debugging, simple deployment.
- **When it breaks**: Organizational friction (100 engineers stepping on one deploy queue), conflicting scaling profiles (video transcoding needs GPUs while auth needs low-latency CPU), or blast radius (a memory leak in PDF export crashes checkout).

### Pattern B: Modular Monolith (The Underrated L5 Choice)
One deployment artifact, but strict internal module boundaries and separate logical schemas. You get **monolith operational simplicity** with an easy migration path to extract hot services later.

### Pattern C: Microservices Architecture
The application is decomposed into independently deployable services, each owning its **own private database** (never share a database table directly across two microservices — that creates a *distributed monolith*!).

```mermaid
flowchart LR
    Client["Web / Mobile Client"] --> GW["API Gateway / BFF"]
    GW -->|"gRPC"| Auth["Auth Service"]
    GW -->|"gRPC"| Order["Order Service"]
    GW -->|"gRPC"| Search["Search Service"]
    Order -->|"gRPC"| Inv["Inventory Service"]
    Order -->|"Async Event"| MQ[["Event Bus / Kafka"]]
    MQ --> Notif["Notification Service"]
    Auth --> AuthDB[("Auth DB")]
    Order --> OrderDB[("Order DB")]
    Inv --> InvDB[("Inventory DB")]
    Search --> SearchIdx[("Search Index")]
```

| Dimension | Monolith | Microservices |
| :--- | :--- | :--- |
| **Latency** | In-process calls (ns) | Network RPCs + serialization (ms) + [[latency-and-tail-engineering|tail amplification]] |
| **Data Consistency** | Local ACID transactions | Distributed transactions / [[distributed-systems-primitives|Sagas & Eventual Consistency]] |
| **Independent Scaling** | Must scale entire app together | Scale only the hot service |
| **Blast Radius** | Single bug can OOM whole process | Isolated (if bulkheads & timeouts exist!) |
| **Operational Tax** | Low (1 CI/CD pipeline, 1 binary) | **High** (service discovery, mTLS, tracing, versioning, partial failures) |

> **L5 Interview Signal**: Never blindly split a system into 12 microservices. Split *only* along clear boundaries: **different scaling axes** (CPU vs I/O vs storage), **different reliability/security boundaries** (payments vs recommendations), or **independent deployment/team ownership**.

---

## 2. Edge & Aggregation Patterns

### API Gateway
A specialized L7 entry point sitting in front of backend services that centralizes cross-cutting concerns:
- Authentication / JWT validation
- Rate limiting & quota enforcement
- Request routing, protocol translation (external REST/JSON → internal gRPC/Protobuf)
- TLS termination, logging, metrics, and WAF filtering.
- **Anti-Pattern**: Putting heavy business logic inside the API Gateway (turns it into a fragile monolith SPOF!).

### Backend for Frontend (BFF)
Web browsers, iOS/Android mobile apps, and smart TVs need completely different payload shapes (mobile wants tiny compressed payloads to save battery/bandwidth; desktop wants rich aggregated views). A **BFF** is a thin, client-specific aggregation layer that calls internal microservices in parallel and tailors the response.

---

## 3. Communication Protocols: Choosing the Right Wire Format

### Synchronous Request-Response Protocols

| Protocol | Transport & Format | Best Used For | Key Trade-offs |
| :--- | :--- | :--- | :--- |
| **REST (HTTP + JSON)** | HTTP/1.1–3, human-readable JSON | Public APIs, browser clients, CRUD resources, CDN-cacheable GETs | Universal tooling & browser support; verbose payloads, over-fetching/under-fetching, weak typing without OpenAPI. |
| **gRPC (HTTP/2 + Protobuf)** | HTTP/2, compact binary Protocol Buffers | **Internal service-to-service RPCs** (standard at Google via Stubby/gRPC!), bidirectional streaming | 3x–10x smaller & faster to serialize than JSON, strict `.proto` contracts, codegen, built-in deadlines/cancellation. Poor native browser support (needs gRPC-Web proxy), not human-readable on wire. |
| **GraphQL** | Usually HTTP POST + JSON | Complex UIs with deeply nested relational data (e.g., mobile feeds, dashboards) | Client specifies exact fields (no over-fetching); single endpoint. **Harder to HTTP/CDN cache**, vulnerable to expensive nested N+1 queries (needs query depth/cost limiting!). |

### Real-Time / Server-Push Patterns (How Servers Push Updates to Clients)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: 1. Short Polling (Simple, wasteful)
    C->>S: GET /updates (every 5s)
    S-->>C: 200 [] (empty)

    Note over C,S: 2. Long Polling (Holds connection open)
    C->>S: GET /updates (wait up to 30s)
    S-->>C: 200 [event] (immediately when ready)

    Note over C,S: 3. Server-Sent Events / SSE (Unidirectional stream over HTTP)
    C->>S: GET /stream (Accept: text/event-stream)
    S-->>C: data: event 1
    S-->>C: data: event 2

    Note over C,S: 4. WebSockets (Full-duplex persistent TCP frame stream)
    C->>S: HTTP Upgrade -> WS
    C->>S: chat msg
    S-->>C: chat msg
```

- **Short Polling**: Client asks every $T$ seconds. Easy and stateless, but burns QPS/battery and has up to $T$ seconds latency.
- **Long Polling**: Server holds HTTP request open until data arrives or timeout. Works through strict firewalls, but high connection churn.
- **Server-Sent Events (SSE)**: Standard HTTP unidirectional push (server → client). Built-in auto-reconnect (`Last-Event-ID`), works cleanly over HTTP/2 and standard L7 proxies. **Ideal for**: LLM streaming responses, live stock tickers, notifications, dashboards.
- **WebSockets**: Persistent **bidirectional** full-duplex TCP connection. **Ideal for**: Chat apps, collaborative editors (Google Docs), multiplayer games.
  - **SRE Warning**: WebSockets are **stateful**! Each server holds open TCP sockets in memory (e.g., 50k–200k sockets/node). Scaling requires a **Pub/Sub backplane** (like Redis Pub/Sub or Kafka) so Server A can route a message to a user connected to Server B, and rolling deploys must gracefully drain and stagger reconnects to avoid a reconnect thundering herd!

---

## 4. API Design Best Practices for L4/L5 Interviews

1. **Idempotency Keys**: For non-idempotent writes like `POST /v1/payments`, require a client-generated `Idempotency-Key` header so network retries never double-charge a user!
2. **Pagination — Cursor vs. Offset**:
   - Avoid `OFFSET 100000 LIMIT 20` on large tables: the database must scan and discard 100,000 rows ($O(N)$), and inserts cause duplicate/skipped items!
   - Use **Cursor (Keyset) Pagination**: `GET /items?after_id=98231&limit=20` → uses an indexed `WHERE id > 98231 LIMIT 20` ($O(\log N)$) and stays consistent under writes.
3. **API Versioning & Backward Compatibility**: Use `/v1/...` or versioned Protobuf fields (never reuse field numbers, only add optional fields) so old mobile apps don't break during rollouts.
4. **Deadlines / Timeouts Propagation**: In gRPC/HTTP microservice chains, propagate the **remaining deadline** downstream so Service C doesn't waste CPU computing a response after Service A already timed out!

---

## 5. Quick Decision Drill

Pick the best protocol for each and justify in 1 sentence:
1. Streaming token-by-token responses from an AI assistant to a browser. → *SSE*
2. High-QPS internal communication between `CheckoutService` and `FraudScoringService`. → *gRPC (Protobuf + HTTP/2)*
3. A public third-party developer API for creating calendar events. → *REST + JSON (with Idempotency-Key)*
4. Real-time multiplayer whiteboard cursor positions for 50 users. → *WebSockets (or WebRTC DataChannels for P2P)*

---

**Next**: [[stateless-vs-stateful]] | **See Also**: [[tradeoff-matrix]]
