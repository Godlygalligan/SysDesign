---
foam_template:
  name: Concept Note
  description: Create a new system design concept note linked into the knowledge graph
  filepath: "notes/${FOAM_SLUG}.md"
---
# ${FOAM_TITLE}

#concept #needs-review

## 1. Plain-English Intuition
> Explain this concept in 2–3 sentences to a fellow software engineer who has never operated a web system.

-

## 2. How It Works (Mechanics & Architecture)

```mermaid
flowchart LR
    Client["Client"] --> Component["${FOAM_TITLE}"]
    Component --> Downstream["Downstream Service"]
```

## 3. Numbers & Failure Modes (SRE Lens)
- **Typical Latency / Overhead**:
- **Primary Bottleneck**:
- **How It Fails in Production**:
- **Key Metrics to Alert On**:

## 4. Trade-offs & Alternatives

| Option | Strengths | Weaknesses | When to Choose |
| :--- | :--- | :--- | :--- |
| **This Approach** | | | |
| **Alternative** | | | |

## 5. Interview Soundbites (L4 / L5)
- **L4 signal**:
- **L5 stretch signal**:

## 6. Related Concepts
- [[glossary]]
- [[tradeoff-matrix]]
