# 3.3 Asynchronous Processing, Queues & Event Streams

#module-3 #async #queues #kafka #scalability

> **Learning Goal**: Know when to break synchronous request chains with queues or event logs, understand the architectural difference between Task Queues and Append-Only Logs (Kafka/PubSub), and build rock-solid idempotent consumers with backpressure, DLQs, and the Transactional Outbox pattern.

---

## 1. Why Asynchronous Decoupling Makes Systems Faster AND More Reliable

Suppose clicking "Place Order" synchronously does 6 things before returning `200 OK`:
1. Charge credit card (300 ms)
2. Reserve inventory (50 ms)
3. Generate PDF invoice (400 ms)
4. Send confirmation email via third-party SMTP (800 ms)
5. Update fraud analytics warehouse (200 ms)
6. Notify shipping partner API (600 ms)

**Problems**: Total user wait is **2.35 seconds**, and if the email provider goes down, **users cannot buy anything!**

### The Async Fix
Keep *only* the critical synchronous path (Payment + Inventory Reserve → `201 Created` in 350 ms). Publish an `OrderCreated` event to a durable broker; independent workers process PDF, Email, Analytics, and Shipping asynchronously!

```mermaid
flowchart LR
    API["Order API<br/>(Sync Path: 350 ms)"] -->|"1. Atomic Commit"| DB[("Order DB")]
    API -->|"2. Publish Event"| Broker[["Message Broker<br/>(Kafka / Cloud Pub/Sub)"]]
    Broker --> W1["Email Workers"]
    Broker --> W2["Invoice PDF Workers"]
    Broker --> W3["Analytics Pipeline"]
    W1 -->|"After 5 Retries Fail"| DLQ[["Dead-Letter Queue<br/>(DLQ)"]]
```

**Three Core Benefits**:
1. **Latency hiding**: User gets instant `202 Accepted` / `201 Created`.
2. **Load leveling (Shock Absorber)**: If traffic spikes 10x for 5 minutes, the queue buffers the surge and downstream workers drain it smoothly at their safe max rate without crashing the database!
3. **Failure isolation**: If the email provider is down for 1 hour, events stay durably queued and deliver automatically when it recovers.

---

## 2. Task Queues vs. Append-Only Event Logs (Crucial Distinction!)

| Dimension | Task / Work Queue (SQS, RabbitMQ, Cloud Tasks) | Distributed Event Log (Kafka, Pulsar, Kinesis) |
| :--- | :--- | :--- |
| **Mental Model** | "To-do list": Each message is processed by **one** worker, then **deleted** upon `ACK`. | "Immutable ledger": Events are appended to partitioned logs and retained for days/weeks; consumers track their own **offset**. |
| **Multiple Consumers** | Destructive read (need fan-out exchange/SNS topic to duplicate) | **Native multi-consumer fan-out**: Consumer Group A (Billing) and Consumer Group B (ML Training) read the exact same stream independently! |
| **Replayability** | No (once ACKed, it's gone) | **Yes** — rewind offset to yesterday to fix a bug or rebuild a search index! |
| **Ordering Guarantee** | Weak / best-effort (unless low-throughput FIFO queue) | **Strictly ordered per partition** (hash by `partition_key`, e.g., `order_id` or `user_id`) |
| **Scaling Mechanism** | Add more competing workers arbitrarily | Scale via **Partitions** (max parallelism in a Consumer Group = number of partitions!) |

> **Interview Warning on Kafka Partitions**: If your topic has 8 partitions and you spin up 20 consumers in one consumer group, **12 consumers sit completely idle!** Also, choosing a skewed partition key (like `country=US`) creates a **hot partition** bottleneck.

---

## 3. Delivery Semantics & Why Idempotency Is Mandatory

In distributed networks, packets drop and workers crash *after* doing work but *before* sending `ACK`. There are three delivery guarantees:
1. **At-Most-Once** (Fire and forget): Message may be lost, never duplicated. (OK for noisy metrics/logs.)
2. **At-Least-Once** (Industry standard default): Broker redelivers if no `ACK` arrives before visibility timeout. **Duplicates WILL happen!**
3. **Exactly-Once**: Extremely expensive and only true *within* a single closed system (e.g., Kafka-to-Kafka transactions). Across external boundaries (charging Stripe, sending an email), true end-to-end exactly-once is impossible without **At-Least-Once delivery + Idempotent Consumers**!

### How to Make Consumers Idempotent
- Include a unique `event_id` (UUID) in every message.
- Before applying side effects, insert `event_id` into a `processed_events` table (with a `UNIQUE` constraint) inside the **same database transaction** as the business update! If the duplicate arrives, the unique constraint catches it and the worker safely `ACK`s without repeating the action.

---

## 4. The Dual-Write Problem & Transactional Outbox Pattern (L5 Signal!)

Look closely at what happens when `Order API` tries to write to **two** systems:
```text
1. INSERT INTO orders ... (Postgres)  --> SUCCEEDS
2. Publish OrderCreated to Kafka       --> NETWORK FAILURE / CRASH!
```
Now the order exists in Postgres, **but the event was never published** — the customer never gets an email or shipment! Reversing the order fails too (event published, DB rolls back → ghost shipment!).

### Fix: The Transactional Outbox Pattern
1. Inside the **same ACID database transaction**, write both the `orders` row AND an `outbox_events` row.
2. A separate relay process (or **CDC — Change Data Capture** like Debezium reading the DB Write-Ahead Log) streams committed `outbox_events` rows into Kafka/PubSub and marks them published.
- Result: **Guaranteed atomic consistency** between database state and published events!

---

## 5. Production Hardening: Backpressure, Poison Pills & DLQs

1. **Poison Pill Messages**: Imagine a malformed JSON event crashes a worker every time it's parsed. The broker redelivers it infinitely, blocking the entire partition!
   - **Fix**: Cap retries (e.g., 5 attempts with exponential backoff), then route failed messages to a **Dead-Letter Queue (DLQ)**, alert on-call if DLQ depth > 0, and provide a replay tool once the bug is fixed.
2. **Queue Growth = Hidden Latency (Backpressure)**:
   - An unbounded queue can silently accumulate 5 million stale messages during a downstream slowdown, causing 4-hour delays and OOMing brokers.
   - **Fix**: Alert on **consumer lag (in seconds, not just count!)**, enforce **message TTLs** for time-sensitive events (don't send a 2FA SMS 4 hours late!), and shed low-priority producers upstream when queues exceed high-water marks.
3. **Priority Queues / Separate Lanes**: Never mix fast, high-priority jobs (password reset emails) in the same queue as slow bulk jobs (5M marketing newsletter blasts) — use separate queues/topics ([[overload-and-cascading-failures|bulkhead pattern]]).

---

## 6. Check Your Understanding

1. Your payment service processes `ChargeCard` events from a queue. A worker charges the user's card via Stripe, then crashes due to an OOMKill 5 ms *before* ACKing the message. What happens next, and how do you prevent double-charging?
2. Why does adding more consumer pods beyond the partition count in Kafka fail to reduce consumer lag?

---

**Next**: [[latency-and-tail-engineering]] | **Related**: [[distributed-systems-primitives]], [[case-study-realtime-feed]]
