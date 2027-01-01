---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
aliases:
  - Conditional Access authentication context
  - Protected Actions
  - Step-up authentication
---

# Authentication Context

> [!IMPORTANT]
> - **Normal Conditional Access** protects the **front door** of an app (sign-in).
> - **Authentication context** protects a **room inside** the app: a confidential SharePoint site, a PIM role activation, a download in Defender for Cloud Apps, an admin action.
> - You create a **context tag** (e.g. `c1` = "Highly confidential"), write a CA policy targeting that tag (e.g. phishing-resistant MFA + compliant device), and the **app asks for it** when the user goes into that room. This is **step-up authentication**.
> - **Protected Actions** = authentication context attached to **Entra admin permissions** (e.g. editing Conditional Access policies).
> - Licence: **Entra ID P1**.
> - **Exam trap:** **Context = where** stronger sign-in is needed. **Strength = which methods** count.

> [!TIP]
> **Memory hook: the hotel key card.** Your card opens the **front door** (sign-in policy). The **executive floor** asks you to tap again with a stronger card (authentication context). The **safe in the manager's office** (Protected Actions) needs it too.

## Purpose

Require stronger authentication for **sensitive resources or actions inside** an app, without forcing it on every sign-in.

---

## How It Works

```mermaid
flowchart LR
    AC["1. Define context<br/>c1 = Highly confidential"] --> POL["2. CA policy<br/>Target: auth context c1<br/>Grant: phishing-resistant + compliant"]
    AC --> APP["3. Tag the resource<br/>SharePoint site (sensitivity label),<br/>PIM role, DCA policy, admin permission"]
    U["User already signed in"] --> APP
    APP -->|"needs c1"| CH["Claims challenge"]
    CH --> POL
    POL -->|"satisfied"| OK["✅ Access to the sensitive part"]
```

---

## Where It's Used

| Consumer | How it uses authentication context | Scenario |
| --- | --- | --- |
| **SharePoint / Teams sites** | Applied via a **sensitivity label** (container label) or site setting | "Highly Confidential sites need compliant device + MFA, the rest of SharePoint doesn't" |
| **[[PIM]]** | "On activation, require Microsoft Entra Conditional Access authentication context" | "Activating Global Admin must use phishing-resistant MFA" |
| **[[SaaS Application Discovery and Control\|Defender for Cloud Apps]]** | Session policy action **Require step-up authentication** | "Downloading a labelled file in Salesforce requires MFA" |
| **Protected Actions** (Entra) | Context attached to **permissions** like `conditionalAccessPolicies/update` | "Require phishing-resistant MFA to change CA policies, delete apps or change cross-tenant settings" |
| **Custom apps** | App sends a **claims challenge** requesting context `cX` | "Payment approval in our app needs step-up" |

---

## Protected Actions

- Built on authentication context.
- Scenario: an attacker with a stolen admin **token** tries to weaken Conditional Access → the protected action demands **fresh phishing-resistant MFA** from a compliant device.
- Common protected permissions: **create/update/delete Conditional Access policies**, named locations, **cross-tenant access settings**, **hard-delete** of deleted objects.
- Complements [[PIM]]: PIM controls **when** you're an admin. Protected Actions control **what extra proof** a specific action needs.

---

## Why Architects Choose It

- **Proportional friction:** strong auth only where data or actions are sensitive, so users aren't pushed to MFA on every click.
- **Ties data classification to access:** a **sensitivity label** on a site drives the authentication requirement ([[Purview]]).
- **Defence against token theft** for admin actions (Protected Actions).

## When to Use

- Sensitive **parts** of an app (sites, records, actions) that need more than the app's sign-in policy.
- PIM activation of high-impact roles.
- Admin actions that could disable security controls.

## When NOT to Use

- Whole-app requirements → a normal CA policy targeting the **app**.
- Restricting **what** users can do after download → **sensitivity labels / encryption**, Defender for Cloud Apps session controls.

---

## Exam Tips

- "Require MFA / compliant device **only for a specific SharePoint site**" → **authentication context** via **sensitivity label**.
- "Stronger authentication when **activating** a privileged role" → **PIM + authentication context**.
- "Prevent a compromised admin session from **changing CA policies**" → **Protected Actions**.
- "Step-up auth before **downloading** in a third-party app" → **Defender for Cloud Apps** session policy with step-up (authentication context).
- Don't confuse it with **authentication strength**. **Strength** = **which methods** count. **Context** = **where** the requirement applies. They're often used **together**: context `c1` → grant: phishing-resistant strength.

---

## AZ-500 Overlap

AZ-500 covers PIM activation settings and basic CA. SC-100 expects authentication context as the **design answer** for granular, data-driven step-up, and Protected Actions for securing the identity control plane.

## What's New in SC-100

- Linking **data classification** (labels) to **access policy**.
- Protecting **Conditional Access itself** from tampering.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Authentication context vs. [[Authentication Methods and Strengths\|authentication strength]]** | **Where** stronger auth is needed vs. **which methods** count |
| **Authentication context vs. app-targeted CA policy** | A part/action **inside** an app vs. the **whole** app at sign-in |
| **Protected Actions vs. [[PIM]]** | Extra proof for **specific admin actions** vs. **time-bound** role activation |
| **Authentication context vs. sensitivity label encryption** | Controls **access to the site/action** vs. protects the **file itself** wherever it goes |
| **Step-up (auth context) in Defender for Cloud Apps vs. block download** | Lets the action happen after stronger auth vs. stops it |

---

## Keywords

- Authentication context, `c1`–`cX`, claims challenge, step-up authentication
- Sensitivity label, SharePoint site, container label
- PIM "require Conditional Access authentication context on activation"
- Protected Actions, conditionalAccessPolicies/update, cross-tenant access settings
- Defender for Cloud Apps require step-up authentication

---

## Related Services

- [[Privileged Account Hardening]] — auth context as the PIM activation gate (strength + device + reauth every time)
- [[Conditional Access]]
- [[Conditional Access Policy Components]]
- [[Conditional Access Design and Deployment]]
- [[PIM]]
- [[Authentication Methods and Strengths]]
- [[SaaS Application Discovery and Control]]
- [[Purview]]
- [[Securing Privileged Access]]
- [[Microsoft Entra Built-in Roles]]
- [[Zero Trust]]

---

## References

- [Conditional Access: Target resources (authentication context)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-cloud-apps#authentication-context) — Microsoft Learn
- [Protected actions in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/protected-actions-overview) — Microsoft Learn
- [Use sensitivity labels with SharePoint sites (authentication context)](https://learn.microsoft.com/en-us/purview/sensitivity-labels-teams-groups-sites) — Microsoft Learn
- [[Exam Objectives]]
