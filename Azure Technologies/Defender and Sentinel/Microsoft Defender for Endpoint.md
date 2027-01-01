---
tags:
  - sc100
type: service
domain:
  - infrastructure
aliases:
  - Defender for Endpoint
  - MDE
  - Defender Vulnerability Management
---

# Microsoft Defender for Endpoint

> [!IMPORTANT]
> - **Antivirus, hardening and a security camera on every device.** It blocks, records and lets the SOC respond.
> - **Plan 1 = prevent. Plan 2 = prevent, detect, investigate and respond (EDR).**
> - **Intune configures the device. Defender for Endpoint defends it.** Its risk score feeds Conditional Access through Intune.
> - **Exam trap:** **Plan 1 has no EDR.** "Investigate", "hunt" or "automated investigation" → **Plan 2**.

## Purpose

Microsoft's endpoint security platform for Windows, macOS, Linux, Android and iOS: prevention, detection, investigation and response.

---

## Plans

| Capability | Plan 1 | Plan 2 |
| --- | --- | --- |
| Next-generation antivirus | ✅ | ✅ |
| Attack surface reduction: ASR rules, ransomware mitigation, device control, web and network protection, firewall | ✅ | ✅ |
| Manual response: isolate device, run scan, block file | ✅ | ✅ |
| **EDR**, advanced hunting | ❌ | ✅ |
| **Automated investigation and response** | ❌ | ✅ |
| **Vulnerability management** (core) | ❌ | ✅ |
| Comes with | Microsoft 365 **E3** | Microsoft 365 **E5**, Defender Suite (was E5 Security) |

**Servers are licensed separately**, usually through **Defender for Servers** in [[Microsoft Defender for Cloud]]. Both of its plans include EDR ([[Cloud Workload Protection (CWPP)]]).

## Building Blocks

| Block | Plain meaning |
| --- | --- |
| **Attack surface reduction (ASR) rules** | Switch off risky behaviour, such as Office apps starting other programs |
| **EDR** | Records what happens on the device, raises alerts and lets you respond |
| **Automated investigation and response (AIR)** | Checks an alert and cleans up by itself |
| **Attack disruption** | Contains a compromised device or user during a live attack ([[Microsoft Defender XDR]]) |
| **Defender Vulnerability Management** | Finds missing patches and weak settings, ranked by risk |
| **Device discovery** | Finds unmanaged devices on the network, using the ones you already manage |
| **Web protection** | Blocks bad or unwanted sites ([[Defender for Endpoint Web Protection]]) |

---

## Why Architects Choose It

- One sensor gives prevention, detection, vulnerability data and device risk.
- Device risk closes the loop: **Defender for Endpoint → [[Intune]] compliance → [[Conditional Access]] block**.
- Other products need it: **Endpoint DLP** and Defender for Cloud Apps' automatic Cloud Discovery both use onboarded devices.

## When to Use

- Detect and respond to attacks on laptops, servers and phones.
- Block access from a device that is under attack right now.
- Find and rank missing patches across all endpoints.

## When NOT to Use

- Configuring or wiping devices → [[Intune]].
- Azure SQL, storage or other cloud resources → [[Microsoft Defender for Cloud]]. Side by side: [[Defender for Cloud vs Defender for Endpoint]].
- Attacks on domain controllers through Kerberos → [[Microsoft Defender for Identity]].
- Factory machines that can't take an agent → [[OT and ICS Security|Defender for IoT]].
- Deploying server patches → [[Azure Update Manager]]. Vulnerability management finds them, it doesn't install them.

---

## Exam Tips

- **SQL Server on a VM:** Defender for Endpoint protects the **machine**, not the SQL. SQL injection alerts → **Defender for Databases** ([[Defender for Cloud vs Defender for Endpoint#Which Defender Protects SQL|all SQL scenarios]]).
- "EDR", "advanced hunting" or "automated investigation" on laptops → **Plan 2**.
- "Block access when the device's risk is high" → Defender for Endpoint + Intune compliance policy + Conditional Access.
- "Filter websites on laptops, on any network" → **web protection** ([[Defender for Endpoint Web Protection]]).
- "Stop Office macros from launching other programs" → **ASR rules**.
- "Block copying to USB" based on **content** → Endpoint DLP. Based on the **device** → device control.
- "Discover unmanaged devices on our network" → **device discovery**, not EASM (that's for internet-facing assets).

## AZ-500 Overlap

You know onboarding and Defender for Servers. SC-100 asks where it sits in the design and which plan is enough.

## What's New in SC-100

- Use device risk as a signal in access decisions.
- Choose the plan and license by requirement: prevention or response.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Defender for Endpoint vs. Intune** | Detects and responds to threats vs. configures, updates and checks compliance. |
| **Defender for Endpoint vs. Defender for Servers** | The security product vs. the Defender for Cloud plan that licenses it for servers and adds cloud features such as JIT (Plan 2). |
| **Defender for Endpoint vs. [[Microsoft Defender XDR]]** | One sensor vs. the portal that joins endpoint, identity, email and cloud app alerts. |
| **Plan 1 vs. Plan 2** | Prevention and manual response vs. EDR, hunting, automation and vulnerability management. |
| **ASR rules vs. [[App Control for Business and AppLocker\|App Control]]** | Block risky **behaviour** vs. allow only approved **programs**. |

---

## Keywords

- EDR, ASR rules, device isolation, automated investigation
- Device risk score, unmanaged device discovery
- Vulnerability management, security recommendations

---

## Related Services

- [[Defender for Cloud vs Defender for Endpoint]]
- [[Insider Risk Management]] — Defender for Endpoint alerts trigger the security policy violation templates
- [[Microsoft Defender XDR]]
- [[Microsoft Defender]]
- [[Intune]]
- [[Conditional Access]]
- [[Securing Server and Client Endpoints]]
- [[Cloud Workload Protection (CWPP)]]
- [[Microsoft Security Exposure Management]]
- [[Purview Data Loss Prevention]]
- [[Microsoft 365 Licensing]]

---

## References

- [What is Microsoft Defender for Endpoint?](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint) — Microsoft Learn
- [Defender for Endpoint Plan 1](https://learn.microsoft.com/en-us/defender-endpoint/defender-endpoint-plan-1) — Microsoft Learn
- [Defender for Servers overview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-servers-overview) — Microsoft Learn
- [[Exam Objectives]]
