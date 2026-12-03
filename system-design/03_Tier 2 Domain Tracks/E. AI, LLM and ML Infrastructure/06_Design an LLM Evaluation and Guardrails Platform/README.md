**English** | [Русский](README.ru.md)

# Tier 2 · 4E · 06. An LLM Evaluation and Guardrails Platform

> **Level:** Medium · **Interview time:** 45 min · **Study time:** ~4 h
> **Key aspects:** why testing LLMs is hard, evaluation datasets and their size, scorers (deterministic, similarity-based, a judge model) and their biases, running evaluations at scale and gating releases in CI, online monitoring of quality and drift, a guardrails pipeline within a latency budget, red teaming, data privacy and cost
> **Builds on:** [Tier 2 · 4E · 02 LLM Gateway](../02_Design%20an%20LLM%20Gateway%20or%20Router/README.md#13-deep-dive-7-logging-observability-and-guardrails), [Tier 2 · 4E · 03 RAG](../03_Design%20a%20RAG%20Pipeline/README.md#14-deep-dive-8-evaluating-quality-observability-and-cost), [Tier 2 · 4E · 04 Agents](../04_Design%20an%20Agentic%20AI%20System/README.md#14-deep-dive-8-observability-evaluation-and-budgets), [Tier 2 · 4D · 05 Fraud](../../D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/05_Design%20a%20Real-Time%20Fraud%20Detection%20System/README.md#12-deep-dive-6-safely-rolling-out-rules-and-models), [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md)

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
7. [Deep Dive 1: Why Testing LLMs Is Hard](#7-deep-dive-1-why-testing-llms-is-hard)
8. [Deep Dive 2: Datasets](#8-deep-dive-2-datasets)
9. [Deep Dive 3: Scorers and the Judge Model](#9-deep-dive-3-scorers-and-the-judge-model)
10. [Deep Dive 4: Running Evaluations and Gating Releases](#10-deep-dive-4-running-evaluations-and-gating-releases)
11. [Deep Dive 5: Online Monitoring](#11-deep-dive-5-online-monitoring)
12. [Deep Dive 6: Guardrails in Production](#12-deep-dive-6-guardrails-in-production)
13. [Deep Dive 7: Red Teaming](#13-deep-dive-7-red-teaming)
14. [Deep Dive 8: Data, Privacy and Cost](#14-deep-dive-8-data-privacy-and-cost)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Ordinary code is checked with tests: input 2 + 2, expect 4. LLM features **have no single correct answer**, the model is **non-deterministic**, and a small prompt change can improve some answers while spoiling others. Without systematic evaluation, teams ship changes "by eye" and learn about regressions from user complaints.

The platform solves two problems: **measuring quality** (before release and in production) and **protecting** users and the company from harmful responses in real time.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Testing non-deterministic systems | Datasets, repeated sampling, statistics |
| Evaluating open-ended answers | The judge model and its biases |
| CI/CD for LLMs | Gating releases on regressions |
| Observability | Online evaluations, drift, feedback |
| Systems on the critical path | Guardrails within a latency budget, streaming |
| Safety | Red teaming, injections, leaks |

> [!TIP]
> A good framing: "**Offline evaluations** answer 'did it get better?' before release, **online monitoring** answers 'is everything fine right now?', and **guardrails** answer 'may this particular response be shown?'. Three loops with different requirements for latency and accuracy."

---

## 1. Problem Statement

> 🎤 "100 teams at a company build LLM features. Design a platform: evaluations before release (a prompt or model change mustn't quietly degrade quality), quality monitoring in production, and safety filters on every response."

**Scenarios:**

```
A team changes the support bot's prompt → CI runs 1,000 examples → "helpfulness −4%, significant" → the release is blocked
A provider updated a model → online evaluations show a rise in "unsupported claims" in RAG answers → an alert
A user tries to extract the system prompt → a guardrail blocks it
A response contains another customer's card number → the output filter masks it before display
User complaints automatically land in the dataset for the next evaluations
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
| How many evaluation runs? | ~2,000 per day (every PR, model changes), ~1,000 examples each | Millions of generations and scorings per day |
| Production traffic? | ~5,000 requests/s through the gateway | Online evaluation on a sample |
| Guardrails? | On 100% of traffic, ≤ 50–100 ms of added latency | Fast classifiers, parallelism |
| How fast must production regressions be noticed? | Within hours | Online evaluations, alerts |
| Who evaluates? | Automatically + humans for disputed cases | A judge model, a labeling queue |
| Production data in evaluations? | Yes, but with redaction and consent | Privacy |
| Feature types? | Chats, RAG, data extraction, agents | Different scorers |

### Functional requirements

1. Versioned evaluation datasets.
2. Running evaluations: a target (model + prompt + configuration), a dataset, scorers; comparison with a baseline version.
3. Gating releases in CI by rules.
4. Online evaluation of a sample of production traffic, dashboards, alerts.
5. Real-time guardrails on input and output.
6. A human labeling queue.
7. Red teaming.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Offline evaluation time | Minutes per PR | Don't slow down development |
| Statistical reliability | A regression is declared only on a significant difference | Otherwise noise blocks releases |
| Guardrail latency | ≤ 50–100 ms added | Don't degrade the product |
| Guardrail recall | High for critical categories | Harm and leaks |
| False positives | Low | Blocking honest requests annoys users |
| Privacy | Personal data redacted, access restricted | The law and trust |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Offline:    2,000 runs × 1,000 examples = 2M generations + ~2M judge scorings per day
            ≈ 4M model calls per day ≈ 46/s on average, with peaks during PR rushes
Online:     5,000 requests/s × a 2% sample = 100 judge scorings/s
Guardrails: 5,000/s × 2 checks (input and output) = 10,000 classifications/s
            → small, fast models on GPUs/CPUs, not a large LLM
Traces:     5,000/s × ~10 KB ≈ 50 MB/s ≈ 4 TB per day (before sampling and redaction)
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Millions of calls for evaluations | Caching generations, a cheap judge, limits via the gateway |
| Guardrails at 10,000/s | Specialized classifiers, not an LLM per request |
| Online evaluations — only a sample | Stratified and targeted sampling |
| Traces are terabytes | Sampling, redaction, retention periods |

---

## 4. API

⏱️ 2 min

```http
POST /v1/datasets            { name, examples: [{ input, reference?, tags, rubric? }] }  → a dataset version
POST /v1/eval-runs
{
  "target":   { "model": "default-large", "prompt_version": "support-v42", "config": {...} },
  "baseline": { "prompt_version": "support-v41" },
  "dataset":  "support-golden@v7",
  "scorers":  ["json_valid", "helpfulness_judge", "groundedness_judge"],
  "samples_per_example": 3
}
→ { run_id, status } … → a report: metrics, the difference from the baseline, significance, regressed examples

POST /v1/guardrails/check    { app_id, stage: "input" | "output", text, context? }
→ { action: "allow" | "block" | "redact", categories: [...], redacted_text? }

The tracing SDK: spans for model calls, tools, retrieval → the platform
```

---

## 5. Data Model

⏱️ 3 min

| Data | Store | Why |
|:-----|:------|:----|
| Datasets (versioned examples, tags, references, rubrics) | A DB + object storage | Reproducible evaluations |
| A registry of prompt, model and configuration versions | A DB | Exactly what was evaluated |
| Runs and per-example results (outputs, scores, judge rationales) | A columnar store | Aggregations, comparisons, finding regressions |
| Production traces (sampled, redacted) | Object storage + an index | Online evaluations and debugging |
| Online metrics | A TSDB | Dashboards, alerts |
| Human labels | A DB | Calibrating judges, "golden" answers |
| Guardrail policies per application | Versioned configuration | Changes without a deploy |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    subgraph Offline["Offline evaluations"]
        CI["🔧 CI: a PR, a model change"] --> RUN["🏃 The evaluation runner<br/>a queue, workers"]
        DS[("📚 Datasets")] --> RUN
        RUN -->|"generations"| GW["🚪 The LLM gateway"]
        RUN --> SC["⚖️ Scorers:<br/>rules, similarity, a judge"]
        SC --> RES[("📊 Results")]
        RES --> GATE["🚦 A report and release gating"]
    end

    subgraph Online["Production"]
        APP["🧩 Application"] --> GR["🛡️ Guardrails: input"]
        GR --> GW
        GW --> GRO["🛡️ Guardrails: output"]
        GRO --> APP
        GW -->|"traces"| SMP["🎯 Sampling"]
        SMP --> OSC["⚖️ Asynchronous online evaluations"]
        OSC --> MET[("📈 Metrics, alerts")]
        APP -->|"user ratings"| MET
    end

    OSC -->|"bad examples"| HUM["👥 Human labeling"]
    HUM --> DS
    RT["🗡️ Red teaming"] --> DS
```

🗣️ "Three loops:
- **offline**: CI runs an evaluation of a version against the baseline on datasets; generations go through the gateway, scorers assign scores, and a report with statistics decides whether to block the release;
- **online**: production traces → sampling → asynchronous scorers → metrics and alerts; plus user signals;
- **guardrails**: synchronous input and output checks on every request.

Bad examples from production and red-teaming findings feed the datasets — **a feedback loop**."

---

## 7. Deep Dive 1: Why Testing LLMs Is Hard

> 🎤 "Why can't you just write ordinary tests?"

| Difficulty | Example | What to do |
|:-----------|:--------|:-----------|
| **No single correct answer** | "Explain returns" — hundreds of good phrasings | Scoring by criteria (a rubric), not exact matching |
| **Non-determinism** | The same request — different responses | Several samples per example, statistics |
| **Sensitivity to changes** | A new sentence in the prompt helped in 50 cases and spoiled 30 | A broad dataset, per-example comparison |
| **The long tail** | Rare scenarios break unnoticed | Coverage tags, targeted datasets |
| The provider changes the model | Behavior changes without your release | Online monitoring, pinning versions |

### The evaluation pyramid

```
            ┌──────────────────────┐
            │  A/B in production    │  ← real product metrics, expensive and slow
            ├──────────────────────┤
            │  Human evaluation     │  ← accurate, expensive, sampled
            ├──────────────────────┤
            │  A judge model        │  ← scalable, needs calibration
            ├──────────────────────┤
            │  Deterministic checks │  ← format, schema, key facts — cheap, on every PR
            └──────────────────────┘
```

---

## 8. Deep Dive 2: Datasets

> 🎤 "Where do evaluation examples come from, and how many do you need?"

### Sources

| Source | Pros | Cons |
|:-------|:-----|:-----|
| Experts write examples and references | Quality, coverage of important scenarios | Expensive, slow |
| **A production sample** | The real distribution | Redaction, labeling needed |
| **Failures from production** (complaints, low ratings) | Exactly what breaks | Skewed toward problems |
| Synthetic (model-generated) | Fast, plentiful | May be unrealistic; check a sample |
| Adversarial / red teaming | Safety | Narrow |

| Decision | Why |
|:---------|:----|
| **Dataset versions** | Comparisons are reproducible; a dataset change isn't confused with a model change |
| **Coverage tags** (topic, language, difficulty, user type) | Metrics by slice: "it got worse in Polish" |
| A separate held-out set not used for prompt tuning | Otherwise the prompt gets "fitted" to the evaluation |

### How many examples

```
A pass rate p = 0.90, n = 1,000 examples
The standard error of a proportion: √(p(1−p)/n) = √(0.09/1,000) ≈ 0.0095
The standard error of the difference between two independent versions ≈ 0.0095 × √2 ≈ 0.0134

A drop from 90% to 87% (3 points) ≈ 2.2 standard errors → significant at ~95%
A 1-point drop on 1,000 examples can't be statistically distinguished from noise
```

📘 **A paired comparison** (the same examples for both versions, compared example by example) reduces variance and detects smaller changes at the same volume.

> [!IMPORTANT]
> **Senior+ signal:** tie dataset size to **statistical significance** and propose a paired comparison. Otherwise CI will block releases because of noise or miss real regressions.

---

## 9. Deep Dive 3: Scorers and the Judge Model

> 🎤 "How do you automatically score an answer that has no single correct version?"

### Types of scorers

| Scorer | Examples | When |
|:-------|:---------|:-----|
| **Deterministic** | Valid JSON, schema conformance, length, regular expressions, the presence of required facts, tests for generated code | Structured tasks — cheap and reliable |
| Similarity-based | Embedding similarity to a reference | A coarse check; poor at distinguishing subtle errors |
| **A judge model** | Scoring by rubric (1–5), pairwise A/B comparison, comparison to a reference | Open-ended answers |
| Specialized | Groundedness in RAG (is it supported by sources), retrieval recall; an agent's trajectory | RAG, agents (see [4E · 03](../03_Design%20a%20RAG%20Pipeline/README.md#14-deep-dive-8-evaluating-quality-observability-and-cost), [4E · 04](../04_Design%20an%20Agentic%20AI%20System/README.md#14-deep-dive-8-observability-evaluation-and-budgets)) |

### The judge model's biases

| Bias | What happens | Protection |
|:-----|:-------------|:-----------|
| **Position** | In a pairwise comparison it prefers the first (or second) option | Run both orders; count only consistent decisions |
| **Length** | It prefers longer answers | A rubric that explicitly penalizes padding; controlling for length |
| **Its own model** | It prefers answers from models in its own family | A judge from a different family, or an ensemble |
| Instability | Different scores on repeats | Temperature 0, several runs |

| Practice | Why |
|:---------|:----|
| **Calibration against human labels** | The judge's agreement with humans (e.g. Cohen's kappa) on a sample; a judge that disagrees with humans is useless |
| Concrete rubrics | "Does it answer the question; are there factual errors; is the tone right" beats "rate the quality" |
| A rationale before the score | The judge explains first, then scores — more stable |
| The judge's version is pinned | Changing the judge changes the scale — compare only with the same judge |

---

## 10. Deep Dive 4: Running Evaluations and Gating Releases

> 🎤 "How do you run 1,000 examples on every PR within minutes?"

| Decision | Why |
|:---------|:----|
| A job queue and a worker pool | Running thousands of generations in parallel |
| **Limits via the LLM gateway** | Evaluations don't eat production's limits (a separate priority class, see [4E · 02](../02_Design%20an%20LLM%20Gateway%20or%20Router/README.md#10-deep-dive-4-provider-limits-and-team-quotas)) |
| **Caching generations** by (model, version, prompt, input, parameters) | The baseline isn't recomputed on every PR |
| Several samples per example | Accounting for non-determinism |
| A fast set per PR + the full set nightly | Minutes per PR, full coverage once a day |

### Gating rules

```
For each key metric:
  difference = new − baseline
  if difference < −threshold AND statistically significant → block
  if the difference is within noise → let it through, show it in the report

Plus "hard" checks: invalid JSON ≤ 0.5%, not a single failure on the safety set
```

### The report

- A summary of metrics with confidence intervals by slice (tags).
- **A list of regressed examples**: "was good — became bad", with the responses and the judge's rationale.
- A list of improved examples.
- The new version's cost and latency.

📘 It's the same safe-rollout cycle as for anti-fraud rules (see [4D · 05](../../D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/05_Design%20a%20Real-Time%20Fraud%20Detection%20System/README.md#12-deep-dive-6-safely-rolling-out-rules-and-models)): a check on historical data → shadow mode → a canary → full rollout.

---

## 11. Deep Dive 5: Online Monitoring

> 🎤 "The offline evaluation passed. How do you make sure things are fine in production?"

### Sampling

| Sampling type | Why |
|:--------------|:----|
| Random (e.g. 1–2%) | An unbiased estimate of overall quality |
| **Stratified** by feature, language, plan | Enough examples for each slice |
| **Targeted**: negative user ratings, repeated questions, long conversations, guardrail triggers | Finding problems faster |

### Signals

| Signal | What it shows |
|:-------|:--------------|
| Online judge scores | Quality by rubric |
| **Implicit user signals** | Repeating the question, editing the answer, copying, abandoning the session |
| Explicit ratings (👍/👎) | Direct feedback, but sparse and biased |
| **Input drift** | The distribution of query embeddings or topics changed — new scenarios the model wasn't tested on |
| Technical | Latency, errors, the model's refusal rate |

| Decision | Why |
|:---------|:----|
| Metrics by version (model, prompt) | You can see which change had an effect |
| Alerts on deviations from the baseline | A regression within hours, not via complaints |
| A/B and canary rollouts with online metrics | The final check on real users |
| Bad examples → labeling → datasets | The next offline evaluation already checks that case |

---

## 12. Deep Dive 6: Guardrails in Production

> 🎤 "Every response must be checked, adding no more than 50–100 ms. How?"

### The pipeline

```mermaid
flowchart LR
    IN["A request"] --> IC["Input checks:<br/>personal data,<br/>jailbreaks / injections,<br/>forbidden topics"]
    IC -->|"ok"| M["The model"]
    IC -->|"a violation"| BL["A refusal / a safe response"]
    M --> OC["Output checks:<br/>toxicity, data leaks,<br/>policy, groundedness,<br/>schema"]
    OC -->|"ok"| OUT["The response"]
    OC -->|"a violation"| ACT["Block / redact /<br/>regenerate"]
```

### Staying within latency

| Technique | How |
|:----------|:----|
| **Small, specialized classifiers** | Milliseconds on a GPU/CPU instead of seconds with a large LLM |
| **Parallelism** | The input check runs simultaneously with the start of generation; on a violation, generation is cancelled |
| Checking output **in windows while streaming** | Check the accumulated text every N tokens, with a small buffer before display |
| A cascade | A cheap check on everything, an expensive one (an LLM) only for borderline cases |
| Deterministic rules | Regular expressions for card numbers and API keys — instant |

### Actions

| Action | When |
|:-------|:-----|
| Allow | No violations |
| **Redact** | Personal data in the response (a card number → `****4411`) |
| Refuse with a safe response | A forbidden topic, a jailbreak attempt |
| Regenerate | An invalid format, a style-policy violation |
| Escalate to a human | High risk (e.g. signs of a crisis situation) |

### Per-application policies

📘 A children's bot and an internal developer tool need different rules. Policies are **versioned configuration** at the application level: which categories to check, thresholds, actions. Policy changes go through the same validation cycle as prompts.

> [!WARNING]
> Overly strict guardrails do harm too: a user refused a normal question leaves. You need to measure **both recall and the false positive rate** on labeled datasets and choose thresholds deliberately.

---

## 13. Deep Dive 7: Red Teaming

> 🎤 "How do you find vulnerabilities before users find them?"

| Practice | How |
|:---------|:----|
| **Attack suites** | Known jailbreak techniques, injections, attempts to extract the system prompt or data |
| **Automated attack generation** | An attacker model generates variations; a judge model scores success |
| A metric | The attack success rate by category for each model and prompt version |
| Manual red teaming | Experts before major releases |
| The loop | Successful attacks → safety datasets (which block a release on failure) and training guardrail classifiers |

---

## 14. Deep Dive 8: Data, Privacy and Cost

### Privacy

| Decision | Why |
|:---------|:----|
| **Redacting** personal data in traces before storage | The law and leak risks |
| Consent and application settings | Some products forbid using their data for evaluations |
| Role-based access, an access log | Who viewed users' responses |
| Retention periods | Minimization |
| Labelers see only what's necessary | The principle of least access |

### Human labeling

| Decision | Why |
|:---------|:----|
| Labeling queues with instructions and rubrics | Consistency |
| **Inter-annotator agreement** | Checking label quality; low agreement means an unclear rubric |
| Prioritizing disputed cases | Where the judge is unsure or disagrees with user signals |

### Cost

| Item | How to reduce it |
|:-----|:-----------------|
| Generations for evaluations | Caching, a fast set per PR, the full set nightly |
| The judge model | A cheap judge for bulk scoring, an expensive one for calibration and disputed cases |
| Online evaluations | Sampling, targeted sampling instead of full coverage |
| Guardrails | Small models, cascades |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A small dataset | Noise blocks releases or misses regressions | Sizing by statistics, a paired comparison |
| A prompt fitted to the dataset | A false improvement | A separate held-out set |
| A biased judge | Wrong conclusions | Calibration on humans, both orders, a different judge |
| Changing the judge | Incomparable metrics | A pinned judge version |
| Evaluations ate production's limits | Users get refusals | A separate priority in the gateway |
| A provider updated the model | A silent regression | Online monitoring, pinning versions |
| Slow guardrails | Higher latency | Small classifiers, parallelism |
| Overly strict guardrails | Refusing honest users | Measuring false positives, thresholds |
| New scenarios in production | Not covered by evaluations | Input drift, growing the datasets |
| Personal data in traces | Violations | Redaction, access, retention |

---

## 16. What Changes at 10x Scale

> 🎤 "1,000 teams and 50,000 requests per second?"

| Change | Why |
|:-------|:----|
| **Self-service**: templates for scorers and datasets | Teams configure things themselves |
| **Trained specialized judges** (distillation) | The cost of bulk scoring |
| **Guardrails closer to applications** (a sidecar) | Latency |
| **Shared safety datasets** for the whole company | A uniform level of protection |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| The LLM gateway, logs, guardrails | [Tier 2 · 4E · 02](../02_Design%20an%20LLM%20Gateway%20or%20Router/README.md) | The integration point |
| Evaluating RAG | [Tier 2 · 4E · 03](../03_Design%20a%20RAG%20Pipeline/README.md) | Groundedness, retrieval recall |
| Evaluating agents | [Tier 2 · 4E · 04](../04_Design%20an%20Agentic%20AI%20System/README.md) | Trajectories |
| Safe rollouts | [Tier 2 · 4D · 05](../../D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/05_Design%20a%20Real-Time%20Fraud%20Detection%20System/README.md) | Shadow, canary |
| Metrics and alerts | [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md) | Online monitoring |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **An offline evaluation (eval)** | Running a version on a dataset before release |
| **A golden set** | A set of examples with references for regular checks |
| **A rubric** | The criteria an answer is scored by |
| **A judge model (LLM-as-judge)** | A model that scores another model's answers |
| **Judge biases** | Position, length, its own model |
| **A paired comparison** | Two versions on the same examples |
| **Release gating** | Blocking a rollout on a significant regression |
| **Input drift** | A change in the distribution of requests |
| **Guardrails** | Real-time input and output checks |
| **A check cascade** | Cheap checks on everything, expensive ones on borderline cases |
| **Red teaming** | Finding vulnerabilities through attacks |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do you evaluate multi-turn conversations?</b></summary>

Datasets of whole conversations (rather than individual turns), simulating the user with a model following a scenario, and scoring at the conversation level: was the goal achieved, how many turns did it take, were there errors along the way. It's more expensive, so — smaller datasets and nightly runs.
</details>

<details>
<summary><b>How do you know a judge model is any good?</b></summary>

Assemble a dataset with human scores (several labelers, high agreement) and measure the judge's agreement with humans; the judge should agree with humans no worse than humans agree with each other. Repeat whenever the judge or rubric changes.
</details>

<details>
<summary><b>How do you detect hallucinations in production?</b></summary>

For RAG — a groundedness check: each claim in the answer is matched against the retrieved sources (by a judge model or a specialized classifier). Without sources it's harder: checking the consistency of several samples, user signals, sampled fact-checking.
</details>

<details>
<summary><b>Do you need guardrails if the model provider already filters?</b></summary>

Yes: the provider has general rules, while the company has its own — leaks of its own data, forbidden topics, brand tone, legal restrictions. Plus, when you switch providers, protection must stay the same.
</details>

<details>
<summary><b>How do you evaluate personalized responses?</b></summary>

Include user context in the examples (a synthetic profile, history), score both overall quality and the use of personal context, and check that one user's data never appears in responses to others.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Evaluating "by eye" on 10 examples | Regressions go unnoticed | Versioned datasets, statistics |
| Exact matching for open-ended answers | Good answers count as errors | Rubrics, a judge model |
| One run per example | Non-determinism noise | Several samples |
| Blocking on any drop | Noise blocks releases | A threshold + significance |
| Trusting a judge without calibration | Systematic errors | Agreement with humans |
| Tuning the prompt on the held-out set | Overfitting to the evaluation | A separate set |
| Offline evaluations only | Provider changes and new scenarios go unnoticed | Online monitoring, drift |
| An LLM judge as a guardrail on every request | Seconds of latency, expensive | Small classifiers, cascades |
| Measuring only guardrail recall | Many false refusals | Both recall and false positives |
| Traces with personal data and no redaction | Violations | Redaction, access, retention |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Three loops. Offline: versioned datasets (experts, production samples and failures, synthetic data, attacks) with coverage tags; CI runs the target against the baseline with several samples per example through the gateway (a separate priority, cached generations); scorers — deterministic (schema, facts, tests), similarity-based, and a judge model by rubric or pairwise (both orders, a judge from a different family, calibrated against humans, a pinned version); gating on a drop below a threshold with statistical significance (1,000 examples catch ~3 points; a paired comparison — less), and a report listing regressed examples. Online: traces → random, stratified and targeted sampling → asynchronous scoring + implicit and explicit user signals + input drift → metrics by version and alerts; bad examples → labeling → datasets. Guardrails: small classifiers and rules on input and output, in parallel with generation, in windows while streaming, with a cascade to an LLM for borderline cases; actions — allow, redact, refuse, regenerate, escalate; per-application policies; measure both recall and false positives. Red teaming feeds the safety datasets. Redaction and role-based access for production data.

### Self-check

- [ ] I can explain why testing LLMs is hard, and the evaluation pyramid
- [ ] I can name dataset sources and why versions and tags matter
- [ ] I can compute what change is detectable on 1,000 examples
- [ ] I can compare the types of scorers
- [ ] I can name the judge model's biases and the protections
- [ ] I can design running evaluations and the gating rules in CI
- [ ] I can design online monitoring with sampling and drift
- [ ] I can fit guardrails into a latency budget
- [ ] I can describe red teaming and the feedback loop
- [ ] I can ensure the privacy of production data in evaluations

### Further reading

- Zheng et al., *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena* (NeurIPS 2023)
- Liang et al., *Holistic Evaluation of Language Models (HELM)* (2022)
- Perez et al., *Red Teaming Language Models with Language Models* (2022)
- Inan et al., *Llama Guard: LLM-based Input-Output Safeguard for Human-AI Conversations* (2023)
- The [Tier 2 · 4E · 02](../02_Design%20an%20LLM%20Gateway%20or%20Router/README.md) and [Tier 2 · 4E · 03](../03_Design%20a%20RAG%20Pipeline/README.md) walkthroughs
