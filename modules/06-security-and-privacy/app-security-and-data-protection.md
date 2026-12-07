# 6.3 Application Security, Encryption & Data Privacy by Design

#module-6 #security #privacy #encryption #owasp

> **Learning Goal**: Protect web applications from the highest-impact OWASP architectural flaws, design proper encryption-at-rest using KMS Envelope Encryption, manage secrets safely, and architect systems that comply with privacy laws (GDPR/CCPA) without breaking distributed backups.

---

## 1. OWASP Top Risks Every System Architect Must Design Out

You don't need to be a pentester — you need to prevent these **architectural classes of vulnerability**:

| Vulnerability | What Goes Wrong | Architectural Defense |
| :--- | :--- | :--- |
| **SQL / Command Injection** | Untrusted user input concatenated into SQL/shell strings (`"... WHERE name = '" + input + "'"`) | **Parameterized queries / Prepared statements** exclusively; ORM bindings; least-privilege DB accounts. |
| **Broken Object Level AuthZ (BOLA / IDOR)** | User 101 calls `GET /api/invoices/102` and gets User 102's invoice because the server checked AuthN ("logged in?") but skipped AuthZ ("owns invoice 102?") | Enforce object-level ownership checks in a centralized service/policy layer; use non-enumerable **UUIDs** (defense in depth — *never* a substitute for AuthZ!). |
| **XSS (Cross-Site Scripting)** | Attacker injects `<script>` into a comment/profile that executes inside another user's browser and steals cookies/data | Contextual output escaping (modern React/Angular templates), strict **Content-Security-Policy (CSP)** headers, `HttpOnly` session cookies, sanitize HTML uploads and serve user files from a **separate sandbox domain** (e.g., `googleusercontent.com`, NEVER `google.com`!). |
| **CSRF (Cross-Site Request Forgery)** | Malicious site tricks a logged-in user's browser into silently submitting `POST /transfer-money` using their ambient cookies | `SameSite=Lax/Strict` cookies + **Anti-CSRF synchronizer tokens** + verify `Origin`/`Referer` headers + never mutate state on `GET`! |
| **SSRF (Server-Side Request Forgery)** | Feature fetches a user-supplied URL (e.g., webhook or image preview); attacker supplies `http://169.254.169.254/latest/meta-data/` and steals the VM's cloud IAM credentials! | **Strict allowlist** of schemes/ports (`https` only), resolve DNS and block private/link-local/loopback IP ranges (`10.0.0.0/8`, `169.254.169.254`, `127.0.0.1`), route outbound fetches through an **isolated egress proxy** with zero internal network access, enforce **IMDSv2**! |
| **Credential Stuffing & Brute Force** | Bots replay millions of leaked password pairs against `/login` | Per-IP + per-account rate limiting, account lockout/progressive backoff, MFA/Passkeys, bot/CAPTCHA challenges, password hashing with **Argon2id** (or bcrypt/scrypt — **NEVER** raw SHA-256 or MD5!). |

> **Why Google Serves User Uploads from `googleusercontent.com`**: If a user uploads a malicious HTML/SVG file containing JavaScript and you serve it from `app.example.com/uploads/evil.svg`, it runs under `example.com`'s browser origin and steals session cookies! Hosting untrusted user files on a **completely separate domain** isolates cookies via the browser Same-Origin Policy!

---

## 2. Encryption at Rest & KMS Envelope Encryption

Encrypting disks alone isn't enough when multiple tenants or sensitive fields (SSNs, credit cards) share a storage cluster. Production cloud systems use **Envelope Encryption** backed by a **KMS (Key Management Service)** with Hardware Security Modules (HSMs):

```mermaid
flowchart LR
    Data["Plaintext Data / File"] -->|"Encrypt locally (AES-256-GCM)"| Cipher["Ciphertext Data"]
    DEK["Unique Data Encryption Key<br/>(DEK, generated in RAM)"] -->|"Used to encrypt"| Cipher
    DEK -->|"Send tiny 32-byte DEK to KMS"| KMS["KMS / HSM<br/>(Holds Master KEK)"]
    KMS -->|"Returns Encrypted DEK"| Wrap["Wrapped DEK<br/>(Stored alongside Ciphertext)"]
```

### Why Envelope Encryption Scales (Instead of Sending All Data to KMS!)
1. **Performance & Cost**: KMS only encrypts/decrypts tiny **32-byte DEKs** (never multi-gigabyte files!) — your app encrypts payloads locally at GB/s using hardware AES-NI.
2. **Easy Key Rotation**: Rotating the Master Key (**KEK**) in KMS only re-wraps small DEKs without re-encrypting petabytes of data!
3. **Crypto-Shredding (Instant Data Deletion!)**: If each user has their own DEK, deleting that user's DEK renders all their backups and logs **cryptographically unreadable instantly**!

---

## 3. Secrets Management & Supply Chain Security

- **Secrets Management**: Store third-party API keys, DB credentials, and signing keys in a dedicated Secrets Manager (**Google Secret Manager**, HashiCorp Vault, AWS Secrets Manager) — **never** in Git repos, Docker image layers, or unencrypted CI logs!
- **Dynamic Short-Lived Secrets**: Vault/IAM can mint temporary DB credentials per pod that auto-expire in 1 hour — eliminating manual password rotations!
- **Software Supply Chain (SLSA / Binary Authorization)**: Only deploy container images that are **cryptographically signed by your CI build pipeline**, scanned for CVEs, and built with pinned dependency hashes (SBOM).

---

## 4. Privacy by Design, Audit Logging & Data Residency (L5 Signal!)

In global systems (GDPR in EU, CCPA in California, HIPAA/PCI-DSS):
1. **Data Minimization & PII Isolation**: Keep PII (name, email, address) in a dedicated, tightly locked **Identity Vault** indexed by an opaque `user_uuid`. Analytics pipelines, caches, and logs reference *only* `user_uuid` — **never** raw emails, SSNs, or JWTs! (Scrub secrets/PII automatically in log pipelines!)
2. **Right to Be Forgotten (GDPR Deletion)**: Deleting a user from Postgres is easy — what about Kafka logs, Redis caches, Elasticsearch, BigQuery warehouses, and 30-day cold backups?
   - **Architectural Solution**: Store PII only in the Identity Vault (or use **per-user Crypto-Shredding DEKs**) + asynchronous deletion tombstones propagating to derived indices + automated backup TTL expiry!
3. **Data Residency (Geo-Pinning)**: Pin EU user records to `europe-west` storage buckets/Spanner partitions so raw personal data never crosses legal borders.
4. **Tamper-Evident Audit Logs**: Every admin action, permission change, and sensitive data access writes an immutable, append-only audit log (`who, what, when, target, reason`) shipped to a separate write-only security bucket.

---

## 5. Check Your Understanding

1. You are building a "Webhook Delivery Service" where customers configure a URL and your servers `POST` event payloads to it. What **critical security vulnerability** does this introduce, and how do you architecturally neutralize it? *(Answer: SSRF!)*
2. How does **per-user Crypto-Shredding** solve the nightmare of honoring GDPR deletion requests across immutable 30-day database backups?

---

**Next**: Module 7 — [[observability-pillars]] | **Related**: [[authn-authz-and-identity]], [[case-study-url-shortener]]
