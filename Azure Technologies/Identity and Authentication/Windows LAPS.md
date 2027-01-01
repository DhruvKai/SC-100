---
tags:
  - sc100
type: service
domain:
  - infrastructure
aliases:
  - LAPS
  - Local Administrator Password Solution
---

# Windows LAPS

> [!IMPORTANT]
> - **A different local admin password on every machine, changed automatically.**
> - **One stolen password opens one machine, not all of them.** That slows an attacker moving between computers.
> - **The password is backed up to Entra ID or to AD, never both.**
> - **Exam trap:** It manages **local admin** passwords, not service accounts (**gMSA**) and not cloud admin roles (**PIM**).

## Purpose

A Windows feature that manages and rotates the local administrator password on each device, and stores it where only approved admins can read it.

---

## Where the Password Goes

| Device is joined to | Back up to |
| --- | --- |
| Entra ID only | **Entra ID** |
| Active Directory only | **AD DS** |
| Both (hybrid joined) | **Either one**, not both |
| Entra registered (personal device) | Not supported |

- It can also manage the **DSRM password** on domain controllers (stored in AD).
- Built into Windows 11 and current Windows Server. It replaces the old, separately installed **Microsoft LAPS**.
- Set up through [[Intune]], Group Policy or the Windows LAPS CSP.
- Who may read it: Entra roles when it's stored in Entra ID, access control lists (and optional encryption) when it's in AD.

---

## Why Architects Choose It

- A shared local admin password turns one compromised laptop into many.
- Support staff can still get into a broken device.
- Nothing extra to install.

## When to Use

- Any fleet of Windows clients or servers with a local admin account.
- Hardening after an incident ([[Microsoft Incident Response (DART)]]).
- Limiting lateral movement in a ransomware plan.

## When NOT to Use

- Domain or cloud admin roles → [[PIM]] and the [[Privileged Access Tier Models|enterprise access model]].
- Passwords of domain service accounts → gMSA ([[Securing Active Directory Domain Services (AD DS)]]).
- Letting a standard user run one app as admin → Endpoint Privilege Management ([[Intune]]).

---

## Exam Tips

- "Same local administrator password on all computers" → **Windows LAPS**.
- "Limit lateral movement between workstations" → **Windows LAPS**.
- "Entra joined, no on-premises AD" → LAPS with **Entra ID** backup, set through Intune.
- Any answer storing it in both AD and Entra ID is wrong.

## AZ-500 Overlap

AZ-500 barely touches it. The SC-100 outline names evaluating Windows LAPS.

## What's New in SC-100

- Know the problem it solves and where it fits next to PIM and Endpoint Privilege Management.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Windows LAPS vs. [[PIM]]** | Local admin account on a device vs. Entra and Azure admin roles. |
| **Windows LAPS vs. gMSA** | Local administrator passwords vs. domain service account passwords. |
| **Windows LAPS vs. Endpoint Privilege Management** | Protects the admin password vs. lets users do one approved task without it. |
| **Windows LAPS vs. Microsoft LAPS (legacy)** | Built in, Entra ID or AD, optional encryption vs. separate install, AD only. |

---

## Keywords

- Local administrator password, rotation, lateral movement
- Pass-the-hash, DSRM password

---

## Related Services

- [[Securing Server and Client Endpoints]]
- [[Securing Active Directory Domain Services (AD DS)]]
- [[Intune]]
- [[PIM]]
- [[Privileged Access Tier Models]]
- [[Securing Privileged Access]]
- [[Ransomware Resiliency and BCDR]]

---

## References

- [What is Windows LAPS?](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview) — Microsoft Learn
- [[Exam Objectives]]
