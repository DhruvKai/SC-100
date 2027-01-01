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
> - **Exam trap:** **A label alone doesn't stop a leak.** And USB blocking does nothing until the device is **onboarded**.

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

## Block with Override: What the User Sees

> [!TIP]
> - **Block with override = a locked gate with a sign-in sheet.** The user can still go through, but must write down why, and the note is kept.
> - **Only DLP does this.** Mail flow rules, Insider Risk Management and sensitivity labels have no "override with a reason".

**The five steps, using email as the example** (this is the flow behind [[Case Study 2 - Answer Key|Case 2, Question 11]]):

| Step | What happens | Who does it |
| --- | --- | --- |
| **1. Attempt** | A user writes an email that contains sensitive information (for example, patient data) to an external recipient and clicks Send. | User |
| **2. Warning or block** | DLP matches the content. A **policy tip** appears in Outlook saying the message is blocked by policy. | DLP |
| **3. Business justification** | The user opens the tip (Show details → Override) and gives a reason: picks a listed reason, types free text, or reports a **false positive**. | User |
| **4. Override** | The user confirms the override. The block is lifted **for this message only**. | User |
| **5. Proceed** | The email is sent. The override and the reason are **recorded** in the audit log (and in the email's header), and can raise an alert. | DLP |

```mermaid
flowchart LR
    A["1. User sends email<br/>with sensitive data"] --> B["2. Policy tip:<br/>blocked by policy"]
    B --> C["3. User gives a<br/>business justification"]
    C --> D["4. User overrides<br/>the restriction"]
    D --> E["5. Email is sent,<br/>override is audited"]
    B -.->|user cancels| F["Email not sent"]
```

**What the admin configures in the rule**

- **Action:** restrict access or **block** the content (for email: block the message).
- **User overrides:** allow overrides, with one or more of:
  - **Require a business justification** (listed reasons or free text)
  - **Override automatically if they report it as a false positive**
  - **Require the user to explicitly acknowledge** the override
- **Policy tips** turned on, so the user sees the message and the override option.
- **Incident report or alert** if the security team wants to review overrides.

> [!WARNING]
> The override only appears if the rule **blocks**. A rule that only **notifies** shows a tip but offers nothing to override, because nothing is blocked.

**Choose the action from the requirement wording**

| Requirement says | DLP action |
| --- | --- |
| *"Log it but don't stop users"*, *"measure first"* | **Audit only** or **simulation mode** |
| *"Warn users but let them send"* | **Policy tip only** (notify, no block) |
| *"Block, but allow the user to continue with a business justification"* | **Block with override**, justification required |
| *"Must never be sent, no exceptions"* | **Block** (no override) |
| *"Users can report false positives"* | Block with override, **false positive** option enabled |

**Exam traps for this flow**

| Trap | Why it's tempting | Why it's wrong |
| --- | --- | --- |
| Exchange **mail flow rule** that rejects messages | Exchange admins know transport rules | No **user override with justification**, and keyword matching gives false positives. DLP uses sensitive information types. |
| **Insider Risk Management** | "Data leak" is in its policy names | It **scores** a person's risk over time. It never blocks one message. |
| **Sensitivity label** with encryption | Encryption protects the email | Doesn't stop sending to a personal address, and has no override with a reason. |
| **Block** (no override) | Strongest option | Breaks *"must be able to override"*. |
| **Policy tip only** | The user sees a warning and can continue | Nothing is blocked, so there's nothing to justify. Breaks *"must be blocked"*. |

**Licensing:** DLP for Exchange Online is in Microsoft 365 **E3 and E5**. Endpoint DLP and some advanced locations need E5 (or the E5 Compliance add-on). See [[Microsoft 365 Licensing]].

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
- Block with override, business justification, report false positive, explicit acknowledgement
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
- [[Mail Flow Rules]] (no user override with justification)
- [[Microsoft 365 Licensing]]

---

## References

- [Learn about data loss prevention](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp) — Microsoft Learn
- [Adaptive Protection](https://learn.microsoft.com/en-us/purview/insider-risk-management-adaptive-protection) — Microsoft Learn
- [Send email notifications and show policy tips for DLP policies](https://learn.microsoft.com/en-us/purview/dlp-use-notifications-and-policy-tips) — Microsoft Learn (override options and the audit record)
- [[Exam Objectives]]
