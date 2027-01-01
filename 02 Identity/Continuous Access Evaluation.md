---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
aliases:
  - CAE
  - Universal CAE
  - Strict location enforcement
---

# Continuous Access Evaluation

> [!IMPORTANT]
> - **Problem:** an access token is normally valid for **~1 hour** whatever happens. Disable the user, and they keep working until it expires.
> - **CAE:** Entra ID **tells the app** (Exchange, SharePoint, Teams, Graph) when something **critical** changes. The app **rejects the token immediately** and sends the user back to sign in.
> - **Critical events:** account **disabled/deleted**, **password changed/reset**, **MFA enabled** for the user, admin **revokes sessions**, **high user risk**. **IP location** changes are enforced **instantly** against location policies.
> - **On by default** in Conditional Access-licensed tenants (P1). The only setting: **strict location enforcement** (or disable).
> - **Exam trap:** CAE **cancels** a token when something changes. A token stolen and used on **another device** → **token protection**.

> [!TIP]
> **Memory hook: CAE = "the bouncer has a radio."** Without it, a wristband (token) is good all night. With it, the office radios "ban this person" and the bouncer pulls them out **now**.

## Purpose

Revoke access in near real time when a user's state or location changes, instead of waiting for token expiry.

---

## How It Works

```mermaid
sequenceDiagram
    participant U as User / client app
    participant E as Entra ID
    participant R as Resource (Exchange, SharePoint, Teams, Graph)
    U->>E: Sign in (CAE-capable client)
    E->>U: Long-lived token (up to 28 h)
    U->>R: Use token
    Note over E: Admin disables account / password reset / high user risk
    E-->>R: Critical event
    U->>R: Next request with same token
    R->>U: 401 + claims challenge (token rejected)
    U->>E: Re-authenticate → blocked or re-evaluated by Conditional Access
```

- **Two kinds of evaluation:**
  - **Critical event evaluation**: Entra ID pushes events to the resource. Near real time, **up to ~15 minutes** propagation.
  - **Conditional Access policy evaluation**: the resource itself checks **IP location** against your location policies on each request. **Instant.**
- **Longer tokens, safer:** CAE-capable sessions get tokens valid **up to 28 hours**, because revocation no longer depends on expiry. This also helps **resilience** during outages.
- **Client must be CAE-capable** (modern Microsoft 365 apps, Teams, Outlook, browsers via Microsoft services). Otherwise normal token lifetime applies.

---

## Strict Location Enforcement

- A **session control** (Customize continuous access evaluation → **Strictly enforce location policies**).
- Blocks the moment the **IP seen by the resource** isn't allowed, even if Entra saw an allowed IP at sign-in.
- **Catches** stolen tokens replayed from another network.
- **Don't** use it with shared or unpredictable egress IPs or split-tunnel VPNs, which cause false blocks. Test with the "**IP address (seen by resource)**" filter in sign-in logs.

## Universal CAE (Global Secure Access)

- Extends CAE to **all traffic** through [[Global Secure Access]] (Private, Internet and Microsoft profiles), not just CAE-aware apps.
- Disabled/risky user → the **tunnel** cuts access. Works with the **compliant network** check.

---

## Why Architects Choose It

- **Assume breach:** shrinks the window between "account compromised and disabled" and "attacker loses access" from about an hour to minutes.
- **Token theft defence** with strict location enforcement, alongside **token protection**.
- No extra licence or app changes for Microsoft 365 workloads.

## When to Use

- Any tenant with Conditional Access (it's on by default). Keep it on.
- Strict location enforcement for **high-value users or apps** with **stable egress IPs** or Global Secure Access.

## When NOT to Use

- Strict location enforcement with **shared/variable egress** or **split tunnelling**: false blocks.
- Expecting CAE on **third-party SaaS apps** that don't support it. Use **sign-in frequency** or Defender for Cloud Apps session controls there.

---

## Exam Tips

- "Terminated employee still reads email for up to an hour after the account was disabled" → **CAE** (and **revoke sessions**).
- "Block access **mid-session** when a user moves from an allowed to a disallowed IP" → **CAE strict location enforcement**.
- "User's risk becomes high during a session" → CAE critical event (**high user risk**) + risk-based CA.
- "Stolen token used from another device" → **token protection** (binding) and CAE strict location (network). Different mechanisms.
- CAE isn't a policy you create. It's a platform behaviour. You can only **customize** it in a CA session control.

---

## AZ-500 Overlap

AZ-500 mentions token lifetimes and revoking sessions. SC-100 expects **CAE as the Zero Trust answer** for continuous verification, and knowing **strict location enforcement** and **Universal CAE**.

## What's New in SC-100

- Continuous (not one-time) verification as a Zero Trust design principle.
- Universal CAE through Global Secure Access.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **CAE vs. sign-in frequency** | **Event-driven** immediate revocation vs. **time-based** forced re-sign-in |
| **CAE vs. [[Conditional Access Policy Components\|token protection]]** | Revokes valid tokens when state changes vs. makes a stolen token useless on another device |
| **CAE vs. revoke sessions** | Revoking sessions is an **admin action** (a critical event). CAE is what makes apps **act on it immediately** |
| **CAE vs. [[Identity Protection]]** | Identity Protection **detects** high user risk. CAE **pushes** that event to apps mid-session |
| **CAE vs. Defender for Cloud Apps session control** | Platform revocation for CAE-capable Microsoft apps vs. proxy that controls **actions** (download, copy) in any app |

---

## Keywords

- Continuous access evaluation, critical events, claims challenge, 401
- Account disabled, password reset, revoke sessions, MFA enabled, high user risk
- IP location change, strict location enforcement, IP address seen by resource
- 28-hour tokens, CAE-capable client, Universal CAE, Global Secure Access

---

## Related Services

- [[Conditional Access]]
- [[Conditional Access Policy Components]]
- [[Conditional Access Design and Deployment]]
- [[Identity Protection]]
- [[Global Secure Access]]
- [[Zero Trust]]
- [[Entra ID]]
- [[SaaS Application Discovery and Control]]

---

## References

- [Continuous access evaluation](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation) — Microsoft Learn
- [Strictly enforce location policies using CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation-strict-enforcement) — Microsoft Learn
- [Universal continuous access evaluation](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-universal-continuous-access-evaluation) — Microsoft Learn
- [[Exam Objectives]]
