---
tags:
  - sc100
type: service
domain:
  - ops-identity-compliance
aliases:
  - Purview Insider Risk Management
  - Microsoft Purview Insider Risk Management
  - Adaptive Protection
---

# Microsoft Purview Insider Risk Management

> [!IMPORTANT]
> - **Watches for trusted people taking or leaking data**, on purpose or by accident.
> - **Employee misuses data → Insider Risk. Stolen account → Entra ID Protection and Defender.**
> - **Names are hidden by default**, so reviewers see the behaviour before the person.

## Purpose

A Microsoft Purview solution that joins signals about a user's activity to find possible data theft, leaks and policy violations.

---

## How It Flows

```
Policy (template) → alert → triage → case → act, or escalate to eDiscovery
```

**Templates to recognize:** data theft by departing users, data leaks, data leaks by priority or risky users, security policy violations, risky AI usage, risky agents.

**Departing users** work best with an **HR connector** that brings in resignation dates.

## Adaptive Protection

The risk level changes what happens to the user automatically:

| Uses the level | Effect |
| --- | --- |
| **[[Purview Data Loss Prevention]]** | Stricter rules for elevated-risk users |
| **[[Conditional Access]]** (preview) | Block or limit access to apps |
| **Data lifecycle** (preview) | Deleted files are kept for 120 days |

Levels: **elevated, moderate, minor**. These aren't the same as alert severity.

---

## Why Architects Choose It

- DLP sees one action. This sees the pattern: downloads, renames, then copies to USB in the week after resigning.
- Privacy by design: hidden names, limited roles, audit logs.
- Protection tightens for the few risky users, not for everybody.

## When to Use

- People leaving the company with data.
- Accidental or repeated leaks of confidential files.
- Risky use of AI tools.

## When NOT to Use

- Outside attackers or malware → [[Microsoft Defender XDR]].
- Harassment or misconduct in messages → Communication Compliance ([[Purview]]).
- Blocking a single risky share → [[Purview Data Loss Prevention]].

---

## Exam Tips

- "Resigned", "departing employee", "HR data" → **Insider Risk Management**.
- "Protect user privacy during the review" → **pseudonymized** by default.
- "Automatically tighten DLP for risky users" → **Adaptive Protection**.
- "Move the case to the legal team" → escalate to **[[eDiscovery]] (Premium)**.
- Usually a **Microsoft 365 E5** or Purview Suite feature.

## AZ-500 Overlap

Not in AZ-500.

## What's New in SC-100

- The outline asks for protection against **insider**, external and supply chain attacks. This is the insider part.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Insider Risk vs. DLP** | A person over time vs. one action now. |
| **Insider Risk vs. [[Identity Protection]]** | The **right person** doing wrong things vs. the **wrong person** using the account. |
| **Insider Risk vs. Communication Compliance** | What people do with **data** vs. what they **write** in messages. |
| **Insider Risk vs. Sentinel UEBA** | Ready-made, data-focused, privacy controls vs. any log source, for hunting threats. |
| **Insider risk level vs. alert severity** | Drives Adaptive Protection vs. helps analysts sort alerts. |

---

## Keywords

- Departing employee, data theft, data leak, HR connector
- Pseudonymization, risk level, Adaptive Protection

---

## Related Services

- [[Purview]]
- [[Purview Data Loss Prevention]]
- [[eDiscovery]]
- [[Conditional Access]]
- [[Identity Protection]]
- [[Data Classification and Protection]]
- [[Compliance and Privacy]]
- [[Microsoft 365 Licensing]]

---

## References

- [Insider Risk Management](https://learn.microsoft.com/en-us/purview/insider-risk-management) — Microsoft Learn
- [Adaptive Protection](https://learn.microsoft.com/en-us/purview/insider-risk-management-adaptive-protection) — Microsoft Learn
- [[Exam Objectives]]
