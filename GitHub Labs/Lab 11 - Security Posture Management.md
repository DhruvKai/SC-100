---
tags:
  - sc100
  - lab
type: lab
domain:
  - infrastructure
  - best-practices
source: https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/11-LAB_SC_100_Lab4_Ex1_SecureScore.md
---

# Lab 11 — Security Posture Management (Secure Score + Unified RBAC)

> [!IMPORTANT]
> - **Let a non-admin manage Secure Score actions for one area only** → **Defender XDR Unified RBAC custom role** (Security posture permissions) scoped to a **data source**, not an Entra Security Administrator.
> - **Custom role not taking effect** → **activate the workload** for Unified RBAC.
> - **Statuses:** **Resolved through third party** / **alternate mitigation** = points **awarded**. **Risk accepted** = **no** points.
> - **Exam trap:** **Risk accepted = no points.** Third party or alternate mitigation = points.

**Lab:** 40 min · Defender portal + Teams · [source](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/11-LAB_SC_100_Lab4_Ex1_SecureScore.md)

## Scenario

Contoso wants to raise Microsoft Secure Score by delegating recommended actions to **security ambassadors** (Joni Sherman), while controlling who sees posture data. A current issue: uninvited people are auto-admitted to Teams meetings.

---

## Questions

### Q1 (single answer)
Joni must view and update **Exposure Management** posture data and recommended actions, and nothing else. Least privilege?

- A. Entra **Security Administrator**
- B. Entra **Security Reader**
- C. Defender XDR **Unified RBAC custom role** with *Security posture → Exposure Management (manage)*, data source **Microsoft Security Exposure Management** only
- D. Entra **Global Reader**

### Q2 (single answer)
You created a Unified RBAC custom role with Defender for Endpoint permissions, but users still get their access from the old Defender for Endpoint roles. Why?

- A. Unified RBAC needs Entra ID P2
- B. The **Endpoints workload hasn't been activated** for Unified RBAC
- C. Custom roles take 24 hours
- D. You must delete the Entra roles first

### Q3 (hot area)
Set the status of each recommended action.

| Situation | Options |
| --- | --- |
| 1. The control is already met by a **non-Microsoft** product | To address / Planned / Risk accepted / Resolved through third party / Resolved through alternate mitigation |
| 2. The business **decides not to implement** the control and accepts the risk | (same) |
| 3. The control is met by a **different internal control** | (same) |

### Q4 (yes/no)
You share the action "Only invited users should be automatically admitted to Teams meetings" to a Teams channel.

| Statement | Yes | No |
| --- | --- | --- |
| 1. Every channel member can open the action in Secure Score. | | |
| 2. Only members with Secure Score permissions (such as Joni's custom role) can open and edit it. | | |
| 3. Sharing the action changes the Teams meeting policy. | | |

### Q5 (single answer)
Which score includes the **Teams meeting lobby** setting?

- A. Defender for Cloud secure score
- B. Microsoft Secure Score
- C. Compliance score
- D. Identity Secure Score in Entra only

---

## Solutions

### Q1 — **C. Unified RBAC custom role, scoped to the data source**
- Unified RBAC separates **permissions** (Security operations / **Security posture** / Authorization and settings) from **data sources** (Endpoints, Office 365, Identity, Cloud Apps, Exposure Management…).
- A is tenant-wide admin. B and D are read-only and too broad.
- See [[Microsoft Defender XDR]] and [[Microsoft Security Exposure Management]].

### Q2 — **B. Workload not activated**
- Until a workload (Endpoints, Email & collaboration, Identity, Cloud Apps…) is **activated**, its old permission model still applies. The lab notes that the Exposure Management source is active by default.

### Q3 — **1 Resolved through third party · 2 Risk accepted · 3 Resolved through alternate mitigation**
- Both "resolved" statuses **award points** on your assertion, so govern them. "Risk accepted" records the decision and awards no points.
- See [[Secure Score Mechanics]] and [[Secure Score Cheat Sheet]].

### Q4 — **No / Yes / No**
- The post is visible to everyone, but the data behind the link needs a role (the optional Task 5 shows Adele denied). Sharing **notifies**. It doesn't remediate.

### Q5 — **B. Microsoft Secure Score**
- Microsoft Secure Score covers Microsoft 365 and Defender workloads (identity, devices, apps, Teams/Exchange settings). Defender for Cloud secure score covers Azure, AWS and GCP resources.
- See [[Security Scoring Dashboards]].

---

## How to solve the lab

| Task | What you do | Architect's reason |
| --- | --- | --- |
| 1 | **Settings → Permissions → Microsoft Defender XDR → Roles → Create custom role** "SecureScore Manager" → *Security posture → Posture management → Exposure Management (manage)* → assign **Joni**, data source **Microsoft Security Exposure Management** only, untick "Include future data sources" | Least privilege by permission **and** data source |
| 2 | **Activate workloads** page: review | Custom roles only bite for activated workloads |
| 3 | **Exposure management → Secure Score → Recommended actions** → "Only invited users should be automatically admitted…" → **Share → Microsoft Teams** | Push work to the owner's channel |
| 4 | As Joni: open the link → **Edit status & action plan → Resolved through third party**, note "Currently secured" | Owner documents the decision |
| 5 | As Adele (no role): link opens, access denied | Proves the RBAC boundary |

## Lab gotchas

- "Resolved through third party" on a Teams lobby setting is just lab data. In reality that claim needs evidence, because it raises the score without changing risk.
- **Unticking "Include future data sources"** is the least-privilege detail. Leaving it on silently widens the role later.

## Related

- [[GitHub Labs]]
- [[Secure Score Mechanics]]
- [[Secure Score Cheat Sheet]]
- [[Microsoft Security Exposure Management]]
- [[Microsoft Defender XDR]]
- [[Security Scoring Dashboards]]
- [[Microsoft Entra Built-in Roles]]
