---
tags:
  - sc100
type: service
domain:
  - apps-data
  - infrastructure
aliases:
  - Microsoft Defender for APIs
  - API threat protection
---

# Defender for APIs

> [!IMPORTANT]
> - **Defender for APIs is a guard for the APIs you publish in API Management.** It watches live traffic and raises an alert when someone attacks or abuses an API.
> - **It isn't the "Defender for Cloud REST API".** That one is the API you call to manage Defender for Cloud. This one protects **your** APIs.
> - **Posture (what's wrong) = Defender CSPM. Attacks (what's happening now) = Defender for APIs.**
> - **Exam trap:** It **detects**. To **block** an attack → WAF or API Management.

## Purpose

A [[Microsoft Defender for Cloud]] workload protection plan that adds runtime threat detection and security insight for REST APIs published through [[API Management and Security|Azure API Management]].

---

## Why Architects Choose It

- APIs are a main way into data, and a **WAF can't see API logic abuse**: a valid, authenticated caller pulling too much data looks like normal HTTP.
- It plugs into the existing SOC: alerts go to Defender for Cloud, then [[Microsoft Defender XDR]] and [[Microsoft Sentinel]]. There's no separate API security console.
- It uses APIM's traffic, so **no agent or code change** is needed in the backend.

---

## When to Use

- APIs are published in **API Management**, and the requirement mentions **OWASP API Top 10**, API **abuse**, **data exfiltration** through an API, or **anomalous** API traffic.
- You need an **API inventory** with risk context (unauthenticated, internet-facing, unused, sensitive data) **and** runtime alerts.
- The SOC must receive API attack alerts in the same incident queue as everything else.

---

## When NOT to Use

- APIs **not behind API Management** (for example, directly exposed App Service or AKS). Defender for APIs only onboards APIM APIs.
- APIs behind the APIM **self-hosted gateway** or managed in **APIM workspaces**: not onboarded at present.
- **GraphQL / SOAP** APIs: **REST only**.
- You only need **posture** (unauthenticated, exposed, dormant APIs), or you want **Function Apps and Logic Apps** covered → **Defender CSPM API security posture**.
- **To block attacks inline.** It **detects and alerts**. Blocking is the job of [[Azure Web Application Firewall|WAF]] and APIM policies.
- **To automate or export Defender for Cloud.** That's the [[Defender for Cloud REST API]].

---

## Architecture

```mermaid
flowchart LR
    Client["API client"] --> WAF["Front Door / App Gateway<br/>+ WAF (blocks payload attacks)"]
    WAF --> APIM["API Management<br/>(validate-jwt, rate limit)"]
    APIM --> Backend["Backend<br/>(App Service / Functions / AKS)"]
    APIM -. "traffic data" .-> D4A["Defender for APIs<br/>(runtime detection)"]
    CSPM["Defender CSPM<br/>API security posture"] -. "inventory + findings" .-> APIM
    D4A --> Alerts["Defender for Cloud alerts"] --> XDR["Defender XDR / Sentinel<br/>incident queue"]
```

**Turning it on, in two steps:**
1. Enable the **Defender for APIs plan** on the subscription. Plans are sized by monthly API call volume.
2. **Onboard each API** from API Management or from Defender for Cloud. Enabling the plan alone doesn't protect an API.

**What it gives you:**

| Area | Examples |
| --- | --- |
| Inventory | All onboarded APIs and endpoints in one view |
| Security findings | Unauthenticated endpoints, external exposure, **inactive** (unused) endpoints, APIs that send or receive **sensitive data** |
| Runtime alerts | **OWASP API Top 10** threats, data exfiltration, volumetric attacks, anomalous parameters, suspicious IPs, unusual usage |

> [!TIP]
> - **Onboard, then protect.** A question that says "the plan is enabled but an API has no alerts" → the API was **never onboarded**.
> - **Layers: WAF stops bad requests. APIM decides who may call. Defender for APIs notices when an allowed caller misbehaves.**

---

## Comparison

| Compare | Difference |
| --- | --- |
| Defender for APIs vs. [[Defender for Cloud REST API]] | Defender for APIs **protects your APIs**. The REST API is **how you manage Defender for Cloud from code** (export, plans, scores) |
| Defender for APIs vs. Defender CSPM API security posture | Defender for APIs: **runtime threat detection**, APIM only. CSPM: **posture and inventory** for APIM, **Function Apps and Logic Apps**, linked into attack paths |
| Defender for APIs vs. [[Azure Web Application Firewall\|WAF]] | WAF **blocks** known HTTP payload attacks inline (SQLi, XSS). Defender for APIs **detects** API-level abuse from behaviour and does not block |
| Defender for APIs vs. [[API Management and Security\|API Management]] policies | APIM **enforces** rules (token checks, rate limits). Defender for APIs **watches** for attacks that get through them |
| Defender for APIs vs. [[DevOps Security\|DevOps security]] / [[Application Security Testing]] | Code and pipeline scanning finds flaws **before** release. Defender for APIs watches **running** APIs |

---

## AZ-500 Review

AZ-500 covers Defender for Cloud plans and WAF, but not Defender for APIs or API threat protection as a design topic.

---

## What's New for SC-100

- API security is a **layered design**: WAF + APIM + Defender CSPM posture + Defender for APIs + managed identity and Private Link to the backend.
- Know the **name trap**: Defender for APIs vs. the Defender for Cloud REST API.
- Know the **scope**: APIM-published REST APIs only. For Function Apps and Logic Apps, posture comes from Defender CSPM.

---

## Exam Tips

- "Detect **OWASP API Top 10** attacks against APIs in **API Management**" → **Defender for APIs**.
- "Find **unauthenticated** or **internet-exposed** APIs across APIM, Function Apps and Logic Apps" → **Defender CSPM API security posture**.
- "**Block** SQL injection to an API" → **WAF**, not Defender for APIs.
- "Continuous export at resource group level" → the **Defender for Cloud REST API**, **not** Defender for APIs.
- Defender for APIs **Plan 1** does not unlock non-default regulatory compliance standards (see [[Assigning Regulatory Compliance Standards]]).

---

## Common Exam Confusion

- **Defender for APIs vs. Defender for Cloud REST API**: guards your APIs vs. manages Defender. The full six-way name table is in [[REST APIs and Security Data Flows]].
- **Defender for APIs vs. Defender CSPM API posture**: runtime alerts vs. posture findings.
- **Detect vs. block**: Defender for APIs detects. WAF and APIM block.

---

## Keywords

- Defender for APIs, API threat protection, OWASP API Top 10
- Onboard APIs, API Management, REST APIs only
- API security posture management, Defender CSPM, unauthenticated / external / inactive APIs, sensitive data classification
- Data exfiltration, volumetric attack, anomalous parameters

---

## Related Services

- [[Microsoft Defender for Cloud]]
- [[API Management and Security]]
- [[Cloud Workload Protection (CWPP)]]
- [[CSPM and CWPP]]
- [[Azure Web Application Firewall]]
- [[Front Door and Application Gateway]]
- [[Defender for Cloud REST API]]
- [[REST APIs and Security Data Flows]]
- [[Microsoft Sentinel]] · [[Microsoft Defender XDR]]

---

## References

- [Overview of the Microsoft Defender for APIs plan](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-apis-introduction) — Microsoft Learn
- [Protect APIs in API Management with Defender for APIs](https://learn.microsoft.com/en-us/azure/api-management/protect-with-defender-for-apis) — Microsoft Learn
- [API security posture overview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/api-security-posture-overview) — Microsoft Learn
- [Enable API security posture with Defender CSPM](https://learn.microsoft.com/en-us/azure/defender-for-cloud/enable-api-security-posture) — Microsoft Learn
- [Mitigate OWASP API security top 10 in Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/mitigate-owasp-api-threats) — Microsoft Learn
- [[Exam Objectives]]
