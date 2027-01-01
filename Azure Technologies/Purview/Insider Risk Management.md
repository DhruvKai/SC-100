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
  - IRM
---

# Microsoft Purview Insider Risk Management

> [!IMPORTANT]
> - **Watches for trusted people taking or leaking data**, on purpose or by accident.
> - **Employee misuses data → Insider Risk. Stolen account → Entra ID Protection and Defender.**
> - **Names are hidden by default**, so reviewers see the behaviour before the person.
> - **Nothing is scored until a "triggering event" happens** (resignation date, high-severity DLP match, joining a risky group). Then the user's activity is watched against the policy.
> - **Exam trap:** A policy that catches nobody → the **triggering event** is missing, for example no HR connector.

> [!TIP]
> **Memory hook: "Trigger, Track, Triage, Treat."**
> - **Trigger**: something puts the user in scope (HR says they're leaving).
> - **Track**: their activity is scored (downloads, USB copies, uploads to personal cloud).
> - **Triage**: an analyst reviews the alert, names hidden.
> - **Treat**: open a case, send a notice, escalate to legal, or let Adaptive Protection tighten controls.

## Purpose

A Microsoft Purview solution that joins signals about a user's activity to find possible data theft, leaks and policy violations.

---

## How It's Done: Step by Step

```mermaid
flowchart LR
    Prep["1. Prerequisites<br/>licence, audit, roles"] --> Sig["2. Signals<br/>HR connector, devices,<br/>DLP, Defender for Endpoint"]
    Sig --> Set["3. Settings<br/>privacy, indicators,<br/>priority users"]
    Set --> Pol["4. Policy from template<br/>+ triggering event"]
    Pol --> Alert["5. Alert<br/>(risk score)"]
    Alert --> Triage["6. Triage<br/>confirm or dismiss"]
    Triage --> Case["7. Case<br/>investigate"]
    Case --> Act["8. Act<br/>notice, resolve,<br/>escalate to eDiscovery"]
    Pol -.-> AP["Adaptive Protection<br/>(DLP / CA / retention)"]
```

### 1. Prerequisites

| Item | What to do |
| --- | --- |
| **Licence** | Microsoft 365 **E5**, **E5 Compliance** or **E5 Insider Risk Management** add-on (see [[Microsoft 365 Licensing]]). Some indicators need **pay-as-you-go** billing |
| **Audit** | [[Purview Audit]] must be on (it is by default). IRM reads user activity from the audit log |
| **Roles** | Put people in the IRM **role groups** (below). Permissions can take ~30 minutes to apply |
| **Analytics scan** (optional, recommended) | Run the **insider risk analytics** scan first. It shows where risk exists in your tenant **before** you create policies, with no names |

**Role groups: separation of duties**

| Role group | Can do |
| --- | --- |
| **Insider Risk Management** | Everything (small teams) |
| **Insider Risk Management Admins** | Settings and policies |
| **Insider Risk Management Analysts** | Alerts, cases, notice templates. **No file content** |
| **Insider Risk Management Investigators** | Analysts' rights **plus file content** (Content Explorer) |
| **Insider Risk Management Auditors** | Read the IRM audit log |
| **Insider Risk Management Approvers** | Approve **forensic evidence** capture for specific users |

> [!TIP]
> **Analyst sees *that* something happened. Investigator sees *what* the file contained.** Least privilege: most reviewers are analysts.

### 2. Connect the Signals

| Signal | How | Needed for |
| --- | --- | --- |
| **Resignation / termination dates** | **HR connector** (CSV upload from the HR system) | **Data theft by departing users** |
| **Device activity** (USB copy, print, upload to personal cloud) | **Onboard devices** to Purview (same onboarding as [[Purview Data Loss Prevention\|Endpoint DLP]]) | Most leak templates |
| **Security policy violations** (disabling AV, installing unwanted software) | **[[Microsoft Defender for Endpoint]]** integration | Security policy violation templates |
| **DLP matches** | At least one **DLP policy** that raises **high-severity** alerts | **Data leaks** template (DLP match = the trigger) |
| **Risky user signals** | Communication Compliance, [[Identity Protection]] risk, physical badging, healthcare (EMR) connectors | Risky users, patient data templates |

### 3. Configure Settings (tenant-wide)

- **Privacy**: **pseudonymization on** (default). Reviewers see "AnonIS8-988" instead of a name until they need the name.
- **Policy indicators**: all **off by default**. Turn on the ones you need (Office, device, Defender for Endpoint, browsing, cloud apps, AI usage).
- **Intelligent detections**: thresholds, file types to ignore, **domains** (trusted vs. unallowed).
- **Priority user groups**: executives, admins, people with access to sensitive projects. Their activity scores higher.
- **Detection groups**: variants of indicators for different sets of users, to cut false positives.
- **Exclusions**: global exclusions for noise (system sites, file paths).

### 4. Create a Policy from a Template

Each policy = **template + users in scope + triggering event + indicators + thresholds**.

| Template | Triggering event | Prerequisite |
| --- | --- | --- |
| **Data theft by departing users** | Resignation / termination date (HR connector), or account deleted in Entra ID | HR connector (recommended) |
| **Data leaks** | **High-severity DLP alert** or a chosen indicator | DLP policy |
| **Data leaks by priority users** | Same, for priority groups | Priority user groups |
| **Data leaks by risky users** | User flagged as risky (HR events, Communication Compliance) | HR or Communication Compliance |
| **Security policy violations** (general / departing / priority / risky users) | Defender for Endpoint alert | Defender for Endpoint |
| **Patient data misuse** | EMR access signals | Healthcare connector |
| **Risky AI usage** / **Risky agents** | Risky prompts and responses, risky agent activity | Copilot / AI and agent signals |

> [!IMPORTANT]
> **No trigger, no score.** A user in policy scope who never has a triggering event is **never evaluated**. "Policy created but no alerts for a departing user" → the **HR connector** isn't sending their date.

### 5–8. Alerts → Triage → Case → Action

| Stage | What happens |
| --- | --- |
| **Alert** | Activity after the trigger crosses thresholds → alert with a **risk score**. **Sequence detection** (download → rename → USB) and **cumulative exfiltration** (more than peers) raise scores |
| **Triage** | Analyst reviews the activity timeline (names hidden) → **confirm** (create case) or **dismiss** |
| **Case** | Investigator reviews **user activity**, **content** (Content Explorer) and **forensic evidence** clips if approved |
| **Action** | Send a **notice** email (training / policy reminder) · **Resolve** (benign or confirmed) · **Escalate** to [[eDiscovery]] (Premium) for legal · **Power Automate** flows (notify HR or the manager, create a ServiceNow ticket) · share with [[Microsoft Defender XDR]] |

---

## Adaptive Protection

The risk level changes what happens to the user automatically:

| Uses the level | Effect |
| --- | --- |
| **[[Purview Data Loss Prevention]]** | Stricter rules for elevated-risk users |
| **[[Conditional Access]]** (preview) | Block or limit access to apps |
| **Data lifecycle** (preview) | Deleted files are kept for 120 days |

Levels: **elevated, moderate, minor**. These aren't the same as alert severity.

> [!TIP]
> **Adaptive Protection = "the dial turns itself."** Most users get light DLP. The one person downloading everything before leaving gets blocked, without an admin editing the policy.

---

## Why Architects Choose It

- DLP sees one action. This sees the pattern: downloads, renames, then copies to USB in the week after resigning.
- Privacy by design: hidden names, limited roles, audit logs.
- Protection tightens for the few risky users, not for everybody.
- Built on signals you already have (audit log, DLP, Defender for Endpoint), so no extra agent beyond device onboarding.

## When to Use

- People leaving the company with data.
- Accidental or repeated leaks of confidential files.
- High-value users (executives, admins) who need closer watch.
- Risky use of AI tools and agents.

## When NOT to Use

- Outside attackers or malware → [[Microsoft Defender XDR]].
- Harassment or misconduct in messages → Communication Compliance ([[Purview]]).
- Blocking a single risky share → [[Purview Data Loss Prevention]].
- Hunting across any log source with custom rules → [[Microsoft Sentinel]] UEBA.

---

## Exam Tips

- "Resigned", "departing employee", "HR data" → **Insider Risk Management** + **HR connector**.
- "Policy exists but the departing user isn't evaluated" → **no triggering event** (HR connector missing).
- "Detect data leaks using existing DLP" → **Data leaks** template, triggered by **high-severity DLP alerts**.
- "Detect USB copy / print" → **onboard devices** to Purview.
- "Detect users disabling security tools" → **Security policy violations** template + **Defender for Endpoint**.
- "Protect user privacy during the review" → **pseudonymization** (on by default).
- "Reviewer must not see file content" → **Analysts** role group, not Investigators.
- "See where insider risk exists before creating policies" → **insider risk analytics** scan.
- "Automatically tighten DLP for risky users" → **Adaptive Protection**.
- "Move the case to the legal team" → escalate to **[[eDiscovery]] (Premium)**.
- Usually a **Microsoft 365 E5** or E5 Compliance feature.

## AZ-500 Overlap

Not in AZ-500.

## What's New in SC-100

- The outline asks for protection against **insider**, external and supply chain attacks. This is the insider part.
- Design choices: which **signals** to connect (HR, devices, Defender for Endpoint), **role separation** (analyst vs. investigator vs. approver) and **Adaptive Protection** to link insider risk to DLP and [[Conditional Access]].

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Insider Risk vs. DLP** | A person over time vs. one action now. DLP alerts can be the **trigger** for an Insider Risk policy |
| **Insider Risk vs. [[Identity Protection]]** | The **right person** doing wrong things vs. the **wrong person** using the account |
| **Insider Risk vs. Communication Compliance** | What people do with **data** vs. what they **write** in messages |
| **Insider Risk vs. [[Microsoft Sentinel]] UEBA** | Ready-made, data-focused, privacy controls vs. any log source, for hunting threats |
| **Insider Risk vs. [[SaaS Application Discovery and Control\|Defender for Cloud Apps]] anomaly detection** | Trusted user misusing data vs. compromised or malicious **sessions** |
| **Insider risk level vs. alert severity** | Drives Adaptive Protection vs. helps analysts sort alerts |
| **Analyst vs. Investigator** | Alerts and cases only vs. also **file content** |
| **Triggering event vs. indicator** | Puts the user **in scope** vs. the **activity** that's scored once in scope |

---

## Keywords

- Departing employee, data theft, data leak, HR connector
- Triggering event, policy indicators, priority user groups, detection groups
- Insider risk analytics, sequence detection, cumulative exfiltration
- Pseudonymization, Analysts vs. Investigators, Approvers, forensic evidence
- Device onboarding, Defender for Endpoint integration, security policy violations
- Risk level, Adaptive Protection, notice templates, escalate to eDiscovery

---

## Related Services

- [[Purview]]
- [[Purview Data Loss Prevention]]
- [[Purview Audit]]
- [[eDiscovery]]
- [[Conditional Access]]
- [[Identity Protection]]
- [[Microsoft Defender for Endpoint]]
- [[Microsoft Sentinel]]
- [[Data Classification and Protection]]
- [[Data Security Posture Management (DSPM)]]
- [[Compliance and Privacy]]
- [[Microsoft 365 Licensing]]
- [[Microsoft Security Copilot]]

---

## References

- [Learn about insider risk management](https://learn.microsoft.com/en-us/purview/insider-risk-management) — Microsoft Learn
- [Get started with insider risk management](https://learn.microsoft.com/en-us/purview/insider-risk-management-configure) — Microsoft Learn
- [Plan for insider risk management](https://learn.microsoft.com/en-us/purview/insider-risk-management-plan) — Microsoft Learn
- [Insider risk management permissions](https://learn.microsoft.com/en-us/purview/insider-risk-management-permissions) — Microsoft Learn
- [Insider risk management policy templates](https://learn.microsoft.com/en-us/purview/insider-risk-management-policy-templates) — Microsoft Learn
- [Configure policy indicators](https://learn.microsoft.com/en-us/purview/insider-risk-management-settings-policy-indicators) — Microsoft Learn
- [Adaptive Protection](https://learn.microsoft.com/en-us/purview/insider-risk-management-adaptive-protection) — Microsoft Learn
- [[Exam Objectives]]
