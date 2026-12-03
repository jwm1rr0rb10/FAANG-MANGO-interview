**English** | [Русский](README.ru.md)

# Tier 2 · 4J · 07. Updating and Versioning Models on Edge Devices

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** what a "model version" means on a device (trained model, compiled variants per hardware, a package with metadata), compatibility with software, sensors and calibration, validation before the fleet (evaluation, replaying recorded drives, simulation, testing on real hardware), shadow mode across the fleet, canary on a share of the fleet with gates on per-kilometre metrics, statistics of rare events and proxy metrics, delivery and atomic activation, automatic local and remote rollback, the long tail of versions, auditing "which model was driving", updating models on satellites
> **Builds on:** [Tier 2 · 4J · 06 Edge AI](../06_Design%20Edge%20AI%20Inference%20on%20Vehicles%20or%20Satellites/README.md#12-deep-dive-6-on-device-monitoring-and-shadow-mode), [Tier 2 · 4J · 02 OTA](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md#11-deep-dive-5-a-staged-rollout-and-gates), [Tier 2 · 4G · 06 Zero-downtime](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md#9-deep-dive-3-canaries-and-automated-analysis), [Tier 2 · 4E · 09 ML Inference](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.md#12-deep-dive-6-rolling-out-and-hot-swapping-models), [Tier 2 · 4G · 07 Experimentation](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md)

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

---

## 📑 Contents

0. [What This Problem Teaches](#0-what-this-problem-teaches)
1. [Problem Statement](#1-problem-statement)
2. [Clarifying Questions and Requirements](#2-clarifying-questions-and-requirements)
3. [Capacity Estimates](#3-capacity-estimates)
4. [Interfaces](#4-interfaces)
5. [Data and Artifacts](#5-data-and-artifacts)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: What a Model Version Is](#7-deep-dive-1-what-a-model-version-is)
8. [Deep Dive 2: Compatibility with Software, Sensors and Calibration](#8-deep-dive-2-compatibility-with-software-sensors-and-calibration)
9. [Deep Dive 3: Validation Before the Fleet](#9-deep-dive-3-validation-before-the-fleet)
10. [Deep Dive 4: Shadow Mode Across the Fleet](#10-deep-dive-4-shadow-mode-across-the-fleet)
11. [Deep Dive 5: Canary on a Share of the Fleet and Gates](#11-deep-dive-5-canary-on-a-share-of-the-fleet-and-gates)
12. [Deep Dive 6: Delivery and Activation](#12-deep-dive-6-delivery-and-activation)
13. [Deep Dive 7: Rollback](#13-deep-dive-7-rollback)
14. [Deep Dive 8: The Long Tail of Versions, Auditing and Satellites](#14-deep-dive-8-the-long-tail-of-versions-auditing-and-satellites)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In the [previous problem](../06_Design%20Edge%20AI%20Inference%20on%20Vehicles%20or%20Satellites/README.md) we looked at how a model **runs** on a car or a satellite. The question here is different: how do you **change** that model on a million devices without making a single one of them worse?

In a cloud service, rolling out a model means replacing a file on a hundred servers, and you can roll it back in a minute ([4E · 09](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.md#12-deep-dive-6-rolling-out-and-hot-swapping-models)). On a fleet of cars it is much harder:

- the model **controls a physical object**, so a mistake costs an accident, not a percent of conversion;
- the devices are **different**: several hardware generations, different camera sets, every car with its own calibration;
- the devices are **not always online**: a "one-minute" rollback is impossible, and the decision to roll back often has to be made by the car itself;
- **bad behaviour is rare**: accidents happen once per millions of kilometres, so an ordinary canary that "compares errors for an hour" does not work;
- the model **does not live alone**: it is tied to the software version, the output format, the scheduler and the calibration.

This is a **release engineering** problem: versions, compatibility, staged rollout, statistics and rollback — in a world where every mistake is physical.

| What is being tested | Where it shows up in the problem |
|:---------------------|:---------------------------------|
| Versioning artifacts | Model, hardware variants, package |
| Managing compatibility | Contracts with software, sensors, calibration |
| Validation before release | Replaying drives, simulation, real hardware |
| Safe rollout | Shadow mode, canary, gates |
| Statistical thinking | Rare events, proxy metrics, stratification |
| Fault tolerance | Local and remote rollback |
| Working with a heterogeneous fleet | Long tail of versions, offline devices |

> [!TIP]
> A good opening: "To me a model is a release just like firmware, with one twist: its behaviour cannot be fully verified by tests. So the release goes in steps — evaluation, replaying drives, shadow mode, a small share of the fleet — and every step has a **numeric gate** and a **ready rollback** that the car can perform on its own, without the cloud."

---

## 1. Problem Statement

> 🎤 "Design a system for updating and versioning neural network models on a fleet of 1 million cars with driver assistance (and, as a variation, on a satellite constellation). Models are retrained every few weeks. You need to deliver new versions, validate them, roll them out in stages and roll them back when there are problems."

**Scenarios:**

```
A new perception model is trained → evaluation on hard-case sets → replay of 100k recorded drive segments
The model is compiled for 3 hardware generations → latency and energy checked on real boards
The model goes to 100% of the fleet in shadow mode → computes but does not control → disagreements with the old one are collected
1% of the fleet gets the model in active mode → gates: driver interventions per 10k km, hard braking, deadline misses
A car notices that the new model misses deadlines → reverts to the previous version on its own and reports it
A satellite receives a new image-selection model during a contact window → checks the signature and runs in shadow mode until confirmed from the ground
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| Interfaces and data | 3 min |
| High-level design | 5 min |
| Deep dives | 26 min |
| Wrap-up | 2 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Fleet size? | 1M cars, ~50 km per day on average | 50M km per day — statistics on kilometres |
| How many hardware generations? | 3 accelerator generations, 4 camera configurations | One model → several compiled variants |
| Model size? | ~0.4 GB (INT8) per variant, the whole model set ~1.5 GB | Delivery over Wi-Fi, cellular only for small ones |
| How often are new models released? | Every 2–4 weeks, urgent fixes more often | The release pipeline is automated |
| Is the model separate from firmware? | We want to update models more often than firmware | Compatibility contracts are needed |
| Connectivity? | Cellular and Wi-Fi, some cars offline for weeks | The car decides on rollback, long tail of versions |
| Regulators? | A software update management system and an audit trail are required | Records of "which version was active" |
| Satellites? | Contact windows several times a day, uplink ~1 Mbit/s | Small updates, on-board verification |

### Functional requirements

1. A model registry: versions, lineage (data, code, hyperparameters), validation results.
2. Building variants for each hardware generation and sensor configuration.
3. Validation before the fleet: evaluation, replay, simulation, hardware.
4. Delivery through [OTA](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md) with signatures.
5. Shadow mode and staged rollout across fleet shares with gates.
6. Atomic activation and automatic rollback — local and remote.
7. Tracking versions on every device, auditing.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Release safety | The new version is not worse than the old one on safety metrics (with a given confidence) | Physical risk |
| Local rollback speed | Seconds, without connectivity | The car may be offline |
| Remote stop speed | Stopping a rollout in minutes, rollback of online cars in hours | Limit the damage |
| Compatibility | No car receives an incompatible model | Otherwise perception fails |
| Traceability | For any drive we know which versions were running | Investigations, regulators |
| Release throughput | A new model on 100% of the fleet in 2–4 weeks | Speed of improvement |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Fleet mileage:      1M cars × 50 km/day = 50M km/day
Canary 1%:          10k cars × 50 km = 500k km/day

Delivery volume:    0.4 GB × 1M cars = 400 TB for one model to everyone
                    the whole set (~1.5 GB) — ~1.5 PB
                    weight deltas barely help: retraining changes all weights
                    → delivery over Wi-Fi, via CDN, spread over days

Variants:           3 hardware generations × 4 camera configurations = up to 12 builds of one model
                    (some combinations do not exist, ~7 in practice)

Rare events (example):
  critical driver intervention — ~1 per 10k km
  to notice a 20% degradation (1 → 1.2):
    ~165 expected events are needed → ~1.65M km → ~3.3 days on 1% of the fleet
  a 2x degradation is visible after ~8 events → ~0.2 days
  accident — ~1 per 1M km (order of magnitude): noticing a 2x increase takes ~8M km → ~16 days on 1%
  → accidents are useless as a fast gate, proxy metrics are needed
```

📘 **Where 165 events comes from.** We know the baseline rate λ precisely — from the whole fleet on the old model. On the canary we expect E events if the model is no worse. The event count is Poisson, its spread is ≈ √E. To make an r-fold increase visible with 95% confidence (z = 1.645) and 80% power (z = 0.84), we need (r − 1)·E ≥ (1.645 + 0.84·√r)·√E, hence E ≈ ((1.645 + 0.84·√r) / (r − 1))². For r = 1.2 that is ~165, for r = 2 — ~8.

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| 400 TB per model | Wi-Fi, CDN, spread-out distribution ([OTA](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md#8-deep-dive-2-delta-updates-and-downloading)) |
| Up to 12 build variants | A registry with a compatibility matrix, automatic building and validation of each |
| A 20% degradation shows in days, not hours | The canary lasts days, gates have several stages |
| Accidents are too rare for a gate | Proxy metrics, shadow mode, simulation |

---

## 4. Interfaces

⏱️ 2 min

| Interface | Contents | Properties |
|:----------|:---------|:-----------|
| Training → registry | Trained model, lineage, evaluation metrics | Immutable versions |
| Registry → build | Model → compiled variants per hardware | Deterministic build, signature |
| Registry → rollout service | Package, targeting rules, gates | Declarative rollout plan |
| Rollout service → car | Assignment "which version in which mode" | Via OTA, signed |
| Car → cloud | Versions, mode, metrics, disagreements, rollbacks | [Telemetry](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md) |
| Operator → rollout service | Pause, resume, remote rollback | Audit, two-person approval for expansion |

```
POST /models/{name}/versions                → register a trained model
POST /models/{name}/versions/{v}/builds     → build for a set of hardware variants
POST /rollouts                              { package, stages, gates, targeting }
POST /rollouts/{id}:pause | :resume | :rollback
GET  /fleet/versions?model=perception       → distribution of versions across the fleet
```

---

## 5. Data and Artifacts

⏱️ 2 min

| Data | Where | Why |
|:-----|:------|:----|
| Model registry and lineage | Cloud, DB + object storage | Reproducibility, audit |
| Compiled variants | Object storage, CDN | Distribution |
| Package manifest (signed) | Together with the package | Compatibility check on the device |
| Rollout plan and gate state | Cloud | Release management |
| Version state of each device | Cloud (last known) | Long tail, targeting |
| Model slots (active, previous, candidate) | Device | Atomic swap and rollback |
| Log of activations and rollbacks | Device + telemetry | Audit, investigations |

**The model package manifest** is the central document of this problem:

```
package:          perception-v42
model:            perception, version 42 (training run-8812, data snapshot-2026-11-10)
build:            hw=gen3, camera_config=C, compiler=2.7.1, sha256=...
requires:
  runtime_api:    >= 5.2, < 6          ← version of the model runtime in firmware
  output_schema:  perception-out v7    ← output format the planner understands
  calibration:    camera-calib v3      ← camera calibration format
  sensors:        8 cameras, configuration C
budgets:          latency_p99 ≤ 18 ms, memory ≤ 450 MB, power ≤ 35 W (measured on gen3)
validation:       links to evaluation, replay, simulation, HIL reports
signature:        model release key (+ OTA chain signature)
```

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    TRAIN["🧪 Training"] --> REG["📚 Model registry<br/>versions and lineage"]
    REG --> BUILD["🔧 Variant build<br/>per hardware and sensors"]
    BUILD --> VAL["✅ Pre-fleet validation<br/>evaluation, drive replay,<br/>simulation, HIL"]
    VAL --> RO["🚦 Rollout service<br/>stages and gates"]
    RO --> OTA["📦 OTA and CDN<br/>signed packages"]
    OTA --> CAR["🚗 Car<br/>model slots,<br/>shadow and active mode"]
    CAR -->|"metrics, disagreements,<br/>rollbacks"| TEL["📊 Telemetry"]
    TEL --> GATE["📐 Gate evaluation"]
    GATE --> RO
    CAR -.->|"hard cases"| TRAIN
```

🗣️ "The key decisions:
- the **registry** stores immutable versions with full lineage: what data, what code, what metrics;
- one trained model turns into **several compiled variants** — one per hardware generation and sensor configuration, and each variant is validated separately;
- the **package** carries a manifest with compatibility requirements, and the device checks it itself before installing;
- the release goes in **stages**: pre-fleet validation → shadow mode → 1% active → 10% → 100%, and moving forward happens only through numeric gates;
- the car has **three slots**: the active model, the previous one and the candidate — rollback is local, instant and needs no connectivity;
- telemetry closes the loop: metrics go to the gates, hard cases go back to training."

---

## 7. Deep Dive 1: What a Model Version Is

> 🎤 "What exactly are you versioning? The model number?"

🗣️ "A model number is not enough. There are three levels, and mixing them up is dangerous."

| Level | What it is | Identifier |
|:------|:-----------|:-----------|
| **Trained model** | Weights after training, independent of hardware | Version + weight hash + lineage |
| **Compiled variant** | The model quantized and compiled for a specific accelerator and sensors | Artifact hash + compiler version + target |
| **Release package** | A set of variants + manifest + signature | Package version |

📘 **Why you cannot validate the "model" and then ship the "variant".** Quantization and compilation change behaviour: different rounding, fused operations, different accuracy on rare classes ([4J · 06](../06_Design%20Edge%20AI%20Inference%20on%20Vehicles%20or%20Satellites/README.md#8-deep-dive-2-optimizing-models-for-the-device)). Two builds of the same model for gen2 and gen3 are **different programs**. So every check is tied to the hash of a specific variant, not to "version 42".

### Lineage

For every version we store:
- a snapshot of the training data (a reference to an immutable dataset);
- the commit of the training code and the configuration;
- the compiler version and quantization parameters for each variant;
- the reports of all checks;
- who approved the release and when.

🗣️ "This is needed for three things: to **reproduce** the model during an investigation, to **understand** what changed between versions when behaviour got worse, and to **answer the regulator** about what data trained the model that was driving the car at the moment of an incident."

### Immutability and deterministic builds

- A version in the registry is **never overwritten**: a fix is a new version.
- The build is deterministic: identical inputs → identical hash. Otherwise "we rebuilt the same thing" may produce different behaviour.
- The compiler is a versioned dependency too. A compiler update = a new build of all variants and full validation.

> [!WARNING]
> A classic mistake is updating the compiler or the quantization library "without changing the model". The model's behaviour changes while the version in the registry stays the same. Any change to the build chain means a new variant with a new hash and new checks.

### The model set as a whole

The car runs not one model but a set: perception, prediction, planning, driver monitoring. They are linked by data formats.

| Approach | Pros | Cons |
|:---------|:-----|:-----|
| Each model separately | Faster releases | Combinatorial explosion of combinations, unexpected interactions |
| The whole set as one package | What gets validated is exactly what ships | Slower releases, a small fix drags everything along |
| **Linked groups** (perception + prediction together, driver monitoring separately) | Balance | Needs clear boundaries and contracts |

🗣️ "I would release **data-linked models as one package** and independent ones separately. The rule: if one model's output is another's input, their combination must be validated together."

---

## 8. Deep Dive 2: Compatibility with Software, Sensors and Calibration

> 🎤 "Models are updated more often than firmware. How do you avoid breaking the car?"

### Contracts

The model talks to the outside world through three contracts:

```
Input:        frame format, resolution, rate, camera calibration (camera-calib v3)
Environment:  the runtime API in firmware (runtime_api 5.x), available accelerator operations
Output:       result format for the planner (perception-out v7)
```

Each contract is versioned. The package manifest says which versions are required. **Before installing**, the car compares the manifest to its own state:

```mermaid
flowchart TD
    P["Package arrived"] --> S{"Signature<br/>valid?"}
    S -->|no| R1["Reject,<br/>report"]
    S -->|yes| H{"Hardware and cameras<br/>match?"}
    H -->|no| R2["Reject:<br/>wrong variant"]
    H -->|yes| RT{"runtime_api,<br/>output_schema,<br/>calibration<br/>compatible?"}
    RT -->|no| R3["Defer until<br/>firmware update"]
    RT -->|yes| M{"Memory and storage<br/>available?"}
    M -->|no| R4["Reject,<br/>report"]
    M -->|yes| OK["Install into<br/>the candidate slot"]
```

🗣️ "The server also picks the variant based on the car's known state, but **the car has the last word**: the cloud's data about the car can be stale, for example after a repair that replaced a camera."

### Evolving the output format

When a new model needs a new output (say, we added a "scooter" class), we use the same technique as for DB schemas — [expand and contract](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md#11-deep-dive-5-database-schema-migrations):

1. Firmware learns to understand `perception-out v8` (with the new field) and still understands `v7`.
2. The firmware is rolled out to the whole fleet.
3. Models with `v8` output are rolled out only to cars with the new firmware.
4. When old firmware is almost gone, support for `v7` can be removed.

> [!IMPORTANT]
> Senior+ signal: model and firmware are updated **independently**, but compatibility between them is an explicit matrix in the registry, checked both on the server and on the device. The consumer first learns to read a new field, then the producer starts writing it — just as in schema migrations.

### Calibration and car-to-car variation

Every car has its own camera calibration (position, angles, lens distortion). The model can:
- receive calibrated frames (preprocessing does the rectification) — the model is independent of calibration, but preprocessing costs time;
- receive calibration as an input — the model is trained on a variety of calibrations.

Either way, a new model is validated on the **distribution of calibrations across the real fleet**, not on a few test cars. Cars with unusual calibration (after repairs, with deviations) are a separate slice in the gates.

### Compatibility matrix

| | runtime 5.1 | runtime 5.2 | runtime 6.0 |
|:-|:-----------:|:-----------:|:-----------:|
| perception-v41 (out v7) | ✅ | ✅ | ✅ |
| perception-v42 (out v7) | ❌ needs an operation from 5.2 | ✅ | ✅ |
| perception-v43 (out v8) | ❌ | ❌ | ✅ |

🗣️ "The rollout service sees this matrix and the fleet's distribution across firmware versions. If 30% of cars are still on 5.1, `v42` simply does not target them — they stay on `v41` until they update their firmware."

---

## 9. Deep Dive 3: Validation Before the Fleet

> 🎤 "The model is trained. What happens before it reaches even a single car?"

Cheap and fast stages come first:

| Stage | What it checks | Gate |
|:------|:---------------|:-----|
| **Evaluation on datasets** | Accuracy on general data and on **hard-case sets** (night, rain, pedestrians by the road, rare objects) | No worse than the previous model on any critical set |
| **Variant evaluation** | The same for **each** quantized compiled variant | Quantization loss within tolerance |
| **Replaying recorded drives** | Running on recordings of real segments, comparing outputs with the old model and with labels | Disagreements triaged, no regressions |
| **Closed-loop simulation** | The model drives a virtual car through scenarios: decisions affect what happens next | Safety scenarios pass |
| **HIL** (hardware in the loop) | Running on a real board with a real data stream | Latency p99, memory, energy, temperature within budget |
| **Test fleet** | Employees' and testers' cars | No issues reported |

📘 **Why replaying recordings is not enough and closed-loop simulation is needed.** During a replay the model "watches" the recording, but its decisions do not change what happens next: the car in the recording drives the way it drove. If the new model would have braked earlier, we do not learn what would have happened afterwards. Closed-loop simulation answers "what happens if the model is driving", but its realism is limited. So both are needed.

### Regression sets grow on their own

Every incident, driver intervention or flagged disagreement from shadow mode becomes an example in a **hard-case set**. The rule: **a model that fails a case found once does not ship**. That way bugs do not come back.

> [!WARNING]
> The overall metric can go up while a rare class goes down. A model that is 1% more accurate on average but worse on children at the roadside is unacceptable. Gates are set **per slice**, not on the average.

### Validation on hardware

The manifest budgets (`latency_p99 ≤ 18 ms`) are measured on real boards of each generation, including:
- at high temperature (throttling);
- together with the other models (memory contention, [4J · 06](../06_Design%20Edge%20AI%20Inference%20on%20Vehicles%20or%20Satellites/README.md#9-deep-dive-3-scheduling-models-on-the-accelerator));
- over a long run (memory leaks, latency creep).

**Determinism:** the same inputs on the same board must produce the same outputs. Otherwise an incident cannot be reproduced.

---

## 10. Deep Dive 4: Shadow Mode Across the Fleet

> 🎤 "Validation passed. Do we put it on cars?"

🗣️ "We do, but first **without control**. Shadow mode ([4J · 06](../06_Design%20Edge%20AI%20Inference%20on%20Vehicles%20or%20Satellites/README.md#12-deep-dive-6-on-device-monitoring-and-shadow-mode)): the new model receives the same inputs and computes, but its output does not go to planning."

### What we compare

| Comparison | Example | What it means |
|:-----------|:--------|:--------------|
| New vs active | The new one sees a pedestrian, the old one does not | An improvement or a false positive |
| New vs driver | The new one would have braked, the driver kept going | Possible false braking |
| New vs consequences | The new one missed an object, 2 s later the driver braked hard | Possible miss |
| Resources | Latency, memory, temperature across the real fleet | Budgets in real conditions |

Disagreements are **triggers** for selective upload of segments ([4J · 01](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md#9-deep-dive-3-selective-upload-and-fleet-campaigns)): the ring buffer keeps a few seconds before and after, and the segment goes to the cloud for triage and into the hard-case sets.

### Limits of shadow mode

- **Cost:** the second model occupies the accelerator. It runs **on leftover capacity**: on a fraction of frame steps, only when there is headroom, or on a share of the fleet. The shadow model **never** preempts the active one.
- **Counterfactuals:** we see what the new model "would have wanted" to do, but not the consequences of its actions. Especially for planning: the new trajectory could have led into a situation that never happened in the recording.
- **Volume:** on 1M cars there will be a huge number of disagreements. Automatic classification and prioritization (by severity, by novelty) are needed.

> [!TIP]
> Shadow mode is especially useful for **perception**: its output can be compared with the future (an object that "appeared" a second later was actually there earlier) — nearly free labelling. For **planning** it is weaker, so simulation and the canary matter more there.

---

## 11. Deep Dive 5: Canary on a Share of the Fleet and Gates

> 🎤 "Shadow mode looks clean. Do we switch it on for everyone?"

🗣️ "No. We switch on **active mode on 1%**, watch, then 10%, then everyone. This is a [canary](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md#9-deep-dive-3-canaries-and-automated-analysis), but with two differences from servers: metrics are counted **per kilometre**, not per request, and the events are **rare**."

### Stages

```mermaid
flowchart LR
    SH["👥 Shadow<br/>100% of fleet"] --> C1["1% active<br/>~3–5 days"]
    C1 -->|"gates<br/>passed"| C10["10%<br/>~3–5 days"]
    C10 -->|"gates<br/>passed"| C50["50%"]
    C50 --> ALL["100%"]
    C1 -.->|"gate<br/>violated"| RB["⏪ Rollback<br/>and triage"]
    C10 -.-> RB
    C50 -.-> RB
```

### Gate metrics

| Metric | Why | Gate type |
|:-------|:----|:----------|
| Critical driver interventions per 10k km | The driver corrected the system | Statistical, primary |
| Hard braking per 10k km | False triggers or late reactions | Statistical |
| Near misses (short time to collision) | A proxy for accidents | Statistical |
| Deadline misses, errors, crashes | Technical health | Hard: nearly zero |
| Automatic local rollbacks | Cars rejected the model themselves | Hard |
| Accidents | The most important, but rare | Any case → manual review, pause |
| Driver complaints and feedback | Comfort | Soft |

📘 **Why proxy metrics are needed.** From the estimates: noticing a 2x increase in accidents on 1% of the fleet takes ~16 days, a 20% increase takes months. Waiting that long is not an option, and releasing blind is dangerous. So we look at **frequent events correlated with dangerous ones**: interventions, hard braking, near misses. They happen tens to hundreds of times more often, and degradation shows in days. Accidents are not a speed gate but a reason to **stop immediately** on any single case and investigate it.

### Comparing fairly

Canary cars must be **similar** to the rest of the fleet, otherwise the comparison is false:
- **Random selection** of cars by a hash of the ID with a per-release salt ([4G · 07](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md)), not "the most active ones first".
- **A control group** — cars chosen the same way but left on the old model. We compare at the same time, in the same conditions: weather and season matter more than the model.
- **Stratification:** regions, weather, night/day, hardware generation, road type. The model can be better on average but worse at night on gen2 — we look per slice.
- **Normalizing by mileage:** per kilometre and per hour of system engagement, not per car.

```
Example gate at the 1% stage:
  control:  1.00 interventions per 10k km (precise, from a large volume)
  canary:   after 1.65M km we expect ~165 events
  if we observe ≥ ~190 (≈ +2σ) — degradation confirmed, roll back
  if ≤ ~165 — move to 10%
  in between — keep accumulating kilometres
```

📘 **Sequential testing.** Metrics are checked every day, not once at the end. If you apply the usual 95% threshold every time, the probability of a false alarm grows (the peeking trap, see [4G · 07](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md)). We use sequential tests with precomputed boundaries: clear degradation stops the rollout early, clear improvement allows moving on, and ambiguity means accumulating more data.

> [!IMPORTANT]
> Senior+ signal: asymmetric thresholds. To **stop**, weak signs of degradation are enough (a false stop costs a few days); to **expand**, you need confidence that it is not worse (a false expansion costs accidents). On top of that, any single serious event means a pause and manual review, regardless of the statistics.

### Who presses the button

- Stopping is **automatic** on gates.
- Expanding is automatic at early stages, with **human approval** at large ones (50%, 100%).
- There is a **"big red button"** for remote rollback of the whole fleet — with an audit trail.

---

## 12. Deep Dive 6: Delivery and Activation

> 🎤 "How does the model physically get into the car and get switched on?"

### Delivery

The model is one of the [OTA](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md) components: signed through the release chain ([TUF/Uptane](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md#7-deep-dive-1-supply-chain-security)), distributed via CDN, downloaded in the background. Model specifics:

| Specific | Solution |
|:---------|:---------|
| 400 MB per model, deltas are ineffective | Wi-Fi by default, cellular for urgent or small updates |
| We want frequent updates | Download ahead of time, during the shadow stage — so the file is already in the car at activation |
| Partial retraining (new "heads" on the same backbone) | A package with only the changed parts — the delta really is small |
| CDN load | Spread-out distribution, priority for canary cars |

### Model slots

```
/models/perception/
    active     → v41   (in use)
    previous   → v40   (ready for rollback)
    candidate  → v42   (downloaded, verified, in shadow mode or awaiting activation)
```

This is like [A/B partitions](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md#9-deep-dive-3-ab-partitions-and-atomic-installation), but lighter: models are data, not a boot image, so switching is changing a pointer.

### When to switch

🗣️ "Never while driving. Swapping a model mid-drive is replacing the 'eyes' at 100 km/h: warm-up, different thresholds, a possible jump in object estimates."

The activation rule:
1. The candidate is downloaded, signature and hash verified, compatibility confirmed.
2. The model is **warmed up**: loaded into accelerator memory, a check run on reference inputs with output verification (protection against a corrupted file or an incompatible accelerator).
3. The pointer is switched **when parked or at ignition**, before driving starts.
4. The first drive is under heightened monitoring (see local rollback).

> [!WARNING]
> A check run on reference inputs is a cheap and important test. It catches "the model loaded but outputs garbage": a corrupted file, the wrong hardware variant, a compiler bug.

### A mode, not just a version

The rollout service assigns the car a pair **(version, mode)**: `v42/shadow`, `v42/active`. This lets us:
- download and verify the model long before switching it on;
- move a car from shadow to active without a new download;
- roll back the mode (active → shadow) instantly, without deleting the file.

---

## 13. Deep Dive 7: Rollback

> 🎤 "The model is on 10% of the fleet and a gate is violated. What next? And what if a car is offline?"

### Two levels of rollback

| Level | Who decides | When | Speed |
|:------|:------------|:-----|:------|
| **Local** | The car itself | Clear technical signs of trouble | Seconds, without connectivity |
| **Remote** | The rollout service (automatically or an operator) | Statistical gates, incidents | Minutes for online cars, days for the long tail |

### Local rollback

The car watches the new model using simple, reliable signals:

| Signal | Example threshold |
|:-------|:------------------|
| Deadline misses | > N per minute |
| Crashes or runtime errors | Any repeating one |
| Outputs outside sane bounds | NaN, impossible coordinates, objects "jumping" |
| Disagreement with independent sensors | Radar confidently sees an object, the model does not, systematically |
| Overheating or energy over budget | Sustained |

```mermaid
stateDiagram-v2
    [*] --> Candidate
    Candidate --> Active: activation when parked
    Active --> Suspect: signs of trouble
    Suspect --> Active: signs cleared
    Suspect --> SafeDegraded: driving, must react now
    Suspect --> RolledBack: when stopped
    SafeDegraded --> RolledBack: when stopped
    RolledBack --> [*]: report to the cloud
```

🗣️ "An important subtlety: **if trouble happens while driving**, the car does not swap the model on the move. It enters an [explicit degraded mode](../06_Design%20Edge%20AI%20Inference%20on%20Vehicles%20or%20Satellites/README.md#10-deep-dive-4-reliability-and-degradation): a warning to the driver, restricted functions, handing over control. The rollback to the previous version happens when stopped. After a rollback the car **does not go back** to the bad version on its own until the cloud assigns it something new."

### Remote rollback

1. A gate is violated → the rollout service **pauses the rollout**: new cars stop receiving the version.
2. Online cars are assigned `(v41, active)` — they have `v41` in the `previous` slot, and switch at the next parking.
3. Offline cars get the assignment at their next connection. Until then they are on `v42` — which is why **local** rollback matters so much as a safety net.
4. If the problem is urgent, the mode can be downgraded right away (`v42/active` → restricted functions) before the model is replaced.

> [!IMPORTANT]
> Rollback is not always "back to the previous version". If `v42` fixed a dangerous bug in `v41`, rolling back to `v41` brings the old danger back. Then the right answer is **roll forward**: a quick fix `v43` or restricting the feature. A human makes this decision; the service only proposes options. This is similar to protection against rollback to vulnerable versions in [OTA](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md#12-deep-dive-6-failures-and-rollback).

### Rollback compatibility

Rollback must always be possible, so:
- the previous version stays on the device until the new one is confirmed;
- new firmware does not remove support for a format the previous model needs (expand and contract from §8);
- state the model accumulates (for example, adapted calibration) is versioned separately and compatible in both directions — or reset on rollback.

---

## 14. Deep Dive 8: The Long Tail of Versions, Auditing and Satellites

### The long tail

A month after a release, the fleet looks like this:

| Version | Share | Why |
|:--------|:------|:----|
| v42 | 92% | Mainline |
| v41 | 5% | Rarely on Wi-Fi, postponed |
| v40 and older | 2% | Long offline, old firmware |
| Stuck on v41 due to incompatibility | 1% | Need newer firmware |

🗣️ "That is normal, but with rules:
- there is a **support window**: the last N versions get safety fixes;
- cars older than the window get a **mandatory** update when they connect, and if the safety issue is critical, the feature is disabled until updated;
- the version distribution is visible on a dashboard and taken into account in investigations."

### Auditing

For any drive we must know **which version of which model was in control**:
- the activation and rollback log on the device;
- the model version in the [event data recorder](../05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md) — in an incident we can see what was running;
- the chain: variant version → trained model → data and code → validation reports → who approved.

This is a regulatory requirement (UNECE R156 — software update management systems) and the basis for investigations.

### Personalization and on-device learning

Sometimes the model adapts to the car: calibration, driver habits. The rules:
- the adaptable parts are **small and bounded** (for example, only calibration corrections, not perception weights);
- adaptation has **limits** and sanity checks;
- when a new model version ships, adaptation is recomputed or reset — not carried over blindly.

### Satellites

| Difference | Solution |
|:-----------|:---------|
| Uplink ~1 Mbit/s, windows of minutes: 400 MB ≈ 53 min of transmission | Small models, updating only heads, chunked transfer across several windows with resume |
| You cannot "drive over and fix it" | Two copies (active and previous) are mandatory, the bootloader picks a working one |
| Radiation corrupts memory | Hash check before every run, periodic memory scrubbing, storage in error-correcting memory |
| No driver for interventions | The gate is comparison with ground processing: some "discarded" images are downlinked anyway for control |
| A constellation of hundreds of satellites | The same staged rollout: one satellite → several → an orbital plane → all |
| Digital twin | A ground copy of the on-board computer where the model is validated before upload |

🗣️ "For a satellite I would do this: the new image-selection model is uploaded over several windows, verified by hash, and runs in **shadow mode** — it labels images, but the old one makes the decision. Control samples are downlinked, the ground compares them with ground labels and commands the model into active mode. If something goes wrong, on-board logic reverts to the old version on its own."

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we defend |
|:---------|:-------------|:--------------|
| Validated one model, shipped another variant | Behaviour on the car is unvalidated | Checks tied to the variant hash |
| Updated the compiler without a new version | Silent behaviour change | The build chain is versioned |
| Model incompatible with firmware | Perception failure | Manifest, matrix, on-device check |
| New output field before firmware supports it | The planner does not understand the output | Expand and contract |
| Corrupted model file | Garbage outputs | Hash, check run on reference inputs |
| Swapping the model while driving | A jump in perception | Activation only when stopped |
| Regression on a rare slice | Hidden by the average metric | Per-slice gates |
| Accidents as a gate | We notice too late | Proxy metrics, pause on any case |
| Canary on atypical cars | False conclusion | Random selection, control group, stratification |
| Peeking at metrics | Wrong decisions | Sequential tests |
| Offline car with a bad model | Remote rollback does not reach it | Local rollback |
| Rollback brings back an old danger | New risk | Roll forward, human decision |
| Shadow model slows the active one | Deadline misses | Leftover capacity, preemption |
| Long tail of old versions | Unfixed bugs | Support window, mandatory update |
| Tampered model | Dangerous behaviour | Signatures, OTA chain of trust |

---

## 16. What Changes at 10x Scale

> 🎤 "10M cars and a new model every week?"

| Change | Why |
|:-------|:----|
| A 0.1% canary gives as many kilometres as 1% does today | Faster and safer stages |
| Several releases at once in different groups | Isolation is needed, like experiment layers |
| Automatic approval of early stages | Humans cannot keep up |
| Peer-to-peer or local caches for distribution | 4 PB per model |
| More hardware generations → more variants | Automation of builds and HIL farms |
| Releasing individual heads instead of the whole model | Less volume and risk |

---

## 17. Key Concepts and New Terms

### What is applied

| Concept | Where it is covered | How it is applied here |
|:--------|:--------------------|:-----------------------|
| Shadow mode, on-device monitoring | [Tier 2 · 4J · 06](../06_Design%20Edge%20AI%20Inference%20on%20Vehicles%20or%20Satellites/README.md) | The stage before active mode |
| OTA, signatures, A/B, gates | [Tier 2 · 4J · 02](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md) | Delivery and slots |
| Canary, rollback, expand and contract | [Tier 2 · 4G · 06](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md) | Stages and compatibility |
| Bucketing, statistics | [Tier 2 · 4G · 07](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md) | Canary selection, gates |
| Rolling out models in the cloud | [Tier 2 · 4E · 09](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.md) | Comparison with the cloud approach |
| Selective upload | [Tier 2 · 4J · 01](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md) | Disagreements and hard cases |
| Event data recorder, degradation | [Tier 2 · 4J · 05](../05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md) | Audit and behaviour under trouble |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Model registry** | Storage of immutable versions with lineage |
| **Lineage** | The data, code and parameters a model was produced from |
| **Compiled variant** | A model for specific hardware and sensors — a separate program |
| **Package manifest** | Compatibility requirements, budgets, links to validation |
| **Output contract** | A versioned format of the model's results |
| **Compatibility matrix** | Which models work with which firmware |
| **Closed-loop simulation** | The model drives, and its decisions affect what follows |
| **HIL** | Validation on real hardware in the loop |
| **Proxy metric** | A frequent event correlated with a rare dangerous one |
| **Sequential test** | Regular checking with precomputed boundaries |
| **Model slots** | Active, previous, candidate |
| **Check run** | Verifying outputs on reference inputs before activation |
| **Local rollback** | The car reverts to the previous version on its own |
| **Roll forward** | A fix instead of returning to an old version |
| **Support window** | How many versions receive fixes |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How is rolling out a model to a fleet different from rolling out a model in the cloud?</b></summary>

In the cloud: homogeneous hardware, instant rollback, metrics in minutes, a mistake costs money. On a fleet: heterogeneous hardware and sensors, offline devices, rollback is partly local, metrics are per kilometre and rare, a mistake costs safety. Hence more stages, a longer canary, checks tied to variants, and local rollback.
</details>

<details>
<summary><b>Can you run A/B experiments with models on the fleet?</b></summary>

Yes, for comfort and quality (smoothness of braking, frequency of false warnings), with the same principles: random assignment, a control group, pre-registered metrics. But you must not experiment with safety: only versions that passed all checks and were found no worse on safety enter an experiment.
</details>

<details>
<summary><b>How do you tell that a model got worse because the world changed rather than the version?</b></summary>

Data drift: new types of vehicles, new road markings, the season. A control group on the old model helps (if both got worse, it is the world), as does monitoring the distribution of inputs and model confidence. The answer is new data in training and in the hard-case sets.
</details>

<details>
<summary><b>How do you update models on devices with very weak connectivity (e.g. IoT sensors)?</b></summary>

Small models, weight deltas, chunked transfer with resume, updating only the head. Strict on-device checks (hash, check run) and two copies. Staged rollout across device groups, gates on technical telemetry.
</details>

<details>
<summary><b>Does the driver need to consent to a new model?</b></summary>

For features that change how the car behaves, the driver is notified about the new version and the changes. Safety updates may be mandatory. Regulators require documenting changes and their impact on approved functions.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it is bad | ✅ How to do it right |
|:----------|:--------------|:---------------------|
| Version = model number | Hardware variants behave differently | Three levels: model, variant, package |
| Validate FP32, ship INT8 | Unvalidated behaviour | Checks by variant hash |
| Model and firmware without contracts | Incompatibility | Manifest, matrix, on-device check |
| Only average metrics | Regressions on slices | Gates per slice and on hard cases |
| Only replaying recordings | Consequences of decisions are invisible | Plus closed-loop simulation |
| Straight to active mode | Risk | Shadow mode |
| Accidents as a gate | Waiting months | Proxy metrics |
| Canary on "convenient" cars | Biased comparison | Random selection, control |
| Daily checks at a 95% threshold | False alarms and expansions | Sequential tests |
| Swapping the model while driving | A jump in perception | Activation when stopped |
| Only remote rollback | Offline cars keep the bad model | Local rollback |
| Rollback is always backwards | Brings back the old danger | Roll forward, human decision |
| No record of the active version | Cannot investigate | Log and event data recorder |

---

## 20. Cheat Sheet and Self-Check

### The 30-second answer

> A version has three levels: the trained model (with lineage: data, code, parameters), the compiled variant for specific hardware and sensors (a separate program, checks are tied to its hash), and the package with a signed manifest (requirements for runtime, output format, calibration, budgets, links to validation). Model and firmware are updated independently through contracts and a compatibility matrix, new fields go through expand and contract, and the device checks the manifest itself. Before the fleet: evaluation per slice and on hard cases for each variant, replaying recordings, closed-loop simulation, HIL (latency, memory, energy, temperature). On the fleet: shadow mode everywhere (on leftover capacity) → 1% → 10% → 50% → 100% with gates per 10k km: interventions, hard braking, near misses; technical ones — nearly zero; accidents — pause and review. 1M cars × 50 km = 50M km/day, 1% = 500k km/day, a 20% degradation at 1 event per 10k km shows after ~165 events ≈ 3.3 days. Random selection, a control group, stratification, sequential tests, asymmetric thresholds. Delivery via OTA (400 TB per model, Wi-Fi), slots active/previous/candidate, mode (shadow/active) separate from version, activation only when stopped after a check run. Rollback: local (deadline misses, garbage outputs, disagreement with radar) and remote, sometimes forward. A support window for the long tail, the model version in the event data recorder. Satellite: small updates over several windows, two copies, hash before every run, shadow mode and confirmation from the ground.

### Self-check

- [ ] I can explain the three levels of a model version
- [ ] I can describe lineage and why it is needed
- [ ] I can design compatibility contracts and a manifest
- [ ] I can change the output format without breaking the fleet
- [ ] I can list the pre-fleet validation stages and their gates
- [ ] I can explain the value and limits of shadow mode
- [ ] I can calculate how many kilometres a canary needs
- [ ] I can explain why proxy metrics and sequential tests are needed
- [ ] I can design model slots and safe activation
- [ ] I can describe local and remote rollback and rolling forward
- [ ] I can adapt the solution for satellites

### Further reading

- Sculley et al., *Hidden Technical Debt in Machine Learning Systems* (NeurIPS 2015)
- Breck et al., *The ML Test Score: A Rubric for ML Production Readiness* (Google, 2017)
- Kalra, Paddock, *Driving to Safety: How Many Miles of Driving Would It Take to Demonstrate Autonomous Vehicle Reliability?* (RAND, 2016)
- The Uptane Standard — secure software updates for automobiles
- UNECE Regulation No. 156 — software update management systems
- Public material on data selection and shadow mode in driver assistance systems
- The walkthroughs [Tier 2 · 4J · 02](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md) and [Tier 2 · 4G · 06](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md)
