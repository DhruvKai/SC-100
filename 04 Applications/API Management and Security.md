---
tags:
  - sc100
type: concept
domain:
  - apps-data
aliases:
  - APIM
---
# API Management and Security

> [!IMPORTANT]
> - **API Management is the reception desk for your APIs**: it checks the pass, counts the visits and sends callers to the right place.
> - **WAF blocks bad traffic. API Management controls who may call the API, and how often.** Use both: WAF in front.
> - **A subscription key says which customer is calling. It doesn't prove identity.** Use OAuth (validate the JWT) for that.
> - **Exam trap:** A **subscription key alone** is never enough security. Add **OAuth / JWT validation**.

## Purpose

Architecting the API gateway layer — Azure API Management (APIM) — as the policy enforcement point for API-specific authN/authZ, throttling, and lifecycle control in front of backend APIs, distinct from HTTP-layer attack protection ([[Azure Web Application Firewall]]) and from backend-to-Azure authentication ([[Identity and Access Management (IAM)]]).

---

## Why Architects Choose It

- Centralizes API-specific policy (token validation, rate limiting, IP filtering, request/response transformation) in one gateway instead of duplicating it inside every backend service.
- Decouples security policy from application code — a policy change (revoke a key, tighten a rate limit, rotate the JWT issuer) ships without redeploying the backend.
- Integrates natively with [[Entra ID]] for OAuth2/OIDC token validation and with [[Key Vault]] for TLS certificates and secrets referenced in policies — no credential material lives in the gateway config itself.
- Gives per-consumer visibility (products, subscriptions, analytics) that a bare backend endpoint can't produce on its own — necessary once an API has external or third-party consumers.

---

## When to Use

- Publishing an API to external or third-party consumers who need throttling, quotas, versioning, or a developer portal.
- Centralizing OAuth2/OIDC token validation (`validate-jwt` policy against Entra ID) instead of every backend service validating tokens independently.
- Fronting multiple backend versions/revisions behind one stable consumer-facing contract.
- Needing a policy injection point — CORS, IP allow/deny, request/response rewriting — without touching backend code.
- Publishing internal-only APIs privately, with no public exposure — **Internal** VNet mode (Premium), or an **inbound private endpoint** with public access off.

---

## When NOT to Use

- Simple, single-consumer service-to-service calls where mutual [[Identity and Access Management (IAM)|workload identity]] plus network restriction ([[Private Link]]) is sufficient — APIM adds cost and an operational layer not justified by one internal caller.
- As a substitute for [[Azure Web Application Firewall|WAF]]'s HTTP-layer attack protection (SQLi, XSS, OWASP Top 10) — APIM governs API-specific concerns, not payload-level exploit detection; pair the two, don't choose one instead of the other.
- Treating a subscription key as authentication — it identifies a caller for quota/analytics purposes, but it's not proof of identity; that's what OAuth2/JWT validation is for.

---

## Architecture

```mermaid
flowchart TD
    Client["Client"] --> FD["Front Door / App Gateway<br/>(WAF: HTTP-layer protection)"]
    FD --> APIM["API Management gateway"]

    subgraph Policies["APIM policy pipeline"]
        In["Inbound: validate-jwt, rate-limit,<br/>IP filter, CORS"]
        Out["Outbound: response transform,<br/>header rewrite"]
    end

    APIM --> In --> Backend["Backend<br/>(App Service / Functions / AKS)"]
    Backend --> Out --> APIM

    Entra["Entra ID<br/>(OAuth2/OIDC token issuer)"] -.->|validates against| In
    KV["Key Vault<br/>(TLS certs, named values)"] -.->|feeds| APIM
    APIM -.->|managed identity, no stored secret| Backend

    subgraph Net["Network isolation (pick one; tier-dependent)"]
        VNetExt["External mode<br/>(public, VNet-integrated)"]
        VNetInt["Internal mode<br/>(VNet-only, no public IP)"]
        PL["Private Link inbound"]
    end
    APIM -.-> Net
```

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Exposing an API externally?"] -->|Yes| Q2["Need throttling, quotas,<br/>versioning, multiple consumers?"]
    Q1 -->|No, internal only| A0["APIM Internal mode, or inbound private endpoint;<br/>skip APIM if single trusted caller"]
    Q2 -->|Yes| A1["APIM + WAF in front<br/>(Front Door/App Gateway) for HTTP-layer protection"]
    Q2 -->|No| A2["Backend's own auth may suffice —<br/>question whether APIM adds value"]
    A1 --> Q3["Backend needs to call other<br/>Azure resources?"]
    Q3 -->|Yes| A3["APIM managed identity → backend,<br/>not a stored credential"]
```

---

## Tiers and Deployment Types

Azure API Management ships as two parallel tier families — **classic** (Consumption/Developer/Basic/Standard/Premium) and the newer **v2** line (Basic v2/Standard v2/Premium v2) — plus gateway and VNet deployment options layered on top of whichever tier is chosen.

### Pricing Tiers

> [!TIP]
> **Several regions, or a gateway on-premises → classic Premium.** **Private backends for less → Standard v2.**

| Tier | Family | Production use | Reach private backends | Full VNet injection | Inbound private endpoint | Multi-region | Zones | Self-hosted gateway |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Consumption** | Serverless | Yes | No | No | No | No | No | No |
| **Developer** | Classic | **No** (no SLA) | Yes | Yes | Yes | No | No | Yes |
| **Basic** | Classic | Yes, small scale | No | No | Yes | No | No | No |
| **Standard** | Classic | Yes, mid scale | No | No | Yes | No | No | No |
| **Premium** | Classic | Yes, enterprise | Yes | Yes | Yes | **Yes** | Yes | **Yes** |
| **Basic v2** | v2 | Dev/test focus, has an SLA | No | No | **No** | No | No | No |
| **Standard v2** | v2 | Yes | **Yes** (VNet integration) | No | Yes | No | No | No |
| **Premium v2** | v2 | Yes, enterprise | Yes | Yes | Yes | **No** | Yes | **No** |

- All three v2 tiers are **generally available**. There is no upgrade path from classic to v2: you create a new instance.
- **Multi-region or self-hosted gateway → classic Premium only** (Developer also has the self-hosted gateway, for testing).
- **Private backends at lower cost → Standard v2.** The gateway still has a public IP, unless you add an inbound private endpoint and turn off public access.
- **Full network isolation → Premium or Premium v2.**
- **Basic v2 has no private networking at all.**
- **Workspaces** (team-level delegation): Basic v2, Standard v2, Premium, Premium v2.
- **Consumption** scales to zero, with no built-in cache or developer portal. It fits spiky APIs in front of Functions or Logic Apps.

### Deployment (VNet) Modes

> [!TIP]
> **External** = public front door. **Internal** = private front door. Both can reach private backends.

- **External** — the endpoint is public, and the gateway sits in a VNet so it can reach private backends. Classic Developer and Premium.
- **Internal** — the endpoint is reachable only from the VNet or connected networks. To publish selected APIs, put [[Front Door and Application Gateway|Application Gateway + WAF]] in front. Classic Developer and Premium.
- **None** — public gateway, public backends.
- **VNet integration (v2)** — outbound only: reaches private backends while the gateway stays public. Standard v2, Premium v2.
- **Inbound private endpoint** — private client access without injecting the service. In classic tiers it **can't be combined** with External or Internal injection, so it's one or the other.

### Gateway Types

- **Managed gateway** — the default; Azure-hosted, deployed and scaled in the region(s) you pick. Every tier uses this unless self-hosted is explicitly added.
- **Self-hosted gateway** — a containerized version of the same gateway, deployable anywhere with network access (on-prem, another cloud, the edge, AKS) while the control/management plane stays in Azure — the answer whenever *runtime* traffic must stay in a specific location (data residency, hybrid, edge latency) even though configuration is still managed centrally. Needs classic Premium in production. v2 tiers don't support it.
- **Workspace gateway** — a separate gateway resource that isolates one team's **runtime** traffic, not just its configuration. Premium and Premium v2.

### Products and Subscriptions

- A **Product** bundles one or more APIs behind a shared usage policy — quota, rate limit, terms of use, open vs. requires-approval access — the unit a consumer actually subscribes to, not an individual API.
- A **Subscription** is the credential (subscription key) issued once a consumer is approved for a product — identifies the caller for quota/analytics, not proof of identity (see Comparison table below).

---

## Comparison

| Compare | Difference |
| --- | --- |
| API Management vs. [[Azure Web Application Firewall\|Azure WAF]] | APIM governs API-specific concerns — authN/authZ, throttling, quotas, versioning, request/response transformation — at the API contract layer. WAF protects against HTTP-layer exploits (SQL injection, XSS, OWASP Top 10) at the payload layer. Complementary and commonly layered: WAF (via Front Door/App Gateway) in front of APIM, not instead of it. |
| Subscription key vs. OAuth2/JWT validation | A subscription key identifies *which registered consumer* is calling, for quota tracking and analytics — it is not proof of identity and is trivially shared/leaked. OAuth2/JWT validation (`validate-jwt` policy against Entra ID) is actual authentication/authorization. A scenario needing real access control needs the latter; the former alone is a common exam trap. |
| Rate limit vs. quota | A **rate limit** stops **short bursts** (error 429). A **quota** caps the **total** over a longer period, such as a month (error 403). "Protect the backend from spikes" → rate limit. "Each partner gets a fixed number of calls" → quota. |
| APIM vs. [[Defender for APIs]] | APIM **enforces** policy inline (token checks, rate limits, quotas). Defender for APIs **watches** APIM traffic and raises alerts on OWASP API Top 10 attacks, exfiltration and anomalies. It doesn't block. Layer them: WAF → APIM → backend, with Defender for APIs watching. |
| APIM vs. [[Front Door and Application Gateway]] | Front Door/App Gateway are global/regional L7 reverse proxies and load balancers, with WAF attached — they route and protect traffic generically. APIM is an API lifecycle and policy gateway — versioning, products, developer portal, per-operation policy. Often layered together: Front Door/App Gateway (edge, WAF) → APIM (API policy) → backend. |
| APIM [[Managed Identities\|managed identity]] vs. stored backend credential | APIM can call backend services (or Azure resources like Key Vault) using its own system- or user-assigned managed identity — no stored secret in the policy config. A backend requiring a static API key/connection string from APIM reintroduces exactly the standing-credential risk [[Identity and Access Management (IAM)]] argues against. |

---

## AZ-500 Review

AZ-500 does not cover Azure API Management as a named service or architecture decision — it's outside AZ-500's scope. Basic API security concepts (OAuth2 flows, token validation) are assumed from general identity knowledge, but APIM's gateway architecture, tier/deployment-mode selection, and policy design are entirely new for SC-100.

---

## What's New for SC-100

- Treat APIM as the architectural decision point for API security posture — tier and deployment mode (external/internal/none) chosen based on network isolation and multi-region requirements, not just "add API Management."
- Recommend pairing APIM with WAF (Front Door/App Gateway) for defense in depth — API-contract policy and HTTP-payload protection are different layers, both needed for internet-facing APIs.
- Default to APIM's own managed identity for backend/Azure-resource calls, consistent with the credential-elimination pattern in [[Identity and Access Management (IAM)]].
- Recognize subscription keys as an identification/quota mechanism, not an authentication control — a frequent scenario-matching trap.

---

## Exam Tips

- "Centralize OAuth validation and throttling across multiple published APIs" → API Management, not per-backend implementation.
- "Publish an API for external partners with usage quotas and a developer portal" → APIM.
- "Publish an internal API with no public exposure" → APIM **Internal mode** (Premium) or an **inbound private endpoint** with public access disabled, not External mode locked down afterwards.
- "One API gateway in several regions" or "run the gateway on-premises" → **classic Premium**, not a v2 tier.
- A scenario relying on a subscription key alone for access control is under-secured — the correct answer adds OAuth2/JWT validation.
- "Detect OWASP API Top 10 attacks against APIs in APIM" → [[Defender for APIs]]. APIM **enforces** rules; Defender for APIs **detects** abuse that gets past them. "Unauthenticated or exposed APIs" → Defender CSPM API security posture.
- "APIM needs to call a backend or Key Vault without a stored secret" → APIM's managed identity.

---

## Common Exam Confusion

- **API Management vs. Azure WAF** — API contract/policy layer vs. HTTP payload attack protection; see Comparison table.
- **Subscription key vs. OAuth2/JWT validation** — consumer identification/quota vs. actual authentication.
- **APIM vs. Front Door/Application Gateway** — API lifecycle gateway vs. generic L7 reverse proxy/edge — usually layered, not either/or.

---

## Keywords

- Azure API Management (APIM), API gateway
- validate-jwt policy, OAuth2/OIDC token validation
- Subscription key, product, developer portal
- Rate limiting, throttling, quota
- API versioning, revisions
- External vs. Internal vs. None deployment mode
- Consumption / Developer / Basic / Standard / Premium tiers, plus Basic v2 / Standard v2 / Premium v2
- Workspaces, workspace gateway, self-hosted vs. managed gateway
- Private Link inbound, VNet integration
- Named values, managed identity (APIM → backend)
- Product, subscription, subscription key

---

## Related Services

- [[Defender for APIs]] — runtime threat detection for APIs published in APIM
- [[REST APIs and Security Data Flows]] — the layered design for protecting your own APIs
- [[Azure Web Application Firewall]]
- [[Front Door and Application Gateway]]
- [[Identity and Access Management (IAM)]]
- [[Key Vault]]
- [[Private Link]]
- [[Conditional Access]]
- [[Entra ID]]
- [[Zero Trust]]
- [[Securing IaaS and PaaS Services]]
- [[CertCrush Domain 4 - Applications and Data]] — API protection in three layers

---

## References

- [API Management overview](https://learn.microsoft.com/en-us/azure/api-management/api-management-key-concepts) — Microsoft Learn
- [Protect an API using OAuth 2.0 with Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-protect-backend-with-aad) — Microsoft Learn
- [API Management security baseline](https://learn.microsoft.com/en-us/security/benchmark/azure/baselines/api-management-security-baseline) — Microsoft Learn
- [[Exam Objectives]]
- [Feature comparison of API Management tiers](https://learn.microsoft.com/en-us/azure/api-management/api-management-features) — Microsoft Learn
- [Virtual network options](https://learn.microsoft.com/en-us/azure/api-management/virtual-network-concepts) — Microsoft Learn
- [v2 tiers overview](https://learn.microsoft.com/en-us/azure/api-management/v2-service-tiers-overview) — Microsoft Learn
