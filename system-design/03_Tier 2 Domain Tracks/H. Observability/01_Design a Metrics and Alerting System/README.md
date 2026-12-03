**English** | [Русский](README.ru.md)

# Tier 2 · 4H · 01. A Metrics and Alerting System

> **Level:** Medium · **Interview time:** 45 min · **Study time:** ~4 h
> **Key aspects:** collecting metrics (pull versus push, target discovery), the pipeline and cardinality control, evaluating rules (recording and alerting rules, alert states), what exactly to alert on (symptoms versus causes), SLO and multi-window burn rate alerts, deduplication, grouping, inhibition and silences, routing by team, on-call and escalation, monitoring the monitoring (a dead man's switch), scale and alert quality
> **Builds on:** [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md#9-alerting) ([SLOs](../../../01_Fundamentals/16_Observability%20basics/README.md#7-sli-slo-and-sla), [error budgets](../../../01_Fundamentals/16_Observability%20basics/README.md#8-error-budgets)), [Tier 2 · 4C · 06 Time-series DB](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md#6-deep-dive-1-cardinality), [Tier 2 · 4G · 04 Service Discovery](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/04_Design%20a%20Service%20Discovery%20System/README.md), [Tier 1 · 05 Notification System](../../../02_Tier%201%20Core%20Classic/05_Design%20a%20Notification%20System%20%28push%2C%20email%2C%20SMS%29/README.md), [08-consensus](../../../01_Fundamentals/08_Consensus/README.md)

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
7. [Deep Dive 1: Collecting Metrics](#7-deep-dive-1-collecting-metrics)
8. [Deep Dive 2: The Pipeline, Storage and Cardinality](#8-deep-dive-2-the-pipeline-storage-and-cardinality)
9. [Deep Dive 3: Evaluating Rules](#9-deep-dive-3-evaluating-rules)
10. [Deep Dive 4: What to Alert On — SLOs and Burn Rate](#10-deep-dive-4-what-to-alert-on--slos-and-burn-rate)
11. [Deep Dive 5: Deduplication, Grouping and Routing](#11-deep-dive-5-deduplication-grouping-and-routing)
12. [Deep Dive 6: On-Call and Delivering Notifications](#12-deep-dive-6-on-call-and-delivering-notifications)
13. [Deep Dive 7: Monitoring the Monitoring](#13-deep-dive-7-monitoring-the-monitoring)
14. [Deep Dive 8: Scale and Alert Quality](#14-deep-dive-8-scale-and-alert-quality)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

We already designed metrics storage in [the time-series DB](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md). Here it's the whole chain around it: how metrics are **collected** from hundreds of thousands of machines, how rules **turn** them into alerts, and how an alert **reaches the right person** within a minute — once, with context, and without an avalanche of a thousand messages during an outage.

The hardest part here isn't technology but **alert quality**. A system that wakes up the on-call at night with false alarms trains people to ignore alerts — and a real outage gets missed.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Collecting data at scale | Pull and push, target discovery |
| Controlling cardinality | Protection against a series "explosion" |
| Evaluating rules | States, intervals, high availability |
| Reliability engineering | SLOs, error budgets, burn rate |
| Event processing | Deduplication, grouping, inhibition |
| Reliable delivery | Escalations, channels, retries |
| Meta-monitoring | Who watches the monitoring system |

> [!TIP]
> A good opening: "An alert that wakes a person up must be **urgent, actionable and tied to user impact**. Everything else is tickets and dashboards. So the foundation is SLO-based alerts, not an alert per metric."

---

## 1. Problem Statement

> 🎤 "Design a metrics and alerting platform for a company: 5,000 services, 100,000 machines. Teams define alert rules, alerts reach the right team's on-call within 1–2 minutes, and during a major outage the on-call mustn't receive thousands of messages."

**Scenarios:**

```
The checkout error rate rose → within ~2 minutes the checkout on-call gets a push with context and a link to a runbook
A whole data center went down → instead of 3,000 per-service alerts — one "data center eu-1 is unavailable"
Scheduled maintenance on a cluster → alerts are silenced for that period
The alerting system itself went down → an external service notices it's silent and calls the platform on-call
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 3 min |
| API and data | 5 min |
| High-level design | 5 min |
| Deep dives | 22 min |
| Wrap-up | 5 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Scale? | 5,000 services, 100,000 machines, ~200M active series | Sharded collection and storage |
| Collection frequency? | Every 15 s | ~13M points/s |
| How many rules? | ~50,000 alert rules | Sharded evaluation |
| Delivery speed? | The alert reaches the on-call 1–2 minutes after the problem starts | Short evaluation intervals and windows |
| Channels? | Push, SMS, phone call, Slack, email | Different urgency levels |
| On-call? | Schedules, escalations | An on-call service |
| Reliability? | Monitoring must work during outages | Independence from production |

### Functional requirements

1. Collecting metrics from services and machines (pull and push).
2. Alert rules and precomputing rules, defined by teams.
3. Alert states: pending, firing, resolved.
4. Deduplication, grouping, inhibition, silences.
5. Routing by team and severity.
6. On-call, escalations, acknowledgments.
7. Links to dashboards and runbooks in alerts.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Time to notification | 1–2 minutes | A fast reaction |
| No duplicates | One alert — one notification (with scheduled reminders) | Don't annoy people |
| Resilience to avalanches | Hundreds of alerts → a few messages | Working during an outage |
| Availability | Higher than the monitored systems | Otherwise blindness during an outage |
| Quality | The vast majority of pages are actionable | Trust in alerts |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Series:        ~200M active
Collection:    200M / 15 s ≈ 13M points/s

Rules:         50,000 rules every 30 s ≈ 1,700 query evaluations per second
               (each may touch thousands of series → precomputation is mandatory)

Notifications: normally — tens per hour
               in a major outage — thousands of firings per minute → grouped down to tens of messages
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| 13M points/s | Sharded collection and storage (see [the TSDB](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md#10-deep-dive-5-ingesting-a-billion-points-per-second)) |
| Thousands of heavy queries per second | Recording rules, sharded evaluators |
| Avalanches during outages | Grouping and inhibition are mandatory |
| Monitoring is needed precisely during an outage | Separate, independent infrastructure |

---

## 4. API

⏱️ 2 min

### Exposing metrics

```
GET /metrics   (on every service)
http_requests_total{service="checkout", method="POST", code="500"} 1027
http_request_duration_seconds_bucket{service="checkout", le="0.3"} 98211
```

### An alert rule

```yaml
groups:
  - name: checkout-slo
    rules:
      - record: checkout:error_ratio:rate5m
        expr: sum(rate(http_requests_total{service="checkout",code=~"5.."}[5m]))
              / sum(rate(http_requests_total{service="checkout"}[5m]))
      - alert: CheckoutErrorBudgetBurnFast
        expr: checkout:error_ratio:rate1h > (14.4 * 0.001) and checkout:error_ratio:rate5m > (14.4 * 0.001)
        for: 2m
        labels: { severity: page, team: checkout }
        annotations:
          summary: "checkout is burning its error budget fast"
          runbook: "https://runbooks.internal/checkout/errors"
          dashboard: "https://dash.internal/checkout"
```

### Routing

```yaml
route:
  group_by: [alertname, cluster]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers: [severity="page"]
      receiver: oncall-by-team        # by the team label
    - matchers: [severity="ticket"]
      receiver: ticket-queue
inhibit_rules:
  - source_matchers: [alertname="DatacenterDown"]
    target_matchers: [severity="page"]
    equal: [datacenter]
```

---

## 5. Data Model

⏱️ 2 min

| Data | Where | Why |
|:-----|:------|:----|
| Time series | A (sharded) TSDB | The source for rules and dashboards |
| Rules (versioned, in Git) | Configuration | Review and rollback |
| **Alert state** (labels, state, start, last evaluation) | Evaluators' memory + a shared log | State transitions |
| **The notification log** (what was sent, to whom, when) | The alert manager's replicated store | No duplicates |
| Silences (muting markers) | A replicated store | Scheduled maintenance |
| On-call schedules, escalations | The on-call service | Whom to call |
| Incidents, acknowledgments | The on-call service | Tracking the response |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    T["🖥️ Services and machines<br/>/metrics"] -->|"pull"| SCR["📥 Scrapers<br/>(sharded by target)"]
    SD["🧭 Service discovery"] --> SCR
    J["⏱️ Short jobs"] -->|"push"| GW["An ingest gateway"]
    GW --> ING
    SCR --> ING["Ingestion: cardinality<br/>control"]
    ING --> TSDB[("🗄️ TSDB (shards)")]

    TSDB --> EV["⚙️ Rule evaluators<br/>(rule shards, HA pairs)"]
    EV -->|"alerts"| AM["🚨 Alert manager (cluster):<br/>deduplication, grouping,<br/>inhibition, silences"]
    AM --> RT["🧭 Routing by team<br/>and severity"]
    RT --> OC["📟 The on-call service:<br/>schedules, escalations"]
    OC --> CH["📱 Push, SMS, call,<br/>Slack, email"]
    RT --> TK["🎫 Tickets"]

    META["👁️ Meta-monitoring<br/>(separate infrastructure)"] -.->|"dead man's switch"| AM
    TSDB --> DASH["📊 Dashboards"]
```

🗣️ "Key decisions:
- **collection**: scrapers pull metrics from targets found via service discovery, sharded by target; short jobs push on their own;
- **ingestion** controls cardinality, and data goes into a sharded TSDB;
- **rule evaluators** are sharded by rule group and run in pairs for high availability;
- **the alert manager** dedups, groups, inhibits and routes;
- **the on-call service** knows whom to call and how, escalating when there's no acknowledgment;
- **meta-monitoring** runs on separate infrastructure: it checks that monitoring is alive."

---

## 7. Deep Dive 1: Collecting Metrics

> 🎤 "Do services send their metrics, or does the system fetch them?"

| Approach | How | Pros | Cons |
|:---------|:----|:-----|:-----|
| **Pull** (like Prometheus) | A scraper requests `/metrics` from each target every 15 s | It's immediately clear a target is down (`up = 0`); the system controls the load; services stay simple | Network access to targets is needed; short jobs don't live long enough |
| **Push** (like StatsD, OTLP) | A service or agent sends metrics | Suits short jobs, clients behind NAT, events | You can't tell "no data" from "the service is dead" without a separate heartbeat; overload during bursts |

📘 In practice it's **a hybrid**: pull for long-lived services, push for short jobs and mobile or external clients; agents (the OpenTelemetry Collector) on nodes often collect locally and forward the data.

### Collecting at scale

| Decision | Why |
|:---------|:----|
| Targets come from **service discovery** | The list changes constantly (see [service discovery](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/04_Design%20a%20Service%20Discovery%20System/README.md)) |
| **Sharding targets** across scrapers (by a hash of the target) | One scraper can't poll 100,000 machines |
| A pair of scrapers per shard | One failing doesn't create a "hole" in the data |
| A scraper in the same cluster or zone as its targets | Fewer network problems |
| A scrape timeout shorter than the interval | A slow target doesn't delay the others |

---

## 8. Deep Dive 2: The Pipeline, Storage and Cardinality

> 🎤 "A developer added a `user_id` label to a metric. What happens?"

```
http_requests_total{service, method, code}                    → ~100 series per service
http_requests_total{service, method, code, user_id}           → × 10M users = 1B series ❌

The consequences: ingestion and TSDB memory, slow queries, rule evaluation falls behind → alerts arrive late
```

| Solution | How |
|:---------|:----|
| **Series limits per service / team** | Exceeding it — new series are dropped, with an alert to the owner |
| Forbidden labels (user_id, request_id, email) | Checked at ingestion |
| Dropping and aggregating labels in agents | High cardinality is collapsed before sending |
| Histograms instead of labels for latencies | A fixed set of buckets |
| A "top services by series" report | Visibility of costs |

📘 Cardinality and its cost are covered in detail in [the TSDB](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md#6-deep-dive-1-cardinality). For alerting, another consequence matters: **a cardinality explosion slows down rule evaluation**, which means alerts arrive late exactly when something has gone wrong.

### Storage

| Decision | Why |
|:---------|:----|
| Hot, high-resolution data (days to weeks) | Rules and operational dashboards |
| Downsampling for long-term retention | Trends and planning |
| A write-ahead log in agents (WAL) | Not losing data when storage is unavailable |

---

## 9. Deep Dive 3: Evaluating Rules

> 🎤 "How does an alert rule work?"

### Recording rules

📘 **A recording rule** computes the result of a heavy expression in advance (e.g. a service's error ratio over 5 minutes) and stores it as a new series. Alerts and dashboards then read one ready-made series instead of aggregating thousands of series each time.

### Alert states

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Pending: the condition is true
    Pending --> Inactive: false before "for" elapses
    Pending --> Firing: true for longer than "for" (e.g. 2 min)
    Firing --> Resolved: the condition is false
    Resolved --> [*]
```

| Parameter | Why |
|:----------|:----|
| The evaluation interval (15–60 s) | Reaction speed versus load |
| **`for`** — how long the condition must hold | Don't wake people for a brief spike |
| Alert labels (team, severity, cluster) | Routing and grouping |
| Annotations (description, runbook, dashboard) | Context for the on-call |

### High availability and scale

| Decision | Why |
|:---------|:----|
| **Rule groups are sharded** across evaluators | 50,000 rules |
| Two copies of each shard evaluate the same rules | One failing doesn't lose alerts |
| The alert manager removes duplicates from the two copies | One alert — one notification |
| Accounting for late data (a small window offset) | A rule doesn't fire falsely because the latest points are incomplete |
| An alert on **missing data** (`absent()`) | A service stopped sending metrics — that's a problem too |

---

## 10. Deep Dive 4: What to Alert On — SLOs and Burn Rate

> 🎤 "Which metrics should get alerts, so people aren't woken up for nothing?"

### Symptoms versus causes

| Alert | Type | Wake someone up? |
|:------|:-----|:-----------------|
| The checkout error rate is above the SLO | **A symptom**: users are suffering | ✅ Yes |
| CPU on one server is at 95% | A cause that may affect nothing | ❌ A ticket or a dashboard |
| A disk will fill up in 4 hours | A predictable problem that needs action | ✅ Yes (before it becomes a symptom) |
| One replica out of 50 failed | The system has headroom and copes | ❌ A ticket |

### Error budgets and burn rate

```
An availability SLO of 99.9% over 30 days → the error budget = 0.1% of requests
Over 30 days that's equivalent to 30 × 24 × 60 × 0.001 = 43.2 minutes of total unavailability

Burn rate = the current error rate / the allowed error rate
  a burn rate of 1   → the budget runs out exactly at 30 days
  a burn rate of 14.4 for 1 hour → 14.4 / 720 = 2% of the monthly budget spent in an hour
```

### Multi-window alerts

📘 A recommendation from the SRE Workbook (Google): alert on **the rate of budget consumption** in two windows at once — a long one (the signal is substantial) and a short one (the problem is still ongoing, not over):

| Severity | Burn rate | Long window | Short window | Budget consumed | Action |
|:---------|:----------|:------------|:-------------|:----------------|:-------|
| Fast burn | 14.4 | 1 hour | 5 minutes | 2% | **Page** |
| Medium | 6 | 6 hours | 30 minutes | 5% | **Page** |
| Slow | 1 | 3 days | 6 hours | 10% | Ticket |

| Why this beats "errors > 1%" | Explanation |
|:-----------------------------|:------------|
| Tied to user impact | The threshold is derived from the SLO |
| Short spikes don't wake anyone | The long window requires substantial consumption |
| The alert recovers quickly | The short window clears the alert once the problem is over |
| Slow problems aren't lost | The 3-day window catches "quiet" degradation |

> [!IMPORTANT]
> **Senior+ signal:** propose **multi-window burn rate** alerts instead of static thresholds, and explain the arithmetic: 14.4 × 1 hour = 2% of the monthly budget. It shows you understand SLOs as a tool, not just a report.

---

## 11. Deep Dive 5: Deduplication, Grouping and Routing

> 🎤 "A data center went down. 3,000 alerts fired. What does the on-call receive?"

### The alert manager's functions

| Function | How | Example |
|:---------|:----|:--------|
| **Deduplication** | Identical alerts (the same labels) from two evaluators → one | HA pairs |
| **Grouping** | Alerts with the same `group_by` values are merged into one notification | 200 machines with `HostDown` in a cluster → one message with a list |
| **Inhibition** | If alert A fires, alerts B with the same label value aren't sent | `DatacenterDown` suppresses every service page for that data center |
| **Silences** | Temporarily muting by labels | Scheduled maintenance on a cluster |
| **Routing** | A tree of rules by labels → a receiver | `team=checkout, severity=page` → the checkout on-call |

### Timings

| Parameter | Meaning |
|:----------|:--------|
| `group_wait` (30 s) | Wait for similar alerts to gather before sending a group's first notification |
| `group_interval` (5 min) | How often to report new alerts in an already-notified group |
| `repeat_interval` (4 h) | How often to remind about an ongoing alert |

```
With no processing:  3,000 messages in a minute ❌
With inhibition:     "DatacenterDown eu-1" — 1 page to the infrastructure on-call
                     the data center's service pages are suppressed, but visible on the incident page
```

### High availability of the manager

📘 The alert manager runs as a cluster of several nodes; all of them receive all alerts, and **the notification log** is propagated between nodes (e.g. via gossip). Before sending, a node checks the log — so a notification goes out once, even if nodes process the alert in parallel. A small number of duplicates during failures is acceptable: two notifications are better than none.

---

## 12. Deep Dive 6: On-Call and Delivering Notifications

> 🎤 "The alert went out. How do you guarantee a person woke up and is handling it?"

| Mechanism | How |
|:----------|:----|
| **An on-call schedule** | Who's on call for the team right now; time zones, overrides |
| **Escalation** | No acknowledgment within 5 minutes → the secondary on-call → a manager |
| **Acknowledgment** (ack) | The on-call acknowledged — escalation stops |
| Several channels by severity | A page: push + SMS + a phone call; a ticket: Slack, email |
| **Delivery reliability** | Retries, several SMS and call providers (see [notifications](../../../02_Tier%201%20Core%20Classic/05_Design%20a%20Notification%20System%20%28push%2C%20email%2C%20SMS%29/README.md)) |
| Creating an incident | A channel, participants, a timeline |

### A good alert

```
[PAGE] checkout: error budget burn rate 18× (1 h), 21× (5 min)
Impact: ~1.8% of checkout requests are failing
Started: 14:02 UTC
Dashboard: https://dash.internal/checkout
Runbook: https://runbooks.internal/checkout/errors
Recent deploys: checkout v2.14 at 13:58 (canary 25%)
```

| Element | Why |
|:--------|:----|
| What broke and how badly | Understanding the urgency |
| A link to the runbook | First steps without searching |
| A dashboard | Context |
| **Recent changes** | Most outages are caused by changes (see [deployment](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md#14-deep-dive-8-observability-metrics-and-stateful-services)) |

---

## 13. Deep Dive 7: Monitoring the Monitoring

> 🎤 "What if the alerting system itself goes down?"

📘 The most dangerous situation is silence: there are no alerts not because everything's fine, but because monitoring isn't working.

| Mechanism | How |
|:----------|:----|
| **A dead man's switch** (a watchdog) | A rule that **always** fires; an external independent service expects it every N minutes — if it doesn't arrive, that service calls the platform on-call itself |
| **Independent infrastructure** | Monitoring doesn't depend on the same databases, networks and regions as production; otherwise a production outage switches off monitoring too |
| Alerts on the monitoring's own health | Scraper failures, rule evaluation lag, notification sending errors |
| Cross-monitoring between regions | Region A's monitoring watches B, and vice versa |
| Regularly testing the chain | A test alert travels the whole path to a phone |

```
A watchdog alert → the alert manager → an external service (expecting a signal every 5 minutes)
No signal for 10 minutes → the external service calls the platform on-call:
"The alerting system isn't responding"
```

> [!WARNING]
> A classic mistake: monitoring is deployed in the same cluster and uses the same databases as production. During a major outage it goes down along with production — and the team is left without data exactly when it's needed most.

---

## 14. Deep Dive 8: Scale and Alert Quality

### Scale

| Decision | Why |
|:---------|:----|
| **A hierarchy**: local collection and rules in each cluster + a global tier for aggregates | Local alerts keep working even if the global tier fails |
| Horizontally scalable global storage (like Thanos, Mimir, Monarch) | Company-wide queries |
| Rules next to the data | Fewer network dependencies |
| Recording rules for every heavy expression | Storage load |

### Alert quality

| Metric | Why |
|:-------|:----|
| **Pages per on-call shift** | Too many — burnout and ignoring alerts |
| **The share that's actionable** | A page with no action is a candidate for removal or downgrading to a ticket |
| Mean time to acknowledge (MTTA) | Whether delivery works |
| Alerts that fired and resolved on their own within minutes | Flapping ones — add `for` or reconsider |
| Incidents detected by something other than alerts (complaints) | Gaps in coverage |

| Practice | Why |
|:---------|:----|
| Regular alert reviews by the team | Removing noisy alerts, adding missing ones |
| Every page has a runbook | The action is clear |
| New alerts start in ticket mode | Checking noisiness before waking people up |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A user_id label | A series explosion, rules falling behind | Limits, forbidden labels, aggregation in agents |
| A service stopped exposing metrics | Silence instead of an alert | `up == 0`, `absent()` |
| A brief spike | A false page at night | `for`, burn rate windows |
| Alerts on every cause | Alert fatigue | Alerts on symptoms and SLOs |
| A data center goes down | Thousands of notifications | Grouping and inhibition |
| Two HA evaluators | Double notifications | Deduplication |
| Scheduled maintenance | False pages | Silences |
| The on-call didn't respond | An outage with no response | Escalation |
| Monitoring went down with production | Blindness | Independent infrastructure |
| The alerting system itself is silent | An unnoticed outage | A dead man's switch |
| Heavy queries in rules | Evaluation lag | Recording rules |

---

## 16. What Changes at 10x Scale

> 🎤 "2 billion series and 500,000 rules?"

| Change | Why |
|:-------|:----|
| A global multi-tier system (local zones + global aggregates) | Scale and fault tolerance |
| Automatically generating SLO alerts from service descriptions | Uniformity across thousands of services |
| Anomaly detection as a complement to SLOs | New, unknown problems |
| Automatically correlating alerts into incidents | Less manual triage |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| SLIs, SLOs, error budgets, alerting basics | [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md) | The basis |
| Storing series, cardinality | [Tier 2 · 4C · 06](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md) | Metrics storage |
| Service discovery | [Tier 2 · 4G · 04](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/04_Design%20a%20Service%20Discovery%20System/README.md) | Collection targets |
| Reliable notification delivery | [Tier 1 · 05](../../../02_Tier%201%20Core%20Classic/05_Design%20a%20Notification%20System%20%28push%2C%20email%2C%20SMS%29/README.md) | Channels |
| Clusters and agreement | [08-consensus](../../../01_Fundamentals/08_Consensus/README.md) | The manager's HA |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Pull and push** | Fetching metrics or receiving them |
| **A recording rule** | A precomputed series |
| **An alerting rule and `for`** | A condition and a hold duration |
| **Inactive, pending, firing, resolved** | Alert states |
| **A symptom versus a cause** | User impact versus an internal metric |
| **Burn rate** | The rate of error budget consumption |
| **A multi-window alert** | A long and a short window at the same time |
| **Deduplication, grouping, inhibition, silences** | The alert manager's functions |
| **Escalation and acknowledgment** | Guaranteeing a human responds |
| **A dead man's switch** | An always-firing alert to check liveness |
| **Meta-monitoring** | Monitoring the monitoring system itself |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do you alert on latency, not just errors?</b></summary>

A latency SLI: the share of requests faster than a threshold (e.g. 300 ms), computed from histogram buckets. Then the same error budget and burn rate apply: "bad" requests are those slower than the threshold.
</details>

<details>
<summary><b>Do you need machine learning for alerting?</b></summary>

Anomaly detection is useful as a complement (unpredictable metrics, new services without SLOs), but as the main paging mechanism it produces many false positives and is hard to explain. The foundation is SLOs and explicit rules; anomalies are for tickets and hints.
</details>

<details>
<summary><b>How do you alert on low traffic (a service with 10 requests per minute)?</b></summary>

The error rate at low traffic is very noisy: 1 error out of 10 is 10%. Longer windows, a minimum request count in the condition, synthetic probes (artificial requests once a minute), and combining several small services into a shared SLO help.
</details>

<details>
<summary><b>How do metrics, logs and traces differ for alerting?</b></summary>

Metrics are the basis of alerts: cheap, fast, aggregated. Logs are for investigation and for rare alerts on specific events. Traces are for finding where in a chain of calls the problem lies. Alerting on logs is expensive at scale; metrics are often derived from logs.
</details>

<details>
<summary><b>How do you migrate a large company to SLO-based alerts?</b></summary>

Start with critical user journeys (sign-in, payment), define SLIs and SLOs together with product, generate standard burn rate alerts automatically, move old cause-based alerts to tickets, and remove them based on reviews.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| A page for every metric (CPU, memory) | Alert fatigue | Pages on symptoms and SLOs |
| A static "errors > 1%" threshold | False positives and misses | Multi-window burn rate |
| No `for` | Pages for second-long spikes | A hold duration |
| No alert on missing data | Silence = "all is well" | `up`, `absent()` |
| High-cardinality labels | Rule lag and cost | Limits and checks |
| No grouping or inhibition | Thousands of messages during an outage | Grouping, inhibition |
| A single rule evaluator | Losing alerts on failure | HA pairs + deduplication |
| Monitoring on the same infrastructure | Blindness during an outage | Independent infrastructure |
| No dead man's switch | An unnoticed monitoring outage | An external check |
| A page with no runbook or context | A slow response | Links, impact, recent changes |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Collection: pull for long-lived services (targets from service discovery, scrapers sharded by a hash of the target, `up` shows unavailability), push for short jobs and external clients, agents with a WAL. Ingestion with series limits and a ban on high-cardinality labels (otherwise rules fall behind and alerts arrive late); a sharded TSDB. Rule evaluators are sharded by group and run in pairs; recording rules precompute heavy expressions; states inactive → pending → firing (after `for`) → resolved; alerts on missing data. Wake people only for symptoms and SLOs: a 99.9% SLO = 43.2 min per month, a burn rate of 14.4 over 1 h and 5 min = 2% of the budget → a page, 6 over 6 h → a page, 1 over 3 days → a ticket. The alert manager (a cluster with a propagated notification log): deduplicating HA duplicates, grouping (200 machines → one message), inhibition (a data center failure suppresses service pages), silences, routing by team and severity. The on-call service: schedules, escalation without acknowledgment, several channels and providers; an alert carries impact, a runbook, a dashboard and recent deploys. Meta-monitoring on independent infrastructure with a dead man's switch. Quality: pages per shift, the actionable share, reviews.

### Self-check

- [ ] I can compare pull and push
- [ ] I can shard metrics collection
- [ ] I can explain how cardinality breaks alerting
- [ ] I can describe recording rules and alert states
- [ ] I can tell symptoms from causes
- [ ] I can compute the error budget and burn rate
- [ ] I can design multi-window alerts
- [ ] I can explain deduplication, grouping, inhibition and silences
- [ ] I can design escalations and reliable delivery
- [ ] I can design monitoring of the monitoring

### Further reading

- The Google SRE Workbook, the chapter *Alerting on SLOs* (multi-window burn rate)
- The Google SRE Book, the chapters *Monitoring Distributed Systems* and *Practical Alerting*
- Prometheus and Alertmanager documentation: rules, grouping, inhibition, high availability
- Adams et al., *Monarch: Google's Planet-Scale In-Memory Time Series Database* (VLDB 2020)
- Rob Ewaschuk, *My Philosophy on Alerting*
