**English** | [Русский](README.ru.md)

# Tier 2 · 4G · 03. A CDN with Edge Compute

> **Level:** Hard · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** a PoP from the inside, distributing the cache within a PoP via consistent hashing, the cache hierarchy and the origin shield, request collapsing, eviction and cache admission, large files and range requests, worldwide purges within seconds and tags, TLS for millions of domains, edge functions (isolates versus containers), data at the edge, configuration and multi-tenancy, protection and logs
> **Builds on:** [03-cdn](../../../01_Fundamentals/03_CDN/README.md#5-request-path-hit-miss-and-origin-shield) (the basics: the cache key, TTL, [purging](../../../01_Fundamentals/03_CDN/README.md#8-purging-and-invalidation), [dynamic content at the edge](../../../01_Fundamentals/03_CDN/README.md#9-dynamic-content-at-the-edge)), [Tier 2 · 4G · 02 Global LB](../02_Design%20a%20Global%20Load%20Balancing%20System/README.md#8-deep-dive-2-anycast), [Tier 1 · 03 Distributed Cache](../../../02_Tier%201%20Core%20Classic/03_Design%20a%20Distributed%20Cache/README.md), [Tier 2 · 4B · 06 Media Pipeline](../../B.%20Consumer-Scale%20Social%20and%20Media/06_Design%20a%20Photo%20or%20Media%20Processing%20Pipeline/README.md), [02-caching](../../../01_Fundamentals/02_Caching/README.md)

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
4. [API and Configuration](#4-api-and-configuration)
5. [Data Model](#5-data-model)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: How a PoP Is Built](#7-deep-dive-1-how-a-pop-is-built)
8. [Deep Dive 2: The Cache Hierarchy and Request Collapsing](#8-deep-dive-2-the-cache-hierarchy-and-request-collapsing)
9. [Deep Dive 3: Eviction, Admission and Large Files](#9-deep-dive-3-eviction-admission-and-large-files)
10. [Deep Dive 4: Purging Worldwide](#10-deep-dive-4-purging-worldwide)
11. [Deep Dive 5: TLS for Millions of Domains](#11-deep-dive-5-tls-for-millions-of-domains)
12. [Deep Dive 6: Edge Functions](#12-deep-dive-6-edge-functions)
13. [Deep Dive 7: Data at the Edge](#13-deep-dive-7-data-at-the-edge)
14. [Deep Dive 8: Configuration, Multi-Tenancy, Protection and Logs](#14-deep-dive-8-configuration-multi-tenancy-protection-and-logs)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In the fundamentals topic [03-cdn](../../../01_Fundamentals/03_CDN/README.md) we looked at a CDN through a customer's eyes: how to configure the cache key, TTLs, purging. Here you need to **build the CDN itself**: hundreds of points of presence around the world, thousands of servers, tens of terabits per second, millions of customer domains with their own certificates — and a platform where customers run **their own code** at the network edge, milliseconds from the user.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Distributed caching | Consistent hashing within a PoP, the hierarchy |
| Protecting the origin | Request collapsing, the origin shield |
| Cache algorithms | Eviction, admission, "one-hit wonders" |
| Global propagation | Purging within seconds worldwide |
| Security at scale | Millions of certificates, key storage |
| Isolating untrusted code | Edge functions in isolates |
| Consistency at the edge | A global KV store with eventual consistency |

> [!TIP]
> A CDN's main metric is **the hit ratio**, but what you should watch is **the load on the origin**: at 20M requests/s, the difference between a 95% and a 98% hit ratio is 1M versus 400,000 requests/s to origins — 2.5×. Every percent of hit ratio near the top of the scale is very valuable.

---

## 1. Problem Statement

> 🎤 "Design a CDN for thousands of customers (websites, video, APIs, software downloads): 200 points of presence, caching static and partly dynamic content, cache purging, TLS for customers' domains, plus an edge functions platform where customers run their own code at the edge."

**Scenarios:**

```
A product image: the first request in Warsaw → the origin; the next million requests — from the Warsaw PoP
A game release: a 10 GB file, a million downloads in an hour → the origin mustn't receive a million requests
A customer changed a price: purge the product page in all 200 PoPs within 2 seconds
A customer's edge function: an A/B test and header personalization right in the PoP, without going to the origin
A million customer domains with HTTPS
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| API and data | 4 min |
| High-level design | 5 min |
| Deep dives | 27 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Scale? | ~200 PoPs, a peak of ~50 Tbps egress, ~20M requests/s | Hundreds of servers in large PoPs |
| Content? | Small objects (pages, images, APIs), large ones (video, software downloads) | Different storage strategies |
| Customers? | Thousands, some with millions of domains (website platforms) | Multi-tenancy, TLS at scale |
| Purging? | By URL, by tag, by prefix; within seconds worldwide | Globally broadcasting commands |
| Edge functions? | Yes: customer code (JS/WASM), milliseconds per request | Isolation, cold starts |
| Data at the edge? | Key-value for configuration and sessions | Global replication |
| Protection? | DDoS, WAF, bots | Absorption at the edge |

### Functional requirements

1. Caching per the customer's rules (the cache key, TTLs, headers).
2. A cache hierarchy and origin protection.
3. Purging by URL, tag or prefix — globally.
4. HTTPS for customers' domains (their own certificates or ones issued by the CDN).
5. Edge functions: modifying requests and responses, generating responses.
6. A key-value store at the edge.
7. Logs and analytics for customers.
8. Protection: DDoS, WAF, rate limits.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Hit ratio | As high as possible (95%+ for static content) | Origin load and latency |
| Hit latency | Single-digit milliseconds in the PoP | A CDN's core promise |
| Purging | Seconds worldwide | Updating content |
| Availability | A PoP failure goes unnoticed | Anycast, redirection |
| Isolation | One customer doesn't affect others | Multi-tenancy |
| Security | TLS keys are protected, customer code is isolated | Trust |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Egress:            50 Tbps at peak ≈ 6.25 TB/s
Requests:          20M/s
A large PoP:       a server delivers ~100 Gbps → a 2 Tbps PoP needs ~20+ servers, with headroom — tens to hundreds
Server storage:    hundreds of GB of RAM + tens of TB of SSD

Hit ratio and origins:
  a 95% hit ratio → 20M × 5% = 1M requests/s to origins
  a 98% hit ratio → 20M × 2% = 400,000/s → 2.5× less

Configuration:     thousands of customers × rules, millions of domains and certificates
Purges:            thousands per second at peak (website platforms purge constantly)
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Egress is the main resource | Servers with fast NICs, serving from RAM and SSD |
| Every percent of hit ratio matters | A hierarchy, request collapsing, good eviction |
| Millions of certificates | A store for certificates and keys, with lazy loading |
| Thousands of purges per second | Efficient broadcasting and application |

---

## 4. API and Configuration

⏱️ 2 min

```yaml
kind: CdnProperty
domains: [static.shop.example, shop.example]
origin: { host: origin.shop.example, shield: eu-central }
cache:
  rules:
    - match: "/assets/*"
      ttl: 365d                         # files with a hash in the name
      cacheKey: { ignoreQuery: true }
    - match: "/products/*"
      ttl: 10m
      staleWhileRevalidate: 60s
      tags: from_header(Surrogate-Key)  # tags for purging
tls: { certificate: managed }           # the CDN issues and renews it
edgeFunctions:
  - route: "/*"
    script: ab-test-and-headers@v12
```

```http
POST /v1/purge   { "tags": ["product-81"] }          → purge every object with the tag
POST /v1/purge   { "urls": ["https://shop.example/products/81"], "soft": true }
```

---

## 5. Data Model

⏱️ 2 min

| Data | Where | Why |
|:-----|:------|:----|
| Cached objects | The RAM and SSDs of PoP servers | Serving |
| The cache index (key → location, metadata, tags, expiry) | Server memory | Fast lookups |
| Customer configuration (rules, domains) | The control plane → a copy in every PoP | Applying it at the edge |
| Certificates and keys | A secure store, cached in PoPs | TLS |
| Edge function code | An artifact store → cached in PoPs | Running at the edge |
| Edge KV | A central store + replicas in PoPs | Data for functions |
| Request logs | A stream into central analytics | Customer reports, billing |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    U["👤 User"] -->|"Anycast"| POP["📍 A PoP (edge)"]

    subgraph POPIN["Inside a PoP"]
        L4["⚖️ L4: ECMP"] --> FE["🔐 Frontends: TLS,<br/>WAF, edge functions"]
        FE -->|"consistent hashing<br/>on the cache key"| CS["💾 Cache servers<br/>RAM + SSD"]
    end
    POP --- L4
    CS -->|"a miss"| REG["🏢 The regional tier<br/>/ origin shield"]
    REG -->|"a miss"| ORIGIN["🏛️ The customer's origin"]

    CP["🧭 Control plane:<br/>configuration, certificates,<br/>function code, purges"] -->|"broadcast"| POP
    KV[("🗂️ Edge KV<br/>central + replicas")] --> FE
    POP -->|"logs"| LOGS["📊 Analytics and billing"]
```

🗣️ "Key decisions:
- **entry** via Anycast to the nearest PoP (see [global load balancing](../02_Design%20a%20Global%20Load%20Balancing%20System/README.md#8-deep-dive-2-anycast));
- **inside a PoP**: L4 spreads connections across frontends; frontends terminate TLS, apply the WAF and edge functions, and send the request for the object to **the cache server that owns the key** (consistent hashing) — an object is stored in the PoP once, not on every server;
- **a miss** goes to **the regional tier / origin shield**, and only then to the origin;
- **the control plane** pushes configuration, certificates, function code and purge commands to every PoP."

---

## 7. Deep Dive 1: How a PoP Is Built

> 🎤 "A PoP has 100 servers. If a request lands on a random server, what happens to the cache?"

### The problem

```
100 servers, a request → a random server:
  a popular image is fetched from the origin 100 times (once per server)
  and stored in 100 copies → the PoP's useful cache size = one server's size ❌
```

### The solution: two tiers within a PoP

| Tier | What it does |
|:-----|:-------------|
| **A frontend** (any server, via L4/ECMP) | TLS, parsing the request, the customer's rules, the WAF, edge functions |
| **The key's owner** (via consistent hashing on the cache key) | Stores the object and serves it to the frontend or directly |

```
Frontend 17 received a request for /img/81.jpg → hash(key) → the owner is server 42
Server 42: it's in the cache → serve it; it isn't → request it from the tier above, store it, serve it
The PoP's useful cache size = the sum of every server's size
```

| Decision | Why |
|:---------|:----|
| Consistent hashing | A server failure moves only its share of keys |
| **Hot objects on many servers** | One key with enormous traffic mustn't bottleneck on one server: replicate a popular object to several owners, or cache it in the frontends' RAM |
| Often the frontend and the cache are the same server in different roles | Using every resource |

> [!IMPORTANT]
> **Senior+ signal:** notice that without distributing keys within the PoP, the PoP's effective cache equals one server's cache — and at the same time, that the hottest objects must be **replicated**, otherwise their owner becomes a bottleneck.

---

## 8. Deep Dive 2: The Cache Hierarchy and Request Collapsing

> 🎤 "A new version of a game is out — a 10 GB file. A million users start downloading within one minute. What does the origin see?"

### The hierarchy

```
User → an edge PoP (200 locations)
     → a regional cache / the origin shield (a few locations)
     → the customer's origin

Without a hierarchy: a miss in each of 200 PoPs → 200 requests to the origin per object
With an origin shield: 200 PoPs ask one shield → the origin sees 1 request per object
```

| Tier | Characteristic |
|:-----|:---------------|
| Edge | Closer to the user, smaller, hot objects |
| Regional | Larger, the "long tail" |
| **The origin shield** | A single point in front of the customer's origin (close to it); collects every PoP's misses |

📘 More on the request path and the origin shield from the customer's side in [03-cdn](../../../01_Fundamentals/03_CDN/README.md#5-request-path-hit-miss-and-origin-shield).

### Request collapsing

```
Without collapsing:
  10,000 concurrent requests in one PoP for an object that isn't cached yet
  → 10,000 requests up the hierarchy ❌ (a miss stampede)

With request collapsing:
  the first request goes up; the other 9,999 wait for that same response
  → 1 request up; the response is served to everyone
```

| Decision | Why |
|:---------|:----|
| Collapsing at every tier (edge, regional, shield) | A miss stampede doesn't reach the origin |
| **Streaming** to the waiting requests as data arrives | Waiters don't wait for the full 10 GB download |
| `stale-while-revalidate` | Serve the stale copy immediately while refreshing in the background — no spikes when a TTL expires |
| `stale-if-error` | The origin is down — serve stale content |
| Prefetching | For announced releases — distribute to the PoPs in advance |

---

## 9. Deep Dive 3: Eviction, Admission and Large Files

> 🎤 "The cache is full. What do you evict?"

### Eviction and admission

| Approach | Characteristic |
|:---------|:---------------|
| LRU | Simple; but a scan of rare objects (a bot crawl) evicts popular ones |
| LFU | Remembers popularity; slow to forget old items |
| **An admission policy** (e.g. TinyLFU) | A new object enters the cache only if it's likely more popular than the one being evicted — frequencies are tracked with a compact approximate counter |
| **Don't cache on the first request** | Most objects are requested once ("one-hit wonders") — admitting from the second request saves space and SSD writes |

📘 On a CDN, a large share of objects are requested just once. Writing each of them to SSD evicts useful objects and wears out the disks. So **admission** (what to let into the cache) matters as much as eviction (what to throw out).

### Storage tiers within a server

| Tier | What it holds |
|:-----|:--------------|
| RAM | The hottest small objects |
| SSD | The bulk |
| HDD (sometimes) | The long tail of large files in regional tiers |

### Large files and range requests

| Problem | Solution |
|:--------|:---------|
| A 10 GB file in one server's cache, whole | **Splitting into chunks** (e.g. 2 MB each); each chunk is a separate key, distributed across the PoP's servers |
| A range request `Range: bytes=…` (resuming downloads, video) | The needed chunks are served; missing ones are requested from the origin by range too |
| Video: HLS/DASH segments | Already cut into small files (see [the media pipeline](../../B.%20Consumer-Scale%20Social%20and%20Media/06_Design%20a%20Photo%20or%20Media%20Processing%20Pipeline/README.md)) |

---

## 10. Deep Dive 4: Purging Worldwide

> 🎤 "A customer changed a price. How do you remove the old page from 200 PoPs within 2 seconds?"

### Broadcasting

```mermaid
sequenceDiagram
    participant C as Customer
    participant API as The purge API
    participant BUS as A global bus
    participant P as 200 PoPs

    C->>API: purge tag=product-81
    API->>API: Check permissions, assign a sequence number
    API->>BUS: Publish the command
    BUS->>P: Deliver to every PoP (fan-out)
    P->>P: Mark objects with the tag as invalid
    P-->>API: Acknowledgment
    API-->>C: Done in every PoP (or a list of laggards)
```

| Decision | Why |
|:---------|:----|
| **Push broadcasting** via a global bus or a distribution tree | Don't wait for PoPs to ask |
| **Marking invalid** rather than physically deleting | Instant; space is freed by eviction |
| Acknowledgments and retries | No PoP misses a purge |
| A PoP that was unreachable gets the missed commands by sequence number when it returns | Don't serve stale content after recovery |

### Purging by tags

📘 The product page, the category page, search results and a JSON API all contain product 81's price. Purging each URL is inconvenient. The origin labels responses with **tags** (a header like `Surrogate-Key: product-81 category-7`), and the CDN keeps a "tag → objects" index. Purging by tag removes everything related with one command.

| Kind of purge | How it's implemented |
|:--------------|:---------------------|
| By URL | Key → a mark |
| **By tag** | A tag → keys index in each server |
| By prefix | Hard for an arbitrary prefix; often — **a version in the cache key** (the prefix's "generation"): bump the version number → all old keys stop matching |
| **A soft purge** | The object is marked stale rather than deleted: the next request gets it immediately while a refresh happens in the background — no stampede to the origin |

> [!WARNING]
> A full purge of a popular site causes **a miss stampede**: every PoP goes to the origin at once. Soft purges, request collapsing and the origin shield protect against a purge turning into a DDoS of your own customer.

---

## 11. Deep Dive 5: TLS for Millions of Domains

> 🎤 "The platform has a million customer domains, each needing HTTPS. How do you do that?"

| Task | Solution |
|:-----|:---------|
| Which certificate to present | **SNI**: the client names the domain at the start of TLS, and the PoP picks the certificate |
| A million certificates in every PoP | **Lazy loading**: popular ones in memory, the rest fetched from a secure store by SNI and cached |
| Issuing and renewing | Automatically (ACME, like Let's Encrypt): verifying domain ownership, renewing in advance |
| **Protecting private keys** | Keys in an encrypted store, decrypted in memory; for especially sensitive customers — the key stays with the customer, and the PoP requests signatures over the network (Cloudflare's "keyless SSL" approach) |
| Revocation and rotation | Quickly pushing updates to every PoP |
| Performance | TLS 1.3, session resumption, hardware acceleration, ECDSA keys |

📘 TLS is also a compute load: handshakes involving asymmetric cryptography are expensive. Session resumption and 0-RTT (carefully — requests can be replayed) reduce the load and the latency.

---

## 12. Deep Dive 6: Edge Functions

> 🎤 "Customers want to run their own code in every PoP. How do you make it safe and fast?"

### Isolation models

| Model | Cold start | Isolation | Density |
|:------|:-----------|:----------|:--------|
| A container per function | Hundreds of ms to seconds | Good | Low (memory per process) |
| A microVM | ~hundreds of ms | Strong | Medium |
| **V8 isolates** (like Cloudflare Workers) | ~milliseconds or less | Within one process, at the JS engine level + extra measures | Very high: thousands of functions per process |
| **WebAssembly** | Microseconds to milliseconds | The WASM sandbox | Very high |

📘 For edge functions that run on every request in 200 PoPs, a one-second cold start is unacceptable. So **isolates** or **WASM** are used: one process holds thousands of different customers' functions, each in its own sandbox, starting in milliseconds.

### Limits and security

| Limit | Why |
|:------|:----|
| CPU time per request (e.g. tens of ms) | One customer doesn't consume the PoP |
| Memory per function | Isolation |
| No file system access or arbitrary sockets; network access via the platform's API | Security |
| Protection against side-channel attacks | Different customers' code in one process needs extra measures (reduced timer precision, isolating suspicious code) |

### What edge functions do

| Scenario | Example |
|:---------|:--------|
| Modifying the request | Redirects, A/B tests, normalizing the cache key |
| Modifying the response | Security headers, inserting personalization into a cached page |
| Generating a response | An API at the edge with data from edge KV |
| Authentication | Validating tokens before going to the origin |

### Deployment

| Decision | Why |
|:---------|:----|
| Code propagates to every PoP within seconds | Fast releases |
| Versions and rollback | A customer's bug mustn't linger |
| Staged rollouts | A bug in a popular customer's function = errors for its users worldwide |

---

## 13. Deep Dive 7: Data at the Edge

> 🎤 "An edge function needs data: configuration, flags, sessions. Where do you store it?"

| Option | Consistency | Read latency | When |
|:-------|:------------|:-------------|:-----|
| **Edge KV** (writes go to the center → replicated to every PoP) | Eventual: a write becomes visible in other PoPs within seconds to a minute | Milliseconds (local) | Configuration, flags, reference data — many reads, few writes |
| A request to a regional database | Strong | Tens to hundreds of ms | Rare requests that need accuracy |
| **Single-owner objects** (like Durable Objects) | Strong for one object: every request for the object goes to one place | Depends on the distance to the owner | Counters, chat rooms, coordination |
| The PoP cache | Like an ordinary cache | Minimal | Results of requests to the origin |

| Decision | Why |
|:---------|:----|
| Reads — local, writes — to the center | Reads outnumber writes thousands of times |
| An explicitly documented propagation delay | Customers must understand eventual consistency |
| Hot keys — in the PoP's memory | Millions of reads per second |

📘 It's the same fork as with [CRDTs and escrow](../../C.%20Distributed%20Storage%20and%20Databases/07_Design%20a%20Multi-Region%20Conflict-Free%20Replication%20System/README.md): fast local reads with eventual consistency, versus strictness via coordination through a single owner.

---

## 14. Deep Dive 8: Configuration, Multi-Tenancy, Protection and Logs

### Configuration

| Decision | Why |
|:---------|:----|
| Customer configuration is compiled into an efficient structure (a domains → rules table) | Applied in microseconds |
| Broadcast to every PoP within seconds, with versions and acknowledgments | Customers see changes quickly |
| **Staged application** of changes to the platform itself | An error in the CDN's shared configuration takes down a large part of its customers' internet presence |
| Validating a customer's configuration before applying it | A wrong rule doesn't break their site |

### Multi-tenancy

| Risk | Protection |
|:-----|:-----------|
| A customer "eats" the PoP's cache | Quotas or fair sharing of space |
| An attack on one customer overloads the PoP | Per-customer limits, resource isolation |
| An edge function with an infinite loop | CPU and memory limits |

### Protection

| Measure | How |
|:--------|:----|
| **DDoS** | Anycast spreads an attack across every PoP; network-level filtering; limits |
| WAF | Rules for typical attacks, customer rules |
| Bots | Behavioral signals, challenges |
| Protecting the origin | The origin accepts traffic only from the CDN (an address list, mTLS, a secret header) |

### Logs and analytics

📘 20M requests/s is an enormous stream of logs. They're **aggregated in the PoP** (counters, histograms per customer) and sent to central analytics; full logs — by customer subscription, sampled or streamed into the customer's storage. Logs are the basis of **billing** (a customer's traffic and requests).

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Random distribution within the PoP | The PoP's cache = one server's cache | Consistent hashing of keys |
| A super-hot object | Its owner is overloaded | Replicating hot objects |
| A miss stampede on a new object | The origin falls over | Request collapsing, a shield |
| A popular object's TTL expires | A spike to the origin | stale-while-revalidate |
| One-hit wonders | They evict useful objects | An admission policy |
| A large file | Doesn't fit, unevenness | Chunks |
| A missed purge | Stale content | Acknowledgments, command sequence numbers |
| A full purge | A stampede to the origin | Soft purges |
| Leaked TLS keys | Compromising customers | Encryption, keyless |
| A heavy edge function | Impact on the PoP | CPU and memory limits |
| A platform configuration error | A global outage | Staged application |
| DDoS | Overload | Anycast, filtering |

---

## 16. What Changes at 10x Scale

> 🎤 "500 Tbps and 2,000 PoPs, including locations inside ISPs' networks?"

| Change | Why |
|:-------|:----|
| **Embedded caches at ISPs** (like Netflix Open Connect) | Traffic doesn't leave the ISP's network |
| A multi-tier hierarchy with more regional tiers | Hit ratio with small PoPs |
| Predicting popularity and pre-positioning | Video and releases |
| Specialized hardware for TLS and serving | Energy and cost |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| CDN basics, the cache key, TTLs, purging | [03-cdn](../../../01_Fundamentals/03_CDN/README.md) | The customer's view |
| Anycast, PoPs | [Tier 2 · 4G · 02](../02_Design%20a%20Global%20Load%20Balancing%20System/README.md) | The user's entry |
| A distributed cache | [Tier 1 · 03](../../../02_Tier%201%20Core%20Classic/03_Design%20a%20Distributed%20Cache/README.md) | Consistent hashing within a PoP |
| Caching policies | [02-caching](../../../01_Fundamentals/02_Caching/README.md) | Eviction |
| Video segments | [Tier 2 · 4B · 06](../../B.%20Consumer-Scale%20Social%20and%20Media/06_Design%20a%20Photo%20or%20Media%20Processing%20Pipeline/README.md) | Serving media |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **The frontend and the key owner in a PoP** | Handling the request and storing the object |
| **Request collapsing** | One request up the hierarchy for many waiters |
| **The origin shield** | The last tier in front of the origin |
| **An admission policy (TinyLFU)** | What to let into the cache |
| **One-hit wonders** | Requested once, they only clutter the cache |
| **Chunks of large files** | Splitting into parts for the cache and ranges |
| **Purging by tags (surrogate keys)** | Removing every related object |
| **A soft purge** | Marking stale instead of deleting |
| **SNI** | Choosing a certificate by domain name |
| **Keyless SSL** | The private key stays with the customer |
| **V8 isolates, WASM** | Lightweight sandboxes for customer code |
| **Edge KV** | A global store with eventual consistency |
| **A single-owner object** | Strong consistency for one key |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do you cache personalized pages?</b></summary>

Cache the shared part of the page, and fill in personal fragments at the edge (an edge function, or ESI-style assembly) from the user's data (a cookie, edge KV, a short request to the origin). The alternative is a cache key with a dimension (country, language, segment) but not the user — otherwise the hit ratio drops to zero.
</details>

<details>
<summary><b>How do you ensure the origin accepts traffic only from the CDN?</b></summary>

The CDN's address list in the origin's firewall (it changes — automation is needed), a secret header, mTLS between the CDN and the origin, or a tunnel from the origin to the CDN (so the origin has no public address at all).
</details>

<details>
<summary><b>How does multi-CDN work?</b></summary>

A customer uses several CDNs and splits traffic among them via DNS or at the application level — by price, quality in a region and availability. The complications: different capabilities, purging in all of them, different logs. More from the customer's side in [03-cdn](../../../01_Fundamentals/03_CDN/README.md).
</details>

<details>
<summary><b>How do edge functions differ from ordinary serverless in a region?</b></summary>

They run in every PoP near the user, with millisecond cold starts and strict limits; local data is only eventually consistent (edge KV) or reached via a request to a region. Regional serverless is closer to the data and simpler for heavy logic, but further from the user.
</details>

<details>
<summary><b>How does a CDN deliver live video?</b></summary>

Segments a few seconds long appear constantly; the playlist is cached very briefly, segments for a long time; request collapsing is critical (a million viewers request one new segment at the same moment); the hierarchy collapses requests to the origin down to one per segment.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| A random server in the PoP stores everything | Duplicates, a tiny useful capacity | Consistent hashing of keys |
| No replication of hot objects | An overloaded owner | Several copies of popular objects |
| No request collapsing | A stampede to the origin | Collapsing at every tier |
| No origin shield | The origin receives 200 PoPs' misses | A shield in front of the origin |
| Caching every object on its first request | Clutter and SSD wear | An admission policy |
| A large file whole | Skew, inefficiency | Chunks |
| Purging "when the PoP asks" | Minutes of stale content | Push broadcasting with acknowledgments |
| A full hard purge of a popular site | A DDoS on the origin | A soft purge |
| Every certificate in every PoP's memory | Memory and risk | Lazy loading, encryption |
| A container per edge function | Cold starts of seconds | Isolates or WASM |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> A user reaches the nearest PoP via Anycast; inside: L4 (ECMP) → frontends (TLS by SNI with lazily loaded certificates, the WAF, edge functions) → the owning cache server via consistent hashing on the key (the PoP's useful capacity = the sum of its servers; hot objects are replicated). A miss goes up the hierarchy edge → regional → origin shield → origin, with request collapsing at every tier and streaming to waiters; stale-while-revalidate and stale-if-error smooth over expirations and failures. Storage is RAM + SSD, with eviction plus an admission policy (TinyLFU, don't cache one-hit wonders), and large files in ~2 MB chunks with range support. Purging: push to every PoP via a global bus with sequence numbers and acknowledgments, marking instead of deleting, tags (surrogate keys) and prefix versions, soft purges against stampedes. TLS keys are encrypted, and keyless for sensitive customers. Edge functions run in V8 isolates or WASM (millisecond cold starts, thousands of functions per process, CPU and memory limits, staged rollouts); data — edge KV (local reads, eventual) or a single-owner object for strictness. Configuration — compiled and pushed in stages; multi-tenancy — quotas and limits; DDoS is absorbed by Anycast; logs are aggregated in PoPs and fed to analytics and billing. Every percent of hit ratio counts: 95% → 98% = 2.5× less load on origins.

### Self-check

- [ ] I can explain why keys are distributed within a PoP
- [ ] I can solve the super-hot object problem
- [ ] I can describe the cache hierarchy and the origin shield
- [ ] I can explain request collapsing and stale-while-revalidate
- [ ] I can explain admission policies and one-hit wonders
- [ ] I can cache large files and ranges
- [ ] I can design a global purge by tags within seconds
- [ ] I can serve millions of domains over HTTPS
- [ ] I can compare isolation models for edge functions
- [ ] I can choose a data store at the edge

### Further reading

- Nygren, Sitaraman, Sun, *The Akamai Network: A Platform for High-Performance Internet Applications* (2010)
- Einziger, Friedman, Manes, *TinyLFU: A Highly Efficient Cache Admission Policy* (2017)
- The Cloudflare Blog: Workers and V8 isolates, Keyless SSL, the cache architecture
- Netflix: Open Connect
- The fundamentals topic [03-cdn](../../../01_Fundamentals/03_CDN/README.md)
