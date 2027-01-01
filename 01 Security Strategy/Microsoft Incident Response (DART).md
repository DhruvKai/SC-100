---
tags:
  - sc100
type: concept
domain:
  - best-practices
aliases:
  - DART
  - Microsoft Detection and Response Team
  - Microsoft Incident Response
  - CRSP
---

# Microsoft Incident Response (DART)

> [!IMPORTANT]
> - **Microsoft's emergency team for a major breach.** Call them when your own team can't cope, or can't trust its own accounts and tools.
> - Three steps: **find out how bad it is → work out which business apps to bring back → remove the attacker**.
> - **Customer breached → Microsoft Incident Response. Bug in a Microsoft product → MSRC.**
> - **Exam trap:** First step is **assess the situation**, not restore. Infected machines are **isolated**, not switched off.

## Purpose

Microsoft's own incident response team, and its published approach for investigating, containing and recovering from a major compromise.

> **Naming:** Learn says "Microsoft Incident Response team (**formerly DART/CRSP**)". The product page now calls the service **Microsoft Defender Experts Cybersecurity Incident Response**. Older questions say **DART** (Detection and Response Team).

---

## Why Architects Choose It

- In a major breach, the internal SOC may not be able to trust its own accounts and tools. An outside team can.
- Its published sequence is a design target: **assess, restore the business, remove the attacker**.
- When to call it is a **decision made before an incident**: write the escalation criteria and contacts into the response plan.

---

## When to Use

- Suspected or confirmed human-operated ransomware, or a compromised identity plane (domain controllers, Entra Connect, AD FS, Global Administrators).
- The attack or affected technology exceeds available expertise.
- Proactively: incident response planning, assessments and simulations.

## When NOT to Use

- Routine alert triage → internal SOC with [[Microsoft Defender XDR]] and [[Microsoft Sentinel]] ([[Security Operations]]).
- Automated containment → [[Playbooks and Automation Rules]] and Defender XDR attack disruption.
- Instead of having your own response plan. It adds to one.
- Vulnerabilities in Microsoft products → MSRC.

---

## Ransomware Approach: Three Key Steps

| Step | Goal | Key questions |
| --- | --- | --- |
| **1. Assess the current situation** | Understand the scope | How was it found? When? Which logs exist? Is the attacker still active? |
| **2. Identify the affected line-of-business apps** | Get systems back online | Does the app need an identity? Are there tested backups of app, configuration and data? |
| **3. Determine the compromise recovery process** | Remove the attacker from the environment | Is the control plane (typically AD DS) compromised? |

```
Assess scope → identify affected LOB apps → determine compromise recovery
```

---

## Containment and Hardening

> [!TIP]
> - **Isolate, don't switch off.** Turning a machine off destroys evidence in memory.
> - **Reset `krbtgt` twice.** The account remembers its previous password, so one reset leaves forged tickets working.

**During the incident (tactical)**

- Disable privileged accounts, except a small number of admin accounts.
- **Isolate compromised systems, but don't turn them off.**
- Isolate at least one, ideally two, **known good domain controllers in every domain**: disconnect them or power them off. This is the one exception to "don't turn it off". It stops the malware reaching a healthy copy of AD.
- **Reset `krbtgt` twice.** This clears old passwords from its history, which invalidates forged tickets.
- Limit Domain Admin sign-in to domain controllers and privileged access workstations.
- Check that every external-facing application, including VPN, requires MFA.
- Patch, and apply attack surface reduction rules.

**After the incident (strategic)**

- Passwordless or MFA, starting with the highest-impact administrators.
- Privileged access model for cloud and domain admins, and [[Windows LAPS|LAPS]] for local admin passwords ([[Securing Privileged Access]], [[Rapid Modernization Plan (RaMP)]]).
- Test backups regularly and protect them against deletion and encryption ([[Resource Guard]], [[Recovery Services Vault]]).
- Zero Trust for remote access ([[Global Secure Access]]).

> `krbtgt` timing: the ransomware guidance says twice in rapid succession, to evict an attacker. The AD forest recovery guide says wait **10 hours** between resets. Both say **twice**.

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Identity plane or business-wide compromise?"] -->|Yes| MSIR["Engage Microsoft Incident Response"]
    Q1 -->|No| Q2["Exceeds the SOC's expertise,<br/>or SOC tooling can't be trusted?"]
    Q2 -->|Yes| MSIR
    Q2 -->|No| SOC["Handle in the SOC:<br/>Defender XDR + Sentinel + playbooks"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| **Microsoft Incident Response vs. MSRC** | Responds to **a customer's** compromise vs. handles vulnerabilities in **Microsoft's own products**. |
| **Microsoft Incident Response vs. internal SOC** | Surge expertise for major incidents vs. continuous detection and routine response. |
| **Microsoft Incident Response vs. Defender Experts MDR** | Major incident response vs. ongoing managed detection and response. |
| **[[Playbooks and Automation Rules\|IR playbook]] vs. Sentinel playbook** | Written procedure for people vs. automated [[Logic Apps]] workflow. |

---

## AZ-500 Overlap

AZ-500 stops at configuring detection and response tools. When to escalate outside the organization is new.

## What's New in SC-100

- Put "when do we engage external responders" into the security strategy.
- Know the three-step ransomware approach, and the split between containment and hardening.

---

## Exam Tips

- "Widespread ransomware, internal team can't determine scope" → **Microsoft Incident Response (DART)**.
- "First step of the ransomware investigation" → **assess the current situation**, not restore.
- "Contain infected machines" → **isolate**, don't power off.
- "Invalidate forged Kerberos tickets" → reset **`krbtgt` twice**.
- MSRC is the wrong answer to any customer-breach scenario.
- Restoring without closing the entry point is incomplete.

## Common Exam Confusion

- **DART vs. MSRC**: customer incidents vs. Microsoft product vulnerabilities.
- **DART and CRSP**: two former names for what is now one team.
- **IR playbook vs. Sentinel playbook**: document vs. automation.

---

## Keywords

- DART, CRSP, Microsoft Incident Response, Defender Experts Cybersecurity Incident Response
- Assess the situation, affected line-of-business apps, compromise recovery
- Isolate but don't turn off, known good domain controller
- `krbtgt` reset twice, golden ticket
- Tactical containment vs. post-incident hardening
- Human-operated ransomware

---

## Related Services

- [[Order Questions Cheat Sheet]] — "in sequence" questions: investigation, containment, recovery and systemic identity compromise
- [[Security Operations]]
- [[Ransomware Resiliency and BCDR]]
- [[Playbooks and Automation Rules]]
- [[Securing Active Directory Domain Services (AD DS)]]
- [[Securing Privileged Access]]
- [[Rapid Modernization Plan (RaMP)]]
- [[Microsoft Defender XDR]]
- [[Microsoft Sentinel]]
- [[Security Adoption Framework (SAF)]]
- [[Attack Chain Models]]
- [[Threat Intelligence]]
- [[Zero Trust]]

---

## References

- [Microsoft Incident Response ransomware approach and best practices](https://learn.microsoft.com/en-us/security/ransomware/incident-response-playbook-dart-ransomware-approach) — Microsoft Learn
- [Detect and respond to ransomware in Azure](https://learn.microsoft.com/en-us/azure/security/fundamentals/ransomware-detect-respond) — Microsoft Learn
- [Reset the krbtgt password](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-the-krbtgt-password) — Microsoft Learn
- [Microsoft Incident Response](https://www.microsoft.com/en-us/security/business/microsoft-incident-response) — Microsoft
- [Human-operated ransomware](https://learn.microsoft.com/en-us/security/ransomware/human-operated-ransomware) — Microsoft Learn
- [[Exam Objectives]]
