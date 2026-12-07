# 2.1 DNS & Global Traffic Routing

#module-2 #networking #dns #global-scale

> **Learning Goal**: Understand how global applications steer millions of users across continents to the closest *healthy* datacenter using DNS and Anycast BGP — and know why relying solely on DNS for emergency failover fails in real outages.

---

## 1. How DNS Resolution Works Under the Hood

DNS is a globally distributed, hierarchical key-value cache mapping human-readable domain names (`api.example.com`) to IP addresses (`A` for IPv4, `AAAA` for IPv6) or aliases (`CNAME`).

```mermaid
sequenceDiagram
    participant C as Client (Stub Resolver)
    participant R as Recursive Resolver (ISP / 8.8.8.8)
    participant Root as Root Nameserver (.)
    participant TLD as TLD Nameserver (.com)
    participant Auth as Authoritative NS (example.com)

    C->>R: What is IP of api.example.com?
    Note over R: Cache miss
    R->>Root: api.example.com?
    Root-->>R: Ask .com TLD NS
    R->>TLD: api.example.com?
    TLD-->>R: Ask ns1.example.com (Authoritative)
    R->>Auth: api.example.com?
    Auth-->>R: 203.0.113.50 (TTL = 60s)
    Note over R: Cache result for 60s
    R-->>C: 203.0.113.50 (TTL = 60s)
```

### Critical Record Types for Architects
- **`A` / `AAAA`**: Maps hostname → IPv4 / IPv6 address.
- **`CNAME`**: Maps hostname → another hostname (adds an extra DNS lookup unless flattened at the apex). Cannot be placed at the zone apex (`example.com`) per RFC — cloud providers solve this with proprietary `ALIAS`/`ANAME` records.
- **`NS`**: Delegates a subdomain to authoritative nameservers.
- **`TXT`**: Domain ownership verification, SPF/DKIM/DMARC email security.

---

## 2. Global Traffic Steering: GeoDNS vs. Anycast BGP

When your service runs in `us-west`, `us-east`, `europe-west`, and `asia-east`, how does a user in Tokyo reach `asia-east` instead of crossing the Pacific?

### Strategy 1: Global Server Load Balancing (GSLB / GeoDNS)
Your **Authoritative Nameserver** inspects the requester's IP geolocation (or **EDNS Client Subnet / ECS** header) and returns the regional VIP (Virtual IP) of the closest healthy region.
- **Latency-based routing**: Returns the region with the lowest measured RTT.
- **Weighted routing**: Sends 90% traffic to Region A, 10% to Region B (great for region drains or canary testing).
- **Health-checked failover**: If `asia-east` fails external probes, the authoritative DNS stops returning its IP and returns `us-west` instead.

### Strategy 2: Anycast BGP (How Google, Cloudflare & Major CDNs Do It)
Instead of returning different IPs per region, **every edge PoP worldwide advertises the exact same IP address prefix via BGP (Border Gateway Protocol)**. Internet routers automatically forward packets to the topologically nearest PoP!

```mermaid
flowchart TB
    U1["User in Tokyo"] -->|"Routes to 142.250.0.1"| PoP1["Edge PoP: Tokyo<br/>(Anycast IP 142.250.0.1)"]
    U2["User in London"] -->|"Routes to 142.250.0.1"| PoP2["Edge PoP: London<br/>(Anycast IP 142.250.0.1)"]
    U3["User in New York"] -->|"Routes to 142.250.0.1"| PoP3["Edge PoP: New York<br/>(Anycast IP 142.250.0.1)"]
    PoP1 & PoP2 & PoP3 -->|"Google Private Fiber Backbone"| Backends["Healthy Serving Clusters"]
```

| Dimension | GeoDNS / GSLB | Anycast BGP |
| :--- | :--- | :--- |
| **Failover Speed** | Minutes (limited by DNS TTL & sticky caches) | **Seconds** (withdraw BGP route → routers re-converge immediately) |
| **DDoS Absorption** | Single regional IP absorbs full attack | Attack traffic stays localized at nearest PoPs globally |
| **Granular Load Shedding** | High (authoritative NS can steer 7% away from an overloaded region) | Harder (BGP routes by network hops, not server CPU load — must combine with L7 proxy steering!) |
| **TCP Stability Risk** | Safe (same IP per region) | Mid-connection BGP flap can route packets to a different PoP, breaking TCP (mitigated by stable edge routing + QUIC/HTTP3) |

> **Google Architecture Pattern**: Combine **both**! Use **Anycast** to get users onto the nearest Edge PoP (terminating TCP/TLS within ~10–20 ms of the user) and **intelligent L7 software routing** over private fiber to steer requests to whichever backend cluster has capacity!

---

## 3. DNS TTL Trade-offs & Why DNS Failover Bites SREs

### The TTL Dilemma
- **High TTL (e.g., 3600s – 86400s)**: Fewer DNS queries, faster lookups, cheaper DNS bill, survives brief authoritative DNS outage. **Catastrophic during failover**: users keep hitting the dead IP for up to 24 hours!
- **Low TTL (e.g., 30s – 60s)**: Fast failover, but higher DNS query volume and slightly higher tail latency on cache expiry.

### 4 Real-World DNS Pitfalls (L5 Signal!)
1. **Disobedient Resolvers & Clients**: Even if you set `TTL=30s`, buggy ISPs, mobile carriers, and older JVMs (which historically cached DNS *forever*!) ignore short TTLs and keep hammering a dead datacenter.
2. **EDNS Client Subnet (ECS) Blindness**: If a user in Brazil uses a corporate VPN or DNS resolver in Virginia without ECS, GeoDNS thinks the user is in Virginia and routes them thousands of miles away.
3. **DNS Cascading Failure (Thundering Herd on Low TTL)**: If your authoritative DNS has an outage and your TTL was 10s, the entire internet's caches expire in 10 seconds and your site disappears completely.
4. **Long-Lived Connections Ignore DNS**: Changing DNS **does not move existing HTTP/2, gRPC, or WebSocket connections** — clients only re-resolve DNS when opening a *new* connection (unless the server actively sends HTTP/2 `GOAWAY` or closes connections).

---

## 4. Check Your Understanding

1. A major datacenter in `us-east` goes completely dark. You update your GeoDNS record (which had `TTL=300s`) to point to `us-west`. Why are 15% of users *still* failing 20 minutes later?
2. Why does terminating TLS at an **Anycast Edge PoP** 15 ms away from a user speed up a request to an origin server 120 ms away? *(Hint: Count the TCP + TLS 1.3 handshake RTTs!)*

---

**Next**: [[load-balancing-deep-dive]] | **Related**: [[cdn-and-edge-caching]], [[multi-region-and-disaster-recovery]]
