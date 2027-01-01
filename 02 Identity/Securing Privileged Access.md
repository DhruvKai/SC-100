---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
---
# Securing Privileged Access

> [!IMPORTANT]
> - **No one should be an admin all day.** Give admin rights only when needed, for a short time, from a clean device.
> - **PIM** = activate a role you're eligible for. **[[Entitlement Management|Entitlement management]]** = request a package of access. **Access reviews** = check who still needs it.
> - **PIM controls *when* a role is active. CIEM finds roles that are *too big*.**
> - **Exam trap:** "Which permissions are never used, across clouds?" → **CIEM**, not PIM and not access reviews.

## Purpose

Architecting how privileged access is granted, activated, bundled, reviewed, and right-sized — across Entra ID, Azure RBAC, AD DS, and multicloud — using Microsoft's Enterprise Access Model as the containment framework. The counterpart to [[Identity and Access Management (IAM)|general IAM/authorization]], which covers *what roles exist*; this note covers *how standing privilege is reduced*.

---

## Why Architects Choose It

- Standing privileged access (a role held indefinitely rather than activated when needed) is the single biggest lever in blast-radius reduction — see [[Ransomware Resiliency and BCDR]], which sequences privileged-access hardening as Phase 2 and names identity systems as the #1 recovery priority.
- The **Enterprise Access Model** replaces the legacy, on-prem-only "Tier 0/1/2" AD model with a cloud-inclusive containment structure — architects need the current model by name, not the retired one.
- Over-provisioned standing permissions (a role granting far more than a principal ever uses) exist even when every activation is perfectly just-in-time — CIEM closes a gap PIM alone doesn't reach.
- A privileged account is worth more to an attacker than any single resource — the workstation and network path used to exercise that privilege is itself attack surface, not just the role assignment.

---

## When to Use

- Containing which systems can compromise which other systems — the Enterprise Access Model's Control/Management/Data-Workload planes, protecting the Control plane above all else.
- Granting a role only for the duration it's needed, with approval and MFA on activation — [[PIM]] (Entra ID roles, Azure RBAC roles, and PIM for Groups).
- Bundling time-bound, approval-gated access to a set of resources (groups, apps, SharePoint sites) for internal or B2B external users — **entitlement management** access packages.
- Periodically recertifying who still needs standing access, group membership, or an entitlement package — **access reviews**.
- Finding and shrinking over-provisioned permissions across Azure/AWS/GCP that no JIT policy alone would catch — **CIEM** in **Defender CSPM** ([[Microsoft Defender for Cloud]]). Entra Permissions Management, the older answer, is retired.
- Isolating the device and network path used for privileged administration — **privileged access workstations (PAW)** tiering, not a standard managed device.
- Delegating a narrow, predefined set of admin tasks on Windows Server/AD DS via PowerShell remoting, without granting the operator full Domain Admin/local Administrator rights — **JEA (Just Enough Administration)**: the session runs under a temporary virtual account (or group-managed service account) scoped to a role capability file, not the operator's own elevated credentials.

---

## When NOT to Use

- Treating PIM activation as sufficient on its own — a role can be perfectly just-in-time and still be over-scoped; pair it with CIEM right-sizing.
- Running access reviews as a one-time cleanup — they're a recurring control tied to entitlement packages, PIM-eligible roles, and B2B guests, not an annual audit.
- Administering the tenant or cloud estate from a standard user workstation — privileged sessions need a dedicated, hardened device regardless of how tightly the role itself is scoped.

---

## Architecture

```mermaid
flowchart TD
    subgraph EAM["Enterprise Access Model"]
        direction TB
        Control["Control plane<br/>(Entra ID, AD DS, PIM, Conditional Access)"]
        Mgmt["Management plane<br/>(Azure RBAC, DevOps, resource admin)"]
        Data["Data/Workload plane<br/>(apps, data)"]
        Control -->|governs access to| Mgmt
        Mgmt -->|governs access to| Data
    end

    PIM["PIM: JIT role activation"] --> Control
    PIM --> Mgmt
    Entitle["Entitlement management:<br/>access packages"] --> Mgmt
    Entitle --> Data
    Reviews["Access reviews"] -.->|recertify| PIM
    Reviews -.->|recertify| Entitle
    CIEM["CIEM: right-size<br/>standing permissions"] --> Mgmt
    PAW["Privileged access workstations"] -.->|used to exercise| Control
```

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Granting a role only when needed,<br/>for a bounded duration?"] -->|Yes| A1["PIM: eligible role + JIT activation"]
    Q1 -->|No| Q2["Bundling multiple resources for a<br/>project or B2B partner?"]
    Q2 -->|Yes| A2["Entitlement management access package"]
    Q2 -->|No| Q3["Suspect over-provisioned standing<br/>permissions across clouds?"]
    Q3 -->|Yes| A3["CIEM (Defender CSPM)"]
    Q3 -->|No| Q4["Who exercises Control-plane privilege,<br/>from what device?"]
    Q4 -->|Yes| A4["Privileged access workstation (PAW) tiering"]
```

---

## Comparison

> [!TIP]
> Three places to cut standing admin rights: **cloud role → PIM**, **Windows Server PowerShell session → JEA**, **one app on a user's laptop → Endpoint Privilege Management**.

| Compare | Difference |
| --- | --- |
| PIM vs. entitlement management | PIM activates a role you're already eligible for, just-in-time, for a bounded duration; entitlement management grants a bundle of resources (possibly including a role-granting group) via a request/approval workflow, for internal or B2B external users. Complementary — an access package can include PIM eligibility as one of its bundled resources. |
| PIM vs. CIEM | PIM controls *when* an already-correctly-scoped role is active (temporal); CIEM finds and shrinks roles/permissions that are *too broad in the first place* (scope), across Azure/AWS/GCP. PIM without CIEM still leaves standing over-permission live during the activation window. |
| Enterprise Access Model vs. legacy AD tier model (Tier 0/1/2) | The tier model was on-prem/AD-only; the Enterprise Access Model extends the same "protect the top plane above all" logic across hybrid, multicloud, and SaaS admin surfaces — the current architecture to recommend. |
| Access reviews vs. Identity Protection risk policies | Access reviews are scheduled, human-driven recertification of standing access; Identity Protection is continuous, automated risk *detection* feeding [[Conditional Access]] — different cadence, different trigger. |
| PIM vs. JEA vs. Endpoint Privilege Management (EPM) | Three JIT/least-privilege mechanisms at three different layers, easy to conflate. PIM (this note) JIT-activates *directory/Azure RBAC role* privilege in the cloud. JEA constrains a *Windows Server/AD DS PowerShell remoting session* to a predefined set of cmdlets/functions (a role capability file), running under a temporary virtual account instead of the operator's own admin credentials — the on-prem/hybrid, PowerShell-specific answer. EPM (see [[Intune]]) JIT-elevates a *specific local app/task on a client device* for a standard user, without granting standing local admin. Same "reduce standing privilege" principle, three distinct layers — cloud role, server/AD DS admin task, client device task. |

---

## AZ-500 Review

AZ-500 already covers configuring PIM activation, individual access reviews, and basic RBAC hygiene at the resource level. SC-100 adds: the Enterprise Access Model as the named containment framework, entitlement management for bundled/external access at scale, CIEM as a distinct cross-cloud permission-right-sizing capability, privileged access workstations as an architecture decision rather than a device policy, and recognizing JEA as the AD DS/Windows Server-layer counterpart to PIM/EPM rather than a standalone PowerShell feature.

---

## What's New for SC-100

- Know the Enterprise Access Model's three planes by name (Control, Management, Data/Workload) and that it replaced the legacy Tier 0/1/2 AD model — a frequent "current vs. retired terminology" trap.
- Recognize CIEM as solving a different problem than PIM — standing over-permission vs. JIT activation timing — and that Microsoft's CIEM capability now lives in Defender CSPM. The standalone Entra Permissions Management product is retired.
- Use entitlement management, not manual approval emails, as the architecture answer for bundled, time-bound, B2B-inclusive resource access at scale.
- Tie privileged access workstation tier to the plane being administered — Control-plane administration deserves the most isolated tier, not a uniform PAW policy for every admin.
- Sequence privileged-access hardening as explicitly prioritized work (see [[Ransomware Resiliency and BCDR]]), not a generic "least privilege" platitude.
- Recognize JEA as the named, testable mechanism for AD DS/Windows Server admin-task least privilege — the same "reduce standing privilege" principle as PIM, applied at the on-prem/hybrid server layer instead of the directory/Azure RBAC layer.

---

## Exam Tips

- "Contain lateral movement between on-prem AD and cloud admin" → Enterprise Access Model plane separation, not just PIM.
- "Find permissions nobody uses, across three clouds" → CIEM in Defender CSPM (older questions: Entra Permissions Management), not PIM or access reviews.
- "Grant a partner org's team access to a project's resources for 90 days with approval" → entitlement management access package.
- A scenario naming "Tier 0" or the legacy AD tiering model is testing whether you recognize the retired terminology and reach for the Enterprise Access Model instead.
- "Delegate Entra admin rights over only one region/division's users" → role scoped to an [[Administrative Units|administrative unit]]. "Stop even Global Admins modifying executive accounts" → **restricted management AU**.
- "Delegate a narrow set of AD DS/Windows Server admin tasks over PowerShell without granting full Domain Admin rights" → JEA, not a broader RBAC/PIM role (PIM governs cloud-directory/Azure RBAC roles, not on-prem server PowerShell sessions).

---

## Common Exam Confusion

- **PIM vs. entitlement management** — activate an eligible role vs. request a bundle of resources; full breakdown above.
- **PIM vs. CIEM** — temporal control vs. scope control.
- **Enterprise Access Model vs. legacy tier model** — current, cloud-inclusive vs. retired, AD-only.
- **PIM vs. JEA vs. EPM** — three JIT/least-privilege mechanisms at three different layers (cloud directory role, Windows Server/AD DS PowerShell task, client device app task); a scenario naming the layer picks the mechanism — full breakdown above.

---

## Keywords

- Enterprise Access Model: Control plane, Management plane, Data/Workload plane
- Privileged Identity Management (PIM): eligible vs. active role, JIT activation
- Entitlement management, access packages
- Access reviews, recertification
- Cloud infrastructure entitlement management (CIEM), Microsoft Entra Permissions Management (retired)
- Privileged access workstations (PAW)
- Standing access vs. just-in-time access
- Legacy AD tier model (Tier 0/1/2) — retired terminology
- Just Enough Administration (JEA), role capability file
- Constrained PowerShell endpoint, virtual account / group-managed service account

---

## Related Services

- [[Privileged Account Hardening]] — the hands-on checklist for one admin account, layer by layer
- [[Authentication Context]]
- [[Conditional Access Design and Deployment]]
- [[Conditional Access Policy Components]]
- [[PIM]] — activation mechanism detail (eligible/active, PIM for Groups) lives in its own note.
- [[Entra ID]] — PIM requires P2 licensing.
- [[Identity and Access Management (IAM)]]
- [[Identity as the Security Perimeter]]
- [[Conditional Access]]
- [[Security Adoption Framework (SAF)]] — privileged access/workstation guidance is one of the inputs SAF integrates.
- [[Ransomware Resiliency and BCDR]]
- [[Microsoft Defender for Cloud]]
- [[Zero Trust]]
- [[Rapid Modernization Plan (RaMP)]] — the order to do this work in: emergency accounts and PIM first, admin workstations last.
- [[Securing Active Directory Domain Services (AD DS)]] — the on-prem Tier 0 estate this model contains.
- [[Resource Guard]] — the same separation-of-duties idea applied to backup destruction.
- [[Privileged Access Tier Models]] — full detail on the legacy Tier 0/1/2 model, the Enterprise Access Model's planes/pathways, and the Enterprise/Specialized/Privileged device security levels only summarized here.
- [[AdminSDHolder and SDProp]] — the AD mechanism that structurally protects Control-plane accounts.
- [[Administrative Units]] — scoped delegation; restricted management AUs shield executive/sensitive objects from tenant-wide admins.
- [[Microsoft Entra ID Governance]]
- [[Authentication Methods and Strengths]] — phishing-resistant sign-in for admins
- [[Windows LAPS]] — local administrator passwords

---

## References

- [Enterprise access model](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-access-model) — Microsoft Learn
- [Permissions management (CIEM) in Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/permissions-management) — Microsoft Learn
- [Cloud infrastructure entitlement management (CIEM)](https://learn.microsoft.com/en-us/azure/defender-for-cloud/permissions-management) — Microsoft Learn
- (https://aka.ms/eam)
- (https://aka.ms/paw)
- [[Exam Objectives]]
