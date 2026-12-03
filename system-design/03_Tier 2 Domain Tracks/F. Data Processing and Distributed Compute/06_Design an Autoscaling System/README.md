**English** | [Русский](README.ru.md)

# Tier 2 · 4F · 06. An Autoscaling System

> **Level:** Hard · **Interview time:** 45–60 min · **Study time:** ~4–5 h
> **Key aspects:** the control loop and the desired-replicas formula, choosing a metric (CPU, RPS, a queue, latency, Little's law), reaction lag and startup time, headroom and warm pools, stability (hysteresis, stabilization windows, rate limits), predictive and scheduled scaling, node autoscaling and bin-packing, vertical scaling, safety when metrics fail and protecting dependencies, graceful scale-down, scale-to-zero, the platform's architecture
> **Builds on:** [01-scaling-basics](../../../01_Fundamentals/01_Scaling%20basics/README.md#12-autoscaling), [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md#7-load-shedding-and-prioritization), [Tier 2 · 4C · 06 Time-series](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md), [Tier 2 · 4E · 11 GPU Orchestration](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md#8-deep-dive-2-topology-and-fragmentation), [Tier 2 · 4E · 01 LLM Serving](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md#13-deep-dive-7-capacity-autoscaling-and-cost)

---

## 🗺️ How to Read This Walkthrough

The walkthrough follows an interview, but every step includes explanations: **why** a decision is made, **how** a mechanism works and **what happens** if you do it differently. The "📘 Explanation" blocks are theory right where you need it.

| Icon | Meaning |
|:----:|:--------|
| 🎤 | Interviewer |
| 🗣️ | What I (the candidate) say out loud |
| ✏️ | What I draw on the whiteboard |
| ⏱️ | Time budget for the step |
| 📘 | A detailed explanation of a concept |

Callouts: **TIP** — a good technique, **WARNING** — a trap, **IMPORTANT** — a Senior+ signal.

---

## 📑 Contents

0. [What This Problem Teaches](#0-what-this-problem-teaches)
1. [Problem Statement](#1-problem-statement)
2. [Clarifying Questions and Requirements](#2-clarifying-questions-and-requirements)
3. [Capacity Estimates](#3-capacity-estimates)
4. [API](#4-api)
5. [Data Model](#5-data-model)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: The Control Loop and the Formula](#7-deep-dive-1-the-control-loop-and-the-formula)
8. [Deep Dive 2: Choosing a Metric](#8-deep-dive-2-choosing-a-metric)
9. [Deep Dive 3: Reaction Lag and Startup Time](#9-deep-dive-3-reaction-lag-and-startup-time)
10. [Deep Dive 4: Stability and Fighting Oscillations](#10-deep-dive-4-stability-and-fighting-oscillations)
11. [Deep Dive 5: Predictive and Scheduled Scaling](#11-deep-dive-5-predictive-and-scheduled-scaling)
12. [Deep Dive 6: Node Autoscaling and Right-Sizing](#12-deep-dive-6-node-autoscaling-and-right-sizing)
13. [Deep Dive 7: Safety and Failure Modes](#13-deep-dive-7-safety-and-failure-modes)
14. [Deep Dive 8: The Platform's Architecture and Observability](#14-deep-dive-8-the-platforms-architecture-and-observability)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Autoscaling looks simple: "load went up — add servers." In practice it's **a feedback control system with lag**: metrics arrive late, new servers take minutes to start, and bad settings lead to oscillations (10 replicas, then 40, then 10 again), to collapse during a sharp spike, or to burning money on idle machines.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Control theory in practice | The loop, lag, stability |
| Choosing signals | CPU versus RPS versus a queue versus latency |
| The cost versus reliability trade-off | Headroom, warm pools |
| Forecasting | Predictive scaling |
| Multiple levels | Application replicas and cluster nodes |
| Safety | Metric failures, protecting dependencies |
| Operations | Observable decisions, simulating policies |

> [!TIP]
> The key idea: "An autoscaler is **a controller with lag**. By the time the system notices growth and starts new replicas, minutes pass. So success is determined not by the formula but by **how we cope with the delay**: headroom, fast starts, forecasting, asymmetry between scaling up and down."

---

## 1. Problem Statement

> 🎤 "Design an autoscaling platform for 2,000 services on Kubernetes: web services, queue workers, ML inference. Load varies 5× over a day, with 10× spikes within minutes. The goal is to hold latency SLOs and minimize cost."

**Situations:**

```
Morning: traffic grows 5× smoothly over 3 hours → replicas grow with it, with no SLO violations
19:00: a broadcast starts, traffic ×10 in 2 minutes → how do you not fall over while new replicas start?
Night: load drops → surplus replicas and nodes are removed, without dropping requests
Metrics collection broke → the autoscaler mustn't conclude there's no load and remove everything
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 3 min |
| API and data | 5 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| How many services? | ~2,000, 50 replicas on average | ~100,000 pods, a scalable controller |
| Types? | Web (stateless), queue workers, ML inference, a few stateful | Different metrics and policies |
| The load's shape? | A daily cycle of ×5, spikes of ×10 within minutes | Reactive + predictive + headroom |
| Startup time? | A pod — seconds to a minute (JVM services longer); a node — 2–5 minutes | Lag is the main problem |
| The goal? | Latency SLOs first, then cost | Headroom for the sake of SLOs |
| Constraints? | Databases and external APIs have limits | Don't scale without bounds |
| Cloud? | Yes, preemptible machines are allowed | Nodes of different types, price |

### Functional requirements

1. Horizontal scaling of replicas by metrics (built-in and custom).
2. Per-service policies: bounds, targets, rates of change, stabilization windows.
3. Predictive and scheduled scaling.
4. Scaling cluster nodes and choosing machine types.
5. Right-sizing recommendations for resources (vertical).
6. Scaling to zero for rarely used services.
7. A decision log, dashboards, simulating policies.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Reaction | Start scaling within 30–60 s of growth | Don't violate SLOs |
| Stability | No oscillations | Instability is worse than under-scaling |
| Safety | A metrics failure doesn't cause scale-down | Protection against cascades |
| Cost | Minimal surplus capacity while meeting SLOs | Tens of millions per year |
| Platform reliability | An autoscaler failure doesn't break services | Running replicas stay |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Pods:              2,000 services × ~50 replicas = ~100,000 pods
Metrics:           ~20 metrics per pod every 15 s → ~130,000 points/s
Decisions:         2,000 services, evaluated every 15 s → ~130 decisions/s — cheap

Money (illustratively): if compute costs $100M per year
  and poor scaling leaves 30% surplus on average → ~$30M per year wasted
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Computing decisions is cheap | The complexity is in signals, lag and stability, not performance |
| Metrics — hundreds of thousands of points per second | Aggregating per service before the autoscaler |
| Surplus headroom costs millions | Measure and optimize headroom |

---

## 4. API

⏱️ 2 min

```yaml
kind: ScalingPolicy
service: checkout-api
minReplicas: 10
maxReplicas: 400
metrics:
  - type: rps_per_replica      # the primary metric
    target: 500
  - type: cpu_utilization
    target: 60                 # %; the result = the maximum desired across metrics
behavior:
  scaleUp:
    maxChangePerMinute: 100%   # can double within a minute
    stabilizationWindow: 0s
  scaleDown:
    maxChangePerMinute: 10%
    stabilizationWindow: 300s  # scale down by the maximum desired over 5 minutes
predictive: { enabled: true, horizon: 20m }
schedules:
  - name: evening-broadcast
    cron: "0 19 * * FRI"
    minReplicas: 200
    duration: 3h
dependencies:
  - name: orders-db
    maxConnectionsPerReplica: 10
    maxTotalConnections: 3000   # no more than 300 replicas because of the database
```

---

## 5. Data Model

⏱️ 2 min

| Data | Store | Why |
|:-----|:------|:----|
| Metrics (per pod and aggregated per service) | A TSDB (see [time-series](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md)) | Input signals |
| Policies | Configuration (Kubernetes resources) | Versioning, review |
| **The decision log** | A DB / an event log | "Why did it become 40 replicas at 19:02?" |
| Forecasts | A forecast store | Predictive scaling |
| A catalog of node types and prices | Configuration | Choosing machines |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    PODS["🧩 Service pods"] -->|"metrics"| AGG["📈 Collection and aggregation<br/>per service"]
    Q[["📨 Queues: lag"]] --> AGG
    AGG --> TSDB[("🗄️ TSDB")]
    TSDB --> HPA["🎛️ The replica controller<br/>(a loop every 15 s)"]
    PRED["🔮 Load forecast"] --> HPA
    SCHED["📅 Schedules"] --> HPA
    HPA -->|"replica count"| K8S["☸️ Kubernetes"]
    K8S -->|"pods don't fit"| CA["🖥️ The node autoscaler"]
    CA -->|"create / remove machines"| CLOUD["☁️ The cloud"]
    WARM["🔥 A warm pool<br/>(reserve nodes)"] --> K8S
    HPA --> LOG[("📜 The decision log")]
    LOG --> DASH["📊 Dashboards, simulation"]
```

🗣️ "Two levels of scaling:
- **the replica controller** computes, every 15 seconds and per service, the desired number of replicas from metrics, the forecast and schedules, applies stability constraints, and records the decision with its reason;
- **the node autoscaler** adds machines when new pods have nowhere to go and removes underutilized ones;
- **a warm pool** shortens the time to get capacity during spikes;
- metrics are collected and aggregated per service, with queue lag as a separate signal."

---

## 7. Deep Dive 1: The Control Loop and the Formula

> 🎤 "How does the autoscaler decide how many replicas are needed?"

### The loop

```mermaid
flowchart LR
    M["Measure<br/>(the metric over a window)"] --> D["Decide<br/>(the desired count)"]
    D --> C["Constrain<br/>(bounds, rate, stabilization)"]
    C --> A["Apply<br/>(change replicas)"]
    A --> W["Wait for<br/>the effect"]
    W --> M
```

### The proportional scaling formula

📘 The Kubernetes HPA uses a simple formula:

```
desired = ⌈ current × (current metric value / target value) ⌉

10 replicas, CPU 90%, target 60% → ⌈10 × 90 / 60⌉ = 15 replicas
15 replicas, CPU 40%, target 60% → ⌈15 × 40 / 60⌉ = 10 replicas
```

| Detail | Why |
|:-------|:----|
| **A tolerance band** (e.g. ±10% of the target) | Don't twitch on small fluctuations |
| Several metrics → **the maximum** desired | Scale by the most constrained resource |
| Pods that aren't ready are excluded from the metric (or counted conservatively) | Starting pods with no load would skew the average |
| Min/max bounds | Protection against failures, and the budget |

> [!WARNING]
> The formula assumes load divides **linearly** across replicas. That holds for stateless web behind a load balancer, but not for services with a shared bottleneck (a database): doubling replicas won't reduce latency if the database is what's slow.

---

## 8. Deep Dive 2: Choosing a Metric

> 🎤 "Which metric do you scale on?"

| Metric | Pros | Cons | Where it fits |
|:-------|:-----|:-----|:--------------|
| **CPU** | Always available, universal | Lags; doesn't reflect load for services waiting on I/O | CPU-bound services |
| **RPS per replica** | A leading metric: rises before CPU and latency | You need to know a replica's capacity (from load tests) | Stateless web |
| **Concurrent requests** | Accounts for both rate and duration | Needs support in the service or proxy | Long requests, streaming, ML |
| **Queue lag** | Directly reflects outstanding work | — | Queue workers |
| **Latency** | What the user sees | **Dangerous**: rises for reasons scaling won't fix | Only as a secondary signal |

### Little's law

📘 **Little's law**: the average number of concurrent requests = the rate × the average processing time.

```
3,000 requests/s × 0.2 s = 600 concurrent requests
A replica handles 20 concurrent requests at normal latency
→ 600 / 20 = 30 replicas are needed
```

### Queue workers

```
Lag = 120,000 messages, a worker processes 200 messages/s
The goal: clear the lag within 60 s
→ workers = 120,000 / (200 × 60) = 10 (plus those needed for the incoming stream)
```

> [!IMPORTANT]
> **Senior+ signal:** explain why **latency is a poor primary metric**: if a slow database increased latency, the autoscaler adds replicas, they open more connections to the database — and the database gets even slower. Scale on **incoming load** (RPS, concurrency, the queue), and use latency for alerts.

---

## 9. Deep Dive 3: Reaction Lag and Startup Time

> 🎤 "Traffic grew 10× in 2 minutes. Why can't the autoscaler keep up?"

### What the lag consists of

```
Collecting the metric and the averaging window   15–60 s
The decision interval                            up to 15 s
Starting a pod: pulling the image, start, warm-up  10 s – 2 min (JVM, caches)
If there's no room — a new node                  2–5 min
Total until new capacity:                         from ~1 to ~7 minutes
```

📘 During those minutes, the existing replicas absorb all of the load growth. If they were already at 90%, the system falls over before the capacity arrives.

### Solutions

| Solution | How | Cost |
|:---------|:----|:-----|
| **Headroom** (a 60% target instead of 90%) | Existing replicas survive 1.5× growth until new ones arrive | Paying for the headroom constantly |
| **Asymmetry**: fast up, slow down | Scaling up with no stabilization window and with a large step | More replicas temporarily |
| **A warm node pool** | Nodes brought up in advance; or low-priority "placeholder" pods that real pods preempt instantly | The cost of reserve nodes |
| Fast startup | Small images, an image cache on nodes, warming up before readiness | Engineering work |
| **Predictive scaling** | Capacity ahead of growth (deep dive 5) | Forecast errors |
| **Load shedding** while scaling | Drop low-priority work so as not to fall over (see [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md#7-load-shedding-and-prioritization)) | Some requests are rejected |

---

## 10. Deep Dive 4: Stability and Fighting Oscillations

> 🎤 "A service scales up to 40 replicas, then drops to 10, and so on all day. Why?"

### How oscillations arise

```
12:00  40 replicas, CPU 30% → desired 20 → scaled down to 20
12:01  20 replicas, CPU 60%… but the metric lags and still shows 30% → scaled down to 10
12:02  10 replicas, CPU 120% (overload) → desired 40 → scaled up to 40
12:05  the pods came up, CPU 30% → down again …
```

The causes: the metric's and startup's **lag**, metric noise, steps that are too sharp.

### Stability mechanisms

| Mechanism | How it works |
|:----------|:-------------|
| **A scale-down stabilization window** | Scale down to **the maximum** of the desired values over the last 5 minutes — a brief dip doesn't trigger a scale-down |
| **Hysteresis** | Different thresholds: scale up at 70%, down at 40% |
| **Rate limits** | Down by no more than 10% per minute; up — by up to 100% |
| A cooldown | After scaling, wait for the effect before deciding in the same direction |
| Smoothing the metric | A moving average instead of an instantaneous value |
| Excluding starting pods | Their zero load understates the average |

> [!TIP]
> A rule of thumb: **up — fast and boldly, down — slowly and carefully**. An extra replica for 10 minutes costs pennies, while a capacity shortfall means an SLO violation.

---

## 11. Deep Dive 5: Predictive and Scheduled Scaling

> 🎤 "Traffic grows the same way every morning. Why wait for the reactive autoscaler to notice?"

### Predictive scaling

| Decision | Why |
|:---------|:----|
| Forecasting load from history (daily and weekly seasonality) | The morning ramp repeats |
| A forecast horizon ≥ the time to get capacity (15–30 min) | Replicas are ready when the growth comes |
| **Desired = max(reactive, predictive)** | The forecast raises capacity ahead of time, and the reactive part catches the unexpected |
| Predictive never goes below reactive | A forecast that errs low won't reduce capacity under real load |
| Monitoring the forecast error | Disable it for services where the forecast is poor |

### Scheduled scaling

📘 Known events (Black Friday, a broadcast, an email blast to 10M users) — on a schedule: raise the minimum replica count in advance and bring it back afterwards. It's simpler and more reliable than any forecast.

```mermaid
flowchart LR
    R["Reactive:<br/>by current metrics"] --> MAX["max(...)"]
    P["Predictive:<br/>a forecast 20 min ahead"] --> MAX
    S["Scheduled:<br/>a minimum by schedule"] --> MAX
    MAX --> L["Constraints:<br/>min/max, rate,<br/>dependencies"]
    L --> OUT["Replica count"]
```

---

## 12. Deep Dive 6: Node Autoscaling and Right-Sizing

> 🎤 "Pods don't have enough machines. How do you scale the nodes themselves?"

### Nodes

| Decision | Why |
|:---------|:----|
| Pods in an "unschedulable" state → add nodes of a suitable type | Replicas can't start without room |
| **Choosing the machine type for the pending pods** (like Karpenter) | Not one fixed type, but one that fits by CPU, memory, GPU and price |
| Removing underutilized nodes by evicting their pods | Cost; respecting **PodDisruptionBudgets** — not evicting too many of a service's replicas at once |
| **Consolidation** | Repacking pods onto fewer nodes (bin-packing, as in [the GPU cluster](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md#8-deep-dive-2-topology-and-fragmentation)) |
| Preemptible machines with a fallback | Cheaper; on reclamation — fast replacement with on-demand ones |
| Balancing across availability zones | A zone failure doesn't take out most of the capacity |

### Right-sizing (vertical scaling)

📘 The horizontal autoscaler computes utilization **relative to the requested resources**. If a service requests 4 CPUs but uses 0.5, the cluster is filled with "empty" requests and needs several times more nodes.

| Decision | How |
|:---------|:----|
| **Recommending resource requests** from actual consumption (VPA) | Requests = a high percentile of real usage + headroom |
| Applying them when pods restart | Changing requests requires recreating the pod |
| Don't mix VPA and HPA on the same CPU metric | They'd fight each other |

---

## 13. Deep Dive 7: Safety and Failure Modes

> 🎤 "What can go wrong with the autoscaler itself?"

| Failure | The danger | Protection |
|:--------|:-----------|:-----------|
| **Metrics disappeared or went stale** | The autoscaler sees "no load" and removes replicas → a cascading failure | **Freezing**: without fresh metrics, don't scale down (scaling up only) |
| A wrong metric (a bug in an exporter) | Wrong scaling | Plausibility checks, alerts on diverging metrics |
| **Scaling breaks a dependency** | 10× replicas open 10× connections to the database → the database falls over | Limits from dependencies (`maxTotalConnections`), connection pools, a database proxy |
| A retry storm inflates the "load" | The autoscaler bloats the service for fake traffic | A metric of unique requests, a cap on the growth rate, an anomaly alert |
| Hitting max | SLO violations | A "service at maximum" alert |
| The autoscaler itself fails | No reaction to growth | Replicas stay as they are (static stability), a fault-tolerant controller |

### Graceful scale-down

| Decision | Why |
|:---------|:----|
| A pod is first removed from the load balancer | No new requests arrive |
| **Draining**: finish in-flight requests (preStop, a termination period) | No dropped requests |
| Queue workers return unprocessed messages | No losses |
| Stateful services | Scaling with shard rebalancing — slowly and carefully, often manually or via a dedicated operator |

> [!WARNING]
> The most dangerous autoscaler mistake is **scaling down when metrics fail**. Protection against it is mandatory: missing data doesn't mean missing load.

---

## 14. Deep Dive 8: The Platform's Architecture and Observability

### Architecture

| Decision | Why |
|:---------|:----|
| A controller with leader election, with services distributed across controller instances | Fault tolerance and scale |
| Aggregating metrics per service before the controller | The controller doesn't read 100,000 pods' metrics directly |
| A decision = a function of (metrics, forecast, schedule, policy) | Deterministic and testable |
| **A decision log with reasons** | "At 19:02 scaled from 40 to 80: RPS 41,000 > 20,000 × 2, capped at the 100% rate" |

### Scaling to zero

| Decision | Why |
|:---------|:----|
| Rarely used services — 0 replicas with no load | Savings |
| The first request is buffered by a proxy while a replica comes up | The request isn't lost |
| The price is **a cold start** (seconds) | Unsuitable for services with a strict SLO |
| Event-driven scaling (KEDA): by queue length, by schedule | Workers needed only when there's work |

### Observability and validating policies

| Tool | Why |
|:-----|:----|
| A "metric — desired — actual replicas" chart | The lag and oscillations become visible |
| **Simulating a policy on historical metrics** | Test a new policy before applying it: how many replicas, SLO violations and cost there would have been |
| A headroom and cost report per service | Where we overpay |
| Alerts: hitting max, frequent changes, metric failures | Policy problems |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A sharp spike | Overload before capacity arrives | Headroom, a warm pool, fast startup, load shedding |
| Oscillations | Instability and SLO violations | Stabilization windows, hysteresis, rate limits |
| Scaling on latency when the database is slow | Amplifying the problem | Scale on incoming load |
| A metrics failure | Mistaken scale-down | Freezing scale-down |
| More replicas break the database | A cascade | Limits from dependencies |
| No room on nodes | Pods don't start | The node autoscaler, a warm pool |
| Inflated resource requests | Surplus nodes | Right-sizing recommendations |
| Dropped requests during scale-down | User-facing errors | Draining, PodDisruptionBudgets |
| A bad forecast | Shortfall or overspend | max with reactive, monitoring the error |
| A cold start from zero | A slow first request | A minimum of 1 replica for sensitive services |

---

## 16. What Changes at 10x Scale

> 🎤 "20,000 services and a million pods?"

| Change | Why |
|:-------|:----|
| Sharded controllers by cluster and namespace | Scale |
| **Automatically tuning policies** from history | Thousands of services can't be tuned by hand |
| Global capacity optimization across regions | Moving load to where the machines are |
| Learned forecasting models that account for events | More accurate than simple seasonality |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Autoscaling basics | [01-scaling-basics](../../../01_Fundamentals/01_Scaling%20basics/README.md) | The basis |
| Load shedding, metastability | [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md) | While scaling |
| TSDBs | [Tier 2 · 4C · 06](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md) | Metrics |
| Bin-packing and fragmentation | [Tier 2 · 4E · 11](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md) | Nodes |
| Warm GPU reserves | [Tier 2 · 4E · 01](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md) | Slow startup |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **The control loop** | Measure → decide → constrain → apply |
| **The proportional formula** | Desired = current × metric / target |
| **A tolerance band** | Ignoring small deviations |
| **Little's law** | Concurrency = rate × time |
| **Capacity headroom** | A target utilization below the maximum |
| **A warm pool** | Capacity ready in advance |
| **A stabilization window** | Scaling down by the maximum over a period |
| **Hysteresis** | Different thresholds for up and down |
| **Predictive scaling** | Capacity ahead of time, by forecast |
| **Node consolidation** | Repacking pods onto fewer machines |
| **Right-sizing (VPA)** | Resource requests based on actual usage |
| **Freezing on a metrics failure** | Don't scale down without data |
| **Scaling to zero** | Zero replicas with no load, at the cost of a cold start |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Why not use a PID controller?</b></summary>

You can, and the ideas are the same (a proportional response, accounting for accumulated error, smoothing). In practice, a simple proportional formula with rate limits and stabilization windows is clearer, easier to tune for thousands of services, and predictable. A PID controller needs coefficients tuned for each system and copes poorly with large lag without extra measures.
</details>

<details>
<summary><b>How do you scale a database?</b></summary>

Reads — read replicas added with load (slowly: data must be copied). Writes — sharding, which can't change within minutes. So databases are usually scaled on a plan, with headroom, and application autoscaling is constrained by their capacity.
</details>

<details>
<summary><b>How do you scale ML inference on GPUs?</b></summary>

By concurrent requests, or queue depth and time to first token, rather than GPU utilization; GPU nodes take minutes to start, so a warm reserve and forecasting matter especially (see [LLM serving](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md#13-deep-dive-7-capacity-autoscaling-and-cost)).
</details>

<details>
<summary><b>Why is horizontal scaling better than vertical?</b></summary>

Horizontal scaling doesn't require restarting existing replicas, provides fault tolerance, and has almost no upper limit. Vertical scaling is simpler for stateful systems and monoliths, but is bounded by machine size and requires restarts. Usually: right-size a replica vertically, and set the replica count horizontally.
</details>

<details>
<summary><b>How does autoscaling affect caches?</b></summary>

New replicas start with a cold local cache — for a while they're slower and put more load on the database. What helps: warming up before readiness, a shared distributed cache instead of a local one, and gradually adding replicas to the load balancer (slow start).
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| A 90% target utilization | No headroom for startup time | 50–70%, depending on how fast load grows |
| Scaling on latency | Amplifies dependency problems | Incoming load as the basis |
| Equally fast up and down | Oscillations | Fast up, slow down |
| No stabilization window | Reacting to noise | The maximum over a window |
| Reactive only | Late for predictable growth | Plus predictive and scheduled |
| Scaling down when metrics are missing | A cascading failure | Freezing |
| Ignoring dependency limits | The database falls over | Limits in the policy |
| Inflated resource requests | Surplus nodes | Right-sizing |
| Removing pods without draining | Dropped requests | preStop, PodDisruptionBudgets |
| No decision log | Impossible to investigate | A reason for every decision |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> An autoscaler is a controller with lag: a loop every 15 s per service computes desired = ⌈current × metric / target⌉ with a tolerance band and the maximum across several metrics. Metrics: RPS per replica or concurrency (Little's law), queue lag for workers (lag / (rate × drain time)), CPU as a secondary one; latency is for alerts, not scaling (a slow database + more replicas = worse). Reaction lag (metrics, the decision, pod startup, a new node) is one to several minutes: headroom (a 60% target), fast up and slow down, a warm node pool and low-priority placeholders, fast startup, load shedding. Stability: a scale-down stabilization window (the maximum over 5 minutes), hysteresis, rate limits, excluding starting pods. Desired = max(reactive, predictive over the capacity-provisioning horizon, scheduled), constrained by bounds and dependencies. Nodes — added for unschedulable pods with the machine type chosen to fit, consolidation, PodDisruptionBudgets, preemptible machines with a fallback; right-sizing resource requests. Safety: no scale-down without fresh metrics, dependency limits, draining on scale-down. A decision log with reasons, and simulating policies on history.

### Self-check

- [ ] I can describe the control loop and compute the desired replica count
- [ ] I can choose a metric for web, queues and ML
- [ ] I can apply Little's law
- [ ] I can explain why latency is a poor primary metric
- [ ] I can break down reaction lag and propose measures
- [ ] I can explain the causes of oscillations and the stability mechanisms
- [ ] I can combine reactive, predictive and scheduled scaling
- [ ] I can describe node autoscaling, consolidation and right-sizing
- [ ] I can list the autoscaler's failure modes and the protections
- [ ] I can describe graceful scale-down and scaling to zero

### Further reading

- Kubernetes documentation: the Horizontal Pod Autoscaler (the algorithm, behavior), the Vertical Pod Autoscaler, the Cluster Autoscaler
- Karpenter and KEDA documentation
- AWS, *Predictive Scaling for EC2 Auto Scaling*
- Rzadca et al., *Autopilot: workload autoscaling at Google* (EuroSys 2020) — automatic right-sizing and scaling
- The [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md) topic
