---
tags:
  - sc100
type: concept
domain:
  - identity
aliases:
  - Entra Connect
  - Microsoft Entra Connect
  - Entra Connect Sync
  - Entra Cloud Sync
  - Microsoft Entra Cloud Sync
  - Azure AD Connect
  - Hybrid identity sync
  - Entra Sync
---
# Entra Connect and Cloud Sync

> [!IMPORTANT]
> - **Sync copies your own staff from on-premises AD into Entra ID**, so one account works in both places.
> - **Your staff → sync. Partners and customers → External ID.**
> - **Cloud Sync is the default. Choose Connect Sync only when the question names something Cloud Sync can't do.**
> - **Exam trap:** "Detect leaked passwords" with pass-through authentication or AD FS → also turn on **password hash sync**. Sign-in doesn't have to change.

## Purpose

Synchronize on-prem AD DS users, groups and devices into [[Entra ID]] (hybrid identity), and choose between the server-based **Connect Sync** and the agent-based **Cloud Sync**.

---

## Cheat Sheet: Sync vs. External ID

| | **Entra Connect Sync / Cloud Sync** | **Entra External ID** ([[External Identities (B2B and B2C)\|details]]) |
| --- | --- | --- |
| Who | **Your employees** (workforce) | **Partners** (B2B) and **customers** (CIAM) |
| Where accounts come from | On-prem **AD DS** | Partner's own IdP, social account, email OTP, or self sign-up |
| Direction | AD → Entra ID (plus password/group writeback) | Invitation, federation or sign-up. **Nothing syncs from AD.** |
| Result in your tenant | **Member** users (same UPN, same password via PHS) | **Guest** users (B2B) or customer accounts in a **separate external tenant** |
| Lifecycle owner | You (HR → AD → sync) | Partner's home org (B2B), or the customer (self-service) |
| Typical trigger words | "on-premises AD", "hybrid", "same credentials", "single identity" | "partner", "vendor", "guest", "customer", "consumer", "social sign-in" |

### Which one?

```
Users exist in ON-PREM AD and need cloud access with the same identity
  → Entra Sync
       New deployment / disconnected forests (M&A) / need HA / lightweight agent → CLOUD SYNC
       Need PTA config, device writeback, attribute merge from multiple sources,
         advanced custom sync rules, cross-forest references, >150K objects per domain → CONNECT SYNC

Your employees in ANOTHER ENTRA TENANT of your company must appear in this one
  → Cross-tenant synchronization  (Entra-to-Entra, NOT Entra Connect)

PARTNER / vendor users need your apps
  → External ID: B2B collaboration (Teams shared channels only → B2B direct connect)

CUSTOMERS sign up to your app
  → External ID: external tenant  (Azure AD B2C only if you already have it)

Legacy app in Azure needs LDAP / Kerberos / NTLM, no domain controllers to run
  → Entra Domain Services  (a managed domain, NOT a sync tool)
```

### Scenario → answer

| Scenario | Answer |
| --- | --- |
| "Users sign in to Microsoft 365 with their **on-prem AD credentials**" | Entra Sync + **PHS** (or PTA) |
| "Merged company has a **disconnected AD forest**, minimal on-prem infrastructure" | **Cloud Sync** |
| "Sync must survive a server failure" | **Cloud Sync** (multiple active agents). Connect Sync is a single active server with a **staging** server. |
| "Need **pass-through authentication**" | Configured via **Connect Sync**. PTA keeps working after migrating to Cloud Sync, but Cloud Sync can't configure it. |
| "Need **device writeback**" | **Connect Sync**. Not in Cloud Sync; Microsoft points to Cloud Kerberos Trust instead. |
| "Users reset passwords in the cloud and it must reach AD" | **Password writeback** (both) + SSPR |
| "Consultants from a partner need access to a SharePoint site" | **External ID B2B**, not sync |
| "Subsidiary in another Entra tenant: auto-create and remove its users here" | **Cross-tenant sync** |
| "Customers log in with Google or Facebook" | **External ID external tenant** |

---

## Connect Sync vs. Cloud Sync

| | **Connect Sync** | **Cloud Sync** |
| --- | --- | --- |
| Architecture | Full **on-prem server** app (sync engine + SQL). Config lives **on the server**. | Lightweight **provisioning agent**, outbound-only. Config lives **in Entra ID**, managed in the admin center. |
| High availability | One active server (+ staging). Learn calls it "a single point of failure". | **Multiple active agents** |
| Disconnected forests | ❌ | ✅ |
| Scale | Unlimited per domain, 250K-member groups | **150K objects per domain**, 50K-member groups |
| PHS / password writeback / Exchange hybrid / group writeback v1 | ✅ | ✅ |
| PTA configuration | ✅ | ❌ (keeps working after migration) |
| Device writeback | ✅ | ❌ |
| Merge attributes from multiple sources, advanced sync rules, cross-forest references | ✅ | ❌ (basic expression-builder mapping only) |
| Group provisioning **from Entra to AD** | ❌ | ✅ |
| Microsoft's direction | Legacy path | **Recommended**: "the future of synchronization for Microsoft" |

Azure AD Connect **V1** was retired on 31 Aug 2022.

---

## On-premises Is Down: Who Can Still Sign In?

| Sign-in method | Microsoft 365 sign-in still works? | Leaked-credential reports? |
| --- | --- | --- |
| **PHS** | ✅ | ✅ |
| **PTA** | ❌, needs the on-premises agents and a domain controller | Only if PHS is also on |
| **AD FS** | ❌, needs the on-premises servers | Only if PHS is also on |

- PHS as a backup is **not automatic**. Turn it on beforehand, then **switch by hand** in Entra Connect.
- **Trap:** "add more PTA agents" protects against one agent failing, not against losing the whole site.

---

## Why architects choose it

- **Cloud Sync** removes a heavy Tier 0 server and moves configuration into the cloud. It handles M&A forests and gives HA by default.
- **Connect Sync** is still needed for features Cloud Sync lacks (PTA setup, device writeback, complex rules, very large directories).
- Sync infrastructure is **Control plane** ([[Privileged Access Tier Models|Enterprise Access Model]]). Whoever owns the sync server can affect every synced identity, so harden it like a domain controller.
- Sync is also the foundation for the authentication choice (PHS / PTA / federation). SC-100 prefers **PHS** so authentication stays inside Entra ID's signals ([[Identity as the Security Perimeter]]).

## When to use

- Hybrid organization with on-prem AD that wants one identity for on-prem and cloud.
- Migrating off AD FS federation to PHS or PTA.
- M&A: bring a newly acquired AD forest into Entra ID (Cloud Sync).

## When NOT to use

- Granting **partners or customers** access → [[External Identities (B2B and B2C)|External ID]].
- Syncing between **two Entra tenants** → cross-tenant synchronization.
- Cloud-only organization with no AD DS.
- Giving Azure VMs a domain without running DCs → [[Microsoft Entra Domain Services|Entra Domain Services]].

---

## Exam Tips

- **"On-premises" + "employees"** in the question → sync. **"Partner" / "customer"** → External ID.
- Cloud Sync is the default recommendation. Pick **Connect Sync** only when the question names a feature Cloud Sync lacks.
- **Protect the Entra Connect server as Tier 0 / Control plane.** [[Microsoft Defender for Identity]] sensors go on **both active and staging** Connect servers.
- PHS also enables **leaked credential detection** in [[Identity Protection]] and works as a backup if on-prem authentication fails. **Using PTA or AD FS? Turn on PHS alongside it**: sign-in doesn't change, and leaked credentials start being detected (only for leaks found from then on).
- Cross-tenant sync and Entra Connect are different tools. Both "sync", but one is Entra→Entra, the other AD→Entra.

## AZ-500 overlap

AZ-500 covered installing Entra Connect and choosing PHS vs. PTA vs. federation. Assumed known.

## What's new in SC-100

- Choosing **Cloud Sync vs. Connect Sync** as an architecture decision (HA, forests, feature gaps).
- Treating sync servers as **Control plane** assets in the privileged access design.
- Separating **workforce** identity (sync) from **partner and customer** identity (External ID).

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| Entra Sync vs. External ID | Sync = your workforce from AD. External ID = partners and customers. They never solve the same problem. |
| Connect Sync vs. Cloud Sync | Server + local config + full features vs. lightweight agents + cloud config + HA + disconnected forests. |
| Entra Connect vs. cross-tenant sync | AD → Entra vs. Entra tenant → Entra tenant (B2B users). |
| Entra Connect vs. Entra Domain Services | Connect **copies** identities into the cloud. Domain Services **hosts** a managed AD-compatible domain for legacy apps. |
| PHS vs. PTA vs. federation | Hash of the hash in the cloud vs. on-prem agents validate the password vs. AD FS. SC-100 prefers PHS. See [[Identity as the Security Perimeter]]. |

## Keywords

- Hybrid identity, on-premises AD DS, same credentials, single identity
- Entra Connect Sync, staging server, sync rules, device writeback
- Entra Cloud Sync, provisioning agent, disconnected forests, multiple active agents
- Password hash sync (PHS), pass-through authentication (PTA), password writeback
- Azure AD Connect (old name)
- vs. External ID, B2B, cross-tenant synchronization, Entra Domain Services

---

## Related Services

- [[Entra ID]]
- [[External Identities (B2B and B2C)]]: outsiders, not your workforce
- [[Identity as the Security Perimeter]]: PHS vs. PTA vs. federation
- [[Securing Active Directory Domain Services (AD DS)]]: the on-prem source
- [[Privileged Access Tier Models]]: sync servers are Control plane
- [[Microsoft Defender for Identity]]: sensors on Connect servers
- [[Identity Protection]]: leaked credentials need PHS
- [[CertCrush Domain 2 - Operations, Identity and Compliance]]: hybrid sign-in and Conditional Access design
- [[Conditional Access]]

## References

- [What is Microsoft Entra Cloud Sync?](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync) — Microsoft Learn
- [Connect Sync to Cloud Sync decision guide](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/connect-to-cloud-sync-decision-guide) — Microsoft Learn (comparison table, read 2026-11-30)
- [What is Microsoft Entra Connect?](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect) — Microsoft Learn
