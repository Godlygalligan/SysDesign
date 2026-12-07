# 1.1 Anatomy of a Web Request (Browser to Database and Back)

#module-1 #web-anatomy #networking #http

> **Learning Goal**: Bridge your software programming knowledge to real web production systems by tracing every single hop when a user visits `https://shop.example.com/api/orders/42`.

If you have only written CLI tools, libraries, or local code, a "web application" can feel like a black box. In reality, it is a deterministic pipeline of network protocols, kernel buffers, reverse proxies, application processes, and storage engines.

---

## 1. End-to-End Request Lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant Browser as Browser / Mobile Client
    participant DNS as Recursive DNS Resolver
    participant Edge as CDN / Edge Reverse Proxy (L7)
    participant App as Stateless App Server
    participant Cache as Redis Cache
    participant DB as Relational Database

    Browser->>DNS: Lookup shop.example.com (A / AAAA)
    DNS-->>Browser: 203.0.113.10 (TTL 60s)
    Browser->>Edge: TCP SYN -> SYN-ACK -> ACK (1 RTT)
    Browser->>Edge: TLS 1.3 Handshake (1 RTT, cert verify, session keys)
    Browser->>Edge: HTTP/2 GET /api/orders/42 + Cookie/Auth Header
    Edge->>App: Forward over pooled internal HTTP/2 or gRPC (mTLS)
    App->>Cache: GET order:42
    Cache-->>App: Cache Miss
    App->>DB: SELECT * FROM orders WHERE id = 42
    DB-->>App: Row data
    App->>Cache: SET order:42 (TTL 300s)
    App-->>Edge: 200 OK + JSON body
    Edge-->>Browser: 200 OK (gzip/brotli compressed)
```

Let's unpack **every single step** and why an SRE cares about it.

---

## 2. Step-by-Step Breakdown

### Step 1: DNS Resolution (Name → IP Address)
The browser does not know where `shop.example.com` lives; TCP/IP only routes to **IP addresses**.
1. Browser checks its own DNS cache → OS cache → `/etc/hosts` → local Recursive Resolver (ISP, corporate DNS, or `8.8.8.8`).
2. If uncached, the resolver queries Root (`.`) → TLD (`.com`) → Authoritative Nameserver (`example.com`) and caches the returned IP for its **TTL (Time-To-Live)**.
- **SRE Cost**: Uncached DNS adds 20–100 ms. Long TTLs reduce DNS latency, but slow down emergency failover (deep dive in [[dns-and-global-routing]]).

### Step 2: Transport Connection — TCP 3-Way Handshake
Before sending any HTTP data over TCP, client and server establish a reliable byte stream:
1. `SYN` (client picks initial sequence number)
2. `SYN-ACK` (server acknowledges and picks its sequence number)
3. `ACK` (client confirms)
- **SRE Cost**: Takes **1 full RTT** (e.g., 100 ms if the server is across an ocean). Also consumes kernel memory and ephemeral ports (up to 65,535 per client-server IP/port tuple).

### Step 3: Transport Encryption — TLS 1.3 Handshake
HTTPS wraps HTTP inside **TLS (Transport Layer Security)** so nobody on the Wi-Fi or ISP path can read or tamper with packets.
- Client and server agree on cipher suite, server proves identity using an **X.509 certificate** signed by a trusted Certificate Authority (CA), and both derive symmetric session keys via Diffie-Hellman key exchange.
- **TLS 1.2** took **2 RTTs**; **TLS 1.3** cuts this to **1 RTT** (and **0-RTT** on resumed sessions, though 0-RTT is vulnerable to replay attacks and must only be used for idempotent requests).
- Deep dive in [[network-and-transport-security]].

### Step 4: HTTP Protocol Evolution (HTTP/1.1 → HTTP/2 → HTTP/3)
Understanding HTTP versions is a staple L4/L5 question:

| Feature | HTTP/1.1 (1997) | HTTP/2 (2015) | HTTP/3 (2022) |
| :--- | :--- | :--- | :--- |
| **Transport** | TCP | TCP | **QUIC (over UDP)** |
| **Framing** | Plain text | Binary frames | Binary frames |
| **Multiplexing** | No (1 request at a time per connection; browsers open 6 parallel TCP connections!) | **Yes** — many concurrent streams over 1 TCP connection | **Yes** — independent streams |
| **Header Compression** | None (huge cookies sent every time) | **HPACK** | **QPACK** |
| **Head-of-Line (HoL) Blocking** | Both HTTP-layer & TCP-layer HoL blocking | Fixes HTTP HoL, **still suffers TCP HoL** (1 lost TCP packet stalls *all* multiplexed streams!) | **Eliminates TCP HoL** (packet loss in Stream A does not stall Stream B) |
| **Connection Migration** | Breaks on Wi-Fi → 5G switch | Breaks on Wi-Fi → 5G switch | **Seamless** (uses Connection ID instead of IP/port 4-tuple) |
| **Setup RTT (Cold)** | 2–3 RTT (TCP + TLS) | 2 RTT (TCP + TLS 1.3) | **1 RTT** (QUIC combines transport + TLS 1.3!) |

> **Why HTTP/1.1 Keep-Alive Matters**: Opening a new TCP+TLS connection per request would double or triple latency. **HTTP Keep-Alive / Connection Pooling** reuses warm connections across hundreds of requests.

### Step 5: Edge / Reverse Proxy / Load Balancer
Users almost **never** connect directly to your Python/Go/Java app server. Traffic hits a **Reverse Proxy / Load Balancer** (e.g., Nginx, Envoy, HAProxy, or Google Front End — **GFE**):
- **Terminates TLS** (offloading CPU-heavy crypto from app servers).
- **Shields against slow clients** (slow mobile networks trickle bytes in; the proxy buffers the full request before handing it fast over LAN to the app server).
- **Routes & Load Balances** across dozens or thousands of healthy backend instances.
- **Enforces rate limits, WAF rules, and gzip/Brotli compression**.

### Step 6: Application Server Process
Inside your app server (e.g., Go `net/http`, Java Netty/Tomcat, Python Gunicorn/Uvicorn, Node.js):
- **Concurrency Models** (critical SRE knowledge!):
  - **Process/Thread-per-request** (e.g., Apache prefork, traditional Tomcat/Gunicorn): Simple, but each OS thread uses ~1–8 MB stack RAM and heavy context switching → caps out at a few thousand concurrent connections.
  - **Event Loop / Non-blocking I/O** (e.g., Nginx, Node.js, Netty, Python `asyncio`): Single or few threads multiplex tens of thousands of I/O-bound connections via Linux `epoll` / `io_uring`. **Danger**: One accidental CPU-heavy loop or blocking disk call freezes the *entire* event loop!
  - **Green Threads / Goroutines / Virtual Threads** (e.g., Go goroutines, Java 21+ Virtual Threads): Lightweight user-space scheduling (~2 KB stack) gives clean synchronous-looking code with massive concurrency.
- The app validates authentication, runs business logic, fetches data from caches/databases, and serializes the response (JSON or Protobuf).

### Step 7: Data Layer (Cache + Database)
- App checks [[caching-architecture|distributed cache]] (sub-millisecond in-memory lookup).
- On cache miss, app borrows a warm TCP connection from a **Database Connection Pool** and executes SQL/NoSQL queries.
- Database parses query, checks buffer pool (RAM), or reads B+Tree pages from NVMe SSD, and returns rows.

---

## 3. Anatomy of an HTTP Request & Response

Every SRE must read HTTP headers effortlessly when debugging production:

```http
GET /api/orders/42 HTTP/2
Host: shop.example.com
Authorization: Bearer eyJhbGciOi...
Accept-Encoding: br, gzip
If-None-Match: "v1-a8f29c"
X-Request-Id: 9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d
```

```http
HTTP/2 200 OK
Content-Type: application/json
Content-Encoding: br
Cache-Control: private, max-age=60
ETag: "v1-a8f29c"
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

### Status Codes Every Architect Must Use Properly
- **2xx (Success)**: `200 OK`, `201 Created`, `202 Accepted` (async job queued!), `204 No Content`.
- **3xx (Redirect / Cache)**: `301 Moved Permanently` (browser caches forever — careful!), `302 Found` / `307` (temporary redirect), `304 Not Modified` (conditional `ETag` hit — saves bandwidth!).
- **4xx (Client Error — usually NOT counted against server availability SLO!)**: `400 Bad Request`, `401 Unauthorized` (unauthenticated), `403 Forbidden` (authenticated but not allowed), `404 Not Found`, `409 Conflict`, **`429 Too Many Requests`** (rate limited!).
- **5xx (Server Error — BURNS your SLO error budget!)**: `500 Internal Server Error`, `502 Bad Gateway` (upstream crashed/garbage), **`503 Service Unavailable`** (overloaded / load shedding!), `504 Gateway Timeout` (upstream too slow).

---

## 4. Hands-On Mini-Lab

Run this in your terminal to measure the real breakdown of a live HTTPS request:
```powershell
curl.exe -o NUL -s -w "dns: %{time_namelookup}s`ntcp: %{time_connect}s`ntls: %{time_appconnect}s`nttfb: %{time_starttransfer}s`ntotal: %{time_total}s`n" https://www.google.com
```
Observe how **DNS + TCP + TLS** often take more time than the server actually generating the response (`ttfb - tls`)!

---

**Next**: [[web-architecture-patterns]] | **Related**: [[dns-and-global-routing]], [[load-balancing-deep-dive]], [[network-and-transport-security]]
