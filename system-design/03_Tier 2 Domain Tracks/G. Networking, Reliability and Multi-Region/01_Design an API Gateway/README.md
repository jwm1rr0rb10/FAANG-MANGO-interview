**English** | [Русский](README.ru.md)

# Tier 2 · 4G · 01. An API Gateway

> **Level:** Medium · **Interview time:** 45 min · **Study time:** ~4 h
> **Key aspects:** separating the data plane and the control plane, the request filter pipeline, routing and API versions, authentication (JWT, OAuth2, API keys, mTLS) and authorization, rate limits and quotas (local and global), transformation and protocol translation, resilience (timeouts, retries, circuit breakers, load shedding), configuration without restarts, observability, performance, security at the edge, multi-region and the reliability of the gateway itself
> **Builds on:** [12-communication](../../../01_Fundamentals/12_Communication/README.md#11-api-gateway-bff-and-service-mesh), [Tier 1 · 02 Rate Limiter](../../../02_Tier%201%20Core%20Classic/02_Design%20a%20Rate%20Limiter%20or%20Abuse%20Protection/README.md#8-deep-dive-2-distributed-limits-and-atomicity), [Tier 2 · 4E · 02 LLM Gateway](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/02_Design%20an%20LLM%20Gateway%20or%20Router/README.md#14-deep-dive-8-the-reliability-of-the-gateway-itself), [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md), [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md)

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
7. [Deep Dive 1: The Filter Pipeline and Routing](#7-deep-dive-1-the-filter-pipeline-and-routing)
8. [Deep Dive 2: Authentication](#8-deep-dive-2-authentication)
9. [Deep Dive 3: Authorization](#9-deep-dive-3-authorization)
10. [Deep Dive 4: Rate Limits and Quotas](#10-deep-dive-4-rate-limits-and-quotas)
11. [Deep Dive 5: Resilience and Protecting Services](#11-deep-dive-5-resilience-and-protecting-services)
12. [Deep Dive 6: The Control Plane and Configuration](#12-deep-dive-6-the-control-plane-and-configuration)
13. [Deep Dive 7: Performance, Protocols and Transformations](#13-deep-dive-7-performance-protocols-and-transformations)
14. [Deep Dive 8: Gateway Reliability, Security and Observability](#14-deep-dive-8-gateway-reliability-security-and-observability)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

An API gateway is the single entry point for external clients: mobile apps, the web and partners. It takes on everything that would otherwise have to be implemented in each of hundreds of services: validating tokens, rate limits, routing, TLS, logging, overload protection. The price is that the gateway sits **on the path of every request**: its latency is added to all of them, and its failure is the failure of everything.

In [the LLM gateway](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/02_Design%20an%20LLM%20Gateway%20or%20Router/README.md) we covered a special case. Here it's a classic general-purpose gateway, with the emphasis on **the data plane / control plane architecture**, security and performance.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Cross-cutting functionality | Filters: authentication, limits, logs |
| Security | JWT, OAuth2, API keys, mTLS, authorization |
| Distributed counters | Limits and quotas at a million requests per second |
| Resilience | Timeouts, retries, circuit breakers |
| Platform architecture | The data plane and the control plane |
| Performance | Milliseconds of overhead |
| Reliability | The gateway as a single point of failure |

> [!TIP]
> A good opening: "The gateway splits into **a data plane** — the proxies requests flow through (fast, stateless, scaling horizontally) — and **a control plane** — where configuration is stored and distributed (routes, keys, limits). A control plane failure must not stop traffic."

---

## 1. Problem Statement

> 🎤 "Design an API gateway for a company: a public API for mobile apps, the web and 10,000 partners. Behind the gateway are 500 internal services. Peak load is a million requests per second."

**What the gateway does with a request:**

```
GET https://api.shop.example/v2/orders/A1042
Authorization: Bearer eyJhbGciOi…

1. TLS termination
2. Validate the JWT (signature, expiry, audience) → user_id = u_42, scopes = [orders:read]
3. Rate limit: u_42 — at most 100 requests/s; a partner — per plan
4. Route: /v2/orders/* → the orders service (version v2), 5% of traffic to a canary
5. Add headers: X-User-Id, X-Request-Id, the trace context
6. Call the service with a 2 s timeout, retrying only idempotent GETs
7. Log, metrics, trace → respond to the client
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
| Load? | ~1M requests/s at peak | Hundreds of proxy instances |
| Added latency? | p99 < 5 ms | A fast proxy, local checks |
| Clients? | Users (OAuth2/JWT) and partners (API keys), some partners with mTLS | Several authentication mechanisms |
| Services behind the gateway? | 500, with teams configuring their own routes | Self-service, a control plane |
| Limits? | Per user, key and plan; monthly partner quotas | Distributed counters |
| Protocols? | REST/JSON outside; often gRPC inside; WebSocket for some features | Protocol translation |
| Regions? | Several | A gateway in each region, global routing |
| Configuration changes? | Hundreds per day, with no restarts | Dynamic configuration |

### Functional requirements

1. Routing by host, path, headers and version; canaries and A/B tests by weight.
2. Authentication: JWT, OAuth2 (introspection when needed), API keys, mTLS.
3. Route-level authorization (scopes, roles).
4. Rate limits and quotas along different dimensions.
5. Transformations: headers, REST ↔ gRPC translation, proxying WebSocket.
6. Resilience: timeouts, retries, circuit breakers, load shedding.
7. Observability: logs, metrics, tracing.
8. Self-service for teams: declarative routes, review, rollback.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Added latency | p99 < 5 ms | Every request passes through the gateway |
| Availability | 99.99%+ | A gateway failure = a failure of everything |
| Scale | 1M requests/s, horizontally | Growth |
| Security | Not a single unauthenticated request reaches the services | Perimeter protection |
| Isolation | One team's configuration error doesn't break others | 500 services |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Requests:          1M/s at peak
Proxy instances:   one instance (several cores) — ~20,000–50,000 requests/s with simple processing
                   → ~50 instances at minimum; with headroom and across regions — ~100–200

Connections:       mobile clients hold keep-alive → millions of open connections
JWT validation:    signature verification (RSA/ECDSA) — tens of microseconds → locally, with no network calls
Limits:            1M checks/s → you can't call Redis synchronously on every request for every limit
Logs:              1M/s × ~1 KB = 1 GB/s → sampling, asynchronous shipping
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| A 5 ms budget | Authentication and most limits — locally in the proxy |
| Hundreds of instances | Stateless, with configuration distributed centrally |
| Millions of connections | Async I/O, reusing connections to services |
| A gigabyte of logs per second | Sampling, asynchronous shipping |

---

## 4. API and Configuration

⏱️ 3 min

```yaml
kind: Route
team: orders
match:
  host: api.shop.example
  path: /v2/orders/*
  methods: [GET, POST]
backend:
  service: orders-v2           # via service discovery
  weights: { stable: 95, canary: 5 }
  timeout: 2s
  retries: { attempts: 2, on: [connect-failure, 503], methods: [GET] }
auth:
  required: true
  methods: [jwt, api_key]
  scopes: { GET: [orders:read], POST: [orders:write] }
rateLimits:
  - key: user_id
    limit: 100/s
  - key: api_key
    limit: by_plan             # the partner's plan
transform:
  requestHeaders: { add: { X-Api-Version: "2" } }
```

```http
A response when the limit is exceeded:
HTTP/1.1 429 Too Many Requests
Retry-After: 2
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
```

---

## 5. Data Model

⏱️ 2 min

| Data | Where | Why |
|:-----|:------|:----|
| Routes, policies (versioned) | The control plane's store (Git + a DB) | Review, rollback, audit |
| Public keys for validating JWTs (JWKS) | A cache in each proxy, refreshed on a schedule | Validation without network calls |
| Partners' API keys (hashes), plans | A DB + a cache in the proxy | Fast checks |
| Rate limit counters | Locally in the proxy + a distributed store (Redis) for global ones | Speed and accuracy |
| Quotas (monthly) | Distributed counters with periodic syncing | Partner billing |
| The service registry | Service discovery (Kubernetes, Consul) | Backend addresses |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    C["📱 Clients, partners"] --> EDGE["🌐 Edge: DNS / anycast,<br/>CDN, WAF, DDoS protection"]
    EDGE --> LB["⚖️ An L4 load balancer"]
    LB --> GW1["🚪 Gateway proxy 1<br/>(data plane)"]
    LB --> GW2["🚪 Gateway proxy N"]
    GW1 & GW2 --> SVC["🧩 500 services<br/>(via service discovery)"]
    GW1 & GW2 -.->|"global limits"| RL[("⚡ Redis: counters")]
    GW1 & GW2 -.->|"logs, metrics, traces"| OBS["📊 Observability"]

    CP["🧭 Control plane:<br/>routes, policies,<br/>keys, certificates"] -->|"distributing configuration<br/>(push, xDS)"| GW1 & GW2
    TEAMS["👩‍💻 Teams"] -->|"declarative routes,<br/>review"| CP
    IDP["🔐 The identity provider<br/>(OAuth2, JWKS)"] -.->|"public keys"| GW1 & GW2
```

🗣️ "Key decisions:
- **the edge**: DNS and anycast, a CDN for cacheable content, WAF and DDoS protection — in front of the gateway;
- **the data plane**: stateless proxies (e.g. built on Envoy) behind an L4 load balancer; they validate tokens and keys **locally**, apply limits, route, and call services with timeouts;
- **the control plane**: teams describe routes declaratively, and after review the configuration is **pushed** to every proxy with no restart; a control plane failure doesn't stop traffic — proxies keep running on the last configuration;
- **global limits** — via a shared counter; logs and metrics — asynchronously."

---

## 7. Deep Dive 1: The Filter Pipeline and Routing

> 🎤 "In what order does the gateway process a request?"

### The pipeline

```mermaid
flowchart LR
    A["TLS termination"] --> B["Size limits,<br/>basic checks"]
    B --> C["Matching the route"]
    C --> D["Authentication"]
    D --> E["Authorization"]
    E --> F["Limits and quotas"]
    F --> G["Transformations"]
    G --> H["Calling the backend:<br/>balancing, timeout,<br/>retry, circuit breaker"]
    H --> I["Transforming the response"]
    I --> J["Log, metrics, trace"]
```

| Ordering principle | Why |
|:-------------------|:----|
| Cheap rejections first | A huge request or an unknown path is rejected before verifying a signature |
| Authentication before per-user limits | The limit counts the verified user_id, not a claimed one |
| A per-IP limit — before authentication | Protection against brute-forcing tokens and keys |
| Always log, even on rejection | Auditing and debugging |

### Routing

| Capability | Example |
|:-----------|:--------|
| By host and path | `api.shop.example/v2/orders/*` → orders-v2 |
| By headers | `X-Client: ios` → a dedicated BFF |
| **API versions** | `/v1` and `/v2` to different services; v1 is marked deprecated and switched off on a plan |
| **Weighted canaries** | 5% to a new version of the service |
| By user | Internal employees — to the new version |
| Mirroring | A copy of traffic to a new version, without responding to the client |

📘 Matching routes across thousands of rules uses a prefix tree (trie) of paths rather than iterating over regular expressions: the time doesn't grow with the number of routes.

---

## 8. Deep Dive 2: Authentication

> 🎤 "How do you validate a token in microseconds when there's a million requests per second behind the gateway?"

### JWT

📘 **A JWT** is a signed token with claims (who the user is, the expiry, scopes). The gateway verifies **the signature** with the identity provider's public key — without contacting the provider.

```
Header:     { alg: RS256, kid: "key-2026-11" }
Payload:    { sub: "u_42", aud: "api.shop.example", exp: 1764518400, scope: "orders:read" }
Signature

The gateway's checks:
  1. The signature is valid for key kid (keys come from the JWKS, cached in the proxy, refreshed every N minutes)
  2. exp hasn't passed, nbf has arrived (with tolerance for clock skew)
  3. aud and iss are ours
  4. The algorithm is on the allowed list (never "none")
```

| Problem | Solution |
|:--------|:---------|
| Revoking a token before it expires | A short access-token lifetime (minutes) + refresh tokens; for urgent revocation — a list of revoked token IDs (jti) in a fast store |
| Rotating signing keys | The JWKS holds the old and new keys at once; the proxy picks by `kid` |
| Opaque tokens (not signed) | Introspection with the provider, caching the result briefly |

### Other mechanisms

| Mechanism | How | For whom |
|:----------|:----|:---------|
| **API keys** | A key in a header; the gateway stores **a hash** and compares; the key is tied to a partner and plan | Partners' server-side integrations |
| **mTLS** | The client presents a certificate; the gateway verifies the chain and the identity | Partners with high requirements, service-to-service traffic |
| Request signing (HMAC) | The client signs the request with a secret; protects against tampering | Payment APIs |

> [!WARNING]
> Classic JWT validation mistakes: accepting `alg: none`, not checking `aud` (a token for another service works against your API), algorithm confusion (an RSA public key used as an HMAC secret). The allowed algorithms must be set explicitly.

---

## 9. Deep Dive 3: Authorization

> 🎤 "Where do you check permissions: in the gateway or in the service?"

| Level | What it checks | Where |
|:------|:---------------|:------|
| **Coarse-grained authorization** | Does the token have the `orders:write` scope for a POST to /orders | The gateway |
| **Fine-grained authorization** | May u_42 modify **this particular order A1042** (is it theirs?) | The service — it has the data |

| Decision | Why |
|:---------|:----|
| The gateway cuts off what's obviously forbidden | Less load on services, a uniform policy |
| The service checks permissions on the specific object | Only it knows the object's owner |
| The gateway passes **a verified** identity (headers or an internal token) | The service doesn't trust headers from the client — the gateway strips incoming `X-User-Id` and sets its own |
| Policies as code (OPA and the like) | A single rule language, testability |

> [!IMPORTANT]
> **Senior+ signal:** don't promise that the gateway will handle all authorization. A typical API vulnerability — accessing someone else's objects by ID (BOLA / IDOR) — is checked only in the service that knows the object's owner. The gateway is the first line of defense, not the only one.

---

## 10. Deep Dive 4: Rate Limits and Quotas

> 🎤 "The limit is 100 requests per second per user, and a user's requests arrive at 200 different proxy instances. How do you count?"

| Approach | How | Trade-off |
|:---------|:----|:----------|
| **A local limit** | Each proxy counts on its own (a token bucket in memory) | Instant; the overall limit is imprecise (up to N × the limit) |
| **A global limit** | A counter in Redis on every request | Accurate, but +1 network call and load on Redis |
| **A hybrid** ⭐ | Local limits for coarse protection + global ones for important keys; or a local budget periodically synced with a shared counter | A balance of accuracy and latency |

📘 The algorithms (token bucket, sliding window) and atomicity are covered in detail in [Tier 1 · 02](../../../02_Tier%201%20Core%20Classic/02_Design%20a%20Rate%20Limiter%20or%20Abuse%20Protection/README.md#8-deep-dive-2-distributed-limits-and-atomicity).

### Limit dimensions

| Dimension | Why |
|:----------|:----|
| Per IP | Protection against brute force and bots before authentication |
| Per user | Fairness |
| Per API key and plan | Partners' commercial terms |
| Per route | Expensive endpoints (search, export) — separately |
| Globally per service | Protecting the backend from aggregate overload |

### Quotas

| How a quota differs from a limit | How to implement it |
|:---------------------------------|:--------------------|
| A monthly volume (1M calls per month), not a rate | A distributed counter; proxies write local increments in batches every few seconds |
| It matters for billing | Accurate accounting — via the call log, not just the counter |
| A small overshoot is acceptable | Syncing in batches creates a small inaccuracy |

### When the counter store fails

📘 If Redis is unavailable — **fail open** with local limits (the service keeps working with coarse protection), not fail closed (rejecting everyone). The decision is per limit: abuse protection usually fails open, while paid quotas are more conservative.

---

## 11. Deep Dive 5: Resilience and Protecting Services

> 🎤 "The orders service started taking 10 seconds to respond. What does the gateway do?"

| Mechanism | How | Why |
|:----------|:----|:----|
| **Per-route timeouts** | 2 s for orders, 30 s for export | A slow service doesn't hold the gateway's connections forever |
| **Retries — carefully** | Only idempotent methods, only on connection errors or 503; a retry budget (no more than 10% of traffic) | Otherwise a retry storm finishes off a sick service |
| **Circuit breakers** | On a burst of errors — fast failures for a while | Lets the service recover |
| **A per-backend concurrency limit** | No more than N concurrent requests to a service | Isolation: one slow service doesn't consume all of the gateway's connections |
| **Priority-based load shedding** | Under overload, reject low-priority requests | Preserve what matters (see [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md)) |
| Least-requests balancing | Less load on slow replicas | Tail latency |
| Health checks | Passive (by errors) and active | Excluding sick replicas |

```
Without isolation:
  orders slows down → all the gateway's worker connections are busy waiting on orders
  → requests to catalog, cart and search aren't served either → everything falls over ❌

With a per-backend concurrency limit:
  orders can occupy at most 500 concurrent requests → the rest quickly get a 503
  → the other services keep working ✅
```

---

## 12. Deep Dive 6: The Control Plane and Configuration

> 🎤 "500 teams change routes hundreds of times a day. How do you distribute configuration to 200 proxies without restarts and without the risk of one mistake taking everything down?"

### The data plane and the control plane

| | The data plane | The control plane |
|:-|:---------------|:------------------|
| What | The proxies handling requests | Storing, validating and distributing configuration |
| Requirements | Speed, availability | Correctness, auditing |
| Failure | Traffic fails | Configuration can't change; **traffic flows** on the last configuration |

### Distribution

| Decision | Why |
|:---------|:----|
| **Push over a streaming API** (like Envoy's xDS) | Changes apply within seconds, with no restart |
| A configuration version and an acknowledgment from each proxy | You can see who has applied it |
| The proxy keeps the last working configuration locally | Restarting a proxy while the control plane is unavailable |

### Safe changes

| Mechanism | How |
|:----------|:----|
| **Declarative routes in Git** with review | Auditing, rollback |
| Validation before applying | Syntax, route conflicts, references to existing services, forbidding dangerous rules |
| **Team scopes** | A team can change only its own routes and hosts |
| **Gradual application** | First on some proxies (a canary), then on all |
| Instant rollback | The previous configuration version |

> [!WARNING]
> An error in the gateway's shared configuration is one of the classic causes of global outages: one wrong rule is applied to every request in the company. Validation, gradual application and team isolation are mandatory.

---

## 13. Deep Dive 7: Performance, Protocols and Transformations

### Performance

| Decision | Why |
|:---------|:----|
| Async I/O (an event loop) | Millions of connections without a thread per connection |
| **Reusing connections to backends** (pools, HTTP/2) | No new TCP and TLS on every request |
| TLS with session resumption, modern ciphers, hardware acceleration | TLS is a noticeable share of CPU |
| Checks without network calls | JWTs, keys, local limits — in memory |
| Streaming bodies | Don't buffer large responses whole |
| Minimal body transformations | Parsing and building JSON is expensive |

### Protocols

| Task | Solution |
|:-----|:---------|
| REST/JSON outside, gRPC inside | Translation using the service description (protobuf) |
| WebSocket | Proxying long-lived connections; authenticating at handshake; counting connections in limits |
| HTTP/2 and HTTP/3 for clients | Multiplexing, faster on mobile networks |
| GraphQL | A separate layer (a BFF) or a gateway that supports it — with query complexity limits |

### Transformations and aggregation

📘 The gateway can add and remove headers and rewrite paths, and it can also **aggregate** several calls into one response. Heavy, client-specific aggregation is better moved into **a BFF** (backend for frontend — see [12-communication](../../../01_Fundamentals/12_Communication/README.md#11-api-gateway-bff-and-service-mesh)); otherwise the gateway turns into a monolith holding every team's business logic.

---

## 14. Deep Dive 8: Gateway Reliability, Security and Observability

### Reliability

| Decision | Why |
|:---------|:----|
| Many proxy instances across several zones | An instance or zone failure goes unnoticed |
| **A gateway in each region** + global routing (DNS, anycast) | A region fails — traffic goes to others |
| The data plane doesn't depend on the control plane in the moment | Traffic flows during a configuration outage |
| The gateway's dependencies (Redis, the identity provider) have degraded modes | Local limits, cached keys |
| Separate proxy pools for critical APIs | Isolation (e.g. payments separately) |

### Security at the edge

| Measure | Where |
|:--------|:------|
| DDoS protection (volumetric attacks) | An edge provider, anycast |
| **A WAF**: SQL injection, known exploits | In front of the gateway or within it |
| Bot detection | The edge + behavioral rules |
| Limits on request and header sizes | The gateway |
| Stripping internal headers from incoming requests | The gateway |
| CORS, security headers | The gateway |

### Observability

| Signal | How |
|:-------|:----|
| **A request ID and the trace context** | The gateway starts or continues a trace — end-to-end visibility (see [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md)) |
| Metrics per route and service | Rate, errors, duration (RED) |
| Access logs | Asynchronously, sampled for frequent successful requests, in full for errors |
| The gateway's own metrics | Added latency, authentication failures, limit hits |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A network call on every token check | Growing latency | Local JWT validation, a JWKS cache |
| The identity provider fails | New tokens aren't issued | Already-issued tokens are still validated locally |
| The limits Redis is unavailable | No global limits | Fail open with local limits |
| A slow service | It takes all of the gateway's connections | A per-backend concurrency limit, timeouts |
| A retry storm | Finishing off the service | A retry budget, idempotent methods only |
| A bad configuration | A global outage | Validation, canary application, rollback |
| The control plane fails | Routes can't change | Traffic on the last configuration |
| A client forges X-User-Id | Bypassing authorization | Stripping incoming internal headers |
| Accessing other users' objects | A leak | Fine-grained authorization in services |
| DDoS | Overload | Edge protection, per-IP limits |

---

## 16. What Changes at 10x Scale

> 🎤 "10 million requests per second?"

| Change | Why |
|:-------|:----|
| More logic at the edge (token validation, caching, limits on the CDN) | Less traffic reaches the regions |
| **Gateway cells** per product or customer | Limiting the blast radius |
| Hierarchical limits (local → regional → global) | Scaling the counters |
| A service mesh for internal traffic | The gateway handles only external traffic |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Gateways, BFFs, service meshes | [12-communication](../../../01_Fundamentals/12_Communication/README.md) | The gateway's role |
| Algorithms and distributed limits | [Tier 1 · 02](../../../02_Tier%201%20Core%20Classic/02_Design%20a%20Rate%20Limiter%20or%20Abuse%20Protection/README.md) | Limits and quotas |
| Gateway reliability, degradation | [Tier 2 · 4E · 02](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/02_Design%20an%20LLM%20Gateway%20or%20Router/README.md) | The same principle |
| Timeouts, retries, circuit breakers | [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md) | Protecting services |
| Tracing | [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md) | End-to-end visibility |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **The data plane and the control plane** | Handling requests and managing configuration |
| **A filter pipeline** | A sequence of request handlers |
| **JWT, JWKS, kid** | A signed token, a set of public keys, a key ID |
| **Token introspection** | Validating an opaque token with the provider |
| **mTLS** | Mutual authentication with certificates |
| **Coarse- and fine-grained authorization** | A scope per route versus permissions on an object |
| **BOLA / IDOR** | Accessing someone else's object by ID |
| **A local and a global limit** | A counter in the proxy versus a shared one |
| **A quota** | A volume per period, not a rate |
| **A per-backend concurrency limit** | Isolating a slow service |
| **xDS** | Streaming configuration to proxies |
| **Traffic mirroring** | A copy of requests sent to a new version |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How does an API gateway differ from a service mesh?</b></summary>

A gateway is the entry point for **external** traffic (north–south): authenticating clients, limits, the public API. A service mesh is a network of proxies next to each service for **internal** traffic (east–west): mTLS between services, retries, observability. Both are often used: a gateway at the edge, a mesh inside, frequently on the same technology (Envoy).
</details>

<details>
<summary><b>Do mobile and web clients need separate gateways?</b></summary>

Often yes, in the form of BFFs: different clients need different response formats and aggregation. A shared gateway provides authentication and limits, and a BFF per client handles the business aggregation.
</details>

<details>
<summary><b>How do you cache responses at the gateway?</b></summary>

For public responses that are the same for everyone — by key (the path, parameters, Vary headers) with a TTL; personal responses — don't cache them, or cache them very carefully with the user in the key. Caching is more often moved to the CDN.
</details>

<details>
<summary><b>How do you release a new API version without breaking clients?</b></summary>

The version in the path or a header; the old version lives in parallel with an announced shutdown date; usage metrics for the old version per client; notifications to partners; the gateway can translate the old format into the new one if the changes are small.
</details>

<details>
<summary><b>How do you build a developer portal for partners?</b></summary>

Sign-up, issuing and rotating API keys, choosing a plan, documentation (OpenAPI), usage and quota statistics — on top of the same control plane data and gateway logs.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| A network call to the identity provider on every request | Latency and a single point of failure | Local JWT validation |
| Accepting `alg: none`, not checking `aud` | Forged tokens | An explicit list of algorithms, checking claims |
| Storing API keys in plaintext | A leak if compromised | Hashes |
| Authorization only in the gateway | Access to other users' objects | Fine-grained authorization in the service |
| Trusting an X-User-Id header from the client | Impersonation | The gateway strips it and sets its own |
| A global counter on every request | Latency and load on Redis | A hybrid of local and global limits |
| Retrying POSTs | Duplicate operations | Idempotent methods only, a retry budget |
| No per-backend concurrency limit | A slow service takes everyone down | Isolation |
| Applying configuration to every proxy at once | A global outage | Validation, canaries, rollback |
| Business logic in the gateway | A monolith, shared risk | BFFs and services |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> A gateway = a data plane (stateless proxies behind an L4 load balancer, async I/O, connection pools to backends, p99 < 5 ms) + a control plane (teams' declarative routes in Git, validation, team scopes, distribution via xDS with no restarts, canary application, rollback; on failure, traffic flows on the last configuration). The pipeline: TLS → cheap checks → route → authentication → authorization → limits → transformations → backend → log. Authentication locally: a JWT by its signature, with a cached JWKS and kid, checking exp/aud/iss and the allowed algorithms, short-lived tokens and a revocation list; API keys by hash, mTLS for partners. Authorization: coarse by scopes in the gateway, fine-grained (the object's owner, BOLA) in the service; the gateway strips incoming internal headers and passes a verified identity. Limits: local token buckets + global ones in Redis for important keys, by IP / user / key / route / service; quotas via batched increments; when Redis fails — fail open with local limits. Resilience: per-route timeouts, retrying only idempotent requests with a budget, circuit breakers, a per-backend concurrency limit, load shedding. Routing by host, path, headers and versions, canaries and mirroring. The edge: DDoS, WAF, bots; a gateway in every region; tracing and sampled logs.

### Self-check

- [ ] I can explain separating the data plane and the control plane
- [ ] I can order the filters and justify it
- [ ] I can describe routing, versions and canaries
- [ ] I can validate a JWT locally and name the typical mistakes
- [ ] I can compare JWTs, API keys and mTLS
- [ ] I can split authorization between the gateway and the service
- [ ] I can design local and global limits, and quotas
- [ ] I can protect the gateway from a slow service
- [ ] I can distribute configuration safely
- [ ] I can ensure the gateway's reliability and security

### Further reading

- Envoy Proxy documentation: architecture, xDS, rate limiting, outlier detection
- RFC 7519 (JWT), RFC 7517 (JWK), RFC 8725 (*JWT Best Current Practices*)
- OWASP API Security Top 10 (BOLA and others)
- The Netflix Tech Blog — articles on Zuul
- The [Tier 1 · 02 Rate Limiter](../../../02_Tier%201%20Core%20Classic/02_Design%20a%20Rate%20Limiter%20or%20Abuse%20Protection/README.md) and [Tier 2 · 4E · 02](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/02_Design%20an%20LLM%20Gateway%20or%20Router/README.md) walkthroughs
