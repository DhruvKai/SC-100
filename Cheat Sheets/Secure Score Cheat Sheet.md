---
tags:
  - sc100
type: cheat-sheet
domain:
  - infrastructure
aliases:
  - Secure Score simplified
  - Secure Score vs recommendations
status: needs-verification
---

# Secure Score Cheat Sheet (Simplified)

> **In plain English:**
> - **Recommendations** = the **to-do list**: "this storage account allows public access, fix it like this."
> - **Secure Score** = the **grade** that to-do list adds up to: "you're at 62%."
> - There are **several** "secure scores". The exam tests whether you pick the one for the right **thing** (Azure resources vs. Microsoft 365 / identity) and the right **portal**.

Deep dives: [[Secure Score Mechanics]] (the maths) · [[Security Scoring Dashboards]] (which score for which audience) · [[Defender for Cloud Recommendations]] (the to-do list).

---

## 1. Recommendations vs. Secure Score: Which Is the Answer?

| If the question asks you to… | Answer |
| --- | --- |
| **Find / list** misconfigured or unhealthy resources | **Defender for Cloud recommendations** |
| Get **remediation steps** / **Quick fix** for a resource | **Recommendations** |
| **Assign an owner and due date** to fix an issue | **Recommendations → governance rules** |
| **Exempt** a resource that's handled another way | **Recommendations → exemption** |
| Know **what to fix first** for the biggest improvement | **Recommendations**, sorted by **risk level** / potential score increase |
| **Measure** overall posture as **one number** | **Secure Score** |
| **Track improvement over time** / show a trend to management | **Secure Score** |
| **Compare** subscriptions, or set a **target** ("reach 80%") | **Secure Score** |
| Report a **KPI** for cloud security hygiene | **Secure Score** |
| Show compliance with **ISO 27001 / PCI / NIST** | Neither → **Regulatory compliance dashboard** — [[Assigning Regulatory Compliance Standards]] |
| Respond to an **active attack / threat** | Neither → **Security alerts** (Defender plans) / [[Microsoft Sentinel]] |
| Show how an attacker could **chain** misconfigs to a crown-jewel resource | Neither → **Attack path analysis** (Defender CSPM) — [[CSPM and CWPP]] |

**Rule of thumb:**
- Verbs **identify / remediate / fix / assign / exempt** → **recommendations**.
- Verbs **measure / track / report / compare / score / KPI** → **Secure Score**.

**How they connect:** recommendations are grouped into **security controls**. Fixing every recommendation in a control, for a resource, earns that control's points. Only **built-in MCSB** recommendations count. **Preview** recommendations **don't** count.

---

## 2. Which Secure Score? (the portal question)

| Score | Portal | Measures | Pick it when the question mentions… |
| --- | --- | --- | --- |
| **Defender for Cloud Secure Score** (classic) | **Azure portal** → Defender for Cloud | **Azure, AWS, GCP resources** (VMs, storage, SQL, networks) against **MCSB** | "Azure subscriptions", "cloud resources", "multicloud", "MCSB" |
| **Cloud Secure Score** (risk-based) | **Microsoft Defender portal** | The same cloud resources, but weighted by **risk level, asset risk factors and criticality** | "Defender portal" + cloud resources, "risk-based", "asset criticality" |
| **Microsoft Secure Score** | **Microsoft Defender portal** (security.microsoft.com) | **Identity, endpoints, M365 apps, SaaS**: Entra ID, Exchange, SharePoint, Teams, Defender for Endpoint / Identity / Office / Cloud Apps, Purview IP, plus Okta, Salesforce, GitHub… | "MFA", "Microsoft 365", "users", "devices", "email", "identity posture" |

Things that are **not** a Secure Score but get confused with it:

| Thing | Portal | Measures |
| --- | --- | --- |
| **Regulatory compliance dashboard** | Azure portal → Defender for Cloud | % compliant with a **named standard** (ISO 27001, PCI DSS…) for **cloud resources** |
| **Compliance Manager score** | Microsoft Purview portal | M365 / organisational compliance **improvement actions** — [[Purview Compliance Manager]] |
| **Azure Advisor score** | Azure portal → Advisor | Cost, reliability, performance, ops **and** security. Its **security** part comes **from Defender for Cloud** |
| **Sentinel** | — | **Has no score.** Any "Sentinel security score" answer is wrong |

```
What are you scoring?
  Azure / AWS / GCP resources
      Azure portal, MCSB, classic          → Defender for Cloud Secure Score
      Defender portal, risk-weighted       → Cloud Secure Score
  Users, MFA, devices, email, M365, SaaS   → Microsoft Secure Score (Defender portal)
  "% compliant with ISO / PCI / NIST"      → Regulatory compliance dashboard
  M365 regulation / process controls       → Purview Compliance Manager
  Cost + reliability + security together   → Azure Advisor score
```

---

## 3. Common Exam Misconceptions

| Misconception | Reality |
| --- | --- |
| "Secure Score tells me which resources to fix" | **Recommendations** do. The score is the summary. |
| "Microsoft Secure Score covers Azure VMs" | No. Azure/multicloud resources = **Defender for Cloud** score. Microsoft Secure Score = identity / M365 / endpoints / SaaS. |
| "Defender for Cloud Secure Score covers MFA for M365 users" | No. That's **Microsoft Secure Score**. |
| "Secure Score = compliance" | No. Score = **MCSB hygiene**. Compliance with a framework = **regulatory compliance dashboard**. |
| "Score dropped, so something got worse" | Often the **denominator** changed: a new subscription, a **preview recommendation went GA**, a new Defender plan, more resources. |
| "Fixing one recommendation raises the score" | Points come per **control**. The resource must pass **all** recommendations in that control. |
| "Preview recommendations lower my score" | Preview recommendations **don't count**. |
| "Exempting a resource is remediation" | Exemption removes it from the calculation. The score goes **up**, but the risk is **unchanged**. |
| "Combined score for many subscriptions = average of percentages" | It's **resource-weighted**. |
| "Classic score already uses risk prioritisation" | Learn: risk prioritisation **doesn't** affect the **classic** score. The risk-based one is the **Cloud Secure Score** in the Defender portal. |
| "Only Azure recommendations affect the score" | Since **30 June 2026**, **AWS and GCP** recommendations also count. |
| "'Risk accepted' gives points" (Microsoft Secure Score) | **No** points. "Resolved through third party / alternate mitigation" **do** give points. |
| "Need Security Administrator to edit Microsoft Secure Score" | **Exchange Admin** and **SharePoint Admin** can also read/write — [[Microsoft Entra Built-in Roles]]. |
| "Secure Score needs a paid Defender plan" | Secure Score and recommendations are in free **Foundational CSPM**. Attack paths and risk prioritisation need **Defender CSPM**. |

---

## 4. Ten-Second Decision

```
1. Is it Azure/AWS/GCP resources, or M365/identity/devices?   → picks the PRODUCT
2. Does it want a LIST to FIX, or a NUMBER to TRACK?           → recommendations vs. score
3. Does it name a STANDARD (ISO/PCI/NIST)?                     → regulatory compliance instead
4. Does it name a PORTAL?                                      → Azure portal = classic DfC score
                                                                 Defender portal = Microsoft Secure Score
                                                                 or the risk-based Cloud Secure Score
```

---

## Related

- [[Secure Score Mechanics]]
- [[Security Scoring Dashboards]]
- [[Defender for Cloud Recommendations]]
- [[Microsoft Defender for Cloud]]
- [[Security Posture Assessments]]
- [[Assigning Regulatory Compliance Standards]]
- [[CSPM and CWPP]]
- [[Microsoft Cloud Security Benchmark (MCSB)]]
- [[Purview Compliance Manager]]
- [[Microsoft Defender XDR]]

## References

- [Secure score in Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/secure-score-security-controls) — Microsoft Learn
- [Microsoft Secure Score](https://learn.microsoft.com/en-us/defender-xdr/microsoft-secure-score) — Microsoft Learn

## Verification Flag

- GA vs. preview status of the risk-based **Cloud Secure Score** wasn't stated on the Learn page (checked 2026-11-30).
- "Secure Score and recommendations are free in Foundational CSPM; attack paths and risk prioritisation need Defender CSPM" is from training knowledge. Re-check on the Defender for Cloud CSPM plan comparison page.
