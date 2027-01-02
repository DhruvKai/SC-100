---
tags:
  - sc100
  - case-study
type: index
aliases:
  - Case Study Index
  - Practice Case Studies
---

# Case Studies

> [!IMPORTANT]
> - **Original, exam-style practice cases.** None of them is a real exam question. Never add real exam content here: the candidate agreement forbids it.
> - **Each case has two pages.** The case and its questions are on one page, and the answer key is on a separate page.
> - **Read the questions before the case.** Reading time is the main thing that goes wrong in case studies.
> - **Exam trap:** half of the story decides nothing. The **Requirements** tab decides. And you **can't come back** to a case once you leave it.

## Purpose

Practise the SC-100 case study format, a long scenario followed by several questions, under time pressure. Each answer key shows which sentence in the case decided each answer.

---

## The Cases

| # | Case | Main topics | Questions | Points | Answer key |
| --- | --- | --- | --- | --- | --- |
| 1 | [[Case Study 1 - Halcyon Freight]] | Ransomware-proof backup, privileged access, AD DS, Sentinel ingestion, B2B, licensing | 11 | 17 | [[Case Study 1 - Answer Key]] |
| 2 | [[Case Study 2 - Meridian Health Partners]] | CAF, landing zones, Azure Policy, hub network, SSE / VPN replacement, PaaS private access, HIPAA compliance, WAF vs. CASR | 13 | 21 | [[Case Study 2 - Answer Key]] |
| 3 | [[Case Study 3 - Varenne Capital]] | Multicloud CSPM/CWPP, DevSecOps, APIs, AI security, Copilot oversharing, insider risk, RaMP, tenant restrictions | 12 | 17 | [[Case Study 3 - Answer Key]] |
| 4 | [[Case Study 4 - Kestrel Precision Components]] | Ransomware phases, OT (Defender for IoT, Purdue), Windows LAPS, endpoint hardening, co-management, Update Manager + Arc, Servers Plan 2, Exposure Management, incident response | 11 | 20 | [[Case Study 4 - Answer Key]] |
| 5 | [[Case Study 5 - Lindqvist Retail Group]] | Sentinel workspace design, MSSP via Lighthouse, unified SecOps in the Defender portal, NRT and TI rules, TAXII, data lake tier, playbooks, Sentinel roles, data benefits | 11 | 20 | [[Case Study 5 - Answer Key]] |
| 6 | [[Case Study 6 - Pellucid Insurance]] | Merger: cross-tenant sync, AD FS to PHS, PIM with authentication context, administrative units, Lifecycle Workflows, entitlement management, External ID, workload identities, ID Governance licensing | 10 | 17 | [[Case Study 6 - Answer Key]] |
| 7 | [[Case Study 7 - Orrery Biotherapeutics]] | DKE vs. Customer Key, endpoint DLP, Preservation Lock, Always Encrypted with enclaves, ledger, Managed HSM, Defender for Storage malware scanning, Purview vs. Defender CSPM discovery, confidential computing | 10 | 18 | [[Case Study 7 - Answer Key]] |
| 8 | [[Case Study 8 - Marlowe Smart Metering]] | Web apps and private access, containers and AKS, IoT devices, endpoints (BYOD, Android, servers), Foundry, GitHub plans and branch rules, immutable vault order | 12 | 23 | [[Case Study 8 - Answer Key]] |

**Short questions instead of a long case?** [[MCQ Practice]] has 45 original questions. Click to show an answer, click again to hide it.

**A full practice exam?** [[Exam MCQ Sets]] has three sets of 45 questions. Each set has its own short case study.

### Microsoft Learn interactive case studies

Official practice in the same format. Do them after the vault cases:

- [Modernizing identity and data security](https://learn.microsoft.com/training/modules/case-study-identity-data-security/)
- [Modernizing user access control and threat resilience](https://learn.microsoft.com/training/modules/case-study-access-control-threat-resilience/)
- [Securing endpoints and infrastructure](https://learn.microsoft.com/training/modules/case-study-endpoints-infrastructure/)
- [Securing apps and data](https://learn.microsoft.com/training/modules/case-study-apps-data/)

The official **GitHub labs** are hands-on exercises, not case studies. [[GitHub Labs]] rewrites them as exam questions.

**Start with Cases 8 and 4**: they match the top priorities in the [[Study Plan]]. Cases 1 and 2 cover ransomware-proof backup, CAF/WAF alignment, and network security with SSE. Case 4 repeats ransomware with OT and endpoints. Cases 5–7 add security operations, identity, compliance and data protection. **Case 8 covers server and client endpoints, IaaS, PaaS, containers, IoT and GitHub**, which the others barely touch.

**Answer keys for cases 4–8** explain every option: why the right answer is right, and for each wrong option, **why it looks right** and **why it still fails**. Read the "looks right" column even for questions you got right; it shows the trap you avoided.

---

## What the Real Case Study Section Looks Like

- A case study is a **separate section** of the exam. Once you finish a section, **you can't go back** to it.
- The scenario sits in **tabs** (Overview, Existing Environment, Requirements and so on). The tabs stay available on every question in the case.
- Question types: single answer, **"select two"** (each worth one point), **hot area** (pick an option per row) and **drag and drop**. Each box usually scores separately, so partial credit exists.
- Cases contain **deliberate noise**: facts that no question uses. Expect over half of the text to decide nothing.
- Requirements often **restate** the problem statements. The requirement wording is what the answer has to satisfy.

The cases here copy this layout. The **Tabs** line at the top of each case jumps between sections, like the exam's tabs.

---

## Reading Method: Questions First

Reading the whole case first is the slowest approach, because you read everything twice. Use this order instead:

1. **Skim the Overview** (30 seconds): industry, size, regulation, licences.
2. **Read every question stem**, not the options. Note the noun each one is about: *vault*, *Global Administrator*, *Patient Portal*, *pipeline*.
3. **Read Requirements fully.** That's where the answers are decided. Underline constraint words: *minimize cost*, *existing licences*, *without*, *must not*, *including Owners*, *before*.
4. **Answer each question.** Go into Existing Environment only to find the noun that question names. Look for the fact that rules out an option (for example, *LRS*, *proprietary TCP*, *foundational CSPM only*).
5. **Tiebreaker:** if two options both work, the **business requirement** (cost, licence, effort) decides.

**Watch for these words:**

| Word in the case | What it usually rules out |
| --- | --- |
| *including Owners* / *any user* | Anything based on RBAC, locks or PIM |
| *permanently* | PIM and eligible assignments |
| *before* (blocked before, identify before) | Detection after the fact |
| *prevent* / *never* | Detection-only products |
| *existing licences* / *minimize cost* | Upgrades and new SKUs |
| *minimize administrative effort* | Custom code, per-subscription assignments, manual agents |
| *single view* / *single solution* | Combining several tools |
| *without stored secret* / *no passwords* | Key Vault-only answers |

---

## How to Do a Case

1. Set a **25-minute** timer (30 for Case 8). Paper only, no notes.
2. Use the method above. Write your answers and a **confidence mark** (sure / guess) for each.
3. Open the answer key. Score each box as its own point.
4. For every miss **and every lucky guess**, copy the "Decided by" sentence into the [[Study Plan#Error Log|error log]] as the deciding word.
5. Read the **Signal vs. Noise** table. Count how many noise lines you spent time on.
6. Wait **at least a week** before redoing a case. A repeated case tests memory, not skill.

---

## Score Log

| Date | Case | Score | Time | Misses (Q#) | Lucky guesses (Q#) |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

Practice pass mark: **70%** per case. Aim for 80% on a first attempt before the exam.

---

## Writing New Cases

Keep new cases in the same format so the practice stays realistic:

- One case page and one answer key page, named `Case Study N - <Company>` and `Case Study N - Answer Key`
- Fictional company. Sections: Overview → Existing Environment → Problem Statements → Requirements → Questions
- **No wiki links on the case page** (the exam gives no hints). Put all links in the answer key.
- Each answer key has: quick answers table, "Decided by" quote, why each distractor is wrong, a reading lesson, revise links, and a Signal vs. Noise table
- Include at least one **licensing** question and at least one fact in Existing Environment that rules out a plausible option

---

## Related

- [[Order Questions Cheat Sheet]] (method and drills for "in sequence" questions)
- [[Study Plan]] (one timed case at the end of each study week; see *Answering Scenario Questions*)
- [[GitHub Labs]] (the 12 official labs as exam-style questions)
- [[Answering Design Questions]] (five steps for choosing between two good designs)
- [[CertCrush Ten Traps - Worked Examples]] and [[CertCrush Ten Rules - Worked Examples]] (one example for each)
- [[Microsoft 365 Licensing]] (licensing traps used in every case)
- [[Azure Policy Scope]] (where to assign a policy; Case 2, Question 4)
- [[Purview Data Loss Prevention]] (block with override; Case 2, Question 11)
- [[Architecture Decisions]] · [[Corrected Facts]] · [[Exam Objectives]]
- [[Frameworks Cheat Sheet]] · [[Defender Cheat Sheet]]
