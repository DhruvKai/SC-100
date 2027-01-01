---
tags:
  - sc100
type: service
domain:
  - apps-data
aliases:
  - Defender for Office 365
  - MDO
---

# Microsoft Defender for Office 365

> [!IMPORTANT]
> - **Protects email, Teams, SharePoint and OneDrive from bad links, bad files and impersonation.**
> - **Plan 1 stops it. Plan 2 also hunts, cleans up automatically and trains users.**
> - **Safe Links checks the link when you click. Safe Attachments tests the file in a sandbox first.**
> - **Exam trap:** "Simulate phishing" or "investigate automatically" → **Plan 2**. Blocking links and files is already in Plan 1.

## Purpose

Microsoft's protection for email and collaboration, on top of the basic filtering every cloud mailbox has.

---

## The Protection Ladder

| Level | Adds | Comes with |
| --- | --- | --- |
| **Built-in** (was Exchange Online Protection) | Anti-malware, anti-spam, spoofing protection, quarantine, zero-hour auto purge (ZAP) | Every cloud mailbox |
| **Plan 1** | **Safe Links**, **Safe Attachments**, impersonation protection, real-time detections | Microsoft 365 **E3**, Business Premium |
| **Plan 2** | **Threat Explorer**, **automated investigation and response**, **[[Attack Simulation Training\|attack simulation training]]**, campaigns, advanced hunting | Microsoft 365 **E5** |

## Email Authentication

| Record | Question it answers |
| --- | --- |
| **SPF** | Which servers may send mail for this domain? |
| **DKIM** | Was the message signed by the domain and left unchanged? |
| **DMARC** | What should happen when SPF and DKIM don't match the visible sender? |

Set all three for domains you use **and** domains you don't.

---

## Why Architects Choose It

- Email is a common way in, so this is often the first Microsoft 365 workload to protect.
- **Preset security policies** (Standard and Strict) give a Microsoft-maintained baseline instead of hand-tuned policies.
- Its alerts join endpoint and identity alerts in [[Microsoft Defender XDR]].

## When to Use

- Phishing, malicious links or files, business email compromise.
- Protecting executives from impersonation.
- Testing staff with simulated phishing.

## When NOT to Use

- Stopping sensitive data from leaving by email → [[Purview Data Loss Prevention]].
- Encrypting email to outsiders → [[Microsoft Purview Message Encryption]].
- Controlling downloads in SaaS apps → [[SaaS Application Discovery and Control|Defender for Cloud Apps]].

---

## Exam Tips

- "Links checked at the time of the click" → **Safe Links**.
- "Attachments opened in a sandbox before delivery" → **Safe Attachments**.
- "Phishing simulation", "Threat Explorer" or "automated investigation of email" → **Plan 2**.
- "Stop others sending mail as our domain" → **SPF, DKIM and DMARC**.
- "Fastest way to apply recommended settings" → **preset security policies**.

## AZ-500 Overlap

AZ-500 doesn't cover it. Treat this as new.

## What's New in SC-100

- It's named in the outline under securing Microsoft 365.
- Pick the plan from the verb: *prevent* → Plan 1. *Investigate, respond, train* → Plan 2.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Defender for Office 365 vs. Defender for Cloud Apps** | Dangerous **content** in email and Teams vs. risky **activity** in cloud apps. |
| **Defender for Office 365 vs. Purview DLP** | Bad things coming **in** vs. sensitive things going **out**. |
| **Safe Links vs. [[Microsoft Defender for Endpoint\|Defender for Endpoint]] web protection** | Links in email, Office and Teams vs. sites opened on the device. |
| **Real-time detections vs. Threat Explorer** | The Plan 1 view vs. the fuller Plan 2 tool. |

---

## Keywords

- Safe Links, Safe Attachments, anti-phishing, impersonation
- Attack simulation training, Threat Explorer, campaigns
- SPF, DKIM, DMARC, ZAP, preset security policies

---

## Related Services

- [[Attack Simulation Training]] — Plan 2 phishing simulations, training, advanced delivery for third-party tools
- [[Securing Microsoft 365]]
- [[Microsoft Defender XDR]]
- [[Microsoft Defender]]
- [[SaaS Application Discovery and Control]]
- [[Mail Flow Rules]]
- [[Microsoft Purview Message Encryption]]
- [[Microsoft 365 Licensing]]
- [[External Attack Surface Management (EASM)]]

---

## References

- [Defender for Office 365 overview](https://learn.microsoft.com/en-us/defender-office-365/mdo-about) — Microsoft Learn
- [[Exam Objectives]]
