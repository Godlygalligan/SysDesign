---
foam_template:
  name: NALSD Case Study Worksheet
  description: Blank Google NALSD / System Design practice worksheet
  filepath: "practice/${FOAM_DATE_YEAR}-${FOAM_DATE_MONTH}-${FOAM_DATE_DATE}-${FOAM_SLUG}.md"
---
# Case Study: ${FOAM_TITLE}

#practice #nalsd

**Date**: ${FOAM_DATE_YEAR}-${FOAM_DATE_MONTH}-${FOAM_DATE_DATE}
**Timebox**: 45 minutes
**Target Level**: L4 / Low L5

## Phase 1: Requirements & SLOs (0–7 min)
### Functional Requirements (In-Scope / Out-of-Scope)
- [ ]
- [ ]

### Non-Functional Requirements & SLOs
- **Availability SLO**:
- **Latency SLO (p50 / p99)**:
- **Consistency Model**:
- **Durability / RPO / RTO**:

### Back-of-the-Envelope Estimates
- **DAU / QPS (Read vs Write, Peak vs Avg)**:
- **Storage (1 day / 1 year / 5 years)**:
- **Network Bandwidth (Ingress / Egress)**:
- **RAM / Cache Footprint**:

## Phase 2: Baseline Design & APIs (7–17 min)
### Core APIs & Data Model
-

### Single-Region Architecture

```mermaid
flowchart LR
    Client["Client"] --> LB["Load Balancer"]
    LB --> App["Stateless App Tier"]
    App --> DB[("Primary Storage")]
```

## Phase 3: Scaling & Bottleneck Analysis (17–32 min)
- **First bottleneck at 10x load**:
- **Data partitioning / sharding key**:
- **Caching layer & invalidation**:
- **Async decoupling / queues**:

## Phase 4: Hardening, Security & Failure Modes (32–42 min)
- **Single Points of Failure (SPOFs)**:
- **Overload & cascading failure protection**:
- **Multi-region failover / disaster recovery**:
- **Security & abuse threats**:
- **Observability (SLIs, dashboards, top 3 alerts)**:

## Self-Grading Retro (Post-Session)
- **What went well**:
- **Where I hesitated or hand-waved**:
- **Concepts to review**: [[nalsd-framework-playbook]]
