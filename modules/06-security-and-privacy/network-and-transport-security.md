# 6.1 Network & Transport Security (TLS, mTLS, Zero Trust & DDoS Defense)

#module-6 #security #networking #tls #ddos

> **Learning Goal**: Secure every packet entering and traveling inside your architecture. Understand TLS 1.3 & automated certificate rotation, Zero Trust (Google BeyondCorp/BeyondProd & mTLS), network segmentation, WAFs, and multi-layered DDoS defense.

---

## 1. Defense in Depth: Never Rely on a Single Wall

Old architectures used the "castle-and-moat" model: one big firewall at the perimeter, and unencrypted HTTP trusted inside the datacenter. If an attacker breached *one* pod (e.g., via a vulnerable dependency), they could sniff passwords and attack every internal database freely.

**Google's Zero Trust Philosophy (BeyondCorp & BeyondProd)**:
> *"Never trust a network location (IP address or VPC). Authenticate, authorize, and encrypt EVERY request — both from the internet and between internal microservices."*

```mermaid
flowchart LR
    Internet["Untrusted Internet"] --> Edge["Edge Scrubbing & Anycast<br/>(L3/L4 DDoS + WAF + TLS 1.3)"]
    Edge -->|"mTLS (SPIFFE/ALTS)"| GW["API Gateway<br/>(AuthN + Rate Limit)"]
    GW -->|"mTLS + AuthZ Policy"| App["App Service<br/>(Private Subnet, No Public IP)"]
    App -->|"TLS + IAM Auth"| DB[("Database<br/>(Encrypted at Rest)")]
```

---

## 2. TLS 1.3 & Mutual TLS (mTLS)

### How TLS 1.3 Works (High-Level)
1. **Authentication**: Server presents its X.509 certificate signed by a trusted Certificate Authority (CA), proving `shop.example.com` is authentic (prevents Man-in-the-Middle).
2. **Key Exchange (Forward Secrecy)**: Client and server run Ephemeral Diffie-Hellman (**ECDHE**) to derive a shared symmetric session key (`AES-256-GCM` or `ChaCha20-Poly1305`) in **1 RTT**. Because keys are ephemeral, even if the server's private key leaks years later, previously recorded encrypted traffic *cannot* be decrypted!
3. **Integrity**: Authenticated encryption (AEAD) detects any bit tampering on the wire.
4. **HSTS (`Strict-Transport-Security`)**: Tells browsers to refuse plaintext HTTP forever (stops SSL-stripping attacks).

### Mutual TLS (mTLS) for Internal Microservices
In standard browser TLS, only the **server** presents a certificate. In **mTLS** (used by Google ALTS, Istio/Envoy, SPIFFE/SPIRE):
- **Both** client service (`order-svc`) and server service (`payment-svc`) present short-lived cryptographic workload certificates (rotated automatically every few hours!).
- `payment-svc` verifies: *"Is the caller cryptographically proven to be `order-svc`, and is `order-svc` allowed to call `Charge()`?"*

### SRE Operational Trap: Expired Certificates!
An expired TLS certificate causes an **instant 100% hard outage** across all browsers and microservices!
- **Mandatory Safeguards**: Automated short-lived issuance/rotation (ACME / Let's Encrypt / Cert-Manager / internal CA) + synthetic black-box monitoring alerting at **30 days and 14 days** before expiration!

---

## 3. Network Segmentation & WAF

- **VPC & Private Subnets**: Place databases, caches, and internal microservices in **private subnets with zero public IP addresses** and deny-by-default firewall / Security Group / NetworkPolicy rules (e.g., *only* `app-tier` can reach `db-tier:5432`).
- **Egress Filtering (Often Forgotten!)**: Restrict outbound internet access from production pods! If an attacker achieves Remote Code Execution (RCE) or SSRF, egress rules stop them from exfiltrating your database to an attacker IP or downloading malware.
- **WAF (Web Application Firewall)**: L7 inspection at the Edge (Cloud Armor / Cloudflare WAF) blocking known exploit signatures (SQL injection payloads, XSS patterns, bad bots, geo-blocks, credential stuffing) *before* traffic hits your app servers.

---

## 4. Multi-Layer DDoS Mitigation (L3/L4 vs. L7)

Distributed Denial of Service (DDoS) attacks come in two flavors — and require completely different defenses:

| Attack Type | Examples | How It Breaks You | Architectural Defense |
| :--- | :--- | :--- | :--- |
| **Volumetric & Protocol (L3/L4)** | UDP amplification (DNS/NTP reflection), TCP **SYN floods** (exhausting kernel half-open connection tables) | Saturates internet uplinks (hundreds of Gbps–Tbps) or L4 LB state tables | **Anycast Edge Scrubbing** (Cloud Armor / Cloudflare absorbs Tbps globally), **SYN Cookies** (stateless TCP handshake validation), drop non-TCP/UDP protocols at border routers |
| **Application Layer (L7)** | HTTP floods targeting expensive endpoints (`/search`, `/login`, `/report`), Slowloris (trickling headers slowly to hold threads) | Looks like valid HTTPS traffic; exhausts app CPU, worker threads, or DB connections | **Edge CDN Caching**, **WAF + Bot Management / JS Challenges**, **Per-IP / Per-ASN / Per-Fingerprint Rate Limiting**, strict header/body timeouts at L7 reverse proxy, **Load Shedding** |

> **SRE Tip**: Never expose your origin server's real IP directly in public DNS records (`A` records or old subdomains like `dev.example.com`)! Attackers scan DNS history to find the origin IP and DDoS it directly, bypassing your CDN/WAF completely. Lock origin firewall rules so **only** your CDN/Edge IP ranges (or mTLS edge cert) can connect!

---

## 5. Check Your Understanding

1. Why does an **L3/L4 SYN Flood** fail to be stopped by an application-level rate limiter running inside your Python/Go web server?
2. What is **Perfect Forward Secrecy (PFS)** in TLS 1.3, and why does it protect recorded network traffic even if a server's private key is later stolen?

---

**Next**: [[authn-authz-and-identity]] | **Related**: [[load-balancing-deep-dive]], [[cdn-and-edge-caching]]
