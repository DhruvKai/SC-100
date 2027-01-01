---
tags:
  - sc100
type: service
domain:
  - ops-identity-compliance
aliases:
  - Entra ID Governance
  - Access reviews
---

# Microsoft Entra ID Governance

> [!IMPORTANT]
> - **The right people have the right access, and lose it when they no longer need it.**
> - **Entitlement management = ask for it. Access reviews = do you still need it? Lifecycle workflows = joining, moving, leaving. PIM = admin for a few hours.**
> - **Access package = one bundle** of groups, apps and sites, with approval and an end date.
> - **Exam trap:** **Access package = give** access. **Access review = check** access. "Every quarter" points to the review.

## Purpose

The Entra features that automate who gets access, for how long, and who checks it.

---

## Which Feature?

| Need | Feature |
| --- | --- |
| Users or partners **request** a bundle of access, with approval and expiry | **[[Entitlement Management]]** (access packages) |
| Partners are invited when approved and **removed when access ends** | **Entitlement management** with connected organizations |
| Managers or owners **confirm regularly** that access is still needed | **Access reviews** |
| A **new starter** is ready on day one, a **leaver** is disabled automatically | **[[Lifecycle Workflows]]** |
| Accounts created from the **HR system** | **HR-driven provisioning** (Workday, SuccessFactors) |
| **Admin rights** only when needed | **[[PIM]]** |

## Where Access Reviews Are Created

| Reviewing… | Created in |
| --- | --- |
| Group members, app assignments | Access reviews |
| Entra roles, Azure resource roles | **PIM** |
| Access package assignments | Entitlement management |

## Licensing

| License | Gives |
| --- | --- |
| **Entra ID P2** | PIM, standard access reviews and entitlement management |
| **Entra ID Governance** or **Entra Suite** | Lifecycle workflows, reviews of inactive users, automatic assignment, other advanced features |

---

## Why Architects Choose It

- Access that builds up over the years helps attackers and fails audits.
- Business owners approve and review, so IT doesn't have to guess.
- It covers guests and AI agent identities as well as employees.

## When to Use

- Partner projects that need access for a fixed time.
- Audits that ask who approved access, and when it was last checked.
- Joiner, mover and leaver processes driven by HR data.

## When NOT to Use

- Deciding at sign-in whether to allow access → [[Conditional Access]].
- Temporary admin elevation → [[PIM]].
- Copying on-premises users to the cloud → [[Entra Connect and Cloud Sync]].

---

## Exam Tips

- "Request access", "approval", "expires after 90 days" → **access package**.
- "Recertify", "attest", "quarterly" → **access review**.
- "When an employee leaves", "before the hire date" → **lifecycle workflow**.
- "Guests should be removed automatically" → entitlement management. For guests already there → an access review.
- "Review who holds Global Administrator" → access review created in **PIM**.

## AZ-500 Overlap

AZ-500 covers PIM and the basics of access reviews. Entitlement management and lifecycle workflows are mostly new.

## What's New in SC-100

- The outline names entitlement management, access reviews and evaluating an access review solution.
- Match the feature to the stage: request, recertify, leave or elevate.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Entitlement management vs. access reviews** | How access is **given** (with an end date) vs. whether it should **continue**. |
| **Entitlement management vs. [[PIM]]** | Ordinary access to groups, apps and sites vs. temporary **privileged** roles. |
| **Lifecycle workflows vs. dynamic groups** | Timed tasks around hire and leave dates vs. membership by attribute rule. |
| **Access review vs. [[Conditional Access]]** | Checks from time to time whether access is still right vs. checks every sign-in. |

---

## Keywords

- Access package, catalog, connected organization
- Recertification, attestation, joiner-mover-leaver
- Separation of duties, HR-driven provisioning

---

## Related Services

- [[Entitlement Management]]: catalogs, policies, connected organizations, external user lifecycle
- [[Lifecycle Workflows]]: joiner-mover-leaver triggers, templates and tasks
- [[PIM]]
- [[Entra ID]]
- [[Securing Privileged Access]]
- [[External Identities (B2B and B2C)]]
- [[Conditional Access]]
- [[Microsoft Entra Agent ID]]
- [[Identity and Access Management (IAM)]]
- [[Administrative Units]]
- [[Microsoft 365 Licensing]]

---

## References

- [What is Microsoft Entra ID Governance?](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-overview) — Microsoft Learn
- [Entitlement management](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview) — Microsoft Learn
- [Access reviews](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview) — Microsoft Learn
- [Lifecycle workflows](https://learn.microsoft.com/en-us/entra/id-governance/what-are-lifecycle-workflows) — Microsoft Learn
- [Licensing fundamentals](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals) — Microsoft Learn
- [[Exam Objectives]]
