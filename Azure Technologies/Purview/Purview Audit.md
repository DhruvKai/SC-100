---
tags:
  - sc100
type: service
domain:
  - ops-identity-compliance
aliases:
  - Microsoft Purview Audit
  - Audit (Standard)
  - Audit (Premium)
  - Unified audit log
---

# Microsoft Purview Audit

> [!IMPORTANT]
> - **The CCTV of Microsoft 365: who did what, and when.**
> - **Standard = 180 days. Premium = 1 year for the main services. Add-on = 10 years.**
> - **Audit shows actions. eDiscovery shows content.**
> - **Exam trap:** "What was **in** the email?" → **eDiscovery**. "Who **opened** it?" → **Audit**.

## Purpose

Records and searches user and admin activity across Microsoft 365 for investigations and compliance.

---

## Standard vs. Premium

| | **Standard** | **Premium** |
| --- | --- | --- |
| On by default | ✅ | ✅ for licensed users |
| Keeps records | **180 days** (90 before October 2023) | **1 year** for Entra ID, Exchange, SharePoint and OneDrive. 180 days for the rest, unless a policy says longer. |
| **Custom retention policies** | ❌ | ✅, up to 1 year |
| **10 years** | ❌ | ✅ with an extra add-on license |
| **Which mail was accessed** (`MailItemsAccessed`) | ✅, on by default for E3 and E5 | ✅ |
| **Intelligent insights** (the sensitivity label of the accessed mail, what users searched for) | ❌ | ✅ |
| Management Activity API | ✅ | ✅, more bandwidth |
| Needs | Most Microsoft 365 plans | **E5**, Purview Suite, or E5 eDiscovery and Audit add-on |

**The license belongs to the person who did the action**, not the person searching.

## Ways to Get the Records Out

| Need | Use |
| --- | --- |
| Investigate in the portal | Audit search |
| Script it | Audit Search Graph API, `Search-UnifiedAuditLog` |
| Keep longer or feed a SIEM | Microsoft Sentinel connector, or the Office 365 Management Activity API |

---

## Why Architects Choose It

- Breach investigations need to know **exactly which mail was accessed**. Standard records that. Premium keeps it longer and adds the sensitivity label and the searches.
- Long retention without building storage.
- Feeds [[Microsoft Sentinel]] for correlation with other logs.

## When to Use

- Investigating a compromised mailbox.
- Regulations that require activity records for years.
- Checking what an administrator changed in Microsoft 365.

## When NOT to Use

- Who changed an **Azure resource** → Activity log ([[Azure Security Logging]]).
- Who signed in → Entra sign-in logs.
- Finding the document or message itself → [[eDiscovery]].
- Real-time alerts → [[Microsoft Sentinel]] or [[Microsoft Defender XDR]].

---

## Exam Tips

- "Which emails did the attacker open?" → **Audit (Standard)** is enough (`MailItemsAccessed`). Older questions say Premium.
- "What did the attacker **search for**?" or "Keep the records for **a year**" → **Audit (Premium)**.
- "Keep audit logs for 10 years" → **Premium plus the 10-year add-on**.
- "Audit logs for 6 months, lowest cost" → **Standard**.
- "E3 user's records are gone after 180 days" → expected. One-year retention needs E5-level licensing for that user.

## AZ-500 Overlap

AZ-500 covers Azure Monitor and Entra logs. The Microsoft 365 log is new.

## What's New in SC-100

- The outline names Microsoft Purview Audit inside centralized logging.
- Know which log answers which question, then choose retention by license.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Purview Audit vs. [[eDiscovery]]** | Activity vs. content. |
| **Purview Audit vs. Azure Activity log** | Microsoft 365 actions vs. changes to Azure resources. |
| **Purview Audit vs. [[Microsoft Sentinel]]** | One platform's records vs. all logs joined, with detection. |
| **Standard vs. Premium** | 180 days vs. longer retention, retention policies, search records and sensitivity labels of accessed mail. Mail access itself is in **both**. |

---

## Keywords

- Unified audit log, 180 days, 1 year, 10 years
- Mail items accessed, audit retention policy, Management Activity API

---

## Related Services

- [[Insider Risk Management]] — reads user activity from the audit log
- [[REST APIs and Security Data Flows]] — Management Activity API next to the other paths to a SIEM
- [[Azure Security Logging]]
- [[Purview]]
- [[eDiscovery]]
- [[Microsoft Sentinel]]
- [[Security Operations]]
- [[Compliance and Privacy]]
- [[Microsoft 365 Licensing]]
- [[CertCrush Domain 2 - Operations, Identity and Compliance]] — which log goes where

---

## References

- [Auditing solutions in Microsoft Purview](https://learn.microsoft.com/en-us/purview/audit-solutions-overview) — Microsoft Learn
- [Audit log retention policies](https://learn.microsoft.com/en-us/purview/audit-log-retention-policies) — Microsoft Learn
- [Use MailItemsAccessed to investigate compromised accounts](https://learn.microsoft.com/en-us/purview/audit-log-investigate-accounts) — Microsoft Learn
- [[Exam Objectives]]
