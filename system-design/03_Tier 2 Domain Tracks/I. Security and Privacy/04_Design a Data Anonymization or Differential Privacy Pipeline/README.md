**English** | [Русский](README.ru.md)

# Tier 2 · 4I · 04. An Anonymization and Differential Privacy Pipeline

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** why removing names doesn't anonymize (quasi-identifiers, linkage and differencing attacks), k-anonymity, l-diversity and their limits, the definition of differential privacy and the meaning of ε, sensitivity and the Laplace mechanism, bounding a user's contribution, partition selection, the privacy budget and composition, the central and local models (randomized response), DP in machine learning (DP-SGD), synthetic data and clean rooms, the platform's architecture and governance
> **Builds on:** [Tier 2 · 4I · 03 Privacy Store](../03_Design%20Privacy-Aware%20User%20Data%20Storage/README.md#13-deep-dive-7-consent-purposes-and-retention) (pseudonymization), [Tier 2 · 4F · 05 Clickstream](../../F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md#13-deep-dive-7-privacy-and-deleting-data), [Tier 2 · 4G · 07 Experimentation](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md#11-deep-dive-5-experiment-statistics) (statistics, variance), [Tier 2 · 4F · 02 Batch](../../F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md), [Tier 2 · 4E · 10 Training](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/10_Design%20an%20LLM%20Fine-Tuning%20and%20Training%20Platform/README.md)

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
3. [Estimates and Example Numbers](#3-estimates-and-example-numbers)
4. [API](#4-api)
5. [Data Model](#5-data-model)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: Why De-Identification Fails](#7-deep-dive-1-why-de-identification-fails)
8. [Deep Dive 2: k-Anonymity and Its Limits](#8-deep-dive-2-k-anonymity-and-its-limits)
9. [Deep Dive 3: Differential Privacy](#9-deep-dive-3-differential-privacy)
10. [Deep Dive 4: Bounding Contributions and Selecting Partitions](#10-deep-dive-4-bounding-contributions-and-selecting-partitions)
11. [Deep Dive 5: The Privacy Budget and Composition](#11-deep-dive-5-the-privacy-budget-and-composition)
12. [Deep Dive 6: The Central and Local Models](#12-deep-dive-6-the-central-and-local-models)
13. [Deep Dive 7: Machine Learning, Synthetic Data, Clean Rooms](#13-deep-dive-7-machine-learning-synthetic-data-clean-rooms)
14. [Deep Dive 8: The Platform's Architecture and Governance](#14-deep-dive-8-the-platforms-architecture-and-governance)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In [the previous problem](../03_Design%20Privacy-Aware%20User%20Data%20Storage/README.md) we protected personal data and erased it. Here the goal is different: to **use** data — publish statistics, give partners and analysts access, train models — in such a way that **nothing can be learned about any specific person** from the result.

The intuitive solution, "let's remove names and emails", doesn't work: people are unique by a combination of ordinary attributes, and even aggregates can give away an individual. The rigorous answer from modern research is **differential privacy (DP)**: a mathematical guarantee that the result barely depends on whether a specific person is in the data. The price is noise in the results and a limited **privacy budget**.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Understanding threats | Re-identification, differencing attacks |
| Classical methods and their limits | k-anonymity |
| A rigorous guarantee | Differential privacy, ε |
| Statistics | Sensitivity, noise, accuracy |
| Accounting for resources | The privacy budget |
| Architecture | A query platform, releases, ML |
| Governance | Choosing ε, reviews, auditing |

> [!TIP]
> A good opening: "I'll distinguish **pseudonymization** (the data is still personal), **anonymization by generalization** (k-anonymity — weak guarantees) and **differential privacy** (a mathematical guarantee against any attack, at the cost of noise and a budget). For public and partner releases — DP."

---

## 1. Problem Statement

> 🎤 "A company wants to: (a) show advertisers audience statistics ("how many users in Warsaw are interested in running"), (b) let internal analysts query sensitive data, (c) publish datasets for researchers, (d) train models on user data. In none of these cases may information about a specific person be revealed. Design the platform."

**Scenarios:**

```
An advertiser: "audience: women 25–34, Warsaw, interest — running" → "≈ 12,400 (± 30)"
An advertiser tries to learn about a specific person by narrowing the filters down to one user → it doesn't work
An analyst: the average order value by region for the week → a result with noise and a confidence interval
Researchers receive a dataset of trips → with no way to find a specific person's trips
A recommendation model is trained so that it can't reveal whether a user was in the training data
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| API and data | 4 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 2 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Who receives the results? | External partners, internal analysts, researchers | Different trust levels → different mechanisms |
| What queries? | Mostly aggregates: counts, sums, averages by group | DP aggregates |
| Interactive or prepared in advance? | Both | A budget for interactive ones |
| The privacy unit? | The user (not the event) | Bounding the user's contribution |
| Accuracy requirements? | Large groups — percent-level error; small ones can be hidden | Thresholds and noise |
| Scale? | ~1B events per day, thousands of queries a day | Distributed execution |
| Regulators? | A justified, documented guarantee is needed | DP with ε accounting |

### Functional requirements

1. A query layer with DP for aggregates (counts, unique users, sums, averages, quantiles).
2. Accounting for the privacy budget per dataset and consumer.
3. Preparing datasets for publication (DP tables, synthetic data, k-anonymization for low risk).
4. Training models with DP.
5. Clean rooms for joint analysis with partners.
6. Auditing queries and releases.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| The guarantee | A formal (ε, δ) for every result | Protection against any attack, including future ones |
| Utility | Accuracy sufficient for decisions | Otherwise the product is useless |
| Manageability | Accounting for and capping the total ε | Composition |
| Transparency | The error is visible to the results' users | Correct interpretation |
| Isolating raw data | Consumers don't see rows | Otherwise the guarantee is meaningless |

---

## 3. Estimates and Example Numbers

⏱️ 4 min

### Noise and accuracy

```
The Laplace mechanism for a count: sensitivity = 1 (one person changes the number by 1)
  the noise scale b = sensitivity / ε

ε = 1:   b = 1, standard deviation = √2 · b ≈ 1.4
  an audience of 10,000 → an error of ~0.014% — unnoticeable
  an audience of 20     → an error of ~7% — noticeable
ε = 0.1: standard deviation ≈ 14
  an audience of 20 → the result is nearly useless → small groups aren't published
```

### The budget

```
If each query spends ε = 0.1, and an analyst runs 100 queries over the same data:
  by simple composition the total is ε = 10 → the guarantee becomes very weak
→ a budget per dataset and consumer, precomputed tables, reusing results
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Noise is unnoticeable on large groups | DP suits aggregates over large audiences well |
| Small groups are destroyed by noise | Thresholds, coarser groups |
| The budget is spent quickly | Accounting, limits, precomputation |
| Sensitivity determines the noise | Bounding the user's contribution |

---

## 4. API

⏱️ 2 min

### An interactive query

```sql
-- a query through the DP layer; the analyst doesn't see rows
SELECT WITH DIFFERENTIAL_PRIVACY
  OPTIONS (epsilon = 0.5, delta = 1e-6, max_groups_contributed = 1, privacy_unit_column = user_id)
  city, COUNT(*) AS users, AVG(order_value, contribution_bounds = (0, 500)) AS avg_order
FROM orders_last_week
GROUP BY city;
→ noisy results + confidence intervals + the ε spent; groups below the threshold are hidden
```

### Audiences for partners

```http
POST /v1/audience-insights { "filters": { "city": "Warsaw", "age": "25-34", "interest": "running" } }
→ { "estimate": 12400, "ci95": [12340, 12460] }    // or "the audience is too small"
```

### The budget

```http
GET /v1/privacy-budget?dataset=orders&consumer=analytics-team   → { "spent": 3.2, "limit": 10, "period": "quarter" }
```

---

## 5. Data Model

⏱️ 2 min

| Data | Where | Why |
|:-----|:------|:----|
| Raw data with a privacy unit (user_id) | An isolated zone, with no direct consumer access | The guarantee only makes sense if rows don't leak |
| **The budget ledger** | Dataset × consumer × period → ε, δ spent | Accounting for composition |
| Published results | A cache of released DP tables | Reuse without spending new budget |
| The query log | Who, what, with which parameters | Auditing |
| Policies | Allowed ε, thresholds, allowed queries per consumer | Governance |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    RAW[("🔒 Raw data<br/>(an isolated zone)")] --> QE["⚙️ The DP query engine:<br/>bounding contributions,<br/>aggregation, noise, thresholds"]
    QE -->|"spend ε"| BUD[("📒 Budget accounting")]
    POL["📜 Policies:<br/>ε, thresholds, allowed queries"] --> QE
    QE --> AN["👩‍💼 Analysts"]
    QE --> PART["🏢 Partners:<br/>audience statistics"]
    RAW --> REL["📦 The release pipeline:<br/>DP tables,<br/>synthetic data"]
    REL --> PUB["🌐 Publications,<br/>researchers"]
    RAW --> ML["🧠 Training with DP-SGD"]
    PDATA[("The partner's data")] --> CR["🧼 A clean room:<br/>joint aggregates"]
    RAW --> CR
    QE & REL & CR --> AUD["📋 Auditing"]
```

🗣️ "Key decisions:
- **raw data is isolated**: consumers never see rows, only the outputs of DP mechanisms;
- **the DP engine** rewrites queries: it bounds each user's contribution, aggregates, adds calibrated noise, and hides groups that are too small;
- **budget accounting** deducts each query's ε and stops a consumer once it's exhausted;
- **the release pipeline** publishes DP tables and synthetic data in advance;
- **model training** uses DP-SGD;
- **clean rooms** enable joint analysis with partners without exchanging raw data."

---

## 7. Deep Dive 1: Why De-Identification Fails

> 🎤 "We removed names, emails and phone numbers. Why isn't that enough?"

### Quasi-identifiers

📘 Latanya Sweeney showed that the combination of **ZIP code, date of birth and sex** uniquely identifies about **87%** of the US population. Such fields are **quasi-identifiers**: harmless individually, together a unique "fingerprint". Linking them with public data (voter lists) restores identities.

### Well-known cases

| Case | What happened |
|:-----|:--------------|
| **AOL (2006)** | "Anonymous" search queries were published; journalists found a specific woman from one ID's queries |
| **The Netflix Prize (2006–2008)** | Narayanan and Shmatikov showed that a few movie ratings with approximate dates identify a person when matched against public IMDb reviews |
| Trip and location data | A few "home — work" points uniquely identify a person |

📘 **High-dimensional behavioral data** (purchases, routes, ratings) is almost always unique: no amount of removing direct identifiers de-identifies it.

### A differencing attack on aggregates

```
Yesterday: the average salary of a 10-person department = 100,000
Today Bob joined the department, 11 people: the average = 104,545
→ Bob's salary = 11 × 104,545 − 10 × 100,000 = 150,000 ❌

Even "aggregates only" reveal individuals if two queries can be compared
```

| Attack | What it reveals |
|:-------|:----------------|
| Linkage with external data | Identity via quasi-identifiers |
| Differencing aggregates | One person's value |
| Narrowing filters down to one person | Their attributes |
| Membership inference against a model | Whether a person was in the training data |

> [!IMPORTANT]
> **Senior+ signal:** give an example of a differencing attack and say that the guarantee must be given **for the mechanism's output**, not for the data. That's exactly what differential privacy does.

---

## 8. Deep Dive 2: k-Anonymity and Its Limits

> 🎤 "What is k-anonymity, and why isn't it enough?"

📘 **k-anonymity**: every record is indistinguishable by its quasi-identifiers from at least **k − 1** others. It's achieved by **generalization** (age 34 → "30–39", ZIP 00-950 → "00-9**") and by **suppressing** outliers.

```
Original:                        After generalization (k = 3):
age  ZIP      diagnosis          age    ZIP      diagnosis
34   00-950   flu                30–39  00-9**   flu
36   00-951   tonsillitis        30–39  00-9**   tonsillitis
31   00-953   flu                30–39  00-9**   flu
52   02-120   diabetes           50–59  02-1**   diabetes
55   02-140   diabetes           50–59  02-1**   diabetes
58   02-160   diabetes           50–59  02-1**   diabetes
```

### The limits

| Problem | Example |
|:--------|:--------|
| **Homogeneity** | Everyone in the second group has "diabetes" — knowing a 55-year-old neighbor lives in 02-1**, we learn the diagnosis even though the record is indistinguishable |
| **Background knowledge** | The attacker knows the person didn't have flu → "tonsillitis" remains in the first group |
| **The curse of dimensionality** | With dozens of attributes, k-anonymity requires generalizing everything into uselessness |
| **No composition** | Two k-anonymous releases of the same data can together reveal people |

| Improvements | The idea |
|:-------------|:---------|
| l-diversity | Each group has at least l different values of the sensitive attribute |
| t-closeness | The sensitive attribute's distribution in a group is close to the overall one |

📘 The conclusion: k-anonymity is a tool **for low-risk cases** (internal releases with contracts and controls), not for public publication. Those need a guarantee that doesn't depend on what the attacker knows.

---

## 9. Deep Dive 3: Differential Privacy

> 🎤 "What is differential privacy in simple terms?"

### The definition

📘 A mechanism M (e.g. a query with noise) is **ε-differentially private** if, for any two datasets D and D′ differing in one person, and any result S:

```
P[M(D) ∈ S] ≤ e^ε · P[M(D′) ∈ S]
```

In simple terms: **the result is almost equally likely whether or not a specific person is in the data**. So nothing can be confidently learned about that particular person from the result — whatever the attacker knew beforehand.

| ε | e^ε | Meaning |
|:--|:----|:--------|
| 0.1 | ≈ 1.1 | A very strong guarantee, lots of noise |
| 1 | ≈ 2.7 | A strong guarantee, moderate noise |
| 10 | ≈ 22,000 | A weak guarantee |

📘 **(ε, δ)-DP** allows a small probability δ (e.g. 10⁻⁶) that the guarantee is violated — this makes it possible to use Gaussian noise and more accurate mechanisms.

### Sensitivity and the Laplace mechanism

```
Sensitivity Δ — how much one person can change a query's result
  COUNT(DISTINCT user_id)              → Δ = 1
  SUM(order_value), with contributions ≤ 500   → Δ = 500

The Laplace mechanism: the result + Laplace(0, Δ / ε) noise

Example: a user count, ε = 1, Δ = 1 → noise with a standard deviation of ≈ 1.4
```

### Why this protects against a differencing attack

📘 The answers for "a 10-person department" and "an 11-person department" both contain noise calibrated to hide one person's contribution. The difference between the two noisy answers yields Bob's salary plus noise **larger** than its possible range — the value can't be recovered.

### Properties

| Property | Meaning |
|:---------|:--------|
| **Post-processing** | Any processing of a DP result (rounding, charts) doesn't weaken the guarantee |
| **Composition** | Several DP results together are also DP, but the ε values add up (the following sections) |
| Independent of the attacker's knowledge | The guarantee holds for any external information |

---

## 10. Deep Dive 4: Bounding Contributions and Selecting Partitions

> 🎤 "One user created 10,000 orders. How does that affect the noise?"

### The privacy unit

📘 The guarantee is given **for a privacy unit** — usually the user, not an individual event. If a user can move a sum by 10,000 orders × 500 = 5,000,000, the noise required to protect them would be enormous. So each user's contribution is **bounded**:

| Technique | How | The cost |
|:----------|:----|:---------|
| **Bounding rows per user** | At most k of a user's events in a query (sampling) | Bias for active users |
| **Bounding values** (clamping) | An order amount is clamped to [0, 500] | Bias for large values |
| **Bounding the number of groups per user** | A user contributes to at most m groups (cities, categories) | Bias |

📘 It's a **bias versus variance** trade-off: tight bounds mean less noise but more bias; loose ones — the opposite. The bounds are chosen from the data's distribution (e.g. the 99th percentile), but the bounds themselves mustn't be computed from raw data without protection — otherwise that leaks.

### Selecting partitions

```
A query: GROUP BY interest
If the result contains a group "rare disease X" — the mere fact that it appears says
that at least one person with that interest is in the data ❌

The solution: show a group only if its noisy size exceeds a threshold
(DP partition selection), otherwise hide it
```

---

## 11. Deep Dive 5: The Privacy Budget and Composition

> 🎤 "An analyst can run a thousand queries. What's left of the guarantee then?"

### Composition

| Kind | Rule |
|:-----|:-----|
| **Sequential** | k queries over the same data, each with ε → up to k·ε in total |
| **Parallel** | Queries over **disjoint** subsets (different days, different users) → the maximum of the ε values, not the sum |
| Advanced accounting methods (Rényi DP, zCDP) | A more accurate (smaller) estimate of the total loss across many queries |

### Budget accounting

| Decision | Why |
|:---------|:----|
| **A budget ledger** per dataset × consumer × period | The total guarantee is known |
| A limit (e.g. ε = 10 per quarter per team) | The guarantee doesn't dissolve |
| Exhausted — new queries are refused; previously released results remain available | Post-processing is free |
| **A result cache** | A repeated query returns the same noisy answer without spending budget (and without allowing the noise to be averaged out) |
| New data (the next week) | Parallel composition: a new period gets a new budget if users and events don't overlap; otherwise per-user accounting is needed |

### Precomputation versus interactivity

📘 Arbitrary interactive queries eat the budget quickly. It's often better to **release a set of DP tables in advance** (like a census) once, with a fixed budget — after that, any analysis on top of them is free (post-processing).

> [!WARNING]
> Repeating the same query with fresh noise lets an attacker average out the noise and recover the exact value. So identical queries must get **a cached** answer, and the budget must be accounted across all queries, not per query.

---

## 12. Deep Dive 6: The Central and Local Models

> 🎤 "What if users don't trust the company even with their raw data?"

| Model | Who adds the noise | Trust | Accuracy |
|:------|:-------------------|:------|:---------|
| **Central** | The company (a trusted curator), to the result | The company holds the raw data | High |
| **Local** | Each device, before sending | The company needn't be trusted | Low; huge populations are needed |
| The shuffle model | The device + an anonymous shuffler | In between | In between |

### Randomized response

```
The question: "Did you do X?"
The device flips a coin:
  heads → it answers truthfully
  tails → it flips again and answers "yes" on heads, "no" on tails

P(yes) = 0.5 · π + 0.25, where π is the true share of "yes"
Observed 35% "yes" → π = (0.35 − 0.25) / 0.5 = 20%

Each individual "yes" may be random → nothing can be confidently claimed about anyone
For this scheme ε = ln 3 ≈ 1.1
```

### Examples in industry

| Example | Model |
|:--------|:------|
| Google RAPPOR (browser statistics), Apple (popular emoji, words) | Local |
| **The 2020 US Census** | Central DP for published tables |
| Google's COVID-19 mobility reports | Central DP |
| Ad platforms' audience statistics | Central, with thresholds |

---

## 13. Deep Dive 7: Machine Learning, Synthetic Data, Clean Rooms

### DP in model training

📘 Models **memorize** training examples: from a model's answers it's sometimes possible to determine whether a person was in the data (membership inference), or even to extract fragments of the data. **DP-SGD** (Abadi et al., 2016) makes training differentially private:

```
At each step:
  1. Compute the gradient separately for each example
  2. Clip each gradient's norm → the sensitivity is bounded
  3. Sum them and add Gaussian noise
  4. Account for the budget spent across all steps (the moments accountant / Rényi DP)
```

| Trade-off | Explanation |
|:----------|:------------|
| Lower model accuracy | Noise and gradient clipping |
| Large datasets are needed | The noise averages out better |
| The privacy unit | A user (all of their examples) — harder than a single example |
| Federated learning + secure aggregation + DP | Data never leaves the devices |

### Synthetic data

| Approach | Characteristics |
|:---------|:----------------|
| A generative model trained with DP | Synthetic records inherit the guarantee |
| Plain "synthetic" data without DP | The model can reproduce real records — a false sense of safety |
| Utility | Distributions and simple relationships are preserved; rare cases are lost |

### Clean rooms

📘 A company and an advertiser want to learn "how many of the advertiser's customers saw the ad and bought", without exchanging customer lists. **A clean room**: both sides' data is joined in a protected environment, only aggregates with thresholds and/or DP leave it, queries are checked, and no one can access the raw rows.

---

## 14. Deep Dive 8: The Platform's Architecture and Governance

### Architecture

| Decision | Why |
|:---------|:----|
| **Raw data in an isolated zone** | The guarantee is meaningless if rows are accessible |
| The DP engine as **query rewriting** (like the DP SQL extensions in BigQuery, Google's DP libraries, PipelineDP) | Analysts write familiar SQL |
| Distributed execution (Spark / Beam) | Billions of events |
| **A secure noise implementation** | Naive Laplace noise on floating-point numbers is vulnerable (attacks on the low-order bits) — use vetted libraries |
| A budget ledger and a result cache | Composition and preventing noise averaging |

### Governance

| Question | Solution |
|:---------|:---------|
| **Which ε to choose** | A company policy by release type (e.g. public — smaller, internal — larger), with a documented justification |
| Who approves releases | A privacy board for public and partner data |
| Auditing | Every query and release, with parameters |
| Transparency | Confidence intervals next to results — users understand the error |
| Testing | Verifying DP implementations (bugs are subtle and dangerous) |

### How to present results

```
"Audience: 12,400 ± 60 (95%)" — the user understands it's an estimate
Small groups: "too few users to display"
```

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Only names were removed | Re-identification via quasi-identifiers | DP, not just de-identification |
| Publishing behavioral data | Unique "fingerprints" | DP aggregates or DP synthetic data |
| A differencing attack | One person's value | Noise calibrated to sensitivity |
| Narrowing filters to one person | Revealing attributes | Thresholds, DP |
| k-anonymity for a public release | Homogeneity, background knowledge | DP |
| An unbounded user contribution | Enormous noise or a broken guarantee | Bounding rows, values, groups |
| A rare group appears | Leaking the fact | Partition selection with a threshold |
| Thousands of queries | The guarantee dissolves | A budget, limits, precomputation |
| Repeating a query with fresh noise | Averaging out the noise | A result cache |
| The model memorized the data | Membership inference | DP-SGD |
| A naive noise implementation | A leak via floating point | Vetted libraries |
| Small groups | Noise destroys utility | Coarser groups, hiding them |

---

## 16. What Changes at 10x Scale

> 🎤 "10× more consumers and queries?"

| Change | Why |
|:-------|:----|
| More precomputed DP tables instead of interactive queries | The budget |
| Advanced budget accounting (Rényi DP) | Less loss from composition |
| Shuffling and local DP for data from devices | Less trust in the center |
| Automatically choosing contribution bounds with DP | Scale without manual tuning |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Pseudonymization | [Tier 2 · 4I · 03](../03_Design%20Privacy-Aware%20User%20Data%20Storage/README.md) | The difference from anonymization |
| Privacy in analytics | [Tier 2 · 4F · 05](../../F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md) | Thresholds for small groups |
| Statistics, variance | [Tier 2 · 4G · 07](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md) | The accuracy of results |
| Batch processing | [Tier 2 · 4F · 02](../../F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md) | Executing DP queries |
| Model training | [Tier 2 · 4E · 10](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/10_Design%20an%20LLM%20Fine-Tuning%20and%20Training%20Platform/README.md) | DP-SGD |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **A quasi-identifier** | Ordinary attributes that are unique together |
| **Linkage and differencing attacks** | Recovering an identity or a value |
| **k-anonymity, l-diversity, t-closeness** | Classical generalization methods |
| **Differential privacy, ε, δ** | A guarantee: the result barely depends on one person |
| **Sensitivity** | How much one person changes the result |
| **The Laplace / Gaussian mechanism** | Calibrated noise |
| **The privacy unit** | Whom we protect (the user) |
| **Bounding contributions** | Bounding rows, values, groups |
| **Partition selection** | Hiding groups below a threshold |
| **The privacy budget, composition** | The total loss across many queries |
| **Post-processing** | Processing a DP result is free |
| **Central and local DP** | Noise added by the curator or on the device |
| **Randomized response** | The classic local DP mechanism |
| **DP-SGD** | Training models with DP |
| **A clean room** | Joint analysis without exchanging raw data |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Why isn't simply hiding groups smaller than 100 people enough?</b></summary>

Thresholds protect against directly viewing small groups, but not against differencing attacks: a group of 1,000 and a group of 1,001 (the same filters plus one condition) are both above the threshold, and their difference reveals one person. DP protects against that too.
</details>

<details>
<summary><b>How does DP work for unique users (COUNT DISTINCT)?</b></summary>

The sensitivity is 1 (if a user contributes to one group) or m (if to m groups). For large volumes, approximate sketches with DP are used. It's important to bound the number of groups per user.
</details>

<details>
<summary><b>Can DP be applied to A/B test results?</b></summary>

Yes: means and shares per experiment group with DP noise; for large experiments the noise is small compared with the statistical error. This is useful when results are published or shared with partners.
</details>

<details>
<summary><b>What if a large ε is needed for utility?</b></summary>

That's a sign the query is too fine-grained (small groups, many dimensions). Options: coarsen the groups, extend the period, precompute fewer but more important tables, use advanced accounting. Publishing with a large ε is possible, but the guarantee must be documented honestly.
</details>

<details>
<summary><b>How do you protect language models trained on user data?</b></summary>

DP-SGD (expensive for large models), removing personal data from training sets, dedup (repeated examples are memorized more strongly), filtering the model's outputs, and testing for extraction of training data.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| "We removed names — the data is anonymous" | Re-identification | DP or rigorous methods |
| Treating aggregates as safe | Differencing attacks | DP noise |
| k-anonymity for public data | Homogeneity, background knowledge | DP |
| Noise without bounding contributions | Wrong calibration or enormous noise | Bounding rows and values |
| Showing every group | Leaking the fact that it exists | Partition selection |
| Counting each query's ε separately | The guarantee dissolves | A budget ledger |
| Fresh noise for a repeated query | Averaging out the noise | A result cache |
| Your own naive noise implementation | Vulnerabilities | Vetted libraries |
| Synthetic data without DP "because it's synthetic" | Reproducing real records | Generation with DP |
| Results without an error estimate | Wrong conclusions | Confidence intervals |
| ε without a justification | Can't be explained to a regulator | A policy and documentation |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Removing direct identifiers doesn't anonymize: ZIP + date of birth + sex are unique for ~87% of the US population, behavioral data is a "fingerprint" (AOL, the Netflix Prize), and aggregates leak via differencing attacks. k-anonymity (generalization and suppression) is vulnerable to homogeneity and background knowledge and doesn't compose across releases — only for low risk. Differential privacy: the result is almost equally likely with and without a person (e^ε); Laplace noise with scale Δ/ε (a count, ε = 1 → σ ≈ 1.4: unnoticeable for 10,000, 7% for 20); post-processing is free. The privacy unit is the user; contributions are bounded by rows, values (clamping) and groups; groups are shown only above a noisy threshold. The budget: sequential composition adds up ε, parallel doesn't; a budget ledger per dataset × consumer × period, an answer cache against noise averaging, precomputed DP tables instead of arbitrary queries. The central model is more accurate, the local one (randomized response, ε = ln 3) requires no trust. ML — DP-SGD (gradient clipping + Gaussian noise), synthetic data only with DP, clean rooms for partners. The platform: raw data is isolated, DP rewriting of SQL, vetted noise libraries, a policy for choosing ε, a release board, confidence intervals in results.

### Self-check

- [ ] I can explain quasi-identifiers and give examples of re-identification
- [ ] I can demonstrate a differencing attack on aggregates
- [ ] I can explain k-anonymity and its limits
- [ ] I can explain the definition of DP and the meaning of ε
- [ ] I can compute the Laplace mechanism's noise and estimate accuracy
- [ ] I can explain bounding contributions and partition selection
- [ ] I can explain composition and design budget accounting
- [ ] I can compare the central and local models and compute randomized response
- [ ] I can describe DP-SGD and clean rooms
- [ ] I can design the platform and its governance processes

### Further reading

- Dwork, Roth, *The Algorithmic Foundations of Differential Privacy* (2014)
- Sweeney, *k-Anonymity: A Model for Protecting Privacy* (2002); Sweeney, *Simple Demographics Often Identify People Uniquely* (2000)
- Narayanan, Shmatikov, *Robust De-anonymization of Large Sparse Datasets* (2008)
- Abadi et al., *Deep Learning with Differential Privacy* (CCS 2016)
- Erlingsson et al., *RAPPOR* (CCS 2014); US Census Bureau materials on DP in the 2020 census
- Libraries: Google Differential Privacy, OpenDP, PipelineDP
