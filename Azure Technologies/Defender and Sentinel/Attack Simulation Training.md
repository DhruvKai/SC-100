---
tags:
  - sc100
type: service
domain:
  - secops
  - apps-data
aliases:
  - Attack Simulator
  - Attack simulation
  - Phishing simulation
  - Attack simulation training in Defender for Office 365
---

# Attack Simulation Training

> [!IMPORTANT]
> - **Attack simulation training sends fake phishing to your own users**, records who clicks, types a password or **reports** it, then gives training to the people who fell for it.
> - **It tests people, not systems.** To test systems, use a **penetration test**, **DDoS simulation partners** or **attack path analysis** (table below).
> - **Licence: [[Microsoft Defender for Office 365]] Plan 2** (or Microsoft 365 E5 / E5 Security). Plan 1 doesn't have it.
> - **Where:** Microsoft Defender portal → Email & collaboration → **Attack simulation training**. It was called **Attack Simulator** in Office 365 ATP.
> - **Exam trap:** It needs **Plan 2**. A blocked third-party simulation → **advanced delivery policy**, not a mail flow rule.

> [!TIP]
> **Memory hook: "Bait, Watch, Teach, Repeat."**
> - **Bait**: send a realistic fake (email or Teams).
> - **Watch**: who clicked, who gave a password, who **reported** it.
> - **Teach**: auto-assign short training to the ones who failed.
> - **Repeat**: automate it monthly and watch the numbers improve.

## Purpose

A [[Microsoft Defender for Office 365]] Plan 2 feature that runs realistic, harmless phishing simulations against your users and assigns training based on how they respond.

---

## How It's Used: Step by Step

```mermaid
flowchart LR
    T["1. Technique<br/>(credential harvest, malware,<br/>OAuth consent...)"] --> P["2. Payload<br/>(catalog, custom,<br/>QR code)"]
    P --> U["3. Target users<br/>(groups, exclusions)"]
    U --> L["4. Login + landing page<br/>(teachable moment)"]
    L --> Tr["5. Training<br/>(auto-assigned)"]
    Tr --> N["6. Notifications"]
    N --> Run["7. Launch<br/>now / scheduled / automated"]
    Run --> Rep["8. Reports<br/>compromise rate,<br/>report rate"]
```

### 1. Prerequisites

| Item | Detail |
| --- | --- |
| **Licence** | Defender for Office 365 **Plan 2** / Microsoft 365 **E5** (E5 Security) |
| **Roles** | **Attack Simulation Administrators** (create and manage everything) · **Attack Simulation Payload Authors** (only create payloads). Security Administrator also works |
| **Mailboxes** | Target users need Exchange Online mailboxes |
| **No allow-listing needed** | Microsoft's own simulations are delivered without you changing filtering. Third-party tools are different (see below) |

### 2. Choose a Social Engineering Technique

Based on [[Attack Chain Models|MITRE ATT&CK]]:

| Technique | What the user is tricked into | "Compromised" when |
| --- | --- | --- |
| **Credential Harvest** | Clicking a link and typing username and password | Credentials entered |
| **Malware Attachment** | Opening an attachment | Attachment opened |
| **Link in Attachment** | Clicking a link inside an attachment | Link clicked |
| **Link to Malware** | Clicking a link to a file on a file-sharing site | File opened |
| **Drive-by URL** | Visiting a booby-trapped website | Page visited |
| **OAuth Consent Grant** | Granting an app access to their data | Consent given |
| **How-to Guide** | Nothing. It's a teaching email showing how to **report** phishing | Not a test |

> [!TIP]
> **OAuth Consent Grant** is the one to remember for SC-100. Real attackers increasingly ask users to "allow this app" instead of stealing a password, and MFA doesn't stop it. Pair the training with **admin consent workflow** and **user consent restrictions** in [[Entra ID]].

### 3–6. Payload, Users, Pages, Training

- **Payload** = the fake message. Pick from Microsoft's **catalog** (shows a **predicted compromise rate**), copy and edit one, write your own, or use **QR code** payloads.
- **Payload automation** can build payloads from **real phishing seen in your tenant**.
- **Target**: all users or chosen groups. Exclude people who shouldn't be tested.
- **Login page**: the fake sign-in page for credential harvest.
- **Landing page**: what the user sees after falling for it. A **teachable moment**, not punishment.
- **Training**: Microsoft-curated modules, auto-assigned by behaviour, with due dates and reminders. You can also run **training-only campaigns** without a simulation.
- **Notifications**: training reminders, and **positive reinforcement** for users who reported the message.

### 7. Launch

| Type | Use |
| --- | --- |
| **Simulation** | One technique and payload, start and end date |
| **Simulation automation** | **Recurring** program: many techniques and payloads, randomized timing |
| **Training campaign** | Assign training without a fake attack |

Delivery can be **email** and also **Microsoft Teams** messages (configured in the tool's settings with a sender account).

### 8. Read the Results

| Metric | Meaning | Goal |
| --- | --- | --- |
| **Compromise rate** | % who gave credentials, opened malware, granted consent | **Down** |
| **Click rate** | % who clicked | Down |
| **Report rate** | % who used the **Report** button | **Up**. This is the best sign of a healthy culture |
| **Repeat offenders** | Users compromised in several simulations | Targeted training, extra controls |
| **Training completion** | Who finished assigned modules | Up |

> [!TIP]
> **Report rate beats click rate.** Someone will always click. What matters is how fast someone **reports** it, because every report reaches the SOC and can catch a real campaign.

---

## Third-Party Phishing Simulation Tools

If the company uses **another vendor's** phishing tool (KnowBe4, Proofpoint and similar), Defender for Office 365 will **block or quarantine** those emails as real phishing.

- **Fix:** **Advanced delivery policy → Third-party phishing simulations**. Add the sending **domains**, **IP addresses** and **simulation URLs**.
- Messages then arrive **unfiltered**, Safe Links / Safe Attachments don't touch them, and they don't create alerts or automated investigations.
- The same policy has a **SecOps mailbox** tab: a mailbox that receives real malicious mail **unfiltered** for analysts.
- **Don't** use mail flow rules or allow lists to bypass filtering for this. Advanced delivery is the supported way.

---

## "Attack Simulation" in Other Places

The exam uses "simulate" and "test" for several different tools:

| Requirement | Answer | Note |
| --- | --- | --- |
| Test whether **users** fall for phishing | **Attack simulation training** | Defender for Office 365 Plan 2 |
| Third-party phishing tool's emails get **quarantined** | **Advanced delivery policy** | Third-party phishing simulations tab |
| Test **DDoS Protection** | **Approved simulation partners** only (BreakingPoint Cloud, Red Button) | Only against **your own** public IPs, protected by [[DDoS Protection]]. **Never DIY DDoS** |
| **Penetration test** Azure resources | Allowed, **no pre-approval** | Follow the **Microsoft Cloud Unified Penetration Testing Rules of Engagement**. DoS testing is prohibited |
| See how an attacker **could** reach critical assets, without attacking | **Attack path analysis** (Defender CSPM) / [[Microsoft Security Exposure Management]] | Modelled, not executed |
| Find **unknown internet-facing** assets | [[External Attack Surface Management (EASM)\|Defender EASM]] | Continuous discovery |
| Find design flaws **before** building | [[Threat Modeling]] | Design time |
| Test the **incident response plan** with people | **Tabletop exercise** | See [[Security Operations]], [[Ransomware Resiliency and BCDR]] |
| Test **resilience** to failures (zone down, CPU spike) | **Azure Chaos Studio** | Reliability, not security |

> [!TIP]
> - **People → Attack simulation training.**
> - **Systems → pen test.**
> - **Floods → DDoS partners.**
> - **Paths → Exposure Management.**
> - **Plans → tabletop.**

---

## Why Architects Choose It

- **People are the first target**: most breaches start with phishing or consent abuse. Technical controls reduce risk but never to zero.
- **Measurable**: compromise and report rates give a trend line for the CISO and the board (a **security culture** KPI).
- **Targeted**: training goes to the people who need it, not to everyone once a year.
- **Built in**: no extra vendor, no allow-listing, results in the same Defender portal as real email threats.

## When to Use

- A security awareness program with **measurable** results.
- Requirement mentions **phishing awareness**, **user training based on behaviour**, **credential harvest simulation**, **OAuth consent phishing**.
- Ransomware readiness ([[Ransomware Resiliency and BCDR]]): reduce initial access through email.

## When NOT to Use

- Testing **technical** defences (firewalls, endpoints, detections) → pen test, red team, breach and attack simulation tools.
- **DDoS** testing → approved partners.
- Company is on Defender for Office 365 **Plan 1** or E3 only → not included; needs Plan 2 / E5 or a third-party tool (then configure advanced delivery).

---

## Exam Tips

- "Run **phishing simulations** and assign **training** to users who fail" → **Attack simulation training** (Defender for Office 365 **Plan 2**).
- "Plan 1 vs. Plan 2: which includes attack simulation?" → **Plan 2**.
- "Simulate an attack where users **grant permissions to a malicious app**" → **OAuth Consent Grant** technique.
- "A **third-party** phishing simulation is being blocked" → **Advanced delivery policy**, not a transport rule.
- "Analysts need a mailbox that receives malicious mail **unfiltered**" → **SecOps mailbox** in advanced delivery.
- "**Recurring** simulations with varied techniques" → **Simulation automation**.
- "Test Azure **DDoS Protection**" → **approved simulation partner**, against your own protected public IPs.
- "Do we need Microsoft's permission to pen test Azure?" → **No**, but follow the **Rules of Engagement**. No DoS.
- Best metric for awareness culture → **report rate**.

---

## AZ-500 Overlap

AZ-500 barely touches this. It's mostly Microsoft 365 admin and SOC territory (MS-102, SC-200). You may know **Azure DDoS Protection** and **pen testing rules** from AZ-500. SC-100 adds choosing the **right kind of test** and fitting user awareness into the security strategy.

## What's New in SC-100

- **Human risk** is part of the strategy: awareness training with metrics, alongside Zero Trust controls.
- Knowing which **testing tool** fits which question: people, systems, floods, attack paths, IR plans.
- Consent phishing defence = **training** + **Entra consent settings**.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Attack simulation training vs. penetration testing** | Tests **people** with fake phishing vs. tests **systems** by actually attacking them |
| **Attack simulation training vs. advanced delivery policy** | Microsoft's own simulator (no config) vs. the setting that lets a **third-party** simulator's email through |
| **Attack simulation vs. attack path analysis** | Real fake emails to real users vs. a **modelled** graph of how an attacker could move |
| **Defender for Office 365 Plan 1 vs. Plan 2** | Plan 1 prevents (Safe Links, Safe Attachments, anti-phishing). Plan 2 adds Threat Explorer, AIR and **attack simulation training** |
| **DDoS simulation vs. pen test** | DDoS **only** via approved partners. Pen test allowed without approval, but no DoS |
| **Tabletop exercise vs. attack simulation** | Talks through the **response plan** with people vs. tests user **behaviour** |

---

## Keywords

- Attack simulation training, Attack Simulator, phishing simulation, security awareness training
- Credential Harvest, Malware Attachment, Link in Attachment, Link to Malware, Drive-by URL, OAuth Consent Grant, How-to Guide
- Payload, payload automation, QR code phishing, landing page, login page
- Simulation automation, training campaign, predicted compromise rate, report rate, repeat offenders
- Attack Simulation Administrators, Attack Simulation Payload Authors
- Advanced delivery policy, third-party phishing simulations, SecOps mailbox
- Penetration testing rules of engagement, DDoS simulation partners

---

## Related Services

- [[Microsoft Defender for Office 365]]
- [[Securing Microsoft 365]]
- [[Microsoft Defender XDR]]
- [[Microsoft 365 Licensing]]
- [[Entra ID]]
- [[DDoS Protection]]
- [[Microsoft Security Exposure Management]]
- [[External Attack Surface Management (EASM)]]
- [[Threat Modeling]]
- [[Attack Chain Models]]
- [[Ransomware Resiliency and BCDR]]
- [[Security Operations]]
- [[Zero Trust]]

---

## References

- [Get started using Attack simulation training](https://learn.microsoft.com/en-us/defender-office-365/attack-simulation-training-get-started) — Microsoft Learn
- [Attack simulation training FAQ](https://learn.microsoft.com/en-us/defender-office-365/attack-simulation-training-faq) — Microsoft Learn
- [Prepare for attacks with Attack simulation training](https://learn.microsoft.com/en-us/training/modules/implement-threat-protection-use-microsoft-defender-office-365/6-prepare-attack-simulation-training) — Microsoft Learn training
- [Configure the advanced delivery policy for third-party phishing simulations and SecOps mailboxes](https://learn.microsoft.com/en-us/defender-office-365/advanced-delivery-policy-configure) — Microsoft Learn
- [Penetration testing (Azure)](https://learn.microsoft.com/en-us/azure/security/fundamentals/pen-testing) — Microsoft Learn
- [Test Azure DDoS Protection through simulations](https://learn.microsoft.com/en-us/azure/ddos-protection/test-through-simulations) — Microsoft Learn
- [[Exam Objectives]]
