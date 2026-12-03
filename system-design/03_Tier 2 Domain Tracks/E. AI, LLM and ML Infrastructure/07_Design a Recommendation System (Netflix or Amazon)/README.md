**English** | [Русский](README.ru.md)

# Tier 2 · 4E · 07. A Recommender System (Netflix / Amazon)

> **Level:** Hard · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** how catalog size determines the architecture, collaborative filtering (item-to-item, matrix factorization, two-tower), candidate generation and ranking, optimizing a page of rows, artwork personalization and contextual bandits, the offline / nearline / online split, cold start, offline metrics and A/B tests (including interleaving), feedback loops and business constraints
> **Builds on:** [Tier 2 · 4B · 01 TikTok Feed](../../B.%20Consumer-Scale%20Social%20and%20Media/01_Design%20a%20TikTok-Style%20Video%20Feed/README.md) (the funnel, two-tower, exploration), [Tier 2 · 4E · 05 Vector DB](../05_Design%20a%20Vector%20Database%20or%20Embedding%20Store/README.md), [Tier 1 · 09 YouTube](../../../02_Tier%201%20Core%20Classic/09_Design%20YouTube%20or%20Netflix/README.md#12-deep-dive-6-metadata-search-and-recommendations), [Tier 2 · 4E · 06 Eval](../06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.md#8-deep-dive-2-datasets) (statistics), [02-caching](../../../01_Fundamentals/02_Caching/README.md)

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
7. [Deep Dive 1: Collaborative Filtering](#7-deep-dive-1-collaborative-filtering)
8. [Deep Dive 2: Candidates and Ranking](#8-deep-dive-2-candidates-and-ranking)
9. [Deep Dive 3: Optimizing a Page of Rows](#9-deep-dive-3-optimizing-a-page-of-rows)
10. [Deep Dive 4: Artwork Personalization and Bandits](#10-deep-dive-4-artwork-personalization-and-bandits)
11. [Deep Dive 5: Offline, Nearline and Online](#11-deep-dive-5-offline-nearline-and-online)
12. [Deep Dive 6: Cold Start and Catalog Availability](#12-deep-dive-6-cold-start-and-catalog-availability)
13. [Deep Dive 7: Evaluation and A/B Tests](#13-deep-dive-7-evaluation-and-ab-tests)
14. [Deep Dive 8: Feedback Loops, Business Rules and Serving](#14-deep-dive-8-feedback-loops-business-rules-and-serving)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In [the TikTok video feed](../../B.%20Consumer-Scale%20Social%20and%20Media/01_Design%20a%20TikTok-Style%20Video%20Feed/README.md) we covered a recommendation funnel for an infinite feed of short videos. This is a different world: **a catalog** of movies or products, **a home page made of rows**, recommendations across different surfaces (home, "similar", the cart, emails), and decisions a person makes over minutes rather than within a swipe. What's new here: how **catalog size** changes the architecture, **optimizing the whole page**, **presentation** (artwork), the **offline / nearline / online** split, and **experimentation methodology**.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Classic recommendation algorithms | Item-to-item, matrix factorization |
| Architecture fitted to scale | A 20,000-title catalog versus 500 million items |
| Optimizing a page's structure | Choosing and ordering rows, diversity |
| Exploration and exploitation | Bandits for artwork |
| Computations of different freshness | Offline, nearline, online |
| Experiments | A/B, interleaving, guardrail metrics |
| Business reality | Licensing, stock, margin |

> [!TIP]
> Start with the question: "**How many items are in the catalog?**" For Netflix (tens of thousands of titles), you can score the whole catalog for every user in advance; for Amazon (hundreds of millions of products) — only via candidate generation. Half the architecture depends on the answer.

---

## 1. Problem Statement

> 🎤 "Design a recommender system for a streaming service like Netflix: a personalized home page of rows, 'because you watched X', similar titles on a title's page. Separately, we'll discuss what changes for a store like Amazon."

**What the user sees:**

```
The home page:
  "Continue Watching"              ← the series Anna is watching
  "Top 10 in Poland Today"
  "Because You Watched 'Dark'"
  "Scandinavian Crime Dramas"
  "New Releases"
On a title's page: "More Like This"
Each title has artwork chosen to suit Anna's taste
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| API and data | 4 min |
| High-level design | 6 min |
| Deep dives | 25 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Users? | ~200M accounts, ~100M daily active (profiles within accounts) | Personalization at the profile level |
| The catalog? | ~20,000 titles, with availability varying by country | The whole catalog can be scored; a licensing filter |
| Load? | ~300M home page loads per day, a peak of ~15,000/s | Precomputation and caching |
| Latency? | The home page < 200 ms | Online — only lightweight ranking |
| Freshness? | "Continue Watching" — immediately; the rest — minutes to hours | Online + nearline + offline |
| Signals? | Plays, completion rate, thumbs up/down, searches, adding to My List | Implicit and explicit signals |
| Devices? | TVs, phones, browsers — different layouts | The page depends on the device |
| The goal? | Subscriber retention, viewing time, satisfaction | Metrics for A/B tests |

### Functional requirements

1. A personalized home page of rows for a profile and device.
2. "More Like This" on a title's page.
3. Personalized artwork.
4. Respecting availability by country and parental controls.
5. Cold start for new users and new titles.
6. Experimenting with algorithms.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Home page latency | p99 < 200 ms | The first impression |
| Availability | High; on failure — a non-personalized page | An empty home page is unacceptable |
| Freshness | Seconds for "continue", minutes for reacting to plays | User expectations |
| Scale | Hundreds of millions of profiles | Offline computation on clusters |
| Measurability | Every change goes through an A/B test | The impact on retention |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Home page loads:     300M per day → ~3,500/s on average, a peak of ~15,000/s
Events:              100M active × ~10 events = ~1B per day
Profile embeddings:  200M × 128 × 4 B ≈ 100 GB
The catalog:         20,000 titles — their embeddings fit in any server's memory

Scoring the whole catalog offline:
                     200M profiles × 20,000 titles = 4 trillion pairs
                     a dot product of 128-dimensional vectors is cheap:
                     ~1 PFLOP → hours on a GPU cluster overnight
                     the heavy ranker — only on each profile's top ~500 candidates

For comparison, Amazon: 500M products → scoring everything is impossible → candidate generation (ANN)
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| A small catalog | Candidates can be precomputed offline for every profile |
| 15,000 pages/s | Online — lightweight assembly from precomputed data, a cache |
| A billion events per day | Stream processing for nearline updates |
| A huge catalog (Amazon) | Item-to-item and ANN instead of brute force |

---

## 4. API

⏱️ 2 min

```http
GET /v1/home?profile_id=p_42&device=tv&country=PL
→ { "rows": [
     { "row_id": "continue_watching", "title": "Continue Watching", "items": [{ "id": "t_77", "artwork": "a_3", "progress": 0.42 }] },
     { "row_id": "byw:t_19", "title": "Because You Watched 'Dark'", "items": [...] },
     … ],
    "request_id": "r_9", "experiment_cells": ["home-ranker:B"] }

GET /v1/titles/{id}/similar?profile_id=p_42
POST /v1/events   [{ type: "impression" | "play" | "progress" | "thumbs", title_id, row_id, position, request_id }]
```

📘 `request_id`, `row_id` and `position` in impression events are needed for training (what was shown and where) and for correcting **position bias**: top-left positions get more clicks simply because they're seen first.

---

## 5. Data Model

⏱️ 3 min

| Data | Store | Why |
|:-----|:------|:----|
| The interaction log (impressions, plays, ratings) | Kafka → a data lake | Training, analytics |
| Viewing state ("continue", progress) | A low-latency KV store | Online, right after the event |
| Profile features and embeddings | A feature store (online + offline) | Ranking |
| Title metadata and embeddings | An in-memory cache in services | A small catalog |
| **Precomputed candidates and rows** per profile | A KV cache (at Netflix — EVCache, built on memcached) | Fast home page assembly |
| Similarity tables (item → items) | KV | "More Like This", "Because You Watched" |
| Availability by country, restrictions | The catalog service | A filter |
| Experiment assignments | The experimentation service | A/B |

---

## 6. High-Level Design

⏱️ 6 min

```mermaid
flowchart TB
    subgraph Offline["Offline (hours)"]
        LAKE[("🗃️ The data lake")] --> TRAIN["🏋️ Training models<br/>MF / two-tower, the ranker"]
        TRAIN --> BATCH["⚙️ Batch computation:<br/>candidates per profile,<br/>similarity tables"]
        BATCH --> KV[("⚡ A KV cache<br/>precomputed data")]
    end

    subgraph Nearline["Nearline (minutes)"]
        EV[["📨 Events"]] --> STR["⚡ Stream processing"]
        STR --> KV
        STR --> FS[("📦 Feature store")]
    end

    subgraph Online["Online (milliseconds)"]
        U["📺 A device"] --> API["🚪 The home page API"]
        API --> PAGE["🧩 Page assembly:<br/>rows, ranking,<br/>diversity, rules"]
        PAGE --> KV
        PAGE --> FS
        PAGE --> STATE[("▶️ Viewing state")]
        PAGE --> ART["🖼️ Choosing artwork"]
        PAGE --> EXP["🧪 Experiments"]
    end
    U -->|"events"| EV
    EV --> LAKE
```

🗣️ "Three tiers of freshness, as Netflix described:
- **offline**: training models and batch-computing candidates for every profile and similarity tables — daily or more often;
- **nearline**: the event stream updates features and some rows within minutes ('Because You Watched' after a new play);
- **online**: on a home page request — assembling the page from precomputed data, taking into account context (device, time of day), viewing state, rules and experiments; choosing artwork."

---

## 7. Deep Dive 1: Collaborative Filtering

> 🎤 "What are the recommendations based on?"

### Item-to-item (Amazon's approach)

📘 In 2003, Amazon described **item-to-item collaborative filtering**: "customers who bought X also bought Y". Instead of searching for similar **users** (there are hundreds of millions, and they change), it searches for similar **items** — by the overlap of their sets of buyers.

```
Item A was bought by:  {Anna, Boris, Vika, Gleb}
Item B was bought by:  {Anna, Boris, Vika, Denis}
Item C was bought by:  {Anna, Eva}

Similarity A–B = 3 shared / √(4 × 4) = 0.75     (cosine over buyer vectors)
Similarity A–C = 1 shared / √(4 × 2) ≈ 0.35

→ on A's page, show B above C
```

| Pros | Cons |
|:-----|:-----|
| The similarity table is computed offline; online it's just a read | Ignores context and features |
| Stable: item similarity changes more slowly than users' tastes | New items without history are connected to nothing |
| Explainable: "because you bought X" | Popular items are "similar" to everything — normalization is needed |

### Matrix factorization

📘 The **Netflix Prize** (2006–2009) popularized **matrix factorization**: a huge sparse "user × title" matrix is decomposed into the product of two small ones — a user vector and a title vector (e.g. 64–128 numbers each). Predicted interest = their dot product. The vectors are learned from known interactions.

### Two-tower as a generalization

📘 Two-tower (as in [the feed](../../B.%20Consumer-Scale%20Social%20and%20Media/01_Design%20a%20TikTok-Style%20Video%20Feed/README.md#8-deep-dive-2-candidate-generation)) is the same "interest = a dot product of vectors" idea, but the vectors are built by neural networks **from features** (history, metadata, context), so it works even for new titles with no interaction history.

### Explicit and implicit signals

| Signal | Characteristic |
|:-------|:---------------|
| Ratings (stars, likes) | Sparse, biased; in 2017 Netflix replaced stars with thumbs up / down |
| **Implicit**: plays, completion rate, rewatching, adding to My List | Plentiful but noisy (started and abandoned — interested or not?) |

---

## 8. Deep Dive 2: Candidates and Ranking

> 🎤 "How do you pick 40 titles out of 20,000 for the home page?"

### Candidate sources

| Source | What it provides |
|:-------|:-----------------|
| Nearest by embeddings (MF / two-tower) | The profile's general taste |
| Item-to-item from recent plays | "Because You Watched" |
| Trending in the country | What's popular now |
| New releases and originals | Fresh content |
| "Continue Watching" | What was started (online) |
| My List | Explicit intent |

### Ranking

| Decision | Why |
|:---------|:----|
| The model predicts the probability of **starting to watch** and **watching at length** | A click on artwork without watching is a bad signal; the goal is satisfaction |
| Features: the profile's history, metadata, context (device, time of day, day of week), popularity | Movies on the TV in the evening, short episodes on the phone in the morning |
| Offline: a heavy model on each profile's top 500 candidates | Recomputed nightly |
| Online: a lightweight adjustment for context | Fitting within milliseconds |

📘 For Amazon's catalog (hundreds of millions of products), the difference is in the first step: candidates come from an ANN index over embeddings (see [the vector DB](../05_Design%20a%20Vector%20Database%20or%20Embedding%20Store/README.md)) and item-to-item tables, not from brute force.

---

## 9. Deep Dive 3: Optimizing a Page of Rows

> 🎤 "The Netflix home page isn't a list but a grid of rows. How do you build it?"

📘 The page is **two-dimensional**: rows (themes) from top to bottom and titles from left to right within a row. Three problems must be solved at once: **which rows** to show, **in what order**, and **which titles** go in each row.

### Building it step by step

```
1. Generate row candidates:
   "Continue Watching", "Top 10 in the Country", "Because You Watched X" (for several X),
   genre rows ("Scandinavian Crime Dramas"), "New Releases", "My List"…
2. For each row — ranked titles
3. Greedily build the page from top to bottom:
   at each step, choose the row with the highest value given the rows already chosen:
     value = the row's relevance − a penalty for repeated titles − a penalty for similar themes
4. Remove or demote titles already shown higher up
5. Account for the device: fewer rows on a TV, more on a phone
```

| Principle | Why |
|:----------|:----|
| **Diversity** of rows | A page of five nearly identical "crime drama" rows is useless |
| Dedup across rows | One title in three rows wastes space |
| Fixed rows in certain positions | "Continue Watching" is almost always near the top |
| **Position bias** | Users look mostly at the top-left corner — training on clicks must account for where a title was shown |

> [!IMPORTANT]
> **Senior+ signal:** notice that the best page is **not just the best titles in order**. A row's value depends on what's already been shown (diversity, dedup), so the page is built as a whole-page optimization problem, not by sorting.

---

## 10. Deep Dive 4: Artwork Personalization and Bandits

> 🎤 "Netflix shows different people different artwork for the same movie. Why, and how?"

📘 A user decides whether to watch within seconds, based on the artwork. Netflix described personalizing artwork: a romance fan is shown a frame with the leading couple, a comedy fan — a frame with a funny scene from the same movie.

### A contextual bandit

```
A title has 5 artwork variants
For each impression: choose a variant based on the profile's context (genre preferences, history)
The reward: did the user start watching (and finish)

Exploitation: show more often the variant with the best expected reward for this kind of profile
Exploration: sometimes show other variants, to learn their value
```

| Decision | Why |
|:---------|:----|
| **A contextual bandit**, not a classic A/B test | The best variant depends on the user; a bandit learns faster and "loses" less on worse variants |
| Logging the probability of choosing a variant | Allows evaluating new selection policies offline from old data |
| The reward is viewing quality, not a click | Otherwise the system learns "clickbait" artwork |
| The same artwork within a session | Don't confuse the user |

---

## 11. Deep Dive 5: Offline, Nearline and Online

> 🎤 "What do you compute in advance, and what at request time?"

| Tier | What it does | Freshness | Cost |
|:-----|:-------------|:----------|:-----|
| **Offline** | Training models; candidates and preliminary rows for every profile; similarity tables | Hours to a day | Cheap per unit (batch) |
| **Nearline** | Reacting to events: a new play → recompute "Because You Watched", update features | Seconds to minutes | Moderate |
| **Online** | "Continue Watching"; context (device, time); final page assembly; artwork; experiments | Milliseconds | Expensive per request, time-bounded |

### Degradation

```mermaid
flowchart LR
    R["A home page request"] --> P{"Did personalized<br/>assembly finish in time?"}
    P -->|"yes"| H["A personalized page"]
    P -->|"no"| C{"Are there precomputed<br/>rows for the profile?"}
    C -->|"yes"| H2["A page from the profile's cache"]
    C -->|"no"| G["A non-personalized page:<br/>popular in the country"]
```

| Decision | Why |
|:---------|:----|
| Timeouts on online calls | A slow service doesn't delay the home page |
| Degradation tiers | The user always sees a page, even when personalization fails |
| Caching the home page briefly | Reopening the app — without recomputation |

---

## 12. Deep Dive 6: Cold Start and Catalog Availability

### A new user

| Step | How |
|:-----|:----|
| Onboarding | Picking a few liked titles at sign-up |
| Context | Country, language, device |
| Popular and diverse | The first page spans different genres, to learn the taste quickly |
| Fast adaptation | The first plays immediately (nearline) change the rows |

### A new title

| Step | How |
|:-----|:----|
| **Content features** | Genre, cast, director, embeddings of the synopsis and trailer → two-tower produces a vector without history |
| Editorial promotion | New releases and originals — a separate row |
| Exploration | The title is shown to part of a suitable audience, and signals accumulate quickly |

### Availability

| Rule | Solution |
|:-----|:---------|
| Licenses vary by country and date | An availability filter for the profile's country — both offline and online (a license may expire between recomputations) |
| Parental controls and kids' profiles | A filter by age rating |
| Availability windows | A title leaving in a week can be promoted ("leaving soon") |

---

## 13. Deep Dive 7: Evaluation and A/B Tests

> 🎤 "The new model is better on offline metrics. Do you ship it?"

### Offline metrics

| Metric | What it measures |
|:-------|:-----------------|
| Recall@k | Whether what the user watched made it into the top k recommendations |
| NDCG | Accounts for position: a hit near the top is worth more |
| Calibration | Whether predicted probabilities match observed ones |

📘 Offline metrics are computed on historical data collected by the **old** system: a user could only watch what they were shown. So the correlation between offline improvements and real business metrics is imperfect — the final decision is made by an A/B test.

### An A/B test

| Aspect | Solution |
|:-------|:---------|
| **The unit of randomization** | The account (or profile), not the request — otherwise one user sees both versions |
| **The primary metric** | Subscriber retention, viewing hours |
| **Guardrail metrics** | Latency, errors, complaints, churn |
| Size and duration | Retention is a slow metric: weeks and millions of users (sized by statistics, as in [LLM evaluations](../06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.md#8-deep-dive-2-datasets)) |
| **The novelty effect** | A new page is interesting for the first few days — look at the stable effect |
| Interference | If a shared resource is limited (e.g. promo slots) — account for it in the analysis |

### Interleaving

📘 To compare two rankers quickly, their results are **interleaved into one list** for the same user (taking items alternately from both), and you see whose items get chosen more often. Netflix described interleaving as a far more sensitive method: the difference shows up with fewer users than a classic A/B test needs. It's used to weed out weak candidates, and the best ones are then validated with a full A/B test on business metrics.

---

## 14. Deep Dive 8: Feedback Loops, Business Rules and Serving

### Feedback loops

| Problem | Solution |
|:--------|:---------|
| **Popularity bias**: we show what's popular → it gets watched → it becomes even more popular | Exploration, popularity normalization, rows for niche content |
| A narrow taste (a "bubble") | Diversity at the page level |
| Training on what was shown | Logging impressions and positions, correcting position bias, a small share of random impressions |

### Business rules

| Service | Rules |
|:--------|:------|
| Streaming | Licensing windows, promoting originals, parental controls |
| A store (Amazon) | Stock (don't recommend what's out of stock), margin, shipping to the region, complementary items in the cart ("frequently bought together"), repeat purchases of consumables |

📘 Business rules are applied **at the re-ranking stage**, not inside the model: they're easier to change and explain there.

### Serving

| Decision | Why |
|:---------|:----|
| Precomputed data in a distributed KV cache | Reads within milliseconds |
| The online ranker is a stateless service | Horizontal scaling |
| Regional deployments | Latency, catalog availability by country |
| Real-time quality metrics | The share of plays started from the home page, time to start watching |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Personalization is unavailable | An empty home page | Degradation tiers down to popular titles |
| The offline recomputation failed | Stale rows | The previous version in the cache, nearline updates |
| "Continue Watching" didn't update | Annoyance | Reading viewing state online |
| A license expired after recomputation | An unavailable title on the home page | An online availability filter |
| A page of identical rows | A useless home page | Page optimization with diversity |
| Training on clicks without accounting for position | The model learns position | Logging positions, bias correction |
| Clickbait artwork | Falling satisfaction | The reward is viewing quality |
| A new title with no history | Never recommended | Content features, exploration |
| Offline metrics rose, business metrics didn't | A mistaken launch | A/B with primary and guardrail metrics |
| The novelty effect | A false success | Test duration, analysis over time |

---

## 16. What Changes at 10x Scale

> 🎤 "A catalog 10× larger and 2 billion profiles?"

| Change | Why |
|:-------|:----|
| **Candidate generation via ANN** instead of brute force | The catalog grows |
| **More nearline and online**, less batch | Precomputing for billions of profiles is expensive |
| **Generative and sequential recommendation models** | Accounting for the order of plays |
| **Regional models** | Differences in tastes and catalogs |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| The funnel, two-tower, exploration | [Tier 2 · 4B · 01](../../B.%20Consumer-Scale%20Social%20and%20Media/01_Design%20a%20TikTok-Style%20Video%20Feed/README.md) | The basis |
| ANN indexes | [Tier 2 · 4E · 05](../05_Design%20a%20Vector%20Database%20or%20Embedding%20Store/README.md) | Candidates for a large catalog |
| YouTube's recommendations | [Tier 1 · 09](../../../02_Tier%201%20Core%20Classic/09_Design%20YouTube%20or%20Netflix/README.md) | The two-stage scheme |
| Experiment statistics | [Tier 2 · 4E · 06](../06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.md) | Sample size |
| Caching | [02-caching](../../../01_Fundamentals/02_Caching/README.md) | Precomputed rows |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Item-to-item CF** | Similar items by shared buyers |
| **Matrix factorization** | User and item vectors; interest = their dot product |
| **Implicit and explicit signals** | Behavior versus ratings |
| **Page optimization** | Choosing and ordering rows with diversity in mind |
| **Position bias** | Top positions get more attention regardless of quality |
| **A contextual bandit** | Choosing a variant by context, with exploration |
| **Offline / nearline / online** | Three tiers of computation freshness |
| **Degradation tiers** | From a personalized page down to popular titles |
| **NDCG, recall@k** | Offline ranking metrics |
| **Guardrail metrics** | What mustn't get worse in an experiment |
| **The novelty effect** | Temporary interest in a change |
| **Interleaving** | Mixing two rankers into one list |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>What changes for Amazon compared with Netflix?</b></summary>

The catalog is thousands of times larger and constantly changing → candidates come from ANN and item-to-item rather than scoring everything. The goals are purchases and margin, not viewing time. There are more surfaces: "frequently bought together", the cart, emails, search. Constraints: stock, shipping, repeat purchases (don't recommend a second refrigerator, but do recommend cat food).
</details>

<details>
<summary><b>How do you recommend with several profiles in one account?</b></summary>

Profiles are separate units of personalization; events are tied to the profile. If a profile is shared (a family watches from one), the model sees mixed tastes — context (time of day, device) and page diversity help.
</details>

<details>
<summary><b>How does "Top 10 in the Country" work?</b></summary>

It's not a personalized row but an aggregate: the number of plays per country per day (streaming aggregation, like [Top-K](../../../02_Tier%201%20Core%20Classic/16_Design%20Top-K%20or%20Leaderboard%20or%20Trending/README.md)), updated daily or more often. Personalization is only in deciding where to place that row on the page.
</details>

<details>
<summary><b>How do you explain recommendations to the user?</b></summary>

Rows with a clear reason ("Because You Watched X"), based on item-to-item links, are naturally explainable. For embedding models — choosing an explanation from available facts (genre, actor, a similar title).
</details>

<details>
<summary><b>How do you account for seasonality and events?</b></summary>

Time and calendar features (holidays, season), trends from nearline aggregates, editorial rows for events (holiday movies). Models are retrained often enough to capture the changes.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| The same architecture for any catalog | Either needless complexity or impossible brute force | Decide based on catalog size |
| Computing everything online | Latency and cost | Offline + nearline + online |
| Computing everything offline | "Continue Watching" goes stale | Online for fresh state |
| Sorting rows by relevance | A monotonous page | Optimization with diversity |
| Training on clicks without accounting for position | The model learns position, not interest | Logging positions |
| Rewarding a click on artwork | Clickbait | Viewing quality |
| No degradation | An empty home page on failure | Tiers down to popular titles |
| Shipping on offline metrics | No link to retention | A/B on business metrics |
| Randomizing by request | Users see mixed versions | By account |
| A short A/B test for slow metrics | The novelty effect | Weeks, analysis over time |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Catalog size determines the architecture: Netflix's 20,000 titles can be scored offline for each of 200M profiles (dot products are cheap), while Amazon's 500M products — only via ANN and item-to-item. Algorithms: item-to-item (similarity by shared buyers, offline tables, explainable), matrix factorization (the Netflix Prize), two-tower with features for cold start; implicit signals (completion rate) matter more than ratings. Candidates from several sources → a ranker predicting starting and long viewing, with device and time context. The home page is a two-dimensional page: greedily building rows with diversity, dedup, device and position bias in mind. Artwork — a contextual bandit rewarding viewing quality. Offline (models, candidates, similarity tables) → nearline (reacting to events within minutes) → online (Continue Watching, context, assembly, artwork, experiments), with degradation tiers down to what's popular in the country. Cold start: onboarding and diversity for users, content features and exploration for titles; a licensing filter, also applied online. Evaluation: offline recall@k and NDCG → interleaving to weed out → A/B by account on retention, with guardrails and attention to novelty. Against feedback loops — exploration, diversity, logging impressions; business rules — at re-ranking.

### Self-check

- [ ] I can explain how catalog size changes the architecture
- [ ] I can compute item-to-item similarity for an example
- [ ] I can explain matrix factorization and how it relates to two-tower
- [ ] I can describe candidate sources and the ranker's goal
- [ ] I can design building a page of rows
- [ ] I can explain artwork personalization via a contextual bandit
- [ ] I can split computation into offline, nearline and online and describe degradation
- [ ] I can solve cold start and account for licensing
- [ ] I can design an A/B test and explain interleaving
- [ ] I can name the feedback loops and the place of business rules

### Further reading

- Linden, Smith, York, *Amazon.com Recommendations: Item-to-Item Collaborative Filtering* (IEEE Internet Computing, 2003)
- Koren, Bell, Volinsky, *Matrix Factorization Techniques for Recommender Systems* (IEEE Computer, 2009)
- Gomez-Uribe, Hunt, *The Netflix Recommender System: Algorithms, Business Value, and Innovation* (ACM TMIS, 2015)
- The Netflix Tech Blog: *System Architectures for Personalization and Recommendation* (2013), *Artwork Personalization at Netflix* (2017), *Innovating Faster on Personalization Algorithms at Netflix Using Interleaving* (2017)
- The [Tier 2 · 4B · 01](../../B.%20Consumer-Scale%20Social%20and%20Media/01_Design%20a%20TikTok-Style%20Video%20Feed/README.md) walkthrough
