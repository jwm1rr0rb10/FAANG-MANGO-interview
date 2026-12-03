**English** | [Русский](README.ru.md)

# Tier 2 · 4G · 02. Global Load Balancing

> **Level:** Hard · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** the levels of balancing from DNS down to the service, GeoDNS and EDNS Client Subnet, DNS caching and failover delay, Anycast and BGP, TLS termination at the edge and the backbone, health checks from many vantage points and hysteresis, routing by latency (RUM) and capacity (spillover), N+1 planning, region failure and draining, the stampede on failover, regional L4 balancing (ECMP and consistent hashing), long-lived connections, change safety
> **Builds on:** [01-scaling-basics](../../../01_Fundamentals/01_Scaling%20basics/README.md#11-global-load-balancing-dns-and-anycast), [03-cdn](../../../01_Fundamentals/03_CDN/README.md#3-how-users-reach-the-nearest-node), [Tier 2 · 4B · 05 Active-active](../../B.%20Consumer-Scale%20Social%20and%20Media/05_Design%20a%20Multi-Region%20Active-Active%20News%20Feed/README.md#12-deep-dive-7-region-failure-and-traffic-shifting), [Tier 2 · 4G · 01 API Gateway](../01_Design%20an%20API%20Gateway/README.md), [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md)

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
4. [Configuration](#4-configuration)
5. [Data Model](#5-data-model)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: Balancing via DNS](#7-deep-dive-1-balancing-via-dns)
8. [Deep Dive 2: Anycast](#8-deep-dive-2-anycast)
9. [Deep Dive 3: The Network Edge and the Backbone](#9-deep-dive-3-the-network-edge-and-the-backbone)
10. [Deep Dive 4: Health Checks](#10-deep-dive-4-health-checks)
11. [Deep Dive 5: Routing by Latency and Capacity](#11-deep-dive-5-routing-by-latency-and-capacity)
12. [Deep Dive 6: Region Failure and Draining](#12-deep-dive-6-region-failure-and-draining)
13. [Deep Dive 7: Regional L4 Balancing](#13-deep-dive-7-regional-l4-balancing)
14. [Deep Dive 8: Long-Lived Connections, Change Safety and Observability](#14-deep-dive-8-long-lived-connections-change-safety-and-observability)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

A user in Warsaw opens the app. Where does their request go: Frankfurt, Dublin or Virginia? What if Frankfurt is overloaded right now, or completely unavailable? Global load balancing solves three problems at once: **minimal latency** (the nearest region), **sufficient capacity** (don't overload the nearest one) and **resilience** (quickly move traffic out of a broken region).

The basics — DNS and Anycast — are covered in [01-scaling-basics](../../../01_Fundamentals/01_Scaling%20basics/README.md#11-global-load-balancing-dns-and-anycast). Here we build a complete system: the levels of balancing, measuring latency, spilling over by capacity, health checks and failover within a minute.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Networking fundamentals | DNS, BGP, TCP and TLS handshakes |
| A multi-level architecture | DNS / Anycast → the edge → the region → the service |
| Measurements | Real users' latency, health |
| Capacity management | Spillover, N+1 |
| Fault tolerance | Detection, failover, the stampede |
| Change safety | Global configuration means global risk |

> [!TIP]
> A strong opening: "Balancing is multi-level: **DNS or Anycast** brings the user to the nearest point of presence, **the edge** terminates TLS and picks a region by latency and capacity, **a regional L4** spreads connections across proxies, and **L7** across service instances. Each level solves its own problem with a different reaction speed."

---

## 1. Problem Statement

> 🎤 "Design global load balancing for a service with 500 million users: 5 regions with compute and data, and about 100 points of presence (PoPs) at the network edge. A user should land in the region with the lowest latency and spare capacity; when a region fails, traffic moves within a minute; a region can be drained smoothly for maintenance."

**Situations:**

```
A user from Warsaw → a PoP in Warsaw → the Frankfurt region (20 ms)
Frankfurt is at 95% load → part of the European traffic spills over to Dublin
Frankfurt fails → within ~30–60 s all of its traffic goes to Dublin and Northern Virginia
Scheduled maintenance on Frankfurt → traffic is moved away smoothly over 30 minutes
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 3 min |
| Configuration and data | 4 min |
| High-level design | 6 min |
| Deep dives | 25 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Load? | ~10M requests/s globally | 2–3M per region |
| Regions and edges? | 5 regions, ~100 PoPs | A two-level scheme: edge → region |
| Data? | Replicated across regions (active-active for most) | Any region can serve a user |
| Failover time? | Detection and moving traffic ≤ 1–2 minutes | An edge with fast failover, not just DNS |
| The goal? | Minimal latency while respecting capacity | Latency-based routing with spillover |
| Protocols? | HTTPS, gRPC, WebSocket | Long-lived connections when draining a region |
| An own backbone? | Yes, a private network between PoPs and regions | Edge → region routing over our own network |

### Functional requirements

1. Bring the user to the nearest point of presence.
2. Choose a region by latency, health and capacity.
3. Detect failures and shift traffic automatically.
4. Smoothly drain a region or shift a share of traffic (maintenance, experiments).
5. Per-service policies (some services aren't in every region).
6. Observability: where traffic goes and why.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Latency | The nearest healthy region with capacity | User experience |
| Failover | ≤ 1–2 min on a region failure | Availability |
| Stability | No traffic oscillations or false failovers | A false failover is an outage too |
| Capacity | One region's failure is survived without overloading the others | N+1 |
| Safety | A configuration error doesn't take down the whole world | The global blast radius |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Traffic:           10M requests/s, ~1.5–3M per region
N+1 capacity:      5 regions; when one fails, the remaining 4 take its traffic
                   → each region must handle ×1.25 its normal load
                   → normal utilization ≤ 80% of a region's capacity

DNS:               answers are cached by resolvers for the TTL; with a 30 s TTL
                   some clients still hold the old answer for minutes (TTL violations, OS and app caches)

Health checks:     100 PoPs × 5 regions × services, every few seconds → light load, but many signals
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| DNS alone means slow failover | Failover at the edge (PoP), where we control the decision per request |
| N+1 requires ~20% headroom | Capacity planning, spillover |
| Many vantage points | Aggregating health with a quorum |

---

## 4. Configuration

⏱️ 2 min

```yaml
kind: TrafficPolicy
service: api
regions:
  - { name: eu-central, capacity_rps: 3000000, target_utilization: 0.8 }
  - { name: eu-west,    capacity_rps: 2500000, target_utilization: 0.8 }
  - { name: us-east,    capacity_rps: 3500000, target_utilization: 0.8 }
  - { name: us-west,    capacity_rps: 2000000, target_utilization: 0.8 }
  - { name: ap-south,   capacity_rps: 2000000, target_utilization: 0.8 }
routing: latency_with_spillover
health:
  check: /healthz/deep
  interval: 5s
  unhealthy_after: 3          # 3 consecutive failures
  healthy_after: 5            # 5 consecutive successes
  quorum: 0.5                 # a region is unhealthy if ≥ 50% of vantage points say so
drain:
  eu-central: { weight: 0.3, ramp: 30m }   # a scheduled partial drain
```

---

## 5. Data Model

⏱️ 2 min

| Data | What it is | Where |
|:-----|:-----------|:------|
| **The health matrix** | (vantage point × region × service) → state | The health service, pushed to the edges |
| **The latency map** | (client network /24 or ASN × region) → median RTT | From real user measurements (RUM) |
| Region load and capacity | Current RPS, utilization, the limit | Metrics → the controller |
| **The distribution table** | For each client group: traffic shares per region | Computed by the controller, pushed to DNS and the edges |
| Policies | Regions, weights, drains | The control plane |

---

## 6. High-Level Design

⏱️ 6 min

```mermaid
flowchart TB
    U["👤 User"] -->|"a DNS query"| DNS["🌍 Authoritative DNS (GSLB)<br/>answers by location,<br/>health, capacity"]
    U -->|"an Anycast IP"| POP["📍 The nearest PoP<br/>(TLS, an L7 proxy)"]
    POP -->|"the backbone,<br/>warm connections"| R1["🏢 Region eu-central"]
    POP -.->|"spillover / failure"| R2["🏢 Region eu-west"]
    R1 --> L4["⚖️ L4: ECMP + consistent<br/>hashing"]
    L4 --> L7["🚪 L7 proxies / API Gateway"]
    L7 --> SVC["🧩 Services"]

    HC["🩺 Health checks<br/>from many PoPs"] --> CTRL["🧭 The traffic controller:<br/>health + latency + capacity<br/>→ the distribution table"]
    RUM["📶 Real user<br/>measurements (RUM)"] --> CTRL
    LOAD["📊 Region load"] --> CTRL
    CTRL --> DNS
    CTRL --> POP
```

🗣️ "A multi-level scheme:
- **the entry**: Anycast PoP addresses (or GeoDNS) bring the user to the nearest edge;
- **the edge (PoP)**: terminates TCP and TLS near the user, picks a region from the distribution table, and sends the request over our backbone on warm connections; on a region error — a retry in another region;
- **the region**: L4 balancing (ECMP + consistent hashing) across L7 proxies, then across services;
- **the traffic controller** gathers health from many vantage points, real users' latency and region load, computes **the distribution table** and pushes it to DNS and the edges."

---

## 7. Deep Dive 1: Balancing via DNS

> 🎤 "How does DNS send a user to the right region, and why isn't it enough?"

### How it works

```
User → the ISP's resolver → our authoritative DNS
The authoritative DNS sees the resolver's IP → determines the country/city → returns the IP of the nearest healthy region
```

| Mode | How |
|:-----|:----|
| **GeoDNS** | By the resolver's location |
| By latency | By a network → region latency map |
| Weighted | 70% of answers — region A, 30% — B |
| With failover | An unhealthy region is excluded from answers |

### Problems

| Problem | Why | Mitigation |
|:--------|:----|:-----------|
| **The resolver ≠ the user** | A public resolver may be far from the user | **EDNS Client Subnet**: the resolver passes part of the client's address (/24) |
| **Caching** | An answer lives for TTL seconds at the resolver, plus OS, browser and app caches | A short TTL (30–60 s), but some clients ignore the TTL — a failover tail of minutes |
| Coarseness | One decision for a whole resolver cache (thousands of users) | Per-request decisions — at the edge |
| Long-lived connections | The client doesn't make a new DNS query while the connection is alive | Managing connections at the edge |

> [!WARNING]
> Failover "via DNS only" is never instant: even with a 30-second TTL, a noticeable share of traffic keeps going to the old address for minutes. So DNS is used for **coarse** distribution, while fast failover happens at a layer you control per request.

---

## 8. Deep Dive 2: Anycast

> 🎤 "What is Anycast, and how does it help?"

📘 **Anycast**: the same IP address is announced via BGP from many PoPs. Internet routers deliver packets to the "nearest" announcement according to BGP rules.

| Pros | Cons |
|:-----|:-----|
| The user reaches a nearby PoP on their own — no DNS logic | "Nearest" by BGP means by the number of autonomous systems and ISPs' policies, **not by latency** |
| **Failing over a PoP within seconds**: stop announcing — traffic moves to others | A route change mid-connection can break TCP (usually rare and tolerable for short requests) |
| Absorbing DDoS: an attack is spread across all PoPs | Coarse control — you can't say "send 10% from here to there" |
| One address for the whole world | You need your own AS and agreements with ISPs |

### A typical scheme

```
Anycast — to bring the user to the nearest PoP (the entry point and DNS servers)
The PoP — an L7 proxy that picks a region per request with precise control
```

📘 Anycast solves "enter the company's network near the user" well, while choosing **the region** is better done inside your own network, where you have data on latency, health and capacity.

---

## 9. Deep Dive 3: The Network Edge and the Backbone

> 🎤 "Why terminate TLS at a PoP if processing happens in the region anyway?"

### Saving handshakes

```
A user in Warsaw, a region in Virginia, RTT 110 ms

Without an edge (straight to the region):
  TCP handshake     1 RTT = 110 ms
  TLS 1.3           1 RTT = 110 ms
  Request/response  1 RTT = 110 ms
  Total ≈ 330 ms

With an edge in Warsaw (RTT 10 ms) and a warm PoP → region connection:
  TCP               10 ms
  TLS               10 ms
  Request to PoP    10 ms  +  PoP → region over an existing connection  110 ms
  Total ≈ 140 ms
```

| Decision | Why |
|:---------|:----|
| **TLS termination at the PoP** | Handshakes over the short path |
| **Warm connections** PoP → region (pools, HTTP/2) | No handshakes over the long leg |
| **An own backbone** | Predictable latency and bandwidth, independent of the public internet |
| An edge cache (CDN) | Some responses never reach the region at all (see [03-cdn](../../../01_Fundamentals/03_CDN/README.md#3-how-users-reach-the-nearest-node)) |
| **Retrying in another region** at the edge | If a region returned a connection error, the request goes straight to the next one (for idempotent requests) |

---

## 10. Deep Dive 4: Health Checks

> 🎤 "How do you know a region is unhealthy — and avoid being wrong?"

### What "healthy" means

| Level | Check | Problem |
|:------|:------|:--------|
| Network | Ping, a TCP connection | The region "responds", but the services are dead |
| Simple HTTP | `/healthz` returns 200 | The load balancer is alive, the database isn't |
| **A deep check** | A synthetic request passing through key dependencies | More expensive; can give false failures when one dependency has problems |
| **Real signals** | The region's real traffic error rate and latency | The best signal, but needs traffic |

### False positives

```
A vantage point in Singapore lost connectivity to eu-central (a routing problem, not in the region)
→ if one point decides, eu-central "is down" → all traffic is moved out of a healthy region ❌
```

| Decision | Why |
|:---------|:----|
| **Checks from many vantage points, with a quorum** | A region is unhealthy only if most points say so |
| **Hysteresis**: N failures for "unhealthy", M successes for "healthy" | No flapping |
| Combining synthetic checks with real signals | Confirmation |
| **Service-level checks** | One service broke in a region — only it is moved, not the whole region |
| Protection against "everything is unhealthy" | If every region is marked unhealthy, the checks are most likely the problem; keep serving (fail open) |

> [!IMPORTANT]
> **Senior+ signal:** name **a false failover** as a real risk: moving traffic out of a healthy region into the rest creates overload there out of nothing. Hence the quorum, hysteresis, and the rule "everything unhealthy means the checks are broken".

---

## 11. Deep Dive 5: Routing by Latency and Capacity

> 🎤 "The nearest region is overloaded. Where do you send users?"

### The latency map

📘 Geographic proximity ≠ network proximity. The best source is **real user measurements** (RUM): clients periodically download a small object from several regions and report the time. The results are aggregated by the clients' networks (a /24 prefix or an autonomous system).

```
Network 83.x.x.0/24 (Warsaw, ISP A):  eu-central 22 ms, eu-west 38 ms, us-east 118 ms
Network 91.x.x.0/24 (Warsaw, ISP B):  eu-central 41 ms, eu-west 35 ms, …  ← a different ISP, a different route
```

### Spilling over by capacity

```
Europe's demand: 3.6M requests/s
eu-central: capacity 3.0M × target utilization 0.8 = 2.4M available
eu-west:    capacity 2.5M × 0.8 = 2.0M, its own demand 1.2M → 0.8M free

The algorithm (fill by proximity):
  1. Each client group goes to its nearest region
  2. If a region is above its target utilization, the excess spills over to the next region by latency that has headroom
  3. Europe: 2.4M → eu-central, 0.8M → eu-west, 0.4M → us-east
```

| Decision | Why |
|:---------|:----|
| Spill over **the clients closest to the next region** | Minimal latency increase |
| **Smoothly changing shares** (no more than X% per minute) | No oscillations or stampedes |
| A target utilization < 100% | Headroom for spikes and failures |
| Accounting for cost (inter-region traffic, prices) | A secondary criterion |

📘 Google described a similar approach for its global load balancer: traffic fills the nearest cluster up to a target utilization, and the excess spills over to the next nearest.

---

## 12. Deep Dive 6: Region Failure and Draining

> 🎤 "eu-central went down completely. What happens over the next two minutes?"

### The timeline

```
00:00  The region goes down
00:15  Checks: 3 consecutive failures from most vantage points → "unhealthy"
00:20  The controller recomputes the distribution and pushes it to the PoPs (seconds)
00:25  The PoPs send new requests to eu-west and us-east; failed idempotent requests are retried
00:30  DNS stops returning eu-central; the tail of clients with cached DNS arrives via the PoPs — no longer a problem
01:00+ Load in eu-west and us-east has grown by a quarter or more
```

### N+1 capacity

```
5 regions; one fails → its share (~20%) is split among the remaining 4
Each region's normal utilization must be ≤ ~80% of capacity so as not to exceed 100% after the redistribution
```

### The stampede on failover

| Problem | Solution |
|:--------|:---------|
| A sudden ×1.25–1.5 load in the receiving regions | Capacity headroom, autoscaling (but it's slow — minutes) |
| **Cold caches** for the arriving users | Shedding low-priority load, caches replicated across regions |
| A flood of new connections and TLS handshakes | Gradual shifting, limits on new connections |
| Sessions and data | The data must be available in the receiving region (see [active-active](../../B.%20Consumer-Scale%20Social%20and%20Media/05_Design%20a%20Multi-Region%20Active-Active%20News%20Feed/README.md#12-deep-dive-7-region-failure-and-traffic-shifting)) |

### A planned drain

| Step | Why |
|:-----|:----|
| Gradually lower the region's weight (e.g. over 30 minutes) | The receiving regions have time to scale |
| Let long-lived connections finish or reconnect | No mass disconnects |
| Watch the receiving regions' metrics, and stop on problems | Safety |
| The same mechanism — for **regular drills** | Failover must be rehearsed, not tried for the first time on the day of an outage |

---

## 13. Deep Dive 7: Regional L4 Balancing

> 🎤 "Inside a region, traffic arrives at hundreds of L7 proxies. How do you distribute it?"

```mermaid
flowchart LR
    R["The region's<br/>router"] -->|"ECMP: a packet hash"| LB1["L4 LB 1"]
    R --> LB2["L4 LB 2"]
    R --> LB3["L4 LB 3"]
    LB1 & LB2 & LB3 -->|"consistent hashing<br/>on the 5-tuple"| P1["L7 proxy 1"]
    LB1 & LB2 & LB3 --> P2["L7 proxy 2"]
    LB1 & LB2 & LB3 --> PN["L7 proxy N"]
    P1 & P2 & PN -.->|"direct reply to the client<br/>(DSR)"| R
```

| Decision | Why |
|:---------|:----|
| **ECMP** on the router | Packets are spread across many L4 load balancer machines with no single "primary" |
| **Consistent hashing on the 5-tuple** (addresses, ports, protocol) | All of a connection's packets reach the same proxy — **even if the packets arrived at different L4 machines**, and even as L4 machines are added or removed |
| A connection table + consistent hashing | Existing connections stay stable through changes |
| **Direct server return** (DSR) | Responses bypass the L4 load balancer — it handles only inbound traffic |
| A software implementation on commodity servers | Scalability and cost (this is how Google's Maglev and Meta's Katran work) |

📘 Why not a plain "hash % N": when one L4 machine fails, the recomputed hash sends almost every existing connection to other proxies, and they break. Consistent hashing (Maglev uses its own lookup table) moves a minimum of connections.

---

## 14. Deep Dive 8: Long-Lived Connections, Change Safety and Observability

### Long-lived connections

| Problem | Solution |
|:--------|:---------|
| WebSocket and gRPC streams live for hours — draining a region doesn't affect them | The server gently closes connections in batches with a hint to reconnect; the client reconnects with a delay and jitter |
| Session affinity to a region | Prefer stateless services; if affinity is needed — a cookie naming the region, with a fallback when it's unavailable |
| Mass reconnection | Spreading over time, limits on new connections |

### Change safety

| Measure | Why |
|:--------|:----|
| Global routing configuration is **the most dangerous** kind of change | An error affects every user at once |
| Staged application: one PoP → a group → a region → everyone | Limiting the blast radius |
| Automated checks before applying | You can't send 100% of traffic to a region with 20% capacity |
| Guardrails in the controller | A maximum share moved per minute; a minimum capacity; forbidding the drain of the last healthy region |
| A manual "big red switch" with confirmation | For emergency failovers |

### Observability

| Signal | Why |
|:-------|:----|
| Traffic by region and PoP in real time | Spillovers and failovers are visible |
| Latency by country and network | The quality of routing |
| The health matrix | Why a region is marked unhealthy |
| The controller's decision log | "Why did 30% of Poland move to eu-west at 19:04" |
| Regular drills | Verifying that failover works |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Failover via DNS only | A tail of clients on a dead region for minutes | Failover at the edge |
| A public resolver far from the user | The wrong region | EDNS Client Subnet, Anycast |
| BGP leads away from the nearest PoP | Extra latency | Monitoring, tuning announcements, redirecting from the edge |
| A false failure from one vantage point | Moving traffic out of a healthy region | A quorum, hysteresis |
| Every region "unhealthy" | A complete outage | Fail open when the checks are suspect |
| The nearest region is overloaded | Rising latency and errors | Spillover by capacity |
| A region fails with no headroom | Overloading the others | N+1 planning |
| A stampede on failover | A cascade | Gradual shifting, load shedding |
| Changing an L4 machine breaks connections | Errors | Consistent hashing |
| A global configuration error | A worldwide outage | Staged application, guardrails |

---

## 16. What Changes at 10x Scale

> 🎤 "10× more traffic and 20 regions?"

| Change | Why |
|:-------|:----|
| **Cells** within regions, with each user routed to a cell | A smaller blast radius |
| A more detailed latency map (by city and ISP) | More precise routing |
| Predictive capacity allocation by time zone | Following the sun |
| A hierarchical controller (region → continent → world) | The scale of decisions |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| DNS and Anycast | [01-scaling-basics](../../../01_Fundamentals/01_Scaling%20basics/README.md) | The user's entry |
| CDNs and PoPs | [03-cdn](../../../01_Fundamentals/03_CDN/README.md) | The network edge |
| Region failure in active-active | [Tier 2 · 4B · 05](../../B.%20Consumer-Scale%20Social%20and%20Media/05_Design%20a%20Multi-Region%20Active-Active%20News%20Feed/README.md) | Data during failover |
| The API gateway | [Tier 2 · 4G · 01](../01_Design%20an%20API%20Gateway/README.md) | L7 in the region |
| Load shedding | [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md) | The stampede on failover |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **GSLB** | Global server load balancing, usually via authoritative DNS |
| **EDNS Client Subnet** | The resolver passes the client's subnet |
| **Anycast** | One IP from many locations via BGP |
| **A PoP** | A point of presence at the network edge |
| **TLS termination at the edge** | Short handshakes near the user |
| **RUM** | Real users measuring latency |
| **Spillover** | Excess traffic sent to the next nearest region |
| **N+1** | Headroom to survive one region failing |
| **A health check quorum** | A decision by the majority of vantage points |
| **ECMP** | Spreading over equal-cost paths |
| **Consistent hashing of connections** | A connection's packets go to one proxy |
| **DSR** | Direct server return, bypassing the load balancer |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>What if a user's data lives in only one region?</b></summary>

Then the choice of region is determined by the data, not just latency: the edge routes the user to their "home" region (by a key in the token or a cookie), and on failure either to a region with a replica (with freshness limitations) or returns a degraded response. It's a trade-off between storage simplicity and availability.
</details>

<details>
<summary><b>How do L4 and L7 balancing differ in this scheme?</b></summary>

L4 works with packets and connections (fast, with no understanding of HTTP) — it spreads connections across proxies. L7 understands requests — it routes by paths and headers, retries, terminates TLS. In a global scheme, L4 usually sits inside the region, while L7 is at the edge and in the region.
</details>

<details>
<summary><b>How do you distribute traffic by cost, not just latency?</b></summary>

Add cost (compute prices and inter-region traffic) to the selection function with a cap on the latency increase: e.g. move load to a cheaper region if latency grows by no more than 20 ms. Especially useful for background and batch requests.
</details>

<details>
<summary><b>How does "follow the sun" work?</b></summary>

Peak load moves across time zones. Capacity can be scaled up in advance in regions where the day is starting and reduced where it's night; and latency-insensitive work can be sent to where it's currently night and capacity is free.
</details>

<details>
<summary><b>What do you do about a partial failure (a region works, but slowly)?</b></summary>

Real signals (latency and errors) lower the region's weight gradually rather than in a binary way; retries at the edge move individual requests away; if the degradation affects one service, only that service fails over. Binary "healthy / unhealthy" decisions fit gray failures poorly.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Relying on DNS for fast failover | A tail of caches lasting minutes | Failover at the edge |
| Geographic proximity instead of network proximity | Suboptimal latency | A latency map from RUM |
| Always the nearest region | Overload under uneven demand | Spillover by capacity |
| A health check from a single vantage point | False failovers | Many vantage points, a quorum |
| No hysteresis | Flapping | N failures / M successes |
| Regions at 95% utilization | One failing takes down the rest | N+1, ≤ ~80% |
| Shifting traffic abruptly | A stampede and cold caches | Gradual shifting, load shedding |
| hash % N at L4 | Broken connections on changes | Consistent hashing |
| Global changes everywhere at once | A worldwide outage | Staged application |
| Never testing failover | It won't work during an outage | Regular drills |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Multi-level balancing: entry via Anycast (the user reaches the nearest PoP via BGP, PoP failover within seconds, absorbing DDoS) and/or GeoDNS with EDNS Client Subnet for coarse distribution (DNS caching causes a tail of minutes — fast failover doesn't go through DNS); the edge (PoP) terminates TCP and TLS near the user (330 → ~140 ms across the Atlantic), picks a region from the distribution table and sends the request over its own backbone on warm connections, retrying idempotent requests in another region; the region — ECMP across L4 machines with consistent hashing on the 5-tuple and DSR, then L7 proxies. The traffic controller combines health (many vantage points, a quorum, hysteresis, service-level checks, "everything unhealthy" = fail open), a latency map from RUM by client network, and region load; it fills the nearest regions up to a target utilization and spills the excess over to the next ones, changing shares smoothly. N+1: with 5 regions, utilization ≤ ~80%. Failure: detection in ~15 s, redistribution at the edges within seconds, with the stampede smoothed by gradual shifting and load shedding. A planned drain — lowering the weight over 30 minutes and gently reconnecting long-lived connections. Global changes — staged, with guardrails; regular drills.

### Self-check

- [ ] I can describe the levels of global load balancing
- [ ] I can explain GeoDNS, EDNS Client Subnet and the problems of DNS caching
- [ ] I can explain Anycast, its pros and cons
- [ ] I can compute the benefit of terminating TLS at the edge
- [ ] I can design health checks without false failovers
- [ ] I can build a latency map and spillover by capacity
- [ ] I can compute the headroom for N+1
- [ ] I can describe the timeline of a region failure and a planned drain
- [ ] I can explain ECMP, consistent hashing and DSR
- [ ] I can ensure the safety of global changes

### Further reading

- Eisenbud et al., *Maglev: A Fast and Reliable Software Network Load Balancer* (NSDI 2016)
- The Google SRE Book, the chapter *Load Balancing at the Frontend*
- RFC 7871 (*Client Subnet in DNS Queries*)
- Cloudflare and Meta (Katran) documentation on Anycast and L4 load balancing
- The [01-scaling-basics](../../../01_Fundamentals/01_Scaling%20basics/README.md#11-global-load-balancing-dns-and-anycast) topic
