---
tags:
  - sc100
type: concept
domain:
  - identity
aliases:
  - External Identities
  - B2B collaboration
  - B2B direct connect
  - Azure AD B2C
  - Microsoft Entra External ID
  - Entra External ID
  - Cross-tenant access settings
  - Cross-tenant synchronization
  - Guest users
---

# External Identities (B2B and B2C)

> [!IMPORTANT]
> - **Partner → B2B collaboration**: they get a guest account in your directory.
> - **Teams shared channels without guest accounts → B2B direct connect**: both organizations must switch it on.
> - **Customers of your app → External ID, external tenant**: a separate directory. Azure AD B2C is the older version.
> - **Your own company's other tenants → cross-tenant synchronization.**
> - **Exam trap:** "**No guest accounts**" → **B2B direct connect**, and **both** organizations must allow it.

## Purpose

Choose how people **outside your workforce** (partners, other tenants of your company, customers) get access to your apps and data, and how much of their lifecycle you own.

---

## The Four Options at a Glance

| | **B2B collaboration** | **B2B direct connect** | **Cross-tenant synchronization** | **External ID (external tenant)** / Azure AD B2C |
| --- | --- | --- | --- | --- |
| Who it's for | Partners, vendors, contractors | Users in **another Entra org** | **Your own** company's other tenants (M&A, subsidiaries) | **Consumers / business customers** of your app |
| Object in **your** directory? | ✅ Yes, a user object (UserType **Guest** by default) | ❌ **No**: no presence in your tenant | ✅ Yes, B2B users created **automatically** (external **member** by default) | ✅ Yes, customer accounts, but in a **separate tenant** |
| Their sign-in identity | Own Entra, Microsoft account, Google, email one-time passcode, SAML/WS-Fed IdP | **Only** a Microsoft Entra account | Their home Entra account | Local account (email/password) or social (Google, Facebook…) |
| Apps supported | **Any** app (SaaS, M365, custom, SharePoint, Teams as guest) | **Teams Connect shared channels only** (no plans to extend) | Any app (they're B2B collaboration users) | Your **customer-facing** apps |
| Setup | One-sided invite (or self-service sign-up) | **Both** orgs must enable it, inbound **and** outbound | Configure in source tenant (push) plus inbound setting in target | Create an **external tenant** |
| Default state | **Allowed** with all Entra orgs | **Blocked** both ways | Off | n/a |
| Who manages lifecycle | You (guest object): access reviews, entitlement mgmt | **Their** home org; you see sign-in logs only | Automated (create / update / **delete**) | You (CIAM), customer self-service |

---

## B2B Collaboration (you already know this, so only exam-relevant points)

- Guest = a **real user object** in your tenant. That means you can put it in groups, assign apps, run **access reviews**, and include it in **[[Entitlement Management|entitlement management]]** (connected organizations).
- Your **Conditional Access** applies. Use **inbound trust settings** to accept MFA and device claims from the partner's tenant, so guests don't register MFA twice.
- Controlled in two places:
  - **External collaboration settings**: who can invite, guest user access level, **allow/deny domain lists**.
  - **Cross-tenant access settings**: per-organization inbound/outbound for *Entra* tenants.
- **Email one-time passcode** = fallback for anyone without a supported IdP.
- **SAML/WS-Fed IdP federation** = the partner has a non-Entra IdP (e.g., their own AD FS / Okta).
- Cost: **MAU-based** (External ID core free for the first **50,000 MAU**).

## B2B Direct Connect (the new one)

**What it is:** a **mutual, two-way trust** between two Microsoft Entra organizations. Their users sign in with their **home account** and get a token for your tenant. **No guest object is ever created.**

- **Only works with Teams Connect shared channels.** That's the whole use case. If the question isn't about Teams shared channels, it isn't direct connect.
- **Both** organizations must configure **cross-tenant access settings**: you allow **inbound**, they allow **outbound**. Default is **blocked** both ways.
- **MFA:** your Conditional Access still applies, but external users **can't register MFA in your tenant**. You **must trust MFA from their home tenant** (inbound trust settings), or they're **blocked**.
- Requires **Entra ID P1 in both tenants**.
- **Visibility trade-off:** the users aren't in your directory.
  - Sign-in logs show cross-tenant access type **"B2B direct connect"** (in both tenants).
  - The **Teams admin center** shows shared-channel external members.
  - Teams audit logs stay in the **resource** tenant.
  - Access reviews **can** cover direct connect users added to shared channels.
- **Not across Microsoft clouds** (commercial ↔ Gov/21Vianet). That needs B2B collaboration.
- **Not for** Microsoft accounts, Google, or other non-Entra identities.

## Cross-Tenant Access Settings (the control panel for both)

> [!TIP]
> - **Inbound** = their people coming to us. **Outbound** = our people going to them. **Trust settings** = accept the MFA they already did at home.
> - **Tenant restrictions** are different: they stop **foreign accounts** being used on **our** devices and network.

| Setting | What it controls |
| --- | --- |
| **Default settings** | Baseline for every external Entra org. Defaults: B2B collaboration **on**, B2B direct connect **off** |
| **Organizational settings** | Override per partner tenant ID |
| **Inbound access** | External users coming **into** your tenant |
| **Outbound access** | **Your** users going **out** to other tenants |
| **Trust settings** (inbound) | Accept **MFA**, **compliant device**, **Entra hybrid joined** claims from the other tenant |
| **Automatic redemption** | Suppress the consent prompt (needs to be set both sides) |
| **Cross-tenant sync** | Allow users to be synced **in** from that tenant (inbound only) |
| **Microsoft cloud settings** | B2B collaboration with Azure Government / 21Vianet tenants |

> **Tenant restrictions v2 is separate.** It stops **your users** using **foreign tenant accounts** on **your devices/network** (data exfiltration). Cross-tenant settings don't affect it. With [[Global Secure Access]] it becomes **Universal Tenant Restrictions** (no proxy needed).

## Cross-Tenant Synchronization and Multitenant Organization

- For **one company with several tenants** (mergers, subsidiaries, regional tenants).
- **Automates** creating, updating and **deleting** B2B collaboration users across tenants. It's a **one-way** push from source to target, per configuration.
- Users can land as **external members** (default), so they get member-like experiences such as the Teams/Viva Engage people search.
- Replaces scripts and manual guest invitations, and handles **deprovisioning** automatically.

## B2C → Microsoft Entra External ID (Customer Identity, CIAM)

- **Azure AD B2C** is a separate tenant for customer-facing apps: sign-up/sign-in user flows, custom policies (Identity Experience Framework), social IdPs.
- **End of sale:** since **1 May 2025**, B2C P1/P2 can't be bought by **new** customers. Existing customers are supported **until at least May 2030**.
- **Successor:** **Microsoft Entra External ID**, with two tenant configurations:

| Configuration | Purpose |
| --- | --- |
| **Workforce tenant** | Your employees plus **B2B** guests/partners (this is where B2B collaboration and direct connect live) |
| **External tenant** | **Exclusively** apps for **consumers or business customers** (CIAM, the B2C replacement) |

- Why a **separate** tenant: it isolates customer identities from the workforce. A customer-identity breach can't touch employee accounts, and millions of customers don't sit next to your admins.

---

## Cheat Sheet: Which One?

```
Who needs access?
│
├─ CUSTOMERS / consumers signing up to your app (millions, social login, self-service)
│     → Microsoft Entra External ID, EXTERNAL tenant
│       (Azure AD B2C only if existing, since it's no longer sold to new customers)
│
├─ PARTNER / vendor / contractor needs your apps, SharePoint, Teams team, Azure resources
│     → B2B COLLABORATION (guest account)
│       Partner has a non-Entra IdP?           → SAML/WS-Fed federation
│       Partner has no IdP at all?             → Email one-time passcode
│       Approval workflow + expiring access?   → Entitlement management (connected orgs)
│       Periodically remove stale guests?      → Access reviews
│
├─ Another ENTRA org, ONLY collaborating in TEAMS SHARED CHANNELS, no guest accounts wanted
│     → B2B DIRECT CONNECT  (both sides enable + trust their MFA)
│
├─ YOUR OWN company's multiple tenants, users must appear automatically and be removed when they leave
│     → CROSS-TENANT SYNCHRONIZATION (+ multitenant organization)
│
├─ Stop YOUR users signing in to OTHER tenants with foreign accounts (exfiltration)
│     → TENANT RESTRICTIONS v2  (Universal Tenant Restrictions via Global Secure Access)
│
├─ Partner/MSP needs to MANAGE your AZURE resources from their tenant
│     → Azure Lighthouse  (not B2B: delegated resource management)
│
└─ CSP partner needs admin roles in your M365 tenant
      → GDAP (granular delegated admin privileges), not guest accounts
```

### Scenario → answer

| Scenario wording | Answer |
| --- | --- |
| "Partner users must access a **SharePoint site** / **app** / **Teams team**" | B2B collaboration |
| "Users from another org in **Teams shared channels**, **without guest accounts** / without managing their lifecycle" | B2B direct connect |
| "Partner must not have to **register MFA again** in our tenant" | Cross-tenant **inbound trust settings** (trust MFA) |
| "Allow collaboration only with **specific partner tenants**" | Cross-tenant access **organizational settings** (or allow-list domains in external collaboration settings) |
| "Block **our** users accessing **other** tenants' resources" | **Outbound** cross-tenant settings (control via your tenant) / **Tenant restrictions v2** (enforced on devices/network) |
| "Subsidiary tenants: auto-provision and deprovision users across tenants" | Cross-tenant synchronization |
| "Customer-facing web app, **social sign-in**, self-service sign-up, **branding**" | External ID **external tenant** |
| "Separate customer identities from employees" | External ID external tenant (separate IdP) |
| "Partner has **Okta / AD FS**" | B2B collaboration + **SAML/WS-Fed federation** |
| "External user has **no** Entra/Microsoft/Google account" | B2B collaboration + **email one-time passcode** |
| "Guests should request access packages and **expire** automatically" | [[Entitlement Management]] (connected organizations) |
| "Collaborate with an **Azure Government** tenant" | B2B **collaboration** + Microsoft cloud settings (direct connect not supported cross-cloud) |

---

## Why Architects Choose It

- **Lifecycle ownership** is the real decision. B2B collaboration = **you** own a guest object (and its cleanup). Direct connect = the **home org** owns everything, and you only grant channel access. Cross-tenant sync = **automated** ownership.
- **Isolation:** customers go in a **separate external tenant**, never in the workforce tenant.
- **Zero Trust:** apply [[Conditional Access]] to every external identity. Trust partner MFA/device claims only from partners you've **explicitly** configured.

## When to Use

- B2B collaboration: default for any partner access to any app.
- B2B direct connect: Teams shared channels with a trusted Entra partner, avoiding guest sprawl.
- Cross-tenant sync: multi-tenant enterprise.
- External ID external tenant: any new customer-facing app.

## When NOT to Use

- Direct connect for anything **outside Teams shared channels**, or with non-Entra partners, or across clouds.
- B2C for **new** deployments, since it's no longer sold. Use External ID.
- Putting **customers** in the **workforce** tenant as guests.
- Guest accounts to let a partner **manage Azure resources at scale**. Use [[Network Watcher and Lighthouse|Azure Lighthouse]].

---

## Exam Tips

- **"Without adding guests" + Teams shared channels** → B2B direct connect.
- Direct connect needs **both sides**, is **blocked by default**, and needs **MFA trust**.
- B2B collaboration is **allowed by default** with all Entra orgs.
- **Customers** → External ID **external** tenant. **Partners** → **workforce** tenant B2B.
- B2C = legacy, **no new sales** since May 2025.

## AZ-500 Overlap

You know guest invitations, external collaboration settings, guest access restrictions and Conditional Access for guests. New here: **direct connect**, **cross-tenant access settings** as an architecture control, **cross-tenant sync**, and the **External ID** workforce vs. external split.

## What's New in SC-100

- Choosing the external-identity model by **who owns lifecycle** and **which app** (Teams shared channels vs. everything).
- Designing **trust** (MFA/device claims) between tenants instead of double registration.
- Separating **CIAM** from workforce identity as an [[Identity as the Security Perimeter|IdP-isolation]] decision.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **B2B collaboration vs. B2B direct connect** | Guest **object in your tenant**, any app, one-sided invite, on by default **vs.** **no object**, **Teams shared channels only**, mutual opt-in, off by default |
| **B2B collaboration vs. External ID external tenant (B2C successor)** | Partners in your **workforce** tenant **vs.** customers in a **separate** tenant with self-service sign-up |
| **Azure AD B2C vs. Entra External ID** | Legacy CIAM (no new sales since May 2025, supported to ≥ May 2030) **vs.** current CIAM product |
| **Cross-tenant access settings vs. Tenant restrictions v2** | Who can collaborate **between tenants** (identity-level) **vs.** stopping your users using **foreign accounts** on your **devices/network** |
| **Cross-tenant sync vs. B2B invitations** | Automated create/update/**delete** across your own tenants **vs.** manual or one-off guest invites |
| **B2B vs. Azure Lighthouse** | Users accessing **apps/data** **vs.** a service provider **managing Azure resources** across tenants |
| **Teams shared channel vs. Teams guest access** | Direct connect (no tenant switch, no guest) **vs.** B2B collaboration (guest, switches tenant) |

---

## Keywords

- Guest user, UserType Guest, invitation redemption, email one-time passcode, SAML/WS-Fed federation
- B2B direct connect, Teams Connect **shared channels**, mutual trust, no guest object
- Cross-tenant access settings: default / organizational, inbound / outbound, **trust settings** (MFA, compliant device, hybrid joined), automatic redemption
- Cross-tenant synchronization, multitenant organization, external member
- Tenant restrictions v2, Universal Tenant Restrictions
- Microsoft Entra External ID, workforce tenant vs. **external tenant**, CIAM, Azure AD B2C, user flows, custom policies
- Monthly active users (MAU), first 50,000 free

---

## Related Services

- [[Lab 04 - Cross-tenant Synchronization]] — practice questions from the official SC-100 GitHub lab
- [[Conditional Access Design and Deployment]]
- [[Entra ID]]
- [[Conditional Access]]
- [[Identity as the Security Perimeter]]
- [[Global Secure Access]]
- [[Identity and Access Management (IAM)]]
- [[Zero Trust]]
- [[PIM]]
- [[Network Watcher and Lighthouse]]
- [[Securing Microsoft 365]]
- [[Entra Connect and Cloud Sync]] — syncs YOUR workforce from on-prem AD; External ID is for outsiders.
- [[Evaluating Network Security and SSE Solutions]] — inbound, outbound, trust and tenant restrictions side by side

---

## References

- [B2B direct connect overview](https://learn.microsoft.com/en-us/entra/external-id/b2b-direct-connect-overview) — Microsoft Learn
- [Cross-tenant access overview](https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-overview) — Microsoft Learn
- [External Identities overview](https://learn.microsoft.com/en-us/entra/external-id/external-identities-overview) — Microsoft Learn
- [Cross-tenant synchronization overview](https://learn.microsoft.com/en-us/entra/identity/multi-tenant-organizations/cross-tenant-synchronization-overview) — Microsoft Learn
- [Azure AD B2C FAQ](https://learn.microsoft.com/en-us/azure/active-directory-b2c/faq) — Microsoft Learn (end-of-sale dates)
