---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
aliases:
  - Securing privileged accounts
  - Securing admin accounts
  - Admin account hardening
  - PIM activation requirements
  - Privileged account checklist
---

# Privileged Account Hardening

> [!IMPORTANT]
> - **Think of an admin account as the key to a bank vault.** Protect the key, the moment it's used, the room it's used in, and who's watching.
> - **Separate key:** a cloud-only admin account, not the account you read email with.
> - **Nobody carries the key around:** roles are **eligible** in PIM, not permanently active.
> - **Gates before the vault opens (activation):** phishing-resistant MFA → justification → ticket → approval → short time limit.
> - **Clean room:** activate and administer only from a compliant or privileged access workstation (PAW).
> - **Cameras and audits:** PIM alerts, sign-in logs to Sentinel, access reviews.
> - **Spare key in a safe:** two emergency access accounts that stay permanently active and set off an alarm whenever they're used.
> - **Exam trap:** "Require MFA" on activation can be met by an **earlier** sign-in. For fresh, phishing-resistant proof → **authentication context**.

## Purpose

End-to-end checklist for securing an Entra ID privileged account. It goes layer by layer, from the account itself, through sign-in and PIM activation gates, to device, monitoring, review and emergency access.

> This is the "how do I lock it all down" walkthrough. Mechanism detail lives in the linked notes: [[PIM]] (every role setting), [[Conditional Access Design and Deployment]] (break-glass design), [[Authentication Methods and Strengths]], [[Authentication Context]], [[Securing Privileged Access]] (architecture: PIM vs. CIEM vs. entitlement management), [[Privileged Access Tier Models]] (Enterprise Access Model, PAW levels).

---

## The Layers at a Glance

```mermaid
flowchart TD
    L1["1. The account<br/>separate, cloud-only, not synced"] --> L2["2. Sign-in<br/>phishing-resistant MFA (CA on admin roles)"]
    L2 --> L3["3. Assignment<br/>least-privilege role, ELIGIBLE in PIM,<br/>few Global Admins"]
    L3 --> L4["4. Activation gates<br/>auth context (strength + device + reauth),<br/>justification, ticket, approval, short duration"]
    L4 --> L5["5. Session and device<br/>PAW / compliant device, sign-in frequency,<br/>CAE, block legacy auth"]
    L5 --> L6["6. Monitor<br/>PIM alerts, audit + sign-in logs → Sentinel,<br/>ID Protection risk"]
    L6 --> L7["7. Review<br/>recurring access reviews, remove stale"]
    L8["8. Emergency access accounts<br/>2+, permanent active, passkey/CBA,<br/>alert on every use"] -.->|"safety net if 2–5 fail"| L3
```

---

## 1. The Account

| Do | Why |
| --- | --- |
| **Dedicated admin account** per admin, separate from the daily account | Phishing or malware in the inbox or browser doesn't land on a privileged identity. Day-to-day work happens as an **unprivileged user**. |
| **Cloud-native (cloud-only) account** for Entra roles | "Avoid using on-premises synced accounts for Microsoft Entra role assignments." An AD compromise then can't become a cloud admin compromise. |
| Not federated, no ties to on-prem AD for Global Admins | Same reason: the on-prem control plane shouldn't own the cloud control plane ([[Securing Active Directory Domain Services (AD DS)]]). |
| Forward the admin account's mail to a monitored mailbox | So PIM, security and Microsoft notifications are actually read |
| Protect against other admins with **restricted management administrative units** where needed | Stops tenant-wide admins changing sensitive accounts ([[Administrative Units]]) |

---

## 2. Sign-in: Strong Authentication

| Do | Detail |
| --- | --- |
| **Phishing-resistant MFA for admins** | Conditional Access template *Require phishing-resistant MFA for administrators*: target **directory roles**, **All resources**, grant **Require authentication strength → Phishing-resistant MFA**. Methods: **passkeys (FIDO2)**, **Windows Hello for Business**, **certificate-based authentication**. |
| Roles the template covers (at least) | Global, Privileged Role, Privileged Authentication, Security, Conditional Access, Exchange, SharePoint, User, Helpdesk, Password, Authentication, Application, Cloud Application, Billing administrators |
| Register methods **before** enforcing | Enforcing without registered phishing-resistant methods can lock you out. Start in **report-only**. |
| Watch the gap | The role-targeted policy **doesn't apply to administrative-unit-scoped or custom roles**. Cover those through groups or the auth context. |
| **Block legacy authentication** | Legacy protocols can't do MFA |
| **Sign-in risk / user risk policies** for admins | [[Identity Protection]] (P2). Risky admin sign-in → block or require strong reauthentication. |

See [[Authentication Methods and Strengths]] and [[Conditional Access Policy Components]].

---

## 3. Assignment: Least Privilege + Eligible

| Do | Microsoft number / detail |
| --- | --- |
| **Least-privileged built-in role** for the task (e.g. User Administrator, not Global Administrator) | 65+ built-in roles exist ([[Microsoft Entra Built-in Roles]]) |
| **Fewer than 5 Global Administrators** | PIM alert *There are too many Global Administrators* |
| **Fewer than 10 privileged role assignments** | Warning in the portal above 10 |
| **Eligible, not active**, in [[PIM]] | Only **emergency access accounts** stay permanent active |
| **Time-bound eligibility** (e.g. 6–12 months) | Eligibility itself expires and must be renewed |
| **Role-assignable groups** + **PIM for Groups** | One activation unlocks several roles. Delegate group management. |
| Scope to an **administrative unit** where possible | Regional / departmental admins |
| Don't assign roles **outside PIM** | PIM alert (High): *Roles are being assigned outside of PIM* |

---

## 4. Activation Gates: What Must Happen Before the Role Turns On

This is the heart of it. Each gate is an **independent** PIM role setting, and you can require all of them together.

| Gate (PIM role setting) | What it stops | Recommended for |
| --- | --- | --- |
| **Require Conditional Access authentication context** | Weak MFA, unmanaged device, stale session: the CA policy behind the context decides | **Tier 0 roles** (Global Admin, Privileged Role Admin, Security Admin, CA Admin) |
| **Require MFA on activation** | A stolen password alone. ⚠ **Can be skipped** if the user already did MFA earlier in the session. | Every role, at minimum |
| **Require justification** | Activation "just because". Creates an audit trail. | Every role |
| **Require ticket information** | Activation without a change record (the field is **not validated** against ITSM) | Change-controlled roles |
| **Require approval** | One compromised admin acting alone (two-person rule). Name **at least two** approvers. | Global Admin, Privileged Role Admin |
| **Activation maximum duration** (1–24 h) | Long windows of live privilege | **1–2 h** for Tier 0, longer only for low-impact roles |
| **Notifications** | Silent activation | Send to the security team for high-impact roles |
| **Require MFA / justification on active assignment** | An admin quietly granting someone standing access | All roles (fires when an **active** assignment is created) |

### Why authentication context beats plain "Require MFA on activation"

```mermaid
sequenceDiagram
    participant A as Admin (eligible)
    participant P as PIM
    participant CA as Conditional Access<br/>(policy on auth context "c1")
    participant Ap as Approver
    A->>P: Activate Global Administrator (justification + ticket)
    P->>CA: Step-up required: auth context c1
    CA-->>A: Phishing-resistant MFA + compliant device/PAW + sign-in frequency "Every time"
    A->>CA: Passkey on a compliant device
    CA-->>P: Context satisfied
    P->>Ap: Approval request
    Ap-->>P: Approve
    P-->>A: Role active for 1 hour
    Note over A,P: Expires automatically. Activation is logged, alerts and notifications fire.
```

- **Plain MFA on activation** = "did they do any MFA in this session?" An earlier SMS code can count.
- **Authentication context** = whatever the CA policy says: **authentication strength** (phishing-resistant), **compliant / PAW device**, **sign-in frequency: Every time** (fresh reauthentication on each activation, with a 10-minute grace window).
- **Setup order:** create and **enable** the CA policy targeting the auth context (scope it to **all users or the eligible users**, not the directory role) → then select the context in PIM.
- **Fallback:** if no enabled CA policy targets the context, PIM falls back to requiring MFA. That fallback doesn't apply if the policy is in report-only or the eligible user is excluded, which leaves the gate open, so check this.
- **Use two CA policies:** one on the **auth context** (guards *activation*) and one on **directory roles** (guards every *sign-in while the role is active*). Activation alone doesn't stop the user from using the role from another session or device afterwards.
- Whoever can edit those CA policies can weaken the gate, so treat **Conditional Access Administrator** as highly privileged and use **Protected Actions** (see [[Authentication Context]]).

### Example role settings

| Role | Auth context (phish-resistant + compliant device + reauth) | MFA | Justification | Ticket | Approval | Max duration |
| --- | --- | --- | --- | --- | --- | --- |
| Global Administrator | ✔ | ✔ | ✔ | ✔ | ✔ (another GA / security lead) | 1 h |
| Privileged Role Administrator | ✔ | ✔ | ✔ | ✔ | ✔ | 1 h |
| Security / CA Administrator | ✔ | ✔ | ✔ | ✔ | Optional | 2 h |
| Exchange / SharePoint Administrator | Optional | ✔ | ✔ | ✘ | ✘ | 2–4 h |
| Helpdesk Administrator | ✘ | ✔ | ✔ | ✔ | ✘ | 8 h |

Based on Microsoft's PIM deployment-plan example (see [[PIM]]), with the auth context column added for Tier 0 roles.

---

## 5. Session and Device

| Do | Detail |
| --- | --- |
| **Privileged access workstation (PAW)** or at least a **compliant device** | Require it in the auth-context and directory-role CA policies. Control-plane admins → most isolated device level ([[Privileged Access Tier Models]]). |
| **Sign-in frequency** short for admin sessions | Limits how long a stolen session stays useful |
| **[[Continuous Access Evaluation]]** | Near-real-time revocation when an account is disabled, its password changes or its IP changes |
| **Token protection** (session control) | Binds the sign-in token to the device, against token replay |
| **Don't browse or read mail as admin** | That's what the separate account is for |

---

## 6. Monitor

| Signal | Where |
| --- | --- |
| **PIM security alerts** | *Roles assigned outside PIM* (High), *Potential stale accounts in a privileged role* (Medium), *Roles don't require MFA for activation*, *Too many Global Administrators*, *Roles activated too frequently*, *Admins aren't using their privileged roles* (Low) |
| PIM **audit history** | 30 days in PIM. Export or stream for longer. |
| **Entra audit and sign-in logs → [[Microsoft Sentinel]]** | Activation outside hours, activation then mass changes, emergency account use (NRT rule) |
| **[[Identity Protection]]** | Risky admin sign-ins and users |
| **[[Microsoft Defender for Identity]]** | On-prem attacks on admins (pass-the-hash, DCSync) |
| **Defender for Cloud Apps / XDR** | Unusual admin activity in Microsoft 365 |

---

## 7. Review

- **Recurring access reviews** of eligible and active role assignments (and PIM for Groups membership). Auto-remove when the reviewer doesn't respond, if your risk appetite allows. See [[Microsoft Entra ID Governance]].
- Remove **stale** privileged accounts (PIM alert) and roles nobody activates.
- Right-size Azure / multicloud permissions with **CIEM** ([[Securing Privileged Access]]).

---

## 8. Emergency Access (Break-glass) Accounts

| Rule | Detail |
| --- | --- |
| How many | **Two or more** |
| Type | **Cloud-only**, `*.onmicrosoft.com`, not federated or synced, **not tied to a person** |
| Role | **Global Administrator, permanent active** (the one exception to "eligible only") |
| Authentication | **Passkey (FIDO2)** recommended, or **certificate-based authentication**. Both satisfy **mandatory Azure MFA**. Use methods **different** from normal admins'. |
| Conditional Access | **Exclude from policies that block or restrict sign-in** (via a dedicated group). Report-only policies don't need the exclusion. |
| Credentials | Stored in secure, fireproof safes in **separate locations**. Credentials must not expire or be cleaned up for inactivity. |
| Monitoring | **Alert on every sign-in** (sign-in logs → Log Analytics alert, Sev 0, threshold > 0, or a Sentinel NRT rule) |
| Testing | **Validate at least every 90 days** |

More: [[Conditional Access Design and Deployment]].

---

## Beyond Entra Roles

| Area | Hardening |
| --- | --- |
| **Azure resources** | PIM for Azure roles (Owner, User Access Administrator first), management-group scope, JIT VM access, [[Azure Bastion]], [[Resource Guard]] for backup deletion |
| **On-prem AD DS** | Separate tiered accounts, Protected Users, [[AdminSDHolder and SDProp]], [[Windows LAPS]], JEA, never sync AD admins into cloud roles |
| **Workload identities** | Service principals **can't be eligible** in PIM (time-bound active only). Use [[Managed Identities]], least-privilege Graph permissions, **CA for workload identities** ([[Microsoft Graph]]). |
| **Endpoint admin rights** | Endpoint Privilege Management in [[Intune]] instead of standing local admin |

---

## Rollout Order (Microsoft's staged plan)

| Stage | Timeframe | Key actions |
| --- | --- | --- |
| 1. Critical, right now | 24–48 h | Turn on PIM, identify highly privileged accounts, **create 2 emergency access accounts**, MFA for all admins |
| 2. Common attacks | 2–4 weeks | Inventory admins and services, **dedicated admin accounts**, MFA for exposed users, Identity Protection, Conditional Access |
| 3. Take control | 1–3 months | Access reviews, stronger auth, **PAWs**, PIM JIT with MFA on activation, block legacy auth, logs into a SIEM |
| 4. Ongoing | 6 months+ | Admins work as unprivileged users day to day, JIT everywhere, keep audit logs, test the incident response plan |

Same order as [[Rapid Modernization Plan (RaMP)]]: emergency accounts and PIM first, admin workstations later.

---

## When to Use

- Designing or reviewing how admin accounts are protected in an Entra ID tenant.
- Choosing which gates go in front of PIM activation for which roles.
- Answering "secure the Global Administrators" scenarios, which usually combine several layers.

## When NOT to Use

- Deciding **whether** a role is too broad across clouds → CIEM ([[Securing Privileged Access]]).
- Bundling access for projects or partners → entitlement management access packages.
- Securing a **workload's** own credentials → [[Managed Identities]], [[Workload Identity Federation]].

---

## Exam Tips

- "Admins must use **phishing-resistant MFA when activating** a role" → PIM **Require authentication context** + CA policy with **authentication strength**. Plain "Require MFA" isn't phishing-resistant and may be satisfied by an earlier session MFA.
- "Must **reauthenticate every time** they activate" → CA policy on the auth context with **sign-in frequency: Every time**.
- "Activation only from a **compliant device / PAW**" → auth context CA policy requiring a compliant device.
- "Two people must agree before Global Admin is usable" → **Require approval** (two or more approvers).
- "Reduce standing access" → convert active to **eligible**. "Which account stays permanent active?" → **emergency access accounts** only.
- "Emergency account must still work during an MFA outage, under mandatory Azure MFA" → **passkey (FIDO2) or CBA**, excluded from blocking CA policies, alert on every use.
- "How many Global Admins?" → **fewer than 5** (and at least 2 emergency accounts).
- "Admin account synced from on-prem AD holds Global Admin" → **cloud-only account** instead.
- "Detect roles granted outside PIM" → **PIM security alert** (High).
- "Admins keep standing access after the project" → **access reviews** + time-bound eligibility.
- Licensing: PIM, access reviews and risk policies need **Entra ID P2** or **ID Governance** ([[Microsoft 365 Licensing]]).

## AZ-500 Overlap

- Configuring PIM eligible assignments and activation settings, access reviews, CA policies requiring MFA, emergency access accounts.
- Identity Protection risk policies, authentication methods.

## What's New in SC-100

- Composing **layers** into one design per role tier, rather than configuring single features.
- **Authentication context + authentication strength** as the activation gate for Control-plane roles, and the **two-policy** pattern (activation + active-role sign-in).
- Mapping the plan to the **Enterprise Access Model** and **RaMP** sequencing.
- Treating **Conditional Access Administrator** and CA policy editors as privileged, because they control the gates.

---

## Common Exam Confusion

### Require MFA on activation vs. require authentication context

| | Require MFA on activation | Require authentication context |
| --- | --- | --- |
| Checks | Any MFA, possibly from earlier in the session | Whatever the CA policy requires |
| Phishing-resistant? | Not guaranteed | Yes, with authentication strength |
| Device requirement | No | Yes (compliant / PAW) |
| Forces fresh reauth | No | Yes, with sign-in frequency *Every time* |
| Needs a CA policy | No | **Yes**, enabled and scoped to eligible users |

### CA policy on directory roles vs. CA policy on the auth context

| | Targets directory roles | Targets the auth context |
| --- | --- | --- |
| Protects | Every sign-in **while the role is active** (and permanent roles) | The **moment of activation** |
| Misses | Eligible-but-not-active users, AU-scoped and custom roles | Use of the role from another session after activation |
| Use | **Both together** | **Both together** |

### Eligible vs. active vs. emergency access

| | Eligible | Active (time-bound) | Emergency access |
| --- | --- | --- | --- |
| Standing privilege | No | Yes, until end date | Yes, permanent |
| Activation gates | Yes | None | None |
| Use for | All human admins | Rare, short projects / service principals | 2+ break-glass accounts |

### PIM approval vs. entitlement management approval

| | PIM approval | Entitlement management |
| --- | --- | --- |
| Gate on | Turning on a role the user is already eligible for | Getting a bundle of access in the first place |
| Typical user | Internal admins | Project members, B2B guests |

---

## Keywords

- Dedicated admin account, cloud-only / cloud-native, not synced
- Phishing-resistant MFA, authentication strength, passkey (FIDO2), Windows Hello for Business, CBA
- Eligible, active, activation, just-in-time, time-bound eligibility
- Require MFA on activation, authentication context, justification, ticket, approval, maximum activation duration
- Sign-in frequency *Every time*, 10-minute reauthentication window
- Privileged access workstation (PAW), compliant device
- Fewer than 5 Global Administrators, fewer than 10 privileged assignments
- PIM security alerts, roles assigned outside PIM, stale accounts
- Access reviews, emergency access / break-glass, every 90 days, alert on sign-in
- Protected Actions, restricted management administrative unit

---

## Related Services

- [[PIM]]
- [[Securing Privileged Access]]
- [[Privileged Access Tier Models]]
- [[Conditional Access]]
- [[Conditional Access Design and Deployment]]
- [[Conditional Access Policy Components]]
- [[Authentication Context]]
- [[Authentication Methods and Strengths]]
- [[Continuous Access Evaluation]]
- [[Identity Protection]]
- [[Microsoft Entra Built-in Roles]]
- [[Microsoft Entra ID Governance]]
- [[Administrative Units]]
- [[Entra ID]]
- [[Microsoft Sentinel]]
- [[Microsoft Defender for Identity]]
- [[Rapid Modernization Plan (RaMP)]]
- [[Securing Active Directory Domain Services (AD DS)]]
- [[Zero Trust]]
- [[Intune]]
- [[Microsoft Graph]]

---

## References

- [Best practices for Microsoft Entra roles](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/best-practices) — Microsoft Learn
- [Manage emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access) — Microsoft Learn
- [Securing privileged access for hybrid and cloud deployments](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-planning) — Microsoft Learn
- [Require phishing-resistant MFA for administrators](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-admin-phish-resistant-mfa) — Microsoft Learn
- [Configure Microsoft Entra role settings in PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings) — Microsoft Learn
- [Configure security alerts for Microsoft Entra roles in PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-configure-security-alerts) — Microsoft Learn
