---
tags:
  - sc100
type: concept
domain:
  - best-practices
aliases:
  - RaMP
  - Rapid Modernization Plan
  - Zero Trust RaMP
---

# Rapid Modernization Plan (RaMP)

> [!IMPORTANT]
> - **RaMP = "what do we do first?"** It's a checklist of quick wins, not a design and not a product.
> - **There are two.** The **Zero Trust RaMP** covers the whole organization: user access, **data, compliance and governance**, and **modernizing security operations**. The **privileged access RaMP** covers admin accounts only.
> - The words next to "RaMP" tell you which: *data, governance, modernize* → Zero Trust. *Admins, PIM, workstations* → privileged access.
> - **Exam trap:** First step for admin accounts is **emergency access accounts, then PIM**. Privileged workstations come **last**.

## Purpose

Microsoft's ordered, checklist-style plans for getting the **most important security improvements in place quickly**.

## Memory Hooks

| If the question says… | Think |
| --- | --- |
| "Data, compliance and governance" as a modernization initiative | **Zero Trust RaMP** |
| "Rapidly modernize", "quick wins", "key layers of protection, quickly" | **RaMP** |
| "Checklist", "project plan with owners", "initiatives" instead of technology pillars | **Zero Trust RaMP** |
| "Modernize security operations: streamline response, unify visibility, reduce manual effort" | **Zero Trust RaMP** |
| "Ransomware recovery readiness" as a top priority | **Zero Trust RaMP**, data/compliance/governance initiative |
| "What first for privileged accounts?" | **Privileged access RaMP**: emergency accounts, then PIM |
| "Rapidly modernize your **security posture**", and RaMP isn't an option | **[[Zero Trust]] adoption framework**, first business scenario |

**Not this one:** a target design for admin access (Enterprise Access Model), a score (MCSB), diagrams (MCRA).

---

## Two Plans, One Name

| | **Zero Trust RaMP** | **Privileged access RaMP** |
| --- | --- | --- |
| Scope | Whole organization | Admin accounts |
| Organized by | Initiatives | 11 ordered steps |
| Status on Learn | **Removed.** Its address now opens other Zero Trust pages. Practice questions still use it. | Current |
| Replaced by | Zero Trust adoption framework, scenario "Rapidly modernize your security posture" | — |

### Zero Trust RaMP initiatives

> [!TIP]
> Three top priorities: **people, data, SOC**. Two as needed: **factory (OT), datacenter**.

| Priority | Initiative | What it covers |
| --- | --- | --- |
| **Top** | **User access and productivity** | Explicitly validate trust for every access request: identities, endpoints, apps, network |
| **Top** | **Data, compliance, and governance** | **Ransomware recovery readiness**, and data protection: know your data, protect it, prevent loss, least privilege |
| **Top** | **Modernize security operations** | Streamline response, unify visibility, reduce manual effort |
| As needed | OT and industrial IoT | Discover, protect, monitor |
| As needed | Datacenter and DevOps security | Security hygiene, reduce legacy risk, DevOps integration, microsegmentation |

> **Trap:** "governance" alone isn't enough. Governing **Azure adoption** with policy → [[Cloud Adoption Framework (CAF)|CAF]] Govern. Governing **data** with a product → [[Purview]]. Data and governance as part of a **rapid modernization plan** → Zero Trust RaMP.

---

## Why Architects Choose It

- It answers "**what do we do first?**", where [[Zero Trust]] gives principles and the enterprise access model gives the target design ([[Privileged Access Tier Models]]).
- It names owners and steps, so the work can be assigned and tracked.
- The privileged access plan **stops new risk from building up first**, then cleans up what is already there.

---

## When to Use

- An organization needs visible security improvements quickly, in a sensible order.
- An organization has standing admin privilege and needs an ordered plan.
- Phase 2 of the ransomware plan, limiting the damage through privileged access ([[Ransomware Resiliency and BCDR]]).
- Hardening after an incident ([[Microsoft Incident Response (DART)]]).

## When NOT to Use

- Target design for admin access → enterprise access model ([[Privileged Access Tier Models]]).
- Long-term modernization across business, security and technology roles → [[Security Adoption Framework (SAF)]].
- Capability map → [[Microsoft Cybersecurity Reference Architectures (MCRA)]].
- Scored control baseline → [[Microsoft Cloud Security Benchmark (MCSB)]].
- Azure adoption and landing zones → [[Cloud Adoption Framework (CAF)]].

---

## Privileged Access RaMP: The Roadmap, in Order

> [!TIP]
> Remember it as: **keep a spare key → stop permanent admins → find them all → split their accounts → watch for attacks → strengthen sign-in → give them clean workstations**.

| # | Step | Group |
| --- | --- | --- |
| 1 | **Emergency access accounts** | Separate and manage privileged accounts |
| 2 | **Enable [[PIM]]** | Separate and manage privileged accounts |
| 3 | Identify and categorize privileged accounts (Entra ID) | Separate and manage privileged accounts |
| 4 | Separate accounts for on-premises AD admins | Separate and manage privileged accounts |
| 5 | **[[Microsoft Defender for Identity]]** | Separate and manage privileged accounts |
| 6 | Self-service password reset and combined registration | Improve credential management |
| 7 | **Require MFA / passwordless** for privileged users | Improve credential management |
| 8 | Block legacy authentication for privileged users | Improve credential management |
| 9 | Application consent process (disable end-user consent) | Improve credential management |
| 10 | Clean up account and sign-in risks | Improve credential management |
| 11 | **Admin workstations** (privileged access workstations) | Initial deployment |

```
Break-glass accounts → PIM → find the admins → split AD admin accounts → detect identity attacks
  → strengthen credentials (MFA, no legacy auth, consent) → admin workstations
```

- There are **no 30/90-day stages** on the current page. The "90 days" it mentions are review intervals.
- The wider privileged access strategy also secures **accounts, devices, intermediaries and interfaces**, each with its own Learn page.

---

## Comparison

| Compare | Difference |
| --- | --- |
| **RaMP vs. enterprise access model** | The order of work vs. the target design (control, management and data/workload planes). |
| **RaMP vs. [[Zero Trust]]** | Ordered steps to get there vs. the principles behind them. |
| **RaMP vs. [[Microsoft Cybersecurity Reference Architectures (MCRA)\|MCRA]]** | Plan of action vs. capability picture. |
| **RaMP vs. [[Security Adoption Framework (SAF)\|SAF]]** | Quick wins vs. the long-term operating model for all security work. |
| **RaMP vs. [[Cloud Adoption Framework (CAF)\|CAF]] Manage "RAMP"** | Security quick wins vs. Ready, Administer, Monitor, Protect (cloud operations). Same letters, unrelated. |

---

## AZ-500 Overlap

You know how to configure PIM, MFA and Conditional Access. SC-100 asks for the **order** and the reason behind it.

## What's New in SC-100

- Recommend a sequence, not a single control.
- Place the privileged access RaMP inside the privileged access strategy and the ransomware plan.

---

## Exam Tips

- "Quickly reduce risk from admin accounts, what first?" → **emergency access accounts, then PIM**. Workstations come last.
- "Roadmap to adopt the enterprise access model" → **RaMP**.
- "Design that stops lower-privileged systems controlling higher ones" → enterprise access model, **not** RaMP.
- "Measure posture" → Secure Score or MCSB, **not** RaMP.

## Common Exam Confusion

- **Zero Trust RaMP vs. privileged access RaMP**: whole organization vs. admin accounts. See Two Plans, One Name.
- **RaMP vs. Zero Trust adoption framework**: the older quick-win checklists vs. the current lifecycle (define strategy, plan, ready, adopt, govern and manage). The current exam outline names the adoption framework.
- **RaMP vs. CAF RAMP**: see Comparison.

---

## Keywords

- Rapid Modernization Plan, RaMP, quick wins
- Zero Trust RaMP: user access and productivity; data, compliance, and governance; modernize security operations
- Privileged access roadmap
- Emergency access (break-glass) accounts
- Separate admin accounts, PIM, Defender for Identity
- MFA / passwordless for admins, block legacy authentication, application consent
- Privileged access workstations
- Accounts, devices, intermediaries, interfaces

---

## Related Services

- [[Order Questions Cheat Sheet]] — "in sequence" questions, with drills
- [[Securing Privileged Access]]
- [[Privileged Account Hardening]] — Microsoft's staged admin-hardening plan (24–48 h → 6 months+)
- [[Privileged Access Tier Models]]
- [[PIM]]
- [[Microsoft Defender for Identity]]
- [[Conditional Access]]
- [[Zero Trust]]
- [[Security Adoption Framework (SAF)]]
- [[Microsoft Cybersecurity Reference Architectures (MCRA)]]
- [[Cloud Adoption Framework (CAF)]]
- [[Microsoft Cloud Security Benchmark (MCSB)]]
- [[Ransomware Resiliency and BCDR]]
- [[Microsoft Incident Response (DART)]]
- [[Frameworks Cheat Sheet]]

---

## References

- [Security rapid modernization plan](https://learn.microsoft.com/en-us/security/privileged-access-workstations/security-rapid-modernization-plan) — Microsoft Learn
- [Zero Trust Rapid Modernization Plan](https://web.archive.org/web/20250113215221/https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-ramp-overview) — archived copy of the removed Learn page
- [Securing privileged access overview](https://learn.microsoft.com/en-us/security/privileged-access-workstations/overview) — Microsoft Learn
- [Enterprise access model](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-access-model) — Microsoft Learn
- [Zero Trust adoption framework](https://learn.microsoft.com/en-us/security/zero-trust/adopt/zero-trust-adoption-overview) — Microsoft Learn
- [[Exam Objectives]]
