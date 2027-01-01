---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
aliases:
  - Conditional Access conditions
  - Conditional Access grant controls
  - Conditional Access session controls
  - Token protection
  - Device code flow
  - Authentication flows
  - Filter for devices
  - Named locations
---

# Conditional Access Policy Components

> [!IMPORTANT]
> - Every policy is one sentence: **WHO** (users / workload identities) + **WHAT** (target resources) + **WHERE / HOW** (network and conditions) → **THEN** (grant or block) + **WHILE** (session controls).
> - **Policies run after the first factor** (password). Conditional Access doesn't stop password guessing. It decides what happens **after** a correct password.
> - **All matching policies apply. Block wins. Every grant requirement from every matching policy must be met.**
> - **Exclude beats include.**
> - Licence: **P1** for Conditional Access. **P2** for user-risk and sign-in-risk conditions. **Workload Identities Premium** for policies on service principals.
> - **Exam trap:** "Phishing-resistant" → **authentication strength**. Plain "Require MFA" also accepts weak methods.

> [!TIP]
> **Memory hook: "Who, What, Where, Then, While."**
> - **Who** = users, groups, built-in roles, guests, workload identities
> - **What** = apps / all resources / user actions / authentication context
> - **Where/How** = network location, device platform, client app, risk, device filter, auth flow
> - **Then** = block, or grant with MFA / auth strength / compliant device / app protection…
> - **While** = session: sign-in frequency, App Control, token protection, CAE…

## Purpose

Know every building block of a Conditional Access policy well enough to pick the right one from a scenario's wording.

---

## 1. The Shape of a Policy

```mermaid
flowchart LR
    subgraph A["Assignments"]
        W["👤 Who<br/>users, groups, built-in roles,<br/>guests, workload identities"]
        T["🎯 What<br/>all resources, apps,<br/>user actions, auth context"]
        N["🌐 Network<br/>named / trusted locations,<br/>compliant network"]
    end
    subgraph C["Conditions"]
        R["Risk: user, sign-in, insider"]
        D["Device platform, filter for devices"]
        CA["Client apps (legacy auth)"]
        AF["Authentication flows<br/>(device code, auth transfer)"]
    end
    subgraph X["Access controls"]
        G["Grant: block or<br/>require MFA / strength / device / app…"]
        S["Session: sign-in frequency,<br/>App Control, token protection, CAE…"]
    end
    A --> C --> X
```

---

## 2. Assignments: Who and What

| Block | Options | Exam notes |
| --- | --- | --- |
| **Users** | All users, users, groups, **built-in directory roles**, guest/external user types | **Custom roles and administrative units can't be targeted.** Emergency access accounts are **excluded** |
| **Workload identities** | **Single-tenant service principals** | Needs **Workload Identities Premium**. Managed identities and multitenant SaaS apps **can't** be targeted. Typical control: **block outside known IPs** |
| **Agent identities** | Entra Agent ID agents (preview) | [[Microsoft Entra Agent ID]] |
| **Target resources** | **All resources** (formerly "All cloud apps"), selected apps | Zero Trust design targets **All resources**, then excludes |
| **User actions** | **Register security information**, **Register or join devices** | "Only register MFA from a trusted location / compliant device" → user action **Register security information** |
| **Authentication context** | Tags like `c1` used **inside** apps (SharePoint sites, PIM activation, Defender for Cloud Apps) | [[Authentication Context]] |
| **Global Secure Access traffic** | Internet / Microsoft / Private Access traffic profiles | [[Global Secure Access]] |

**Network (locations):**
- **Named locations**: IP ranges or countries. IP ranges can be marked **trusted**. Trusted locations reduce sign-in risk and can satisfy "only from the office" requirements.
- **Countries** location uses IP-to-country, or optionally the **GPS** location from Authenticator.
- **Compliant network**: traffic came through the organization's [[Global Secure Access]] tunnel. It replaces fragile IP lists and supports **tenant restrictions**.

---

## 3. Conditions: Under What Circumstances

| Condition | What it checks | Classic use |
| --- | --- | --- |
| **User risk** (P2) | Probability the **account** is compromised (leaked credentials…) | High → **require risk remediation / secure password change** |
| **Sign-in risk** (P2) | Probability **this sign-in** isn't the owner (anonymous IP, impossible travel…) | Medium+ → **require MFA** |
| **Insider risk** | Purview **Adaptive Protection** risk level | Elevated → block or restrict ([[Insider Risk Management]]) |
| **Device platforms** | Android, iOS, Windows, macOS, Linux… | **Block unknown/unsupported platforms** |
| **Client apps** | Browser, mobile/desktop (modern auth), **Exchange ActiveSync**, **Other clients** | Select EAS + Other clients → **Block** = **block legacy authentication** |
| **Filter for devices** | Device attributes (`trustType`, `isCompliant`, `extensionAttribute1-15`, model…) | Admins only from **PAWs** tagged with an extension attribute ([[Securing Privileged Access]]) |
| **Authentication flows** | **Device code flow**, **authentication transfer** (QR from PC to phone) | **Block device code flow** (phishing technique). Allow only for Teams Rooms / shared devices |

> [!WARNING]
> **Device code flow** = "go to microsoft.com/devicelogin and enter this code". Attackers send the code in a phishing message, so the **victim** signs in and the **attacker's** device gets the token. Block it with the **Authentication flows** condition. Microsoft-managed policies and security defaults block it too.

---

## 4. Grant Controls: Then What?

| Grant | Meaning | When it's the answer |
| --- | --- | --- |
| **Block access** | Deny | Legacy auth, device code flow, unwanted countries, high-risk with no remediation |
| **Require MFA** | Any registered MFA method | Basic MFA requirement |
| **Require authentication strength** | **Which** methods count: MFA / passwordless / **phishing-resistant** (FIDO2, passkeys, Windows Hello, CBA) | "Admins must use **phishing-resistant** MFA" → [[Authentication Methods and Strengths]] |
| **Require device marked as compliant** | [[Intune]] compliance (can include Defender for Endpoint machine risk) | "Only from **managed, healthy** devices" |
| **Require Microsoft Entra hybrid joined device** | Domain-joined + registered in Entra | "Only **corporate domain** PCs" (no compliance check) |
| **Require app protection policy** | Intune MAM-protected app (BYOD phones) | "Corporate data on **personal** phones only in protected apps" |
| ~~Require approved client app~~ | **Retired 30 June 2026**, no longer enforced | Migrate to **Require app protection policy** |
| **Require risk remediation** | Fixes **user risk**: secure password change (or passwordless re-auth), forced every time | "Users at high risk must self-remediate" |
| **Require password change** | Older user-risk remediation control | Same idea. Must target All resources, can't combine |
| **Terms of use** | User must accept a ToU document | Guests / contractors acceptance |

- **Multiple controls:** **Require all** (AND) or **Require one** (OR). Example: "compliant device **or** hybrid joined".
- **Custom controls** (preview): third-party MFA providers. Being superseded by **external authentication methods**.

---

## 5. Session Controls: While Signed In

| Session control | What it does | When it's the answer |
| --- | --- | --- |
| **Application enforced restrictions** | SharePoint/Exchange give **browser-only, no download** on unmanaged devices | "Unmanaged devices can read but not download in SharePoint" (simple, M365 only) |
| **Conditional Access App Control** | Routes the session through [[SaaS Application Discovery and Control\|Defender for Cloud Apps]] reverse proxy: block download, protect on download, monitor | "Block download/copy/print **in real time** for any app" |
| **Sign-in frequency** | Force reauthentication every X hours, or **every time** | Unmanaged devices, sensitive apps, risky sign-ins |
| **Persistent browser session** | Allow/deny "stay signed in" after the browser closes | **Never persistent** on unmanaged/shared devices |
| **Customize continuous access evaluation** | Turn on **strict location enforcement**, or disable CAE | [[Continuous Access Evaluation]] |
| **Disable resilience defaults** | During an Entra outage, don't extend existing sessions | Highest-security apps that prefer failing closed |
| **Require token protection for sign-in sessions** | Binds the sign-in session token to the device | "Stop **stolen token replay** / pass-the-cookie". Windows native apps (GA): Exchange, SharePoint, Teams, AVD, Windows 365. **Not browsers** |
| **Use Global Secure Access security profile** | Apply web-filtering profile per user/context | [[Global Secure Access\|Entra Internet Access]] |

> [!TIP]
> **Grant = the door. Session = the rules inside the room.**
> - "Must use MFA / compliant device to get in" → **grant**.
> - "Can get in but can't download / must re-sign-in hourly / token bound to device" → **session**.

---

## 6. How Policies Are Evaluated

```mermaid
flowchart TD
    S["User completes first factor (password / passkey)"] --> P1["Phase 1: collect signals,<br/>find ALL policies that apply<br/>(report-only logged too)"]
    P1 --> B{"Any applicable policy BLOCKS?"}
    B -->|Yes| X["❌ Blocked"]
    B -->|No| G["Phase 2: satisfy every grant requirement<br/>from every enabled policy<br/>(MFA, device, ToU…)"]
    G --> OK{"All satisfied?"}
    OK -->|Yes| A["✅ Access + session controls applied"]
    OK -->|No| X
```

- **No policy applies → access is allowed** (Conditional Access is not deny-by-default). That's why the Zero Trust design targets **All users + All resources**.
- **Exclusions win** over inclusions, so a broad exclusion group is a big gap. Review it.
- **Report-only** policies are evaluated and logged, but never enforced.
- **Policy limit:** 240 per tenant.

---

## 7. Licensing Cheat Sheet

| Feature | Licence |
| --- | --- |
| Conditional Access, named locations, device compliance, authentication strength, authentication context, token protection, CAE | **Entra ID P1** |
| User-risk and sign-in-risk conditions, risk remediation | **Entra ID P2** ([[Identity Protection]]) |
| Policies for service principals | **Workload Identities Premium** |
| Conditional Access App Control session | **Defender for Cloud Apps** |
| Insider risk condition | P2 + **Purview Insider Risk Management** |
| Compliant network | **Global Secure Access** licence |

---

## Why Architects Choose It

- The components let one engine enforce Zero Trust's **verify explicitly** across identity, device, location, risk and app, without per-app logic.
- Picking the **right block** matters: grant vs. session, auth strength vs. plain MFA, compliant vs. hybrid joined, app protection vs. device compliance.

## When to Use

- Translating a requirement ("only managed devices", "phishing-resistant for admins", "no downloads on BYOD") into concrete policy settings.

## When NOT to Use

- Authorization inside a resource → **RBAC**. Privilege duration → [[PIM]]. Data protection after download → **Purview sensitivity labels**.
- Defending against **password spray** at the first factor → that's **smart lockout**, password protection and passwordless. Conditional Access runs **after** the first factor.

---

## Exam Tips

| Wording | Component |
| --- | --- |
| "Phishing-resistant MFA for admins" | Grant: **authentication strength** (phishing-resistant), targeting **built-in roles** |
| "Block legacy authentication" | Condition: **client apps** (Exchange ActiveSync + Other clients) → **Block** |
| "Prevent device code phishing" | Condition: **authentication flows → device code flow** → **Block** |
| "MFA registration only from trusted locations" | Target: **user action → Register security information** + network |
| "Compliant device **or** domain-joined" | Grant: compliant **OR** hybrid joined, **require one** |
| "BYOD phones: corporate data only in Outlook/Teams with protection" | Grant: **require app protection policy** |
| "Unmanaged devices: browse SharePoint, no download" | Session: **application enforced restrictions** (or CA App Control for any app) |
| "Stolen session token replayed from another device" | Session: **token protection** |
| "Service principal used only from our datacenter IPs" | **Workload identity** policy: block outside named location |
| "Admins only from PAWs" | Condition: **filter for devices** (extension attribute) |

---

## AZ-500 Overlap

AZ-500 covers creating policies with users, apps, conditions, MFA and compliant-device grants. New here: **authentication strength vs. MFA**, **authentication flows**, **token protection**, **filter for devices**, **workload identity** targeting, the **approved client app retirement**, and the precise **evaluation logic**.

## What's New in SC-100

- Mapping requirement wording → exact component, especially **grant vs. session**.
- Newer controls: **token protection**, **authentication flows**, **require risk remediation**, **compliant network**, **Global Secure Access security profile**.
- Policies for **workload** and **agent** identities.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Require MFA vs. authentication strength** | Any MFA method vs. a **specific set** of methods (e.g. phishing-resistant only) |
| **Compliant device vs. hybrid joined** | Intune says the device is **healthy** (encryption, AV, OS version) vs. it's **domain-joined**, which says nothing about health |
| **App protection policy vs. compliant device** | Protects **data in the app** on unmanaged BYOD vs. requires the **whole device** to be managed |
| **Application enforced restrictions vs. CA App Control** | Built-in, SharePoint/Exchange only, limited vs. Defender for Cloud Apps proxy, any app, granular real-time policies |
| **Sign-in risk vs. user risk** | **This sign-in** looks suspicious → MFA vs. the **account** is compromised → password change / remediation |
| **Token protection vs. CAE** | Stops a stolen token being **used elsewhere** vs. **revokes** valid tokens when something changes |
| **Named location vs. compliant network** | IP/country list vs. "came through our Global Secure Access tunnel" (identity-aware, no IP maintenance) |

---

## Keywords

- Assignments, target resources, All resources, user actions, register security information
- Named locations, trusted locations, countries, GPS, compliant network
- User risk, sign-in risk, insider risk, device platforms, client apps, legacy authentication, Exchange ActiveSync
- Filter for devices, extension attributes, authentication flows, device code flow, authentication transfer
- Grant controls: block, MFA, authentication strength, compliant device, hybrid joined, app protection policy, risk remediation, terms of use, require all / require one
- Session controls: application enforced restrictions, Conditional Access App Control, sign-in frequency, persistent browser, token protection, resilience defaults
- Workload Identities Premium, 240-policy limit, block wins, exclusions win

---

## Related Services

- [[Conditional Access]]
- [[Conditional Access Design and Deployment]]
- [[Continuous Access Evaluation]]
- [[Authentication Context]]
- [[Authentication Methods and Strengths]]
- [[Identity Protection]]
- [[Intune]]
- [[Microsoft Defender for Endpoint]]
- [[SaaS Application Discovery and Control]]
- [[Global Secure Access]]
- [[Workload Identity Federation]]
- [[Managed Identities]]
- [[Microsoft Entra Agent ID]]
- [[Securing Privileged Access]]
- [[Microsoft Entra Built-in Roles]]
- [[Insider Risk Management]]
- [[Zero Trust]]

---

## References

- [Conditional Access: Grant](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant) — Microsoft Learn
- [Conditional Access: Session](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-session) — Microsoft Learn
- [Conditional Access: Conditions](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-conditions) — Microsoft Learn
- [Conditional Access: Authentication flows](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-authentication-flows) — Microsoft Learn
- [Token protection](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-token-protection) — Microsoft Learn
- [Migrate approved client app to application protection policy](https://learn.microsoft.com/en-us/entra/identity/conditional-access/migrate-approved-client-app) — Microsoft Learn
- [[Exam Objectives]]
