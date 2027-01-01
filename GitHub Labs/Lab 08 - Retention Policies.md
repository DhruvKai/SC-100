---
tags:
  - sc100
  - lab
type: lab
domain:
  - apps-data
source: https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/08-LAB_SC_100_Lab3_Ex3_Retention_policies.md
---

# Lab 08 — Retention Policies

> [!IMPORTANT]
> - **Retention policy** = whole **location** (all mailboxes, all sites), baseline. **Retention label** = **item-level** exception, can be auto-applied, and can declare a **record**.
> - **Principles of retention:** retention **beats** deletion → **longest** retention wins → **explicit** (label) beats implicit (policy) for deletion → **shortest** deletion period wins.
> - **"Must keep 11 years"** → label **"Retain items for 11 years, then delete"**. A label set to **"Enforce actions after a specific period"** only deletes and **doesn't retain**.
> - **Exam trap:** **Deleting after 11 years isn't keeping for 11 years.** Only "retain, then delete" does both.

**Lab:** 40 min · PowerShell + Purview portal · [source](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/08-LAB_SC_100_Lab3_Ex3_Retention_policies.md)

## Scenario

German law changed: **financial documents** must be kept **11 years** (was 10). **Business correspondence** needs only **5 years** (was 7). Contoso's single 7-year policy over-retains, which drives storage cost. You must meet the law while keeping less unnecessary data.

---

## Questions

### Q1 (single answer)
You need a **baseline**: all Exchange mailboxes, SharePoint sites, OneDrive accounts and Microsoft 365 groups keep content for at least 5 years. What should you create?

- A. A retention label published to all users
- B. An org-wide **retention policy** covering those locations
- C. A DLP policy
- D. A sensitivity label with encryption

### Q2 (single answer)
Documents with **German financial data** must be kept **11 years**, must not be permanently deletable before then, and should be removed afterwards. Which retention label setting do you choose?

- A. Retain items forever or for a specific period: **11 years**, then **delete automatically**
- B. Enforce actions after a specific period: **delete after 11 years**
- C. Just label items
- D. Retain items for 10 years, then do nothing

### Q3 (single answer)
A OneDrive file falls under the org-wide policy (**retain 5 years, then do nothing**) and also carries the label (**retain 11 years, then delete**). What happens?

- A. Kept 5 years, then deleted
- B. Kept 11 years, then deleted by the label
- C. Kept forever
- D. A conflict error blocks both

### Q4 (hot area)
| Need | Options |
| --- | --- |
| 1. List all **retention labels** with action and duration in one table | `Get-ComplianceTag` / `Get-RetentionCompliancePolicy` / `Get-DlpCompliancePolicy` |
| 2. List all **retention policies** | `Get-ComplianceTag` / `Get-RetentionCompliancePolicy` / `Get-DlpCompliancePolicy` |
| 3. Connect to the session these cmdlets need | `Connect-ExchangeOnline` / `Connect-IPPSSession` / `Connect-MgGraph` |

### Q5 (yes/no)
| Statement | Yes | No |
| --- | --- | --- |
| 1. "Do nothing" at the end of a retention period deletes the content. | | |
| 2. While a retention policy applies, a user who deletes an email can't permanently purge it before the period ends. | | |
| 3. Retention labels can be applied to individual Teams chat messages. | | |

### Q6 (single answer)
Audit documents must become **unchangeable and undeletable** for the retention period, even by admins, as regulation requires. What do you use?

- A. Retention policy with "retain forever"
- B. Retention label that marks items as a **regulatory record**
- C. Sensitivity label with "Do not forward"
- D. Litigation hold

---

## Solutions

### Q1 — **B. Retention policy**
- Policies apply to **whole locations** with no user action, which makes them the baseline tool. Labels are for item-level differences.

### Q2 — **A. Retain 11 years, then delete**
- "Retain … then delete" both **protects** (preservation) and **cleans up**.
- B ("Enforce actions after a specific period") is a **deletion-only** label: users can still delete before 11 years. C retains nothing. D is the old law and never deletes.

### Q3 — **B. Kept 11 years, then deleted by the label**
- **Longest retention wins** (11 years over 5). For deletion, the **explicit label** beats the implicit policy, so the label's delete action runs at year 11.

### Q4 — **1 `Get-ComplianceTag` · 2 `Get-RetentionCompliancePolicy` · 3 `Connect-IPPSSession`**
- Retention labels are "compliance tags" in PowerShell. Security & Compliance PowerShell uses `Connect-IPPSSession` (from the ExchangeOnlineManagement module).

### Q5 — **No / Yes / No**
1. "Do nothing" ends protection. The item **stays** until someone deletes it.
2. Deleted content is preserved (Recoverable Items in mailboxes, the Preservation Hold library in sites) until the period ends.
3. Teams **messages** support retention **policies**, not labels. Microsoft recommends separate retention policies for Teams locations.

### Q6 — **B. Regulatory record**
- Record and regulatory-record labels lock the item. Regulatory records can't even be unlabelled by admins. A retains but allows edits. D is for legal cases, not standard retention.
- See [[eDiscovery]] for holds vs. retention.

---

## How to solve the lab

| Task | What you do | Architect's reason |
| --- | --- | --- |
| 1 | `Install-Module ExchangeOnlineManagement` → `Connect-IPPSSession` → `Get-ComplianceTag \| Format-Table Name,Priority,RetentionAction,RetentionDuration,Workload` | Audit current state in one view, which the portal can't do |
| 2 | **Data Lifecycle Management → Retention policies → New**: *General retention policy*, static, Exchange + SharePoint + OneDrive + M365 Groups, **retain 5 years** from creation, **do nothing** | Legal minimum baseline |
| 3 | **Retention labels → Create**: *German financial data* → **auto-apply** to content with the **Germany Financial Data** SIT, same locations | Item-level exception for the 11-year class |

## Lab gotchas

- **The lab uses 10 years**, but the scenario says the law is now **11**. Always configure what the requirement says.
- **The lab picks "Enforce actions after a specific period"**, which is deletion-only. For "must retain", choose **"Retain items… then delete"** (Q2).
- The baseline uses **"do nothing"**, which doesn't reduce storage. If the goal is to cut over-retention, add a delete action where the law allows it.
- Auto-applying the label needs **E5 / E5 Compliance / E5 IP&G**. See [[Microsoft 365 Licensing]].

## Related

- [[GitHub Labs]]
- [[Lab 07 - Data Classification Framework]]
- [[Compliance and Privacy]]
- [[eDiscovery]]
- [[Purview]]
- [[Data Classification and Protection]]
- [[Insider Risk Management]]
