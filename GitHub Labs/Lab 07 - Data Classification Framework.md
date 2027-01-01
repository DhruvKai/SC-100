---
tags:
  - sc100
  - lab
type: lab
status: needs-verification
domain:
  - apps-data
source: https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/07-LAB_SC_100_Lab3_Ex2_Data%20classification%20framework.md
---

# Lab 07 — Data Classification Framework

> [!IMPORTANT]
> - **A pattern you can describe** (letters + digits + separators) → **custom sensitive information type (regex)**. **A list of exact known values** → **Exact Data Match (EDM)**. **A kind of document** (contracts, CVs) → **trainable classifier**. **A standard form** → **document fingerprinting**.
> - **"Keep for N years"** → **retention label** (not a sensitivity label). **Applied automatically by content** → **auto-apply policy**, which is an **E5** feature.
> - **"N years after the project ends"** → **event-based** retention, not "when created".
> - **Exam trap:** **Known exact values → EDM. A pattern → regex. A type of document → trainable classifier.** Don't mix them.

**Lab:** 40 min · Purview portal · [source](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/07-LAB_SC_100_Lab3_Ex2_Data%20classification%20framework.md)

## Scenario

Contoso is preparing for an ISO 27001 audit and introducing project IDs for construction projects, for example `PAR-1023-DA`, `BER-0822-AB`, `dui0522-in`: 3 letters, an optional separator, 4 digits, an optional separator, 2 letters. Regulation requires every document that contains a project ID to be retained for 5 years.

---

## Questions

### Q1 (hot area)
Choose the classifier for each requirement.

| Requirement | Options |
| --- | --- |
| 1. Detect project IDs by their format | Custom sensitive info type (regex) / Exact Data Match / Trainable classifier / Document fingerprinting |
| 2. Detect only the **2,000 project IDs that actually exist**, listed in the project database | Custom sensitive info type (regex) / Exact Data Match / Trainable classifier / Document fingerprinting |
| 3. Detect construction **contracts**, which vary in wording | Custom sensitive info type (regex) / Exact Data Match / Trainable classifier / Document fingerprinting |
| 4. Detect copies of the company's standard **site-inspection form** | Custom sensitive info type (regex) / Exact Data Match / Trainable classifier / Document fingerprinting |

### Q2 (single answer)
The regex also matches random strings in engineering drawings (false positives). How do you raise accuracy **without** missing real IDs?

- A. Add a **supporting element** (keyword list such as "project", "site") near the match and use that pattern for high confidence
- B. Lower the confidence level to low
- C. Require at least 10 instances per document
- D. Replace the SIT with a sensitivity label

### Q3 (hot area)
Documents must be kept for **5 years after the project is completed**, then reviewed by Legal before deletion.

| Setting | Options |
| --- | --- |
| Label type | Sensitivity label / Retention label / Retention policy |
| Start the retention period | When items were created / When items were last modified / Based on an event (project completed) |
| At the end | Delete automatically / Deactivate retention settings / Start a disposition review |

### Q4 (single answer)
Contoso has **Microsoft 365 E3**. What's the cheapest way to **auto-apply** the retention label based on the project ID SIT?

- A. Nothing. E3 includes auto-apply.
- B. Add Microsoft 365 E5 Information Protection & Governance (or E5 Compliance)
- C. Add Entra ID P2
- D. Add Defender for Office 365 Plan 2

### Q5 (yes/no)
| Statement | Yes | No |
| --- | --- | --- |
| 1. A document can have a sensitivity label and a retention label at the same time. | | |
| 2. A document can have two retention labels at the same time. | | |
| 3. An auto-apply retention policy labels all matching existing content within minutes. | | |

---

## Solutions

### Q1 — **1 Custom SIT (regex) · 2 EDM · 3 Trainable classifier · 4 Document fingerprinting**
- Regex finds anything that **looks like** an ID. EDM matches **real values** from your own data (precise, few false positives). Trainable classifiers learn **document types**. Fingerprinting matches a **template**.
- See [[Data Classification and Protection]].

### Q2 — **A. Supporting element**
- SIT patterns pair a **primary element** (the regex) with **supporting elements** (keywords within a proximity window). The combined pattern gets the high confidence level.
- B adds false positives. C misses documents with one ID. D is unrelated.

### Q3 — **Retention label · Based on an event · Start a disposition review**
- "After completion" is **event-based retention**: the clock starts when the event (project closed) is triggered. **Disposition review** gives Legal a human approval before deletion. That's Records management, an E5 feature.
- See [[Sensitivity Labels]] for the sensitivity vs. retention distinction.

### Q4 — **B. E5 IP&G or E5 Compliance**
- Auto-applying retention labels (by SIT, keywords or trainable classifier) is E5-level. E3 supports **manually** applied retention labels and retention policies.
- See [[Microsoft 365 Licensing]].

### Q5 — **Yes / No / No**
1. The two label families are independent.
2. Only **one retention label** per item.
3. Auto-apply policies can take **up to 7 days** to label content.

---

## How to solve the lab

| Task | What you do | Architect's reason |
| --- | --- | --- |
| 1 | **Information Protection → Classifiers → Sensitive info types → Create**: primary element regex `[a-zA-Z]{3}\W?[\d]{4}\W?[a-zA-Z]{2}`, high confidence | Turns a business rule (project ID) into a detectable object |
| 2 | **Data Lifecycle Management → Retention labels → Create**: retain **5 years**, from **when created**, then **deactivate retention settings** | Minimum keep period, with no forced deletion |
| 3 | **Label policies → Auto-apply a label**: content with the **custom SIT** (high confidence, 1+ instances), all locations, **static** scope → turn on | No user action needed, so the framework actually gets applied |

## Lab gotchas

- The label's **user description** says "five years following project completion", but the lab configures **when items were created**. The exam answer for "after completion" is **event-based** (Q3).
- The regex `\W?` also allows `*` and `#` separators (`sTr*1223-Se`, `BaR#0418-ag`), which is intentional in the sample data.
- "Deactivate retention settings" means the item **stays** after 5 years with no protection. If storage minimisation matters, choose delete or disposition review.

## Related

- [[GitHub Labs]]
- [[Lab 08 - Retention Policies]]
- [[Data Classification and Protection]]
- [[Sensitivity Labels]]
- [[Purview Data Loss Prevention]]
- [[Purview]]
- [[Compliance and Privacy]]

## Verification Flag

- **Event-based + auto-apply:** confirm that event-based retention labels can be auto-applied with SIT conditions in the current portal, and check any restrictions.
