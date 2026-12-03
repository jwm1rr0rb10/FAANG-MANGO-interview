**English** | [Русский](README.ru.md)

# Tier 2 · 4E · 02. An LLM Gateway / Router

> **Level:** Medium · **Interview time:** 45 min · **Study time:** ~3–4 h
> **Key aspects:** a single API over different providers, model aliases, routing policies (cost, latency, capabilities, quality, data residency), retries and fallback (including while streaming), provider limits and team quotas in tokens, exact and semantic caching, tracking costs and allocating them to teams, logging with data redaction, guardrails, the reliability of the gateway itself
> **Builds on:** [Tier 2 · 4E · 01 LLM Serving](../01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md#13-deep-dive-7-capacity-autoscaling-and-cost), [Tier 1 · 02 Rate Limiter](../../../02_Tier%201%20Core%20Classic/02_Design%20a%20Rate%20Limiter%20or%20Abuse%20Protection/README.md), [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md), [Tier 1 · 03 Distributed Cache](../../../02_Tier%201%20Core%20Classic/03_Design%20a%20Distributed%20Cache/README.md), [Tier 1 · 17 Ad Click Aggregator](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md)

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
7. [Deep Dive 1: A Single API and Provider Adapters](#7-deep-dive-1-a-single-api-and-provider-adapters)
8. [Deep Dive 2: Routing Policies](#8-deep-dive-2-routing-policies)
9. [Deep Dive 3: Retries and Fallback](#9-deep-dive-3-retries-and-fallback)
10. [Deep Dive 4: Provider Limits and Team Quotas](#10-deep-dive-4-provider-limits-and-team-quotas)
11. [Deep Dive 5: Caching](#11-deep-dive-5-caching)
12. [Deep Dive 6: Cost Tracking](#12-deep-dive-6-cost-tracking)
13. [Deep Dive 7: Logging, Observability and Guardrails](#13-deep-dive-7-logging-observability-and-guardrails)
14. [Deep Dive 8: The Reliability of the Gateway Itself](#14-deep-dive-8-the-reliability-of-the-gateway-itself)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

When hundreds of a company's teams use LLMs, each calls providers its own way: their own keys, their own retries, no shared cost tracking, users' data leaving the company unchecked. **An LLM gateway** is a central proxy that gives everyone one API, picks the provider and model itself, survives their failures, counts every token and every dollar, and watches over data safety.

The problem resembles a classic API gateway, but with LLM specifics: responses are **expensive**, **long-running**, **streamed** and **non-deterministic**, and provider limits are counted **in tokens**.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Abstracting over external APIs | A unified schema, adapters |
| Policies and routing | Cost, latency, capabilities, quality |
| Fault tolerance with external dependencies | Retries, fallback, circuit breakers |
| Distributed limits | Tokens per minute at providers, and team quotas |
| Caching with a catch | The semantic cache and its risks |
| Accounting and analytics | Costs per team |
| Data safety | Redaction, key storage, residency |

> [!TIP]
> State the gateway's value in three words: **reliability, cost control, safety**. Each deep dive answers one of them.

---

## 1. Problem Statement

> 🎤 "500 teams and services at a company use LLMs from different providers (OpenAI, Anthropic, Google, in-house models). Design a gateway that all requests go through: a single API, routing, fault tolerance, limits, a cache, cost tracking per team."

**Scenarios:**

```
The support service calls the "default-large" model — the gateway picks the provider itself
Provider A has an outage → requests move to an equivalent model at provider B with no changes in the services
The "Marketing" team exhausted its monthly budget → new requests are rejected with a clear error
An FAQ bot gets the same question a thousand times a day → answered from the cache, at no cost
Finance sees spending per team and per model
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
| Load? | ~5,000 requests/s at peak | A horizontally scalable stateless proxy |
| The gateway's overhead? | < 10–20 ms of added latency | Async I/O, streaming without buffering |
| Streaming? | Yes, for most requests | Transparent stream passthrough |
| Availability? | Higher than any single provider | Fallback between providers, multi-region |
| Quotas? | Budgets in $ per team, limits in tokens | Distributed accounting |
| A cache? | Desirable for repeated requests | Exact and semantic |
| Logs? | For debugging and quality evaluation, without personal data | Redaction, retention periods |
| Data residency? | EU users' data goes only to providers in the EU | Routing by the data's region |

### Functional requirements

1. A single API compatible with a widespread format (e.g. an OpenAI-like one).
2. Model aliases and routing rules.
3. Retries, fallback, circuit breakers.
4. Provider limits, team quotas and budgets.
5. Caching responses.
6. Cost tracking, reports, alerts.
7. Logging and guardrails.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Overhead | p99 < 20 ms | Don't worsen applications' latency |
| Availability | 99.99% | The gateway is a shared dependency of every team |
| Accounting accuracy | Every token is counted | Money |
| Safety | Provider keys never leave the gateway; personal data is redacted | Leak risks |
| Isolation | One team can't exhaust everyone's limits | Fairness |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Requests:         5,000/s at peak
Tokens:           ~2,000 input + ~400 output per request → ~12M tokens/s through the gateway
Connections:      streaming ~10 s per response → ~50,000 concurrent streams
Logs:             ~10 KB per request (prompt, response, metadata) → ~50 MB/s ≈ 4 TB per day
Accounting events: 5,000/s
The cache:        a 10–30% hit rate for repetitive scenarios (FAQs, classification)
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Tens of thousands of long streams | An async server, not a thread per connection |
| Every request costs money | Asynchronous accounting, but without losses |
| Terabytes of logs | Object storage, sampling, retention periods |
| The cache saves a noticeable share | Worth investing in the cache |

---

## 4. API

⏱️ 2 min

```http
POST /v1/chat/completions
Authorization: Bearer <a team or application key>
X-Request-Id: …
{
  "model": "default-large",            ← an alias, not a specific provider model
  "messages": [...], "stream": true, "max_tokens": 800,
  "metadata": { "feature": "support-reply", "user_region": "EU" },
  "cache": { "mode": "semantic", "ttl_s": 86400 }
}
→ an SSE stream in a unified format + headers:
   X-Gateway-Provider: provider-b      X-Gateway-Model: …      X-Gateway-Cache: MISS

The admin API:
PUT /v1/admin/routes/default-large    { a chain of models, weights, conditions }
PUT /v1/admin/teams/{id}/budget       { monthly_usd: 5000, hard_limit: true }
GET /v1/admin/usage?team=…&group_by=model
```

---

## 5. Data Model

⏱️ 3 min

| Data | Store | Why |
|:-----|:------|:----|
| Teams, applications, keys, budgets | A relational DB + a cache in the gateway | Checked on every request |
| Route configuration and model prices | Versioned configuration with hot reload | Changes without a deploy |
| Limit counters | Redis (distributed token buckets) | Milliseconds |
| Accounting events | Kafka → a data warehouse | Reports, team billing |
| The exact cache | A KV store (Redis) | Fast lookups by hash |
| The semantic cache | A vector index + a KV store of responses | Finding similar requests |
| Request logs | Object storage (after redaction) | Volume, retention periods |
| Provider keys | A secrets store (vault, KMS) | Safety |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    APP["🧩 Teams' services"] --> GW["🚪 The LLM gateway<br/>(stateless, across regions)"]

    subgraph Pipeline["The request pipeline"]
        A["🔐 Authentication<br/>key → team"] --> P["📏 Policies:<br/>quotas, budget,<br/>input checks"]
        P --> C{"💾 Cache"}
        C -->|"miss"| R["🧭 Router"]
        R --> AD["🔌 Provider adapters"]
    end
    GW --> A
    C -->|"hit"| GW
    AD --> PA["Provider A"]
    AD --> PB["Provider B"]
    AD --> SH["In-house models"]
    AD -->|"a token stream,<br/>output checks"| GW

    R -.-> LIM[("⚖️ Limits (Redis)")]
    P -.-> LIM
    GW -->|"accounting events, logs"| K[["📨 Kafka"]]
    K --> COST["💰 Cost tracking,<br/>reports, alerts"]
    K --> LOGS[("🗃️ Logs<br/>(redacted)")]
```

🗣️ "The gateway is **a stateless proxy** in several regions. A request goes through a pipeline:
1. authentication with the team's key;
2. policies: quotas in tokens, the budget, input checks (personal data, injections);
3. the cache — on a hit, respond immediately;
4. the router picks a model and provider per the alias's rules, provider health and provider limits;
5. the adapter translates the request into the provider's format, and the response stream back into the unified format.

Cost tracking and logs go asynchronously through Kafka."

---

## 7. Deep Dive 1: A Single API and Provider Adapters

> 🎤 "Providers have different APIs. How do you give teams one?"

### How providers differ

| Aspect | How they differ |
|:-------|:----------------|
| Message format | Roles, the system prompt separate or in the list, multimodal parts |
| Tool calling | Different schemas for descriptions and responses |
| Streaming | Different event types and field order |
| Parameters | Names and ranges (temperature, top_p, stop) |
| Token accounting | Where and when usage is reported, cached tokens |
| Errors | Codes and formats |

### Adapters

📘 The gateway defines **a canonical schema** for requests and responses; for each provider there's **an adapter** translating both ways, including streaming events. Teams' services write their code once.

### Model aliases

```
"default-large"  → [provider-a/model-x (weight 70%), provider-b/model-y (weight 30%)],
                   fallback: self-hosted/model-z
"cheap-fast"     → [provider-b/model-small]
"eu-only-large"  → [provider-a/model-x@eu-region]
```

| Why aliases | Explanation |
|:------------|:------------|
| Vendor independence | Switching providers is a configuration change, not a code change across hundreds of services |
| Fallback and A/B | A chain and weights within an alias |
| **Pinning versions** | An alias points to a specific model version; moving to a new one is deliberate, after a quality evaluation |
| A capability matrix | An alias guarantees tools, context length, JSON mode; fallback goes only to models with the same capabilities |

---

## 8. Deep Dive 2: Routing Policies

> 🎤 "How does the gateway choose where to send a request?"

| Policy | How | When |
|:-------|:----|:-----|
| **Static by alias** | A chain from configuration | The baseline |
| **By cost** | The cheapest model that meets the requirements | Batch and bulk jobs |
| **By latency** | A moving average of TTFT per provider and region | Interactive scenarios |
| **By capabilities** | Tools, images or a 200K context are needed | Filtering candidates |
| **By request difficulty** | A lightweight classifier: a simple question → a small model, a hard one → a large one | Saving money without losing quality |
| **By remaining limits** | A provider is close to its tokens-per-minute limit → shift some traffic elsewhere | Avoiding 429s |
| **By data residency** | An EU user's data → only EU endpoints | Legal and contractual requirements |
| **Weights for experiments** | 10% of traffic to a new model | A/B comparison of quality and cost |

```mermaid
flowchart LR
    Q["A request: default-large,<br/>region EU, tools needed"] --> F1["Filter: capabilities"]
    F1 --> F2["Filter: the data's region"]
    F2 --> F3["Filter: health<br/>(circuit breaker)"]
    F3 --> F4["Filter: remaining limits"]
    F4 --> S["Choose by weights /<br/>cost / latency"]
    S --> SEL["provider-a/model-x@eu"]
```

> [!IMPORTANT]
> **Senior+ signal:** a fallback model must be **equivalent in capabilities and validated for quality**. Automatically switching to a model without tool support or with different behavior breaks the application worse than a clear error does.

---

## 9. Deep Dive 3: Retries and Fallback

> 🎤 "A provider returned an error in the middle of a response. What do you do?"

### Types of errors

| Error | Action |
|:------|:-------|
| 429 (a provider limit) | Wait per `Retry-After`, or go straight to another provider |
| 5xx, overload | Retry with exponential backoff and jitter; then fallback |
| A timeout before the first token | Fallback to another provider |
| 400 (a bad request) | **Don't retry** — return the error |
| A provider policy violation | Don't automatically retry at another provider — return the reason |

### Streaming complicates fallback

```
A failure BEFORE the first token → a transparent retry or fallback: the client notices nothing
A failure AFTER some tokens      → the client already received "Anna, your order…"
                                    Options:
                                    1. Return an error in the stream — the client decides whether to retry
                                    2. Restart at another provider with a "restart" event
                                       (the response will differ — generation is non-deterministic)
                                    3. Continue at another provider, passing what was generated
                                       as the start of the response (not every API supports it; the style may change)
```

| Mechanism | Why |
|:----------|:----|
| **A circuit breaker** per (provider, model, region) | On a burst of errors, stop sending requests for a while (see [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md)) |
| A retry budget | At most N% extra traffic for retries — otherwise a retry storm amplifies the outage |
| **Hedging** (send to two providers, take the first response, cancel the other) | Only for short critical requests: it doubles the cost |
| Accounting for every attempt's cost | A failed attempt may also cost money |

---

## 10. Deep Dive 4: Provider Limits and Team Quotas

> 🎤 "The company's limit at a provider is 2M tokens per minute per model. How do you avoid exceeding it and share it fairly among teams?"

### Limits in two directions

| Direction | What we protect | How |
|:----------|:----------------|:----|
| **Outward**: provider limits | Not getting 429s from the provider | A global token bucket per (provider, model, region) in Redis, shared by every gateway instance |
| **Inward**: team quotas | Fairness, budgets | A token bucket per team and application + a monthly budget in $ |

### Tokens aren't known in advance

```
Input tokens — count them with the model's tokenizer before sending (or estimate)
Output tokens — unknown: reserve max_tokens
After the response — return the difference (actual output is less than max_tokens)

A request: 1,800 input + max_tokens 1,000 → reserve 2,800
Actual: 1,800 + 350 → return 650 to the bucket
```

📘 It's the same reserve-and-return scheme as inventory: reserve before the operation, adjust after. Without the return, the limit is underused; without the reservation, it's exceeded under concurrent requests.

### Priorities and budgets

| Decision | Why |
|:---------|:----|
| Priority classes (production > internal tools > experiments) | When provider limits run short, experiments suffer rather than customers |
| A monthly budget in $ with alerts (50%, 80%, 100%) | Predictable spending |
| A hard or soft limit | For production — an alert and on-call; for experiments — rejection |
| Queueing or rejecting | A short queue for batch jobs, an immediate rejection (429) for interactive ones |

---

## 11. Deep Dive 5: Caching

> 🎤 "How do you save money on repeated requests?"

### The exact cache

```
Key = hash(model, version, parameters, messages, tools)
A byte-for-byte match → return the stored response
```

| When it fits | When it doesn't |
|:-------------|:----------------|
| Deterministic tasks (temperature 0): classification, field extraction | Creative responses where variety is expected |

### The semantic cache

📘 "How do I return an item?" and "How do I get a refund for a purchase?" differ in text but match in meaning. **A semantic cache**: embed the request → find the nearest stored request in a vector index → if the similarity exceeds a threshold (e.g. 0.95) — return its response.

| Risk | Example | Protection |
|:-----|:--------|:-----------|
| **A wrong answer** to a similar but different question | "How do I cancel an order?" and "How do I NOT cancel an order?" are close as embeddings | A high threshold, only for narrow scenarios (FAQs), validation on a test set |
| **Data leaking between users** | A response with one user's personal data shown to another | A cache **scoped to the tenant and application**; don't cache requests containing personal data |
| Staleness | The returns policy changed | A TTL, flushing the cache when documents change |
| Conversation context | The question depends on earlier messages | Cache only self-contained requests |

### The provider's cache

📘 Many providers discount a reused prompt prefix (prompt caching — the provider runs a prefix cache, as in [4E · 01](../01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md#11-deep-dive-5-routing-and-the-prefix-cache)). The gateway can help: recommend that teams put the unchanging part (the system prompt, documents) first, and account for "cached" tokens at their separate price.

> [!WARNING]
> The semantic cache is **an option** an application enables deliberately, not default behavior. A wrong answer from the cache looks like a model error and is hard to debug.

---

## 12. Deep Dive 6: Cost Tracking

> 🎤 "Finance wants to see spending per team, and engineers want alerts on sudden growth. How?"

### An accounting event

```json
{ "request_id": "r_81", "team": "support", "app": "reply-bot", "feature": "support-reply",
  "alias": "default-large", "provider": "provider-a", "model": "model-x@2026-10",
  "input_tokens": 1840, "cached_input_tokens": 1200, "output_tokens": 350,
  "cost_usd": 0.0071, "cache": "MISS", "latency_ms": 2310, "ttft_ms": 480,
  "status": "ok", "attempts": 1, "ts": "…" }
```

| Decision | Why |
|:---------|:----|
| Cost = tokens × prices from **a versioned price table** | Prices change; historical reports use the prices at the time |
| Accounting for cached tokens and gateway cache hits | Shows the savings |
| Events via Kafka → aggregation by minute, hour, day | As in [the click aggregator](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md): dedup by request_id |
| Reconciling with providers' invoices | Accounting discrepancies |
| **Anomaly alerts** | A sudden jump in an application's spending (e.g. an agent stuck in an infinite loop) → an alert and an automatic limit |
| Showback / chargeback | Reports per team, or internal billing of costs |

---

## 13. Deep Dive 7: Logging, Observability and Guardrails

### Logs

| Decision | Why |
|:---------|:----|
| Logging prompts and responses — for debugging and quality evaluation | Without it, complaints can't be investigated |
| **Redacting personal data** before writing (emails, phones, card numbers) | Privacy and the law |
| Sampling (not every request) for high-volume applications | The volume is terabytes per day |
| Retention periods and access control | Minimizing risk |
| Per-application settings | Some applications forbid storing content at all |

### Observability

- Metrics per provider, model and region: TTFT, total latency, the error rate, 429s, circuit breaker trips.
- Tracing: an application request → the gateway's attempts → the provider.
- A "provider health" dashboard — the basis for latency-based routing.

### Guardrails

| Direction | Checks |
|:----------|:-------|
| **Input** | Detecting and redacting personal data; signs of prompt injection; topics forbidden by company policy |
| **Output** | Leaks of personal data and secrets; toxicity; conformance to a JSON schema (with a retry on an invalid response) |
| Secrets | Provider keys live only in the gateway (from a secrets store); teams get their own gateway keys, which can be revoked |

---

## 14. Deep Dive 8: The Reliability of the Gateway Itself

> 🎤 "The gateway is a single point of failure for every LLM feature in the company. How do you mitigate that?"

| Decision | Why |
|:---------|:----|
| **Stateless instances** across several zones and regions | An instance or zone failure doesn't stop traffic |
| **Degrading dependencies** | The limits Redis is unavailable → local per-instance limits (conservative); the cache is unavailable → go to the provider; accounting is unavailable → buffer events on disk |
| Configuration cached locally | The gateway works while the configuration service is unavailable |
| Async I/O, transparent streaming | Minimal overhead, tens of thousands of connections |
| Gradual rollouts and canary checks | A bug in the gateway breaks everyone |
| Separating pools by criticality | Production traffic and experiments on different instances |

> [!TIP]
> A good phrasing: "The gateway must be **more reliable than any provider**, otherwise it makes the system worse. So every dependency of the gateway (Redis, the cache, accounting, configuration) has a degraded mode in which requests still get through."

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A provider outage | Errors in every service | Fallback by alias, circuit breakers |
| A failure mid-stream | A cut-off response | An error in the stream or an explicit restart |
| A retry storm | Amplifying the outage | A retry budget, jittered backoff |
| A 429 from a provider | Rejections | A global token bucket, rebalancing |
| One team ate the limit | Others suffer | Quotas, priorities |
| A wrong semantic cache answer | A bug in the product | A high threshold, narrow scenarios, isolation |
| A data leak through the cache | A privacy violation | A tenant-scoped cache, excluding personal data |
| An agent in an infinite loop | A huge bill | Anomaly alerts, hard limits |
| Personal data in logs | Breaking the law | Redaction, retention, access |
| Redis or the cache fails | The gateway stops | Degraded modes |

---

## 16. What Changes at 10x Scale

> 🎤 "50,000 requests per second and thousands of applications?"

| Change | Why |
|:-------|:----|
| **The gateway closer to applications** (a sidecar or regional clusters) | Latency and isolation |
| **A trained router** for quality and cost | Savings scale with traffic |
| **In-house inference** for bulk jobs | Cheaper than external APIs at large volumes |
| **Policies as code** with CI checks | Thousands of rules and teams |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| LLM serving, the prefix cache | [Tier 2 · 4E · 01](../01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md) | What sits behind the providers |
| Token buckets, distributed limits | [Tier 1 · 02](../../../02_Tier%201%20Core%20Classic/02_Design%20a%20Rate%20Limiter%20or%20Abuse%20Protection/README.md) | Provider limits and quotas |
| Retries, circuit breakers, hedging | [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md) | Fallback |
| Caching | [Tier 1 · 03](../../../02_Tier%201%20Core%20Classic/03_Design%20a%20Distributed%20Cache/README.md) | The exact cache |
| Event aggregation | [Tier 1 · 17](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md) | Cost tracking |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **An LLM gateway** | A central proxy to every model provider |
| **A canonical schema and adapters** | A unified format and per-provider translation |
| **A model alias** | A name for applications, backed by routing configuration |
| **A capability matrix** | What a model supports: tools, context, formats |
| **A fallback chain** | Equivalent models in case of failure |
| **Reserving tokens** | max_tokens before the response, the difference returned after |
| **A semantic cache** | Answering a request that's similar in meaning |
| **Prompt caching** | A provider's discount on a repeated prefix |
| **Showback / chargeback** | Reporting teams' costs, or billing them internally |
| **Guardrails** | Input and output checks |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do you evaluate quality when changing the model behind an alias?</b></summary>

A set of reference requests per scenario (from logs, labeled) runs on the old and new model; automatic metrics and evaluations are compared (including a judge model and human review of a sample). Then a canary rollout on a share of traffic, monitoring complaints and business metrics.
</details>

<details>
<summary><b>How do you support agents with long loops of tool calls?</b></summary>

The gateway sees each iteration as a separate request; it helps to pass an agent session ID for tracing and accounting, to cap the number of iterations and the total budget per session, and to detect looping (repeated identical calls).
</details>

<details>
<summary><b>Should the gateway count tokens itself or trust the provider?</b></summary>

For limits before sending — count them yourself (with the model's tokenizer, or an estimate), otherwise there's nothing to reserve. For cost tracking — use the provider's usage as the source of truth and reconcile it against your estimate: discrepancies point to adapter bugs or changes at the provider.
</details>

<details>
<summary><b>How do you plug in in-house models?</b></summary>

As another provider: an adapter to your own inference server (e.g. vLLM with an OpenAI-compatible API), its own health metrics, and a cost computed from GPU-hour costs. The router can send bulk simple jobs there and hard ones to external providers.
</details>

<details>
<summary><b>How do you ensure a provider doesn't use the data for training?</b></summary>

Use only providers and plans with contractual guarantees (zero data retention, opting out of training) in the routes for sensitive applications; a sensitivity label on the application that the router applies as a filter.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Applications calling providers directly | No cost control, keys everywhere | A single gateway |
| Specific models in application code | Switching providers needs changes everywhere | Aliases |
| Falling back to a model with different capabilities | The application breaks | Fallback only to equivalents |
| Retrying 400 errors | Pointless costs | Retry only transient errors |
| A transparent retry after tokens were sent | A glued-together, meaningless response | An error or an explicit restart |
| Limits in requests | Long requests evade the provider's limit | Limits in tokens, with a reservation |
| Not returning the reservation | Underusing limits | Adjusting after the response |
| A semantic cache for everyone and everything | Wrong answers, leaks | An option, a threshold, isolation |
| Logs containing personal data | Risks and violations | Redaction, retention |
| A gateway with no degraded modes | A Redis failure = every LLM feature fails | Degrading each dependency |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> A stateless gateway across several regions with a single API (a canonical schema + provider adapters, including streaming) and model aliases (chains, weights, pinned versions, a capability matrix). The pipeline: authentication with a team key → quotas in tokens and budgets in $ (reserving max_tokens, returning the difference), input checks (redacting personal data, injections) → a cache (exact by hash for deterministic tasks; semantic — optional, with a high threshold and tenant isolation) → a router (capabilities, the data's region, health via circuit breakers, remaining global provider limits in Redis, cost, latency, request difficulty) → an adapter. Retry only transient errors, with a budget and jitter; fallback before the first token transparently, after it — an error or an explicit restart. Accounting events via Kafka: tokens (including cached ones) × versioned prices, reports per team, reconciliation with invoices, anomaly alerts. Logs with redaction and retention periods; provider keys only in the gateway's secrets store. Every gateway dependency has a degraded mode — the gateway is more reliable than any provider.

### Self-check

- [ ] I can explain the gateway's value: reliability, costs, safety
- [ ] I can describe adapters and model aliases
- [ ] I can list the routing policies and the order of filters
- [ ] I can tell which errors to retry and which not to
- [ ] I can explain the fallback problem while streaming
- [ ] I can design provider limits and team quotas in tokens
- [ ] I can compare the exact and semantic caches and name the risks
- [ ] I can design cost tracking and anomaly alerts
- [ ] I can describe logging with redaction and guardrails
- [ ] I can make the gateway more reliable than the providers

### Further reading

- LiteLLM, Portkey, Kong AI Gateway and Cloudflare AI Gateway documentation — examples of LLM gateways
- Providers' documentation on limits (TPM/RPM) and prompt caching
- The [Tier 2 · 4E · 01](../01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md) and [Tier 1 · 02 Rate Limiter](../../../02_Tier%201%20Core%20Classic/02_Design%20a%20Rate%20Limiter%20or%20Abuse%20Protection/README.md) walkthroughs
- The [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md) topic
