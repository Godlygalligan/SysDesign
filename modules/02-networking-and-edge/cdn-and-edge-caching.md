# 2.3 CDNs & Edge Caching

#module-2 #networking #cdn #caching #performance

> **Learning Goal**: Understand how Content Delivery Networks slash global latency and absorb 90–99% of read bandwidth, how HTTP caching headers work, how Origin Shielding protects your backend, and how to invalidate cached content safely.

---

## 1. Why CDNs Are Non-Negotiable at Web Scale

Recall our math from [[back-of-the-envelope-math]]: serving 500 KB images at 100,000 QPS requires **500 Gbps of egress** and forces users in Sydney to wait **~200 ms RTT × 2–3 round trips** if the origin sits in Virginia.

A **CDN (Content Delivery Network)** — such as Cloudflare, Fastly, Akamai, CloudFront, or Google Cloud CDN — places caching reverse proxies (**Edge PoPs**) inside hundreds of cities worldwide, often directly peered with local ISPs.

```mermaid
flowchart LR
    U1["User (Tokyo)"] -->|"10 ms RTT"| E1["Edge PoP (Tokyo)<br/>Cache HIT = 95%"]
    U2["User (Paris)"] -->|"12 ms RTT"| E2["Edge PoP (Paris)<br/>Cache HIT = 95%"]
    E1 & E2 -->|"5% Cache Misses"| Shield["Origin Shield (Mid-Tier Cache)<br/>Coalesces Misses"]
    Shield -->|"Collapsed Misses"| Origin["Origin Cluster<br/>(LB + App + GCS/S3)"]
```

### What a CDN Buys You
1. **Drastically Lower Latency**: Terminates TCP + TLS at the Edge (~10 ms away instead of 150 ms) and serves cached assets immediately.
2. **Massive Cost & Origin Offload**: Absorbs 90–99% of static (JS, CSS, images, video chunks) and semi-dynamic read traffic (product pages, public profiles, DNS/config files).
3. **DDoS Absorption**: Edge PoPs absorb volumetric floods (Tbps-scale) before packets ever approach your origin VPC (see [[network-and-transport-security]]).

---

## 2. Pull CDN vs. Push CDN

| Model | How Content Gets to the Edge | Best For | Trade-off |
| :--- | :--- | :--- | :--- |
| **Pull CDN (Most Common)** | On first user request (miss), Edge fetches from Origin, serves user, and caches per `Cache-Control` TTL. | Websites, images, dynamic APIs, long-tail catalogs (millions of items where most are rarely viewed) | First request per PoP suffers cold miss latency. |
| **Push CDN** | Origin proactively uploads assets to all Edge PoPs when published. | Large, high-demand releases (OS updates, AAA game patches, blockbuster movie drops) | Wastes edge storage if items aren't requested in every region; higher operational push complexity. |

---

## 3. Protecting the Origin: Origin Shielding & Request Collapsing

Imagine a viral tweet links to a brand-new 2 MB photo (`photo-999.jpg`) that isn't cached yet. **100,000 users across 100 Edge PoPs** click it in the exact same second!
- **Without protection**: All 100 PoPs × 1,000 concurrent requests/PoP = **100,000 simultaneous requests hit your Origin** (a global [[caching-architecture|cache stampede]]!).

### Two Essential CDN Defenses
1. **Request Collapsing (Coalescing)**: Inside a single PoP, if 1,000 users request the exact same uncached URL simultaneously, the PoP holds 999 requests and sends **only 1 request** upstream, then fans the response out to all 1,000 users.
2. **Origin Shield (Mid-Tier Cache)**: Instead of 200 global PoPs each fetching `photo-999.jpg` directly from your Origin (200 origin hits), all PoPs route misses through 1–3 regional **Origin Shield** caches. The Shield collapses those 200 misses into **1 single origin fetch**!

---

## 4. HTTP Caching Headers Every SRE Must Master

CDNs and browsers obey explicit HTTP response headers:

```http
Cache-Control: public, max-age=31536000, immutable
```
*(Static versioned asset like `app.8f91a2.js`: cache in browser AND CDN for 1 year, never even revalidate!)*

```http
Cache-Control: public, s-maxage=300, max-age=60, stale-while-revalidate=600, stale-if-error=86400
```
*(Semi-dynamic homepage/catalog API — **L5 SRE gold**!)*
- `public`: Shared caches (CDNs) may store this. (**NEVER** set `public` on personalized/authenticated responses — or User B will receive User A's private account page! Use `private, no-store` for sensitive data!)
- `max-age=60`: Browser caches for 60s.
- `s-maxage=300`: Shared CDN caches for 300s (overrides `max-age` for CDNs).
- `stale-while-revalidate=600`: After expiry, immediately serve the slightly stale copy to the user (zero wait!) while refreshing asynchronously in the background.
- `stale-if-error=86400`: **Massive reliability win!** If your Origin goes down (`500/503`), the CDN keeps serving the last known good cached copy for up to 24 hours instead of showing an outage page!

### Conditional Requests (`ETag` & `304 Not Modified`)
When a cached item expires, the client sends `If-None-Match: "v42"`. If the resource hasn't changed, the origin returns `304 Not Modified` with an **empty body**, saving huge bandwidth.

### The `Vary` Header Trap
`Vary: Accept-Encoding` tells the CDN to cache separate copies for `gzip` vs `brotli`.
- **Danger**: Setting `Vary: User-Agent` or `Vary: Cookie` fragments your cache into millions of unique keys, destroying your CDN hit rate from 98% down to 2%!

---

## 5. Cache Invalidation at the Edge

*"There are only two hard things in Computer Science: cache invalidation and naming things."*

1. **Content-Addressed / Fingerprinted URLs (Best Practice for Static Assets)**:
   - Never overwrite `/static/app.js` in place! Publish `/static/app.<sha256-hash>.js` with `max-age=1 year, immutable`.
   - Zero invalidation needed, instant rollbacks, no mixed old-CSS/new-JS bugs!
2. **Short TTL + `stale-while-revalidate`**:
   - For semi-dynamic pages (news articles, product prices, leaderboards), a 10–60s CDN TTL absorbs massive spikes while staying fresh enough.
3. **Surrogate Keys / Tag-Based Instant Purge**:
   - Tag cached responses with headers like `Surrogate-Key: product-42 category-shoes`. When product 42's price changes, issue a single CDN purge API call for tag `product-42` (propagates globally in < 1 second on Fastly/Cloudflare).
   - **Caution**: Never purge `*` (entire CDN cache) during peak traffic — the resulting origin stampede can knock your entire site offline!

---

## 6. Check Your Understanding

1. An engineer adds `Cache-Control: public, max-age=300` to `/api/me/billing` by accident in a proxy config. What catastrophic security incident happens immediately?
2. How does `stale-if-error` turn a CDN from a pure *performance* optimization into a *reliability* defense?

---

**Next**: Module 3 — [[compute-and-autoscaling]] | **Related**: [[caching-architecture]], [[case-study-global-media-platform]]
