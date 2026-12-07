# 4.2 NoSQL, Storage Engines & Specialized Datastores

#module-4 #data #nosql #storage

> **Learning Goal**: Know *how* B+Trees vs. LSM-Trees behave on disk, and choose accurately across Key-Value, Wide-Column (Bigtable/Cassandra), Document, Search, Object/Blob, and Time-Series stores during L4/L5 design discussions.

---

## 1. The Storage Engine Divide: B+Tree vs. LSM-Tree

Under the hood, almost every database uses one of two disk engines. Knowing this immediately signals strong L4/L5 depth:

```mermaid
flowchart LR
    subgraph BT["B+Tree (Postgres, MySQL InnoDB)"]
        W1["Random Write"] --> WAL1["Append WAL"] --> Page["Update 4KB/16KB Page<br/>In-Place on Disk"]
    end
    subgraph LSM["LSM-Tree (Bigtable, RocksDB, Cassandra)"]
        W2["High-Speed Write"] --> WAL2["Append WAL"] --> Mem["In-Memory MemTable<br/>(Sorted)"]
        Mem -->|"Flush"| SST["Immutable SSTables<br/>(Sequential Disk Files)"]
        SST -->|"Background"| Comp["Compaction<br/>(Merge & Dedupe)"]
    end
```

| Dimension | B+Tree (Read-Optimized) | LSM-Tree (Write-Optimized) |
| :--- | :--- | :--- |
| **Write Pattern** | Random in-place page updates → lower write throughput, higher write amplification | Sequential append to WAL + RAM MemTable → **10x+ higher sustained write throughput!** |
| **Read Pattern** | Fast, predictable ($O(\log N)$ single tree lookup) | Must check MemTable + multiple SSTable levels (uses **Bloom Filters** to skip SSTables that don't contain the key!) |
| **Operational Caveat** | Page fragmentation / vacuum bloat | **Background Compaction storms** cause temporary disk I/O & **p99 latency spikes!** |
| **Used By** | PostgreSQL, MySQL, SQLite, Spanner (partially) | Google Bigtable, Cassandra, DynamoDB, RocksDB, ScyllaDB, ClickHouse |

---

## 2. Specialized Datastore Guide (Pick the Right Tool for the Workload)

### 1. Key-Value Stores (DynamoDB, Redis, etcd)
- **Model**: `key → opaque value` (primary key lookups only).
- **Strengths**: Predictable single-digit millisecond latency at massive scale (millions of QPS), trivial hash partitioning.
- **Best For**: Shopping carts, user sessions, rate-limit counters, feature flags, URL shortener mappings ([[case-study-url-shortener]]).
- **Avoid When**: You need ad-hoc queries across arbitrary columns or complex joins.

### 2. Wide-Column Stores (Google Bigtable, Apache Cassandra, HBase, ScyllaDB)
- **Model**: Sparse, sorted multidimensional map: `(row_key, column_family:qualifier, timestamp) → value`.
- **Strengths**: Built on LSM-Trees → **insane write throughput** (millions of writes/sec), horizontal scaling to petabytes, super-fast range scans along the sorted `row_key`.
- **Best For**: Time-series metrics ([[case-study-metrics-monitoring]]), IoT telemetry, chat message history (`row_key = channel_id#reverse_timestamp`), web crawlers, AdTech click logs.
- **Classic SRE Pitfall (Hotspotting in Bigtable!)**: Never start a `row_key` with a monotonically increasing timestamp (`2026-12-04T20:00:00#sensor1`) or sequential integer! Because rows are lexicographically sorted into tablets, **100% of new writes hammer the single last tablet server!**
  - **Fix**: Put a high-cardinality prefix first (`sensor_id#timestamp` or `hash_prefix#timestamp`).

### 3. Document Stores (MongoDB, Firestore)
- **Model**: Hierarchical JSON/BSON documents with flexible schemas and secondary indexes.
- **Strengths**: Rapid schema evolution, natural fit for self-contained hierarchical aggregates (e.g., a product catalog where shirts have `size/color` and laptops have `CPU/RAM/screen`).
- **Avoid When**: Highly relational many-to-many graphs or heavy multi-document ACID joins.

### 4. Full-Text Search Engines (Elasticsearch / OpenSearch)
- **Model**: **Inverted Index** mapping every normalized word/token → sorted posting list of document IDs containing it (`"latency" → [doc12, doc89, doc404]`).
- **Strengths**: Sub-second fuzzy text search, autocomplete, faceted filtering, log analytics.
- **SRE Warning**: Treat Elasticsearch as a **derived secondary index, NEVER your primary system of record!** Writes are near-real-time (eventual refresh ~1s), splits/re-indexing are heavy, and cluster split-brain/heap OOMs are notorious. Always source-of-truth in SQL/Blob and sync asynchronously via CDC/Kafka!

### 5. Object / Blob Storage (Google Cloud Storage / AWS S3)
- **Model**: Immutable binary objects addressed by `bucket/key` over HTTP(S).
- **Strengths**: Practically infinite scale (exabytes), **11 nines (99.999999999%) durability** via erasure coding across zones, pennies per GB/month, native integration with [[cdn-and-edge-caching|CDNs]] and **Signed URLs** (clients upload/download directly to GCS/S3 without proxying gigabytes through your app servers!).
- **Best For**: Images, videos, backups, data lakes (Parquet files), ML checkpoints, static websites.
- **Avoid For**: Random byte-level in-place mutations or sub-millisecond small-row transactions.

### 6. Time-Series Databases (Monarch, Prometheus, VictoriaMetrics, TimescaleDB, InfluxDB)
- **Model**: Append-only `(metric_name, {labels}, timestamp, float64_value)` compressed with delta-of-delta timestamps + Gorilla/XOR float encoding (~1–2 bytes per sample!).
- **Best For**: Infrastructure monitoring, financial ticks, SLO burn-rate tracking ([[case-study-metrics-monitoring]]).

### 7. Graph Databases (Neo4j, Spanner Graph)
- **Model**: Nodes + typed directed Edges stored with index-free adjacency.
- **Best For**: Multi-hop traversals ("friends of friends who work at Google", fraud rings, fine-grained permission graphs like Google Zanzibar). *(Note: For 1-hop social follows, a simple sharded KV/SQL adjacency list is usually faster and easier to scale than a graph DB!)*

---

## 3. Quick Selection Decision Tree

```mermaid
flowchart TD
    Start["What is the data?"] --> Blob{"Large binary files<br/>(Images, Video, Backups)?"}
    Blob -- Yes --> GCS["Object Storage (GCS / S3) + CDN"]
    Blob -- No --> Text{"Full-text fuzzy search<br/>or log search?"}
    Text -- Yes --> ES["Search Engine (Elasticsearch)<br/>+ Primary DB Source of Truth"]
    Text -- No --> ACID{"Need complex joins or<br/>multi-row ACID transactions?"}
    ACID -- Yes --> Global{"Global scale > 1 primary<br/>or multi-region strong consistency?"}
    Global -- Yes --> Spanner["Spanner / CockroachDB"]
    Global -- No --> PG["PostgreSQL / MySQL<br/>(+ Replicas & Redis)"]
    ACID -- No --> WriteHeavy{"Massive append/time-series<br/>writes or sorted range scans?"}
    WriteHeavy -- Yes --> BT["Wide-Column (Bigtable / Cassandra)<br/>or TSDB"]
    WriteHeavy -- No --> KV["Key-Value (DynamoDB / Redis)<br/>or Document (Firestore / MongoDB)"]
```

---

## 4. Check Your Understanding

1. You are designing a global IoT platform ingesting 2 million sensor readings/sec, queried by `(device_id, last 24 hours)`. Why is **Bigtable/Cassandra** with key `device_id#timestamp` dramatically better than a single PostgreSQL instance — and why would `timestamp#device_id` destroy performance?
2. Why should a user uploading a 500 MB video upload directly to GCS/S3 via a **Pre-Signed URL** instead of streaming the file through your API servers?

---

**Next**: [[distributed-systems-primitives]] | **Reference**: [[tradeoff-matrix]]
