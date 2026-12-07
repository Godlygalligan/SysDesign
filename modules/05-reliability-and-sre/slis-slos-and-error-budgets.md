# 5.1 SLIs, SLOs, SLAs & Error Budgets

#module-5 #sre #reliability #slo

> **Learning Goal**: Anchor every architecture decision to concrete, user-centric reliability math. Know how to define sharp SLIs, calculate composite availability across dependencies, and design Google-standard multi-window burn-rate alerts.

---

## 1. The Core Vocabulary (Don't Confuse Them!)

- **SLI (Service Level Indicator)**: A carefully defined quantitative metric measuring user happiness, expressed as a ratio:
  $$\text{SLI} = \frac{\text{Good Events}}{\text{Valid Events}} \times 100\%$$
  *Example*: Percentage of valid HTTP `GET /api/orders` requests returning non-5xx **and** completing in $< 200\text{ ms}$, measured at the **load balancer / edge** (closest to the user!).
- **SLO (Service Level Objective)**: Internal engineering target for an SLI over a rolling window (usually **28 or 30 days**).
  *Example*: `99.9% of valid requests over a rolling 30-day window succeed in < 200 ms.`
- **SLA (Service Level Agreement)**: External legal/business contract with customers, typically **looser** than the SLO (e.g., SLO = 99.95%, SLA = 99.9%) with financial credits if breached.
- **Error Budget**: $100\% - \text{SLO}$.
  - If your SLO is **99.9%** over 30 days, your error budget is **0.1%** ($\approx 43.2$ minutes of complete outage, or 1,000 failed requests out of 1,000,000).
  - **Why 100% is the WRONG target**: Chasing 100% reliability costs exponential money and freezes feature velocity. Error budgets align SWEs and SREs: *while budget remains, ship fast; when budget is exhausted, freeze feature launches and prioritize reliability fixes!*

---

## 2. The "Nines" Table (Memorize for Interviews!)

| Availability SLO | Error Budget | Downtime / 30-Day Month | Downtime / Year | Typical Architecture Required |
| :---: | :---: | :---: | :---: | :--- |
| **99%** (2 nines) | 1% | 7.2 hours | 3.65 days | Single zone, basic backups |
| **99.9%** (3 nines) | 0.1% | **43.2 min** | 8.76 hours | Multi-AZ within 1 region, automated failover, safe rollouts |
| **99.95%** (3.5 nines) | 0.05% | **21.6 min** | 4.38 hours | Multi-AZ + zero-downtime deploys + load shedding |
| **99.99%** (4 nines) | 0.01% | **4.32 min** | **52.6 min** | **Multi-Region** Active-Active (or sub-minute automated failover), cells, chaos tested! |
| **99.999%** (5 nines) | 0.001% | **26 seconds** | **5.26 min** | Global Anycast Active-Active, Spanner-class storage, zero human-in-the-loop failover! |

> **L5 Interview Mic-Drop**: If an interviewer asks for "99.999% availability" (26 seconds/month!), immediately point out: *"No human can even wake up, open a laptop, and run a failover script in 26 seconds — 5 nines mathematically requires fully automated multi-region Active-Active failover AND zero-downtime releases!"*

---

## 3. Composite Availability Math (Series vs. Parallel Dependencies)

This math directly dictates your architecture!

### Serial Dependencies (Must ALL Succeed)
If a checkout request synchronously requires **Auth (99.9%)**, **Inventory (99.9%)**, **Payments (99.9%)**, and **Database (99.95%)**:
$$A_{\text{total}} = A_1 \times A_2 \times \dots \times A_k$$
$$A_{\text{total}} = 0.999 \times 0.999 \times 0.999 \times 0.9995 \approx \mathbf{99.65\%}$$
Notice that your system is **less reliable than its weakest dependency**! Every synchronous microservice hop you add *shrinks* your maximum possible SLO!

### Parallel Redundancy (At Least ONE Must Succeed)
If you run **two independent regions** (each 99.9% available) with automatic failover (assuming independent failure modes — no shared global config bug!):
$$A_{\text{parallel}} = 1 - (1 - A_1)(1 - A_2) = 1 - (0.001 \times 0.001) = \mathbf{99.9999\%}$$

### The Rule of Thumb for Dependency Design
To hit **99.9%** overall, either:
1. Keep critical synchronous dependencies few and $\ge 99.95\text{–}99.99\%$, OR
2. Make non-critical dependencies **asynchronous / soft dependencies** with graceful degradation (e.g., if the Recommendations service is down, serve the checkout page without recommendations instead of failing with `500`!).

---

## 4. Designing Good SLIs by Workload Type

| Workload Type | Key SLIs to Define |
| :--- | :--- |
| **Request-Driven (Web API / RPC)** | Availability (% non-5xx valid requests), Latency (% faster than threshold $T$), Quality (% non-degraded responses) |
| **Data Processing Pipeline (Batch/Stream)** | **Freshness** (% data processed within $T$ minutes of arrival), **Correctness**, **Throughput / Coverage** |
| **Storage System (DB / Object Store)** | Availability, Latency (read/write separately), **Durability** (% objects preserved without corruption/loss) |

**Where to Measure SLIs**:
- Measure **as close to the user as possible** (Load Balancer / Client RUM / Synthetic black-box probes), not just inside the app process! If your firewall or LB drops 50% of traffic, your app server's internal metrics will happily report "100% healthy"!

---

## 5. Multi-Window, Multi-Burn-Rate Alerting (Google SRE Workbook Standard)

Never page an on-call engineer on raw CPU > 80% or a single 1-minute blip of 1% errors! Alert on **Error Budget Burn Rate** (how fast you are burning your 30-day budget):
- **Burn Rate = 1**: At this error rate, you consume 100% of your 30-day budget in exactly 30 days.
- **Burn Rate = 14.4**: You burn **2% of your entire monthly budget in 1 hour** (you'll exhaust the whole month in 2 days!) → **PAGE NOW!**

| Severity | Burn Rate | Long Window | Short Window (Confirm Still Firing) | Budget Consumed | Action |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Critical** | 14.4x | 1 hour | 5 minutes | 2% | **Page On-Call Immediately** |
| **Critical** | 6x | 6 hours | 30 minutes | 5% | **Page On-Call Immediately** |
| **Warning** | 1x | 3 days | 6 hours | 10% | **Create Ticket (Work Hours)** |

*Why pair a Long Window with a Short Window?* If a 10-minute spike recovers on its own, the 5-minute short window drops to 0 and **clears the alert quickly** instead of staying stuck firing for an hour!

---

## 6. Check Your Understanding

1. Your API calls 5 synchronous microservices, each with a 99.9% SLO. Can you realistically promise a **99.9% SLO** to your customers? Show the math and explain 2 architectural ways to fix it.
2. Why should HTTP `400 Bad Request` and `401 Unauthorized` generally be **excluded** from your server availability SLI errors (or counted as "good" server behavior)?

---

**Next**: [[overload-and-cascading-failures]] | **Related**: [[observability-pillars]], [[debugging-production-systems]]
