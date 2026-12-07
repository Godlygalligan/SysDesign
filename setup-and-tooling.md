# Course Setup & Tooling Guide

#tooling #foam #mermaid

This course is built as an **interconnected Knowledge Base** designed for **VS Code + Foam + Mermaid**, paired with lightweight whiteboarding and hands-on CLI tools.

---

## 1. VS Code + Foam + Mermaid Setup

This workspace already includes `.vscode/extensions.json`, `.vscode/settings.json`, and custom `.foam/templates/`.

### Step-by-Step Setup
1. Open the `SysDesign` folder directly in **VS Code** (`File → Open Folder...`).
2. When VS Code prompts *"Do you want to install the recommended extensions?"*, click **Install All**.
   - **Foam (`foam.foam-vscode`)**: Wikilinks (`[[note-name]]`), backlinks panel, tag explorer, and interactive knowledge graph.
   - **Markdown Preview Mermaid Support (`bierner.markdown-mermaid`)**: Renders every `mermaid` architecture, sequence, and state diagram inside VS Code Markdown Preview.
   - **Markdown All in One (`yzhang.markdown-all-in-one`)**: Fast shortcuts, TOC updates, math/LaTeX rendering.
   - **Excalidraw (`pomdtr.excalidraw-editor`)** / **Draw.io (`hediet.vscode-drawio`)**: For freehand interview-style system diagrams.
3. Open `README.md` and press `Ctrl+Shift+V` (or `Ctrl+K V` for side-by-side preview) to read lessons with rendered Mermaid diagrams and clickable links.

### Essential Foam Workflows
- **Explore the Knowledge Graph**: Press `Ctrl+Shift+P` → `Foam: Show Graph`. Notice how concepts like [[caching-architecture]], [[overload-and-cascading-failures]], and [[case-study-url-shortener]] cluster together.
- **Create a Personal Concept Note**: Press `Ctrl+Shift+P` → `Foam: Create Note From Template` → choose **Concept Note**, **NALSD Case Study Worksheet**, or **Mock Interview Retro**.
- **Check Backlinks**: Open the **Foam** sidebar (`Connections` panel) while reading any lesson to see every other module and case study that references it.
- **Tag Navigation**: Use `#l4`, `#l5`, `#nalsd`, `#security`, `#reliability`, `#data`, `#networking` in Foam's Tag Explorer to review by theme.

---

## 2. Diagramming Tools for Interview Practice

In a real Google NALSD / System Design interview, you will draw on a virtual whiteboard (Google Drawing, Excalidraw, Jamboard/Miro, or a Google Doc with ASCII/box diagrams) — **not** Mermaid code.

| Purpose | Recommended Tool | Why |
| :--- | :--- | :--- |
| **Course notes & permanent docs** | **Mermaid** (inside Markdown) | Version-controlled, diffable, fast to edit, renders right inside Foam. |
| **Live 45-minute mock practice** | **Excalidraw** (VS Code extension or excalidraw.com) | Mimics real interview whiteboarding speed and spatial layout. |
| **Quick text-only / Google Doc drills** | **ASCII diagrams** | Some Google interviews use a plain Google Doc; practice drawing clean boxes/arrows in plain text too! |

### Sample Google-Doc ASCII Style (Good to Practice Once)
```text
[Client] --HTTPS--> [Anycast Edge / GFE] --gRPC--> [Stateless API Tier]
                                                        |        |
                                                 [Redis Cache] [Spanner / Sharded SQL]
```

---

## 3. Spaced Repetition (Optional but High ROI)

System design interviews reward **instant recall of constraints and numbers** so your working memory stays free for creative problem-solving. Create an **Anki** deck (or Foam flashcards) for:
1. All key latency/storage/availability numbers from [[numbers-cheat-sheet]].
2. Trade-off pairs from [[tradeoff-matrix]] (e.g., *L4 vs L7 LB*, *Push vs Pull fan-out*, *B+Tree vs LSM-Tree*, *JWT vs Server Session*).
3. Failure modes: *"What breaks if Redis dies?"*, *"What breaks if a DNS TTL is 24 hours?"*, *"What breaks if retries have no jitter?"*

---

## 4. Optional Hands-On Local Lab Tools

As a software-literate SRE apprentice, seeing real wire behavior cements theory fast. All of these are lightweight CLI tools you can run locally:

| Tool | What to Practice |
| :--- | :--- |
| `curl -v --http2 -w "@format.txt"` | Inspect DNS lookup time, TCP connect, TLS handshake, HTTP/2 multiplexing, and `Cache-Control` / `ETag` headers. |
| `dig +trace example.com` (or `nslookup` / `Resolve-DnsName`) | Watch real iterative DNS resolution from root nameservers down to authoritative A/AAAA records. |
| `openssl s_client -connect google.com:443 -tls1_3` | Inspect live TLS 1.3 certificates, cipher suites, and trust chains. |
| **Docker Compose** (Nginx + 2 App containers + Redis + Postgres) | Test reverse proxying, health-check failover, cache hits vs misses, and connection pool exhaustion locally. |
| `hey` or `wrk` or `k6` | Generate load against a local server to observe p50 vs p99 tail latency spiking as CPU/connections approach saturation (Little's Law in action!). |

---

**Next**: Begin Module 0 → [[nalsd-and-google-interviews]] | **Home**: [[README]]
