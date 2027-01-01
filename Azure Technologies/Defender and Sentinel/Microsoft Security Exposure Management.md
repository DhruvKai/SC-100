---
tags:
  - sc100
type: service
domain:
  - infrastructure
aliases:
  - Security Exposure Management
  - Exposure Management
  - MSEM
---

# Microsoft Security Exposure Management

> [!IMPORTANT]
> - **One map of everything an attacker could use, and the route to your most valuable assets.**
> - **Attack path = the route. Choke point = the one spot many routes pass through.** Fix choke points first.
> - **Secure Score says how well you're configured. Exposure Management says what an attacker could reach.**
> - **Exam trap:** Many findings and little time → fix the **choke point**, not the longest list or the lowest score.

## Purpose

A view in the Microsoft Defender portal that joins devices, identities, cloud resources and external assets, and shows how they could be attacked together.

---

## Building Blocks

| Block | Plain meaning |
| --- | --- |
| **Enterprise exposure graph** | The database of assets and how they connect. You can query it in advanced hunting (`ExposureGraphNodes`, `ExposureGraphEdges`). |
| **Attack surface map** | The graph as a picture |
| **Critical assets** | The things that matter most. Some are marked for you, and you can add your own. |
| **Attack paths** | Simulated routes to those assets, including from on-premises into the cloud |
| **Choke points** | Assets that many paths pass through |
| **Initiatives** | Progress by theme, with a score and a target |

**Needs:** Microsoft 365 E5, Defender Suite, or E3 with certain add-ons. Full value needs **Defender CSPM** and **Defender Vulnerability Management**. Available in the public cloud only.

---

## Why Architects Choose It

- Separate tools each give a long list. This ranks by **what leads to a critical asset**.
- It covers hybrid paths that start on-premises and end in the cloud.
- Initiatives give leaders one measure per theme.

## When to Use

- Prioritizing fixes across endpoint, identity and cloud teams.
- Showing which on-premises weakness leads to the cloud.
- Reporting exposure by initiative.

## When NOT to Use

- Responding to an attack in progress → [[Microsoft Defender XDR]].
- Checking against ISO or PCI → [[Assigning Regulatory Compliance Standards]].
- Only Azure resource settings → [[Security Posture Assessments]].

---

## Exam Tips

- "Attack path across on-premises and cloud" → **Security Exposure Management**.
- "Fix the fewest things to remove the most risk" → **choke points**.
- "Protect business-critical assets first" → **critical asset management**.
- "Track progress by theme against a target score" → **initiatives**.

## AZ-500 Overlap

AZ-500 covers Defender for Cloud attack paths. This extends the idea beyond cloud resources.

## What's New in SC-100

- Named in the outline: attack paths, attack surface reduction and initiatives.
- Expect "what should be fixed first?" rather than "how do you turn it on?"

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Exposure Management vs. Defender for Cloud attack paths** | Devices, identities, cloud and external assets together vs. cloud resources (Defender CSPM feeds both). |
| **Exposure Management vs. [[Secure Score Cheat Sheet\|Secure Score]]** | What can be reached and exploited vs. how many recommended settings are on. |
| **Exposure Management vs. [[External Attack Surface Management (EASM)\|EASM]]** | The whole picture vs. the internet-facing part, which can feed into it. |
| **Attack path vs. [[Threat Modeling\|threat model]]** | Found in a running environment vs. imagined at design time. |

---

## Keywords

- Exposure graph, attack surface map, attack path, choke point
- Critical asset, initiative, continuous threat exposure management (CTEM)

---

## Related Services

- [[Security Posture Assessments]]
- [[CSPM and CWPP]]
- [[External Attack Surface Management (EASM)]]
- [[Microsoft Defender XDR]]
- [[Microsoft Defender for Endpoint]]
- [[Secure Score Cheat Sheet]]
- [[Ransomware Resiliency and BCDR]]
- [[Security Scoring Dashboards]]

---

## References

- [What is Microsoft Security Exposure Management?](https://learn.microsoft.com/en-us/security-exposure-management/microsoft-security-exposure-management) — Microsoft Learn
- [Prerequisites](https://learn.microsoft.com/en-us/security-exposure-management/prerequisites) — Microsoft Learn
- [[Exam Objectives]]
