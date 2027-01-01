---
tags:
  - sc100
type: service
domain:
  - ops-identity-compliance
aliases:
  - Entitlement management
  - Access packages
  - Access package
  - Catalogs
  - Connected organizations
  - My Access portal
---

# Entitlement Management

> [!IMPORTANT]
> - **Entitlement management = access you ask for, that someone approves, and that ends on its own.**
> - **Access package = one bundle** of groups, Teams, apps and SharePoint sites. A **policy** says who can request it, who approves and when it expires.
> - **Best answer for partners:** external users are invited when approved and **removed automatically** when their last package expires.
> - **Exam trap:** **P2 already includes** access packages. Don't buy ID Governance unless the question names an extra, such as auto-assignment.

## Purpose

The [[Microsoft Entra ID Governance]] feature that bundles access into requestable, approved, time-limited packages for employees, guests and agents.

---

## Plain Language

Instead of IT adding someone to six groups, two apps and a SharePoint site by hand, the resource owners build one **access package**. People ask for it in the **My Access** portal. A manager or sponsor approves, and the user gets everything at once. When the end date arrives, everything is removed at once. For a partner, the guest account is created on approval and deleted after the access ends.

**Memory hook:** *Catalog = the shop. Access package = the product. Policy = who may buy it, who signs off, and when it expires.*

---

## Building Blocks

| Part | What it is | Key facts |
| --- | --- | --- |
| **Catalog** | Container of resources and access packages | The unit of **delegation**. Non-admins can add only resources they own. |
| **Resource** | What the package grants | Security groups, **Microsoft 365 groups and Teams**, **enterprise apps** (app roles), **SharePoint Online sites**. Also API permissions for agents (Agent ID) and, in preview, Entra roles, SAP IAG roles and Snowflake roles. |
| **Access package** | A bundle of resource roles | One or more policies. Assignments are what users hold. |
| **Policy** | Rules for one audience | Who can request · approval stages · requestor questions · **expiry** · access reviews of assignments |
| **Assignment** | A user holding the package | From a request, an admin's direct assignment, an **auto-assignment** rule, or a [[Lifecycle Workflows\|lifecycle workflow]] task |
| **Connected organization** | A partner's Entra tenant or domain | Lets its users request packages **before** they exist as guests |
| **My Access** | `myaccess.microsoft.com` | Where users request, approvers approve and reviewers review |

### Who can request (per policy)

| Option | Use for |
| --- | --- |
| Users in your directory (specific users/groups, or all members) | Employee self-service |
| Specific **connected organizations** | Known partners |
| **All configured connected organizations** | Every approved partner |
| **All users**, including external users not yet invited | Open collaboration (use with strong approval) |
| None: **administrator direct assignment** only | Controlled access, nobody self-requests |

### Approval and expiry

- **Up to three approval stages**, with alternate approvers if no one acts. Approvers can be specific users, **managers**, or **internal/external sponsors** of the connected organization.
- **Requestor justification** and custom **questions** collected at request time.
- **Expiry:** on a date, after a number of days or hours, or never. Users can be allowed to **request an extension**.
- **Access reviews** can be scheduled on a policy's assignments, so long-lived access is recertified.

### Separation of duties

- Mark access packages or groups as **incompatible**. Anyone holding one **can't request** the other.
- Exam trigger: *"users who can raise purchase orders must not be able to approve them"*.

---

## External Users (Partners)

```
Partner user requests package in My Access
   ↓  (connected organization is allowed by policy)
Approval → user invited as B2B guest automatically → assigned
   ↓
Last assignment expires
   ↓  default: blocked from signing in
After 30 days (configurable, 0 = immediately) → guest account removed
```

- Settings: **Block external user from signing in**, **Remove external user**, **days before removing**.
- This applies to guests **created by entitlement management**. For guests who already exist → [[Microsoft Entra ID Governance|access reviews]] or [[Lifecycle Workflows]] (inactive-user templates).
- Guests are billed for governance features through **MAU billing**, and an Azure subscription must be linked ([[External Identities (B2B and B2C)]]).

---

## Delegation Roles

| Role | Scope | Can do |
| --- | --- | --- |
| **Catalog creator** | Tenant | Create catalogs, and becomes owner of each one created |
| **Connected Organization Administrator** | Tenant | Create and manage connected organizations |
| **Catalog owner** | Catalog | Manage resources and access packages in the catalog |
| **Access package manager** | Catalog | Create and manage packages, policies, requests and assignments |
| **Access package assignment manager** | Catalog | Assign and remove users, but can't create or edit packages |
| **Catalog reader** | Catalog | View packages |

**Approver and requestor are rights from a policy, not roles.** Delegating to business owners means IT doesn't decide who needs what ([[Microsoft Entra Built-in Roles]]).

---

## Licensing

| Capability | Entra ID **P2** | **ID Governance** / Entra Suite / E7 |
| --- | --- | --- |
| Access packages (groups, Teams, apps, SharePoint), self-request, My Access | ✅ | ✅ |
| Multi-stage approval, managers and connected-org sponsors as approvers, requestor questions | ✅ | ✅ |
| Expiry, **external user lifecycle**, **separation of duties**, admin direct assignment (incl. guests) | ✅ | ✅ |
| **Auto-assignment policies** (assign by user attributes) | ❌ | ✅ |
| **Custom extensions** ([[Logic Apps]]), external approval logic | ❌ | ✅ |
| Sponsors from the user's profile as approvers, managers requesting for their staff | ❌ | ✅ |
| **Verified ID** check on request | ❌ | ✅ |
| [[Identity Protection]] and [[Insider Risk Management]] integration (block risky requestors) | ❌ | ✅ |
| **Entra roles** in access packages (preview) | ❌ | ✅ |
| Suggested access packages in My Access | ❌ | ✅ |

- **No new governance features will be added to P2.** New ones land in ID Governance.
- **Microsoft 365 E5 includes P2**, so basic entitlement management needs no purchase on E5. See [[Microsoft 365 Licensing]].

---

## Why Architects Choose It

- Access stops piling up. Every assignment has an **owner, an approver and an end date**, which auditors ask for.
- Resource owners decide who gets access, through delegation, so IT doesn't have to.
- **B2B onboarding and offboarding in one place.** No orphaned guests.
- [[Zero Trust]] least privilege for ordinary access, as [[PIM]] provides for admin roles.

## When to Use

- Project or partner access with a **fixed end date**.
- Self-service requests with **approval** and a record of justification.
- Bundling many resources that users always need together.
- **Separation of duties** between conflicting access.
- Attribute-based birthright access with removal when attributes change (auto-assignment, ID Governance).

## When NOT to Use

- **Temporary admin roles** → [[PIM]] (eligible, activate for hours).
- **Recertify access that already exists** (not granted through a package) → access reviews.
- **Joiner/leaver tasks** like a Temporary Access Pass on day one, or disabling on the last day → [[Lifecycle Workflows]].
- Deciding at **sign-in** → [[Conditional Access]].
- Membership that should follow attributes in real time, with no request or approval → **dynamic groups**.

---

## Exam Tips

- **"Request", "approve", "expires after 90 days", "bundle"** → access package.
- **"Partner users must be onboarded on approval and removed when the project ends"** → connected organization + access package. The guest is blocked, then deleted after 30 days by default.
- **"Users who hold X must not get Y"** → separation of duties (incompatible packages).
- **"Assign automatically to everyone in Sales, remove when they move"** → auto-assignment policy (**ID Governance**, not P2).
- **"Call an external ticketing system during approval"** → custom extension (Logic Apps, **ID Governance**).
- **"Review guest access every quarter"** → access review on the **access package policy**.
- **"Let business owners manage their own app access"** → catalog owner / access package manager delegation.
- Licence trap: P2 (and so E5) already covers standard entitlement management. Don't pick "buy ID Governance" unless the scenario names an ID Governance-only feature. See item 7 in [[Corrected Facts]].

## AZ-500 Overlap

AZ-500 introduced access packages and catalogs briefly. You know the portal. SC-100 asks which feature to recommend and which licence it needs.

## What's New in SC-100

- Choosing between entitlement management, access reviews, [[Lifecycle Workflows]], [[PIM]] and dynamic groups for a requirement.
- External user lifecycle as a **guest sprawl** control in a [[Zero Trust]] design.
- The P2 vs. ID Governance split, which moves over time.
- Agents: access packages can grant **API permissions** to agent identities ([[Microsoft Entra Agent ID]]).

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Entitlement management vs. [[PIM]]** | Ordinary access, requested and expiring in days/months vs. **privileged roles**, activated for hours |
| **Entitlement management vs. PIM for Groups** | A bundle of resources with request policies vs. just-in-time **membership/ownership** of one group (often a privileged group) |
| **Access package vs. access review** | How access is **given** (with an end date) vs. whether existing access should **continue** |
| **Auto-assignment policy vs. dynamic group** | An attribute rule that assigns a **whole package** (with expiry and audit) vs. membership of **one group** by rule |
| **Entitlement management vs. [[Lifecycle Workflows]]** | Access to resources vs. **tasks** at hire, move and leave dates. LCW can request or remove packages as a task. |
| **Connected organization vs. cross-tenant access settings** | Who may **request** a package vs. whether B2B with that tenant is allowed at all, and trust of MFA/device claims ([[External Identities (B2B and B2C)]]) |
| **Catalog vs. [[Administrative Units\|administrative unit]]** | Delegates management of **access packages** vs. delegates management of **users, groups and devices** |

---

## Keywords

- Access package, catalog, resource roles, policy, assignment
- My Access portal, request, justification, approval stages, alternate approvers
- Connected organization, sponsors, external user lifecycle, guest sprawl
- Expiration, extension, access review of assignments
- Separation of duties, incompatible access packages
- Auto-assignment policy, custom extension, Logic Apps, Verified ID
- Catalog creator, catalog owner, access package manager, access package assignment manager

---

## Related Services

- [[Microsoft Entra ID Governance]]
- [[Lifecycle Workflows]]
- [[PIM]]
- [[External Identities (B2B and B2C)]]
- [[Conditional Access]]
- [[Identity Protection]]
- [[Insider Risk Management]]
- [[Logic Apps]]
- [[Microsoft Entra Agent ID]]
- [[Securing Privileged Access]]
- [[Identity and Access Management (IAM)]]
- [[Microsoft 365 Licensing]]

---

## References

- [What is entitlement management?](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview) — Microsoft Learn
- [Govern access for external users](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-external-users) — Microsoft Learn
- [Delegation and roles in entitlement management](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-delegate) — Microsoft Learn
- [ID Governance licensing fundamentals](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals) — Microsoft Learn
