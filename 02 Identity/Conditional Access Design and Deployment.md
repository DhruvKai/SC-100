---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
aliases:
  - Conditional Access personas
  - Persona-based Conditional Access
  - Conditional Access Zero Trust design
  - Security defaults vs Conditional Access
  - Microsoft-managed Conditional Access policies
  - Mandatory MFA for Azure
  - Emergency access accounts
  - Break-glass accounts
  - What If tool
---

# Conditional Access Design and Deployment

> [!IMPORTANT]
> - **Design for Zero Trust:** policies target **All users + All resources**, then carve out exceptions. Per-app ("targeted") policies leave forgotten apps **unprotected**, because no matching policy = allowed.
> - **Group policies by persona:** admins, employees, externals, guests, service accounts, workload identities. Each gets a baseline set.
> - **Baseline ladder:** **Security defaults** (free, all-or-nothing) → **Conditional Access** (P1, granular). Not both. **Per-user MFA** is legacy.
> - **Roll out safely:** **report-only** → **What If** → pilot group → everyone. **Two emergency access accounts** excluded from every policy.
> - Microsoft adds its own baseline: **Microsoft-managed policies** and **mandatory MFA for Azure admin portals and tools**.
> - **Exam trap:** **Security defaults and Conditional Access can't be used together.** "Need an exception" → Conditional Access.

> [!TIP]
> **Memory hook: "Wide net, then holes, by persona, tested first."**
> - **Wide net**: All users, All resources.
> - **Holes**: tiny, documented exclusions (break-glass, specific service accounts).
> - **By persona**: admins strictest, guests separate, workloads separate.
> - **Tested first**: report-only + What If before enforcing.

## Purpose

How an architect designs, rolls out, and validates a tenant-wide Conditional Access policy set, which is the SC-100 objective rather than single-policy configuration.

---

## 1. Choosing the Baseline: Which MFA Mechanism?

| Option | Licence | Granularity | When it's the answer |
| --- | --- | --- | --- |
| **Security defaults** | Free | **None**: on or off, no exclusions | Small org, no P1, "baseline protection, no configuration" |
| **Per-user MFA** (legacy) | Free | Per user, no conditions | **Never** for new designs. Migrate to CA |
| **Conditional Access** | **P1** (risk: **P2**) | Full | Any requirement with conditions, exceptions, devices, locations, risk |
| **Microsoft-managed policies** | P1/P2 tenants | Microsoft creates them in **report-only**, then turns them on unless you opt out | Free baseline in CA tenants: e.g. MFA for admins, **block legacy auth**, **block device code flow**, MFA for risky sign-ins |
| **Mandatory MFA for Azure** | All tenants | Not configurable | Microsoft **enforces** MFA for Azure/Entra/Intune admin portals (phase 1, from Oct 2024) and **Azure CLI, PowerShell, mobile app, IaC tools** (phase 2, from Oct 2025, postponable to July 2026) |

**Security defaults enforce:** MFA registration for everyone, MFA for admins every sign-in, MFA for users when Microsoft deems necessary, **block legacy authentication**, **block device code flow**, MFA for Azure Resource Manager access.

> [!WARNING]
> - **Security defaults and Conditional Access are mutually exclusive.** You must turn security defaults off to create CA policies.
> - **Mandatory Azure MFA hits break-glass accounts too.** Give them **FIDO2 passkeys or certificate-based authentication**.
> - **Mandatory Azure MFA doesn't apply to workload identities.** That's the fix for "automation scripts broke": move scripts from **user accounts** to **service principals / managed identities**.

---

## 2. Zero Trust Design: Personas

```mermaid
flowchart TD
    ALL["🌍 Global baseline<br/>(All users, All resources)<br/>block legacy auth, block device code,<br/>block unknown platforms"] --> ADM
    ALL --> INT
    ALL --> EXT
    ALL --> GST
    ALL --> SVC
    ALL --> WID
    ADM["🛡️ Admins<br/>phishing-resistant strength,<br/>PAW / compliant device,<br/>short sign-in frequency"]
    INT["👩‍💼 Internals (employees)<br/>MFA, compliant device or app protection,<br/>risk-based policies"]
    EXT["🧑‍🔧 Externals / contractors<br/>MFA, terms of use,<br/>limited apps"]
    GST["🧳 Guests (B2B)<br/>MFA (trust home tenant MFA via<br/>cross-tenant access), ToU"]
    SVC["⚙️ Service accounts (user objects)<br/>block outside known locations,<br/>move to workload identities"]
    WID["🤖 Workload identities<br/>block outside known IPs,<br/>block high SP risk"]
```

| Approach | How | Verdict |
| --- | --- | --- |
| **Targeted** | Policies for selected apps | Easy to start. **Unprotected new apps** = gap |
| **Zero Trust** | **All resources** + persona policies, exclusions only where needed | **Recommended.** New apps are covered automatically |

**A persona** = identities with the same access needs and risk (e.g. all admins). Policies are written per persona, so one exclusion doesn't weaken everyone.

### A typical baseline policy set

| # | Policy | Persona |
| --- | --- | --- |
| 1 | **Block legacy authentication** | All |
| 2 | **Block device code flow** (except Teams Rooms if needed) | All |
| 3 | **Require MFA** for all users | All (minus break-glass) |
| 4 | **Phishing-resistant authentication strength** for admin roles | Admins |
| 5 | **Require MFA for Azure management** | All |
| 6 | **Secure security-info registration** (trusted location or compliant device) | All |
| 7 | **Sign-in risk medium+ → MFA**; **user risk high → risk remediation** (P2) | Internals |
| 8 | **Compliant device** (or app protection on mobile) for corporate data | Internals |
| 9 | **Unmanaged devices → no persistent browser, frequent sign-in, App Control / no download** | Internals, externals |
| 10 | **Guests: MFA + terms of use**, limited apps | Guests |
| 11 | **Block unknown or unsupported device platforms** | All |
| 12 | **Workload identities: block outside known IPs** | Workloads |

Most of these exist as **Conditional Access templates** in the Entra admin center.

---

## 3. Emergency Access (Break-Glass) Accounts

- **At least two**, **cloud-only** (`*.onmicrosoft.com`), **Global Administrator**, not tied to a person.
- **Excluded from all CA policies**, with **phishing-resistant** auth (FIDO2 / CBA) because of mandatory Azure MFA.
- **Credentials stored securely**, split between people, tested regularly.
- **Alert on every sign-in** (Log Analytics / [[Microsoft Sentinel]] rule).
- Emergency **policies** can be pre-created **disabled**, named like `EM01 - ENABLE IN EMERGENCY: MFA disruption`.

---

## 4. Rolling Out and Testing

```mermaid
flowchart LR
    D["Design per persona"] --> RO["Report-only"]
    RO --> WI["What If tool<br/>(simulate a user/app/device)"]
    WI --> IN["Insights & reporting workbook<br/>(Log Analytics)"]
    IN --> PI["Enable for pilot group"]
    PI --> ALL["Enable for everyone"]
    ALL --> MON["Monitor: sign-in logs,<br/>audit alerts on policy changes"]
```

| Tool | Answers |
| --- | --- |
| **Report-only mode** | "What **would** this policy do?" without enforcing. Results in sign-in logs |
| **What If tool** | "Which policies apply to **this** user, app, location, device?" Troubleshooting a specific case |
| **Sign-in logs → Conditional Access tab** | Which policy blocked/required what for a **real** sign-in |
| **Conditional Access insights and reporting workbook** | Aggregate impact of report-only policies. Needs sign-in logs in **Log Analytics** |
| **Audit logs** | Who changed a policy. Alert on changes in Sentinel |

**Operational hygiene:**
- **Naming convention**: number, persona, target apps, response (e.g. `CA101-Admins-AllApps-AuthStrength-PhishRes`).
- **Policy as code**: back up and deploy policies through **[[Microsoft Graph]]** (pipelines, version control).
- **Protect the policies**: [[Authentication Context|Protected Actions]] require step-up before anyone edits CA. Use the **Conditional Access Administrator** role, not Global Admin.
- **Limit**: 240 policies per tenant.
- **Resilience defaults**: during an Entra outage, existing sessions are extended by the backup authentication service. Disable them per policy only for apps that must fail closed.

---

## 5. Validating Existing Policies for Zero Trust (Exam Objective)

Gap checklist an architect runs against an existing tenant:

| Check | Gap if missing |
| --- | --- |
| Legacy authentication blocked for **all** users? | MFA bypass via IMAP/POP/SMTP auth |
| Device code flow blocked? | Device code phishing |
| Policies target **All resources**? | New apps unprotected |
| Admins need **phishing-resistant** strength? | AiTM phishing of admins |
| Exclusion groups small and reviewed (**access reviews**)? | Silent bypass |
| Risk-based policies (P2) in place? | Compromised accounts keep access |
| Device compliance or app protection required? | Data on unmanaged devices |
| Guests and workload identities covered? | Partner/SP compromise |
| CAE on (and strict location where suitable)? | Stolen tokens valid for an hour+ |
| Token protection for supported apps? | Token replay |

---

## Why Architects Choose It

- Conditional Access is **not deny-by-default**. Only a deliberate **All resources + persona** design closes the "no policy matched" gap.
- Personas keep exclusions **narrow** and policies **readable** as the tenant grows.
- Safe rollout (report-only, What If, pilot) avoids **tenant-wide lockouts**.

## When to Use

- Designing or reviewing an organization's Conditional Access estate.
- Questions about **security defaults**, **per-user MFA**, **break-glass**, **report-only**, **What If**, **templates**, **Microsoft-managed policies**, **mandatory Azure MFA**.

## When NOT to Use

- Detail of a single control (grant/session/condition) → [[Conditional Access Policy Components]].
- Mid-session revocation → [[Continuous Access Evaluation]].
- Step-up inside an app → [[Authentication Context]].

---

## Exam Tips

- "No P1, want baseline MFA quickly" → **security defaults**.
- "Need exceptions / conditions" → **Conditional Access** (and **disable security defaults**).
- "Test a new policy's impact before enforcing" → **report-only** (+ insights workbook).
- "Why was this user blocked / which policies apply?" → **What If** tool / sign-in logs.
- "Global outage of MFA locked everyone out" → **emergency access accounts** excluded + pre-created emergency policies.
- "New SaaS app wasn't covered by any policy" → design should target **All resources** (Zero Trust design), not per-app.
- "Scripts using a user account fail after MFA enforcement on Azure" → switch to **managed identity / service principal** (workload identities aren't affected).
- "Who changed the CA policy?" → **audit logs**. "Require MFA to change CA" → **Protected Actions**.

---

## AZ-500 Overlap

AZ-500 covers creating individual policies, report-only mode and named locations. SC-100 adds **estate-level design** (personas, Zero Trust vs. targeted), **baseline choice** (security defaults vs. per-user MFA vs. CA vs. Microsoft-managed), **validation against Zero Trust**, and **operational safety** (break-glass, policy as code, Protected Actions).

## What's New in SC-100

- **Validate Conditional Access policies for Zero Trust alignment** is an explicit objective.
- **Microsoft-managed policies** and **mandatory Azure MFA** change what "baseline" means.
- Workload and agent identities as **personas**.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Security defaults vs. Conditional Access** | Free, fixed, all-or-nothing vs. P1, granular. Mutually exclusive |
| **Per-user MFA vs. Conditional Access MFA** | Legacy per-account switch, no conditions vs. policy-based with conditions. Don't mix |
| **Microsoft-managed policies vs. security defaults** | Microsoft-created **CA policies** in P1/P2 tenants (visible, editable exclusions) vs. a tenant-wide switch for tenants without CA |
| **Report-only vs. What If** | Logs what a policy **would** do on **real** sign-ins over time vs. simulates **one** hypothetical sign-in now |
| **Targeted vs. Zero Trust design** | Per-app, gaps for new apps vs. All resources + personas |
| **Mandatory Azure MFA vs. CA "MFA for Azure management"** | Microsoft-enforced, not configurable vs. your own policy (still recommended, can add strength/device) |

---

## Keywords

- Zero Trust Conditional Access design, targeted design, personas, All resources
- Admins, internals, externals, guests, service accounts, workload identities
- Security defaults, per-user MFA, Microsoft-managed policies, mandatory MFA for Azure (phase 1 / phase 2)
- Emergency access accounts, break-glass, FIDO2, certificate-based authentication
- Report-only, What If tool, insights and reporting workbook, sign-in logs
- Templates, naming convention, policy as code, Microsoft Graph, 240 policies
- Resilience defaults, backup authentication service, Protected Actions

---

## Related Services

- [[Privileged Account Hardening]] — admin CA policies and break-glass in the wider admin-hardening picture
- [[Conditional Access]]
- [[Conditional Access Policy Components]]
- [[Continuous Access Evaluation]]
- [[Authentication Context]]
- [[Entra ID]]
- [[Identity Protection]]
- [[Authentication Methods and Strengths]]
- [[Securing Privileged Access]]
- [[External Identities (B2B and B2C)]]
- [[Managed Identities]]
- [[Microsoft Sentinel]]
- [[Microsoft Entra ID Governance]]
- [[Zero Trust]]
- [[Secure Score Mechanics]]

---

## References

- [Plan a Conditional Access deployment](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access) — Microsoft Learn
- [Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults) — Microsoft Learn
- [Microsoft-managed policies](https://learn.microsoft.com/en-us/entra/identity/conditional-access/managed-policies) — Microsoft Learn
- [Mandatory MFA for Azure and admin portals](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mandatory-multifactor-authentication) — Microsoft Learn
- [Azure mandatory MFA phase 2 (Oct 2025)](https://azure.microsoft.com/en-us/blog/azure-mandatory-multifactor-authentication-phase-2-starting-in-october-2025/) — Azure blog
- [Align Conditional Access and Zero Trust](https://learn.microsoft.com/en-us/training/modules/design-solutions-identity-access-management/5-align-conditional-access-zero-trust) — SC-100 learning path
- [[Exam Objectives]]
