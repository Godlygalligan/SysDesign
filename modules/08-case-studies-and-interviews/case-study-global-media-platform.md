# 8.4 Case Study 3: Global Image & Video Hosting Platform (Classic Google NALSD)

#module-8 #case-study #nalsd #cdn #media

> **Difficulty**: Classic **Google SRE NALSD** interview archetype! Watch how we follow the **strict 4-pass iterative NALSD method**: start with 1 server, calculate physical NIC/disk/CPU limits, break it, and scale deliberately to global multi-region media delivery.

---

## Phase 1: Requirements, SLOs & Quantitative Math

### Functional Scope
1. **Upload Media**: Authenticated user uploads images (up to 10 MB) or short videos (up to 100 MB) with title/tags/privacy (`public` / `private`).
2. **Process / Transcode**: Generate thumbnails & responsive sizes (WebP/AVIF, 480p/720p/1080p HLS chunks) asynchronously.
3. **Global View / Stream**: Users worldwide view media rapidly with minimal buffering.

### Non-Functional SLOs
- **View Availability**: **99.99%**; **Upload Availability**: **99.9%**.
- **Latency**: First byte of image/video **< 150 ms p99** globally; processing ready within **< 30 seconds** for images / **< 2 minutes** for videos.
- **Durability**: **11 nines (99.999999999%)** — never lose a user's uploaded photos!

### Back-of-the-Envelope Math
- **Users**: 200M DAU.
- **Uploads**: 20M images/day (avg 2 MB) + 2M videos/day (avg 25 MB).
  - Average Upload QPS: $\frac{22\text{M}}{10^5} = \mathbf{220\text{ uploads/sec}}$ (Peak ~1,000/sec).
  - Daily Raw Storage: $(20\text{M} \times 2\text{ MB}) + (2\text{M} \times 25\text{ MB}) = 40\text{ TB} + 50\text{ TB} = \mathbf{90\text{ TB/day}}$.
  - With transcoded variants (~2x raw): **~180 TB/day** $\rightarrow \mathbf{65\text{ PB/year}}$!
  - Peak Upload Bandwidth: $1{,}000 \times 4\text{ MB (weighted avg)} \approx 4\text{ GB/s} \approx \mathbf{40\text{ Gbps}}$ ingress.
- **Views (100:1 Read-to-Write)**:
  - Average View QPS: ~22,000/sec; **Peak View QPS**: **~100,000/sec**.
  - Avg delivered object size (optimized WebP/video chunk): **500 KB**.
  - **Peak Global Egress Bandwidth**: $100{,}000 \times 500\text{ KB} = \mathbf{50\text{ GB/s} = 400\text{–}500\text{ Gbps}}$!

---

## Iterative NALSD Evolution (How to Present This in an Interview!)

### Pass 1: Naive Single-Server Design — *Spot the Exact Breaking Points*
- 1 Web Server + Local Disk + Local Postgres.
- **Breaks immediately on 4 physical limits**:
  1. **Egress NIC**: 1 server (10 Gbps NIC) pushes max 1 GB/s — we need **50 GB/s** (50x over limit!).
  2. **Disk Capacity**: 180 TB/day fills a 100 TB server in **13 hours**!
  3. **CPU**: Transcoding 2M videos/day synchronously blocks web threads completely.
  4. **SPOF & Speed of Light**: 1 server = zero durability and 200 ms+ RTT for distant continents.

### Pass 2: Decouple Blobs, Metadata & Async Transcoding (Single Region)
1. **Direct-to-Object-Storage Upload (Pre-Signed URLs)**:
   - Never stream 100 MB video bytes through your stateless API pods (wastes RAM/NIC and stalls workers)!
   - Client calls `POST /v1/media/init` → API creates `status=PENDING` row in Metadata DB and returns a short-lived **Pre-Signed GCS/S3 Upload URL** (with max size + content-type constraints + resumable multipart upload!).
   - Client uploads bytes directly to **Staging Object Bucket** (GCS/S3 gives 11 nines durability via erasure coding + exabyte scale!).
2. **Async Processing Pipeline**:
   - GCS/S3 object-finalized event publishes to **Pub/Sub / Kafka** (`media_uploaded`).
   - **Security Sandbox Workers** scan for malware/CSAM, strip dangerous EXIF GPS metadata (privacy!), transcode into optimized formats/HLS chunks (sharded by 5-second video segments in parallel!), write final immutable objects to **Production Serving Bucket**, and mark `status=READY` in Metadata DB.

### Pass 3: Global Delivery Architecture (Solving 500 Gbps Egress & Global p99)

```mermaid
flowchart TB
    Uploader["Uploader Client"] -->|"1. Init & Get Signed URL"| API["Stateless Media API"]
    Uploader -->|"2. Direct Multipart Upload"| Staging[("GCS / S3 Staging Bucket")]
    Staging -->|"3. Object Event"| MQ[["Pub/Sub / Kafka"]]
    MQ --> Workers["Auto-Scaled Transcode &<br/>Safety Scan Workers (GPU/CPU)"]
    Workers --> ProdBucket[("Multi-Region GCS / S3<br/>(Immutable Content-Addressed Blobs)")]
    Workers -->|"4. Update Status = READY"| MetaDB[("Cloud Spanner / Sharded SQL<br/>(Media Metadata & ACLs)")]

    Viewer["Global Viewers"] -->|"500 Gbps Peak"| CDN["Global Anycast CDN Edge PoPs<br/>(95% Cache Hit Rate)"]
    CDN -->|"5% Misses"| Shield["Regional Origin Shield<br/>(Request Collapsing)"]
    Shield --> ProdBucket
    API --> Redis[("Metadata Redis Cache")] --> MetaDB
```

**Verify the Math After Adding CDN**:
- With a **95% CDN hit rate** (immutable content-addressed URLs with `Cache-Control: public, max-age=31536000, immutable`!), origin egress drops from **500 Gbps → 25 Gbps**!
- Origin Shield collapses viral misses so 100,000 viewers watching a brand-new video across 100 PoPs trigger **only 1 origin read** per video chunk!

---

## Phase 4: Deep Dives, Security & SRE Hardening

### Deep Dive 1: Serving Private Media Safely Through a Public CDN!
How do you cache a *private* photo on a CDN without letting strangers guess the URL?
- **Bad**: Proxy every byte of private photos through your App Server to check auth → destroys CDN offload!
- **L4/L5 Fix — CDN Signed URLs / Signed Cookies**:
  1. User requests `GET /v1/album/42` from `Media API`.
  2. `Media API` verifies AuthZ (user is allowed to view Album 42), then generates a **cryptographically signed CDN URL** (`https://cdn.example.com/img/hash.webp?exp=1733346000&sig=HMAC...`) valid for 15 minutes.
  3. Edge CDN verifies the HMAC signature locally in **microseconds** (zero origin call!) and serves the cached bytes!

### Deep Dive 2: Storage Tiering & Cost Optimization (L5 Signal!)
At **65 PB/year**, storing 5-year-old unwatched photos on hot Multi-Region SSD/Standard storage costs millions of dollars/month!
- **Lifecycle Policy**: Objects untouched for 90 days automatically transition from `Standard` → `Nearline/Infrequent Access` → `Coldline/Glacier` (cutting storage cost by **70–85%** while keeping instant/fast retrieval!).
- **Content Deduplication**: Hash uploaded file (`SHA-256`) — if 10,000 users upload the exact same viral meme, store the blob **once** (with reference counting)!

### Deep Dive 3: Security & Blast Radius
- **Sandbox Untrusted Media**: ImageMagick/FFmpeg have a notorious history of RCE vulnerabilities! Run transcoding workers inside **ephemeral, locked-down sandboxes (gVisor / Firecracker)** with **zero network egress** and strict CPU/memory timeouts (stops "zip bombs" / decompression bombs!).
- **Separate Serving Domain**: Serve all user media from `cdn-user-media.net` (NOT `app.example.com`) so malicious SVGs/files cannot steal session cookies!

### Failure Modes & Observability
- **Transcode Queue Backlog Spike**: Scale worker pool on **queue depth / message age** (KEDA/HPA); separate fast **image queue** from slow **video queue** (Bulkhead pattern so a 100 MB video burst never delays profile avatar thumbnails!).
- **CDN Provider Outage**: Multi-CDN routing via GSLB/DNS health probes (e.g., Cloud CDN + Fastly) if SLO is strict 99.99%+.
- **SLIs**: View availability & TTFB measured via **RUM (Real User Monitoring)** + global synthetic probes; Upload success rate; Transcode freshness (99% of images ready < 30s).

---

**Next**: [[case-study-metrics-monitoring]] | **Related**: [[cdn-and-edge-caching]], [[app-security-and-data-protection]]
