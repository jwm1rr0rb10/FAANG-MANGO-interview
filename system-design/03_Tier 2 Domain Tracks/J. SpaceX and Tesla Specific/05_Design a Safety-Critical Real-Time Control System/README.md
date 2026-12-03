**English** | [Русский](README.ru.md)

# Tier 2 · 4J · 05. A Safety-Critical Real-Time Control System

> **Level:** Hard · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** hard deadlines and the control loop's budget, determinism (WCET, static memory, time-triggered scheduling, priority inversion), the fault model (fail-stop, wrong output, radiation upsets, Byzantine faults), redundancy architectures (duplex, self-checking pairs, triple modular redundancy with voting), reliability in numbers, sensor redundancy and mid-value selection, common-mode failures and diversity, safe states and FDIR, deterministic networks and mixed-criticality partitioning, standards and verification
> **Builds on:** [08-consensus](../../../01_Fundamentals/08_Consensus/README.md#2-why-its-hard-failure-models-and-flp) (failure models, 3f + 1), [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md), [Tier 2 · 4J · 02 OTA](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md#9-deep-dive-3-ab-partitions-and-atomic-installation), [Tier 2 · 4J · 01 Telemetry](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md#14-deep-dive-8-rocket-telemetry-security-and-privacy), [Tier 2 · 4G · 05 Disaster Recovery](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md)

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
3. [Estimates: Time and Reliability](#3-estimates-time-and-reliability)
4. [Interfaces](#4-interfaces)
5. [Data and State](#5-data-and-state)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: Determinism and Real Time](#7-deep-dive-1-determinism-and-real-time)
8. [Deep Dive 2: The Fault Model and Detecting Faults](#8-deep-dive-2-the-fault-model-and-detecting-faults)
9. [Deep Dive 3: Redundancy Architectures](#9-deep-dive-3-redundancy-architectures)
10. [Deep Dive 4: Sensor Redundancy](#10-deep-dive-4-sensor-redundancy)
11. [Deep Dive 5: Common-Mode Failures and Diversity](#11-deep-dive-5-common-mode-failures-and-diversity)
12. [Deep Dive 6: Safe States and FDIR](#12-deep-dive-6-safe-states-and-fdir)
13. [Deep Dive 7: Networks and Mixed-Criticality Partitioning](#13-deep-dive-7-networks-and-mixed-criticality-partitioning)
14. [Deep Dive 8: Standards, Verification and Operations](#14-deep-dive-8-standards-verification-and-operations)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes as the Requirements Grow](#16-what-changes-as-the-requirements-grow)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Everything we designed before allowed "waiting a bit" or "retrying the request". A control system for a rocket engine, or a car's brakes or steering, doesn't. It has **a hard deadline**: a command that arrives a millisecond late is as bad as a wrong one. And it has **no right to fail**: one broken board must not lead to a loss of control.

This problem calls for a different way of thinking: not "99.99% availability" but "a probability of catastrophic failure below 10⁻⁹ per hour"; not "retry the request" but "three independent computers vote, and the faulty one is excluded within milliseconds". Many of the ideas are familiar from distributed systems (quorums, Byzantine faults, fencing), but they're applied at the scale of a single machine and under hard time constraints.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Real-time systems | Deadlines, WCET, scheduling |
| Fault models | Fail-stop, wrong output, Byzantine, radiation upsets |
| Redundancy | Duplex, TMR, voting |
| Quantitative reliability | Failure probabilities |
| Systems thinking | Common-mode failures, diversity |
| Safe states | Fail-safe, fail-operational |
| Engineering discipline | Standards, hazard analysis, fault testing |

> [!TIP]
> The key idea: "First I'll ask which state is **safe** on a failure. If it's possible to stop safely (a train brakes), detecting the fault is enough (fail-safe). If stopping isn't possible (a rocket during ascent, a car's steering at speed), the system must **keep working** after a fault (fail-operational), which requires at least three channels or self-checking pairs."

---

## 1. Problem Statement

> 🎤 "Design the control computer architecture for (a) engine and flight control of a rocket during ascent, and (b) a car's electronic steering and brakes (steer-by-wire, brake-by-wire). The control loop runs at 1 kHz, no single fault may lead to a loss of control, and the system must survive radiation upsets."

**Scenarios:**

```
One of the rocket's three computers issued a wrong command due to a memory upset → voting discards it, and the channel is excluded
A pressure sensor "froze" at one value → mid-value selection across three sensors ignores it
A bug in the software shared by all three channels → an independent safety monitor notices the limits being exceeded
One steering channel fails at 120 km/h → the car keeps steering, and the driver is warned
An infotainment task hung → it has no effect on the brakes whatsoever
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
| Loop rate? | 1 kHz, a 1 ms deadline | A time budget, determinism |
| The safe state? | A rocket during ascent and steering at speed — stopping isn't possible | Fail-operational |
| How many faults to survive? | Any single fault without losing the function | At least three channels or self-checking pairs |
| The reliability target? | A catastrophic failure is extremely unlikely (around 10⁻⁹ per hour for the highest automotive and aviation categories) | Quantitative analysis |
| Radiation? | Yes, for the rocket (and space) | ECC, upset detection, voting |
| Sensors and actuators? | Redundant | Voting at the input and output |
| Certification? | Cars — ISO 26262, aviation — DO-178C | Processes and evidence |
| Non-critical functions on the same hardware? | Desirable (savings) | Mixed-criticality partitioning |

### Functional requirements

1. The loop: read sensors → compute control → command the actuators — every millisecond.
2. Detecting faults in sensors, computers, actuators and communication.
3. Isolating the faulty component and continuing to operate.
4. Moving to a safe or degraded state on multiple faults.
5. Recording data for investigations.
6. Interacting with non-critical systems without risk to critical ones.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Deadline | 100% of cycles ≤ 1 ms (not "on average") | Late = a wrong command |
| Jitter | Minimal and bounded | The control loop's stability |
| Fault tolerance | Any single fault without losing the function | People's safety |
| Detection | A fault detected within a few cycles | Limiting harm |
| Predictability | Behavior that's provable and verifiable | Certification |

---

## 3. Estimates: Time and Reliability

⏱️ 5 min

### The 1 ms cycle budget

```
Reading sensors over the buses          100 µs
Computing the control law               300 µs
Cross-channel exchange and voting       200 µs
Commanding the actuators                100 µs
Slack                                   300 µs
──────────────────────────────────────────────
Total                                 1,000 µs

The slack is for the worst case, not the average
```

### The reliability of redundancy

```
Let the probability of one computer failing during a flight (1 hour) be p = 10⁻⁵

One channel:           system failure ≈ 10⁻⁵
Two channels (either works, but on a disagreement it's unknown who is right):
                       both failed ≈ p² = 10⁻¹⁰, but on a disagreement you must know which one is faulty
TMR (2 of 3 needed):   failure ≈ 3p² − 2p³ ≈ 3 × 10⁻¹⁰

TMR cuts the failure probability from 10⁻⁵ to ~3 × 10⁻¹⁰ — by a factor of tens of thousands
```

> [!WARNING]
> This arithmetic holds **only for independent failures**. If all three channels run the same program with the same bug, they fail at the same moment, and the system's failure probability equals that bug's probability, not 3 × 10⁻¹⁰. In practice, reliability is limited precisely by **common-mode failures** (Deep Dive 5).

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| The 1 ms budget includes voting | Synchronized channels, a fast exchange |
| TMR gives a huge gain with independent failures | Three channels for fail-operational |
| Common causes erase the gain | Diversity, an independent monitor |

---

## 4. Interfaces

⏱️ 2 min

| Interface | Contents | Properties |
|:----------|:---------|:-----------|
| Sensors → channels | Pressures, temperatures, positions, inertial data, wheel speeds | Every channel reads every sensor (cross-strapping) |
| Channel ↔ channel | Input data, computed outputs, health status | A deterministic exchange every cycle |
| Channels → actuators | Commands (thrust, valves, control surfaces, brake pressure) | Voting at or before the actuator |
| The safety monitor | Key parameters, the right to stop or switch over | An independent path |
| Non-critical systems | Only telemetry outward, limited commands inward | A one-way or strictly filtered gateway |

---

## 5. Data and State

⏱️ 1 min

| Data | Where | Why |
|:-----|:------|:----|
| The state vector (estimates of position, velocity, pressure) | Each channel's memory, synchronized | The control law |
| Configuration and parameters | Protected memory, with checksum verification | A wrong parameter = wrong control |
| The health of channels, sensors, actuators | Each channel + the exchange | FDIR |
| A "black box" | Non-volatile memory, telemetry | Investigations |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    S1["🌡️ Sensors A"] --> C1
    S2["🌡️ Sensors B"] --> C1
    S3["🌡️ Sensors C"] --> C1
    S1 --> C2
    S2 --> C2
    S3 --> C2
    S1 --> C3
    S2 --> C3
    S3 --> C3
    C1["🖥️ Channel 1"] ---|"exchange every cycle"| C2["🖥️ Channel 2"]
    C2 --- C3["🖥️ Channel 3"]
    C1 --- C3
    C1 --> V["🗳️ Voting<br/>(2 of 3)"]
    C2 --> V
    C3 --> V
    V --> ACT["⚙️ Actuators<br/>(redundant)"]
    MON["🛡️ An independent<br/>safety monitor"] -.->|"limiting / switching over"| ACT
    C1 & C2 & C3 -.->|"telemetry only"| NC["📺 Non-critical systems"]
```

🗣️ "Key decisions:
- **three independent channels** (computers) with separate power, clocks and physical separation;
- **cross-strapped sensors**: every channel reads all three sensor sets and selects the middle value;
- the channels run **cycle-synchronized** and exchange inputs and outputs;
- **2-of-3 voting** at the output: the faulty channel's command is discarded and the channel is excluded;
- **an independent safety monitor** with simpler logic checks that commands stay within allowed limits — protection against a bug shared by all channels;
- **non-critical systems** receive only telemetry and can't affect control."

---

## 7. Deep Dive 1: Determinism and Real Time

> 🎤 "Why can't you just take a fast server running Linux and write a control loop?"

### Hard real time

📘 In **hard real-time** systems what matters isn't the average time but **the worst**: if a cycle takes 200 µs 99.999% of the time and 3 ms once an hour, the system is broken. So the design targets **the WCET** (worst-case execution time).

| Source of unpredictability | Solution |
|:---------------------------|:---------|
| Dynamic memory allocation, garbage collection | All memory allocated at startup, no GC |
| Loops with an unbounded number of iterations | Only bounded loops, provable limits |
| Caches and branch prediction | Measuring the worst case, cache locking, slack |
| Interrupts | Bounded and accounted for in the budget, prioritized |
| A general-purpose OS | An RTOS or "bare metal", dedicated cores |
| A network with unpredictable latency | Deterministic buses (Deep Dive 7) |

### Scheduling

| Approach | How | Properties |
|:---------|:----|:-----------|
| **A cyclic executive / time-triggered scheduling** | Tasks in predefined slots of every cycle | Maximum predictability, easy to prove, inflexible |
| Preemptive by priority (e.g. rate monotonic) | A more frequently run task gets a higher priority | Flexible, with a theory for schedulability, harder to prove |

### Priority inversion

📘 A well-known case: in 1997 the **Mars Pathfinder** lander rebooted periodically. A low-priority task held a shared resource (a mutex), a high-priority task waited for it, and a medium-priority task preempted the low-priority one — the high-priority task missed its deadline, and the watchdog timer rebooted the system. The fix was **priority inheritance** (the task holding the resource temporarily gets the waiting task's priority); it was enabled remotely.

| Decision | Why |
|:---------|:----|
| Priority inheritance or a priority ceiling | Against inversion |
| A minimum of shared resources between tasks of different criticality | Less mutual interference |
| **A watchdog timer** | A hang is detected in hardware |

---

## 8. Deep Dive 2: The Fault Model and Detecting Faults

> 🎤 "Which faults do you intend to survive?"

| Fault type | Example | Difficulty |
|:-----------|:--------|:-----------|
| **Fail-stop** (fail-silent) | A channel stopped responding | Easy to detect via a timeout |
| **Wrong output** | A channel outputs a plausible but wrong value | Requires comparison with other channels |
| **Stuck-at** | A sensor outputs the same value over and over | Plausibility checks and comparison |
| **A transient upset** (radiation, SEU) | A particle flips a bit in memory or a register | ECC, retries, voting |
| **Byzantine** | A channel reports **different** values to different recipients | Requires more channels or signed messages |

### Radiation upsets

📘 In space and at high altitude, charged particles cause **single event upsets**: a bit flipping in memory or logic. It's not damage — after rewriting, everything works — but a wrong bit can produce a wrong command.

| Protection | How |
|:-----------|:----|
| **ECC memory** | Corrects single-bit errors, detects double-bit ones |
| Periodic memory checking (scrubbing) | Fixing errors before two accumulate in one word |
| Radiation-hardened components | More expensive and slower; the alternative — ordinary components + redundancy and voting |
| Voting between channels | An upset in one channel is discarded |
| Restarting and resynchronizing a channel | The channel returns to service after an upset |

### Byzantine faults

📘 If a faulty channel can tell channel 2 "the value is 100" and channel 3 "the value is 0", simple voting breaks: the channels see different pictures. Reaching agreement with f Byzantine faults requires **3f + 1** participants (as in [consensus](../../../01_Fundamentals/08_Consensus/README.md#2-why-its-hard-failure-models-and-flp)), or **signed messages** and broadcast buses where every recipient is guaranteed to see the same thing.

| Decision | Why |
|:---------|:----|
| Buses where every node receives the same message | You can't "say different things" to different recipients |
| An exchange with the sender's signatures / checksums | A relayed message can't be forged |
| Four channels, if Byzantine faults are considered realistic | 3f + 1 with f = 1 |

---

## 9. Deep Dive 3: Redundancy Architectures

> 🎤 "Compare the options for computer redundancy."

| Architecture | How | After 1 fault | Use |
|:-------------|:----|:--------------|:----|
| **Simplex** | One channel + self-diagnostics | The function is lost | Non-critical functions |
| **Duplex** with comparison | Two channels; on a disagreement — failure | **Fail-safe**: detected, but who's right is unknown → a safe stop | Where stopping is possible |
| **A self-checking pair** (lockstep) | Two cores run the same thing synchronously, compared every clock cycle | The pair "goes silent" on a disagreement — it behaves as fail-silent | A building block for more reliable systems |
| **Two self-checking pairs** (dual-duplex) | Two self-checking pairs, the healthy one operates | **Fail-operational** | Cars (steer/brake-by-wire), aviation |
| **TMR** (triple modular redundancy) | Three channels, 2-of-3 voting | **Fail-operational**, the faulty one is excluded | Rockets, aviation, space |
| Four channels | Voting, survives 2 faults or 1 Byzantine | Fail-operational twice | The strictest requirements |

### Voting

| Question | Solution |
|:---------|:---------|
| Exact or approximate comparison? | Integers and discrete commands — exact; real values (due to different sensors and evaluation order) — with a tolerance, or **mid-value selection** |
| The channels drifted out of sync? | Cycle-level synchronization (a shared clock or a synchronization protocol), with everyone computing on identical inputs |
| Where to vote? | At the computers' output (before the actuators) and/or at the actuators themselves (each actuator accepts the majority command, or forces are physically summed) |
| A channel systematically disagrees | Exclude it, restart it, resynchronize it, bring it back |

> [!IMPORTANT]
> **Senior+ signal:** explain why **two channels aren't enough for fail-operational** (on a disagreement it's unknown who's right), and show in numbers how TMR reduces the failure probability — with the caveat about independent failures.

---

## 10. Deep Dive 4: Sensor Redundancy

> 🎤 "The computers are triplicated, but there's a single angle sensor. Is that OK?"

📘 No. Computer redundancy is useless if there's a single **input**: all three channels will faithfully compute control from a wrong value. A well-known example is the Boeing 737 MAX's MCAS system, which in its original version relied on data from a single angle-of-attack sensor; wrong readings from that sensor led to erroneous commands. The lesson: redundancy is needed **along the whole chain** — sensors, computers, actuators, power, communication.

### Mid-value selection

```
Three pressure sensors: 102, 101, 487 (the third is faulty)
Mid-value selection: 102 → the faulty one is ignored automatically
The arithmetic mean: 230 ❌ — one error spoiled the result

A consistency check: 487 differs from the other two by more than the tolerance for longer than N cycles → the sensor is flagged faulty
```

| Decision | Why |
|:---------|:----|
| **Three sensors** for every critical quantity | Voting at the input |
| Mid-value selection instead of the arithmetic mean | One outlier has no effect |
| Plausibility checks (range, rate of change) | Detecting stuck-at values and jumps |
| **Analytical redundancy** | Estimating a quantity from a model and other sensors (e.g. speed from the wheels, inertial data and GPS) |
| Accounting for different sensors' latency and noise | A correct comparison |

---

## 11. Deep Dive 5: Common-Mode Failures and Diversity

> 🎤 "Three identical computers running the same program. Why is that dangerous?"

📘 An example is the first flight of the **Ariane 5** rocket in 1996: both inertial reference systems (primary and backup) ran **the same software**, inherited from Ariane 4. Converting a 64-bit floating-point number into a 16-bit integer overflowed (the new rocket's horizontal velocity values were larger), raising an exception — and **both** systems shut down one after the other. Redundancy didn't help, because the failure was **common**.

### Sources of common-mode failures

| Source | Protection |
|:-------|:-----------|
| The same bug in the software | **Diversity**: different software, different compilers, different development teams |
| Identical hardware with the same defect | Different processors or manufacturers |
| Shared power | Independent power sources |
| A shared clock generator | Independent clocks |
| Physical damage (fire, impact) | Physically separating the channels |
| Shared wrong requirements | Independent reviews of requirements |

### A simple independent monitor

📘 Full diversity (N different implementations of a complex program) is expensive and doesn't guarantee independent errors. A common, practical approach is **a simple safety monitor**: a small, easily verified program on a separate computer that doesn't control anything, only checks **safety limits** (pressure no higher than X, angle no greater than Y, a command not changing faster than Z) and, on a violation, switches the system into a safe mode or to a backup controller. Complex logic can err, but a simple limit check is far easier to get right.

> [!WARNING]
> Redundancy protects against **random** hardware failures, but not against **systematic** ones (design errors). Diversity, an independent monitor and verification processes are what work against systematic errors.

---

## 12. Deep Dive 6: Safe States and FDIR

> 🎤 "What does the system do once a fault is detected?"

### The safe state

| Type | When | Example |
|:-----|:-----|:--------|
| **Fail-safe** | A safe state exists and is reachable on a fault | A train brakes; a machine tool stops |
| **Fail-operational** | Stopping isn't possible | A rocket during ascent, steering at speed, an aircraft in flight |
| **A degraded mode** | After a fault, it operates with restrictions | A car limits its speed and asks the driver to stop |

### FDIR: fault detection, isolation and recovery

```mermaid
stateDiagram-v2
    [*] --> TMR: all three channels healthy
    TMR --> Duplex: one channel's fault detected and isolated
    Duplex --> TMR: the channel restarted and resynchronized
    Duplex --> SafeMode: a second fault
    TMR --> SafeMode: the safety monitor detects a limit violation
    SafeMode --> [*]: a safe stop or an emergency procedure
```

| Step | How |
|:-----|:----|
| **Detection** | Voting, timeouts, plausibility checks, watchdog timers, built-in tests |
| **Isolation** | Identifying the faulty component and excluding it from voting |
| **Recovery** | Reconfiguration (TMR → duplex), restarting the channel, resynchronizing its state from the healthy ones |

### A rocket: an engine-out and abort decisions

📘 A rocket with multiple engines can retain the ability to complete its mission if one of them fails (by redistributing thrust and the burn time of the rest) — that's fail-operational at the propulsion level. Separately, there's **an independent system** for flight termination and crew escape, which must not depend on the main control system.

---

## 13. Deep Dive 7: Networks and Mixed-Criticality Partitioning

### Deterministic networks

| Network | Properties |
|:--------|:-----------|
| CAN (with a schedule) | Common in cars, message priorities, limited speed |
| **FlexRay** | Deterministic time slots, two channels |
| **TTEthernet / TSN** | Ethernet with delivery-time guarantees for critical traffic |
| Redundant buses | One bus failing doesn't interrupt communication |

📘 Ordinary Ethernet and TCP provide no delivery-time guarantees: a queue in a switch can delay a critical message. So control uses networks where every critical message has **a pre-allocated time** for transmission.

### Mixed-criticality partitioning

| Decision | Why |
|:---------|:----|
| **Time and space partitioning** (like ARINC 653 in avionics, a hypervisor) | A non-critical task can't take over the processor or corrupt a critical task's memory |
| Separate hardware for the most critical functions | The strongest isolation |
| A one-way gateway from the critical side to the non-critical side | Infotainment receives telemetry but can't send a command to the brakes |
| Strictly filtering the allowed commands in the other direction | If a command is needed (e.g. a drive mode), the critical side validates it |

---

## 14. Deep Dive 8: Standards, Verification and Operations

### Standards

| Standard | Domain | Levels |
|:---------|:-------|:-------|
| **ISO 26262** | Cars | ASIL A–D (D is the strictest, e.g. brakes and steering) |
| **DO-178C** | Aviation software | DAL A–E (A — a failure is catastrophic) |
| IEC 61508 | General functional safety | SIL 1–4 |

### Hazard analysis

| Method | The idea |
|:-------|:---------|
| **FMEA** | For every component: how it can fail and what that leads to |
| **FTA** (a fault tree) | From a catastrophic event downward — which combinations of faults lead to it, with probabilities |
| Requirements traceability | Each safety requirement → implementation → test |

### Verification

| Method | Why |
|:-------|:----|
| Unit tests with coverage (for the highest levels — modified condition/decision coverage) | A requirement of the standards |
| **HIL** (hardware in the loop) | Real computers with simulated sensors and plant |
| **Fault injection** | Disconnecting a channel, bit flips, stuck sensors, bus delays — testing FDIR |
| Monte Carlo simulation | Parameter spread and scenarios |
| Formal verification of critical parts | Proving properties (e.g. of voting and scheduling) |
| Static code analysis, banning dangerous constructs | Predictability (e.g. the MISRA C rules) |

### Operations

| Decision | Why |
|:---------|:----|
| Telemetry on the health of channels and sensors | Detecting degradation before a failure (see [telemetry](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md#14-deep-dive-8-rocket-telemetry-security-and-privacy)) |
| A "black box" | Investigations |
| Updates — re-verified and gradual | Changing safety software requires the same process (see [OTA](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md#9-deep-dive-3-ab-partitions-and-atomic-installation)) |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A rare long cycle | A missed deadline | WCET, static memory, scheduling |
| Priority inversion | Hangs and reboots | Priority inheritance, a watchdog |
| A radiation bit flip | A wrong command | ECC, scrubbing, voting |
| One channel outputs a wrong value | Wrong control | TMR, 2-of-3 voting |
| Two channels disagree | It's unknown who's right | Three channels or self-checking pairs |
| A Byzantine channel | Different channels see different pictures | Broadcast buses, signatures, 3f + 1 |
| One sensor for a critical quantity | Every channel computes from an error | Three sensors, mid-value selection |
| The same software bug in every channel | A simultaneous failure | Diversity, a simple monitor |
| Shared power | Every channel fails | Independent sources |
| Infotainment affects the brakes | Danger | Time and space partitioning, one-way gateways |
| An untested failure path | FDIR won't work | Fault injection, HIL |

---

## 16. What Changes as the Requirements Grow

> 🎤 "You need to survive any two faults, or a Byzantine fault?"

| Change | Why |
|:-------|:----|
| Four channels (or more) | Two faults / one Byzantine |
| More diversity | Systematic errors |
| Formal verification of key parts | Proofs, not just tests |
| Even stricter networks with guarantees | Communication delays and failures |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Failure models, 3f + 1 | [08-consensus](../../../01_Fundamentals/08_Consensus/README.md) | Byzantine faults |
| Reliability patterns | [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md) | Detection and isolation |
| A/B and automatic fallback | [Tier 2 · 4J · 02](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md) | Updating critical software |
| Rocket telemetry | [Tier 2 · 4J · 01](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md) | Channel health |
| Common-mode failures | [Tier 2 · 4G · 05](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md) | Hidden dependencies |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Hard real time, WCET** | The worst-case time, not the average |
| **Jitter** | The spread in execution time |
| **A cyclic executive** | Time-triggered scheduling |
| **Priority inversion and inheritance** | A trap of preemptive systems, and its fix |
| **A watchdog** | Detecting a hang in hardware |
| **SEU, ECC, scrubbing** | Radiation upsets and protection |
| **A Byzantine fault** | Different values to different recipients |
| **Fail-safe, fail-operational** | A safe stop, or continuing to operate |
| **A self-checking pair (lockstep)** | Two cores with constant comparison |
| **TMR, 2-of-3 voting** | Triple redundancy |
| **Mid-value selection** | Voting for real values |
| **Analytical redundancy** | Estimating from a model and other sensors |
| **A common-mode failure, diversity** | One cause hits every channel; protection via different implementations |
| **A simple safety monitor** | An independent check of limits |
| **FDIR** | Fault detection, isolation and recovery |
| **ASIL, DAL, FMEA, FTA** | Functional safety levels and methods |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Can ordinary (non-radiation-hardened) processors be used in space?</b></summary>

Yes, if their vulnerability is compensated for by the architecture: several channels with voting, ECC, frequent memory checks, and fast restarting and resynchronization of a channel after an upset. This is cheaper and gives more performance than radiation-hardened processors — companies in the new space industry have publicly described approaches like this.
</details>

<details>
<summary><b>How do you synchronize three channels?</b></summary>

A shared, time-synchronized cycle (a clock synchronization protocol between channels, or a shared redundant source), exchanging input data at the start of the cycle (everyone computes on identical inputs), and exchanging results at the end. Channels that drift beyond the synchronization tolerance are excluded.
</details>

<details>
<summary><b>What if the voter itself is a single point of failure?</b></summary>

Voting is made redundant: each channel votes on its own (using every channel's data), and the actuators either accept the majority of commands or physically sum the forces of several independent actuating mechanisms, so one wrong one can't outweigh two right ones.
</details>

<details>
<summary><b>How do these ideas apply to distributed cloud systems?</b></summary>

The ideas carry over: quorums instead of voting, fencing instead of excluding a channel, static stability instead of a safe state, diversity (different providers, different implementations) against common failures. The difference is the time scale: milliseconds and provability versus seconds and probabilistic reliability.
</details>

<details>
<summary><b>How does automotive steer-by-wire differ from rocket control?</b></summary>

A car is mass-produced and cheap — more often two self-checking pairs rather than TMR, certification under ISO 26262 ASIL D, a long service life and maintenance; a rocket — a short mission, radiation, enormous loads, often TMR. The common principles are fail-operational, redundancy along the whole chain, and a safety monitor.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Designing for the average time | A missed deadline in the worst case | WCET and slack |
| Dynamic memory and GC in the loop | Unpredictable pauses | Static memory |
| Two channels for fail-operational | On a disagreement, it's unknown who's right | Three channels or self-checking pairs |
| Making only the computers redundant | One sensor is a single point of failure | Redundancy along the whole chain |
| The arithmetic mean of sensors | One outlier spoils the result | Mid-value selection |
| The same software in every channel with no protection | A common failure | Diversity, a simple monitor |
| Shared power and clock | A common failure | Independent sources |
| Ethernet/TCP for control | No latency guarantees | Deterministic networks |
| Infotainment on the same processor without isolation | Affecting critical functions | Time and space partitioning |
| Not testing failures | FDIR won't work for real | Fault injection, HIL |
| Computing reliability without common causes | An inflated estimate | Fault tree analysis with common causes |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> First — the safe state: if stopping is possible, fail-safe (detection) is enough; if not (a rocket during ascent, steering at speed) — fail-operational, at least three channels or two self-checking pairs. A 1 kHz loop: a 1 ms budget (sensors 100 µs, compute 300, exchange and voting 200, actuators 100, slack 300) for the worst case — WCET, static memory with no GC, bounded loops, time-triggered scheduling or an RTOS, priority inheritance (the Mars Pathfinder lesson), a watchdog. The fault model: fail-stop, wrong output, stuck-at, radiation upsets (ECC, scrubbing, voting), Byzantine (broadcast buses, signatures, 3f + 1). TMR with 2-of-3 voting cuts the failure probability from 10⁻⁵ to ~3 × 10⁻¹⁰ — only with independent failures. Sensors are triplicated, mid-value selection rather than the arithmetic mean, plausibility checks, analytical redundancy (the MCAS lesson: one sensor nullifies computer redundancy). Common causes (the Ariane 5 lesson: the same software in both systems) — diversity, independent power and clocks, physical separation, a simple independent monitor of safety limits. FDIR: detection → isolation → reconfiguration (TMR → duplex) → restart and resync; on a second fault — a safe mode. Deterministic networks (FlexRay, TSN), mixed-criticality partitioning (ARINC 653, one-way gateways). ISO 26262 / DO-178C, FMEA and FTA, HIL and fault injection.

### Self-check

- [ ] I can tell fail-safe from fail-operational and choose the right one
- [ ] I can draw up a cycle budget and explain WCET
- [ ] I can list the sources of unpredictability and the countermeasures
- [ ] I can explain priority inversion
- [ ] I can describe the fault model, including radiation and Byzantine faults
- [ ] I can compare redundancy architectures
- [ ] I can compute TMR's reliability and name its limitation
- [ ] I can design sensor redundancy
- [ ] I can protect against common-mode failures
- [ ] I can describe FDIR and mixed-criticality partitioning

### Further reading

- Lions J.-L. et al., *ARIANE 5 Flight 501 Failure — Report by the Inquiry Board* (1996)
- Glenn Reeves, *What Really Happened on Mars?* (Mars Pathfinder, 1997)
- Lamport, Shostak, Pease, *The Byzantine Generals Problem* (1982)
- Kopetz, *Real-Time Systems: Design Principles for Distributed Embedded Applications*
- ISO 26262, DO-178C — overviews of the functional safety standards
- The [08-consensus](../../../01_Fundamentals/08_Consensus/README.md) topic
