**English** | [Русский](README.ru.md)

# Tier 2 · 4G · 07. A Feature Flags and A/B Testing Platform

> **Level:** Medium · **Interview time:** 45 min · **Study time:** ~4–5 h
> **Key aspects:** local flag evaluation and rule distribution, deterministic group assignment via hashing, the randomization unit, concurrent experiments (layers and mutual exclusion), the exposure log, the metrics pipeline, statistics (power, MDE, sample size), CUPED, peeking and sequential tests, the SRM check, novelty and interference effects, guardrail metrics and automatic stopping, SDK reliability
> **Builds on:** [Tier 2 · 4G · 06 Deployment](../06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md#12-deep-dive-6-feature-flags), [Tier 2 · 4E · 07 Recommender](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/07_Design%20a%20Recommendation%20System%20%28Netflix%20or%20Amazon%29/README.md#13-deep-dive-7-evaluation-and-ab-tests), [Tier 2 · 4E · 06 Eval](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.md#8-deep-dive-2-datasets), [Tier 2 · 4F · 05 Clickstream](../../F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md#8-deep-dive-2-stream-processing-and-stitching-users), [Tier 2 · 4F · 02 Batch](../../F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md)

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
7. [Deep Dive 1: Evaluating Flags and Distributing Rules](#7-deep-dive-1-evaluating-flags-and-distributing-rules)
8. [Deep Dive 2: Assigning Groups](#8-deep-dive-2-assigning-groups)
9. [Deep Dive 3: Concurrent Experiments](#9-deep-dive-3-concurrent-experiments)
10. [Deep Dive 4: Exposures and the Metrics Pipeline](#10-deep-dive-4-exposures-and-the-metrics-pipeline)
11. [Deep Dive 5: Experiment Statistics](#11-deep-dive-5-experiment-statistics)
12. [Deep Dive 6: Experiment Pitfalls](#12-deep-dive-6-experiment-pitfalls)
13. [Deep Dive 7: Governance and Safety](#13-deep-dive-7-governance-and-safety)
14. [Deep Dive 8: Scale and Reliability](#14-deep-dive-8-scale-and-reliability)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In [the deployment system](../06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md#12-deep-dive-6-feature-flags), feature flags were a safety tool. Here we have a whole platform that answers the question **"did it get better?"**: hundreds of teams run thousands of experiments, and every product decision rests on their results.

The engineering part (fast flag evaluation, group assignment, logs) is only half the problem. The other half is **statistical correctness**: a platform that systematically produces false "wins" is worse than no platform at all, because teams confidently make the wrong decisions.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Distributed configuration | Rule distribution, local evaluation |
| Deterministic hashing | Stable groups with no storage |
| Data pipelines | Exposures, joining with events, metrics |
| Statistics | Power, sample size, confidence intervals |
| Data quality | SRM, peeking, interference |
| Reliability | The SDK must never take the application down |

> [!TIP]
> A good framing: "An experimentation platform = **assignment** (who's in which group) + **exposure** (who actually saw the change) + **metrics** (what changed) + **statistics** (whether to believe it). A mistake in any of the four links makes the result worthless."

---

## 1. Problem Statement

> 🎤 "Design a feature flags and A/B testing platform for a company with 100 million daily active users: 300 teams, about 1,000 concurrent experiments, flags checked millions of times per second. Teams must get trustworthy experiment results."

**Scenarios:**

```
The checkout team tests a new button: 50% see blue, 50% see green
After 2 weeks: "conversion +1.8%, confidence interval [+0.6%; +3.0%]" → a decision to ship
Meanwhile, 40 other experiments run on the same users
A new feature broke payments on Android → a guardrail metric stopped the experiment within 15 minutes
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| API and data | 4 min |
| High-level design | 5 min |
| Deep dives | 22 min |
| Wrap-up | 5 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Scale? | 100M daily actives, ~1,000 concurrent experiments | Concurrent experiments on the same users |
| Where are flags checked? | Servers, the web, mobile apps | An SDK for each platform |
| Check frequency? | Millions per second in total | Local evaluation, no network |
| How fast must changes apply? | An emergency switch-off — seconds | Push distribution |
| Results? | Daily; guardrails — near real time | Batch and streaming pipelines |
| Who uses the platform? | Product teams, analysts | Simplicity and protection against statistical mistakes |
| Privacy? | Minimal personal data | Rules don't reveal more than needed to clients |

### Functional requirements

1. Flags: enabling by percentage, targeting by attributes, emergency switch-off.
2. Experiments: variants, shares, a layer, the primary metric, guardrails, duration.
3. Stable assignment of users to groups.
4. An exposure log.
5. Computing metrics and statistics for each experiment.
6. Automatic quality checks (SRM) and stopping on guardrails.
7. An audit of changes and an experiment review process.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Evaluation speed | < 1 ms, locally | On the request path |
| Propagating changes | Seconds | Emergency switch-off |
| Reliability | A platform failure doesn't break applications | An SDK with default values |
| Correctness | A controlled rate of false conclusions | Trust in decisions |
| Result freshness | Hours for final results, minutes for guardrails | Decision speed and safety |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Flag evaluations:  ~10M per second (servers + clients) → only locally in the SDK
Exposures:         100M users × ~20 experiments → ~2B first exposures per day
Product events:    ~10B per day → joined with exposures for metrics

Sample size (an example):
  a baseline conversion of p = 5%, we want to detect a change of 0.1 pp (2% relative)
  α = 0.05, 80% power → n per group ≈ 16 · p(1−p) / δ²
                       = 16 · 0.0475 / 0.000001 ≈ 760,000 users per group
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Millions of evaluations per second | Rules in the SDK's memory, with no network calls |
| Billions of exposures | Batched sending, dedup, columnar storage |
| Hundreds of thousands of users per group are needed | Small effects require large samples or variance reduction |
| Thousands of experiments | Automatic computation and checks, not manual analysis |

---

## 4. API

⏱️ 2 min

### The SDK

```python
client = Experiments(sdk_key=..., defaults={"checkout-button": "control"})
variant = client.variant("checkout-button", user=User(id="u_42", country="PL", platform="android"))
# → "green"; the exposure is recorded automatically on this call
if client.enabled("new-payment-flow", user):
    ...
```

### Describing an experiment

```yaml
kind: Experiment
key: checkout-button
owner: checkout-team
hypothesis: "A green button will increase payment conversion"
unit: user_id
layer: checkout-ui
allocation: { control: 50, green: 50 }   # % of the layer's traffic
targeting: { country: [PL, DE], platform: [android, ios, web] }
metrics:
  primary: purchase_conversion
  secondary: [average_order_value]
  guardrails: [crash_rate, checkout_latency_p95, revenue_per_user]
mde: 2%                  # the minimum effect of interest (relative)
duration: 14d
```

---

## 5. Data Model

⏱️ 2 min

| Data | Where | Why |
|:-----|:------|:----|
| Flag and experiment definitions (versioned) | A configuration store + an audit log | The source of truth |
| Compiled rules for SDKs | A CDN / streaming distribution | Fast delivery |
| **Exposures**: the user, experiment, variant, time of first exposure | Kafka → a columnar store | The basis of analysis |
| **Metric definitions** (a single semantic layer) | A metrics catalog | Every team computes the same way |
| Per-user, per-day aggregates | The data lake | Computing results quickly |
| Results: effect estimates, intervals, checks | A results DB | Dashboards and decisions |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    UI["🧑‍💼 UI / API:<br/>flags, experiments, review"] --> CFG[("🗂️ Configuration<br/>(versions, audit)")]
    CFG --> DIST["📡 Distributing rules<br/>(a CDN + a change stream)"]
    DIST --> SDK1["📦 Server-side SDK<br/>(rules in memory)"]
    DIST --> SDK2["📱 Client-side SDK<br/>(ready-made values)"]
    SDK1 & SDK2 -->|"exposures in batches"| K[["📨 Kafka"]]
    EV[["📨 Product events"]] --> PIPE
    K --> PIPE["⚙️ The metrics pipeline:<br/>deduplicating exposures,<br/>joining with events"]
    PIPE --> STATS["📐 The statistics engine:<br/>effects, intervals,<br/>SRM, CUPED"]
    STATS --> RES["📊 Results, alerts"]
    K --> RT["⚡ Streaming guardrails"]
    RT -->|"auto-stop"| CFG
```

🗣️ "Key decisions:
- **configuration** of flags and experiments with versions and auditing;
- **distribution**: server-side SDKs receive all the rules and evaluate **locally**; client-side ones receive only ready-made values for their user (the rules aren't revealed);
- **exposures** — at the moment the user actually saw the change, in batches into Kafka;
- **the metrics pipeline** dedups exposures and joins them with product events using shared metric definitions;
- **the statistics engine** computes effects, intervals and quality checks;
- **streaming guardrails** stop a harmful experiment within minutes."

---

## 7. Deep Dive 1: Evaluating Flags and Distributing Rules

> 🎤 "A flag is checked 10 million times per second. How do you keep the flag service from becoming a bottleneck?"

### Local evaluation

| Approach | Pros | Cons |
|:---------|:-----|:-----|
| A network call on every check | Always current | Latency, load, the flag service as a single point of failure ❌ |
| **Rules in the SDK's memory** ⭐ | Microseconds, works when the service is unavailable | Changes need distributing |

```
The rule for the new-payment-flow flag:
  if country ∈ {PL, DE} and platform = android → 20% of users enabled
  otherwise → disabled
The SDK computes: hash(salt, user_id) → bucket 0..9999 → bucket < 2000 → enabled
```

### Distribution

| Decision | Why |
|:---------|:----|
| An initial load from the CDN (a snapshot of all rules) | Fast application startup |
| **A change stream** (SSE / WebSocket / a gRPC stream) | Emergency switch-off within seconds |
| A configuration version | The SDK knows what it has is current |
| **Default values in code** | If configuration is unavailable at startup, the application still works |

### Client-side SDKs

| Problem | Solution |
|:--------|:---------|
| Shipping all the rules to a mobile app reveals targeting and unannounced features | The server evaluates flags for the user and returns **only the values** |
| The mobile app is offline | A cache of the last values |
| A value mustn't "flicker" during a session | Values are fixed at session start |

---

## 8. Deep Dive 2: Assigning Groups

> 🎤 "How do you guarantee a user always sees the same variant, without storing assignments for millions of users?"

### Deterministic hashing

```
bucket = hash(experiment_salt + user_id) mod 10,000

Experiment checkout-button, salt "cb-2026-11":
  u_42 → hash → 3,817 → buckets 0–4,999 = control, 5,000–9,999 = green → control
  the same u_42 tomorrow, on another server, in another SDK → again 3,817 → control ✅
```

| Property | Why it matters |
|:---------|:---------------|
| **No storage** | Millions of users × thousands of experiments needn't be recorded |
| The same in every SDK and service | One user — one variant everywhere |
| **Its own salt for each experiment** | Otherwise the same users always land in "the first half" of every experiment — the results correlate |
| A good (uniform) hash function | Groups of equal size |

### Changing shares

```
Was: 10% in the experiment (buckets 0–999)
Now: 50% (buckets 0–4,999)
→ everyone who was in the experiment stays in it; new users are added ✅
Never reshuffle existing users — otherwise some will see both variants
```

### The randomization unit

| Unit | When |
|:-----|:-----|
| **The user** | The main choice — stable across devices when signed in |
| The device / a cookie | Logged-out users (accounting for stitching at sign-in — see [clickstream](../../F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md#8-deep-dive-2-stream-processing-and-stitching-users)) |
| The session | Changes that don't affect long-term behavior |
| The company (B2B) | Users at one company must see the same thing |
| The city, the region | Marketplaces, where users affect one another |

> [!IMPORTANT]
> **Senior+ signal:** name **a separate salt for each experiment** and the rule of **never reshuffling** assigned users when shares change. Both mistakes silently distort results, and they're hard to detect after the fact.

---

## 9. Deep Dive 3: Concurrent Experiments

> 🎤 "1,000 experiments run at the same time on the same users. Don't they interfere with each other?"

### Layers

📘 Google described an infrastructure for **overlapping experiments**: the product's parameters are divided into **layers**. Within a layer, experiments are **mutually exclusive** (a user lands in at most one), while different layers **overlap independently** (a user takes part in experiments from different layers at once).

```
Layer "checkout-ui":      experiments A (buckets 0–4,999) and B (5,000–9,999) — a user is in only one
Layer "search-ranking":   experiments C and D — the layer's own salt, an independent split
Layer "recommendations":  E

User u_42: A (checkout-ui) + D (search-ranking) + E (recommendations)
```

| When in the same layer | When in different ones |
|:-----------------------|:-----------------------|
| The experiments change the same thing (the button's color and the same button's text) | Independent parts of the product |
| A conflict or a strong interaction is possible | An interaction is unlikely |

### Why overlap is acceptable

📘 If layers are randomized independently, experiment D's effect is, on average, spread evenly across A's groups — it adds noise but doesn't bias the estimate of A's effect. Overlap lets every experiment use **all of the traffic**, rather than splitting it into 1,000 parts.

### A global holdout group

| Decision | Why |
|:---------|:----|
| **A holdout**: e.g. 1% of users get no new features for a quarter | Measures the combined effect of every launched change (the sum of individual "wins" is often smaller than expected) |

---

## 10. Deep Dive 4: Exposures and the Metrics Pipeline

> 🎤 "A user is assigned to a group. When do you consider them part of the experiment?"

### Exposure, not assignment

```
An experiment changes the payment page
All 100M users are assigned, but only 3M opened the payment page

Analyzing everyone assigned → 97M users with no difference at all "dilute" the effect
→ the effect is 30× smaller, and power drops ❌

Analyzing those who actually saw the change (exposure) → 3M ✅
```

| Decision | Why |
|:---------|:----|
| The SDK records an exposure **at the moment of the call** that affects the user | Analyzing only those actually affected |
| The exposure is recorded **the same way in both groups** | Otherwise the groups aren't comparable (in control we also log "would have seen the change") |
| Dedup: the user's first exposure | The start of the observation period |
| Batched sending | Billions of events |

### Metrics

| Decision | Why |
|:---------|:----|
| **Shared metric definitions** (a catalog / semantic layer) | Otherwise every team computes "conversion" its own way, and results aren't comparable |
| Events **after** the first exposure | Behavior before the experiment isn't part of the effect |
| Per-user aggregates (a sum, whether there was a purchase) | The unit of analysis = the unit of randomization |
| Ratio metrics (average order value = revenue / orders) | A special variance formula (the delta method), because the denominator is random too |
| Daily batch computation + streaming for guardrails | Accuracy and a fast reaction |

---

## 11. Deep Dive 5: Experiment Statistics

> 🎤 "Conversion in the test group is 5.09%, in the control group 5.00%. Is that a win?"

### Core concepts

| Concept | Meaning |
|:--------|:--------|
| **The p-value** | The probability of seeing this difference or a larger one if there's actually no effect |
| α (usually 0.05) | The acceptable rate of false "wins" |
| **A confidence interval** | The range of plausible effect values — more informative than "significant / not significant" |
| **Power** (usually 80%) | The probability of detecting a real effect of a given size |
| **MDE** | The minimum effect the experiment can reliably detect |

### Sample size

```
n per group ≈ 16 · σ² / δ²       (for α = 0.05 and 80% power)

Conversion 5%, δ = 0.1 pp (+2% relative):
  σ² = p(1−p) = 0.0475 → n ≈ 760,000 per group

To detect +1% relative (0.05 pp) → 4× more: ~3M per group
```

📘 The conclusion: **small effects require enormous samples**. If a service has 100,000 users a day, an experiment for a 1% effect will take months — so either accept a larger MDE, or reduce variance.

### Duration

| Rule | Why |
|:-----|:----|
| At least 1–2 full weeks | Weekly seasonality (behavior on weekends differs) |
| The duration and sample size are set **before launch** | Protection against peeking |

### CUPED: variance reduction

📘 **CUPED** (Microsoft, 2013): use the user's behavior **before the experiment** as a covariate. If a user already bought a lot before, part of the spread in their metric is explained by that, not by the experiment. Subtracting the predictable part reduces variance — often by tens of percent, which means a smaller sample is needed or the experiment finishes sooner.

```
Y_cuped = Y − θ · (X − mean X)
  Y — the metric during the experiment, X — the same metric over the period before it
  θ is chosen to minimize variance
If X and Y correlate with r = 0.6 → variance shrinks by a factor of (1 − r²) = 0.64
→ ~36% fewer users are needed
```

### Multiple comparisons

| Problem | Solution |
|:--------|:---------|
| 20 metrics × α = 0.05 → on average one "significant" by chance | **The primary metric up front**; corrections (e.g. Benjamini–Hochberg) for secondary ones |
| Many variants | Corrections for the number of comparisons |
| Slices by country and platform | Exploratory findings that need confirming with a new experiment |

---

## 12. Deep Dive 6: Experiment Pitfalls

> 🎤 "Which mistakes most often make results untrustworthy?"

### Peeking

```
The team checks the p-value every day and stops the experiment as soon as p < 0.05
→ with no effect, the chance of seeing p < 0.05 at least once over 30 checks is far above 5%
→ the false "win" rate grows many times over ❌
```

| Solution | How |
|:---------|:----|
| A fixed horizon | A decision only on a predetermined date |
| **Sequential tests** (always-valid p-values, mSPRT) | You can look at any time while still controlling the error rate |
| The UI hides "significance" until the end | Protection against temptation |

### Sample ratio mismatch (SRM)

```
Expected: 50/50
Observed: 508,000 versus 492,000 (out of 1,000,000)

χ² = 2 · (8,000² / 500,000) = 256 → p ≈ 0

A 1.6 pp difference with a million users can't happen by chance →
there's a bug somewhere: assignment, exposures, bot filtering, crashes in one group
```

📘 **SRM** is the most important automatic check: if the group proportions don't match the expected ones, the results **can't be trusted**, however "significant" they look. A frequent cause is a variant that breaks page loading or logging, so some of the group's users simply never reach the exposure.

### Other pitfalls

| Pitfall | What happens | Solution |
|:--------|:-------------|:---------|
| **The novelty effect** | Something new attracts attention in the first days | Sufficient duration, analyzing trends over time |
| The primacy effect | Users initially resist a change | The same |
| **Interference** | A marketplace: discounts in the test group take inventory from control; a social network: a test feature affects friends in control | Cluster randomization (cities, companies, communities), time-based switchback experiments |
| Changing shares mid-experiment | Simpson's paradox in the aggregates | Analyze by period, or don't change shares |
| Bots in the data | Noise and SRM | Filtering before analysis |

> [!WARNING]
> The platform must check SRM and warn about peeking **automatically**. Otherwise, with thousands of experiments, false conclusions are inevitable — and they look just as convincing as real ones.

---

## 13. Deep Dive 7: Governance and Safety

| Mechanism | Why |
|:----------|:----|
| **Reviewing an experiment** before launch: the hypothesis, the primary metric, the MDE, the duration | Prevents "fishing" through metrics |
| **Guardrail metrics** with automatic stopping | Crash rate, latency, revenue — a harmful experiment is switched off within minutes |
| Gradual enablement (1% → 5% → 50%) | Safety checks first, then power |
| An audit of flag and experiment changes | Who changed a share and when |
| Permissions: who can change which flag | Someone else's flag can't be "accidentally" switched off |
| The flag lifecycle | Temporary flags are removed after a decision |
| Privacy | Targeting without unnecessary personal data; clients get only values |

### Deciding based on results

```
The primary metric: +1.8% [+0.6%; +3.0%]
Guardrails: no significant regressions
SRM: fine
→ ship it

The primary metric: +0.4% [−0.8%; +1.6%]
→ "no effect detected within the MDE", not "the change is useless"
```

---

## 14. Deep Dive 8: Scale and Reliability

### The SDK must never take the application down

| Decision | Why |
|:---------|:----|
| **Default values** on any error | The platform is unavailable → the application works with safe values |
| No network calls on the flag-check path | Latency and fault tolerance |
| Bounded exposure buffers, dropping on overflow | The SDK won't eat the application's memory |
| Timeouts and asynchronous sending | Logging doesn't block requests |
| Gradually rolling out new SDK versions | A bug in the SDK would affect every service |

### Data scale

| Decision | Why |
|:---------|:----|
| Distributing rules via a CDN | Millions of clients |
| Exposures — a compact format, dedup in the stream | Billions per day |
| **Precomputed per-user, per-day aggregates** | Results for 1,000 experiments = joining exposures with aggregates, not with raw events |
| Incremental computation | Each day only the new day is added |
| A batch engine (Spark) for final results | Terabytes (see [batch processing](../../F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md)) |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A network call on every flag check | Latency and a single point of failure | Local evaluation |
| The platform is unavailable when the application starts | The application doesn't work | Default values, a cache |
| One salt for every experiment | Correlated groups | A salt per experiment and layer |
| Reshuffling when shares change | Users see both variants | Only adding buckets |
| Analyzing those assigned rather than exposed | A diluted effect | An exposure log |
| Different metric definitions across teams | Incomparable results | A metrics catalog |
| Peeking | False wins | A fixed horizon or sequential tests |
| SRM | Untrustworthy results | An automatic check |
| Interference between groups | A biased effect | Cluster randomization, switchback |
| A harmful experiment | Harm to users | Guardrails and auto-stop |
| 20 metrics and "significance" | False discoveries | The primary metric up front, corrections |

---

## 16. What Changes at 10x Scale

> 🎤 "10,000 concurrent experiments?"

| Change | Why |
|:-------|:----|
| More layers and automatic interaction detection | Overlapping experiments |
| CUPED and sequential tests on by default | Speed and correctness |
| Automatic recommendations for the MDE and duration | Thousands of teams without statisticians |
| Meta-analysis: checking that the sum of "wins" is confirmed by a holdout | Trust in the platform |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Feature flags in deployment | [Tier 2 · 4G · 06](../06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md) | The basis |
| A/B tests for recommendations, interleaving | [Tier 2 · 4E · 07](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/07_Design%20a%20Recommendation%20System%20%28Netflix%20or%20Amazon%29/README.md) | Methodology |
| Sample size | [Tier 2 · 4E · 06](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.md) | Power |
| Stitching users | [Tier 2 · 4F · 05](../../F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md) | The randomization unit |
| Batch processing | [Tier 2 · 4F · 02](../../F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md) | Computing metrics |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Local flag evaluation** | Rules in the SDK's memory |
| **Deterministic assignment** | hash(salt + id) → a bucket |
| **The randomization unit** | A user, a device, a company, a city |
| **Experiment layers** | Mutual exclusion within, overlap between |
| **A holdout** | A group without new features, for the combined effect |
| **An exposure** | The moment a user actually saw the change |
| **A semantic metrics layer** | Shared definitions |
| **The delta method** | The variance of ratio metrics |
| **Power and MDE** | The ability to detect an effect of a given size |
| **CUPED** | Variance reduction using pre-experiment data |
| **Peeking and sequential tests** | Early checks and their correct version |
| **SRM** | A mismatch in group proportions |
| **Switchback** | Randomizing over time when there's interference |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How does an A/B test differ from a multi-armed bandit?</b></summary>

An A/B test keeps the shares fixed to estimate the effect precisely; a bandit shifts traffic toward the better variant as it goes, minimizing losses but estimating the effect size less well. Bandits are good for short-term optimizations (headlines, artwork — see [recommendations](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/07_Design%20a%20Recommendation%20System%20%28Netflix%20or%20Amazon%29/README.md#10-deep-dive-4-artwork-personalization-and-bandits)); A/B tests for product decisions.
</details>

<details>
<summary><b>How do you experiment on a marketplace (buyers and sellers)?</b></summary>

Changes on one side affect the other (discounts in the test group take inventory from control). People use randomization by market or city, switching over time (switchback: a whole city alternates between test and control), and two-sided designs with bias estimation.
</details>

<details>
<summary><b>How do you experiment with search or recommendation algorithms faster?</b></summary>

Interleaving — the results of two algorithms are mixed into one list for the same user; it's far more sensitive and needs less traffic to weed out candidates, with the final decision confirmed by an A/B test (see [recommendations](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/07_Design%20a%20Recommendation%20System%20%28Netflix%20or%20Amazon%29/README.md#13-deep-dive-7-evaluation-and-ab-tests)).
</details>

<details>
<summary><b>The Bayesian or the frequentist approach?</b></summary>

The Bayesian one gives intuitive answers ("the probability that B is better than A is 94%") and naturally allows looking at results, but requires choosing priors and still suffers from peeking with a bad stopping rule. Platforms often offer frequentist tests with sequential corrections as the main mode.
</details>

<details>
<summary><b>How do you connect experiments to long-term metrics (retention after 3 months)?</b></summary>

You can't wait 3 months every time, so people use surrogate metrics that historically predict the long-term ones (activity in the first week), long-term holdout groups, and periodic checks that the surrogates still work.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| A network flag check on every request | Latency and failures | Local evaluation |
| No default values | A platform failure breaks the application | Values in code |
| One salt for every experiment | Correlated groups | A salt per experiment |
| Reshuffling users when shares change | A mixed experience, distortion | Add buckets |
| Analyzing everyone assigned | A diluted effect | Exposures |
| Metrics "however someone computed them" | Incomparability | A metrics catalog |
| Stopping at the first p < 0.05 | False wins | A fixed horizon or sequential tests |
| Ignoring SRM | Wrong conclusions | An automatic check |
| 20 metrics with no primary one | Random "significance" | The primary metric up front |
| An experiment shorter than a week | Seasonality and novelty | 1–2 full weeks |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Assignment + exposure + metrics + statistics. Flags and experiments live in versioned configuration with auditing; rules are distributed via a CDN and a change stream, server-side SDKs evaluate locally in microseconds, client-side ones get only values; default values on any failure. Assignment is deterministic: hash(the experiment's salt + id) mod 10,000, with no storage, the same everywhere; shares change only by adding buckets; the unit is the user (or a device, a company, a city under interference). Concurrent experiments — layers: mutual exclusion within, independent overlap between; a holdout for the combined effect. An exposure is recorded at the moment the change actually affects the user, the same way in both groups; metrics come from a shared catalog, over events after the exposure, aggregated per randomization unit, with the delta method for ratios. Statistics: n ≈ 16σ²/δ² (5% conversion, δ 0.1 pp → ~760,000 per group), 1–2 full weeks, CUPED cuts variance by (1 − r²), the primary metric up front, and corrections. Pitfalls: peeking (a fixed horizon or sequential tests), SRM (508,000 versus 492,000 → χ² = 256 → the results can't be trusted), novelty, interference (clusters, switchback). Guardrails with auto-stop, review, gradual enablement.

### Self-check

- [ ] I can design local flag evaluation and rule distribution
- [ ] I can explain deterministic assignment and the role of the salt
- [ ] I can change shares without reshuffling users
- [ ] I can choose the randomization unit
- [ ] I can explain layers and overlapping experiments
- [ ] I can explain the difference between assignment and exposure
- [ ] I can compute the sample size and explain the MDE
- [ ] I can explain CUPED
- [ ] I can explain peeking and SRM with an example
- [ ] I can make the SDK safe for the application

### Further reading

- Kohavi, Tang, Xu, *Trustworthy Online Controlled Experiments* (Cambridge University Press, 2020)
- Tang et al., *Overlapping Experiment Infrastructure: More, Better, Faster Experimentation* (Google, KDD 2010)
- Deng et al., *Improving the Sensitivity of Online Controlled Experiments by Utilizing Pre-Experiment Data* (CUPED, WSDM 2013)
- Johari et al., *Always Valid Inference: Continuous Monitoring of A/B Tests* (2017)
- Fabijan et al., *Diagnosing Sample Ratio Mismatch in Online Controlled Experiments* (KDD 2019)
