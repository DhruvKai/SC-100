---
tags:
  - sc100
type: service
domain:
  - ops-identity-compliance
aliases:
  - Entra Domain Services
  - Azure AD Domain Services
  - Azure AD DS
  - Managed domain
---

# Microsoft Entra Domain Services

> [!IMPORTANT]
> - **A ready-made Active Directory domain in Azure, run by Microsoft**, for old apps that need LDAP, Kerberos or NTLM.
> - **Entra ID = modern apps. Entra Domain Services = old apps moved to Azure. AD DS = the one you run yourself.**
> - **You're never Domain Admin there**, and you can't extend the schema.
> - **Exam trap:** "Extend the **schema**" or "Domain Admin" → **AD DS on VMs**, not Entra Domain Services.

## Purpose

Managed domain join, Group Policy, LDAP and Kerberos/NTLM in Azure, without deploying or patching domain controllers.

---

## The Three Directories

| | **Entra ID** | **Entra Domain Services** | **AD DS on VMs** |
| --- | --- | --- | --- |
| Speaks | OAuth, OpenID Connect, SAML | LDAP, Kerberos, NTLM | LDAP, Kerberos, NTLM |
| Domain controllers | None | Run by Microsoft | Run by **you** |
| Domain or Enterprise Admin | — | ❌ | ✅ |
| Schema extensions | — | ❌ | ✅ |
| Group Policy, custom OUs | ❌ | ✅ | ✅ |
| Forest trusts | — | ✅ (Enterprise SKU) | ✅ |

- **Sync is one way:** AD DS → Entra ID → managed domain.
- Add **replica sets** in other regions for availability.

---

## Why Architects Choose It

- Moves legacy apps without extending the on-premises domain into Azure.
- Removes the work of running domain controllers on VMs.
- A bridge while apps are modernized, not a destination.

## When to Use

- Lift and shift of an app that needs LDAP or Kerberos.
- Cloud-only companies with one app that needs domain join.
- Closing a datacenter where the VPN exists only for authentication.

## When NOT to Use

- New or modern apps → [[Entra ID]].
- Apps that need schema changes or Domain Admin → AD DS on VMs.
- Getting on-premises users into Entra ID → [[Entra Connect and Cloud Sync]].
- Replacing the whole on-premises AD.

---

## Exam Tips

- "Legacy app", "LDAP", "NTLM" and "minimize administration" → **Entra Domain Services**.
- "Schema extension" or "Enterprise Admin" → **AD DS on VMs**.
- [[Microsoft Defender for Identity]] sensors don't go on it, because you don't control the domain controllers.
- Old name in questions: **Azure AD DS**.

## AZ-500 Overlap

Light overlap. You may have seen it as an identity option.

## What's New in SC-100

- Choose between three directories by protocol, control and effort.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Entra Domain Services vs. Entra ID** | Old protocols and domain join vs. modern sign-in. It isn't a bigger version of Entra ID. |
| **Entra Domain Services vs. AD DS on VMs** | Less work, less control vs. full control, full responsibility. |
| **Entra Domain Services vs. Entra Connect** | **Hosts** a domain vs. **copies** identities. |
| **Entra Domain Services vs. application proxy** | Gives an app in Azure a domain vs. publishes an on-premises web app ([[Microsoft Entra Application Proxy]], [[Global Secure Access]]). |

---

## Keywords

- Managed domain, LDAP, Kerberos, NTLM, domain join, Group Policy
- Lift and shift, legacy authentication, replica set

---

## Related Services

- [[Entra ID]]
- [[Entra Connect and Cloud Sync]]
- [[Securing Active Directory Domain Services (AD DS)]]
- [[Identity as the Security Perimeter]]
- [[Microsoft Defender for Identity]]
- [[Identity and Access Management (IAM)]]

---

## References

- [What is Microsoft Entra Domain Services?](https://learn.microsoft.com/en-us/entra/identity/domain-services/overview) — Microsoft Learn
- [Compare identity solutions](https://learn.microsoft.com/en-us/entra/identity/domain-services/compare-identity-solutions) — Microsoft Learn
- [[Exam Objectives]]
