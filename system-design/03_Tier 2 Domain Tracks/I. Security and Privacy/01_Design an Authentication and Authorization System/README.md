**English** | [Русский](README.ru.md)

# Tier 2 · 4I · 01. An Authentication and Authorization System

> **Level:** Hard · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** storing passwords, protecting sign-in, MFA and passkeys, sessions versus tokens, short access tokens and refresh tokens, OAuth2 flows (authorization code + PKCE, client credentials, device code), OIDC and the ID token, refresh token rotation with reuse detection, revocation, token binding, rotating signing keys, authorization models (RBAC, ABAC, ReBAC), Google Zanzibar-style authorization, service identity, enterprise SSO, availability and auditing
> **Builds on:** [Tier 2 · 4G · 01 API Gateway](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/01_Design%20an%20API%20Gateway/README.md#8-deep-dive-2-authentication) (JWT validation and [authorization at the gateway](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/01_Design%20an%20API%20Gateway/README.md#9-deep-dive-3-authorization)), [Tier 2 · 4G · 04 Service Discovery](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/04_Design%20a%20Service%20Discovery%20System/README.md#14-deep-dive-8-multi-cluster-identity-and-operations), [Tier 2 · 4G · 08 Multi-tenant](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md#12-deep-dive-6-security-and-compliance), [Tier 1 · 02 Rate Limiter](../../../02_Tier%201%20Core%20Classic/02_Design%20a%20Rate%20Limiter%20or%20Abuse%20Protection/README.md), [07-consistency-models](../../../01_Fundamentals/07_Consistency%20models/README.md)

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
7. [Deep Dive 1: Authenticating the User](#7-deep-dive-1-authenticating-the-user)
8. [Deep Dive 2: Sessions versus Tokens](#8-deep-dive-2-sessions-versus-tokens)
9. [Deep Dive 3: OAuth2 and OIDC](#9-deep-dive-3-oauth2-and-oidc)
10. [Deep Dive 4: The Token Lifecycle and Revocation](#10-deep-dive-4-the-token-lifecycle-and-revocation)
11. [Deep Dive 5: Authorization Models](#11-deep-dive-5-authorization-models)
12. [Deep Dive 6: Zanzibar-Style Authorization](#12-deep-dive-6-zanzibar-style-authorization)
13. [Deep Dive 7: Services and Enterprise Sign-In](#13-deep-dive-7-services-and-enterprise-sign-in)
14. [Deep Dive 8: Availability, Security and Auditing](#14-deep-dive-8-availability-security-and-auditing)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Two different problems that often get confused:

- **Authentication** (authN) — **who are you?** Sign-in, passwords, MFA, tokens, sessions.
- **Authorization** (authZ) — **what may you do?** Roles, policies, permissions on specific objects.

In [the API gateway](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/01_Design%20an%20API%20Gateway/README.md#8-deep-dive-2-authentication) we validated ready-made tokens. Here it's the system that **issues** them, refreshes and revokes them, and the service that answers "may Alice edit this document?" a million times a second.

This is a **tier 0** system: if it goes down, nothing works. And it's attackers' main target: a stolen token or weak password storage means everything leaks.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Cryptographic hygiene | Hashing passwords, signing keys |
| Protocols | OAuth2, OIDC, PKCE |
| The revocation versus scale trade-off | Sessions versus JWTs |
| Protection against attacks | Brute force, stolen tokens, phishing |
| Access models | RBAC, ABAC, ReBAC |
| Distributed consistency | The "new enemy" problem in Zanzibar |
| Availability | Static stability |

> [!TIP]
> A good opening: "I'll split this into **an identity provider** (who you are and which tokens you hold) and **an authorization service** (what you may do with which object). Their loads differ: sign-ins are thousands per second, permission checks are millions."

---

## 1. Problem Statement

> 🎤 "Design an authentication and authorization system for a company with 200 million users: web, mobile apps, third-party apps via OAuth, enterprise sign-in for business customers, and internal services. The product is collaborative documents with flexible sharing (like Google Docs)."

**Scenarios:**

```
Alice signs in: a password + a passkey → gets a session in the browser and tokens in the mobile app
A third-party app asks for access to Alice's calendar → a consent screen → a token with only the needed scopes
Alice opens a document shared with her team via a folder → a permission check within milliseconds
Alice changed her password after a breach → all her sessions and refresh tokens are revoked
A customer company signs in via its own Okta / Azure AD (SSO)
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
| Users? | 200M, ~100M active sessions | The scale of tokens and sessions |
| Sign-ins? | A peak of ~10,000 per second | The cost of hashing passwords |
| Permission checks? | ~1M per second, p99 < 10 ms | A separate, fast authorization service |
| Clients? | Web, mobile, third-party apps, services | Different OAuth2 flows |
| Enterprise customers? | SSO via their own providers | SAML/OIDC federation |
| Revocation? | A password change — immediately for refresh tokens; access to critical data — within seconds | Short access tokens + revocation lists |
| The access model? | Documents, folders, groups, inheritance | ReBAC |

### Functional requirements

1. Registration, sign-in, MFA (TOTP, push, passkeys), account recovery.
2. Sessions for the web, tokens for mobile and APIs.
3. An OAuth2/OIDC provider for first- and third-party apps.
4. Revoking sessions and tokens.
5. Enterprise SSO and automatic user provisioning.
6. An authorization service: permission checks, managing relationships, listing accessible objects.
7. Service identity.
8. Auditing sign-ins, token issuance and permission changes.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Availability | 99.99%+ | Nothing works without sign-in |
| Token validation | Microseconds, locally | On every request |
| Permission checks | p99 < 10 ms | On every object access |
| Revocation | Seconds to minutes | Account takeover |
| Security | Resilience to brute force, phishing, token theft | Attackers' main target |
| Permission correctness | Revoked access mustn't work for new data | Confidentiality |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Sign-ins:          10,000/s at peak
Password hashing:  a slow hash (Argon2id/bcrypt) costs ~50–100 ms of CPU deliberately
                   10,000 × 0.1 s = 1,000 cores just for checking passwords at peak

Token refreshes:   100M active sessions, an access token lives 15 minutes
                   100M / 900 s ≈ 110,000 refreshes per second (if all are active)
                   → refresh only on activity, longer lifetimes for low-risk clients

Token validations: millions per second → only locally, by signature (JWKS)

Permissions:       200M users × ~100 shared objects → ~20B relationships
                   1M checks/s, each a traversal of the relationship graph
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Password hashing is expensive (on purpose) | A separate compute pool, brute-force protection before hashing |
| A hundred thousand refreshes per second | A scalable token service, a refresh token store |
| Millions of token validations | Local signature verification |
| Tens of billions of relationships | A sharded relationship store, caches |

---

## 4. API

⏱️ 2 min

### The identity provider (OAuth2 / OIDC)

```http
GET  /authorize?response_type=code&client_id=…&redirect_uri=…&scope=openid%20calendar.read
     &state=…&nonce=…&code_challenge=…&code_challenge_method=S256
POST /token          grant_type=authorization_code | refresh_token | client_credentials | device_code
GET  /userinfo
GET  /.well-known/openid-configuration
GET  /jwks           ← public keys for validating tokens
POST /revoke
POST /introspect     ← for opaque tokens
```

### The authorization service

```http
POST /v1/check      { "object": "doc:readme", "relation": "edit", "subject": "user:alice",
                      "consistency_token": "zk_81…" }   → { "allowed": true }
POST /v1/write      { "tuples": [ { "object": "doc:readme", "relation": "parent", "subject": "folder:eng" } ] }
                    → { "consistency_token": "zk_82…" }
POST /v1/list-objects { "type": "doc", "relation": "view", "subject": "user:alice" }
```

---

## 5. Data Model

⏱️ 3 min

| Data | Contents | Store |
|:-----|:---------|:------|
| Users | id, email, **the password hash** (Argon2id, salt, parameters), status | A replicated DB |
| MFA factors | The TOTP secret (encrypted), passkeys' public keys | A DB (encrypted) |
| **Sessions** | the session id (hashed), user, device, time, risk | A fast KV store |
| **Refresh tokens** | the token hash, family, rotation number, client, scopes, expiry | A DB |
| OAuth clients | client_id, redirect URIs, type, secret (hashed), allowed flows | A DB |
| Consents | user × client × scopes | A DB |
| Signing keys | In an HSM / KMS, with public keys in the JWKS | An HSM |
| **Relationships** (tuples) | object, relation, subject, write time | A sharded DB |
| Audit | Every sign-in, issuance and permission change event | An immutable log |

> [!WARNING]
> Tokens and session ids are stored **as hashes**, like passwords. A leak of the session database mustn't hand an attacker ready-to-use valid tokens.

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    U["👤 User<br/>(browser, app)"] --> LOGIN["🔐 Sign-in:<br/>password, MFA, passkeys,<br/>risk assessment"]
    LOGIN --> IDP["🪪 Identity provider<br/>OAuth2 / OIDC"]
    IDP --> TS["🎟️ The token service"]
    HSM[("🔑 HSM / KMS<br/>signing keys")] --> TS
    TS --> SESS[("Sessions and<br/>refresh tokens")]
    IDP -->|"JWKS"| GW["🚪 The gateway and services:<br/>local JWT validation"]
    REV["📢 Distributing revocations"] --> GW
    GW --> APP["🧩 Product services"]
    APP -->|"check(doc, edit, alice)"| AZ["🛡️ The authorization service<br/>(Zanzibar-like)"]
    AZ --> TUP[("🗂️ Relationships<br/>(shards) + caches")]
    ENT["🏢 Customers' IdPs<br/>(SAML / OIDC)"] -->|"federation"| IDP
    SVC["🤖 Services"] -->|"mTLS, SPIFFE /<br/>client credentials"| IDP
```

🗣️ "Key decisions:
- **sign-in** — a password with a slow hash, MFA and passkeys, risk assessment, brute-force protection;
- **the identity provider** implements OAuth2/OIDC, and **the token service** signs short-lived JWTs with keys from an HSM and issues refresh tokens;
- the gateway and services **validate JWTs locally** via the JWKS; urgent revocations are distributed as a list;
- **the authorization service** stores "object — relation — subject" relationships and answers checks within milliseconds;
- **enterprise IdPs** connect via federation, and **services** get their identity via mTLS or client credentials."

---

## 7. Deep Dive 1: Authenticating the User

> 🎤 "How do you store passwords and protect sign-in?"

### Storing passwords

| Method | Verdict |
|:-------|:--------|
| Plaintext, encryption | ❌ A leak = every password |
| A fast hash (MD5, SHA-256) | ❌ Billions of guesses per second on GPUs |
| **A slow, salted hash**: Argon2id, scrypt, bcrypt | ✅ Each guess is expensive; the salt defeats precomputed tables |
| + **a "pepper"** — a secret in an HSM added to the hash | ✅ Leaking only the database doesn't enable brute force |

📘 The hash parameters (memory, iterations) are stored alongside it — so they can be strengthened over time: on the next sign-in, the password is rehashed with the new parameters.

### Protecting sign-in

| Attack | Protection |
|:-------|:-----------|
| **Brute-forcing one account's password** | Per-account attempt limits (with increasing delays), CAPTCHA |
| **Credential stuffing** (passwords from other sites' leaks across millions of accounts) | Limits by IP and device, bot detection, MFA |
| A leaked password | Checking against a database of compromised passwords via k-anonymity (a hash prefix is sent, not the password) |
| Brute force that overloads the CPU with hashing | Limits and checks **before** computing the expensive hash |
| Account enumeration | Identical responses for "no such user" and "wrong password" |

### MFA and passkeys

| Factor | Phishing-resistant? |
|:-------|:--------------------|
| An SMS code | ❌ Interception, SIM swapping |
| TOTP (an app) | ❌ A phishing page can relay the code |
| A push confirmation | ⚠️ "Push fatigue" — the user taps "yes" |
| **WebAuthn / passkeys** | ✅ The key is bound to the site's domain: a phishing domain won't get a signature |

📘 A passkey is a key pair on the device; the site stores only the public key. A signature is produced only for the genuine domain, so a phishing copy of the site is useless, and the server holds no secrets that could be stolen.

### Risk-based sign-in and recovery

| Decision | Why |
|:---------|:----|
| Risk assessment (a new device, country, "impossible travel") | Extra checks only when needed |
| **Account recovery is the weakest link** | A reset via email/SMS bypasses MFA; you need backup codes, delays and notifications about factor changes |

---

## 8. Deep Dive 2: Sessions versus Tokens

> 🎤 "What do you issue after sign-in: a session or a JWT?"

| | A server-side session | A self-contained token (JWT) |
|:-|:----------------------|:-----------------------------|
| What the client holds | An opaque id in a cookie | A signed token with data |
| Validation | A lookup in the session store | Locally, by signature |
| **Revocation** | Instant — delete the session | Hard — the token is valid until it expires |
| Scale | The session store on every request | No store on the request path |
| Size | Small | Larger (claims) |

### A hybrid

```
The access token:  a JWT, living 5–15 minutes, validated locally on every request
The refresh token: opaque, stored on the server (hashed), living days to months, used only for refreshing

Revocation: delete the refresh token → access stops on its own within ≤ 15 minutes
Urgently: a revocation list (session id / jti) is pushed to the gateways
```

| Client | What to use |
|:-------|:------------|
| **The web (your own site)** | A session in a cookie with the **HttpOnly** (inaccessible to JS), **Secure** and **SameSite** (CSRF protection) flags; a backend-for-frontend keeps the tokens on the server |
| A mobile app | Access + refresh tokens in the device's secure storage |
| Third-party apps | OAuth2 tokens with limited scopes |
| Services | Short client credentials tokens or mTLS |

> [!WARNING]
> Storing tokens in the browser's `localStorage` is dangerous: any XSS on the page will steal them. For the web, HttpOnly cookies and a server-side component that holds the tokens are better.

---

## 9. Deep Dive 3: OAuth2 and OIDC

> 🎤 "How does a third-party app get access to a user's calendar without learning their password?"

### Authorization code + PKCE

```mermaid
sequenceDiagram
    participant U as User
    participant C as The app (client)
    participant IDP as Identity provider
    participant API as The calendar API

    C->>C: code_verifier (random), code_challenge = SHA256(verifier)
    C->>IDP: /authorize?client_id, redirect_uri, scope=calendar.read, state, code_challenge
    IDP->>U: Sign-in (if needed) + a consent screen
    U->>IDP: Allow
    IDP->>C: redirect_uri?code=…&state=…
    C->>IDP: /token: code + code_verifier
    IDP->>IDP: SHA256(verifier) == challenge? Does redirect_uri match?
    IDP-->>C: access_token (scope=calendar.read), refresh_token, id_token
    C->>API: GET /events (Authorization: Bearer access_token)
```

| Element | Why |
|:--------|:----|
| **A code**, not a token in the URL | The token doesn't end up in browser history and logs |
| **PKCE** | An intercepted code is useless without the verifier — mandatory for mobile apps and SPAs (they have no secret) |
| **state** | CSRF protection on the return |
| **An exact redirect_uri match** | The code can't be sent off to someone else's address |
| **Scopes and consent** | The app gets only what it needs |

📘 The **implicit** flow (the token straight in the URL) is deprecated: the token leaks through history and headers. It was replaced by authorization code + PKCE.

### Other flows

| Flow | For whom |
|:-----|:---------|
| **Client credentials** | Service-to-service, with no user |
| **Device authorization** | TVs and consoles: a code on the screen, sign-in on a phone |
| Token exchange | A service gets a token to call another service on the user's behalf, with reduced permissions |

### OIDC

| Token | For whom | What it contains |
|:------|:---------|:-----------------|
| **The ID token** (OIDC) | **For the client** — who signed in | sub, email, sign-in time, nonce |
| **The access token** (OAuth2) | **For the API** — what may be done | scopes, audience, expiry |

> [!IMPORTANT]
> **Senior+ signal:** don't confuse the ID token with the access token (an ID token mustn't be sent to an API as a pass), explain **why PKCE exists**, and why implicit is deprecated.

---

## 10. Deep Dive 4: The Token Lifecycle and Revocation

> 🎤 "A refresh token was stolen. How do you notice, and what do you do?"

### Rotation with reuse detection

```
Sign-in → refresh token R1 (family F)
Refresh: R1 → R2 is issued, R1 is marked used
Refresh: R2 → R3 is issued

An attacker stole R2 and uses it after the real client already got R3:
  R2 was already used → that's a theft signal → revoke the ENTIRE family F (R3 too)
  → the real user has to sign in again, but the attacker is cut off
```

### Revocation

| Event | Action |
|:------|:-------|
| Sign-out | Delete the session and the device's refresh tokens |
| **A password change, a breach** | Revoke all of the user's refresh tokens and sessions |
| An administrator block | The same + an entry in the revocation list |
| Revoking consent for a third-party app | Revoke that client's tokens |
| Access tokens | They expire on their own (≤ 15 min); for critical cases — **a revocation list** (session id / jti) pushed to the gateways and checked locally |

### Token binding

📘 A stolen bearer token works for anyone. **Binding** (DPoP — proof of possession of a key, or binding to an mTLS client certificate) requires presenting a signature from the client's key alongside the token — a stolen token without the key is useless.

### Rotating signing keys

```
1. Generate a new key K2 in the HSM
2. Publish it in the JWKS (next to K1) — wait until every validator refreshes its cache
3. Start signing with the new key (kid = K2)
4. After the token lifetime has passed — remove K1 from the JWKS
```

| Decision | Why |
|:---------|:----|
| Keys in **an HSM / KMS**, with signing done inside | The private key can't be copied |
| Publishing before use | Validators know the new key in advance |
| Emergency rotation on compromise | Every token signed with the old key becomes invalid |

---

## 11. Deep Dive 5: Authorization Models

> 🎤 "How do you express permissions: roles, policies or relationships?"

| Model | How | Example | Pros | Cons |
|:------|:----|:--------|:-----|:-----|
| **RBAC** | User → roles → permissions | `billing-admin` may `invoice:refund` | Simple, understandable | **Role explosion** with fine-grained control, no permissions on specific objects |
| **ABAC** | Policies over attributes of the subject, object and context | "A finance employee may read their region's invoices during working hours" | Flexible | Hard to answer "who has access at all" |
| **ReBAC** | Permissions derived from **relationships** in a graph | "Alice is a team member, the team is a viewer of the folder, the document is in the folder" | Natural for collaborative access, inheritance | Requires a specialized service |

| Problem | Model |
|:--------|:------|
| Internal tools, the admin panel | RBAC |
| Regulatory rules, context (time, place, data classification) | ABAC via a policy engine (OPA, Cedar) |
| **Collaborative documents, folders, groups, organizations** | ReBAC (Zanzibar-like) |

📘 In practice the models are combined: RBAC for roles within an organization, ReBAC for access to objects, ABAC conditions on top (e.g. "only from a corporate device").

### Where to check

| Level | What | Where |
|:------|:-----|:------|
| A coarse check | The token's scopes, the role | The gateway (see [API Gateway](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/01_Design%20an%20API%20Gateway/README.md#9-deep-dive-3-authorization)) |
| **A fine-grained check** | Permission on a specific object | The service → the authorization service |

---

## 12. Deep Dive 6: Zanzibar-Style Authorization

> 🎤 "How do you check access to a document, when permissions are inherited through folders and groups, a million times a second?"

📘 **Zanzibar** is Google's authorization system (a 2019 paper), serving Drive, YouTube, Calendar and other products; it stores permissions as **relationships** and handles millions of checks per second. Open-source implementations of the approach include SpiceDB and OpenFGA.

### Relationships (tuples)

```
doc:readme#owner@user:alice
doc:readme#parent@folder:eng
folder:eng#viewer@group:eng-team#member
group:eng-team#member@user:bob
```

### The namespace configuration (derivation rules)

```
doc:
  relation owner
  relation editor: owner ∪ (direct editors)
  relation viewer: editor ∪ (direct viewers) ∪ parent→viewer      ← inherited from the folder
```

### A check

```
check(doc:readme, viewer, user:bob)?
  viewer = editor ∪ direct viewers ∪ parent→viewer
  parent = folder:eng → folder:eng#viewer includes group:eng-team#member
  group:eng-team#member includes user:bob → ✅ allowed
```

### The "new enemy" problem

```
1. An administrator removes Bob from the eng folder
2. Then puts a secret document into the folder
If the check for step 2 reads data from "before step 1" (a stale replica or cache) — Bob sees the secret ❌
```

| Zanzibar's solution | How |
|:--------------------|:----|
| **Consistency tokens** ("zookies") | A content change gets a token (a snapshot timestamp); the check runs on a snapshot **no older** than that token |
| A store with external consistency (Spanner) | Changes ordered in time |
| By default — a check on a slightly stale snapshot | Caches and replicas can be used — fast |

📘 It's an example of read-your-writes and causal consistency in practice (see [consistency models](../../../01_Fundamentals/07_Consistency%20models/README.md)): strictness where it matters, caching everywhere else.

### Scale

| Decision | Why |
|:---------|:----|
| Sharding relationships by object | Checking an object reads one shard |
| **Caches** of results and intermediate relationships | Popular groups and folders are checked constantly |
| **A denormalized group-membership index** (in Zanzibar — Leopard) | Deeply nested groups without multi-step traversals |
| Merging identical concurrent checks | Hot objects |
| ListObjects ("which documents can Alice see") | Separate indexes — traversing the whole graph is too expensive |

---

## 13. Deep Dive 7: Services and Enterprise Sign-In

### Service identity

| Decision | Why |
|:---------|:----|
| **Workload identity** (a SPIFFE ID in a short-lived certificate) | A service proves who it is without long-lived secrets (see [service discovery](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/04_Design%20a%20Service%20Discovery%20System/README.md#14-deep-dive-8-multi-cluster-identity-and-operations)) |
| **mTLS** between services | Mutual authentication |
| Client credentials for services outside the mesh | Short-lived tokens |
| **Token exchange** (on the user's behalf) | Service A calls B with a token naming both the user and A, with reduced permissions — B knows whom it's working for |

### Enterprise sign-in

| Capability | How |
|:-----------|:----|
| **SSO federation** | A customer company signs in via its own provider (SAML or OIDC); our IdP trusts its signed assertions |
| Discovering the provider | By the email domain (`@acme.com` → Acme's IdP) |
| **SCIM** | The customer automatically creates and disables users — a departing employee loses access immediately |
| Organization policies | Mandatory MFA, network restrictions |

---

## 14. Deep Dive 8: Availability, Security and Auditing

### Availability

| Decision | Why |
|:---------|:----|
| Active-active across several regions | Tier 0 |
| **Local JWT validation** | An IdP failure doesn't interrupt existing sessions — **static stability** |
| A JWKS cache at the validators | A failure publishing keys doesn't break validation |
| An authorization service with caches and replicas | Checks keep working during partial failures |
| Minimal dependencies on the sign-in path | Sign-in mustn't depend on secondary services |
| Degradation: signed-in users keep working, new sign-ins are delayed | Better than a complete outage |

### Security

| Measure | Why |
|:--------|:----|
| Signing keys and the pepper in an HSM | The most valuable secrets |
| Minimal data in tokens | Tokens are read by clients; extra claims are a leak |
| Anomaly detection (impossible travel, mass sign-ins) | Detecting attacks early |
| Notifying the user about new sign-ins and factor changes | The user notices a breach |
| Protecting sign-in pages from bots | Credential stuffing |

### Auditing

📘 An immutable log: sign-ins (successful and not), token issuance and revocation, password and factor changes, permission changes (who shared what with whom). It's needed for investigations, compliance, and users themselves ("where is my account signed in").

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A fast password hash | A database leak = cracked passwords | Argon2id + salt + pepper |
| Credential stuffing | Mass account takeover | Limits, bot detection, MFA, leak checks |
| Brute force loading the CPU | Sign-in outage | Limits before hashing |
| Phishing | Stealing the password and code | Passkeys |
| Recovery bypasses MFA | A takeover via reset | Backup codes, delays, notifications |
| JWTs without revocation | A stolen token works for a long time | Short access + refresh + a revocation list |
| A stolen refresh token | Long-term access for the attacker | Rotation with reuse detection |
| Tokens in localStorage | Theft via XSS | HttpOnly cookies |
| An intercepted authorization code | Obtaining tokens | PKCE, an exact redirect_uri |
| The new enemy problem | Access after permissions were revoked | Consistency tokens |
| Deeply nested groups | Slow checks | A denormalized membership index |
| The IdP fails | Everything fails | Local JWT validation, multi-region |
| A signing key is compromised | Forged tokens | An HSM, emergency rotation |

---

## 16. What Changes at 10x Scale

> 🎤 "2 billion users and 10 million permission checks per second?"

| Change | Why |
|:-------|:----|
| Regional IdPs with globally replicated accounts | Sign-in latency and data residency |
| More caching and denormalization in the authorization service | Checks |
| Passwordless sign-in by default (passkeys) | Fewer password attacks and less CPU spent on hashing |
| Token binding by default | Token theft at scale |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| JWT validation, coarse authorization | [Tier 2 · 4G · 01](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/01_Design%20an%20API%20Gateway/README.md) | The validating side |
| Service identity, SPIFFE | [Tier 2 · 4G · 04](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/04_Design%20a%20Service%20Discovery%20System/README.md) | Service-to-service |
| SSO, BYOK for tenants | [Tier 2 · 4G · 08](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md) | Enterprise customers |
| Rate limits | [Tier 1 · 02](../../../02_Tier%201%20Core%20Classic/02_Design%20a%20Rate%20Limiter%20or%20Abuse%20Protection/README.md) | Protecting sign-in |
| Consistency models | [07-consistency-models](../../../01_Fundamentals/07_Consistency%20models/README.md) | The new enemy problem |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **AuthN and AuthZ** | Who you are versus what you may do |
| **Argon2id, salt, pepper** | Storing passwords safely |
| **Credential stuffing** | Passwords from other sites' leaks |
| **Passkeys / WebAuthn** | Phishing-resistant sign-in with keys |
| **Access and refresh tokens** | A short pass and a long-lived refresh key |
| **Authorization code + PKCE** | The secure OAuth2 flow |
| **The ID token (OIDC)** | Who signed in — for the client |
| **Refresh rotation with reuse detection** | Protection against theft |
| **DPoP / token binding** | A token is useless without the client's key |
| **RBAC, ABAC, ReBAC** | Roles, attributes, relationships |
| **Zanzibar, tuples** | Permissions as a graph of relationships |
| **The new enemy problem, zookies** | The consistency of permission changes |
| **SCIM, SSO federation** | Enterprise access management |
| **Token exchange** | Calling on the user's behalf |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Why not keep permissions right in the JWT?</b></summary>

Roles and scopes — yes (there are few and they change rarely). Permissions on millions of documents — no: the token would become huge and stale (the permissions changed, the token is still valid). So the token holds who you are and coarse permissions, while object access is checked in the authorization service.
</details>

<details>
<summary><b>How do you implement "sign out of every device"?</b></summary>

Revoke every session and refresh token of the user, and add the user's id with a timestamp to the revocation list: the gateways reject access tokens issued before that moment until they expire.
</details>

<details>
<summary><b>How do you provide passwordless sign-in?</b></summary>

Passkeys as the main method, with recovery via another device holding a passkey, or backup codes; an emailed magic link is convenient but weaker (email becomes the sole factor).
</details>

<details>
<summary><b>How do you answer "which documents can Alice see"?</b></summary>

Traversing the graph from Alice to every object is expensive. Reverse-direction indexes (user → objects, groups → objects) are used with precomputation, plus filtering search results through batched permission checks.
</details>

<details>
<summary><b>How does "share via a link" work?</b></summary>

A relationship "anyone with the link is a viewer" for the object: `doc:readme#viewer@user:*` with a secret token in the link; on opening, the token is checked, and an explicit relationship may be added for the user. The link can be revoked by deleting the relationship.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| SHA-256 for passwords | Fast brute force | Argon2id with salt and pepper |
| No limits before hashing | An outage from CPU load | Limits and bot detection before the hash |
| SMS as the only MFA | Interception | Passkeys, TOTP |
| Long-lived JWTs | Can't be revoked | Short access + refresh |
| Tokens in localStorage | Theft via XSS | HttpOnly cookies |
| The implicit flow, no PKCE | Token interception | Authorization code + PKCE |
| An ID token as an API pass | Wrong audience checks | An access token for APIs |
| Refresh tokens without rotation | Long-term access after theft | Rotation with reuse detection |
| Object permissions in the token | Huge and stale tokens | An authorization service |
| Checking on any replica after revoking permissions | The new enemy problem | Consistency tokens |
| Tokens and sessions stored in the clear | A leak = ready-made tokens | Storing hashes |
| Signing keys in configuration | Forged tokens | An HSM / KMS |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Separation: an identity provider (who you are) and an authorization service (what's allowed). Passwords — Argon2id with salt and a pepper in an HSM (~0.1 s of CPU on purpose → 1,000 cores for 10,000 sign-ins/s), limits and bot protection before hashing, leak checks via k-anonymity; MFA — passkeys as phishing-resistant, risk-based sign-in, careful recovery. A hybrid: a short JWT access token (5–15 min, validated locally via the JWKS) + an opaque refresh token (hashed on the server), and HttpOnly/Secure/SameSite cookies for the web; ~110,000 refreshes/s with 100M sessions. OAuth2: authorization code + PKCE (implicit is deprecated), state, an exact redirect_uri, scopes and consent; client credentials, the device flow, token exchange; the OIDC ID token is for the client, the access token for the API. Refresh rotation with reuse detection → revoking the family; revocation on a password change; a revocation list at the gateways for urgent cases; DPoP/mTLS binding; keys in an HSM, published in the JWKS before use. Authorization: RBAC for roles, ABAC via OPA/Cedar for conditions, ReBAC (Zanzibar) for objects: object#relation@subject relationships, inheritance rules, a check = a graph traversal, zookies against the new enemy problem, sharding by object, caches, a membership index. Services — SPIFFE and mTLS; enterprise customers — SSO federation and SCIM. Tier 0: multi-region, static stability, auditing.

### Self-check

- [ ] I can explain the difference between authN and authZ
- [ ] I can store passwords correctly and protect sign-in
- [ ] I can explain why passkeys resist phishing
- [ ] I can compare sessions and JWTs and propose a hybrid
- [ ] I can draw authorization code + PKCE and explain each element
- [ ] I can tell the ID token from the access token
- [ ] I can explain refresh rotation with reuse detection
- [ ] I can revoke access and rotate signing keys
- [ ] I can compare RBAC, ABAC and ReBAC
- [ ] I can design a Zanzibar-like service and explain the new enemy problem

### Further reading

- Pang et al., *Zanzibar: Google's Consistent, Global Authorization System* (USENIX ATC 2019)
- RFC 6749 (OAuth 2.0), RFC 7636 (PKCE), the OAuth 2.0 Security Best Current Practice (RFC 9700)
- OpenID Connect Core 1.0
- The OWASP Password Storage Cheat Sheet and Authentication Cheat Sheet
- W3C WebAuthn; RFC 9449 (DPoP)
