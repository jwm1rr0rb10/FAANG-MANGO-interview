**English** | [Русский](README.ru.md)

# Tier 2 · 4J · 02. An OTA Update System for a Vehicle Fleet

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** supply chain threats and the TUF / Uptane frameworks (image and director repositories, offline keys), protection against rollback to a vulnerable version, delta updates and resumable downloads, atomic installation on A/B partitions with automatic fallback, coordinating dozens of ECUs and version compatibility, installation preconditions, a staged rollout with telemetry gates, handling failures, a digital twin of the fleet and the long tail, regulatory requirements, distribution bandwidth and the driver's experience
> **Builds on:** [Tier 2 · 4J · 01 Telemetry](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md#13-deep-dive-7-anomaly-detection) (cohort comparison), [Tier 2 · 4G · 06 Deployment](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md#9-deep-dive-3-canaries-and-automated-analysis) ([rollback and compatibility](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md#10-deep-dive-4-rollback-and-version-compatibility)), [Tier 2 · 4I · 02 Secrets](../../I.%20Security%20and%20Privacy/02_Design%20a%20Secrets%20Management%20System%20%28Vault-like%29/README.md), [Tier 2 · 4G · 03 CDN](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/03_Design%20a%20CDN%20with%20Edge%20Compute/README.md#9-deep-dive-3-eviction-admission-and-large-files), [Tier 2 · 4F · 04 Workflow](../../F.%20Data%20Processing%20and%20Distributed%20Compute/04_Design%20a%20Workflow%20Orchestration%20System%20%28Airflow%20or%20Temporal%29/README.md)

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
7. [Deep Dive 1: Supply Chain Security](#7-deep-dive-1-supply-chain-security)
8. [Deep Dive 2: Delta Updates and Downloading](#8-deep-dive-2-delta-updates-and-downloading)
9. [Deep Dive 3: A/B Partitions and Atomic Installation](#9-deep-dive-3-ab-partitions-and-atomic-installation)
10. [Deep Dive 4: Coordinating Many ECUs](#10-deep-dive-4-coordinating-many-ecus)
11. [Deep Dive 5: A Staged Rollout and Gates](#11-deep-dive-5-a-staged-rollout-and-gates)
12. [Deep Dive 6: Failures and Rollback](#12-deep-dive-6-failures-and-rollback)
13. [Deep Dive 7: Fleet State and the Long Tail](#13-deep-dive-7-fleet-state-and-the-long-tail)
14. [Deep Dive 8: Distribution, the Driver's Experience and Other Devices](#14-deep-dive-8-distribution-the-drivers-experience-and-other-devices)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

We already designed [deploying servers](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md). Updating vehicles is similar in its ideas (stages, gates, rollback), but the stakes are different:

- **People's safety**: a bug in a braking system update isn't a 500 error but a crash risk.
- **You can't "log into the server"**: a vehicle may be offline, out of charge, with its owner in another country; a failed update can turn it into a "brick" that needs a tow truck.
- **Supply chain security**: an attacker who manages to push their own update gains control over millions of vehicles.
- **Dozens of computers in one vehicle**: an update is a consistent set of versions for many electronic control units (ECUs).

| What's tested | Where it shows up |
|:--------------|:------------------|
| Supply chain security | Signatures, key roles, TUF / Uptane |
| On-device reliability | A/B partitions, automatic fallback |
| Distributed consistency | Many ECUs' versions as a single whole |
| Transfer efficiency | Deltas, a CDN, resumable downloads |
| Staged rollouts | Telemetry gates |
| Working with a fleet | A digital twin, the long tail |
| Regulation | Traceability of updates |

> [!TIP]
> The key idea: "Every step of an update must be **verifiable** (signatures), **atomic** (the vehicle is either on the old or the new consistent version) and **reversible** (an automatic fallback if the new version doesn't boot). A vehicle must never be left inoperable."

---

## 1. Problem Statement

> 🎤 "Design an OTA update system for a fleet of 5 million vehicles. A vehicle has dozens of ECUs, some updatable over the air: infotainment, the gateway, driver assistance systems, battery management, brakes. Releases are monthly, plus urgent security fixes. It must roll out safely and quickly."

**Scenarios:**

```
A monthly release: employees → 0.1% → 1% → 10% → the whole fleet in ~3 weeks
At 1%, the infotainment reboot rate rose → the rollout is halted automatically
An update was interrupted because the 12-volt battery ran down → the vehicle booted from the old partition and works
A critical vulnerability → an urgent fix for the whole fleet within days, with rollback to the vulnerable version impossible
An attacker breached a distribution server → vehicles reject their "update" (the wrong signatures)
A vehicle was offline for 8 months → it gets the update via an intermediate version
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 3 min |
| API and data | 5 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 2 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Fleet size? | 5M vehicles, many models and hardware revisions | Targeting and compatibility |
| What's updated? | Infotainment (GBs), the gateway, ADAS, the battery, brakes and other ECUs | Different installation mechanisms |
| Sizes? | A full infotainment image ~3 GB, a delta ~300 MB | Deltas are mandatory |
| Frequency? | Monthly + urgent fixes | A release pipeline and fast paths |
| Connectivity? | Wi-Fi at home, cellular | Background downloads, Wi-Fi preferred |
| When to install? | The vehicle is parked, with enough charge, the owner's consent or a schedule | Installation preconditions |
| Regulators? | Update management requirements (e.g. UNECE R156), per-country approvals | Traceability, targeting by region |
| Offline for a long time? | Some vehicles for months | Upgrade paths from old versions |

### Functional requirements

1. A software catalog: packages per ECU, versions, compatibility.
2. Signed releases and verification on the vehicle.
3. Delta and full updates, resumable downloads.
4. Atomic installation with automatic fallback.
5. Coordinating updates across several ECUs.
6. Campaigns: targeting by model, revision, region, current versions.
7. A staged rollout with automatic gates.
8. Tracking installed versions per vehicle, and reports.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Security | Only authentic updates, no rollback to vulnerable ones | Control over vehicles |
| Reliability | Not a single vehicle left without a working version | People's safety |
| Speed | The whole fleet in ~2–4 weeks; critical ones — days | Fixes |
| Efficiency | Minimal traffic | Cost and download time |
| Traceability | What was installed, when and where | Regulators, recall campaigns |
| The driver's experience | Installation doesn't interfere with trips | Convenience |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Full images:   3 GB × 5M vehicles = 15 PB per release ❌
Deltas:        300 MB × 5M = 1.5 PB per release
Over 3 weeks:  1.5 PB / (21 × 86,400 s) ≈ 830 MB/s ≈ 6.6 Gbps on average, with peaks several times higher

Downloading a delta over 50 Mbps Wi-Fi: 300 MB ≈ 48 seconds
Over cellular: expensive → only urgent, small updates

Status reports: 5M vehicles × several events per install → a small but important stream
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Full images — 15 PB | Deltas relative to the installed version |
| Gbps of distribution | A CDN, controlling the rollout speed |
| Downloads take minutes, not hours | Background downloads, scheduled installation |
| Every report matters | Reliably tracking each vehicle's state |

---

## 4. API

⏱️ 2 min

### Vehicle → update server

```http
POST /v1/updates/check
{ "vin": "…", "hardware": { "gateway": "HW3.1", "infotainment": "MCU2" },
  "installed": { "gateway": "5.2.0", "infotainment": "2026.40.1", "brakes": "3.4.2", "bms": "7.1.0" },
  "region": "DE", "metadata_versions": { "root": 4, "targets": 812 } }
→ signed metadata: what to install, which files, hashes, sizes, the order, installation preconditions

POST /v1/updates/report   { "vin": "…", "campaign": "2026.44", "ecu": "infotainment",
                            "status": "installed | failed | rolled_back", "error": "…" }
```

### Campaigns (administrators)

```yaml
campaign: release-2026.44
bundle: vehicle-sw-2026.44          # a consistent set of ECU versions
target: { models: [X, Y], hardware: [HW3.1, HW4], regions: [EU, US], approvals: required }
stages: [employees, 0.1%, 1%, 10%, 50%, 100%]
gates: { install_success: ">= 99.5%", reboot_rate_delta: "<= 5%", dtc_rate_delta: "<= 5%" }
preconditions: { parked: true, battery_soc: ">= 30%", schedule: owner_choice }
```

---

## 5. Data Model

⏱️ 3 min

| Data | Contents | Why |
|:-----|:---------|:----|
| **The software catalog** | ECU × hardware revision × version → image, hash, size | What exists |
| **A compatibility matrix** | Which ECU versions work together | Consistent sets |
| **Bundles** | The "vehicle" version = every ECU's version | The unit of release |
| Deltas | (from version A → to version B) for popular A versions | Saving traffic |
| **A digital twin** | VIN → each ECU's installed version, hardware, region, last contact | Targeting and tracking |
| Campaigns and stages | The target, stages, gates, state | Managing the rollout |
| Installation reports | VIN, ECU, result, error, time | Gates and traceability |
| Uptane metadata | Signed roles, metadata versions | Security |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    BUILD["🔧 Build and tests<br/>(including test rigs and HIL)"] --> SIGN["🔑 Signing<br/>(offline keys, HSM)"]
    SIGN --> IMG[("📦 The image repository<br/>+ deltas")]
    IMG --> CDN["🌐 CDN"]
    CAMP["🎯 Campaigns<br/>and the rollout controller"] --> DIR["🧭 The director repository:<br/>what this vehicle should install"]
    TWIN[("🪞 The fleet's<br/>digital twin")] --> DIR
    subgraph CAR["🚗 The vehicle"]
        GW["The update gateway:<br/>verifying metadata,<br/>downloading, orchestrating"] --> ECU1["Infotainment<br/>(A/B)"]
        GW --> ECU2["ADAS<br/>(A/B)"]
        GW --> ECU3["Brakes, BMS<br/>(bootloader)"]
    end
    DIR -->|"signed instructions"| GW
    CDN -->|"images and deltas"| GW
    GW -->|"reports"| TWIN
    TEL["📈 Cohort telemetry"] --> CAMP
```

🗣️ "Key decisions:
- **the build** with tests on rigs and HIL (hardware in the loop), **signing** with keys in an HSM, root keys offline;
- **two repositories per the Uptane model**: the image repository (what exists, signed offline) and the director repository (what a specific vehicle should install, signed online) — compromising one isn't enough for an attack;
- **a CDN** distributes images and deltas;
- **the vehicle's gateway** verifies every signature, downloads, and orchestrates installation across ECUs;
- ECUs with **A/B partitions** install to the inactive partition and switch atomically, with automatic fallback;
- **the rollout controller** advances stages through gates driven by cohort telemetry;
- **the digital twin** stores each vehicle's installed versions."

---

## 7. Deep Dive 1: Supply Chain Security

> 🎤 "How do you guarantee a vehicle installs only an authentic update, even if a server is breached?"

### Threats

| Attack | The idea |
|:-------|:---------|
| A forged update | An attacker distributes their own image |
| **Rollback to a vulnerable version** | The vehicle is "offered" an old signed version with a known vulnerability |
| A freeze | The attacker hides new updates, leaving the vehicle vulnerable |
| Mix-and-match | A set of versions that was never released together |
| Compromising a distribution server or a key | Abusing trust in the infrastructure |

### TUF and Uptane

📘 **TUF** (The Update Framework) splits trust among roles with different keys; **Uptane** is its adaptation for vehicles, which has become an industry standard.

| Role | What it signs | Where the key lives |
|:-----|:--------------|:--------------------|
| **Root** | Which keys belong to which roles | Offline, a threshold of several people |
| Targets | The list of images, hashes, sizes | Offline / HSM |
| Snapshot | The versions of all metadata (protection against mix-and-match) | Online |
| **Timestamp** | Metadata freshness, a short expiry (protection against freezes) | Online |

| Uptane repository | Role |
|:------------------|:-----|
| **The image repository** | "What exists": images signed with offline keys |
| **The director repository** | "What this vehicle should install": instructions for a specific VIN, an online key |

📘 A vehicle installs an image only if **both** repositories agree: the director ordered it, and the image is signed in the image repository with the same hash. Breaching the online director doesn't let an attacker slip in an unsigned image; stealing the image repository's data doesn't let them order vehicles to install anything.

### On the vehicle

| Mechanism | How |
|:----------|:----|
| Verifying the signatures and expiries of all metadata | Rejecting forged and stale metadata |
| **An anti-rollback counter** in secure storage | A version below the minimum allowed isn't installed |
| **Secure boot** | Each boot stage verifies the next one's signature — a modified image won't run |
| Keys in a secure module | They can't be extracted to forge reports |

> [!IMPORTANT]
> **Senior+ signal:** name the **rollback and freeze** attacks, not just "forgery", and explain the separation of roles and offline root keys: compromising one server must not grant control over the fleet.

---

## 8. Deep Dive 2: Delta Updates and Downloading

> 🎤 "How do you avoid downloading 3 GB onto every vehicle?"

### Deltas

```
A vehicle on version 2026.40.1 → the target 2026.44.0
The server picks the "40.1 → 44.0" delta (300 MB instead of 3 GB)
The vehicle applies the delta to its current partition and writes the result to the inactive partition
It checks the resulting image's hash — it must match the one signed in the metadata
```

| Decision | Why |
|:---------|:----|
| Binary deltas (bsdiff, zstd patches) or block-level filesystem deltas | Compact changes |
| **A delta needs the exact source version** | The source image's hash is checked before applying |
| Deltas for popular source versions | Others get a full image or a chain |
| **Verifying the result's hash** | A failed application won't lead to installing a corrupted image |
| A fallback: the full image | If the delta didn't apply |

### Downloading

| Decision | Why |
|:---------|:----|
| A resumable download in parts, with a hash per part | A dropped connection doesn't restart the download |
| **Background downloading**, preferably over Wi-Fi | Not spending cellular data, not getting in the way |
| A separate storage area for downloads | Not crowding out working data |
| Distribution via a CDN | Gbps without load on the center (see [the CDN](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/03_Design%20a%20CDN%20with%20Edge%20Compute/README.md#9-deep-dive-3-eviction-admission-and-large-files)) |
| Small urgent fixes — over cellular | Reaction speed |

---

## 9. Deep Dive 3: A/B Partitions and Atomic Installation

> 🎤 "What happens if power is lost during installation?"

### A/B partitions

```mermaid
stateDiagram-v2
    [*] --> RunningA: partition A is running (active)
    RunningA --> InstallingB: writing the new version to the inactive B
    InstallingB --> RunningA: a write / verification error — B isn't used
    InstallingB --> TryB: B verified → switch the "boot from B" pointer (attempts left: 3)
    TryB --> RunningB: B booted and passed checks → mark "B is good"
    TryB --> RunningA: B didn't boot within 3 attempts → the bootloader falls back to A
    RunningB --> [*]
```

| Mechanism | Why |
|:----------|:----|
| Writing to the **inactive** partition | The vehicle keeps working during installation; the current version isn't damaged |
| Atomically switching the boot pointer | Either the old or the new — there's no in-between state |
| **A boot attempt counter** | A new partition that hasn't marked itself "good" is rolled back by the bootloader after N attempts |
| A health check after booting | Services are up, communication with other ECUs works — only then "good" |
| The old partition is kept | A fast rollback on problems |

### ECUs without A/B

📘 Small microcontrollers (brakes, body modules) often lack the memory for two partitions. Then:

| Decision | Why |
|:---------|:----|
| An immutable bootloader with a recovery mode | Even a corrupted application can be reflashed |
| Installing **only while parked**, with power conditions met | An interruption is dangerous |
| A backup of the current version on the gateway | Reflashing the old version on an error |
| Verification after flashing before driving is allowed | The vehicle won't drive with an unverified module |

> [!WARNING]
> Updates to critical systems (brakes, steering, the battery) are never performed while driving, and the vehicle must not become available for a trip until every module has passed its checks.

---

## 10. Deep Dive 4: Coordinating Many ECUs

> 🎤 "The new ADAS version requires an updated gateway and brake module. How do you update them together?"

### Consistent bundles

```
The bundle "vehicle 2026.44" = { gateway 5.3.0, infotainment 2026.44.0, ADAS 12.1.0, brakes 3.5.0, BMS 7.1.0 }
The compatibility matrix: ADAS 12.x requires gateway ≥ 5.3 and brakes ≥ 3.5
Only whole bundles are released and tested — not individual ECU versions
```

### Orchestrating the installation

| Step | How |
|:-----|:----|
| Download everything in advance | Installation doesn't depend on connectivity |
| Check the preconditions | Parked, in P, charge ≥ 30%, not charging (or charging — per policy), the owner's consent |
| Order by dependencies | The gateway first, then the dependent modules |
| **All or nothing** | If one ECU didn't update — return the others to the previous consistent bundle |
| A final whole-vehicle check | Every module on consistent versions, diagnostics with no errors |
| Reporting the whole bundle | The digital twin is updated |

| Complication | Solution |
|:-------------|:---------|
| Flashing over CAN is slow (minutes per module) | Parallelizing independent modules, a time estimate for the driver |
| Power during installation | Keeping the 12-volt battery charged from the traction battery, monitoring charge |
| A partial failure | Rolling back step by step, retrying later, and as a last resort — a safe state and a service visit |

---

## 11. Deep Dive 5: A Staged Rollout and Gates

> 🎤 "How do you roll an update out to 5 million vehicles so that a problem affects as few as possible?"

### Stages

| Stage | Who | Duration |
|:------|:----|:---------|
| The internal fleet | Employees' vehicles | Days |
| 0.1% | A diverse sample: models, revisions, regions, climates | Days |
| 1% → 10% → 50% → 100% | Expanding when the gates are passed | Weeks |

### Telemetry gates

| Metric | Comparison |
|:-------|:-----------|
| **The installation success rate** | An absolute threshold (≥ 99.5%) |
| ECU reboots, application crashes | The updated cohort versus a control (not yet updated) |
| Error codes (DTCs) | The cohort versus the control |
| Energy consumption, temperature | The cohort versus the control, accounting for climate |
| Complaints and service visits | A manual signal |

📘 Comparing cohorts via telemetry is the same idea as in [canary analysis](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md#9-deep-dive-3-canaries-and-automated-analysis) and [fleet telemetry](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md#13-deep-dive-7-anomaly-detection): updated vehicles are compared with similar non-updated ones over the same period.

| Decision | Why |
|:---------|:----|
| **An automatic pause** when a gate is breached | A human investigates, and the rollout doesn't expand |
| Targeting a fix at the affected configuration | The rest of the fleet doesn't wait |
| Respecting regulators' approvals per country | Updates that change safety functions may require approval |
| Controlling the rollout speed | Load on the CDN and support |

---

## 12. Deep Dive 6: Failures and Rollback

> 🎤 "What can go wrong, and how does the vehicle stay operational?"

| Failure | Reaction |
|:--------|:---------|
| A corrupted download | The hash didn't match → re-download the part |
| The delta didn't apply | The full image |
| Power was lost while writing B | The vehicle keeps working on A; the install is retried |
| The new partition doesn't boot | The bootloader falls back to A after N attempts |
| The new partition booted, but the checks failed | It isn't marked "good" → rollback |
| One ECU in the bundle didn't update | The rest return to the previous bundle |
| A functional regression found later | Usually — **a quick roll-forward fix**; rolling back to the previous signed version is possible if the anti-rollback counter wasn't bumped |
| A module is "bricked" | The bootloader's recovery mode; as a last resort — service |

### Rollback and anti-rollback

📘 A contradiction: rollback is needed for reliability, and anti-rollback for security. The resolution: **the anti-rollback counter is bumped only for vulnerability fixes**. Ordinary releases can be rolled back to the previous version; after a vulnerability fix — no longer, and problems are solved by rolling forward.

> [!IMPORTANT]
> **Senior+ signal:** explicitly resolve the contradiction between **rollback** (reliability) and **anti-rollback** (security) — with a counter that's bumped only when fixing vulnerabilities.

---

## 13. Deep Dive 7: Fleet State and the Long Tail

### The digital twin

| Decision | Why |
|:---------|:----|
| For each VIN — every ECU's installed version, the hardware configuration, region, last contact | Targeting, tracking, recall campaigns |
| Updated by reports after installation and on every connection | Freshness |
| A mismatch between a report and expectations → an alert | Tampering or an error |

### The long tail

```
3 weeks after a release:
  95% of the fleet on 2026.44
  4% — offline for more than a month (garages, long trips, sold vehicles)
  1% — preconditions not met (low charge, the owner keeps postponing)
```

| Decision | Why |
|:---------|:----|
| **Upgrade paths from old versions** | A vehicle on a year-old version updates via intermediate versions or a full image |
| Supporting old metadata versions (key rotation with a chain of trust) | A vehicle that hasn't connected for a long time must be able to verify the new keys |
| Reminders to owners | Postponed installs |
| Mandatory security updates | Priority and persistent notifications |

### Regulation

📘 Rules such as **UNECE R156** require a manufacturer to have a software update management system: assessing updates' impact on safety and certified functions, traceability (which version is on which vehicle), and protecting the process. The digital twin and the campaign log are the basis for such reporting.

---

## 14. Deep Dive 8: Distribution, the Driver's Experience and Other Devices

### Distribution

| Decision | Why |
|:---------|:----|
| A CDN with images pre-positioned before a stage | The peak at the start of a stage |
| Controlling the rollout speed | Bandwidth and the load on support |
| Spreading out when vehicles check for updates | No stampede of requests in a single minute |

### The driver's experience

| Decision | Why |
|:---------|:----|
| Downloading in the background, installing on a schedule (e.g. at night) | Not interfering with trips |
| An estimate of the installation time | The driver knows when the vehicle will be ready |
| Release notes | Understanding and trust |
| Infotainment updates on A/B without stopping trips, critical modules only while parked | Safety and convenience |
| A clear message on failure | "The update was postponed, the vehicle works on the previous version" |

### Other devices: satellites and rockets

📘 The same principles under even harsher conditions: a satellite can't be physically updated, the link is narrow, and communication windows are limited. They use **backup images** (a "golden image" that can always be returned to), **redundant** computers (update one, verify it, then the rest), signatures, staging across the constellation, and rigorous verification on ground test rigs that mirror the hardware.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Full images for the whole fleet | Petabytes of traffic | Deltas |
| A forged update | Control over vehicles | Signatures, Uptane |
| Rollback to a vulnerable version | Exploiting the vulnerability | An anti-rollback counter |
| An update freeze | Vehicles stay vulnerable | Short-lived timestamp metadata |
| An online server is breached | Distributing something harmful | Two repositories, offline keys |
| Power lost during installation | A "brick" | A/B partitions, a recovery bootloader |
| The new version doesn't boot | An inoperable vehicle | A boot attempt counter, automatic fallback |
| Incompatible ECU versions | Interaction errors | Consistent bundles, all or nothing |
| A regression at 1% | Spreading to the whole fleet | Telemetry gates, auto-pause |
| Installing while driving | Danger | Strict preconditions |
| A vehicle offline for half a year | It can't update | Upgrade paths, a chain of keys |
| A download stampede at the start of a stage | CDN overload | Pre-positioning, speed control, spreading |

---

## 16. What Changes at 10x Scale

> 🎤 "50 million vehicles and weekly releases?"

| Change | Why |
|:-------|:----|
| More automated gates and fewer manual stages | Release frequency |
| Modular updates of individual functions without a full bundle | Less traffic and risk |
| Regional repositories and CDNs | Scale and regulatory differences |
| More simulation and hardware rigs before the rollout | Catching problems before the fleet |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Comparing cohorts via telemetry | [Tier 2 · 4J · 01](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md) | Rollout gates |
| Canaries, version compatibility | [Tier 2 · 4G · 06](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md) | Stages and rollback |
| Keys in an HSM, signatures | [Tier 2 · 4I · 02](../../I.%20Security%20and%20Privacy/02_Design%20a%20Secrets%20Management%20System%20%28Vault-like%29/README.md) | Signing images |
| CDNs and large files | [Tier 2 · 4G · 03](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/03_Design%20a%20CDN%20with%20Edge%20Compute/README.md) | Distribution |
| Orchestrating processes | [Tier 2 · 4F · 04](../../F.%20Data%20Processing%20and%20Distributed%20Compute/04_Design%20a%20Workflow%20Orchestration%20System%20%28Airflow%20or%20Temporal%29/README.md) | Campaigns |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **OTA** | Over-the-air updates |
| **An ECU** | A control unit in the vehicle |
| **TUF / Uptane** | Secure update frameworks with key roles |
| **The image and director repositories** | What exists, and what a specific vehicle should install |
| **Rollback, freeze, mix-and-match attacks** | Threats to updates |
| **An anti-rollback counter** | The minimum allowed version, in secure storage |
| **Secure boot** | A chain of signature checks at boot |
| **A delta update** | The difference between versions |
| **A/B partitions** | Installing to the inactive partition and switching atomically |
| **A boot attempt counter** | Automatically falling back to the old partition |
| **A consistent bundle** | Every ECU's versions as a unit of release |
| **The fleet's digital twin** | Tracking each vehicle's installed versions |
| **UNECE R156** | Software update management requirements |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How does vehicle OTA differ from smartphone updates?</b></summary>

The principles are similar (A/B partitions, signatures, staging), but a vehicle has dozens of interdependent ECUs, safety functions, regulatory requirements, installation only in a safe state, and the cost of failure is a vehicle that has to be towed.
</details>

<details>
<summary><b>How do you test updates before the rollout?</b></summary>

Unit and integration tests, rigs with real ECUs (HIL — hardware in the loop), simulation, an internal fleet of employees' vehicles, then small stages with gates. For safety functions — additional verification and approvals.
</details>

<details>
<summary><b>How do you update vehicles sold in different countries with different rules?</b></summary>

Targeting by region in campaigns: functions that require approval are rolled out only where it's been obtained; bundles may differ by region; the digital twin stores the region and the approved versions.
</details>

<details>
<summary><b>Could you use P2P distribution between vehicles?</b></summary>

In theory it saves traffic, but adds risks (security, privacy, energy consumption) and complexity; with a CDN and Wi-Fi it's usually unnecessary. Integrity would still be guaranteed by signatures and hashes.
</details>

<details>
<summary><b>How do you implement paid features enabled by subscription?</b></summary>

The feature's code is already in the image, and enabling it is a signed configuration (a license) for a specific VIN, verified on the vehicle. It's not a new update, but a configuration change via the same trusted channel.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| One signing key on a server | Breaching the server = control of the fleet | Roles, an offline root, Uptane |
| Only verifying the signature | Rollback and freezes | An anti-rollback counter, timestamp metadata |
| Full images for everyone | Petabytes of traffic | Deltas |
| Writing over the only partition | A "brick" on failure | A/B partitions |
| No automatic fallback | The vehicle doesn't boot | A boot attempt counter |
| Updating ECUs independently | Incompatible versions | Consistent bundles, all or nothing |
| Installing while driving | Danger | Strict preconditions |
| Straight to the whole fleet | A mass problem | Stages and gates |
| No way to roll back after a vulnerability fix | You need a rollback — and can't | Roll forward, a counter only for vulnerabilities |
| No per-vehicle version tracking | Can't trace or recall | A digital twin |
| Forgetting long-offline vehicles | They can't update | Upgrade paths, a chain of keys |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Supply chain security per Uptane: root (offline, a threshold of people), targets, snapshot and timestamp roles; an image repository (offline signatures — what exists) and a director repository (online — what this VIN should install), and the vehicle installs only if both agree; anti-rollback via a counter in secure storage (bumped only for vulnerability fixes), anti-freeze via a short-lived timestamp, secure boot. Distribution: deltas relative to the exact installed version (3 GB → 300 MB, 15 PB → 1.5 PB per release, ~6.6 Gbps on average over 3 weeks) with a check of the result's hash and a full image as a fallback, resumable downloads in parts, in the background and over Wi-Fi, a CDN. Installation: A/B partitions — writing to the inactive one, an atomic switch, a boot attempt counter and automatic fallback, marking "good" after checks; ECUs without A/B — a recovery bootloader and installing only while parked. Many ECUs — consistent bundles per the compatibility matrix, ordered by dependencies, all or nothing, preconditions (P, charge, consent). The rollout: employees → 0.1% → 1% → 10% → 50% → 100% with diverse configurations and telemetry gates (installation success, reboots, error codes of the cohort versus a control), auto-pause, per-country approvals. A digital twin of every VIN's versions, upgrade paths for the long tail, traceability per UNECE R156.

### Self-check

- [ ] I can list the threats to updates, including rollback and freezes
- [ ] I can explain TUF's roles and Uptane's two repositories
- [ ] I can resolve the contradiction between rollback and anti-rollback
- [ ] I can compute the benefit of deltas and the distribution load
- [ ] I can describe installation on A/B partitions with automatic fallback
- [ ] I can update an ECU without A/B safely
- [ ] I can coordinate updating several ECUs
- [ ] I can design rollout stages and gates
- [ ] I can describe the digital twin and handling the long tail
- [ ] I can explain the differences from updating servers

### Further reading

- The Uptane Standard for Design and Implementation (uptane.org)
- Samuel et al., *Survivable Key Compromise in Software Update Systems* (TUF, CCS 2010)
- UNECE R156 — Software Update and Software Update Management System
- Android A/B (seamless) system updates documentation; Mender and SWUpdate — open-source OTA systems
- The [Tier 2 · 4G · 06 Deployment](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md) walkthrough
