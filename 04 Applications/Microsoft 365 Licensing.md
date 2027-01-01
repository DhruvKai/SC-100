---
tags:
  - sc100
type: cheat-sheet
status: needs-verification
domain:
  - ops-identity-compliance
aliases:
  - E5
  - E3
  - Microsoft 365 E5
  - Office 365 E5
  - E5 Security
  - E5 Compliance
  - EMS
  - Business Premium
---

# Microsoft 365 Licensing

> [!IMPORTANT]
> - **E3 prevents. E5 also detects, investigates and automates.**
> - **Risk-based sign-in, PIM, Defender for Identity, auto-labeling, insider risk → think E5** or its add-ons.
> - **Azure resources aren't covered by any Microsoft 365 license.** They need Defender for Cloud plans.
> - **Exam trap:** **Office 365 E5 isn't Microsoft 365 E5.** The Office one has no Intune, Entra ID P2 or Defender for Endpoint.

## Purpose

Maps which SC-100 security capability is unlocked by which Microsoft 365 SKU or add-on, so a recommended architecture is actually buyable rather than technically correct but unlicensed.

---

## Keep in Mind: E3 vs. E5 in One Line

```
E3  =  Productivity  +  Basic identity  +  Device management
    ≈  Office/Windows Enterprise  +  Entra ID P1  +  Intune P1

E5  =  E3  +  Advanced security  +  Advanced compliance  +  Advanced identity
    ≈  E3  +  Defender XDR suite  +  Purview advanced  +  Entra ID P2
```

| Pillar | E3 (basic) | E5 (advanced) |
| --- | --- | --- |
| **Identity** | [[Entra ID]] **P1** — [[Conditional Access]] | Entra ID **P2** — [[Identity Protection]] risk policies, [[PIM]] |
| **Devices** | [[Intune]] **P1** (MDM/MAM); from July 2026 also Plan 2, Remote Help, Advanced Analytics | Everything in E3 + Endpoint Privilege Management, Enterprise App Management, Cloud PKI |
| **Security** | Baseline only — [[Microsoft Defender for Endpoint\|Defender for Endpoint]] **P1**, [[Microsoft Defender for Office 365\|Defender for Office 365]] **P1** (new in 2026) | Full [[Microsoft Defender XDR]] suite — Defender for Endpoint **P2**, Defender for Office 365 **P2**, [[Microsoft Defender for Identity]], Defender for Cloud Apps |
| **Compliance** | Manual sensitivity labels, basic DLP, core eDiscovery/Audit | [[Purview]] advanced — auto-labeling, Insider Risk, Communication Compliance, [[eDiscovery]]/Audit **Premium** |
| **Productivity** | Office apps, Exchange, SharePoint, Teams, Windows Enterprise E3 | + Teams Phone, Audio Conferencing, Power BI Pro, Windows Enterprise E5 |

**Names changed (1 October 2025), contents didn't**

| Old name (older questions) | Current name |
| --- | --- |
| Microsoft 365 **E5 Security** | **Microsoft Defender Suite** |
| Microsoft 365 **E5 Compliance** | **Microsoft Purview Suite** |

This note keeps the old names, because practice questions still use them.

**Watch out for these traps**

- **"E5 = Entra ID P2 + Defender XDR" is really the _E5 Security add-on_**, not full E5. Full E5 also includes **advanced compliance** (= the E5 Compliance add-on). So E3 + E5 Security + E5 Compliance ≈ E5.
- **Intune comes with both tiers.** E3 does not mean "no device management." From 2026 both tiers get more Intune Suite features:
  - E3 gets Intune Plan 2, Remote Help and Advanced Analytics (from 1 July 2026).
  - E5 also gets Endpoint Privilege Management, Enterprise App Management and Cloud PKI.
- **E3 is not "no security."** It includes Defender for Endpoint P1. Defender for Office 365 P1 is now included in E3 too (2026 packaging update). Older questions assume E3 has only Exchange Online Protection. What E3 lacks is **detection and response** (EDR, hunting, AIR, identity/SaaS threat detection).
- **E5 now includes a [[Microsoft Security Copilot]] allowance**: 400 SCUs/month per 1,000 paid E5 users, capped at 10,000/month. Anything above the allowance is still billed separately.
- Neither tier covers Azure resources. That needs [[Microsoft Defender for Cloud]] and [[Microsoft Sentinel]], billed on an Azure subscription (see below).

---

## Why Architects Choose It

- Almost every control this vault recommends has a **license floor**. A design that assumes Defender for Identity, [[PIM]], or [[Insider Risk Management]] on an E3 tenant is not a design — it's an unfunded purchase order.
- The exam repeatedly frames scenarios as *"the organization has Microsoft 365 E3 and wants X — what should you recommend?"* The correct answer is often **an add-on**, not a different product.
- Licensing is a genuine architecture constraint: the cheapest path to a requirement may be an E5 add-on on existing E3 seats rather than a full E5 uplift for every user, or an Azure-billed product ([[Microsoft Defender for Cloud]], [[Microsoft Sentinel]]) that no M365 SKU includes at all.
- Per-user licensing means **partial coverage is a real design option** — E5 for admins and high-risk users, E3 for the rest — but only for capabilities licensed per-user, not for tenant-wide ones.

---

## When to Use

- Choosing between an E5 uplift, an E5 Security/Compliance add-on, and a standalone product SKU to meet a stated requirement.
- Validating that a proposed Zero Trust / SOC / data protection design is licensable on the tenant's current SKU.
- Deciding which users need which tier when budget forces a split (admins, executives, frontline).
- Explaining why an Azure-side security product doesn't appear in the M365 bill at all.

---

## When NOT to Use

- As a security design *driver* — license the requirement, don't requirement the license. Start from the risk, then find the SKU.
- To justify skipping a control entirely ("we only have E3, so no privileged access management") — E3 + [[Entra ID]] P2 standalone, or E5 Security, usually closes the gap.
- For Azure resource security scoping — [[Microsoft Defender for Cloud]] is billed per protected resource on an Azure subscription and is **not** in any M365 SKU.
- To infer per-user coverage for tenant-scoped features — some capabilities activate tenant-wide once any qualifying license exists; others strictly require a license per benefiting user.

---

## Architecture

```mermaid
flowchart TD
    O365["Office 365 E1/E3/E5<br/>productivity services only<br/>(Exchange, SharePoint, Teams)"] --> M365["Microsoft 365 E3/E5<br/>= Office 365 + Windows Enterprise + EMS"]
    EMS["Enterprise Mobility + Security<br/>E3 / E5<br/>(Entra ID + Intune + Purview IP)"] --> M365

    M365E3["Microsoft 365 E3<br/>Entra ID P1, Intune P1,<br/>Defender for Endpoint P1,<br/>manual sensitivity labels, basic DLP"]
    M365E5["Microsoft 365 E5<br/>+ Entra ID P2, Defender for Endpoint P2,<br/>Defender for Office 365 P2,<br/>Defender for Identity, Defender for Cloud Apps,<br/>auto-labeling, Insider Risk, eDiscovery/Audit Premium"]

    M365E3 -->|full uplift| M365E5
    M365E3 -->|add-on| SecAdd["E5 Security add-on<br/>(the Defender suite + Entra ID P2)"]
    M365E3 -->|add-on| CompAdd["E5 Compliance add-on<br/>(Purview advanced)"]
    SecAdd -.->|"together, close to"| M365E5
    CompAdd -.->|"together, close to"| M365E5

    Azure["Billed on an Azure subscription,<br/>NOT in any M365 SKU:<br/>Defender for Cloud, Sentinel,<br/>Defender for IoT<br/>(Security Copilot: E5 allowance, overage billed)"]
```

---

## SKU Families

| Family | What it is | Security relevance |
| --- | --- | --- |
| **Office 365** E1 / E3 / E5 | Productivity services only — Exchange Online, SharePoint, Teams, Office apps. No Windows, no [[Intune]], no Entra ID premium. | O365 E5 does include **Defender for Office 365 Plan 2** and advanced Purview eDiscovery/Audit — but *no* endpoint, identity, or CASB protection. |
| **Enterprise Mobility + Security (EMS)** E3 / E5 | The identity + device + information protection bundle, sold standalone. | EMS E3 = Entra ID P1 + Intune. EMS E5 = Entra ID P2 + Intune + Defender for Cloud Apps + Defender for Identity. |
| **Microsoft 365** E3 / E5 | Office 365 + Windows Enterprise + EMS in one SKU. The assumed baseline for most SC-100 scenarios. | The full stack — see the tier table below. |
| **Microsoft 365 E7** ("Frontier Suite", GA May 2026) | E5 + Microsoft 365 Copilot + **Entra Suite** + **[[Microsoft Agent 365]]**. | The answer when a scenario needs E5 security **plus** Entra ID Governance, Private/Internet Access and agent governance in one SKU. |
| **Microsoft 365 Business** Basic / Standard / **Premium** | SMB, capped at **300 seats**. | Business Premium ≈ E3-class security: Entra ID P1, Intune P1, Defender for Office 365 P1, and **Defender for Business** (a simplified Defender for Endpoint, not Plan 2). |
| **F1 / F3 (frontline)** | Shift/deskless workers, no desktop Office in F1. | F5 Security and F5 Compliance add-ons exist as the frontline equivalents of E5 Security/Compliance. |
| **A1 / A3 / A5** (education), **G1 / G3 / G5** (US Government) | Sector-specific mirrors of the E-series. | Feature parity broadly tracks the equivalent E-number; government SKUs land in GCC/GCC High/DoD clouds. |

---

## What E3 Gets vs. What E5 Adds: Full Capability Matrix

Legend: ✅ included · ❌ not included · ⚠️ partial or conditional. **"Cheapest fix on E3"** is the narrowest purchase that closes the gap. It is usually the exam's intended answer when the question says *minimize cost*.

### Identity ([[Entra ID]])

| Capability | Licence that unlocks it | M365 E3 | M365 E5 | Cheapest fix on E3 |
| --- | --- | --- | --- | --- |
| MFA through security defaults | Free | ✅ | ✅ | — |
| [[Conditional Access]]: MFA, location, app, platform conditions | Entra ID **P1** | ✅ | ✅ | — |
| CA that requires a **compliant / hybrid-joined device** | P1 + [[Intune]] | ✅ | ✅ | — |
| [[Authentication Methods and Strengths\|Authentication strengths]] (phishing-resistant MFA), [[Authentication Context\|authentication context]] | P1 | ✅ | ✅ | — |
| [[Continuous Access Evaluation]] | Comes with CA | ✅ | ✅ | — |
| Hybrid identity ([[Entra Connect and Cloud Sync]]), SSPR with on-prem writeback, dynamic groups | P1 | ✅ | ✅ | — |
| [[Microsoft Entra Application Proxy\|Application Proxy]] for on-prem web apps | P1 | ✅ | ✅ | — |
| [[Identity Protection]] **risk policies**, **risk-based CA** (sign-in risk, user risk) | Entra ID **P2** | ❌ (limited reports only) | ✅ | Entra ID **P2** for the users the policy targets |
| [[PIM]]: just-in-time Entra roles, Azure roles, PIM for Groups | P2 | ❌ | ✅ | P2 for eligible users, approvers and reviewers |
| Access reviews (standard), [[Entitlement Management\|entitlement management]] (access packages) | P2 | ❌ | ✅ | P2 (or Entra ID Governance) |
| **[[Lifecycle Workflows]]** (joiner/mover/leaver), ML-assisted reviews, reviews of inactive users | [[Microsoft Entra ID Governance\|Entra ID Governance]] | ❌ | ❌ | Entra ID Governance add-on (or Entra Suite, or E7) |
| CA for **workload identities**, risky workload identities | Workload Identities Premium | ❌ | ❌ | Workload Identities Premium |
| Entra **Private Access** (ZTNA, VPN replacement), Entra **Internet Access** (SWG) | [[Global Secure Access]] standalone or Entra Suite | ❌ | ❌ | Private Access / Internet Access standalone, or Entra Suite |
| Guest users on P1/P2 features | [[External Identities (B2B and B2C)\|External ID]] **MAU billing** | ⚠️ | ⚠️ | Link a subscription. **The first 50,000 MAU each month are free**. Don't buy seat licences for guests |

### Endpoints and devices

| Capability | Licence that unlocks it | M365 E3 | M365 E5 | Cheapest fix on E3 |
| --- | --- | --- | --- | --- |
| Next-gen antivirus, **ASR rules**, web protection, device control, network protection | [[Microsoft Defender for Endpoint\|Defender for Endpoint]] **P1** | ✅ | ✅ | — |
| Manual response: isolate device, block file, run AV scan | MDE P1 | ✅ | ✅ | — |
| **EDR**, advanced hunting, custom detections, **automated investigation and response** | MDE **P2** | ❌ | ✅ | MDE P2 standalone, or the E5 Security add-on if identity, email or SaaS detection is also needed |
| Core vulnerability management (TVM: exposure score, software inventory, remediation) | MDE P2 | ❌ | ✅ | MDE P2, or **Defender Vulnerability Management Standalone** |
| DVM **premium** features: security baselines assessment, browser extensions, certificate inventory, authenticated scans | **Defender Vulnerability Management add-on** | ❌ | ❌ | DVM Standalone on E3. On E5 you need the **DVM add-on** |
| Each user licence covers up to **5 devices** (Windows, macOS, iOS, Android) | Per user | ✅ | ✅ | — |
| **Servers** (Windows Server, Linux) | **Defender for Servers** P1/P2 in [[Microsoft Defender for Cloud]] | ❌ | ❌ | Defender for Servers. No M365 licence covers servers |
| [[Intune]] Plan 1: MDM, MAM, compliance, configuration, BitLocker, [[Windows LAPS]] policy | Intune P1 | ✅ | ✅ | — |
| Intune **Plan 2**, Remote Help, Advanced Analytics | Rolled into E3 and E5 from **1 July 2026** | ✅ | ✅ | — (before July 2026: add-ons) |
| **Endpoint Privilege Management**, Enterprise App Management, Cloud PKI | E5 from July 2026 | ❌ | ✅ | Intune Suite or the individual add-on |

### Email and collaboration

| Capability | Licence that unlocks it | M365 E3 | M365 E5 | Cheapest fix on E3 |
| --- | --- | --- | --- | --- |
| Anti-spam and anti-malware (Exchange Online Protection) | EOP | ✅ | ✅ | — |
| **Safe Links**, **Safe Attachments**, impersonation protection, real-time detections | [[Microsoft Defender for Office 365\|Defender for Office 365]] **P1** | ✅ since July 2026 (older questions: ❌) | ✅ | — (older questions: MDO P1 add-on) |
| **Threat Explorer**, email AIR, campaign views, email advanced hunting | MDO **P2** | ❌ | ✅ | MDO P2 add-on |
| **[[Attack Simulation Training]]** (phishing simulation) | MDO P2 | ❌ | ✅ | MDO P2 add-on |

### Identity threat detection and SaaS

| Capability | Licence that unlocks it | M365 E3 | M365 E5 | Cheapest fix on E3 |
| --- | --- | --- | --- | --- |
| Detect pass-the-hash, Kerberoasting, DCSync and reconnaissance on on-prem AD | [[Microsoft Defender for Identity]] | ❌ | ✅ | MDI standalone, or E5 Security |
| Shadow IT discovery from firewall/proxy logs, **discovery only**, no controls | Cloud Discovery in Entra ID **P1** | ⚠️ | ✅ | — (for discovery only) |
| Full CASB: app connectors, **CA App Control session policies** (block download, monitor), OAuth app governance, SSPM | [[SaaS Application Discovery and Control\|Defender for Cloud Apps]] | ❌ | ✅ | MDCA standalone, or E5 Security |

### Information protection, DLP and encryption

| Capability | Licence that unlocks it | M365 E3 | M365 E5 | Cheapest fix on E3 |
| --- | --- | --- | --- | --- |
| [[Sensitivity Labels]]: **manual** labelling, default label, mandatory labelling, label-based encryption | E3 (was "AIP P1") | ✅ | ✅ | — |
| **Auto-labelling**: client-side (Office apps) and service-side (SharePoint, OneDrive, Exchange) | E5 (was "AIP P2") | ❌ | ✅ | **E5 Information Protection & Governance** add-on |
| Trainable classifiers, Exact Data Match (EDM) | E5 | ❌ | ✅ | E5 IP&G |
| [[Purview Data Loss Prevention\|DLP]] for **Exchange, SharePoint, OneDrive** (also covers files shared in Teams) | E3 | ✅ | ✅ | — |
| DLP for **Teams chat and channel messages** | E5 | ❌ | ✅ | E5 IP&G / E5 Compliance |
| **Endpoint DLP** (USB copy, print, upload to a browser) | E5 | ❌ | ✅ | E5 IP&G / E5 Compliance |
| Message encryption (basic OME) | E3 | ✅ | ✅ | — |
| **Advanced** [[Microsoft Purview Message Encryption\|Message Encryption]] (revoke, expiry, multiple branded templates) | E5 | ❌ | ✅ | E5 Compliance |
| [[Microsoft 365 Customer Key\|Customer Key]] | E5 | ❌ | ✅ | E5 Compliance |
| [[Double Key Encryption (DKE)\|Double Key Encryption]] | E5 | ❌ | ✅ | E5 IP&G |

### Data lifecycle, insider risk and compliance

| Capability | Licence that unlocks it | M365 E3 | M365 E5 | Cheapest fix on E3 |
| --- | --- | --- | --- | --- |
| Retention policies, manually applied retention labels | E3 | ✅ | ✅ | — |
| **Auto-apply** retention labels, **Records Management** (file plan, disposition review, regulatory records), adaptive scopes | E5 | ❌ | ✅ | E5 IP&G |
| **[[Insider Risk Management]]** | E5 | ❌ | ✅ | **E5 Insider Risk Management** add-on |
| **Communication Compliance**, **Information Barriers** | E5 | ❌ | ✅ | E5 Insider Risk Management / E5 Compliance |
| **Privileged Access Management** for Exchange Online (task-level approval, not [[PIM]]) | E5 | ❌ | ✅ | E5 Compliance |
| **Customer Lockbox** (approve Microsoft engineer access) | E5 | ❌ | ✅ | E5 Compliance |

### eDiscovery and audit

| Capability | Licence that unlocks it | M365 E3 | M365 E5 | Cheapest fix on E3 |
| --- | --- | --- | --- | --- |
| [[eDiscovery]] (Standard): content search, cases, **holds**, export | E3 | ✅ | ✅ | — |
| eDiscovery **Premium**: custodians, review sets, analytics, predictive coding, legal hold notices | E5 | ❌ | ✅ | **E5 eDiscovery & Audit** add-on |
| [[Purview Audit\|Audit]] (Standard): **180-day** retention | E3 | ✅ | ✅ | — |
| Audit **Premium**: **1-year** default retention (Exchange, SharePoint, OneDrive, Entra), custom retention policies, events like `SearchQueryInitiated`, higher API bandwidth | E5, for the user who did the activity | ❌ | ✅ | E5 eDiscovery & Audit |
| **10-year** audit log retention | **10-Year Audit Log Retention add-on** on top of E5 | ❌ | ❌ | Not available on E3 alone (needs E5-level audit first) |

### Security operations and AI

| Capability | Licence that unlocks it | M365 E3 | M365 E5 | Cheapest fix on E3 |
| --- | --- | --- | --- | --- |
| [[Microsoft Defender XDR]] unified incidents across endpoint, identity, email and SaaS | The Defender products you hold | ⚠️ MDE P1 + MDO P1 signals only | ✅ | E5 Security |
| Microsoft Secure Score | Free | ✅ | ✅ | — |
| [[Microsoft Security Copilot]] | SCUs | ❌ | ⚠️ allowance: 400 SCU/month per 1,000 users, capped at 10,000 | Provisioned SCUs |
| [[Microsoft Sentinel]] | Azure, billed per GB | ❌ | ⚠️ free grant of **5 MB per user per day** of eligible M365 data | Azure pay-as-you-go. E3 gets no grant |
| Managed detection and response (Defender Experts for XDR / Hunting) | Separate paid service | ❌ | ❌ | Defender Experts |
| Microsoft 365 Copilot (for users) | Copilot add-on | ❌ | ❌ | Copilot add-on (included in **E7**) |
| AI agent governance, CA for agents | [[Microsoft Agent 365]] | ❌ | ❌ | Agent 365 add-on (included in **E7**) |

---

## Product Plans: P1 vs. P2 at a Glance

**There is no "P2" of Defender for Identity or Defender for Cloud Apps.** Each is a single plan. An option offering "Defender for Identity Plan 2" is a made-up distractor.

### Entra ID: Free vs. P1 vs. P2 vs. Governance

| Capability | Free | **P1** | **P2** | **ID Governance** |
| --- | --- | --- | --- | --- |
| SSO, MFA through security defaults, basic reports | ✅ | ✅ | ✅ | needs P1/P2 as a base |
| Conditional Access, auth strengths, dynamic groups, App Proxy, SSPR writeback, Cloud Discovery | ❌ | ✅ | ✅ | — |
| Risk policies, risk-based CA, full risk reports, MFA registration policy | ❌ | ❌ | ✅ | — |
| PIM, access reviews, entitlement management | ❌ | ❌ | ✅ | ✅ |
| Lifecycle Workflows, ML-assisted reviews, inactive-user reviews, sponsors as approvers, Entra roles in access packages | ❌ | ❌ | ❌ | ✅ |
| **Comes with** | Every tenant, Office 365 | M365 E3, EMS E3, Business Premium | M365 E5, EMS E5, E5 Security | Standalone, Entra Suite, M365 E7 |

### Defender for Endpoint: Defender for Business vs. P1 vs. P2

| Capability | Defender for Business | **MDE P1** | **MDE P2** | + DVM add-on |
| --- | --- | --- | --- | --- |
| Next-gen AV, ASR rules, manual response | ✅ | ✅ | ✅ | — |
| EDR, automated investigation | ✅ simplified | ❌ | ✅ | — |
| Advanced hunting, custom detections | ❌ | ❌ | ✅ | — |
| Core vulnerability management | ✅ basic | ❌ | ✅ | — |
| Security baselines, browser extensions, certificates, authenticated scans | ❌ | ❌ | ❌ | ✅ |
| **Comes with** | Business Premium (≤300 seats) | M365 E3 | M365 E5, E5 Security | Add-on; servers get it in Defender for Servers P2 |

### Defender for Office 365: EOP vs. P1 vs. P2

| Capability | EOP | **MDO P1** | **MDO P2** |
| --- | --- | --- | --- |
| Anti-spam, anti-malware, basic anti-phishing | ✅ | ✅ | ✅ |
| Safe Links, Safe Attachments, impersonation protection, real-time detections | ❌ | ✅ | ✅ |
| Threat Explorer, AIR, Attack Simulation Training, campaign views, advanced hunting | ❌ | ❌ | ✅ |
| **Comes with** | All Exchange Online | Business Premium; **M365 E3 / O365 E3 since July 2026** | M365 E5, **O365 E5**, E5 Security |

**How to tell P1 from P2 in a question:** verbs that *prevent* (block, scan, detonate) point to **P1**. Verbs that *investigate, hunt, simulate or auto-remediate* point to **P2**. This works for both MDE and MDO.

### Intune: Plan 1 vs. Plan 2 vs. Suite features

| Capability | **Plan 1** | **Plan 2** | Suite features |
| --- | --- | --- | --- |
| MDM, MAM, compliance, configuration, app deployment | ✅ | ✅ | — |
| Microsoft Tunnel for MAM, specialty devices (AR/VR, large-screen) | ❌ | ✅ | — |
| Remote Help, Advanced Analytics | ❌ | ❌ | ✅ |
| Endpoint Privilege Management, Enterprise App Management, Cloud PKI | ❌ | ❌ | ✅ |
| **Comes with** | E3, E5, EMS, Business Premium | E3 and E5 from July 2026 | Remote Help + Advanced Analytics in E3 and E5. EPM, EAM and Cloud PKI in **E5** only (July 2026) |

### Information protection: the legacy "AIP P1 / P2" names

| Legacy name (older questions) | What it means now | Licence |
| --- | --- | --- |
| Azure Information Protection **P1** | **Manual** sensitivity labels and encryption | E3, EMS E3, Business Premium |
| Azure Information Protection **P2** | **Automatic** / recommended labelling | E5, EMS E5, E5 Compliance, E5 IP&G |

### Defender for Servers P1 vs. P2 (Azure-billed, never in M365)

| Capability | **Servers P1** | **Servers P2** |
| --- | --- | --- |
| Defender for Endpoint integration, **including EDR** | ✅ | ✅ |
| Agentless scanning, **JIT VM access**, file integrity monitoring, premium DVM, free 500 MB/day of security data in Log Analytics | ❌ | ✅ |

Details: [[Cloud Workload Protection (CWPP)]], [[Microsoft Defender for Cloud]].

---

## Which Bundle Contains Which Plan

| SKU | Entra ID | MDE | MDO | Intune | MDI | MDCA | Purview |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Office 365 E3** | Free | ❌ | P1 (from July 2026) | ❌ (basic mobility only) | ❌ | ❌ | E3-level |
| **Office 365 E5** | Free | ❌ | **P2** | ❌ | ❌ | ❌ | E5-level for M365 data |
| **EMS E3** | P1 | ❌ | ❌ | ✅ | ❌ | ❌ | Manual labels (AIP P1) |
| **EMS E5** | **P2** | ❌ | ❌ | ✅ | ✅ | ✅ | Auto labels (AIP P2) |
| **Microsoft 365 E3** | P1 | P1 | P1 (from July 2026) | P1 + P2 | ❌ | ❌ | E3-level |
| **Microsoft 365 E5** | **P2** | **P2** | **P2** | P1 + P2 + EPM/EAM/Cloud PKI | ✅ | ✅ | E5-level |
| **E5 Security add-on** (Defender Suite) | **P2** | **P2** | **P2** | ❌ | ✅ | ✅ | ❌ |
| **E5 Compliance add-on** (Purview Suite) | ❌ | ❌ | ❌ | ❌ | ❌ | ⚠️ see Verification Flag | E5-level |
| **Business Premium** (≤300) | P1 | Defender for Business | P1 | P1 | ❌ | ❌ | E3-level |
| **Microsoft 365 E7** | P2 + **Entra Suite** (Governance, Private/Internet Access) | P2 | P2 | as E5 | ✅ | ✅ | E5-level + **Copilot** + **Agent 365** |

Reading tips:

- **Office 365 E5 has MDO P2 but no MDE, MDI, MDCA, Intune or Entra P2.** It is the most common distractor.
- **EMS E5 has MDI and MDCA but no MDE or MDO.** "EMS E5" in an answer means identity, devices and SaaS, not endpoints or email.
- **Microsoft 365 = Office 365 + EMS + Windows Enterprise.**

---

## Entra ID Protection: Capabilities by Tier

The [[Entra ID]] P1 → P2 boundary is not "no risk vs. risk" — Free and P1 both surface *limited* risk **reports**, but only **P2** unlocks the **risk policies** and the full data. A common exam trap frames P1 as sufficient because "it shows risky users."

| Capability | Free / M365 Apps | Entra ID **P1** | Entra ID **P2** |
| --- | --- | --- | --- |
| **Sign-in & user risk policies** (via [[Identity Protection]] or risk-based [[Conditional Access]]) | No | **No** | Yes |
| Microsoft-managed risk remediation | No | No | Yes |
| MFA registration policy | No | No | Yes |
| **Risky users** report | Limited — medium/high only, no details drawer or history | Limited — same as Free | Full |
| **Risky sign-ins** report | Limited — no risk detail or risk level shown | Limited — same as Free | Full |
| **Risk detections** report | No | Limited — no details drawer | Full |
| "Users at risk" alerts + weekly digest | No | No | Yes |
| Identity Protection Microsoft Graph / risk-export APIs | No | No | Yes |

- Some risk **detections** are themselves fed by Defender products — **Microsoft 365 E5** covers the Defender for Cloud Apps / Office 365 / Endpoint signals (impossible travel, suspicious inbox rules, PRT access, etc.).
- **Workload identity** risk (Risky workload identities report) needs **Workload Identities Premium**, a separate add-on — not included in P2.

---

## Add-Ons Instead of a Full E5 Uplift

| Add-on (sits on E3) | Delivers |
| --- | --- |
| **Microsoft 365 E5 Security** | Entra ID P2, Defender for Endpoint P2, Defender for Office 365 P2, Defender for Identity, Defender for Cloud Apps — i.e. the whole [[Microsoft Defender XDR]] stack. |
| **Microsoft 365 E5 Compliance** | Purview Information Protection & Governance, Insider Risk Management, eDiscovery & Audit Premium, Communication Compliance. |
| Narrower splits of E5 Compliance | E5 Information Protection and Governance / E5 Insider Risk Management / E5 eDiscovery and Audit — buy one discipline rather than all three. |

**Architecture decision** — E5 Security + E5 Compliance on E3 seats gets close to E5 without the productivity uplift (Power BI Pro, Teams Phone). If a scenario asks for *only* threat protection, E5 Security alone is the tighter answer than "upgrade everyone to E5."

---

## Not Included in Any Microsoft 365 SKU

The most-missed exam boundary — these are **Azure subscription-billed**, not per-M365-user:

| Product | Billing model |
| --- | --- |
| [[Microsoft Defender for Cloud]] (CSPM/[[Cloud Workload Protection (CWPP)\|CWPP]] plans) | Per protected resource/hour on an Azure subscription. Foundational CSPM is free; Defender plans are not. |
| [[Microsoft Sentinel]] | Per GB ingested / commitment tiers. **Exception**: the Sentinel benefit for M365 E7/E5/A5/F5/G5 grants up to **5 MB per user per day** of eligible M365 data (Entra sign-in and audit logs, Defender advanced hunting data and others) — a discount, not inclusion. Azure Activity and Office 365 audit logs are free for **every** Sentinel customer, E5 or not. |
| [[Microsoft Security Copilot]] | Provisioned SCUs (Security Compute Units), hourly. **Exception**: since Ignite 2025, M365 E5 includes an allowance (400 SCUs/month per 1,000 paid users, max 10,000/month) — usage above it is still billed. |
| [[OT and ICS Security\|Defender for IoT]] (OT) | Per site/device on an Azure subscription. |
| [[Entra ID]] Governance, Entra Suite (Private/Internet Access) | Separate Entra add-on SKUs — see [[Identity as the Security Perimeter]]. |
| [[Priva]], Purview data governance (Unified Catalog) | Separate SKU / pay-as-you-go. |
| [[Intune]] Suite | Was a separate add-on; from 2026 most Suite features roll into M365 E3/E5 (see tier table). Check current licensing for anything not listed there. |

---

## Exam Traps: "Do They Need to Buy Something?"

Mock questions often give the tenant's licence and offer options such as *upgrade to E5*, *purchase add-on X* or *configure Y*. Decide in three steps:

1. **Is the capability already in the licence they have?** If yes, the answer is a **configuration** step. Every "buy" or "upgrade" option is a distractor.
2. **If not, is it in any M365 SKU at all?** Azure resources, SIEM, OT, EASM and managed services are not. "Upgrade to E5" is never right for these.
3. **If it is, pick the narrowest purchase**: a standalone plan or add-on beats a full E5 upgrade when the question says *minimize cost*.

### Trap 1: The tenant has E5 and the capability is already included (answer: configure, don't buy)

| Scenario (tenant has **Microsoft 365 E5**) | Tempting distractor | Correct answer |
| --- | --- | --- |
| Just-in-time activation for Global Administrators | Buy Entra ID P2 / Entra ID Governance | **Nothing to buy.** P2 is in E5. Configure [[PIM]] |
| Block sign-ins with high user risk, or force a password change | Buy Entra ID P2, or Sentinel | **Nothing to buy.** Risk-based [[Conditional Access]] |
| Detect Kerberoasting / pass-the-hash on on-prem domain controllers | Buy Defender for Identity, or Sentinel | **Nothing to buy.** Install the [[Microsoft Defender for Identity]] sensor on DCs, AD FS and AD CS |
| Discover shadow IT and block unsanctioned apps on endpoints | Buy Defender for Cloud Apps | **Nothing to buy.** MDCA + MDE integration (mark app unsanctioned) |
| Block downloads of sensitive files from unmanaged devices in real time | Buy Global Secure Access, or Intune Suite | **Nothing to buy.** CA App Control + MDCA session policy |
| Phishing simulation campaigns | Buy third-party tool, or MDO P2 | **Nothing to buy.** [[Attack Simulation Training]] (MDO P2 is in E5) |
| EDR, advanced hunting on Windows 11 laptops | Buy MDE P2 | **Nothing to buy.** MDE P2 is in E5, up to 5 devices per user |
| Automatically label documents with credit card numbers in SharePoint | Buy E5 Compliance | **Nothing to buy.** Service-side auto-labelling ([[Sensitivity Labels]]) |
| DLP for Teams chat, or block copy of sensitive files to USB | Buy E5 Compliance / IP&G | **Nothing to buy.** Teams DLP + Endpoint DLP ([[Purview Data Loss Prevention]]) |
| Legal team needs review sets, custodians and predictive coding | Buy eDiscovery add-on | **Nothing to buy.** [[eDiscovery]] Premium |
| Keep audit records for **1 year** | Buy the 10-year add-on, or export to Sentinel | **Nothing to buy.** Audit Premium keeps 1 year by default for E5 users ([[Purview Audit]]) |
| Approve before Microsoft support engineers access content | Buy anything | **Nothing to buy.** Customer Lockbox |
| Control your own root keys for M365 data at rest | Buy Azure Key Vault Managed HSM alone | **Nothing to buy for the M365 side.** [[Microsoft 365 Customer Key]] (keys live in [[Key Vault]]) |
| Detect data theft by departing employees | Buy Sentinel UEBA | **Nothing to buy.** [[Insider Risk Management]] |
| SOC analysts want Security Copilot | Provision SCUs straight away | **Use the E5 allowance first.** Provision extra SCUs only if usage exceeds it |
| Guests need MFA and access reviews | Buy P2 seats for guests | **Nothing extra per seat.** External ID MAU billing, first 50,000 MAU free ([[External Identities (B2B and B2C)]]) |

### Trap 2: The tenant has E5 but E5 is NOT enough (answer: buy, but not "upgrade")

| Scenario (tenant has **Microsoft 365 E5**) | Tempting distractor | Correct answer |
| --- | --- | --- |
| Protect Azure VMs, SQL, storage and AKS | "Already covered by E5" | **[[Microsoft Defender for Cloud]]** workload plans, on the Azure subscription |
| EDR on **Windows Server / Linux servers** | "MDE P2 is in E5" | **Defender for Servers** P1 (EDR) or P2. The E5 per-user licence covers client devices, not servers |
| SIEM across firewalls, AWS and on-prem syslog | "Defender XDR is a SIEM" | **[[Microsoft Sentinel]]** (Azure, per GB). E5 only gives a 5 MB/user/day grant for M365 data |
| Automate joiner/mover/leaver tasks | "PIM / access reviews in P2" | **[[Microsoft Entra ID Governance]]** (Lifecycle Workflows) |
| Conditional Access for service principals | "P2 covers it" | **Workload Identities Premium** |
| Replace VPN with ZTNA, or a secure web gateway for all internet traffic | "Conditional Access does it" | **Entra Private Access / Internet Access** ([[Global Secure Access]]) or Entra Suite |
| Security baselines assessment, browser extension inventory | "TVM is in MDE P2" | **Defender Vulnerability Management add-on** |
| Keep audit logs for **10 years** | "Audit Premium" | **10-Year Audit Log Retention add-on** |
| Monitor OT/ICS networks | "MDE covers IoT" | **Defender for IoT** ([[OT and ICS Security]]) |
| Discover internet-facing assets you don't know about | "Secure Score / Exposure Management" | **Defender EASM** ([[External Attack Surface Management (EASM)]]) |
| Catalogue and classify Azure SQL / Data Lake data | "Purview in E5" | **Purview Data Map / Unified Catalog**, pay-as-you-go |
| Handle privacy subject rights requests | "eDiscovery" | **[[Priva]]** |
| 24×7 managed detection and response | "Defender XDR" | **Defender Experts for XDR** |
| Govern AI agents, or Conditional Access for agents | "Entra ID P2" | **[[Microsoft Agent 365]]** (or E7) |

### Trap 3: The tenant has E3 and the capability is already included (answer: don't upgrade)

| Scenario (tenant has **Microsoft 365 E3**) | Tempting distractor | Correct answer |
| --- | --- | --- |
| Require MFA and a compliant device for all cloud apps | Upgrade to E5 | **Already licensed.** Entra ID P1 + Intune |
| Require phishing-resistant MFA for admins | Upgrade to P2 | **Already licensed.** Authentication strengths (P1) |
| Users manually label and encrypt documents | Buy E5 Compliance | **Already licensed.** Manual sensitivity labels |
| DLP for email, SharePoint and OneDrive | Buy E5 Compliance | **Already licensed.** E3 DLP |
| Place a mailbox on litigation hold | Buy eDiscovery Premium | **Already licensed.** eDiscovery Standard |
| ASR rules, block ransomware behaviour, isolate a device manually | Buy MDE P2 | **Already licensed.** MDE P1 |
| Search 6 months of audit logs | Buy Audit Premium | **Already licensed.** Audit Standard keeps 180 days |
| Safe Links and Safe Attachments | Buy MDO P1 | **Already licensed since July 2026.** Older question banks expect "add MDO P1". Pick that only if no "already licensed" option exists |
| Remote Help for the service desk | Buy Intune Suite | **Already licensed since July 2026** |

### Trap 4: The tenant has E3 and needs more (answer: narrowest purchase)

| Requirement (tenant has **Microsoft 365 E3**) | Over-buy distractor | Narrowest correct purchase |
| --- | --- | --- |
| Detection and response across endpoint, identity, email **and** SaaS | Upgrade everyone to E5 | **E5 Security add-on** (Defender Suite) |
| EDR **on endpoints only** | E5 Security | **MDE P2** standalone |
| JIT admin for 10 administrators | E5 for all users | **Entra ID P2 for the 10 admins** (plus approvers and reviewers) |
| Risk-based CA for every user | E5 | **Entra ID P2 for all targeted users**, or E5 Security if threat protection is also needed |
| Insider risk only | E5 Compliance | **E5 Insider Risk Management** add-on |
| Auto-labelling / Teams DLP / Endpoint DLP only | E5 Compliance | **E5 Information Protection & Governance** add-on |
| eDiscovery Premium / Audit Premium only | E5 Compliance | **E5 eDiscovery & Audit** add-on |
| Phishing simulation only | E5 | **MDO P2** add-on |
| Session controls for SaaS apps | E5 | **Defender for Cloud Apps** standalone (or E5 Security) |
| On-prem AD threat detection only | E5 | **Defender for Identity** standalone (or E5 Security) |
| Threat protection **and** compliance, but no Teams Phone or Power BI | Full E5 | **E5 Security + E5 Compliance** add-ons |
| Under 300 users wanting E3-class security | M365 E3 + add-ons | **Business Premium** |

### Trap 5: Wording traps

- **"Minimize cost" → narrowest SKU.** "Minimize administrative effort" → a built-in feature or a single bundle.
- **"Office 365 E5" is not "Microsoft 365 E5".** Check the exact name in the scenario first.
- **Per-user licensing applies to whoever benefits.** PIM needs P2 for eligible users, approvers and access reviewers. A risk policy protects only users who hold P2. Audit Premium retention applies only to activity by E5 users.
- **Old product names still appear.** Map them before you answer:

| Old name in the question | Current product |
| --- | --- |
| Azure AD Premium P1 / P2 | Entra ID P1 / P2 |
| Azure ATP | [[Microsoft Defender for Identity]] |
| Microsoft Defender ATP | [[Microsoft Defender for Endpoint]] |
| Office 365 ATP Plan 1 / 2 | [[Microsoft Defender for Office 365]] P1 / P2 |
| Microsoft Cloud App Security (MCAS) | Defender for Cloud Apps |
| Azure Security Center / Azure Defender | [[Microsoft Defender for Cloud]] |
| Azure Sentinel | [[Microsoft Sentinel]] |
| Azure Information Protection P1 / P2 | Manual / automatic sensitivity labelling in [[Purview]] |
| Microsoft 365 E5 Security / E5 Compliance | Microsoft Defender Suite / Microsoft Purview Suite |
| Microsoft 365 Defender | [[Microsoft Defender XDR]] |

- **Packaging changed in July 2026, but question banks lag behind.** If "already included" is an option for MDO P1 or Remote Help on E3, choose it. If it isn't, the older answer (add-on) is what the question expects.

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Requirement is threat detection/response<br/>across endpoint, identity, email, SaaS?"] -->|Yes, tenant is E3| A1["E5 Security add-on<br/>(cheaper than full E5)"]
    Q1 -->|No| Q2["Requirement is data protection,<br/>insider risk, or eDiscovery depth?"]
    Q2 -->|Yes, tenant is E3| A2["E5 Compliance add-on<br/>(or a narrower E5 Compliance split)"]
    Q2 -->|No| Q3["Requirement is risk-based CA<br/>or JIT admin roles only?"]
    Q3 -->|Yes| A3["Entra ID P2 standalone<br/>— license admins/high-risk users only"]
    Q3 -->|No| Q4["Requirement is Azure resource posture,<br/>SIEM, or AI-assisted SOC?"]
    Q4 -->|Yes| A4["Azure subscription billing —<br/>Defender for Cloud / Sentinel.<br/>No M365 SKU covers these.<br/>(Security Copilot: E5 allowance + overage)"]
    Q4 -->|No| A5["Fewer than 300 seats?<br/>Business Premium covers E3-class security"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| **Office 365 E5 vs. Microsoft 365 E5** | Office 365 E5 = productivity services + Defender for Office 365 P2 + advanced compliance. Microsoft 365 E5 = that **plus** Windows Enterprise and EMS E5 (Entra ID P2, Intune, Defender for Endpoint P2, Defender for Identity, Defender for Cloud Apps). A scenario needing endpoint or identity protection is **not** satisfied by Office 365 E5. |
| **Microsoft 365 E3 vs. E5** | E3 is prevention-and-baseline (P1 identity, Defender for Endpoint P1, manual labels). E5 adds detection/investigation depth (P2 identity, EDR, Defender for Identity/Cloud Apps, auto-labeling, insider risk). |
| **E5 uplift vs. E5 Security add-on** | Full uplift buys productivity extras (Power BI Pro, Teams Phone) alongside security. The add-on buys only the Defender suite + Entra ID P2 on existing E3 seats — the right answer when the requirement is purely security. |
| **Business Premium vs. Microsoft 365 E3** | Broadly comparable security posture for ≤300 seats, but Business Premium ships **Defender for Business** (simplified EDR, no Advanced Hunting) rather than Defender for Endpoint P1/P2, and has no E5 Security/Compliance add-on path at scale. |
| **Defender for Business vs. Defender for Endpoint P2** | Defender for Business is SMB-scoped: simplified onboarding and policies, no Advanced Hunting, no custom detection depth. P2 is the full EDR/TVM/hunting product the [[Microsoft Defender XDR]] architecture assumes. |
| **M365 E5 vs. [[Microsoft Defender for Cloud]]** | E5 protects *users, endpoints, and M365 data*. Defender for Cloud protects *Azure/AWS/GCP resources* and is billed on Azure. Neither substitutes for the other — a very common exam distractor. |
| **Sentinel "included in E5" vs. the E5 data grant** | Sentinel is never included. E5/A5/F5/G5 customers get a free daily ingestion allowance for specific M365 connectors; everything else is per-GB. |

---

## AZ-500 Review

AZ-500 largely assumes licenses already exist and focuses on configuring the control. It touches Entra ID P1/P2 tier boundaries but does not cover the Microsoft 365 SKU/add-on landscape, Office 365 vs. Microsoft 365, or the Azure-billed vs. M365-billed split — that framing is new here.

---

## What's New for SC-100

- Treat licensing as a **design constraint with alternatives**, not trivia — the exam's preferred answer is frequently the *narrowest* SKU that meets the requirement (add-on > uplift; standalone Entra ID P2 > E5 for an admins-only requirement).
- Know the Office 365 vs. Microsoft 365 boundary cold — it is the single most exploited distractor in this area.
- Know which security products **no** M365 license includes ([[Microsoft Defender for Cloud]], [[Microsoft Sentinel]], Defender for IoT, Entra Suite, Priva). [[Microsoft Security Copilot]] is now a partial exception — E5 includes an SCU allowance.
- Recognize mixed-tier licensing (E5 for admins/high-risk, E3 for the rest) as a legitimate architecture, subject to per-user licensing rules.

---

## Exam Tips

- "Tenant has Microsoft 365 E3, needs Defender for Identity / Defender for Cloud Apps / risk-based CA" → **E5 Security add-on**, not a full E5 uplift and not a standalone purchase of each product.
- "Tenant has Office 365 E5, needs endpoint detection and response" → Office 365 E5 does **not** include Defender for Endpoint. Add Microsoft 365 E5 / E5 Security or Defender for Endpoint P2 standalone.
- "Needs [[PIM]] for a handful of admins" → Entra ID P2 for those users, not E5 for the whole tenant.
- "Needs [[Identity Protection]] risk **policies** / risk-based Conditional Access, tenant has O365 E3 or Entra ID P1" → **add Entra ID P2** to existing licensing. P1 is under-licensed (it only shows *limited* risky-user/sign-in reports, no policies). Adding P2 is cheaper than uplifting to EMS E5 or M365 E5 just for that capability.
- "Needs Azure VM/SQL/storage protection" → Defender for Cloud plans on the Azure subscription — no M365 SKU answer is correct.
- "Insider Risk Management / Communication Compliance / eDiscovery Premium" → **E5 Compliance**, not E5 Security. The two add-ons are not interchangeable.
- Under 300 seats with a full-stack security ask → **Business Premium** is the intended answer, not E3+add-ons.

---

## Common Exam Confusion

- **Office 365 E5 vs. Microsoft 365 E5** — the former has no Windows, no Intune, no Entra ID P2, no endpoint/identity/CASB Defender products.
- **E5 Security vs. E5 Compliance** — threat protection (Defender + Entra ID P2) vs. data/insider risk ([[Purview]]). Scenarios name one requirement; only one add-on answers it.
- **Defender for Business vs. Defender for Endpoint** — SMB-simplified vs. full EDR with Advanced Hunting.
- **Defender for Endpoint Plan 1 vs. Plan 2** — prevention/ASR vs. EDR + hunting + TVM (mirrors the [[Securing Microsoft 365|Defender for Office 365]] Plan 1/Plan 2 split).
- **"We have E5, so we're covered for Azure"** — E5 covers users and M365 data; Azure resources need [[Microsoft Defender for Cloud]].
- **Entra ID P2 vs. [[Microsoft Entra ID Governance|Entra ID Governance]]** — P2 (in E5) already includes PIM, standard access reviews and access packages. **Lifecycle Workflows** and advanced governance features need Entra ID Governance, even on E5 (see [[Entra ID]]).
- **Entra ID P1 "shows risky users" vs. P2 risk policies** — P1 (and Free) expose only *limited* risky-users / risky-sign-ins reports with no risk detail or level; **risk policies and risk-based Conditional Access require P2**. "We can see risk on P1" is not the same as "we can act on it."

---

## Keywords

- Office 365 E1/E3/E5 vs. Microsoft 365 E3/E5
- Enterprise Mobility + Security (EMS) E3/E5
- Microsoft 365 E5 Security (Microsoft Defender Suite) / E5 Compliance (Microsoft Purview Suite)
- Business Premium, 300-seat cap, Defender for Business
- F1/F3 frontline, F5 Security, A3/A5, G3/G5
- Defender for Endpoint Plan 1 vs. Plan 2
- Sentinel benefit for M365 E5 (free data grant)
- "Azure subscription-billed, not M365-licensed"
- Per-user licensing, mixed-tier assignment
- "Minimize cost", "without upgrading", "already licensed", "additional licence"
- E5 Information Protection & Governance, E5 Insider Risk Management, E5 eDiscovery & Audit
- Defender Vulnerability Management add-on, 10-Year Audit Log Retention add-on
- Workload Identities Premium, Entra ID Governance, Entra Suite, Microsoft 365 E7
- External ID MAU billing, 50,000 MAU free
- AIP P1 / AIP P2, Azure ATP, MCAS, Office 365 ATP (legacy names)

---

## Related Services

- [[Licenses and Tiers]] — one-page simple version: every bundle and P1/P2, what's not in E5, and Azure product tiers
- [[Securing Microsoft 365]]
- [[Entra ID]]
- [[Microsoft Defender XDR]]
- [[Microsoft Defender for Cloud]]
- [[Microsoft Sentinel]]
- [[Purview]]
- [[Intune]]
- [[PIM]]
- [[Identity Protection]]
- [[SaaS Application Discovery and Control]]
- [[Securing Server and Client Endpoints]]
- [[Microsoft Security Copilot]]
- [[Securing Active Directory Domain Services (AD DS)]]
- [[Microsoft Defender for Identity]]
- [[Microsoft Defender for Endpoint]]
- [[Microsoft Defender for Office 365]]
- [[Microsoft Entra ID Governance]]
- [[Global Secure Access]]
- [[External Identities (B2B and B2C)]]
- [[Sensitivity Labels]]
- [[Purview Data Loss Prevention]]
- [[Purview Audit]]
- [[eDiscovery]]
- [[Insider Risk Management]]
- [[Microsoft 365 Customer Key]]
- [[Double Key Encryption (DKE)]]
- [[Attack Simulation Training]]
- [[Cloud Workload Protection (CWPP)]]
- [[Microsoft Agent 365]]
- [[Case Studies]]

---

## References

- [Microsoft 365 plans for business](https://www.microsoft.com/en-us/microsoft-365/enterprise/microsoft365-plans-and-pricing) — Microsoft
- [Microsoft 365 Enterprise service descriptions](https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-365-security-compliance-licensing-guidance) — Microsoft Learn
- [Defender for Endpoint Plan 1](https://learn.microsoft.com/en-us/defender-endpoint/defender-endpoint-plan-1) — Microsoft Learn
- [Microsoft Sentinel benefit for Microsoft 365 E5](https://learn.microsoft.com/en-us/azure/sentinel/billing) — Microsoft Learn
- [[Exam Objectives]]
- [Microsoft Defender service description](https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-defender-service-description) — Microsoft Learn
- [Microsoft Purview service description](https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-purview-service-description) — Microsoft Learn
- [Defender for Office 365 plans](https://learn.microsoft.com/en-us/defender-office-365/mdo-about) — Microsoft Learn
- [Entra ID Protection license requirements](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection) — Microsoft Learn
- [2026 Microsoft 365 packaging and pricing updates](https://www.microsoft.com/en-us/licensing/news/2026-m365-packaging-pricing-updates) — Microsoft
- [Compare Defender Vulnerability Management plans](https://learn.microsoft.com/en-us/defender-vulnerability-management/defender-vulnerability-management-capabilities) — Microsoft Learn
- [Audit log retention policies](https://learn.microsoft.com/purview/audit-log-retention-policies) — Microsoft Learn
- [DLP and Microsoft Teams](https://learn.microsoft.com/purview/dlp-microsoft-teams) — Microsoft Learn
- [Sentinel benefit for Microsoft 365 E7/E5/A5/F5/G5](https://azure.microsoft.com/en-us/pricing/offers/sentinel-microsoft-365-offer) — Microsoft
- [External ID billing model](https://learn.microsoft.com/en-gb/entra/external-id/external-identities-pricing) — Microsoft Learn
- [Microsoft 365 E7](https://www.microsoft.com/en-us/microsoft-365/enterprise/e7) — Microsoft

---

## Verification Flag

- **E5 Compliance and Defender for Cloud Apps**: older licensing guides list MDCA inside the E5 Compliance SKU for information-protection scenarios. Not confirmed against the current Purview Suite service description. Check before relying on it.
- **Cloud Discovery in Entra ID P1**: Entra ID P1 includes log-based app discovery (no controls). Confirm the current name and scope on the Defender for Cloud Apps licensing page.
- **Microsoft 365 E7 contents**: confirmed from the May 2026 GA announcement (E5 + Copilot + Entra Suite + Agent 365). Whether Intune Suite features beyond E5 are included is reported only by third parties.
