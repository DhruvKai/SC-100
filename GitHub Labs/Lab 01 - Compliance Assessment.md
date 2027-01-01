---
tags:
  - sc100
  - lab
type: lab
domain:
  - ops-identity-compliance
source: https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/01-LAB_SC_100_Lab3_Ex1_Compliance_Assessment.md
---

# Lab 01 — Compliance Assessment

> [!IMPORTANT]
> - **Regulation + Microsoft 365 + "assign remediation to staff"** → **Purview Compliance Manager** (assessment → improvement actions → assign).
> - **Regulation + Azure/AWS/GCP resources** → **Defender for Cloud regulatory compliance**.
> - **Assigning an action doesn't grant access.** The engineer also needs access to the assessment, for example as an **Assessor**.
> - **Exam trap:** Assigning the action isn't enough. The person also needs a **role on that assessment**.

**Lab:** 25 min · Purview portal · [source](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/01-LAB_SC_100_Lab3_Ex1_Compliance_Assessment.md)

## Scenario

Contoso needs ISO/IEC 27001 certification because customers demand it. As the architect, you must measure how far the Microsoft 365 environment is from the standard, and hand remediation work to a technical engineer (Nestor) who should see and work only on what is assigned.

---

## Questions

### Q1 (single answer)
Contoso needs to measure the compliance of its **Microsoft 365** tenant against ISO/IEC 27001:2022 and track remediation tasks per owner. What should you use?

- A. The Microsoft Defender for Cloud regulatory compliance dashboard
- B. Microsoft Purview Compliance Manager
- C. Azure Policy with a built-in ISO 27001 initiative
- D. Microsoft Secure Score

### Q2 (hot area)
Select the tool for each requirement.

| Requirement | Options |
| --- | --- |
| 1. ISO 27001 posture of Exchange Online, SharePoint and Teams settings | Compliance Manager / Defender for Cloud regulatory compliance / Azure Policy |
| 2. ISO 27001 posture of Azure VMs, storage accounts and AWS EC2 | Compliance Manager / Defender for Cloud regulatory compliance / Azure Policy |
| 3. Deny deployment of Azure resources that break a control | Compliance Manager / Defender for Cloud regulatory compliance / Azure Policy |

### Q3 (single answer)
Nestor must update implementation status and upload evidence for improvement actions in **the ISO 27001 assessment only**. What should you grant? The solution must follow least privilege.

- A. The Compliance Administrator role in Microsoft Purview
- B. The Compliance Manager Administrators role group
- C. Assessor access on that assessment only
- D. The Global Reader role in Microsoft Entra ID

### Q4 (yes/no)
| Statement | Yes | No |
| --- | --- | --- |
| 1. Creating an ISO 27001 assessment makes the tenant ISO 27001 compliant. | | |
| 2. Assigning an improvement action to a user is enough for them to open and update it. | | |
| 3. Microsoft-managed actions contribute to the compliance score without customer work. | | |

### Q5 (single answer)
The CISO wants **one number** showing progress against regulatory obligations for Microsoft 365 data. What should you report?

- A. Microsoft Secure Score
- B. Compliance score in Compliance Manager
- C. Defender for Cloud secure score
- D. Exposure score in Defender Vulnerability Management

---

## Solutions

### Q1 — **B. Compliance Manager**
- Compliance Manager has regulation templates (ISO 27001, NIST, GDPR…), **improvement actions** with points, and **assignment** to users. That covers both halves of the requirement.
- A is the Azure/multicloud **resource** view. D measures security configuration, not a regulation. C enforces Azure resources only.
- **Decided by:** "Microsoft 365" + "remediation tasks per owner".

### Q2 — **1 Compliance Manager · 2 Defender for Cloud regulatory compliance · 3 Azure Policy**
- Compliance Manager covers Microsoft 365 controls, while Defender for Cloud **assesses** cloud resources against standards. Azure Policy is the only one that **enforces** (Deny).
- See [[Purview Compliance Manager]], [[Assigning Regulatory Compliance Standards]] and [[Azure Policy]].

### Q3 — **C. Assessor access on that assessment**
- Compliance Manager supports **per-assessment access** (the lab uses *Manage user access → Assessor*). It's narrower than a tenant-wide Purview role.
- A and B are tenant-wide and too broad. D is read-only and can't update status.
- **Decided by:** "that assessment only" + "least privilege".

### Q4 — **No / No / Yes**
1. An assessment **measures** compliance. It doesn't change anything.
2. The lab grants access in a separate step (Task 3). Assignment only sets the owner.
3. Microsoft-managed actions are implemented and tested by Microsoft and scored automatically. Customer-managed actions are your work.

### Q5 — **B. Compliance score**
- Compliance score is the regulatory progress number. Secure Score is security configuration. Defender for Cloud secure score is Azure resource posture.
- Compare [[Secure Score Mechanics]] and [[Security Scoring Dashboards]].

---

## How to solve the lab

| Task | What you do | Architect's reason |
| --- | --- | --- |
| 1. Create assessment | Purview → **Compliance Manager → Assessments → Add assessment** → regulation *ISO/IEC 27001:2022* → service *Microsoft 365* | A regulation template becomes a measurable gap list |
| 2. Assign actions | Assessment → **Your improvement actions** → filter *Control family = Physical controls* → select all → **Assign to user** (Nestor) | Ownership: every gap gets a named engineer |
| 3. Grant access | Assessment → **Manage user access → Assessor → Add assessors** (Nestor) | Least privilege: access to this assessment only |

## Lab gotchas

- The lab text says "ISO-27011" in one place. That's a typo for **27001**.
- "Physical controls" actions are mostly **Microsoft-managed** for cloud services, which is a good reminder of the [[Shared Responsibility Model]].

## Related

- [[GitHub Labs]]
- [[Purview Compliance Manager]]
- [[Assigning Regulatory Compliance Standards]]
- [[Compliance and Privacy]]
- [[Microsoft Defender for Cloud]]
- [[Purview]]
