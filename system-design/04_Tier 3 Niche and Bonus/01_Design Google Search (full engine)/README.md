**English** | [Русский](README.ru.md)

# Tier 3 · 01. Google Search: A Full Web-Scale Search Engine

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~6 h
> **Key aspects:** the full path from crawling to serving, crawl priorities and freshness, document processing (rendering, canonicalization, spam, the link graph), building the inverted index in batch and incrementally, posting-list compression, index tiers, document sharding and query fan-out, tail latency and hedging, early termination (WAND), static importance (PageRank), multi-stage ML ranking, query understanding, caches, quality evaluation and experiments, fighting spam
> **Builds on:** [Tier 1 · 14 Web Crawler](../../02_Tier%201%20Core%20Classic/14_Design%20a%20Web%20Crawler/README.md#12-deep-dive-7-recrawling-and-freshness), [Fundamentals · 15 Search](../../01_Fundamentals/15_Search%20basics/README.md#2-the-inverted-index), [Fundamentals · 15 Ranking](../../01_Fundamentals/15_Search%20basics/README.md#6-multi-stage-ranking-and-quality-metrics), [Tier 1 · 15 Autocomplete](../../02_Tier%201%20Core%20Classic/15_Design%20Typeahead%20or%20Search%20Autocomplete/README.md), [Tier 2 · 4F · 02 Batch](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md), [Tier 2 · 4G · 07 Experimentation](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md)

---

## 🗺️ How to Read This Walkthrough

The walkthrough is structured as an interview, but every step comes with explanations: **why** a decision is made, **how** the mechanism works, and **what happens** if you do it differently. The "📘 Explanation" blocks are theory delivered right where the problem needs it.

| Icon | Meaning |
|:----:|:--------|
| 🎤 | The interviewer speaking |
| 🗣️ | What I (the candidate) say out loud |
| ✏️ | What I draw on the board |
| ⏱️ | How much time to spend on the step |
| 📘 | A detailed explanation of a concept |

**TIP** blocks are good techniques, **WARNING** blocks are traps, **IMPORTANT** blocks are Senior+ signals.

> [!NOTE]
> Google Search's internals are only partly public (the papers on PageRank, MapReduce, Bigtable, Percolator/Caffeine, "The Tail at Scale", engineers' talks). The numbers below are orders of magnitude for an interview, and the architecture is a reasonable design built on those public principles.

---

## 📑 Contents

0. [What This Problem Teaches](#0-what-this-problem-teaches)
1. [Problem Statement](#1-problem-statement)
2. [Clarifying Questions and Requirements](#2-clarifying-questions-and-requirements)
3. [Capacity Estimates](#3-capacity-estimates)
4. [Interfaces](#4-interfaces)
5. [Data and Storage](#5-data-and-storage)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: Crawling, Priorities and Freshness](#7-deep-dive-1-crawling-priorities-and-freshness)
8. [Deep Dive 2: Document Processing and the Link Graph](#8-deep-dive-2-document-processing-and-the-link-graph)
9. [Deep Dive 3: Building the Index](#9-deep-dive-3-building-the-index)
10. [Deep Dive 4: Sharding and Serving a Query](#10-deep-dive-4-sharding-and-serving-a-query)
11. [Deep Dive 5: Multi-Stage Ranking](#11-deep-dive-5-multi-stage-ranking)
12. [Deep Dive 6: Query Understanding and Blended Results](#12-deep-dive-6-query-understanding-and-blended-results)
13. [Deep Dive 7: Caches, Latency and Multiple Data Centres](#13-deep-dive-7-caches-latency-and-multiple-data-centres)
14. [Deep Dive 8: Quality, Spam and Experiments](#14-deep-dive-8-quality-spam-and-experiments)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

We have already covered the individual parts of search: the [crawler](../../02_Tier%201%20Core%20Classic/14_Design%20a%20Web%20Crawler/README.md), the [inverted index and BM25](../../01_Fundamentals/15_Search%20basics/README.md), [autocomplete](../../02_Tier%201%20Core%20Classic/15_Design%20Typeahead%20or%20Search%20Autocomplete/README.md). This problem is **end to end**: how to connect them into a system that holds an index of tens of billions of pages, answers ~100k times per second in a fraction of a second, and finds the **best** pages rather than just the ones containing the words.

The main ideas:
- **Two halves governed by different laws:** the offline pipeline (crawl → process → index) runs in batch and incrementally and is optimized for throughput; online serving is optimized for **tail latency**.
- **Fan-out to hundreds of shards** — at which point the p99 of one shard becomes the median of the whole query. This is the classic "The Tail at Scale".
- **Ranking is a funnel:** cheap methods select thousands of candidates from billions, expensive ML models order the best hundred.
- **Quality is measured**, not guessed: raters, offline metrics, online experiments.

| What is being tested | Where it shows up in the problem |
|:---------------------|:---------------------------------|
| Decomposing a huge system | Offline pipeline vs online serving |
| Data structures | Inverted index, compression, tiers |
| Distributed computation | Batch and incremental indexing, PageRank |
| Tail latency | Fan-out, hedging, partial answers |
| ML in production | Multi-stage ranking |
| Measuring quality | Raters, NDCG, experiments |
| An adversarial environment | Spam, SEO manipulation |

> [!TIP]
> A good opening: "I will split the system into an offline part — **crawling, processing, indexing** — and an online part — **query understanding, searching the shards, ranking, serving results**. Between them sits the index, which the offline part constantly updates and the online part only reads. The main difficulty online is tail latency with fan-out to hundreds of shards; offline, it is freshness across tens of billions of documents."

---

## 1. Problem Statement

> 🎤 "Design a web search engine at Google scale: crawling the web, indexing, ranking and serving results to users all over the world."

**Scenarios:**

```
A user types "how to cook borscht" → 10 relevant results with snippets in ~200 ms
A news story was published 3 minutes ago → it is already findable by a query about the event
A site changed its content → the index updates within hours to days, depending on the site's importance
A query with a typo "train shedule" → corrected, with results for the corrected query
A link farm tries to boost a spam site → the links are discounted, the site does not rise
A new ranking model → an experiment on 1% of traffic, comparing quality metrics
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 5 min |
| Interfaces and data | 3 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 2 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Index size? | Hundreds of billions of known URLs, ~50B documents in the index | Sharding, index tiers |
| Queries? | ~8.5B per day, peak ×2 | ~100k QPS on average, ~200k at peak |
| Latency? | ~200 ms to the user, backend ~100 ms | The fan-out tail is the main problem |
| Freshness? | News — minutes, popular sites — hours, the tail — weeks | Several update loops |
| Text only? | Web pages, plus verticals: news, images, maps | Blended results |
| Languages? | All major ones | Per-language text analysis |
| Personalization? | Limited: language, region, sometimes history | The cache is mostly shared |
| Generative answers? | Optional, on top of the results | We discuss it at the end |

### Functional requirements

1. Crawling the web with priorities, politeness and recrawling.
2. Processing: text extraction, JS rendering, duplicates, canonicalization, language, spam.
3. Indexing: inverted index, static signals, the link graph.
4. Serving: query understanding, retrieval, ranking, snippets.
5. Blended results from verticals.
6. Quality evaluation and experiments.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Backend latency | p50 ~50 ms, p99 ~150 ms | Users abandon slow search |
| Availability | 99.99%+, degradation instead of errors | The entry point to the internet |
| Freshness | Minutes for news, hours to days for the rest | Relevance |
| Recall | Tail queries find niche pages | 15% of queries are new |
| Spam resistance | Manipulation does not pay off | An adversarial environment |
| Cost | Resources per query are bounded | Enormous volume |

---

## 3. Capacity Estimates

⏱️ 5 min

```
Queries:           8.5B/day ≈ 100k QPS, peak ~200k QPS

Documents:         50B, ~10 KB of extracted text each
                   text: 50B × 10 KB = 500 TB (compressed ~100–150 TB)

Index:             ~500 unique terms per document → 2.5 × 10¹³ postings
                   ~4 bytes per posting after compression → ~100 TB
                   with word positions → ~200 TB

Link graph:        ~50 links per document → 2.5 × 10¹² edges → ~20 TB

Shards:            10M documents per shard → 5,000 shards for the full index, ~40 GB each
                   tier 1 (the best 5B documents): 500 shards of ~20 GB — in memory
                   the remaining 45B — tier 2 on SSD, queried only when tier 1 is not enough

Serving tier 1 (example):
                   the result cache catches ~30–50% of queries → ~100k QPS reach the backend at peak
                   a shard replica handles ~5k queries/s
                   → 20 replicas × 500 shards = 10k servers per cluster
                   × several clusters across regions

Fan-out tail:      a query goes to 500 shards
                   if 1% of a shard's queries are slow (p99), at least one slow shard hits
                   1 − 0.99⁵⁰⁰ ≈ 99% of queries
                   at 0.1% slow: 1 − 0.999⁵⁰⁰ ≈ 39%
                   → the p99 of a shard becomes the typical latency of a query
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| 200 TB of index | Sharding, compression, tiers |
| The best documents are a small share | Tier 1 in memory, tier 2 on SSD |
| 100–200k QPS | Caches, replicas, several clusters |
| Fan-out to 500 shards | Fighting the tail: hedging, partial answers |
| A graph of 2.5 trillion edges | PageRank is a distributed batch job |
| News within minutes | A separate fast indexing loop |

---

## 4. Interfaces

⏱️ 2 min

```
GET /search?q=how+to+cook+borscht&hl=en&gl=PL&start=0
  → { results: [{url, title, snippet, ...}], spelling, verticals: {news, images}, ... }

Internal:
  Root.Search(query, context)        → top level, cache, query understanding, blending
  Aggregator.Search(rewritten_query) → fan-out across a group of shards, merge top-K
  Leaf.Search(query, k)              → search one shard, top-K with features
  Doc.GetSnippets(doc_ids, query)    → query-dependent snippets
```

| Interface | Properties |
|:----------|:-----------|
| User → Root | HTTPS, nearest region ([global load balancing](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/02_Design%20a%20Global%20Load%20Balancing%20System/README.md)) |
| Root → aggregators → leaves | RPC with deadlines, hedging |
| Indexer → leaves | Loading new segments without stopping serving |

---

## 5. Data and Storage

⏱️ 3 min

| Data | Storage | Why |
|:-----|:--------|:----|
| URL state (when crawled, how often it changes, importance) | A distributed table ([wide-column](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md)), key = reversed domain + path | Hundreds of billions of rows, a site's pages stored together |
| Raw pages | Distributed FS / object storage | Reprocessing |
| Processed documents (text, metadata, signals) | Wide-column table | Input to the indexer and snippets |
| Link graph | Distributed FS, compressed adjacency lists | PageRank, anchor text |
| Inverted index | Segments on leaves (memory / SSD) | Serving queries |
| Document store for snippets | Sharded the same way as the index | Snippets next to retrieval |
| Query and click logs | Analytical store | Training, evaluation, autocomplete |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    subgraph OFF["Offline pipeline"]
        CR["🕷️ Crawler<br/>priorities, politeness"] --> RAW["Raw pages"]
        RAW --> PROC["⚙️ Processing:<br/>rendering, text,<br/>duplicates, language, spam"]
        PROC --> DOCS["Documents<br/>and signals"]
        PROC --> LINKS["Link graph"]
        LINKS --> PR["PageRank and<br/>static signals"]
        DOCS --> IDX["📚 Indexer:<br/>batch + incremental"]
        PR --> IDX
    end
    IDX -->|"segments"| LEAF
    subgraph ON["Online serving"]
        U["👤 User"] --> ROOT["Root:<br/>cache, query understanding,<br/>blending"]
        ROOT --> AGG["Aggregators"]
        AGG --> LEAF["🍃 Leaves:<br/>index shards"]
        ROOT --> RANK["🧠 Final<br/>ranking"]
        ROOT --> SNIP["Snippets"]
        ROOT --> VERT["Verticals:<br/>news, images"]
    end
    ROOT -.->|"logs"| LOGS["Query and<br/>click logs"]
    LOGS -.-> CR
    LOGS -.-> RANK
```

🗣️ "The key decisions:
- **offline and online are separated by the index**: offline writes new segments, online only reads and picks them up without stopping;
- **the index is sharded by document**: each leaf is fully responsible for its set of documents, and a query goes to every shard in a tier;
- **a serving tree** Root → aggregators → leaves: each level merges the top-K from its children;
- **ranking is a funnel**: leaves cheaply select candidates, Root applies expensive models to the best hundred;
- **logs** close the loop: clicks and queries influence crawl priorities, ranking training and autocomplete."

---

## 7. Deep Dive 1: Crawling, Priorities and Freshness

> 🎤 "Hundreds of billions of URLs. What do you crawl and how often?"

🗣️ "The crawler's mechanics — the frontier, politeness, robots.txt, DNS, dedup — we covered [in Tier 1](../../02_Tier%201%20Core%20Classic/14_Design%20a%20Web%20Crawler/README.md). What matters more here is **economics**: crawl bandwidth is limited, and it has to be spent where it improves results the most."

### URL priority

```
crawl priority ≈ importance × probability of change × value of freshness
  importance:              PageRank, search traffic, site quality
  probability of change:   estimated from history (how often content changed on past crawls)
  value of freshness:      news and prices — high, archived articles — low
```

📘 **Why estimate the change rate.** If a page changes once a month, crawling it every hour is a waste. If a news site's homepage changes every 5 minutes and we crawl it once a day, we miss almost all the news. A change model (for example, a Poisson rate estimated from crawl history) lets us choose an interval for each URL.

### Freshness loops

| Loop | What | Delay to index |
|:-----|:-----|:---------------|
| **Fast** | News sites, feeds, sitemaps with recent changes, push notifications from sites | Minutes |
| **Regular** | Popular and frequently changing sites | Hours to days |
| **Tail** | The rest of the web | Weeks |

Sources of new URLs: links on crawled pages, sitemaps, push protocols (a site reports a change itself), user queries with few results.

> [!TIP]
> Show the link to serving: clicks and queries are a signal for the crawler. If results for a fresh query are stale (users reformulate and do not click), sites on that topic get a higher priority.

---

## 8. Deep Dive 2: Document Processing and the Link Graph

> 🎤 "The page is downloaded. What happens before it reaches the index?"

### The processing pipeline

| Step | What it does | Why |
|:-----|:-------------|:----|
| **Rendering** | Running JS in a headless browser for pages whose content is built by scripts | Otherwise the page is empty. Expensive, so a separate queue and only where needed |
| **Extraction** | Main text, headings, links, structured data; discarding menus and ads | Index the content, not the chrome |
| **Language and encoding** | Language detection | Per-language text analysis (stemming, tokenization) |
| **Duplicates** | Exact (hash) and near-duplicates (SimHash, [as in the crawler](../../02_Tier%201%20Core%20Classic/14_Design%20a%20Web%20Crawler/README.md#10-deep-dive-5-content-dedup)) | Do not show the same thing 10 times |
| **Canonicalization** | Choosing the canonical URL among duplicates (rel=canonical, redirects, signals) | Signals are consolidated on one URL |
| **Quality and spam** | Classifiers for spam, thin content, malicious pages | Do not index junk |
| **Entities** | Recognizing people, places, organizations, linking to a knowledge graph | Understanding meaning |
| **Embeddings** | A vector representation of the document or its passages | Semantic retrieval |

### The link graph and anchor text

Links are one of the most valuable signals:
- **anchor text** (the text of a link) describes a page in other people's words. A page may not contain the words "official site", but thousands of links with that text say that it is. Anchor text is indexed **as part of the target document**;
- **the graph** gives static importance.

📘 **PageRank in brief.** A page's importance is the probability that a "random surfer", who follows a random link and with probability ~15% jumps to a random page, ends up on it. It is computed iteratively: PR(p) = (1 − d)/N + d × Σ PR(q)/out(q) over all q linking to p. On a graph of 2.5 trillion edges, one iteration is a distributed batch job ([MapReduce-like](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md)): each node sends its share along outgoing edges, then sums are collected per target node. Dozens of iterations are needed to converge, and it is recomputed every few days.

> [!WARNING]
> Pure PageRank is easy to game with link farms. In practice you account for source trust (TrustRank-like methods seeded from vetted sites), discount links that look bought or part of schemes, and cap one site's contribution. PageRank today is one of hundreds of signals, not "the main formula".

---

## 9. Deep Dive 3: Building the Index

> 🎤 "How do you build an index over 50B documents and keep it updated?"

### Structure

An [inverted index](../../01_Fundamentals/15_Search%20basics/README.md#2-the-inverted-index): for each term, a list of documents (postings) with frequencies and positions.

```
term "borscht" → [doc 17: tf=5, pos=[3, 40, 77...]], [doc 912: tf=2, ...], ...
```

Three techniques matter for the web:

**1. Document order within a shard follows static importance.** Documents are numbered so that more important ones come first. Then search can **stop early**: if enough good candidates have been collected from the beginning of the lists, the tail need not be read.

**2. Compression.** Document IDs are stored as differences from the previous one (delta encoding), and the differences use variable length (varint) or blocks (PForDelta, ~128 numbers per block). This shrinks the index several-fold and speeds up search: fewer bytes to read from memory.

**3. Index tiers.**

| Tier | What | Where |
|:-----|:-----|:------|
| **Tier 1** | ~5B best documents | Memory, many replicas |
| **Tier 2** | The remaining ~45B | SSD, fewer replicas |
| **Fresh index** | Documents from the last minutes to hours | Memory, small, updated quickly |

A query goes to tier 1 and the fresh index. Tier 2 is queried only when results are few or weak (rare queries) — ~10–20% of queries.

### Batch and incremental indexing

| Approach | How | Pros | Cons |
|:---------|:----|:-----|:-----|
| **Batch** | Rebuild a shard's index from all documents (MapReduce: map — document → (term, posting), reduce — sort and write the lists) | Optimal order and compression, simplicity | Freshness — days |
| **Incremental** | New and changed documents are processed one at a time, changes are written as small segments | Freshness — minutes | More complex, fragmentation |

Google's public history: moving from batch updates to an incremental system (Percolator, Caffeine, ~2010) dramatically improved freshness.

🗣️ "I would combine them: **base segments** are rebuilt in batch (optimally compressed and ordered), while **delta segments** are written incrementally. A leaf searches the base and the deltas and merges results. Deleted and changed documents are marked in a deletion bitmap. Periodically the deltas are merged into a new base — like segments in [Lucene](../../01_Fundamentals/15_Search%20basics/README.md#7-how-lucene-and-elasticsearch-work) or levels in an LSM tree."

### Rolling out a new index

1. A new segment is built and validated (control queries, size, integrity).
2. It is loaded onto the shard's replicas **one at a time**: some replicas are updated, others keep serving on the old one.
3. An atomic switch on each replica: the new segment goes live, the old one is released.
4. On a regression — roll back to the previous segment, which is kept until the new one is confirmed.

---

## 10. Deep Dive 4: Sharding and Serving a Query

> 🎤 "A query arrives. How do you find the best 10 out of 50B in 100 ms?"

### Sharding: by document or by term

| Method | How | Pros | Cons |
|:-------|:----|:-----|:-----|
| **By document** | Each shard is a complete index of its own subset of documents | Shards are independent, easy to add, a multi-word query is resolved within one shard | Every query goes to every shard |
| **By term** | Each shard holds the lists for a subset of terms | A query goes only to the shards of its terms | Long lists must cross the network to be intersected, hot terms overload shards |

🗣️ "For the web it is almost always **by document**: list intersection and ranking happen locally, and only the top-K crosses the network. The price is fan-out to every shard, which is what we fight."

### The serving tree

```mermaid
flowchart TD
    R["Root"] --> A1["Aggregator 1"]
    R --> A2["Aggregator 2"]
    R --> A3["Aggregator ..."]
    A1 --> L1["Leaf 1"]
    A1 --> L2["Leaf 2"]
    A1 --> L3["Leaf ...50"]
    A2 --> L4["Leaf 51"]
    A2 --> L5["Leaf ...100"]
```

- Root sends the query to ~10 aggregators, each to ~50 leaves: 500 shards.
- Each leaf returns its top-K (say, 50) with features, the aggregator merges and passes its top-K up.
- The tree limits the number of connections per node and spreads the merging.

### What a leaf does

1. Finds the lists for the query terms (including synonyms and variants from the rewritten query).
2. Walks the lists and computes a cheap score: BM25 + static importance + matches in title and anchor.
3. **Early termination (WAND / block-max WAND):** for each term we know the maximum score it can contribute. If the sum of maxima for a document is below the current top-K threshold, the document is skipped without scoring. This cuts most of the work.
4. Returns the top-K with features.

### Tail latency

From the estimates: with fan-out to 500 shards, the p99 of one shard becomes the ordinary latency of a query. Techniques from "The Tail at Scale":

| Technique | How |
|:----------|:----|
| **Hedging** | If a replica has not answered by p95, send the same request to a second replica and take the first answer. Load grows by ~5%, the tail drops sharply |
| **Tied requests** | Send to two replicas at once, tagged "cancel at the other when you start" |
| **Partial answers** | The aggregator waits until the deadline, not for every child. If 2 of 500 shards did not answer, the results barely differ |
| **Micro-shards** | More shards than machines — a slow machine can be relieved by moving a micro-shard |
| **Isolation** | Indexing and background jobs do not interfere with serving (priorities, separate resources) |
| **Deadlines** | The deadline is propagated down, leaves stop work that is no longer needed |

> [!IMPORTANT]
> Senior+ signal: explain **why** the tail is the main problem (1 − 0.99⁵⁰⁰ ≈ 99%), and that a partial answer is a deliberate choice: losing 0.4% of documents for one query is almost invisible, while an extra 100 ms of latency is noticeable.

---

## 11. Deep Dive 5: Multi-Stage Ranking

> 🎤 "BM25 found thousands of pages with the words. How do you choose the best 10?"

[Multi-stage ranking](../../01_Fundamentals/15_Search%20basics/README.md#6-multi-stage-ranking-and-quality-metrics) is a funnel where each stage has fewer candidates and a more expensive model:

| Stage | Candidates | Where | Model |
|:------|:-----------|:------|:------|
| **Retrieval** | Billions → thousands per shard | Leaves | BM25 + static signals, WAND. Plus vector retrieval over embeddings ([hybrid](../../01_Fundamentals/15_Search%20basics/README.md#12-hybrid-search)) |
| **L1** | ~1,000 | Leaves / aggregators | A fast model (gradient boosting) on dozens of features |
| **L2** | ~100–200 | Root | A neural model on hundreds of features |
| **L3** | ~20–50 | Root | A heavy model (a transformer) reading the query and the document text together |
| **Finalization** | 10 | Root | Diversity, per-site duplicates, blending verticals |

### Features

| Group | Examples |
|:------|:---------|
| Textual | BM25 per field (title, body, anchor, URL), term proximity, match completeness |
| Static | PageRank, site quality, spam score, freshness, page speed |
| Semantic | Similarity of query and document embeddings |
| Behavioural | Historical CTR for the query–document pair, "long" clicks (the user did not come back) |
| Contextual | Language, region, device |

### Training

- **Learning to rank:** the model learns to order documents rather than predict an absolute score (pairwise and listwise losses).
- **Labels:** raters grade query–document pairs following guidelines; clicks are noisy and position-biased (top results get clicked simply because they are on top) — correction is needed.
- **Distillation:** the heavy model (L3) serves as a teacher for cheaper earlier-stage models.

> [!WARNING]
> Clicks are not the truth: the top result gets more clicks because of its position, a clickbait title because it deceives. Training on raw clicks entrenches the current ranking and rewards clickbait. You need position-bias correction, "long" clicks and rater labels.

---

## 12. Deep Dive 6: Query Understanding and Blended Results

> 🎤 "A user types "jaguar price". What happens before retrieval?"

### Query processing in Root

| Step | Example |
|:-----|:--------|
| **Normalization** | Case, Unicode, extra spaces |
| **Spelling correction** | "shedule" → "schedule" (a model built from query logs and a dictionary) |
| **Segmentation and entities** | "new york weather" → [New York][weather], a city entity |
| **Synonyms and expansion** | "car" ↔ "automobile", "buy" ~ "price" |
| **Intent** | Navigational (a site), informational, transactional, local |
| **Ambiguity** | "jaguar": the car or the animal → diversity in results or a choice by context |
| **Rewritten query** | A boolean expression with weighted variants that goes to the leaves |

### Verticals and blending

In parallel with the web index, Root queries **verticals**: news, images, video, maps, shopping, the knowledge graph. Each returns its results and an appropriateness score. A blending model decides whether to insert a news block and at which position — based on query intent and expected usefulness.

### Snippets

A snippet is the piece of text that best explains why the document fits **this query**. It is built **after** ranking for the 10 results only: the document server (sharded like the index) finds the sentences with the best coverage of the query terms.

### Generative answers on top of search

If a summary answer is needed, it is built as [RAG](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/03_Design%20a%20RAG%20Pipeline/README.md): top results → passage extraction → an LLM forms an answer with citations. Search remains the foundation — it provides fresh, verifiable sources. The cost is latency and compute, so the answer is not shown on every query and is cached for popular ones.

---

## 13. Deep Dive 7: Caches, Latency and Multiple Data Centres

### Cache levels

| Cache | What it stores | Hit rate |
|:------|:---------------|:---------|
| **Result cache** (Root) | Finished results for the normalized query + language + region | ~30–50%: popular queries repeat |
| **Posting cache** (leaves) | Decompressed lists of frequent terms | Speeds up frequent terms |
| **Document cache** | Texts for snippets | Frequent documents |

📘 **Result cache freshness.** The cache goes stale when the index changes. Options: a short TTL (minutes) for queries about fresh events and a long one for stable queries; invalidating entries for queries affected by new segments; asynchronously refreshing popular entries in the background. News queries often bypass the cache or use a TTL of minutes.

> [!TIP]
> Half of a day's queries are "head" queries (they repeat), but ~15% of queries are unique and have never been seen before. The cache saves the head, while the tail needs a powerful core system — you cannot design on the assumption that the cache solves everything.

### Multiple data centres

- A full copy of the serving index (tier 1 + fresh) lives in each large region; tier 2 may live in fewer regions.
- The user goes to the nearest region via [global load balancing](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/02_Design%20a%20Global%20Load%20Balancing%20System/README.md); if a region fails, to a neighbour with headroom.
- The offline pipeline runs centrally, and segments are distributed to every region.

### Degradation under load

| Level | What we switch off |
|:------|:-------------------|
| 1 | The heavy L3 model, generative answers |
| 2 | Querying tier 2 |
| 3 | Some verticals |
| 4 | Smaller K on leaves, stricter early termination |

Slightly worse results are better than an error or a timeout.

---

## 14. Deep Dive 8: Quality, Spam and Experiments

### How to measure quality

| Method | What it gives |
|:-------|:--------------|
| **Raters** | Relevance grades following detailed guidelines, offline metrics (NDCG@10) on query sets |
| **Side-by-side comparisons** | A rater sees two result pages next to each other and picks the better one |
| **Online A/B** | [Experiments](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md) on a share of traffic: long clicks, reformulations, returns to results, "no click but the answer was on the page" |
| **Interleaving** | Mix results from two algorithms into one page and see whose get clicked — more sensitive than A/B |

📘 **NDCG.** Normalized discounted cumulative gain: the sum of the results' relevance grades, weighted by a factor that falls with position (1/log₂(position + 1)), divided by the best possible sum. It reflects that a good result in position 1 is worth more than in position 9.

### The ranking change cycle

1. Idea → offline evaluation on rater sets.
2. Side-by-side comparisons on affected queries.
3. A/B on 1% of traffic, metrics with significance testing.
4. A launch committee looks at wins and losses per slice (languages, query types).
5. Rollout.

### Spam

Search is an adversarial environment: someone tries to game every ranking factor.

| Spammer technique | Defence |
|:------------------|:--------|
| Keyword stuffing | Capping the contribution of frequency, classifiers |
| Link farms and paid links | Discounting links, graph analysis, source trust |
| Cloaking (different content for the bot and for people) | Crawling from different addresses and agents, comparing |
| Mass-generated content | Quality classifiers, usefulness signals |
| Hijacked sites | Detecting sudden changes, security checks |
| Click fraud | Bot filtering, behavioural signals robust to manipulation |

> [!IMPORTANT]
> Senior+ signal: many signals are kept secret and combined so that manipulating one has no effect. And a spam filter itself is rolled out like a ranking change — with an estimate of false positives on honest sites.

### Privacy of logs

Query logs contain personal data. They are stored with a limited retention period, anonymization and aggregation; for training and autocomplete, frequency thresholds and [differential privacy](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/04_Design%20a%20Data%20Anonymization%20or%20Differential%20Privacy%20Pipeline/README.md) ensure that one person's rare query does not surface in suggestions.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we defend |
|:---------|:-------------|:--------------|
| One slow shard out of 500 | The whole query is slow | Hedging, partial answers, deadlines |
| Sharding by term | Huge network traffic, hot shards | Sharding by document |
| Batch index with no incremental path | Freshness — days | Fresh index + delta segments |
| The whole index in one tier | Expensive or slow | Tiers: memory / SSD |
| A heavy model over all candidates | Latency and cost | A funnel of stages |
| Training on raw clicks | Position entrenchment, clickbait | Bias correction, raters |
| A bad index segment | Results regress | Validation, replica-by-replica rollout, rollback |
| Stale cache on news | Old results | Short TTL, invalidation by segment |
| Load spike | Timeouts | Degradation levels |
| A link farm | Spam on top | Trust, link discounting |
| Region failure | Users without search | Copies per region, spillover |
| Indexing interferes with serving | The tail grows | Resource isolation |

---

## 16. What Changes at 10x Scale

> 🎤 "An index of 500B documents and 1M QPS?"

| Change | Why |
|:-------|:----|
| More index tiers, more aggressive selection into tier 1 | Memory does not grow 10× |
| More weight on caching and precomputed answers for the head | Load |
| Vector retrieval with quantized embeddings | Semantics at large volume |
| Distilling heavy models | Ranking cost per query |
| A deeper aggregator tree | Fan-out |
| Smarter choices of what to crawl and index | The web grows faster than the budget |

---

## 17. Key Concepts and New Terms

### What is applied

| Concept | Where it is covered | How it is applied here |
|:--------|:--------------------|:-----------------------|
| Crawler, frontier, dedup | [Tier 1 · 14](../../02_Tier%201%20Core%20Classic/14_Design%20a%20Web%20Crawler/README.md) | Crawling |
| Inverted index, BM25, Lucene | [Fundamentals · 15](../../01_Fundamentals/15_Search%20basics/README.md) | Index and retrieval |
| Autocomplete | [Tier 1 · 15](../../02_Tier%201%20Core%20Classic/15_Design%20Typeahead%20or%20Search%20Autocomplete/README.md) | Suggestions from logs |
| Batch processing | [Tier 2 · 4F · 02](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md) | Indexing, PageRank |
| Wide-column storage | [Tier 2 · 4C · 04](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md) | URL state, documents |
| Global load balancing | [Tier 2 · 4G · 02](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/02_Design%20a%20Global%20Load%20Balancing%20System/README.md) | Regions |
| Experiments | [Tier 2 · 4G · 07](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md) | Evaluating ranking |
| RAG | [Tier 2 · 4E · 03](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/03_Design%20a%20RAG%20Pipeline/README.md) | Generative answers |
| Differential privacy | [Tier 2 · 4I · 04](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/04_Design%20a%20Data%20Anonymization%20or%20Differential%20Privacy%20Pipeline/README.md) | Logs |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Document / term sharding** | How the index is split across machines |
| **Serving tree** | Root → aggregators → leaves, merging top-K |
| **Index tiers** | Best documents in memory, the rest on SSD |
| **Fresh index** | A small, quickly updated index of recent documents |
| **Delta encoding, PForDelta** | Compressing document ID lists |
| **WAND / block-max WAND** | Skipping documents that cannot enter the top-K |
| **PageRank** | Static importance from the link graph |
| **Anchor text** | Link text as a description of the target page |
| **Hedged request** | A retry to another replica when the first is slow |
| **Partial answer** | Results without the slowest shards |
| **Learning to rank** | Training a model to order results |
| **Position bias** | Clicks depend on the position in the results |
| **NDCG** | A ranking quality metric weighted by position |
| **Interleaving** | Mixing two result lists to compare them |
| **Cloaking** | Different content for the bot and for people |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How is web search different from site search (Elasticsearch)?</b></summary>

Scale (tens of billions of documents versus millions), an adversarial environment (spam), the link graph as a signal, freshness via crawling rather than direct writes, and the tail of fan-out to hundreds of shards. For site search, a single Elasticsearch cluster with BM25 and simple ranking is usually enough.
</details>

<details>
<summary><b>How do you search for a quoted phrase?</b></summary>

You need word positions in the postings: find documents with all the words, then check that the positions are consecutive. Positions roughly double the index size, so they are stored separately and read only for phrase queries and proximity features.
</details>

<details>
<summary><b>How does image search work?</b></summary>

Text signals (alt text, surrounding text, anchors), image embeddings (image–text models in a shared space) and vector retrieval, dedup of near-identical images with perceptual hashes, a separate index, and a vertical in the blended results.
</details>

<details>
<summary><b>How do you remove a page from results urgently (a legal requirement)?</b></summary>

A blocklist is checked at Root and in leaves on every request and takes effect immediately, without rebuilding the index. Then the document is removed from the index in subsequent segments. The result cache is invalidated for affected queries.
</details>

<details>
<summary><b>Do you need vector search if you have BM25?</b></summary>

Yes, as a complement: it finds documents close in meaning without matching words ("how to lower blood pressure" → "hypertension: treatment"). But BM25 is better for exact matches (names, codes, rare terms). So it is a hybrid: both retrievals, a shared candidate pool, and ML ranking decides.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it is bad | ✅ How to do it right |
|:----------|:--------------|:---------------------|
| One index in one database | Does not scale | Shards, tiers, a tree |
| Sharding by term | Network load, hot shards | By document |
| Ignoring the fan-out tail | A shard's p99 = the query's median | Hedging, partial answers |
| Only batch indexing | Freshness — days | A fresh index and deltas |
| Ranking with BM25 only | No quality and no spam defence | A funnel with ML and static signals |
| A heavy model for everything | Latency | Heavy only on the top |
| Learning from raw clicks | Biases, clickbait | Correction, raters |
| "The cache will handle it" | 15% of queries are new | A strong core system |
| PageRank as the main formula | It gets gamed | One signal among many, trust |
| Shipping ranking without an experiment | Unmeasured regressions | Raters, A/B, slices |
| Errors under overload | Bad experience | Degradation levels |

---

## 20. Cheat Sheet and Self-Check

### The 30-second answer

> Offline: a crawler with priority = importance × probability of change × value of freshness (a fast loop for news — minutes), processing (JS rendering, extraction, SimHash duplicates, canonicalization, language, spam, entities, embeddings), the link graph → PageRank (2.5 trillion edges, distributed iterations) and anchor text. Index: 50B documents, ~200 TB with positions, delta and block compression, documents ordered by importance, tier 1 (~5B best) in memory, tier 2 on SSD, a fresh index; base segments built in batch + delta segments incrementally, replica-by-replica rollout with rollback. Online: ~100–200k QPS, sharding by document, a tree Root → aggregators → 500 leaves; with 500 shards 1 − 0.99⁵⁰⁰ ≈ 99% of queries hit the tail, hence hedging, partial answers, deadlines, micro-shards, isolation; WAND for early termination. Ranking is a funnel: BM25 + static + vectors → L1 boosting → L2 neural net → L3 transformer on dozens → diversity and verticals. Query understanding: spelling, entities, synonyms, intent. A result cache (30–50%) with freshness-aware TTLs, degradation levels. Quality: raters, NDCG, side-by-sides, A/B, interleaving; spam: link trust, cloaking, classifiers; logs with privacy.

### Self-check

- [ ] I can split the system into offline and online and explain what connects them
- [ ] I can estimate the index size and the number of shards
- [ ] I can explain crawl priorities and freshness loops
- [ ] I can describe document processing and the role of anchor text
- [ ] I can explain PageRank and how to compute it on a graph of trillions of edges
- [ ] I can design the index: compression, order, tiers, incremental updates
- [ ] I can compare document and term sharding
- [ ] I can explain the fan-out tail and the techniques against it
- [ ] I can describe the ranking funnel and features
- [ ] I can describe query understanding and blended results
- [ ] I can explain how quality is measured and protected

### Further reading

- Brin, Page, *The Anatomy of a Large-Scale Hypertextual Web Search Engine* (1998)
- Barroso, Dean, Hölzle, *Web Search for a Planet: The Google Cluster Architecture* (IEEE Micro, 2003)
- Dean, Barroso, *The Tail at Scale* (CACM, 2013)
- Peng, Dabek, *Large-scale Incremental Processing Using Distributed Transactions and Notifications* (Percolator, OSDI 2010)
- Broder et al., *Efficient Query Evaluation using a Two-Level Retrieval Process* (WAND, 2003)
- Manning, Raghavan, Schütze, *Introduction to Information Retrieval* — index compression, ranking, evaluation
- Google Search Quality Rater Guidelines — how raters assess quality
