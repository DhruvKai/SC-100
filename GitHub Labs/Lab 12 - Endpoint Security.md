---
tags:
  - sc100
  - lab
type: lab
domain:
  - infrastructure
source: https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/12-LAB_SC_100_Lab4_Ex4_Endpoint_Security.md
---

# Lab 12 — Endpoint Security (Intune Baselines, macOS AV and FileVault)

> [!IMPORTANT]
> - **Consolidate scattered Windows settings into Microsoft's recommended set** → **Intune security baselines** (Windows, Defender for Endpoint, Edge, M365 Apps…).
> - **macOS antivirus settings** → Intune **endpoint security → Antivirus** (macOS, Microsoft Defender Antivirus). **This configures Defender. It doesn't install or onboard it.**
> - **macOS disk encryption** → **FileVault** policy with the recovery key **escrowed to Intune**. Windows → BitLocker.
> - **Exam trap:** A macOS antivirus policy **configures** Defender. It doesn't **install or onboard** it.

**Lab:** 35 min · Intune admin center · [source](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/12-LAB_SC_100_Lab4_Ex4_Endpoint_Security.md)

## Scenario

Contoso manages devices with Intune, but policies grew independently and nobody has a holistic view. Tailwind Traders (being merged) uses **macOS**. You must consolidate Windows security settings and prepare protection and encryption for Macs.

---

## Questions

### Q1 (single answer)
You need to replace dozens of separately built Windows configuration profiles with **Microsoft's recommended security configuration**, managed in one place. What should you use?

- A. Group Policy security templates
- B. Intune security baselines
- C. Azure Policy machine configuration
- D. Defender for Cloud OS baseline recommendations

### Q2 (hot area)
| Requirement | Options |
| --- | --- |
| 1. Real-time protection, tamper protection and PUA blocking on Macs | Endpoint security → Antivirus (macOS) / Endpoint security → Disk encryption / Security baseline / Compliance policy |
| 2. Full-disk encryption on Macs with a recoverable key | Endpoint security → Antivirus (macOS) / Endpoint security → Disk encryption (FileVault) / Security baseline / Compliance policy |
| 3. Mark Macs **non-compliant** if they aren't encrypted, so Conditional Access can block them | Endpoint security → Antivirus (macOS) / Endpoint security → Disk encryption / Security baseline / Compliance policy |

### Q3 (yes/no)
| Statement | Yes | No |
| --- | --- | --- |
| 1. Assigning the macOS antivirus policy installs and onboards Defender for Endpoint on the Macs. | | |
| 2. The FileVault policy can escrow the personal recovery key in Intune and rotate it. | | |
| 3. Intune has a dedicated macOS security baseline. | | |

### Q4 (single answer)
The Windows security baseline and an older configuration profile set the **same setting to different values** on the same devices. What happens, and what's the design fix?

- A. The baseline always wins. No fix needed.
- B. It's a **conflict**, so the setting may not apply. Remove the overlap and make one policy own each setting.
- C. The most recent policy wins. Assign baselines last.
- D. The device picks the most secure value.

### Q5 (single answer)
Some Windows **servers** aren't enrolled in Intune but are onboarded to Defender for Endpoint. They must still receive the antivirus and firewall policies from Intune endpoint security. What enables this?

- A. Co-management with Configuration Manager
- B. **Defender for Endpoint security settings management**
- C. Azure Arc only
- D. Group Policy

---

## Solutions

### Q1 — **B. Intune security baselines**
- Baselines are Microsoft-recommended, preconfigured groups of settings, versioned and updated by Microsoft. That's what the lab means by "consolidate".
- A is on-prem GPO. C targets Azure/Arc servers. D **assesses**, it doesn't configure.
- See [[Intune]] and [[Securing Server and Client Endpoints]].

### Q2 — **1 Antivirus (macOS) · 2 Disk encryption (FileVault) · 3 Compliance policy**
- Endpoint security policies **configure**. **Compliance** policies **evaluate** and feed Conditional Access ("require compliant device").

### Q3 — **No / Yes / No**
1. Macs need the **Defender for Endpoint app** plus its onboarding package and required permissions (system extensions, full disk access, network filter) deployed separately. The AV policy only sets preferences.
2. The lab sets **personal recovery key rotation (6 months)** and escrow, with users retrieving the key through the Company Portal.
3. Intune security baselines are for Windows and Microsoft apps. Macs use endpoint security policies and settings catalog.

### Q4 — **B. Conflict: remove the overlap**
- Intune reports conflicting values and may not apply the setting. Design rule: **one policy owns each setting**.

### Q5 — **B. Security settings management**
- MDE security settings management lets **non-Intune-enrolled**, MDE-onboarded devices (including servers) receive Intune endpoint security policies.
- See [[Microsoft Defender for Endpoint]].

---

## How to solve the lab

| Task | What you do | Architect's reason |
| --- | --- | --- |
| 1 | **Endpoint security → Security baselines → Security Baseline for Windows 10 and later → Create** (all users). Repeat for **Microsoft Defender for Endpoint Security Baseline** | Microsoft-maintained defaults replace ad-hoc profiles |
| 2 | **Endpoint security → Antivirus → macOS → Microsoft Defender Antivirus**: cloud protection on, real-time on, passive mode off, exclusion merge **admin_only**, PUA **block**, network protection **block**, tamper protection **block** | Admin-only merges stop users from adding their own exclusions |
| 3 | **Endpoint security → Disk encryption → macOS → FileVault**: enable, defer to sign-out, max 3 bypasses, key rotation **6 months**, escrow message, hide recovery key | Encryption with a recoverable, rotating key |

## Lab gotchas

- The lab assigns baselines to **All users**. Pilot with a group first, as in [[Lab 03 - Conditional Access]].
- The macOS AV policy's description says "deploy antivirus", but it **doesn't install** anything (Q3).
- Licensing: Intune Plan 1 comes with M365 E3/E5. Defender for Endpoint **P2** comes with E5. See [[Microsoft 365 Licensing]].

## Related

- [[GitHub Labs]]
- [[Intune]]
- [[Microsoft Defender for Endpoint]]
- [[Securing Server and Client Endpoints]]
- [[Conditional Access]]
- [[Trusted Platform Module (TPM)]]
