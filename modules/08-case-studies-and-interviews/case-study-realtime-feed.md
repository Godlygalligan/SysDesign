# 8.6 Case Study 5: Real-Time Social Feed & Notification System

#module-8 #case-study #nalsd #fanout #consistency

> **Difficulty**: Low L5 (classic consumer web scale design testing **Hybrid Fan-out (The Celebrity Problem)**, cursor pagination, real-time push delivery, cache invalidation, and graceful degradation under viral spikes).

---

## Phase 1: Requirements, SLOs & Estimation Math

### Functional Scope
1. **Publish Post**: User posts text/media (`POST /v1/posts`).
2. **Follow / Unfollow**: Social graph (`POST /v1/users/{id}/follow`).
3. **Home Timeline Feed**: Paginated reverse-chronological (or ranked) feed of posts from followed accounts (`GET /v1/feed?cursor=...&limit=20`).
4. **Live Updates / Notifications**: Push new-post badge or mention notifications to active users within seconds.

### Non-Functional SLOs
- **Feed Read Availability**: **99.99%**; **Post Publish Availability**: **99.9%**.
- **Latency**: Feed read **< 200 ms p99**; Post publish **< 500 ms p99**; Feed propagation (freshness) **< 5 seconds** for normal accounts.
- **Consistency**: **Read-Your-Own-Writes** for the author (you immediately see your own post!); **Eventual Consistency** (1–5s) for followers.

### Back-of-the-Envelope Math
- **Users**: 200M DAU, average user follows 200 accounts; top celebrities have **50,000,000 (50M) followers**!
- **Writes (Posts)**: 20M posts/day $\approx \mathbf{200\text{ posts/sec}}$ avg ($\mathbf{1{,}000\text{ posts/sec}}$ peak).
- **Reads (Feed Loads)**: 200M DAU × 10 feed loads/day = 2B/day $\approx \mathbf{20{,}000\text{ reads/sec}}$ avg (**100,000 reads/sec** peak!).
- **Feed Cache RAM (Precomputed Timelines)**:
  - Keep the latest 500 `post_id`s (8 Bytes each = 4 KB/user) in Redis for active DAU (200M):
  - $200\text{M} \times 4\text{ KB} = \mathbf{800\text{ GB RAM}}$ (easily fits in ~16 × 64 GB Redis shards — storing ONLY `post_id`s, NOT full post text!).

---

## Phase 2: The Core Architectural Trade-Off — Fan-Out-on-Write vs. Fan-Out-on-Read

This is the centerpiece decision of any feed system:

| Strategy | How It Works | Read Cost | Write Cost | Fatal Flaw |
| :--- | :--- | :---: | :---: | :--- |
| **Fan-Out-on-Read (Pull)** | On `GET /feed`, query Social Graph for 200 followed IDs → fetch recent posts from all 200 → merge & sort live. | **Expensive!** (200-way scatter-gather on every feed load!) | $O(1)$ (1 DB write) | Violates `< 200 ms` p99 at 100k reads/sec! |
| **Fan-Out-on-Write (Push)** | When Alice posts, async workers push `post_id` into every follower's precomputed Redis feed list! | **$O(1)$ Blazing Fast!** (1 Redis `LRANGE`!) | $O(\text{followers})$ | **The Celebrity Problem**: Taylor Swift (50M followers) posts → pushing 50M Redis writes takes minutes and melts the queue & Redis cluster! |
| **Hybrid Fan-Out** *(L4/L5 Gold Standard)* | **Push** for regular accounts (< 50k followers); **Pull & Merge at read time** for Celebrity accounts ($\ge$ 50k followers)! | $O(1)$ precomputed list + merge a few cached celebrity timelines! | Bounded ($\le 50\text{k}$ writes per post) | Slightly more complex merge logic (totally worth it!) |

### System Architecture Diagram

```mermaid
flowchart TB
    Client["Web / Mobile Client"] --> GW["API Gateway / L7 LB"]
    GW --> PostSvc["Post Service"]
    GW --> FeedSvc["Feed Aggregation Service"]
    GW <-->|"SSE / WebSocket"| PushGW["Stateful Notification Gateway"]

    PostSvc -->|"1. Persist Post"| PostDB[("Post Store (Spanner / Sharded SQL)")]
    PostSvc -->|"2. Outbox -> Event"| Kafka[["Kafka: post_created"]]

    Kafka --> Fanout["Fan-Out Workers"]
    Fanout -->|"Check Follower Count"| GraphDB[("Social Graph Store")]
    Fanout -->|"Regular User (<50k)"| FeedCache[("Redis Feed Cache<br/>(user_id -> Sorted Set of post_ids)")]
    Fanout -->|"Celebrity (>=50k)"| CelebCache[("Redis Celebrity Post Cache<br/>(celeb_id -> recent post_ids)")]
    Fanout -->|"Mentions / Alerts"| PushPub[["Redis Pub/Sub / Kafka"]] --> PushGW

    FeedSvc -->|"1. Read Precomputed List"| FeedCache
    FeedSvc -->|"2. Merge Followed Celebs"| CelebCache
    FeedSvc -->|"3. Hydrate Post Content & Authors"| PostCache[("Post & User Content Cache")] --> PostDB
```

---

## Phase 3: Deep Dives & Subtle Edge Cases

### Deep Dive 1: Two-Step Hydration & Read-Your-Own-Writes
- **Store IDs, Not Full Blobs in Feed Lists**: If a user edits or deletes a post, you update **1 row** in `PostDB` + `PostCache` instead of hunting down 50,000 copies inside followers' feed lists!
- **Hydration**: `FeedService` takes the merged top 20 `post_id`s (using **Cursor Pagination** via `max_post_id` / Snowflake timestamp ID — never `OFFSET`!), then runs a single batched `MGET` against `PostCache` + `UserCache` (with fallback to `PostDB` on misses).
- **Author Read-Your-Own-Writes**: Immediately append the author's own `post_id` synchronously (or merge author's own latest posts on read) so Alice *always* sees her post instantaneously even if async fan-out lags by 3 seconds!

### Deep Dive 2: Inactive Users & Cold-Cache Rebuilds
Don't waste RAM or fan-out CPU writing timelines for 1 billion dormant accounts that haven't logged in for 6 months!
- Only fan-out to users active within the last **14–30 days** (tracked via a fast Bloom Filter or `last_active` cache).
- When a dormant user logs back in (cache miss), `FeedService` runs a one-time **Fan-Out-on-Read backfill** to warm their Redis timeline!

### Deep Dive 3: Real-Time Push Delivery at Scale (SSE / WebSockets)
- **Active Connections**: 20M simultaneous online users. Each tuned Go/Netty gateway pod holds **~100,000 idle persistent SSE/WebSocket connections** (~1–2 GB RAM) → **~200–300 Gateway pods** globally!
- **Routing**: Store `user_id → gateway_pod_id` in Redis (with heartbeat TTL). When a mention occurs, the notification worker routes the payload straight to the user's connected pod (or via Apple APNs / Google FCM for backgrounded mobile apps).
- **Deploy Hygiene**: When rolling `PushGW`, stagger connection closes with random client jitter (`reconnect after rand(1, 30s)`) to prevent a 20M-socket **reconnect thundering herd**!

---

## Phase 4: SRE Hardening, Abuse & Observability

### Failure Modes & Graceful Degradation
- **ML Ranking Service Slow/Down**: Set strict 50 ms timeout + Circuit Breaker → degrade cleanly to pure **reverse-chronological feed** (zero outage!).
- **Redis Feed Cache Shard Dies**: Fall back to read replica; if full cache cluster fails, enforce strict load shedding + serve cached popular/celebrity posts while warming.
- **Unfollow / Block Consistency**: Filter muted/blocked/unfollowed authors during the Hydration step so a blocked user's posts disappear **instantly** even before async cache cleanup finishes!

### Security & Privacy
- **Private Accounts AuthZ**: Verify follower relationship (`is_approved_follower`) at Hydration time (never leak private posts via shared `PostCache` without checking visibility ACLs!).
- **Spam / Bot Flood**: Per-user post rate limits (Token Bucket), duplicate content hashing, separate low-priority fan-out queue for newly created accounts (Bulkhead!).

### Observability
- **SLIs**: Feed load availability (99.99%), Feed p99 latency (<200 ms), Fan-out freshness lag (99% of regular posts delivered to follower caches in <5s).
- **Key Metrics**: Fan-out Kafka consumer lag, Celebrity vs Regular fan-out ratio, Hydration cache hit rate, Push Gateway open socket count & reconnect rate.

---

**Next**: [[interview-practice-bank]] | **Related**: [[async-messaging-and-queues]], [[caching-architecture]]
