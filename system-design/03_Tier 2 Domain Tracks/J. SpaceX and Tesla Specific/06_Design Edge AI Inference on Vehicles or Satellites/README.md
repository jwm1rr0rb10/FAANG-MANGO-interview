**English** | [Русский](README.ru.md)

# Tier 2 · 4J · 06. Edge AI Inference on Vehicles and Satellites

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** why inference runs on the device, hardware constraints (compute, memory, energy, heat), the end-to-end latency budget from camera to actuator, optimizing models (quantization, distillation, compilation), scheduling several models on one accelerator by criticality, pipelining across cameras and frames, determinism and redundant computers, degrading instead of failing, the cloud only for non-critical work, on-device monitoring and shadow mode, the specifics of satellites (filtering images on board, radiation, energy), security and privacy
> **Builds on:** [Tier 2 · 4E · 09 ML Inference](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.md#10-deep-dive-4-optimizing-models), [Tier 2 · 4J · 05 Safety-critical](../05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md#7-deep-dive-1-determinism-and-real-time), [Tier 2 · 4J · 01 Telemetry](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md#9-deep-dive-3-selective-upload-and-fleet-campaigns), [Tier 2 · 4E · 01 LLM Serving](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md), [Tier 2 · 4G · 03 CDN Edge](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/03_Design%20a%20CDN%20with%20Edge%20Compute/README.md)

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
4. [Interfaces](#4-interfaces)
5. [Data and Artifacts](#5-data-and-artifacts)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: The Latency Budget from Camera to Steering](#7-deep-dive-1-the-latency-budget-from-camera-to-steering)
8. [Deep Dive 2: Optimizing Models for the Device](#8-deep-dive-2-optimizing-models-for-the-device)
9. [Deep Dive 3: Scheduling Models on the Accelerator](#9-deep-dive-3-scheduling-models-on-the-accelerator)
10. [Deep Dive 4: Reliability and Degradation](#10-deep-dive-4-reliability-and-degradation)
11. [Deep Dive 5: The Boundary Between the Device and the Cloud](#11-deep-dive-5-the-boundary-between-the-device-and-the-cloud)
12. [Deep Dive 6: On-Device Monitoring and Shadow Mode](#12-deep-dive-6-on-device-monitoring-and-shadow-mode)
13. [Deep Dive 7: Inference on Satellites](#13-deep-dive-7-inference-on-satellites)
14. [Deep Dive 8: Energy, Heat, Security and Privacy](#14-deep-dive-8-energy-heat-security-and-privacy)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

[An inference service](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.md) in a data center can be scaled: add GPUs, increase the batch, wait out a peak. A vehicle and a satellite have none of that: **one fixed computer**, limited **energy** and **cooling**, **a hard deadline** (a car at 100 km/h covers almost 3 meters in 100 ms), and a link to the cloud that's unreliable or absent altogether.

So the main questions here are: **what must run on the device**, how to fit models into the time and energy budget, how to **share one accelerator** between critical and non-critical tasks, and what to do when something doesn't finish in time or breaks.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Working under hard constraints | Compute, memory, energy, heat |
| A latency budget | The end-to-end path from sensor to action |
| Optimizing models | Quantization, distillation, compilation |
| Resource scheduling | Model priorities on one accelerator |
| Reliability | Redundancy, degradation |
| A "device + cloud" architecture | What runs where |
| Observability without connectivity | On-device monitoring and data collection |

> [!TIP]
> A good opening: "I'll split the functions by criticality and latency. Everything that affects safety and must react within milliseconds runs **only on the device**, with a guaranteed budget. The cloud is for non-critical work and for improving the models, but never on the decision-making path."

---

## 1. Problem Statement

> 🎤 "Design an on-board neural network inference system for (a) a car with driver assistance / autonomous driving: 8 cameras, perception, prediction, planning; and (b) an Earth observation satellite that analyzes images on board. Account for hardware constraints, latency, reliability and the link to the cloud."

**Scenarios:**

```
The car: 8 cameras at 36 frames/s → perception and planning, a braking decision < 100 ms after a frame
The voice assistant: "find the nearest charger" → the cloud, if connected; otherwise a simplified local model
The accelerator overheated in a summer traffic jam → non-critical models slow down, while perception keeps its budget
A satellite images the Earth: ~2/3 of the surface is under clouds → cloudy images are discarded on board, and the useful ones go down
A new model runs in shadow mode: it computes but doesn't control — disagreements are collected for analysis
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
| The car's hardware? | A specialized SoC with a neural accelerator, ~100 TOPS INT8, limited memory, ~100 W | Models are optimized for the device |
| Cameras? | 8 cameras, 36 frames/s | ~288 frames/s |
| Latency? | From frame to control command < 100 ms, perception — one frame step | A hard budget |
| Which models? | Perception (objects, lanes, free space), prediction, planning, driver monitoring, voice, infotainment | Different criticality |
| Connectivity? | Cellular, not always | Nothing critical in the cloud |
| Redundancy? | Two computers (or two independent parts of the SoC) | Degradation, not failure |
| The satellite? | Limited energy, radiation, communication windows a few times a day | Filtering and priorities on board |

### Functional requirements

1. Running the perception → prediction → planning pipeline for every frame step.
2. Running non-critical models (driver monitoring, voice, infotainment) without affecting critical ones.
3. Detecting missed deadlines and failures, degrading.
4. Cloud features for non-critical work, with local substitutes.
5. A shadow mode for new models.
6. Collecting hard cases to improve the models.
7. The satellite: analyzing images on board and prioritizing transmission.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Perception latency | Every frame step within budget (~28 ms) | A fresh picture of the world |
| End-to-end latency | < 100 ms from frame to command | Safety |
| Determinism | Bounded jitter | Predictable behavior |
| Energy and heat | Within budget (~100 W), without overheating | Range, reliability |
| Fault tolerance | One computer failing doesn't remove basic safety functions | Fail-operational for what's critical |
| Independence from the cloud | Critical functions without connectivity | Connectivity is unreliable |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Frames:           8 cameras × 36 frames/s = 288 frames/s
A frame step:     1,000 ms / 36 ≈ 28 ms — the budget for processing all 8 cameras per step

Compute (an example):
  a joint perception model over 8 cameras — ~100 GFLOP per step
  × 36 steps/s = 3.6 TFLOP/s
  a 100 TOPS INT8 accelerator at ~30% real utilization → ~30 TOPS effective → it fits, but with limited headroom
  not much is left for the other models

Model memory:     400M parameters: FP32 = 1.6 GB, INT8 = 0.4 GB → quantization is critical for memory and bandwidth

The satellite:    the sensor captures ~1 TB of images a day, while ~100 GB can be sent during the communication windows
                  → ~10% must be selected on board
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| 28 ms per step for every camera | A pipeline, joint camera processing, perception priority |
| Perception keeps the accelerator busy | Non-critical models get what's left |
| Memory is limited | Quantization, shared backbones |
| The satellite sees 10× more than it can send | Filtering and prioritizing on board |

---

## 4. Interfaces

⏱️ 2 min

| Interface | Contents | Properties |
|:----------|:---------|:-----------|
| Cameras → computer | Timestamped frames | Cameras synchronized in time |
| Perception → prediction → planning | Objects, lanes, free space, trajectories | A fixed format, every step |
| Planning → motion controller | A target trajectory, commands | Into [the safety-critical loop](../05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md) |
| Models ↔ cloud | Non-critical feature requests, model downloads, data collection | Asynchronous, tolerating no connectivity |
| Monitor → telemetry | Missed deadlines, confidence, temperatures | See [telemetry](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md) |

---

## 5. Data and Artifacts

⏱️ 2 min

| Data | Where | Why |
|:-----|:------|:----|
| Models compiled for the specific accelerator | Protected storage on the device, signed | Running without dependencies |
| The pipeline configuration (order, priorities, budgets) | The device | The scheduler |
| A ring buffer of inputs and outputs | RAM | Snapshots of hard cases |
| Execution metrics | Telemetry | Fleet monitoring |
| The satellite: a prioritized image queue | On-board storage | Choosing what to send |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    CAM["📷 8 cameras<br/>+ radar, IMU"] --> PRE["Preprocessing<br/>(ISP, synchronization)"]
    PRE --> PER["🧠 Perception<br/>(a shared backbone,<br/>several heads)"]
    PER --> PRED["Motion<br/>prediction"]
    PRED --> PLAN["Planning"]
    PLAN --> CTRL["⚙️ The motion controller<br/>(safety-critical)"]
    SCH["⏱️ The accelerator scheduler:<br/>priorities and budgets"] -.-> PER & PRED & PLAN & AUX
    AUX["Non-critical models:<br/>driver monitoring,<br/>voice, infotainment"]
    MON["📊 Monitor:<br/>deadlines, confidence,<br/>temperature"] --> DEG["Degradation"]
    PER --> SHADOW["👥 A shadow model"]
    AUX -.->|"when connected"| CLOUD["☁️ The cloud"]
    MON -.->|"hard cases"| CLOUD
```

🗣️ "Key decisions:
- **the pipeline** perception → prediction → planning runs on the device every frame step, and its result goes to the safety-critical motion controller;
- **a shared backbone** for every perception head — saving compute and memory;
- **the accelerator scheduler** guarantees the critical pipeline's budget, with non-critical models getting what's left;
- **a monitor** watches deadlines, confidence and temperature, and triggers **degradation**;
- **a shadow model** computes in parallel but doesn't control anything;
- **the cloud** — only for non-critical features and for collecting data."

---

## 7. Deep Dive 1: The Latency Budget from Camera to Steering

> 🎤 "What makes up the latency from a frame to braking?"

```
Exposing and reading out the frame         ~10 ms
Preprocessing (ISP, undistortion)           ~3 ms
Perception (8 cameras together)            ~15 ms
Predicting other road users' motion         ~5 ms
Planning the trajectory                    ~10 ms
Handing off to the controller and actuation ~10 ms
Slack                                      ~47 ms
──────────────────────────────────────────────────
Total                                     < 100 ms
```

📘 At 100 km/h a car covers ~2.8 m in 100 ms. Every 10 ms of latency is another ~28 cm of braking distance. So the budget is computed **for the worst case**, as in [real-time systems](../05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md#7-deep-dive-1-determinism-and-real-time).

| Decision | Why |
|:---------|:----|
| **Pipelining**: while planning works on step t, perception processes step t+1 | Throughput without increasing each step's latency |
| Processing the cameras jointly in one model | One pass instead of 8, a consistent picture around the car |
| A fixed input size and static graphs | Predictable time |
| Synchronizing the cameras in time | Objects don't "split in two" between cameras |
| Measuring each stage's latency every step | Detecting deviations |

> [!WARNING]
> An average latency of 40 ms guarantees nothing: if once a minute perception takes 150 ms (due to another model on the accelerator, throttling or memory allocation), the system works with a stale picture of the world exactly at those moments.

---

## 8. Deep Dive 2: Optimizing Models for the Device

> 🎤 "The model was trained in the cloud on GPUs. How do you run it on the car within 28 ms?"

| Technique | How | Effect | Risk |
|:----------|:----|:-------|:-----|
| **Quantization** | FP32 → FP16 → INT8 (calibrating on real data, or quantization-aware training) | 4× less memory, several times faster | Accuracy loss, especially on rare cases |
| **Distillation** | A small student model learns from a large teacher model | Less compute with close accuracy | Losses in the tail of the distribution |
| Pruning | Removing insignificant weights or channels | Less compute | The effect depends on accelerator support |
| **Compiling for the accelerator** | Fusing operations, memory layout, choosing kernels (TensorRT, TVM, in-house compilers) | A substantial speedup | Not every operation is supported |
| **A shared backbone** | One base for detection, lanes, depth and so on | The backbone is computed once | The heads become coupled when updating |
| Choosing resolution and rate per camera | The long-range front camera — high resolution, the side ones — lower | Compute where it matters most | Misses at the edges |

📘 More on optimizing models for server-side inference in [the inference service](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.md#10-deep-dive-4-optimizing-models). On the device, add fixed hardware and the requirement to **validate the accuracy of the optimized model**, not the original one.

> [!IMPORTANT]
> **Senior+ signal:** evaluate the quality of **the quantized and compiled** model on the device (or an exact emulator of it), including on **rare and hard cases**. Average quality after quantization may barely change, while quality on rare objects may drop noticeably.

---

## 9. Deep Dive 3: Scheduling Models on the Accelerator

> 🎤 "Perception, driver monitoring, the voice assistant and infotainment run on one accelerator. How do you keep them from interfering with each other?"

| Class | Examples | Policy |
|:------|:---------|:-------|
| **Critical** | Perception, prediction, planning | A guaranteed budget and priority every step |
| **Important** | Driver attention monitoring | A guaranteed but smaller share |
| **Non-critical** | Voice, gesture recognition, infotainment | Only what's left; may be slowed down or switched off |

| Mechanism | Why |
|:----------|:----|
| **Static partitioning of resources** (accelerator cores, memory bandwidth) for critical work | A non-critical model physically can't take perception's resources |
| Scheduling per frame step | Predictability, like a cyclic executive |
| Preempting non-critical tasks | A critical task doesn't wait for a long non-critical one to finish |
| Accounting for **memory bandwidth** | Models interfere not only through compute but through memory access |
| Limiting the number of models loaded at once | Device memory |

📘 It's the same idea of [mixed-criticality partitioning](../05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md#13-deep-dive-7-networks-and-mixed-criticality-partitioning) as for ordinary code: infotainment mustn't affect the brakes — and on the accelerator too.

---

## 10. Deep Dive 4: Reliability and Degradation

> 🎤 "What if perception didn't fit in the budget, or the computer failed?"

### Redundancy

| Decision | Why |
|:---------|:----|
| **Two computers** (or two independent parts of the SoC with separate power) | One failing doesn't leave the car without perception |
| Each runs the critical pipeline (fully or in a simplified form) | The backup is ready to take over |
| Comparing results and choosing | Detecting a fault |
| An independent, simple safety loop (e.g. radar-based emergency braking) | Protection against a bug shared by the models |

### Degradation

| Event | Reaction |
|:------|:---------|
| A missed deadline in one step | Use a prediction from the previous step (extrapolation), and flag it |
| Systematic misses | Lower the resolution of non-critical cameras, switch off non-critical models |
| Overheating | Throttle non-critical work, lower the rate, then restrict assistance functions |
| One computer fails | Run on the second in a simplified mode, warn the driver, ask them to take over or make a safe stop |
| Low model confidence (bad weather, a dirty camera) | Tell the driver, restrict functions |

> [!WARNING]
> You can't silently keep running on stale or unreliable outputs. Degradation must be **explicit**: the system knows which mode it's in and tells the driver about the restrictions.

---

## 11. Deep Dive 5: The Boundary Between the Device and the Cloud

> 🎤 "Why not send frames to the cloud, to a big GPU?"

| Argument | Explanation |
|:---------|:------------|
| **Latency** | A cellular network — tens to hundreds of milliseconds with a spread; unacceptable for braking |
| **Availability** | Tunnels, country roads — there's no connectivity |
| **Bandwidth** | 288 frames/s can't be sent over a cellular network |
| **Privacy** | Video of streets and the cabin shouldn't leave without need |
| Cost | Traffic and cloud GPUs for millions of cars |

### What runs where

| Function | Where | Fallback |
|:---------|:------|:---------|
| Perception, planning, safety | **Only the device** | Degradation on the device |
| Driver monitoring | The device | — |
| The voice assistant (complex queries) | The cloud | A simplified local model for basic commands |
| Map updates, traffic forecasts | The cloud → cached on the device | The last downloaded data |
| Training and improving models | The cloud (on collected data) | — |

📘 The principle: **the cloud can do better, but the device must cope without it**. It's the same static stability as in [the CDN](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/03_Design%20a%20CDN%20with%20Edge%20Compute/README.md) and the charging network: the edge operates autonomously.

---

## 12. Deep Dive 6: On-Device Monitoring and Shadow Mode

> 🎤 "How do you learn that a model performs poorly in the real world, if connectivity isn't always there and the data is private?"

### Monitoring

| Signal | Why |
|:-------|:----|
| Stage latency, missed deadlines | Performance |
| Model confidence, output distributions | Signs of drift and unfamiliar conditions |
| Disagreement between models and sensors (the camera sees one thing, the radar another) | Possible errors |
| Driver interventions (abruptly taking over control) | A signal that the system's behavior was unexpected |
| Temperature and throttling | The effect on the budget |

📘 Metrics are aggregated on the device and sent as [telemetry](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md); raw data — only via triggers.

### Shadow mode

```
The running model v12 is in control
A new model v13 runs in parallel on spare resources, and its outputs are NOT used
Disagreements between v12 and v13 (and with reality — what happened next) are recorded
Hard disagreements → a snapshot of the inputs → upload for analysis (like campaigns in telemetry)
```

| Decision | Why |
|:---------|:----|
| The shadow model runs only on spare resources | Not interfering with critical work |
| Collecting **hard cases** via triggers | Training data (see [campaigns](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md#9-deep-dive-3-selective-upload-and-fleet-campaigns)) |
| Evaluating a new model on real roads before enabling it | A safe path to rollout (in detail — the next problem) |

---

## 13. Deep Dive 7: Inference on Satellites

> 🎤 "A satellite images the Earth and can send only a small fraction. How do you use AI on board?"

### Why

```
The sensor: ~1 TB of images a day
The downlink: ~100 GB a day across a few communication windows
About 2/3 of the Earth's surface is under clouds at any moment → most images are useless
```

| On-board use | Effect |
|:-------------|:-------|
| **Cloud detection** | Discarding cloud-covered images before transmission |
| Detecting events (fires, ships, floods) | Urgently sending important images in the next window |
| Prioritizing the transmission queue | The useful ones first |
| Content-aware compression | Detail where it matters |
| Autonomously retasking imaging | Re-imaging an area of interest |

### Constraints

| Constraint | Solution |
|:-----------|:---------|
| **Energy** (solar panels, the Earth's shadow) | Running inference according to illumination and battery charge |
| **Heat** with no air | Limiting power, spreading the load over time |
| **Radiation** | Ordinary accelerators + fault detection: checking outputs, re-running, ECC, voting (see [safety-critical](../05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md#8-deep-dive-2-the-fault-model-and-detecting-faults)) |
| Updating models over a narrow link | Small models, deltas, verification on a ground twin (the next problem) |
| A model error discards a valuable image | A conservative threshold, keeping discarded images at low quality, sending a sample for checking |

---

## 14. Deep Dive 8: Energy, Heat, Security and Privacy

### Energy and heat

| Decision | Why |
|:---------|:----|
| A power budget for every model | An EV: every watt is range; a satellite — battery charge |
| Measuring energy per inference | Choosing between accuracy and consumption |
| Throttling by temperature with priorities | Keeping critical work running when overheating |
| Switching off non-critical models when parked | Saving energy |

### Security

| Risk | Protection |
|:-----|:-----------|
| Swapping a model | Signed models, verification at load time, secure boot |
| Model theft (intellectual property) | Encrypting models, protected memory |
| **Adversarial inputs** (stickers on signs, dazzling cameras) | Sensor diversity (cameras + radar), consistency checks, training on such cases |
| Attacking a critical model through a non-critical one | Partitioning resources and memory |

### Privacy

| Measure | Why |
|:--------|:----|
| Processing video on the device | Raw frames don't leave without need |
| Uploading only via triggers and with consent | Minimization |
| Blurring faces and license plates before upload | Personal data |
| The cabin camera — local only by default | Especially sensitive data |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Perception in the cloud | Latency, and failure without connectivity | Only on the device |
| Designing for average latency | Rare delays at dangerous moments | The worst case, slack |
| A non-critical model took over the accelerator | Perception doesn't finish in time | Static partitioning, preemption |
| Contention for memory | Unpredictable latency | Accounting for memory bandwidth |
| Quantization hurt rare classes | Errors in the tail | Evaluating the quantized model on hard cases |
| Overheating | Critical work gets throttled | Priority throttling, degradation |
| A computer fails | Losing perception | A second computer, a simple safety loop |
| Silent degradation | Running on unreliable outputs | Explicit modes, warnings |
| A swapped model | Dangerous behavior | Signatures, secure boot |
| An adversarial input | Wrong perception | Sensor diversity, consistency |
| A satellite discarded a valuable image | Lost data | A conservative threshold, control samples |
| A radiation upset in the accelerator | A wrong output | Checks, re-running, voting |

---

## 16. What Changes at 10x Scale

> 🎤 "Models 10× larger, but the same hardware?"

| Change | Why |
|:-------|:----|
| A new generation of accelerators, and co-designing models and hardware | Compute |
| More aggressive distillation and mixed precision | Fitting into the budget |
| End-to-end models with fewer stages | Less overhead |
| Large models in the cloud for labeling and training, small ones on the device | Separating roles |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Optimizing models, runtimes | [Tier 2 · 4E · 09](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.md) | Quantization and compilation |
| Real time, redundancy, mixed criticality | [Tier 2 · 4J · 05](../05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md) | Budgets and reliability |
| Collecting data via triggers | [Tier 2 · 4J · 01](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md) | Hard cases |
| Serving large models | [Tier 2 · 4E · 01](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md) | The cloud side |
| Autonomy at the edge | [Tier 2 · 4G · 03](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/03_Design%20a%20CDN%20with%20Edge%20Compute/README.md) | Working without the cloud |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Edge inference** | Running models on the device |
| **TOPS** | Trillions of operations per second of an accelerator |
| **An end-to-end latency budget** | From sensor to action |
| **Pipelining steps** | Stages of different steps run in parallel |
| **Quantization, distillation, pruning** | Shrinking models |
| **Compiling for the accelerator** | Fusing operations, optimal kernels |
| **A shared backbone** | One base for several tasks |
| **Scheduling by criticality** | Guarantees for critical work, the rest for everything else |
| **Explicit degradation** | A known, communicated operating mode |
| **Shadow mode** | The model computes but doesn't control |
| **An adversarial input** | An input deliberately designed to mislead a model |
| **On-board filtering** | Selecting useful data before transmission |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do you process several cameras: separately or together?</b></summary>

Joint processing (features from every camera are fused into a shared representation around the car) gives a consistent picture and saves compute via the shared backbone; separate processing is simpler, but requires fusion afterwards and can "split" objects at the seams between cameras.
</details>

<details>
<summary><b>Can large language models be used in a car?</b></summary>

For non-critical features (the voice assistant, explanations) — yes: small quantized models on the device for basic queries, and cloud models for complex ones. For controlling motion — only if every latency, determinism and verification requirement is met.
</details>

<details>
<summary><b>How do you test models before installing them on cars?</b></summary>

Evaluation on hard-case datasets, scenario simulation, checks on the real hardware (or an exact emulator) measuring latency and energy, shadow mode across the fleet, then staged enablement with gates (the next problem).
</details>

<details>
<summary><b>How does federated learning work, and is it needed here?</b></summary>

The model is fine-tuned on the devices, and only weight updates leave them (with aggregation and privacy protection). For cars, collecting selected data in the cloud is more common, but the federated approach helps where data is especially sensitive or too voluminous to transmit.
</details>

<details>
<summary><b>What do edge inference on cars and on satellites have in common?</b></summary>

Fixed hardware, limited energy and heat, unreliable connectivity, the need to decide on board what matters, and careful model updates. The differences are deadlines (a car — milliseconds, a satellite — minutes until the communication window) and radiation.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Perception in the cloud | Latency, failure without connectivity | Only on the device |
| Average latency as the target | Delays at dangerous moments | The worst case |
| All models on an equal footing | Non-critical work interferes with critical | Scheduling by criticality |
| Evaluating the original FP32 model | The real model on the device is different | Evaluating the quantized and compiled one |
| Ignoring memory and heat | Unpredictable latency | Accounting for bandwidth and throttling |
| One computer | A failure = losing perception | Redundancy, a simple safety loop |
| Silent degradation | False confidence | Explicit modes |
| A new model takes control immediately | Risk | Shadow mode |
| Unsigned models | Swapping | Signatures, secure boot |
| A satellite sends everything | The link is clogged with clouds | On-board filtering |
| Cabin video to the cloud | A privacy violation | Local processing |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Critical work (perception, prediction, planning, safety) — only on the device: the cloud adds latency with a spread, is sometimes unavailable, can't carry 288 frames/s, and violates privacy; the cloud is for non-critical work with local substitutes and for training. A budget < 100 ms from frame to command for the worst case (at 100 km/h every 10 ms is ~28 cm), a frame step of ~28 ms for 8 cameras, pipelining steps, joint camera processing, static graphs. Optimization: INT8 quantization (400M parameters: 1.6 → 0.4 GB), distillation, compiling for the accelerator, a shared backbone; evaluating specifically the quantized model on hard cases. The accelerator scheduler: static partitioning of resources and a guaranteed budget for critical work, preempting non-critical work, accounting for memory bandwidth. Reliability: two computers, a simple independent safety loop (radar), explicit degradation (extrapolation on a miss, switching off non-critical work, priority throttling, warnings). On-device monitoring (latency, confidence, sensor disagreement, driver interventions), shadow mode for new models, collecting hard cases via triggers. The satellite: 1 TB of images a day against a ~100 GB link, ~2/3 of the surface under clouds → filtering and prioritizing on board; energy, heat, radiation (checks, re-running, voting). Signed models, sensor diversity against adversarial inputs, local video processing.

### Self-check

- [ ] I can explain what must run on the device and why
- [ ] I can break down the end-to-end latency budget
- [ ] I can compute models' compute load and memory
- [ ] I can choose optimization techniques and know their risks
- [ ] I can design scheduling of models by criticality
- [ ] I can describe redundancy and explicit degradation
- [ ] I can draw the boundary between the device and the cloud
- [ ] I can organize monitoring and shadow mode
- [ ] I can design inference on a satellite
- [ ] I can account for energy, heat, security and privacy

### Further reading

- Jacob et al., *Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference* (Google, CVPR 2018)
- Hinton, Vinyals, Dean, *Distilling the Knowledge in a Neural Network* (2015)
- NVIDIA TensorRT and Apache TVM documentation — compiling models
- Public talks by driver assistance system developers on multi-camera perception
- ESA materials on the Φ-sat-1 mission (on-board AI for selecting cloud-free images)
- The [Tier 2 · 4E · 09](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.md) and [Tier 2 · 4J · 05](../05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md) walkthroughs
