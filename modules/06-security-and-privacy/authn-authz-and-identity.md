# 6.2 Authentication (AuthN), Authorization (AuthZ) & Identity

#module-6 #security #auth #identity

> **Learning Goal**: Design secure user and machine authentication/authorization architectures. Master Sessions vs. JWTs, OAuth 2.0 + OIDC, RBAC vs. ABAC vs. ReBAC (Google Zanzibar), and workload identity.

---

## 1. AuthN vs. AuthZ (Keep Them Separate!)

- **Authentication (AuthN)** — *"Who are you?"* (Verifying identity via password+MFA, Passkey/WebAuthn, OAuth/OIDC token, or mTLS workload cert.)
- **Authorization (AuthZ)** — *"What are you allowed to do?"* (Checking whether `user:alice` has `editor` permission on `doc:42`.)

---

## 2. Web Authentication: Sessions vs. JWTs

We introduced session state in [[stateless-vs-stateful]]; here is the full security architecture:

### Option A: Cookie + Server-Side Session (Redis/DB)
- Browser stores `Set-Cookie: sid=<cryptographic-random-256bit>; HttpOnly; Secure; SameSite=Lax`.
  - **`HttpOnly`**: JavaScript (`document.cookie`) cannot read it → protects against **XSS token theft**!
  - **`Secure`**: Only transmitted over HTTPS.
  - **`SameSite=Lax` (or `Strict`)**: Prevents cross-site requests from attaching the cookie → major defense against **CSRF**!
- **Best for**: Traditional browser web apps where instant logout/revocation matters.

### Option B: JWT (JSON Web Token — `Header.Payload.Signature`)
- Signed using asymmetric cryptography (**RS256 / ES256**): Auth Service signs with **Private Key**, API Gateway & microservices verify locally with **Public Key** (published via **JWKS** endpoint, cached in memory!).
- **Three Common JWT Security Bugs (Mention in Interviews!)**:
  1. **Storing secrets in the JWT payload**: JWT payloads are Base64URL-encoded, **NOT encrypted** — anyone can decode them! Never put PII/passwords inside a JWT.
  2. **Storing JWT in `localStorage`**: Any XSS vulnerability steals the token immediately. Prefer `HttpOnly` cookies for browsers!
  3. **Long-lived JWTs without revocation**: A 30-day JWT stays valid for 30 days even if the user's laptop is stolen!
     - **Standard Fix**: **Short-lived Access Token (5–15 min)** + **Stateful Refresh Token** (stored in DB/Redis, rotated on every use with reuse detection!).

---

## 3. OAuth 2.0 & OpenID Connect (OIDC)

When your app supports *"Sign in with Google"* or delegates access to third-party APIs:
- **OAuth 2.0** = Delegated **Authorization** (*"Allow PhotoPrintApp to read my Google Photos"* → yields an **Access Token**).
- **OIDC (OpenID Connect)** = Thin **Authentication** layer built on top of OAuth 2.0 → yields a signed **ID Token (JWT)** telling your app *who* the user is (`sub`, `email`).

### Authorization Code Flow with PKCE (The Modern Gold Standard)

```mermaid
sequenceDiagram
    participant User as User Browser / App
    participant App as Your Web Backend
    participant IdP as Identity Provider (Google / Okta)

    User->>App: Click "Sign in with Google"
    App-->>User: Redirect to IdP (/authorize + code_challenge + state)
    User->>IdP: Authenticate + MFA + Consent
    IdP-->>User: Redirect back to App (/callback?code=XYZ&state=...)
    User->>App: Send auth code XYZ
    App->>IdP: Back-channel POST /token (code=XYZ + client_secret + code_verifier)
    IdP-->>App: ID Token + Access Token + Refresh Token
    App-->>User: Set HttpOnly Session Cookie
```
*Why does the code exchange happen over the backend channel (plus **PKCE**)?* So the actual Access/Refresh tokens **never** appear in browser URL history or get intercepted by malicious mobile apps!

---

## 4. Authorization Models (RBAC, ABAC & Google Zanzibar / ReBAC)

| Model | How It Works | Best For | Limitation |
| :--- | :--- | :--- | :--- |
| **RBAC** (Role-Based) | Users → Roles (`admin`, `viewer`) → Permissions (`order:delete`) | Internal tools, straightforward SaaS tiers | Role explosion when permissions depend on specific resources ("can edit *only* Document #42") |
| **ABAC** (Attribute-Based) | Dynamic policy rules on attributes (`user.dept == doc.dept && time < 18:00 && ip in CorpVPN`) | Compliance, enterprise policies (OPA / Cedar) | Harder to audit "who has access to Resource X?" |
| **ReBAC** (Relationship-Based — **Google Zanzibar**) | Models permissions as a **graph of relationships** (`user:alice` is `member` of `group:eng` which is `editor` of `folder:Q4` which is `parent` of `doc:42`) | Google Drive, Docs, GitHub, YouTube, complex collaborative sharing! | Requires careful graph caching & consistency tokens (**Zookies** in Zanzibar) to prevent the **"New Enemy" stale-permission bug!** |

> **L5 Insight (The Zanzibar "New Enemy" Problem)**: Alice revokes Bob's access to `doc:42`, then 1 second later writes secret text into `doc:42`. If the authorization cache serves a **stale** permission check while storage serves the **new** text, Bob reads the secret! Zanzibar solves this with opaque consistency tokens (**Zookies**) ensuring AuthZ is evaluated at a snapshot *at least as fresh* as the document!

---

## 5. Machine-to-Machine & Workload Identity

How does `order-service` authenticate to `Cloud SQL` or `Stripe` without hardcoding static passwords in Git?
- **Never use static long-lived API keys between internal services!**
- **Workload Identity (GCP Workload Identity / AWS IAM Roles / SPIFFE)**: The orchestrator (Borg/K8s) injects a short-lived, cryptographically attested identity token/cert into each pod based on its Service Account, automatically rotated every hour!
- **Principle of Least Privilege**: Every microservice gets its own narrow Service Account (`order-svc` can read/write `orders` table only — never `DROP TABLE` or read `payroll`!).

---

## 6. Check Your Understanding

1. A colleague suggests storing a 7-day JWT inside `localStorage` so they don't have to build a Redis session store. Name **two** distinct security risks with this design and propose a better alternative.
2. Why must every backend endpoint re-check **resource ownership** (`WHERE order_id = ? AND user_id = ?`) even after verifying the user's JWT? *(Hint: IDOR — covered next in [[app-security-and-data-protection]]!)*

---

**Next**: [[app-security-and-data-protection]] | **Related**: [[stateless-vs-stateful]], [[network-and-transport-security]]
