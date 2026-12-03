**English** | [Русский](README.ru.md)

# Tier 2 · 4J · 08. Managing a Satellite Constellation (Like Starlink)

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5–6 h
> **Key aspects:** why low Earth orbit, coverage geometry and how many satellites are visible, cells and beam scheduling, switching satellites every few minutes (handoff), a global scheduler working in epochs, routing over laser inter-satellite links in a graph that changes constantly but predictably, ground gateways, PoPs and a stable IP, per-cell capacity and subscriber admission, collision avoidance and manoeuvres, operating and updating the software of thousands of satellites, failures, space weather, security
> **Builds on:** [Tier 1 · 11 Uber](../../../02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.md#8-deep-dive-2-geospatial-indexes), [Tier 2 · 4G · 02 Global LB](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/02_Design%20a%20Global%20Load%20Balancing%20System/README.md#11-deep-dive-5-routing-by-latency-and-capacity), [Tier 2 · 4J · 01 Telemetry](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md), [Tier 2 · 4J · 05 Safety-critical](../05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md#8-deep-dive-2-the-fault-model-and-detecting-faults), [Tier 2 · 4J · 07 Edge Model Updates](../07_Design%20a%20Model%20Update%20and%20Versioning%20System%20for%20Edge%20Devices/README.md#11-deep-dive-5-canary-on-a-share-of-the-fleet-and-gates)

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
> Starlink's internals are only partly public. The numbers below are orders of magnitude for an interview (some from SpaceX's public statements and regulatory filings, some assumptions), and the architecture is a reasonable design built on general principles, not a description of the real system.

---

## 📑 Contents

0. [What This Problem Teaches](#0-what-this-problem-teaches)
1. [Problem Statement](#1-problem-statement)
2. [Clarifying Questions and Requirements](#2-clarifying-questions-and-requirements)
3. [Capacity Estimates](#3-capacity-estimates)
4. [Interfaces](#4-interfaces)
5. [Data and State](#5-data-and-state)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: Orbits and Coverage Geometry](#7-deep-dive-1-orbits-and-coverage-geometry)
8. [Deep Dive 2: Beam Scheduling and Satellite Handoff](#8-deep-dive-2-beam-scheduling-and-satellite-handoff)
9. [Deep Dive 3: Routing over Laser Links](#9-deep-dive-3-routing-over-laser-links)
10. [Deep Dive 4: The Ground Segment, Gateways and a Stable IP](#10-deep-dive-4-the-ground-segment-gateways-and-a-stable-ip)
11. [Deep Dive 5: Capacity, Demand and Subscriber Admission](#11-deep-dive-5-capacity-demand-and-subscriber-admission)
12. [Deep Dive 6: Collisions and Orbit Management](#12-deep-dive-6-collisions-and-orbit-management)
13. [Deep Dive 7: Operating and Updating Thousands of Satellites](#13-deep-dive-7-operating-and-updating-thousands-of-satellites)
14. [Deep Dive 8: Failures, Space Weather and Security](#14-deep-dive-8-failures-space-weather-and-security)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

An ordinary network stands still: routers are bolted into racks, cables are laid, and the topology changes rarely and only when a human decides. In a low-orbit satellite constellation **everything moves at ~7.6 km/s**: each satellite is visible to a subscriber for a few minutes, inter-satellite links appear and disappear, and every satellite's footprint slides continuously across the Earth.

Yet the motion is **predictable**: orbits are known hours and days ahead. This is what sets the problem apart. A network that changes continuously but predictably can be **planned in advance**: who serves whom, which links will exist, which paths traffic will take. The only surprises left are failures, weather and manoeuvres.

The problem combines several worlds:
- **networking:** routing in a changing graph, ground points of presence, IP addresses;
- **resource scheduling:** beams, frequencies, per-cell capacity ([like geo cells in Uber](../../../02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.md#8-deep-dive-2-geospatial-indexes));
- **fleet management:** thousands of "devices" in space, telemetry, updates ([like the cars in 4J](../07_Design%20a%20Model%20Update%20and%20Versioning%20System%20for%20Edge%20Devices/README.md));
- **flight safety:** collisions, manoeuvres, deorbiting.

| What is being tested | Where it shows up in the problem |
|:---------------------|:---------------------------------|
| Physical reasoning | Orbits, latency, coverage |
| Planning in a predictably changing system | Scheduler epochs, link schedules |
| Routing | A graph that changes over time |
| Capacity management | Cells, subscriber admission, congestion |
| Distributed control | Ground centre vs satellite autonomy |
| Reliability | Failures of satellites, links, gateways, weather |
| Security | Signed commands, jamming, collisions |

> [!TIP]
> A good opening: "The defining property of the system is that the topology **changes continuously but predictably**. So I will split control into **planning** (the ground centre uses ephemerides to compute who serves whom and how traffic flows over the next few minutes) and **reaction** (satellites and terminals route around failures on their own, using precomputed backup options)."

---

## 1. Problem Statement

> 🎤 "Design a system for managing a satellite constellation that provides broadband internet: thousands of satellites in low orbit, millions of user terminals, ground gateways. How does a subscriber connect, how do satellites hand the subscriber to each other, how does traffic reach the internet, how do you manage capacity and the satellites themselves?"

**Scenarios:**

```
A terminal in a village powers on → searches for a satellite → registers → gets an IP → traffic goes via the satellite to a gateway → to the internet
The satellite sets below the horizon in 2 minutes → the scheduler has already assigned the next one → handoff without breaking TCP
A subscriber in the ocean (no gateway nearby) → traffic goes over laser links between satellites to a gateway on the coast
London → New York over laser links → lower latency than fibre
All slots in a cell are taken → new subscribers go on a waitlist
A downpour over a gateway → the signal weakens → traffic moves to a neighbouring gateway
A predicted conjunction with debris: collision probability above threshold → the satellite manoeuvres → routing plans are recomputed
New satellite software → rolled out to one satellite, then an orbital plane, then the whole constellation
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
| How many satellites and where? | ~6k at ~550 km, several "shells" with different inclinations | Dozens of satellites visible at once, period ~95 min |
| Subscribers? | ~5M terminals, mostly homes, plus ships and aircraft | Scheduling for millions of terminals |
| Terminal? | A flat phased-array antenna that steers its beam electronically | Fast switching with no mechanics |
| Inter-satellite links? | Lasers, ~4 links per satellite, ~100 Gbit/s | Routing in space |
| Ground gateways? | ~150 gateways, ~30 PoPs with internet egress | Traffic mostly comes down at the nearest gateway |
| Latency? | Target < 50 ms to the PoP, median ~25–35 ms | Low orbit, short paths |
| Regulators? | Per-country spectrum licences, protecting geostationary satellites from interference | Constraints on beams and power |
| Who operates the satellites? | A ground control centre + on-board autonomy | Splitting decisions |

### Functional requirements

1. Terminal onboarding: search, authentication, assignment of a satellite and a beam.
2. Continuous service with handoff between satellites without breaking connections.
3. Delivering traffic to the internet via gateways and/or inter-satellite links.
4. Capacity management: cells, admission of new subscribers, plans with priorities.
5. Constellation operations: telemetry, commands, software updates, manoeuvres.
6. Collision avoidance and deorbiting at end of life.
7. Compliance with regulatory constraints (countries, frequencies, interference).

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Latency | Median ~30 ms to the PoP | Competing with terrestrial internet |
| Link availability | > 99% of the time, accounting for weather and obstructions | The primary connection for many |
| Handoffs | Invisible to TCP, interruption ≤ tens of ms | Video calls, gaming |
| Scheduling scale | Millions of assignments every epoch | A global scheduler |
| Flight safety | Collision probability below a strict threshold | Responsibility for the orbit |
| Control security | No unsigned command is ever executed | You cannot "reinstall a satellite by hand" |

---

## 3. Capacity Estimates

⏱️ 5 min

```
Orbit:             altitude 550 km, radius 6,921 km
                   speed ≈ 7.6 km/s, period ≈ 95.5 min

Coverage at a minimum elevation angle of 25°:
                   footprint radius ≈ 940 km, slant range up to 1,120 km
                   footprint area ≈ 2.8M km² (≈ 0.54% of the Earth's surface)
                   6,000 satellites × 0.54% ≈ 30 satellites above a subscriber on average
                   (more at mid-latitudes: the ~53° inclination concentrates satellites there)

Pass duration:     through the zenith — up to ~4.5 min above the 25° horizon, usually less
                   → a different satellite is needed every 1–4 minutes

Latency:           terminal → satellite → gateway: 4 × 550 km / c ≈ 7 ms RTT minimum,
                   at the footprint edge ≈ 14 ms + processing, queues, gateway-to-PoP path

London → New York (5,570 km):
  fibre:           light in glass ~200k km/s, cable path ~1.25× → ~35 ms one way
  lasers in vacuum: arc at 550 km altitude + up and down ≈ 7,150 km / 300k km/s ≈ 24 ms
  → over long distances space is faster than fibre

Scheduler:         15 s epoch → 5,760 epochs per day
                   5M terminals → each epoch every assignment must be confirmed or changed
                   (~330k assignments per second if everything were recomputed)

Capacity (assumptions): ~20 Gbit/s downlink per satellite → 6,000 × 20 = 120 Tbit/s in total,
                   but ~70% of the surface is ocean and sparsely populated land:
                   capacity is constrained over densely populated cells, not over the ocean

Demand:            5M × ~3 Mbit/s at peak hour ≈ 15 Tbit/s — unevenly spread across cells

Telemetry:         6,000 satellites × ~10 KB/s ≈ 60 MB/s ≈ 5 TB per day
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| A satellite is visible for minutes | Handoffs are the constant norm, not an exception |
| Orbits are predictable | Assignment and route schedules are computed ahead of time |
| ~30 satellites are visible | There is a choice: capacity, interference, balancing |
| Space beats fibre over thousands of km | Laser links are not just for oceans but for low latency too |
| Capacity is constrained in dense cells | Admission per cell, not "sell to everyone" |
| 15 s epoch × millions of terminals | The scheduler is split by region and recomputes only changes |

---

## 4. Interfaces

⏱️ 2 min

| Interface | Contents | Properties |
|:----------|:---------|:-----------|
| Terminal ↔ satellite (radio) | Data + control: assignment, handoff schedule | Encryption, terminal authentication |
| Satellite ↔ satellite (laser) | User traffic, service messages | ~100 Gbit/s, links appear and disappear on schedule |
| Satellite ↔ gateway (radio) | Traffic between space and the ground | Subject to rain fade |
| Gateway ↔ PoP (fibre) | Traffic to the internet | Terrestrial backbone |
| Control centre → satellites | Schedules, routes, commands, software updates | Signed, with an expiry |
| Satellites → centre | Telemetry, link state, failures | [Telemetry pipeline](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md) |
| Billing/portal → admission system | Terminal activation, plan, service address | Bound to a cell |

```
Schedule for satellite S (for the next N minutes):
  [t0, t0+15 s): beam 1 → cell A, frequency f3, terminals {...}, gateway G7
                 laser 1 → S+1 (same plane), laser 3 → S' (adjacent plane)
                 forwarding table v9812, backup paths for link failures
  [t0+15 s, t0+30 s): ...
```

---

## 5. Data and State

⏱️ 3 min

| Data | Where | Why |
|:-----|:------|:----|
| Ephemerides (precise orbits) | Centre + on board | The basis for every computation |
| Cell map (hexagonal grid) | Centre | The unit of capacity planning |
| Subscribers: address, cell, plan | Centre (DB) | Admission, priorities |
| Terminal state (online, satellite, signal quality) | Centre, distributed by region | Scheduling |
| Beam and route schedules | Centre → satellites in advance | Execution on board |
| Satellite and link state | Telemetry | Failures, replanning |
| Catalogue of orbiting objects and conjunction forecasts | Centre | Collision avoidance |
| Regulatory constraints (countries, frequencies, exclusion zones) | Centre | Every assignment is checked |
| Software and config versions on satellites | Centre | Rollout and rollback |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    UT["📡 Terminal"] -->|"radio"| SAT1["🛰️ Satellite A"]
    SAT1 -->|"laser"| SAT2["🛰️ Satellite B"]
    SAT2 -->|"radio"| GW["📶 Gateway"]
    SAT1 -.->|"radio<br/>(if a gateway is near)"| GW
    GW --> POP["🌐 PoP<br/>internet egress,<br/>IP anchor"]
    POP --> NET["Internet"]
    subgraph CTRL["🏢 Control centre"]
        EPH["Ephemerides and<br/>conjunction forecasts"]
        SCH["Global scheduler<br/>of beams and assignments"]
        RT["Time-based<br/>route computation"]
        OPS["Commands, software,<br/>telemetry"]
    end
    EPH --> SCH
    EPH --> RT
    SCH -.->|"schedules"| SAT1
    RT -.->|"forwarding tables"| SAT2
    OPS -.->|"signed commands"| SAT1
```

🗣️ "The key decisions:
- **ephemerides** are the shared foundation: from them the scheduler knows which satellites will be above each cell, and route computation knows which laser links will exist;
- the **global scheduler** works in epochs (say, 15 s) and assigns each terminal a satellite, a beam and a frequency in advance, accounting for capacity, interference and regulatory constraints;
- **routes** are computed on the ground as a sequence of graph "snapshots" over time and uploaded to satellites **ahead of time**, with backup paths for failures;
- the **PoP** is the internet egress and the **IP address anchor**: however satellites and gateways change, the subscriber's address stays the same;
- the **control centre** sends signed commands and updates, and satellites can enter safe mode and perform an urgent manoeuvre on their own."

---

## 7. Deep Dive 1: Orbits and Coverage Geometry

> 🎤 "Why low orbit and not geostationary?"

| Property | Geostationary (~36,000 km) | Low (~550 km) |
|:---------|:---------------------------|:--------------|
| RTT latency (physics) | ~480 ms to the gateway and back, ~600 ms+ in practice | ~7–14 ms |
| Satellite relative to Earth | Stationary | Moves at 7.6 km/s, visible for minutes |
| Satellites needed | 3 for almost the whole world | Thousands |
| Capacity per area | One beam covers a huge area | Many satellites, frequency reuse |
| End of life | Moved to a graveyard orbit | Natural decay within years |

🗣️ "Low orbit gives latency like terrestrial internet and large total capacity, but we pay with complexity: thousands of satellites, constant handoffs and routing in a moving graph."

### Shells and planes

Satellites are arranged in **shells**: altitude + inclination. Within a shell there are **planes** (the same orbit shifted in longitude), each with satellites following one another at equal spacing. Example: 72 planes × 22 satellites at 53° inclination.

📘 **Why ~53° inclination rather than polar orbits.** A satellite at 53° inclination spends a lot of time near latitudes ±53° (at the "turning points" of its track), where most people live. Polar orbits cover the poles but spend much of their time over sparsely populated latitudes and bunch up near the poles. So most capacity goes on inclined shells, with separate polar shells added for high latitudes.

### How many satellites a subscriber sees

At a minimum elevation angle of 25° (below that, trees, buildings and the long path through the atmosphere get in the way), one satellite's footprint is ≈ 2.8M km², ~0.54% of the Earth. With 6,000 satellites, on average ~30 are visible above any point, more at mid-latitudes.

> [!IMPORTANT]
> Senior+ signal: capacity is determined not by the number of visible satellites but by **spectrum reuse**. Only a limited number of beams on the same frequencies can be pointed at one cell before they interfere. So in New York capacity is bound by spectrum and geometry, while over the ocean most satellites sit idle.

---

## 8. Deep Dive 2: Beam Scheduling and Satellite Handoff

> 🎤 "A satellite sets below the horizon in two minutes. How does the subscriber not notice the switch?"

### Cells

The Earth is divided into **hexagonal cells** (tens of km across), as in [geospatial indexes](../../../02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.md#8-deep-dive-2-geospatial-indexes). A cell is the unit of scheduling: it has demand (subscribers, their plans and current traffic) and, in every epoch, a set of visible satellites.

### A global scheduler working in epochs

Every 15 s (an epoch) the scheduler solves the assignment problem for a **future** epoch:

```
For epoch [t, t+15 s):
  for each cell: which satellites are above 25° (from ephemerides)
  for each satellite: how many beams and frequencies are free, what capacity
  constraints:
    - beams on the same frequency must not interfere with each other
    - no transmitting towards the geostationary arc above the allowed power
    - regulators: the country allows frequencies f1–f4, service is banned in zones X
    - the satellite must have a path to a gateway (directly or over lasers)
  goal: serve demand by priority, minimize handoffs, balance load
→ a schedule for every satellite and every terminal
```

📘 **Why epochs rather than continuous solving.** The assignment problem is large: millions of terminals, thousands of satellites, tens of thousands of beams, interference constraints. Solving it continuously is impossible, but once every 15 s it is feasible if you split by region and recompute only the changes. The epoch also sets the rhythm: all participants (satellite, terminal, gateway) switch **synchronously at a known moment**.

### How handoff works

```mermaid
sequenceDiagram
    participant SCH as Scheduler
    participant S1 as Satellite A
    participant S2 as Satellite B
    participant UT as Terminal
    SCH->>S1: Epoch N+1 schedule: the terminal moves to B
    SCH->>S2: Epoch N+1 schedule: accept the terminal
    S1->>UT: At time T switch to B, beam 5, frequency f2
    Note over UT: The antenna pre-points a second beam<br/>or re-steers in milliseconds
    UT->>S2: At time T: synchronize
    S2->>UT: Acknowledged, continuing
    Note over S1,S2: Packets in flight via A<br/>are delivered, new ones go via B
```

- The handoff is **planned in advance**, everyone knows the moment T — it is not an emergency reaction.
- The terminal's phased array re-steers the beam electronically in milliseconds.
- **Time synchronization** (via GNSS) is critical: everything happens in the same millisecond.
- The interruption is tens of milliseconds or less. TCP connections do not break, because the IP address is anchored at the PoP (§10), not at the satellite.

> [!WARNING]
> A common interview mistake is designing handoff like a cellular network: the terminal measures signal, sees it getting weak and requests a handoff. Here that is unnecessary: the motion is known in advance, and reactive handoff only adds delay and loss. Measurements are for the **unexpected**: an obstruction (a tree, a building), a satellite failure, interference.

### Obstructions

A terminal has "blind" directions (a tree, a house). The terminal builds an **obstruction map** of the sky and reports it. The scheduler does not assign satellites that will be behind an obstruction during that epoch. If an unexpected obstruction does block a satellite, the terminal switches to the backup assignment from the schedule.

---

## 9. Deep Dive 3: Routing over Laser Links

> 🎤 "A subscriber is on a ship in the middle of the Atlantic. How does their traffic reach the internet?"

### Two modes

| Mode | How | When |
|:-----|:----|:-----|
| **Bent pipe** | Terminal → satellite → gateway, the satellite only relays | A gateway is visible to the same satellite |
| **Over laser links** | Terminal → satellite → lasers through several satellites → the satellite above a gateway → gateway | Oceans, polar regions, no gateway nearby, or for low latency over long distances |

### A graph that changes over time

Each satellite has ~4 laser links:
- **2 within its plane** (forward and back) — neighbours are always the same distance away, so the links are nearly permanent;
- **2 to adjacent planes** — distance and angles change; near the poles and at the "seam" (where planes travel towards each other) these links break and re-form.

📘 **Why this is not ordinary routing with a protocol like OSPF.** Routing protocols react to changes: a link disappears → messages → recomputation → convergence within seconds. Here links change **constantly and on a schedule**, and reactive convergence would mean continuous packet loss. But the future topology is known. So the graph is computed as a **sequence of snapshots**: for each time interval we know which links will exist, and routes are precomputed for each snapshot.

### Computing routes

```
On the ground, for each snapshot [t, t+Δ):
  graph: satellites + laser links (delay = distance / c) + links to gateways
  edge weight: delay + load penalty + link-instability penalty
  for each satellite and each PoP: shortest path + backup paths with no shared edges
  → forwarding tables with an effective time

Uploaded to satellites in advance (minutes ahead), with a version and an expiry
At time t all satellites switch to the new table synchronously
```

Implementation options:
- **forwarding tables on every satellite** (like IP routing);
- **source routing**: the satellite that received a packet from a terminal puts the list of intermediate satellites in the header (like segment routing) — intermediate satellites need no full tables.

### Failures

- **A link or satellite failure the ground does not know about yet:** the neighbouring satellite sees the link drop and **immediately** switches to a precomputed backup path (like MPLS fast reroute). The ground learns from telemetry and recomputes the next snapshots.
- **A congested link:** weights account for forecast load, and a satellite can split traffic across paths.

> [!IMPORTANT]
> Senior+ signal: splitting into **planned** routing (centralized, from ephemerides, with lead time) and **local reaction** (instant, without the ground, via prepared backup paths). Central computation gives optimality; local reaction gives resilience to failures without waiting for contact with the centre.

### Latency as a product

Over long distances lasers in vacuum are faster than fibre: light in vacuum is ~50% faster than in glass, and cables do not run in straight lines. London–New York: ~24 ms versus ~35 ms one way. That is interesting, for example, to financial firms — so routing can offer a **"minimum latency" traffic class** that takes a laser path even when a gateway is nearby.

---

## 10. Deep Dive 4: The Ground Segment, Gateways and a Stable IP

> 🎤 "The subscriber is served by different satellites and gateways. Why doesn't their IP change?"

### Gateways and PoPs

| Component | What it does |
|:----------|:-------------|
| **Gateway** | Antennas that track satellites and exchange traffic with them. Many of them, spread across territory |
| **PoP** (point of presence) | A data centre with internet egress: routers, NAT, peering, CDN caches. Fewer, in large cities |

Gateways are connected to PoPs by a terrestrial backbone. A subscriber's traffic may arrive via different satellites and different gateways, but it **exits to the internet through one PoP** that the subscriber is bound to.

### The IP anchor

📘 **Why the IP is anchored at the PoP.** If the address were assigned by a satellite or gateway, it would change on every handoff, and all TCP connections would break every few minutes. So the address (or the public address behind CGNAT) belongs to the **PoP**: the internet sees the subscriber there, and the path from the PoP to the terminal through gateways and satellites is the network's internal business, like a tunnel. This is similar to the anchor in mobile networks (the PGW/UPF in a cellular core).

Choosing the PoP: the one closest to the subscriber (low latency to the country's internet resources), taking into account regulatory requirements (a country's users' traffic exits within that country).

### Weather

High frequencies (Ku, Ka) are strongly attenuated by rain. A downpour over a gateway can cut link capacity several-fold.

- **Diverse gateways:** each area has several gateways tens of km apart — a downpour rarely covers all of them at once.
- **Adaptive modulation:** when the signal weakens, the link moves to a more robust but slower scheme.
- **Weather in the scheduler:** weather forecasts and link-quality measurements influence gateway choice in upcoming epochs.
- **Routing around via lasers:** traffic goes to a satellite above an unaffected gateway.

> [!TIP]
> A good analogy is [global load balancing](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/02_Design%20a%20Global%20Load%20Balancing%20System/README.md#11-deep-dive-5-routing-by-latency-and-capacity): gateways are like regions, chosen by latency and capacity, and under degradation traffic spills over to neighbours with headroom.

---

## 11. Deep Dive 5: Capacity, Demand and Subscriber Admission

> 🎤 "Everyone in a suburb wants to sign up. Why not sell to all of them?"

🗣️ "Because a cell's capacity is bounded by spectrum and geometry. Admit twice as many subscribers into a cell and everyone's speed halves at peak hour. Unlike a terrestrial network, you cannot quickly 'dig more' — new satellites and spectrum arrive over years."

### A cell capacity model

```
Cell capacity (example) = number of beams that can point at the cell at once × beam capacity
  bounded by: frequency reuse, interference with neighbouring cells,
  visible satellites, their load from neighbouring cells

Cell demand at peak = Σ subscribers × average peak traffic × activity factor

Admission: accept new subscribers while forecast peak demand < capacity × (1 − headroom)
```

### How to manage it

| Mechanism | What it does |
|:----------|:-------------|
| **Per-cell admission** | New connections only when there is headroom. Otherwise a waitlist (publicly visible: some areas are "sold out") |
| **Binding to an address** | A home terminal is served in "its" cell. Otherwise everyone moves into free cells and breaks the plan |
| **Plan priorities** | Under congestion, priority plans (business, "priority data") get their share first, the rest get what remains |
| **Fair sharing** | Within a class, a fair share between subscribers ([fair queueing](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md)) |
| **Mobile subscribers** | Ships and aircraft — separate plans, scheduling along routes |
| **Dynamics** | Capacity grows with each launch — scheduler and admission are recomputed, the waitlist is released |

📘 **Why capacity over the ocean is nearly free.** A satellite circles the Earth and is idle over the ocean. So selling capacity to ships and aircraft uses a resource that would otherwise go unused, while over cities every subscriber competes with neighbours.

> [!WARNING]
> The trap is to count capacity "across the network" (120 Tbit/s for 5M subscribers = 24 Mbit/s each). Most of that capacity is over the ocean. The constraint is in **a specific busy cell at peak hour**.

---

## 12. Deep Dive 6: Collisions and Orbit Management

> 🎤 "Thousands of satellites and tens of thousands of pieces of debris. How do you avoid collisions?"

### Conjunction forecasting

1. Own ephemerides are precise (on-board GNSS), including **planned manoeuvres**.
2. The catalogue of other objects comes from space surveillance services (in the US, the 18th/19th Space Defense Squadron) and commercial providers, with worse accuracy.
3. Several days ahead, all close approaches below a threshold are computed: **time, minimum distance, collision probability** (accounting for the uncertainty of both orbits).
4. If the probability is above the threshold, a manoeuvre is needed. SpaceX has publicly stated a threshold of 1 in 100,000, stricter than the common 1 in 10,000.

### The manoeuvre

- The satellites have low-thrust ion engines: a manoeuvre changes the orbit over hours, not instantly, so the decision must be made early.
- Options: the centre chooses the manoeuvre (optimizing across all conjunctions and the constellation at once), or **the satellite itself** does so from conjunction data (autonomously, if there is no time to wait for a contact window).
- After a manoeuvre the ephemerides are **published immediately**: other operators need to know the new orbit, or their forecasts will be wrong.

### The link to the rest of the system

```mermaid
flowchart LR
    CON["Conjunction forecast<br/>above threshold"] --> MAN["Manoeuvre plan"]
    MAN --> EPH["New ephemerides"]
    EPH --> SCH["Beam scheduler:<br/>recompute future epochs"]
    EPH --> RT["Routes:<br/>recompute snapshots"]
    EPH --> SHARE["Publish to<br/>other operators"]
    MAN --> CHK["Check: the manoeuvre does not<br/>create new conjunctions"]
```

🗣️ "A manoeuvre is not just a ballistics problem. It changes when the satellite will be above which cells and which laser links will be possible. So ephemerides are **the single source of truth** from which both beam schedules and routes are recomputed."

### Lifecycle

| Stage | What happens |
|:------|:-------------|
| Launch | The rocket delivers a batch to a low orbit (~300 km or lower), satellites are checked out |
| Orbit raising | Satellites climb to operational altitude over weeks, each into its own plane |
| Operations | Station-keeping (compensating for atmospheric drag), avoidance manoeuvres |
| End of life | Active deorbit: lowering until reentry and burn-up |
| Failure | At 550 km a dead satellite decays on its own within a few years thanks to atmospheric drag |

> [!IMPORTANT]
> Choosing a low altitude is also a safety decision: if a satellite fails, it does not remain debris for centuries. A failed satellite above 1,000 km could stay up for hundreds of years.

---

## 13. Deep Dive 7: Operating and Updating Thousands of Satellites

> 🎤 "6,000 satellites. How do you operate them and update their software?"

### Telemetry and state

- Every satellite sends telemetry: power, temperatures, attitude, propulsion, the state of lasers and radio chains, software errors (~10 KB/s, ~5 TB per day for the constellation).
- Telemetry flows over the same network (lasers + gateways), so it is nearly continuous, not only during passes over a station.
- Processing works like the [telemetry pipeline](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md): priorities, fleet-wide anomaly detection ("laser temperature is rising on satellites from batch 47").

### Automation instead of operators

With thousands of satellites, operators cannot fly each one. The principle is **management by exception**:
- routine (station-keeping, manoeuvres, scheduling) is automatic;
- operators see the constellation as a fleet: aggregated states, anomalies, trends;
- a human steps in for non-standard failures and high-stakes decisions.

### On-board autonomy

| What the satellite decides itself | Why |
|:----------------------------------|:----|
| Safe mode on a serious error (pointing at the Sun, minimum loads) | Cannot wait for contact |
| Switching to a backup path when a link fails | Milliseconds |
| Rejecting a command with a bad signature or past its expiry | Security |
| Executing schedules by on-board time | Synchrony |
| An urgent manoeuvre from conjunction data | If the centre cannot act in time |

### Software updates

The same approach as for [models on cars](../07_Design%20a%20Model%20Update%20and%20Versioning%20System%20for%20Edge%20Devices/README.md#11-deep-dive-5-canary-on-a-share-of-the-fleet-and-gates) and [OTA](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md#11-deep-dive-5-a-staged-rollout-and-gates), but with the particulars of space:

1. **A digital twin and ground test benches:** software is validated on copies of the on-board computer.
2. **Two image copies** on board: the bootloader falls back to the old one if the new one fails to boot or is not confirmed.
3. **Rollout stages:** one satellite → several in different planes → one plane → a shell → the whole constellation.
4. **Gates:** reboots, errors, quality of service for subscribers on those satellites, power consumption.
5. **Not all at once:** if the satellites serving one cell update simultaneously and reboot together, the cell loses service. The scheduler accounts for maintenance windows.

> [!WARNING]
> A software bug replicated across 6,000 satellites is a **common-mode failure** ([like Ariane 5](../05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md#8-deep-dive-2-the-fault-model-and-detecting-faults)). The defence is staging, automatic on-board rollback and a simple bootloader that is not updated together with the main software.

---

## 14. Deep Dive 8: Failures, Space Weather and Security

### Failures

| Failure | What happens | Reaction |
|:--------|:-------------|:---------|
| Satellite | Cells lose one of their visible satellites | Backup assignment within the epoch, the scheduler excludes the satellite |
| Laser link | A graph edge disappears | Local backup path, snapshots recomputed |
| Gateway (failure or rain) | Satellites lose their downlink | Neighbouring gateways, routing around via lasers |
| PoP | Subscribers lose internet egress | The IP anchor moves to a neighbouring PoP (connections are re-established) |
| Scheduling centre | No new schedules | Satellites and terminals run on schedules uploaded N minutes ahead, then a simplified local mode |
| Bad schedule (bug) | Mass loss of connectivity | Schedules validated before sending, scheduler changes rolled out in stages |

🗣️ "The key resilience technique is **schedule headroom**: if the centre goes silent, the network keeps working 'from memory' for a while. That buys time to fail over to the backup control centre."

### Space weather

A geomagnetic storm heats the upper atmosphere, it "swells", and drag at low altitudes rises sharply. A public example: in February 2022 a storm caused the loss of up to 40 of 49 freshly launched Starlink satellites — they were in a very low post-launch orbit and could not climb out.

| Measure | Why |
|:--------|:----|
| Taking space weather forecasts into account for launches | Do not deploy a batch right before a storm |
| Minimum-drag mode (edge-on attitude) | Less drag |
| Higher orbit uncertainty during a storm | More cautious conjunction forecasts |
| Protecting electronics from particles | Memory upsets — ECC, checks, restarts |

### Security

| Threat | Defence |
|:-------|:--------|
| Spoofed command to a satellite | Signature, command number and expiry ([like vehicle commands](../03_Design%20a%20Fleet%20Management%20System/README.md)), encrypted control channel |
| Tampered software | Signed images, verification in the bootloader |
| Interception of subscriber traffic | Encryption between the terminal and the network |
| A rogue or stolen terminal | Terminal authentication by a key in a secure element, binding to an account |
| Jamming | Narrow steerable beams, frequency agility, software updates that improve resilience |
| Serving where there is no licence | Geofences in the scheduler: no beams are pointed into cells without permission |
| Compromise of the control centre | Separation of roles, two-person approval for dangerous commands, audit |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we defend |
|:---------|:-------------|:--------------|
| Reactive handoff on signal strength | Delay and loss on every switch | Planned handoff from ephemerides |
| Clock drift | Terminal and satellite switch at different moments | GNSS synchronization, tolerances |
| Reactive routing (OSPF-like) | Constant non-convergence | Graph snapshots, tables uploaded ahead of time |
| Link failure before recomputation | Packet loss | Local backup paths |
| IP on the satellite or gateway | TCP breaks every few minutes | IP anchor at the PoP |
| Downpour over a gateway | Loss of capacity | Diverse gateways, adaptive modulation, routing around via lasers |
| Selling beyond cell capacity | Everyone's speed drops | Per-cell admission, waitlist |
| Terminals moving into free cells | The capacity plan breaks | Binding to an address |
| A manoeuvre without replanning | The satellite is not where expected | Ephemerides as the single source of truth |
| Scheduling centre unavailable | No schedules | Schedule headroom, backup centre |
| A software bug on every satellite | Common-mode failure | Staged rollout, two image copies |
| Geomagnetic storm | Loss of satellites in low orbits | Forecasts, minimum-drag mode |
| Spoofed command | Loss of a satellite | Signatures, expiries, audit |

---

## 16. What Changes at 10x Scale

> 🎤 "60k satellites and 50M terminals, including direct-to-cell connectivity with ordinary phones?"

| Change | Why |
|:-------|:----|
| A hierarchical scheduler: a global skeleton + regional solvers | The assignment problem is 10× larger |
| More decisions on board (local beam scheduling within allocated quotas) | Less dependence on the ground |
| More traffic over lasers, fewer gateways per unit of capacity | Gateways are the bottleneck on land |
| Phone connectivity: large antennas on satellites, integration with mobile operators | A different kind of terminal |
| Coordination with other constellations | Conjunctions and interference between operators |
| Even stricter collision automation | The number of conjunctions grows quadratically with density |

---

## 17. Key Concepts and New Terms

### What is applied

| Concept | Where it is covered | How it is applied here |
|:--------|:--------------------|:-----------------------|
| Geo cells | [Tier 1 · 11 Uber](../../../02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.md) | The unit of capacity planning |
| Balancing by latency and capacity | [Tier 2 · 4G · 02](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/02_Design%20a%20Global%20Load%20Balancing%20System/README.md) | Choosing gateway and PoP |
| Fair sharing | [Tier 2 · 4G · 08](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md) | Subscriber shares under congestion |
| Fleet telemetry | [Tier 2 · 4J · 01](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md) | Satellite state |
| Signed updates, A/B | [Tier 2 · 4J · 02](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md) | Satellite software |
| Signed commands | [Tier 2 · 4J · 03](../03_Design%20a%20Fleet%20Management%20System/README.md) | Commands to satellites |
| Fault model, common-mode failure | [Tier 2 · 4J · 05](../05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md) | Autonomy, safe mode |
| Staged rollout with gates | [Tier 2 · 4J · 07](../07_Design%20a%20Model%20Update%20and%20Versioning%20System%20for%20Edge%20Devices/README.md) | Constellation updates |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Low Earth orbit (LEO)** | Hundreds of km up, low latency, a satellite is visible for minutes |
| **Ephemerides** | A precise description of an orbit that allows predicting position |
| **Shell, plane** | Groups of satellites with the same orbital parameters |
| **Elevation angle** | How high a satellite is above the horizon for the subscriber |
| **Phased array antenna** | Electronic beam steering with no mechanics |
| **Scheduler epoch** | The interval for which assignments are computed in advance |
| **Bent pipe** | The satellite only relays between terminal and gateway |
| **Inter-satellite laser link (ISL)** | A link between satellites through vacuum |
| **Time-varying graph** | A topology given as a sequence of snapshots |
| **Gateway, PoP** | A ground antenna and an internet egress point |
| **IP anchor** | The point where a subscriber's address is pinned through every handoff |
| **Rain fade** | Rain attenuating high-frequency signals |
| **Collision probability** | A risk estimate for a conjunction that accounts for orbit uncertainty |
| **Safe mode** | A minimal satellite configuration after a serious error |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do you provide direct satellite connectivity to ordinary phones?</b></summary>

A phone has no phased array and no powerful transmitter, so the satellite needs a very large antenna and a sensitive receiver. Spectrum comes from partner mobile operators, and to the phone the satellite looks like a base station. Capacity per cell is small, so you start with messaging, then voice and data. Handoff and anchoring go through the operator's core network.
</details>

<details>
<summary><b>How does the scheduler avoid interfering with geostationary satellites?</b></summary>

Regulators limit the total power a low-orbit constellation may direct towards the geostationary arc. The scheduler does not assign beams pointing close to that arc (especially near the equator), picking other visible satellites instead. It is one of the constraints of the assignment problem.
</details>

<details>
<summary><b>How is operating a constellation similar to operating a data centre?</b></summary>

Thousands of identical nodes, failures are the norm, management by exception, staged updates, automatic recovery, fleet-wide observability. The differences: nodes move along known trajectories, they cannot be replaced by hand, and a mistake can create space debris.
</details>

<details>
<summary><b>How do you handle subscribers on aircraft?</b></summary>

The terminal moves at up to ~900 km/h, which is small next to a satellite's speed. The scheduler accounts for the route and the terminal's position, transitions between cells and countries (licences), and altitude: an aircraft has fewer obstructions. The terminal serves hundreds of passengers — a separate priority and capacity.
</details>

<details>
<summary><b>What if two constellations from different companies approach each other?</b></summary>

Operators exchange ephemerides and manoeuvre plans and agree on rules for who gives way. Without coordination both might manoeuvre "into" each other. So publishing ephemerides after manoeuvres and having channels between operators are part of the design.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it is bad | ✅ How to do it right |
|:----------|:--------------|:---------------------|
| Handoff like a cellular network, by signal | Delay and loss | Planned, from ephemerides |
| Routing with a reactive protocol | Constant non-convergence | Graph snapshots in advance |
| Only central routing | A link failure waits for the ground | Local backup paths |
| The satellite assigns the IP | Connections break | IP anchor at the PoP |
| Capacity "on average across the network" | Congestion in cities | Per-cell capacity at peak |
| Selling without admission | Everyone's speed drops | Waitlist, binding to an address |
| One gateway per area | Rain knocks out the area | Diverse gateways |
| Manoeuvres separate from the network | Schedules do not match reality | Shared ephemerides for all computations |
| Updating every satellite at once | Common-mode failure | Stages, two copies, on-board rollback |
| The ground decides everything | No reaction without contact | On-board autonomy |
| A high orbit "just in case" | Dead satellites become permanent debris | Low orbit, active deorbit |

---

## 20. Cheat Sheet and Self-Check

### The 30-second answer

> Low orbit (~550 km, 7.6 km/s, period ~95 min) gives ~7–14 ms RTT to a gateway, but a satellite is visible for 1–4 min, and ~30 of 6,000 satellites are above any point. The key is that the topology changes continuously but **predictably** from ephemerides, so everything is planned ahead. The Earth is divided into cells, and a global scheduler working in 15 s epochs assigns each terminal a satellite, a beam and a frequency, accounting for capacity, interference, protection of the geostationary arc and licences. Handoff is planned, synchronized via GNSS, and the phased array re-steers in milliseconds. Routing over lasers (~4 links, ~100 Gbit/s): the graph is a sequence of snapshots, tables are computed on the ground and uploaded in advance, failures are handled with local backup paths. London–New York ~24 ms versus ~35 over fibre. An IP anchor at the PoP keeps connections alive. Gateways are diverse against rain, with adaptive modulation and routing around via lasers. Capacity is counted per cell at peak hour, with admission and a waitlist, binding to an address, plan priorities, and ocean capacity is nearly free. Collisions: forecasts from ephemerides and the catalogue, a probability threshold of ~1 in 100,000, ion-engine manoeuvres, new ephemerides recompute beams and routes and are published. Management by exception, on-board autonomy (safe mode, backup paths, signature checks), software in stages with two copies. Schedule headroom in case the centre fails, and space weather taken into account.

### Self-check

- [ ] I can explain the choice of low orbit and its cost
- [ ] I can calculate coverage, pass duration and latency
- [ ] I can design an epoch-based beam scheduler and its constraints
- [ ] I can explain planned handoff and the role of time synchronization
- [ ] I can design routing in a time-varying graph
- [ ] I can explain why the IP is anchored at the PoP
- [ ] I can describe defences against rain fade
- [ ] I can compute cell capacity and admission rules
- [ ] I can describe collision avoidance and how it ties into the network
- [ ] I can design operations and updates for thousands of satellites
- [ ] I can list the failures and the defences against them

### Further reading

- Mark Handley, *Delay is Not an Option: Low Latency Routing in Space* (HotNets 2018)
- Bhattacherjee, Singla, *Network Topology Design at 27,000 km/hour* (CoNEXT 2019)
- Kassing et al., *Exploring the "Internet from Space" with Hypatia* (IMC 2020)
- SpaceX's public FCC filings and semi-annual reports on avoidance manoeuvres
- NASA and ESA material on space debris and estimating collision probability
- The walkthroughs [Tier 2 · 4J · 01](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md) and [Tier 2 · 4J · 07](../07_Design%20a%20Model%20Update%20and%20Versioning%20System%20for%20Edge%20Devices/README.md)
