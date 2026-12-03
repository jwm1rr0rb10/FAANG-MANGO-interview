# System Design Interview Prep for FAANG/MANGA, SpaceX & Tesla (2026–2027 Edition)

A prioritized roadmap, not just a catalog. Start with the **Answer Framework** and **Fundamentals**, then work through **Tier 1** (must-know). After that, pick the **Tier 2** domains that match your target company and role. **Tier 3** is optional and only useful for niche infra roles.

**Status legend:** ⬜ not started · 📝 material written · 🟨 studying · ✅ done (can explain end-to-end in 45 min) · 🎤 done as a mock interview

**Levels:** Easy · Medium · Hard · Advanced

---

## Table of Contents

| Section | Topics | Priority |
|:--------|:------:|:---------|
| [0. Answer Framework](#0-answer-framework) | — | Must |
| [1. Fundamentals](#1-fundamentals) | 16 | Must |
| [2. Back-of-the-Envelope Numbers](#2-back-of-the-envelope-numbers) | — | Must |
| [3. Tier 1 Core Classics](#3-tier-1-core-classics) | 20 | Must |
| [4. Tier 2 Domain Tracks](#4-tier-2-domain-tracks) | 66 | By target company |
| [4A. Collaboration and Real-Time Sync](#4a-collaboration-and-real-time-sync) | 5 | Google, Figma, Notion, Meta |
| [4B. Consumer-Scale Social and Media](#4b-consumer-scale-social-and-media) | 6 | Meta, TikTok, Netflix |
| [4C. Distributed Storage and Databases](#4c-distributed-storage-and-databases) | 7 | Google, Amazon, infra roles |
| [4D. E-commerce, Fintech and Mission-Critical](#4d-e-commerce-fintech-and-mission-critical) | 7 | Amazon, Stripe, banks |
| [4E. AI, LLM and ML Infrastructure](#4e-ai-llm-and-ml-infrastructure) | 11 | All companies in 2026–2027 |
| [4F. Data Processing and Distributed Compute](#4f-data-processing-and-distributed-compute) | 6 | Data/infra roles |
| [4G. Networking, Reliability and Multi-Region](#4g-networking-reliability-and-multi-region) | 9 | Infra, SRE, platform roles |
| [4H. Observability](#4h-observability) | 3 | Infra, SRE |
| [4I. Security and Privacy](#4i-security-and-privacy) | 4 | All, especially fintech |
| [4J. SpaceX and Tesla Specific](#4j-spacex-and-tesla-specific) | 8 | SpaceX, Tesla, automotive, IoT |
| [5. Tier 3 Niche and Bonus](#5-tier-3-niche-and-bonus) | 7 | Optional |
| [6. 12-Week Study Plan](#6-12-week-study-plan) | — | — |
| [7. Resources](#7-resources) | — | — |

---

## 0. Answer Framework

Use the same structure for every problem. Interviewers score the **process and trade-offs**, not just the final diagram.

| Step | Time (45 min) | What to do |
|:-----|:-------------:|:-----------|
| 1. Requirements | 5 min | Functional requirements (3–5 core features). Non-functional: scale, latency, availability vs consistency, durability. Explicitly state what is out of scope. |
| 2. Estimates | 3–5 min | DAU, QPS (avg and peak), read/write ratio, storage per year, bandwidth. Only do the math that changes design decisions. |
| 3. API | 3–5 min | Core endpoints or events (REST / gRPC / WebSocket), request and response shape, pagination, idempotency keys. |
| 4. Data Model | 3–5 min | Entities, access patterns, SQL vs NoSQL choice and why, partition key. |
| 5. High-Level Design | 10 min | Clients, LB, services, DBs, caches, queues. Walk through the main read and write paths. |
| 6. Deep Dives | 10–15 min | 2–3 hardest parts: hot keys, fan-out, consistency, failure handling. Let the interviewer steer. |
| 7. Wrap-up | 2–3 min | Bottlenecks, single points of failure, monitoring, what you would do at 10x scale. |

**Level expectations:**
- **L4 / Mid:** working end-to-end design, reasonable component choices.
- **L5 / Senior:** drives the conversation, explains trade-offs proactively, handles failures and scaling.
- **L6+ / Staff:** identifies the real problem, compares multiple architectures, covers operations, cost, migration and org impact.

---

## 1. Fundamentals

Learn these before the problems. Every design is a combination of them.

| # | Topic | What to know | Status |
|:-:|:------|:-------------|:------:|
| 1 | [Scaling basics](01_Fundamentals/01_Scaling%20basics/README.md) | Vertical vs horizontal scaling, stateless services, load balancing (L4 vs L7, algorithms) | ✅ |
| 2 | [Caching](01_Fundamentals/02_Caching/README.md) | Cache-aside, write-through, write-back, TTL, eviction (LRU/LFU), invalidation, cache stampede, hot keys | 📝 |
| 3 | [CDN](01_Fundamentals/03_CDN/README.md) | Push vs pull CDN, cache keys, purging, edge caching of dynamic content | 📝 |
| 4 | [Databases](01_Fundamentals/04_Databases/README.md) | SQL vs NoSQL, indexes (B-tree vs LSM-tree), transactions, isolation levels | 📝 |
| 5 | [Replication](01_Fundamentals/05_Replication/README.md) | Leader-follower, multi-leader, leaderless, sync vs async, replication lag, read-your-writes | 📝 |
| 6 | [Partitioning](01_Fundamentals/06_Partitioning/README.md) | Range vs hash sharding, consistent hashing, rebalancing, hot partitions | 📝 |
| 7 | [Consistency models](01_Fundamentals/07_Consistency%20models/README.md) | Strong, eventual, causal, linearizability, CAP and PACELC | 📝 |
| 8 | [Consensus](01_Fundamentals/08_Consensus/README.md) | Raft/Paxos basics, quorums, leader election, split brain, fencing tokens | 📝 |
| 9 | [Messaging](01_Fundamentals/09_Messaging/README.md) | Queues vs logs (SQS vs Kafka), at-most/at-least/exactly-once, ordering, DLQ, backpressure | 📝 |
| 10 | [Idempotency](01_Fundamentals/10_Idempotency/README.md) | Idempotency keys, deduplication, retries with exponential backoff and jitter | 📝 |
| 11 | [Distributed transactions](01_Fundamentals/11_Distributed%20transactions/README.md) | 2PC, saga (choreography vs orchestration), outbox pattern, CDC | 📝 |
| 12 | [Communication](01_Fundamentals/12_Communication/README.md) | REST, gRPC, GraphQL, WebSocket, SSE, long polling, webhooks | 📝 |
| 13 | [Reliability patterns](01_Fundamentals/13_Reliability%20patterns/README.md) | Timeouts, circuit breaker, bulkhead, rate limiting, graceful degradation | 📝 |
| 14 | [Storage types](01_Fundamentals/14_Storage%20types/README.md) | Block vs file vs object storage, blob + metadata split | 📝 |
| 15 | [Search basics](01_Fundamentals/15_Search%20basics/README.md) | Inverted index, tokenization, ranking, vector search (ANN, HNSW) | 📝 |
| 16 | [Observability basics](01_Fundamentals/16_Observability%20basics/README.md) | Metrics, logs, traces, SLI/SLO/error budgets | 📝 |

---

## 2. Back-of-the-Envelope Numbers

| Quantity | Approx value |
|:---------|:-------------|
| L1 cache / RAM reference | ~1 ns / ~100 ns |
| Read 1 MB sequentially from RAM | ~10 µs |
| SSD random read | ~100 µs |
| Round trip within a datacenter | ~0.5 ms |
| Read 1 MB sequentially from SSD | ~1 ms |
| Round trip across continents | ~100–150 ms |
| Seconds per day | ~86,400 ≈ 10^5 |
| 1M requests/day | ≈ 12 QPS |
| 100M requests/day | ≈ 1,200 QPS (peak ≈ 2–3x) |
| Single well-tuned DB node | ~1K–10K write QPS, more for reads |
| Single Redis node | ~100K+ ops/sec |
| Powers of 2 | 2^10 ≈ 1K, 2^20 ≈ 1M, 2^30 ≈ 1B, 2^40 ≈ 1T |

---

## 3. Tier 1 Core Classics

The most frequently asked problems. Know every one of these end-to-end.

| # | Topic | Level | Key aspects | Status |
|:-:|:------|:-----:|:------------|:------:|
| 1 | [Design a URL Shortener (TinyURL)](02_Tier%201%20Core%20Classic/01_Design%20a%20URL%20Shortener%20%28TinyURL%29/README.md) | Easy | ID generation (base62, counters, Snowflake), redirect latency, caching, analytics | 📝 |
| 2 | [Design a Rate Limiter / Abuse Protection](02_Tier%201%20Core%20Classic/02_Design%20a%20Rate%20Limiter%20or%20Abuse%20Protection/README.md) | Medium | Token bucket, sliding window, distributed counters in Redis, per-user and per-IP limits | 📝 |
| 3 | [Design a Distributed Cache](02_Tier%201%20Core%20Classic/03_Design%20a%20Distributed%20Cache/README.md) | Medium | Consistent hashing, eviction, replication, hot keys, stampede protection | 📝 |
| 4 | [Design a Unique ID Generator](02_Tier%201%20Core%20Classic/04_Design%20a%20Unique%20ID%20Generator/README.md) | Easy | Snowflake, UUID v7, ordering, clock skew | 📝 |
| 5 | [Design a Notification System (push, email, SMS)](02_Tier%201%20Core%20Classic/05_Design%20a%20Notification%20System%20%28push%2C%20email%2C%20SMS%29/README.md) | Medium | Fan-out, templates, user preferences, retries, dedup, provider failover | 📝 |
| 6 | [Design a Chat System (WhatsApp / Messenger)](02_Tier%201%20Core%20Classic/06_Design%20a%20Chat%20System%20%28WhatsApp%20or%20Messenger%29/README.md) | Hard | WebSocket gateways, message ordering, delivery receipts, offline sync, group chat, presence | 📝 |
| 7 | [Design a News Feed (Facebook / X)](02_Tier%201%20Core%20Classic/07_Design%20a%20News%20Feed%20%28Facebook%20or%20X%29/README.md) | Hard | Fan-out on write vs read, hybrid for celebrities, ranking, feed cache | 📝 |
| 8 | [Design Instagram](02_Tier%201%20Core%20Classic/08_Design%20Instagram/README.md) | Medium | Media upload, object storage, CDN, feed, stories with TTL | 📝 |
| 9 | [Design YouTube / Netflix](02_Tier%201%20Core%20Classic/09_Design%20YouTube%20or%20Netflix/README.md) | Hard | Upload pipeline, transcoding, adaptive bitrate (HLS/DASH), CDN, view counts | 📝 |
| 10 | [Design Dropbox / Google Drive](02_Tier%201%20Core%20Classic/10_Design%20Dropbox%20or%20Google%20Drive/README.md) | Hard | Chunking, deduplication, sync conflicts, metadata service, notifications | 📝 |
| 11 | [Design Uber / Ride-Sharing](02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.md) | Hard | Location updates, geo index (geohash, quadtree, H3), matching, trip state machine | 📝 |
| 12 | [Design Yelp / Proximity Search](02_Tier%201%20Core%20Classic/12_Design%20Yelp%20or%20Proximity%20Search/README.md) | Medium | Geospatial indexing, read-heavy caching, ranking by distance and rating | 📝 |
| 13 | [Design Ticketmaster / Hotel Booking](02_Tier%201%20Core%20Classic/13_Design%20Ticketmaster%20or%20Hotel%20Booking/README.md) | Hard | Seat reservation with holds, double-booking prevention, virtual waiting queue, flash traffic | 📝 |
| 14 | [Design a Web Crawler](02_Tier%201%20Core%20Classic/14_Design%20a%20Web%20Crawler/README.md) | Medium | URL frontier, politeness, dedup (Bloom filter, simhash), robots.txt, distributed workers | 📝 |
| 15 | [Design Typeahead / Search Autocomplete](02_Tier%201%20Core%20Classic/15_Design%20Typeahead%20or%20Search%20Autocomplete/README.md) | Medium | Trie or prefix index, top-K per prefix, offline aggregation, personalization | 📝 |
| 16 | [Design Top-K / Leaderboard / Trending](02_Tier%201%20Core%20Classic/16_Design%20Top-K%20or%20Leaderboard%20or%20Trending/README.md) | Medium | Count-min sketch, heavy hitters, sliding windows, Redis sorted sets | 📝 |
| 17 | [Design an Ad Click Aggregator](02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md) | Hard | Stream processing, exactly-once counting, late events, reconciliation with batch | 📝 |
| 18 | [Design a Distributed Message Queue (Kafka-like)](02_Tier%201%20Core%20Classic/18_Design%20a%20Distributed%20Message%20Queue%20%28Kafka-like%29/README.md) | Hard | Partitioned log, consumer groups, offsets, replication (ISR), retention | 📝 |
| 19 | [Design a Distributed Key-Value Store (Dynamo-like)](02_Tier%201%20Core%20Classic/19_Design%20a%20Distributed%20Key-Value%20Store%20%28Dynamo-like%29/README.md) | Hard | Consistent hashing, quorums, vector clocks, hinted handoff, anti-entropy (Merkle trees) | 📝 |
| 20 | [Design an Idempotent Payment System (Stripe-like)](02_Tier%201%20Core%20Classic/20_Design%20an%20Idempotent%20Payment%20System%20%28Stripe-like%29/README.md) | Hard | Idempotency keys, state machine, double-entry ledger, reconciliation, PSP integration | 📝 |

---

## 4. Tier 2 Domain Tracks

Choose 2–4 tracks based on your target company and role.

### 4A. Collaboration and Real-Time Sync

| # | Topic | Level | Key aspects | Status |
|:-:|:------|:-----:|:------------|:------:|
| 1 | [Design Google Docs (real-time collaborative editing)](03_Tier%202%20Domain%20Tracks/A.%20Collaboration%20and%20Real-Time%20Sync/01_Design%20Google%20Docs%20%28real-time%20collaborative%20editing%29/README.md) | Advanced | OT vs CRDT (Yjs, Automerge), cursors and presence, offline edits, snapshots, version history and merge | 📝 |
| 2 | [Design a Collaborative Spreadsheet (Google Sheets)](03_Tier%202%20Domain%20Tracks/A.%20Collaboration%20and%20Real-Time%20Sync/02_Design%20a%20Collaborative%20Spreadsheet%20%28Google%20Sheets%29/README.md) | Hard | Cell-level conflicts, formula dependency graph, recalculation, sync | 📝 |
| 3 | [Design a Live Comments / Reactions System](03_Tier%202%20Domain%20Tracks/A.%20Collaboration%20and%20Real-Time%20Sync/03_Design%20a%20Live%20Comments%20or%20Reactions%20System/README.md) | Medium | Threaded replies, real-time push, fan-out for viral posts, sampling reactions | 📝 |
| 4 | [Design a Multiplayer Game Backend](03_Tier%202%20Domain%20Tracks/A.%20Collaboration%20and%20Real-Time%20Sync/04_Design%20a%20Multiplayer%20Game%20Backend/README.md) | Hard | Authoritative server, tick model, lag compensation, matchmaking, anti-cheat | 📝 |
| 5 | [Design a Presence and Typing Indicator Service](03_Tier%202%20Domain%20Tracks/A.%20Collaboration%20and%20Real-Time%20Sync/05_Design%20a%20Presence%20and%20Typing%20Indicator%20Service/README.md) | Medium | Heartbeats, TTL, pub/sub fan-out, scaling to millions of connections | 📝 |

### 4B. Consumer-Scale Social and Media

| # | Topic | Level | Key aspects | Status |
|:-:|:------|:-----:|:------------|:------:|
| 1 | [Design a TikTok-Style Video Feed](03_Tier%202%20Domain%20Tracks/B.%20Consumer-Scale%20Social%20and%20Media/01_Design%20a%20TikTok-Style%20Video%20Feed/README.md) | Hard | Candidate generation, ML ranking, prefetching, cold start, CDN | 📝 |
| 2 | [Design Live Streaming with Real-Time Reactions (Twitch / TikTok Live)](03_Tier%202%20Domain%20Tracks/B.%20Consumer-Scale%20Social%20and%20Media/02_Design%20Live%20Streaming%20with%20Real-Time%20Reactions%20%28Twitch%20or%20TikTok%20Live%29/README.md) | Hard | Ingest, low-latency delivery (<2 s), chat fan-out to millions, backpressure | 📝 |
| 3 | [Design a Social Graph Storage (Meta TAO-like)](03_Tier%202%20Domain%20Tracks/B.%20Consumer-Scale%20Social%20and%20Media/03_Design%20a%20Social%20Graph%20Storage%20%28Meta%20TAO-like%29/README.md) | Hard | Graph model on sharded stores, caching tiers, friends-of-friends queries | 📝 |
| 4 | [Design a Global User Profile Service](03_Tier%202%20Domain%20Tracks/B.%20Consumer-Scale%20Social%20and%20Media/04_Design%20a%20Global%20User%20Profile%20Service/README.md) | Medium | Multi-region replication, read-your-writes, data residency | 📝 |
| 5 | [Design a Multi-Region Active-Active News Feed](03_Tier%202%20Domain%20Tracks/B.%20Consumer-Scale%20Social%20and%20Media/05_Design%20a%20Multi-Region%20Active-Active%20News%20Feed/README.md) | Advanced | Extension of Tier 1 feed: cross-region replication, conflict handling, failover | 📝 |
| 6 | [Design a Photo / Media Processing Pipeline](03_Tier%202%20Domain%20Tracks/B.%20Consumer-Scale%20Social%20and%20Media/06_Design%20a%20Photo%20or%20Media%20Processing%20Pipeline/README.md) | Medium | Async processing, thumbnails, content moderation, dedup | 📝 |

### 4C. Distributed Storage and Databases

| # | Topic | Level | Key aspects | Status |
|:-:|:------|:-----:|:------------|:------:|
| 1 | [Design Blob / Object Storage (S3-like)](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md) | Hard | Metadata vs data plane, erasure coding, durability (11 nines), geo-replication | 📝 |
| 2 | [Design a Distributed Lock / Coordination Service (Chubby / ZooKeeper)](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md) | Hard | Consensus, leader election, leases, watches, fencing tokens | 📝 |
| 3 | [Design a Sharded SQL Database with Online Resharding (Vitess-like)](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/03_Design%20a%20Sharded%20SQL%20Database%20with%20Online%20Resharding%20%28Vitess-like%29/README.md) | Hard | Query routing, zero-downtime migrations, cross-shard queries | 📝 |
| 4 | [Design a Wide-Column Database (Cassandra / Bigtable)](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md) | Hard | LSM trees, SSTables, compaction, tunable consistency | 📝 |
| 5 | [Design a Distributed File System (GFS / HDFS)](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/05_Design%20a%20Distributed%20File%20System%20%28GFS%20or%20HDFS%29/README.md) | Hard | Chunk servers, master metadata, replication, failure recovery | 📝 |
| 6 | [Design Time-Series Storage for Billions of Events/sec](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md) | Advanced | Compression (Gorilla), downsampling, retention tiers, high-cardinality | 📝 |
| 7 | [Design a Multi-Region Conflict-Free Replication System](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/07_Design%20a%20Multi-Region%20Conflict-Free%20Replication%20System/README.md) | Advanced | CRDTs, version vectors, causal consistency, convergence | 📝 |

### 4D. E-commerce, Fintech and Mission-Critical

| # | Topic | Level | Key aspects | Status |
|:-:|:------|:-----:|:------------|:------:|
| 1 | [Design an E-commerce Platform (Amazon / Shopify)](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/01_Design%20an%20E-commerce%20Platform%20%28Amazon%20or%20Shopify%29/README.md) | Medium | Catalog, cart, checkout, order workflow, search | 📝 |
| 2 | [Design a Shopping Cart Service](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/02_Design%20a%20Shopping%20Cart%20Service/README.md) | Medium | Guest vs logged-in carts, merging, availability over consistency | 📝 |
| 3 | [Design an Inventory Consistency System](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/03_Design%20an%20Inventory%20Consistency%20System/README.md) | Hard | Reservations, overselling prevention, sagas, flash sales | 📝 |
| 4 | [Design a Double-Entry Ledger / Wallet](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/04_Design%20a%20Double-Entry%20Ledger%20or%20Wallet/README.md) | Hard | Immutable entries, balances, strong consistency, audit, reconciliation | 📝 |
| 5 | [Design a Real-Time Fraud Detection System](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/05_Design%20a%20Real-Time%20Fraud%20Detection%20System/README.md) | Hard | Streaming features, low-latency ML scoring, rules engine, feedback loop | 📝 |
| 6 | [Design an Auction System (eBay)](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/06_Design%20an%20Auction%20System%20%28eBay%29/README.md) | Hard | Bid ordering, concurrency, auction close, anti-sniping | 📝 |
| 7 | [Design an Ad Auction / Real-Time Bidding System](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/07_Design%20an%20Ad%20Auction%20or%20Real-Time%20Bidding%20System/README.md) | Advanced | <50–100 ms budget, bid requests fan-out, budget pacing | 📝 |

### 4E. AI, LLM and ML Infrastructure

The fastest-growing interview category for 2026–2027.

| # | Topic | Level | Key aspects | Status |
|:-:|:------|:-----:|:------------|:------:|
| 1 | [Design a ChatGPT-like LLM Serving System](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md) | Hard | Token streaming, continuous batching, KV cache, GPU scheduling, cost per token | 📝 |
| 2 | [Design an LLM Gateway / Router](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/02_Design%20an%20LLM%20Gateway%20or%20Router/README.md) | Medium | Multi-provider routing, fallbacks, rate limits, semantic caching, cost tracking | 📝 |
| 3 | [Design a RAG Pipeline](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/03_Design%20a%20RAG%20Pipeline/README.md) | Hard | Chunking, embeddings, hybrid retrieval, reranking, context management, freshness | 📝 |
| 4 | [Design an Agentic AI System](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/04_Design%20an%20Agentic%20AI%20System/README.md) | Hard | Tool calling, multi-step orchestration, memory, sandboxing, guardrails, observability | 📝 |
| 5 | [Design a Vector Database / Embedding Store](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/05_Design%20a%20Vector%20Database%20or%20Embedding%20Store/README.md) | Advanced | HNSW / IVF indexes, filtering, sharding, hybrid search, updates | 📝 |
| 6 | [Design an LLM Evaluation and Guardrails Platform](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.md) | Medium | Offline evals, online monitoring, safety filters, regression detection | 📝 |
| 7 | [Design a Recommendation System (Netflix / Amazon)](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/07_Design%20a%20Recommendation%20System%20%28Netflix%20or%20Amazon%29/README.md) | Hard | Retrieval (two-tower), ranking, re-ranking, real-time feedback, A/B tests | 📝 |
| 8 | [Design a Feature Store](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/08_Design%20a%20Feature%20Store/README.md) | Advanced | Offline/online consistency, point-in-time correctness, low-latency serving | 📝 |
| 9 | [Design a Real-Time ML Inference Service (10M RPS, <10 ms)](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.md) | Advanced | Model serving, batching, quantization, autoscaling GPUs | 📝 |
| 10 | [Design an LLM Fine-Tuning and Training Platform](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/10_Design%20an%20LLM%20Fine-Tuning%20and%20Training%20Platform/README.md) | Advanced | Distributed training, checkpointing, job scheduling, dataset versioning | 📝 |
| 11 | [Design a GPU Cluster Orchestration System](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md) | Advanced | Gang scheduling, multi-tenancy, preemption, utilization | 📝 |

### 4F. Data Processing and Distributed Compute

| # | Topic | Level | Key aspects | Status |
|:-:|:------|:-----:|:------------|:------:|
| 1 | [Design a Stream Processing Pipeline (Flink-like)](03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md) | Advanced | Windowing, watermarks, state, checkpointing, exactly-once | 📝 |
| 2 | [Design a Batch Compute Engine (MapReduce / Spark)](03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md) | Advanced | DAG execution, shuffle, data locality, fault recovery | 📝 |
| 3 | [Design a Distributed Job Scheduler (cron at scale)](03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/03_Design%20a%20Distributed%20Job%20Scheduler%20%28cron%20at%20scale%29/README.md) | Hard | Priorities, fairness, preemption, exactly-once triggering, retries | 📝 |
| 4 | [Design a Workflow Orchestration System (Airflow / Temporal)](03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/04_Design%20a%20Workflow%20Orchestration%20System%20%28Airflow%20or%20Temporal%29/README.md) | Medium | DAGs, durable execution, retries, backfills | 📝 |
| 5 | [Design a Real-Time Clickstream Analytics System](03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md) | Medium | Event ingestion, aggregation, OLAP storage, dashboards | 📝 |
| 6 | [Design an Autoscaling System](03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/06_Design%20an%20Autoscaling%20System/README.md) | Hard | Metrics-based and predictive scaling, cooldowns, oscillation | 📝 |

### 4G. Networking, Reliability and Multi-Region

| # | Topic | Level | Key aspects | Status |
|:-:|:------|:-----:|:------------|:------:|
| 1 | [Design an API Gateway](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/01_Design%20an%20API%20Gateway/README.md) | Medium | AuthN/AuthZ, rate limits, routing, quotas, observability | 📝 |
| 2 | [Design a Global Load Balancing System](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/02_Design%20a%20Global%20Load%20Balancing%20System/README.md) | Hard | GeoDNS, Anycast, health checks, latency-based routing, failover | 📝 |
| 3 | [Design a CDN with Edge Compute](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/03_Design%20a%20CDN%20with%20Edge%20Compute/README.md) | Hard | Cache hierarchy, purging, edge functions, TLS termination | 📝 |
| 4 | [Design a Service Discovery System](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/04_Design%20a%20Service%20Discovery%20System/README.md) | Medium | Registry, health checks, client vs server-side discovery | 📝 |
| 5 | [Design a Disaster Recovery Strategy](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md) | Advanced | RPO/RTO, backups, active-active vs active-passive, failover drills | 📝 |
| 6 | [Design a Zero-Downtime Deployment System](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md) | Medium | Blue-green, canary, rollback, schema migrations | 📝 |
| 7 | [Design a Feature Flag and A/B Testing Platform](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md) | Medium | Targeting, consistent bucketing, low-latency evaluation, statistics | 📝 |
| 8 | [Design a Multi-Tenant SaaS Platform](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md) | Advanced | Isolation models, noisy neighbors, quotas, per-tenant data | 📝 |
| 9 | [Design a Serverless / Edge Compute Platform](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/09_Design%20a%20Serverless%20or%20Edge%20Compute%20Platform/README.md) | Advanced | Isolation (V8 isolates, microVMs), cold starts, placement | 📝 |

### 4H. Observability

| # | Topic | Level | Key aspects | Status |
|:-:|:------|:-----:|:------------|:------:|
| 1 | [Design a Metrics and Alerting System](03_Tier%202%20Domain%20Tracks/H.%20Observability/01_Design%20a%20Metrics%20and%20Alerting%20System/README.md) | Medium | Time-series DB, aggregation, cardinality, alert routing | 📝 |
| 2 | [Design a Log Aggregation Pipeline](03_Tier%202%20Domain%20Tracks/H.%20Observability/02_Design%20a%20Log%20Aggregation%20Pipeline/README.md) | Medium | Shippers, indexing, storage tiers, query engine | 📝 |
| 3 | [Design a Distributed Tracing System](03_Tier%202%20Domain%20Tracks/H.%20Observability/03_Design%20a%20Distributed%20Tracing%20System/README.md) | Medium | Context propagation, sampling, span storage (OpenTelemetry) | 📝 |

### 4I. Security and Privacy

| # | Topic | Level | Key aspects | Status |
|:-:|:------|:-----:|:------------|:------:|
| 1 | [Design an Authentication and Authorization System](03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/01_Design%20an%20Authentication%20and%20Authorization%20System/README.md) | Hard | OAuth2, OIDC, sessions vs tokens, RBAC/ABAC, token revocation | 📝 |
| 2 | [Design a Secrets Management System (Vault-like)](03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/02_Design%20a%20Secrets%20Management%20System%20%28Vault-like%29/README.md) | Hard | Encryption, key rotation, dynamic secrets, audit logs | 📝 |
| 3 | [Design Privacy-Aware User Data Storage](03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/03_Design%20Privacy-Aware%20User%20Data%20Storage/README.md) | Advanced | Encryption at rest, access logs, GDPR deletion, data residency | 📝 |
| 4 | [Design a Data Anonymization / Differential Privacy Pipeline](03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/04_Design%20a%20Data%20Anonymization%20or%20Differential%20Privacy%20Pipeline/README.md) | Advanced | k-anonymity, differential privacy budgets, compliance | 📝 |

### 4J. SpaceX and Tesla Specific

| # | Topic | Level | Key aspects | Status |
|:-:|:------|:-----:|:------------|:------:|
| 1 | [Design a Telemetry Pipeline for Millions of Sensors](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md) | Advanced | High-throughput ingest, compression, anomaly detection, storage tiers | 📝 |
| 2 | [Design an OTA Update System for a Vehicle Fleet](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md) | Advanced | Delta updates, staged rollout, atomic install, rollback safety | 📝 |
| 3 | [Design a Fleet Management System](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/03_Design%20a%20Fleet%20Management%20System/README.md) | Hard | Vehicle tracking, routing, charging, remote commands | 📝 |
| 4 | [Design a Charging Station Network (Superchargers)](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/04_Design%20a%20Charging%20Station%20Network%20%28Superchargers%29/README.md) | Medium | Availability, reservations, load balancing, payments | 📝 |
| 5 | [Design a Safety-Critical Real-Time Control System](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md) | Hard | Redundancy, voting (triple modular), determinism, fault tolerance | 📝 |
| 6 | [Design Edge AI Inference on Vehicles / Satellites](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/06_Design%20Edge%20AI%20Inference%20on%20Vehicles%20or%20Satellites/README.md) | Advanced | On-device models, latency budgets, cloud fallback, model versioning | 📝 |
| 7 | [Design a Model Update and Versioning System for Edge Devices](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/07_Design%20a%20Model%20Update%20and%20Versioning%20System%20for%20Edge%20Devices/README.md) | Advanced | Versioning, compatibility, canary on fleet, rollback | 📝 |
| 8 | [Design Satellite Constellation Management (Starlink-like)](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/08_Design%20Satellite%20Constellation%20Management%20%28Starlink-like%29/README.md) | Advanced | Dynamic routing, inter-satellite links, handoffs, ground stations | 📝 |

---

## 5. Tier 3 Niche and Bonus

Rarely asked in general SWE interviews. Study them only for specialized infra roles or after finishing Tier 1–2.

| # | Topic | Level | Key aspects | Status |
|:-:|:------|:-----:|:------------|:------:|
| 1 | [Design Google Search (full engine)](04_Tier%203%20Niche%20and%20Bonus/01_Design%20Google%20Search%20%28full%20engine%29/README.md) | Advanced | Crawl, index, rank, serve at web scale | 📝 |
| 2 | [Design a Columnar Analytics Database (BigQuery-like)](04_Tier%203%20Niche%20and%20Bonus/02_Design%20a%20Columnar%20Analytics%20Database%20%28BigQuery-like%29/README.md) | Advanced | Columnar formats, vectorized execution, partition pruning | 📝 |
| 3 | [Design a Data Lakehouse (Iceberg / Delta Lake)](04_Tier%203%20Niche%20and%20Bonus/03_Design%20a%20Data%20Lakehouse%20%28Iceberg%20or%20Delta%20Lake%29/README.md) | Advanced | ACID on object storage, time travel, schema evolution | 📝 |
| 4 | [Design a Log-as-Database Architecture](04_Tier%203%20Niche%20and%20Bonus/04_Design%20a%20Log-as-Database%20Architecture/README.md) | Advanced | Event sourcing, materialized views, replay | 📝 |
| 5 | [Design a High-Performance Computing Cluster](04_Tier%203%20Niche%20and%20Bonus/05_Design%20a%20High-Performance%20Computing%20Cluster/README.md) | Advanced | MPI, low-latency interconnects, job placement | 📝 |
| 6 | [Design a Virtualization System](04_Tier%203%20Niche%20and%20Bonus/06_Design%20a%20Virtualization%20System/README.md) | Advanced | Hypervisors, VM scheduling, live migration | 📝 |
| 7 | [Design a Hybrid Cloud Infrastructure](04_Tier%203%20Niche%20and%20Bonus/07_Design%20a%20Hybrid%20Cloud%20Infrastructure/README.md) | Advanced | On-prem and cloud sync, networking, identity federation | 📝 |

---

## 6. 12-Week Study Plan

| Weeks | Focus | Output |
|:-----:|:------|:-------|
| 1–2 | Answer Framework + Fundamentals 1–8 | Notes for each fundamental, estimation practice |
| 3 | Fundamentals 9–16 | Notes, 2 easy problems (URL Shortener, ID Generator) |
| 4–6 | Tier 1 problems 2–12 | 3–4 problems per week, 1 mock interview per week |
| 7–8 | Tier 1 problems 13–20 | 4 problems per week, 1–2 mocks per week |
| 9–10 | Tier 2 tracks for your target company | 2 tracks, 4–6 problems, 2 mocks per week |
| 11 | AI/LLM track (4E) | LLM serving, RAG, agentic AI, recommendations |
| 12 | Review and mocks | 3–4 full mock interviews, revisit weak topics |

**Per-problem template.** Save one file per problem with these sections: requirements, estimates, API, data model, diagram, 2–3 deep dives, trade-offs, failure scenarios, what changes at 10x.

**Rule:** a problem is ✅ only when you can explain it out loud in 45 minutes without notes.

---

## 7. Resources

**Books**
- *Designing Data-Intensive Applications*, Martin Kleppmann
- *System Design Interview*, Vol. 1 and 2, Alex Xu
- *Machine Learning System Design Interview*, Ali Aminian and Alex Xu
- *Database Internals*, Alex Petrov

**Courses and practice**
- ByteByteGo
- Hello Interview (guides and mock interviews)
- Grokking the System Design Interview
- Peer mock interviews (Pramp, interviewing.io, friends)

**Classic papers**
- Google: GFS, MapReduce, Bigtable, Chubby, Spanner
- Amazon: Dynamo
- Raft (*In Search of an Understandable Consensus Algorithm*)
- Kafka (LinkedIn)
- Facebook: TAO, Memcache at scale

**Engineering blogs**
- Meta, Netflix, Uber, Discord, Stripe, Cloudflare, Airbnb, Pinterest, LinkedIn engineering blogs
