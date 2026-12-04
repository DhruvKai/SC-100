---
tags:
  - sc100
type: service
domain:
  - apps-data
aliases:
  - Data Loss Prevention
  - Purview DLP
  - DLP
  - Endpoint DLP
---

# Microsoft Purview Data Loss Prevention (DLP)

> [!IMPORTANT]
> - **The guard at the exit door.** It spots sensitive data leaving and warns, blocks or records it.
> - **A label says "this is secret". DLP acts on it.**
> - **USB, print and clipboard → Endpoint DLP**, and the device must be onboarded first.

## Purpose

Microsoft Purview policies that detect sensitive content and stop it being shared or copied where it shouldn't go.

---

## Anatomy of a Policy

```
WHERE (locations)  →  WHAT (conditions)  →  THEN (actions)
```

| Part | Examples |
| --- | --- |
| **Where** | Exchange, SharePoint, OneDrive, Teams, devices, on-premises file shares, Power BI and Fabric, non-Microsoft cloud apps, Copilot (preview), web traffic to AI apps |
| **What** | Sensitive information type, trainable classifier, exact data match, sensitivity label |
| **Then** | Show a **policy tip**, **block with override** and a reason, **block**, quarantine, or only record it |

**Roll out:** plan → **simulation mode** → policy tips → block.

Device support: Windows 10 and 11, and the three latest macOS versions.

---

## Why Architects Choose It

- One policy engine across Microsoft 365, devices, on-premises files and cloud apps.
- Policy tips teach people at the moment of the mistake.
- **Adaptive Protection** makes rules stricter only for risky users ([[Insider Risk Management]]).

## When to Use

- Card or health data shared by email, chat or link.
- Copying confidential files to USB drives or personal cloud storage.
- Pasting sensitive text into AI chat sites.

## When NOT to Use

- Classifying or encrypting files → [[Sensitivity Labels]].
- Spotting a person's suspicious pattern over weeks → [[Insider Risk Management]].
- Keeping or deleting data on schedule → retention ([[Purview]]).
- Phishing and malware → [[Microsoft Defender for Office 365]].

---

## Exam Tips

- "Warn the user but let them continue with a reason" → **block with override**.
- "See the impact before enforcing" → **simulation mode**.
- "USB", "print", "clipboard" → **Endpoint DLP**.
- "Labels exist but data still leaks" → a **DLP policy** is missing.
- "Stricter only for high-risk users" → **Adaptive Protection**.

## AZ-500 Overlap

Little overlap. AZ-500 is mostly about Azure resources.

## What's New in SC-100

- Choose between label, DLP, insider risk and retention from the verb in the question.
- Extend the same policies to AI apps and Copilot ([[AI and Copilot Security Architecture]]).

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **DLP vs. [[Sensitivity Labels]]** | Acts when data moves vs. marks and protects the file itself. |
| **DLP vs. [[Insider Risk Management]]** | One action that breaks a rule vs. a person's behaviour over time. |
| **DLP vs. [[Data Security Posture Management (DSPM)\|DSPM]]** | Stops the leak vs. shows where the risk is. |
| **Endpoint DLP vs. device control** | Looks at the **content** vs. looks at the **device type**. |
| **DLP vs. Defender for Cloud Apps session policy** | Policy across many places vs. control inside one browser session. They can work together. |

---

## Keywords

- Policy tip, override, simulation mode, oversharing
- Sensitive information type, exact data match, Endpoint DLP
- Adaptive Protection

---

## Related Services

- [[Purview]]
- [[Data Classification and Protection]]
- [[Sensitivity Labels]]
- [[Insider Risk Management]]
- [[Microsoft Defender for Endpoint]]
- [[SaaS Application Discovery and Control]]
- [[Data Security Posture Management (DSPM)]]
- [[Securing Microsoft 365]]
- [[AI and Copilot Security Architecture]]

---

## References

- [Learn about data loss prevention](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp) — Microsoft Learn
- [Adaptive Protection](https://learn.microsoft.com/en-us/purview/insider-risk-management-adaptive-protection) — Microsoft Learn
- [[Exam Objectives]]
