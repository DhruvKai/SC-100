---
tags:
  - sc100
type: concept
domain:
  - best-practices
  - ops-identity-compliance
aliases:
  - Policy Scope
  - Policy Assignment Scope
  - Where to assign Azure Policy
---

# Azure Policy Scope

> [!IMPORTANT]
> - **A policy flows down the tree.** Assign it once on a box, and everything inside that box gets it, **including subscriptions added later**.
> - **Pick the smallest box that holds everything that must follow the rule, and nothing that mustn't.**
> - **Never the tenant root.** For "everything in the company", use the company's own top management group (the **intermediate root**).
> - **Doing it once beats doing it 41 times.** "Each subscription" is almost always the wrong answer.
> - **Exam trap:** **Exclusion** = never covered, no reason kept. **Exemption** = covered, but excused, with a **reason** and an optional **end date**.

## Purpose

How to decide **where** to assign an [[Azure Policy]] in exam questions, in plain words.

---

## The Tree in One Picture

Think of folders on a computer. A rule on a folder applies to every file and subfolder inside it.

```
Tenant root group            ← Microsoft's top folder. Don't put policies here.
└── Contoso                  ← "Intermediate root": YOUR top folder. Company-wide rules go here.
    ├── Platform             ← Shared services (network hub, identity, logging)
    │   ├── Connectivity
    │   ├── Identity
    │   └── Management
    ├── Landing zones        ← Where application subscriptions live
    │   ├── Corp             ← Apps connected to the corporate network (no internet exposure)
    │   └── Online           ← Internet-facing apps
    ├── Sandbox              ← Experiments, looser rules
    └── Decommissioned       ← Subscriptions being shut down
        Subscription → Resource group → Resource
```

| Box | Holds | Typical rule here |
| --- | --- | --- |
| **Intermediate root** (company management group) | Everything the company owns, now and later | Allowed regions, required tags, MCSB, send logs to the central workspace |
| **Platform / Landing zones** | One half of the estate | Rules only for shared services, or only for apps |
| **Corp** | Apps connected to on-premises | **Deny public IP addresses** |
| **Online** | Internet-facing apps | Require WAF in front of web apps |
| **Sandbox** | Experiments | Very few rules; block connection to the corporate network |
| **Subscription** | One workload or one environment | A rule only that workload needs |
| **Resource group** | One part of one workload | Rare in exam answers |

> [!TIP]
> - Dev, test and production are **separate subscriptions**, not separate management groups.
> - The tree is based on **what kind of app it is** (Corp or Online), not on which team owns it.

---

## How to Decide: Three Questions

1. **Who must follow the rule?** List them. Watch for *"all existing and future subscriptions"*.
2. **Who must NOT follow it?** For example, Sandbox, or internet-facing apps.
3. **Which single box holds all of (1) and none of (2)?** Assign there.

Then check:

- **Does the box hold a few things that mustn't follow?** Use an **exclusion** (permanent) or an **exemption** (justified exception, can expire). See the table below.
- **Is no single box right?** Then the management group tree is badly designed. In exam answers, pick the option that fixes the tree or uses the closest management group, not one assignment per subscription.

**Shortcut table**

| Words in the question | Assign at |
| --- | --- |
| *"All subscriptions"*, *"existing and future"*, *"the whole organization"* | **Intermediate root management group** |
| *"Minimize administrative effort"* | The **highest correct** management group (one assignment) |
| *"Only workloads connected to on-premises"* | **Corp** management group |
| *"Only internet-facing workloads"* | **Online** management group |
| *"Only the platform / shared services"* | **Platform** management group |
| *"Only this workload"*, *"one application"* | That workload's **subscription** |
| *"Except the sandbox"* | Landing zones + Platform, or intermediate root with Sandbox **excluded** |
| *"Except one resource, temporarily, with approval"* | Assign as normal, plus an **exemption** (Waiver) with an expiry date |

---

## Worked Examples (Exam Style)

Each one is a short stem. Cover the answer and decide first.

**1. "Resources must be deployed only to EU regions. The restriction must apply to all existing and future subscriptions and minimize administrative effort."**
→ **Intermediate root management group.** One assignment, inherited by everything, including new subscriptions. Not the tenant root (Microsoft's guidance), not each subscription (effort, and new ones would be missed). This is Question 4 in [[Case Study 2 - Answer Key|Case 2]].

**2. "Virtual machines in workloads that connect to the on-premises network must not have public IP addresses. Internet-facing workloads must be able to use public IP addresses."**
→ **Corp** management group. Online apps are in a different branch, so they're untouched.

**3. "The development team can experiment freely, but experiments must never connect to the corporate network."**
→ Put the subscriptions under **Sandbox**, and assign the "no connection to the corporate network" policy (for example, deny virtual network peering) **at Sandbox**. Company-wide rules still apply from above.

**4. "All subscriptions must send diagnostic logs to the central Log Analytics workspace. Use DeployIfNotExists."**
→ **Intermediate root.** Also remember: DeployIfNotExists needs a **managed identity** on the assignment, and existing resources need a **remediation task**.

**5. "One legacy virtual machine can't meet the disk encryption policy for 90 days while it's replaced. The exception must be documented and must end automatically."**
→ Keep the assignment where it is. Add an **exemption** (category **Waiver**) on that VM with an **expiry date**. Not an exclusion: exclusions are permanent and leave no reason recorded.

**6. "A custom policy definition was saved in Subscription A. You need to assign it to the Corp management group."**
→ **You can't.** A definition can be assigned only at or **below** where it is saved. Save it at the intermediate root (or at Corp) first.

**7. "A new subscription was created and isn't getting any of the company policies."**
→ New subscriptions land in the **tenant root group** by default, outside your intermediate root. Move it, or set the **default management group** for new subscriptions (hierarchy settings). With subscription vending, the automation places it correctly.

---

## Exam Traps

| Trap | Why it's tempting | The truth |
| --- | --- | --- |
| **Tenant root group** | It really does cover everything | Microsoft's landing zone guidance is to use an **intermediate root** you control. Tenant root is hard to manage and catches subscriptions you don't govern. |
| **Assign to each subscription** | Feels precise and safe | Breaks *minimize effort*, and **future subscriptions are missed**. |
| **Assign to each resource group** | Even more precise | Even more assignments, and new resource groups escape the rule. |
| **A lower assignment can "allow" what a higher one denies** | Folder permissions sometimes work like that | Policy has **no allow-override**. Every assignment that applies is evaluated. If any one denies, the request is denied. To loosen a rule, use an **exclusion or exemption** at the higher assignment. |
| **Deny removes non-compliant resources** | "Deny" sounds strong | Deny blocks **new** creates and updates. Existing resources are only **marked non-compliant**. |
| **Assigning a Modify or DeployIfNotExists policy fixes old resources** | The policy "deploys if not exists" | It acts on **new or updated** resources. Old ones need a **remediation task**. |
| **Custom definition saved in a subscription, assigned at a management group** | You have the rights at the management group | Definition location limits where it can be assigned: **at or below** where it's saved. |
| **Management groups for dev, test and prod** | Different rules for each environment | CAF says group by **archetype** (Corp, Online), and use separate **subscriptions** per environment. |
| **Azure Blueprints for policy at scale** | Older answers used it | Blueprints is **deprecated**. Use management groups with policy, plus Template Specs or Deployment Stacks. |
| **RBAC or a resource lock instead of policy** | They also restrict things | **RBAC = who** can act. **Policy = what** a resource may look like. **Lock = stop delete or change**, even for Owners. |

---

## Why Architects Choose It

- One assignment high in the tree gives consistent guardrails everywhere and **follows new subscriptions automatically**.
- The scope **is** the design decision. The same policy at the wrong scope either misses workloads or blocks the wrong ones.
- Scope also decides who can manage the policy: whoever has rights on that management group.

## When to Use

- Company-wide rules (regions, tags, logging, the Microsoft cloud security benchmark) → **intermediate root**.
- Rules for one kind of workload → that **archetype's management group** (Corp, Online, Platform).
- One workload's special rule → its **subscription**.

## When NOT to Use

- **Tenant root group** for routine policy.
- Assigning the same policy to many subscriptions one by one.
- Using exclusions for temporary exceptions (use exemptions).

---

## Exam Tips

- Read for **"existing and future"** and **"minimize administrative effort"**. Together they almost always mean the **intermediate root management group**.
- A **management group** answer beats a **subscription** answer whenever more than one subscription must follow the rule.
- **Corp vs. Online** is the most common split question: on-premises connected → Corp; internet-facing → Online.
- Up to **six levels** of management groups below the tenant root. A subscription sits in exactly one management group.
- **Exemption categories:** *Waiver* (accepted risk) and *Mitigated* (handled another way). Exemptions can **expire**.

## AZ-500 overlap

- You already know how to create definitions and initiatives, assign them, pick effects (Deny, Audit, Modify, DeployIfNotExists) and create exemptions.
- You already know that RBAC uses the same scope levels and that permissions inherit down.

## What's new in SC-100

- Choosing the scope as an **architecture decision** inside the [[Azure Landing Zones|landing zone]] management group tree, not as a portal setting.
- The **intermediate root** rule and the Corp/Online/Sandbox split come from the [[Cloud Adoption Framework (CAF)|CAF]] Ready methodology.
- Linking scope to **subscription vending**: new subscriptions inherit guardrails because automation places them in the right management group.

---

## Common Exam Confusion

**Exclusion vs. exemption**

| | Exclusion | Exemption |
| --- | --- | --- |
| What it is | A scope listed **inside** the assignment as "not covered" | A **separate object** that says "this scope doesn't have to comply" |
| Shows in compliance | The resource simply isn't evaluated | Shown as **Exempt**, with a reason |
| Reason recorded | No | Yes: **Waiver** or **Mitigated**, plus a description |
| Can expire | No | **Yes** |
| Use for | Permanent "this was never meant to be covered" | Temporary or approved exceptions |

**Management group vs. subscription vs. resource group scope**

| | Management group | Subscription | Resource group |
| --- | --- | --- | --- |
| Covers | Many subscriptions, **including future ones** | One subscription | One resource group |
| Exam use | Organization or archetype rules | One workload's rules | Rarely the answer |
| Effort | One assignment | One per subscription | One per resource group |

**Azure Policy vs. RBAC vs. resource locks**

| | [[Azure Policy]] | Azure RBAC | Resource lock |
| --- | --- | --- | --- |
| Controls | **What** resources may look like | **Who** may do what | Whether a resource can be **deleted or changed** |
| Applies to Owners? | Yes | Owners have full rights | **Yes**, but an Owner can remove the lock ([[Immutable Vault vs Resource Lock]]) |
| Example | "Only EU regions" | "Team A can manage VMs" | "Nobody deletes this vault" |

---

## Related Services

- [[Azure Policy]] · [[Azure Landing Zones]] · [[Cloud Adoption Framework (CAF)]]
- [[Assigning Regulatory Compliance Standards]] (standards are assigned at management group or subscription scope too)
- [[Microsoft Cloud Security Benchmark (MCSB)]] · [[Microsoft Defender for Cloud]]
- [[Azure Blueprints]] (deprecated) · [[Azure Arc]] (policy on non-Azure machines)
- [[Case Study 2 - Answer Key]] · [[Architecture Decisions]]

## Keywords

- "all existing and future subscriptions", "minimize administrative effort", "single assignment"
- intermediate root management group, tenant root group, management group hierarchy
- Corp, Online, Platform, Sandbox, Decommissioned
- inheritance, exclusion (notScopes), exemption, Waiver, Mitigated, expiry
- definition location, remediation task, default management group for new subscriptions

## References

- [Azure Policy scope](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/scope) — Microsoft Learn
- [Azure Policy exemption structure](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure) — Microsoft Learn
- [Management groups design area](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-management-groups) — Cloud Adoption Framework
