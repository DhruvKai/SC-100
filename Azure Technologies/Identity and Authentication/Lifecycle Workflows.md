---
tags:
  - sc100
type: service
status: needs-verification
domain:
  - ops-identity-compliance
aliases:
  - Lifecycle workflows
  - Lifecycle Workflow
  - LCW
  - Lifecycle management
  - Entra lifecycle management
  - Identity lifecycle management
  - Joiner-mover-leaver
  - JML
---

# Lifecycle Workflows (Identity Lifecycle Management)

> [!IMPORTANT]
> - **Lifecycle management = joiner, mover, leaver, done automatically.** HR data creates and updates the account. **Lifecycle Workflows** run the tasks around it.
> - **Lifecycle Workflows need Microsoft Entra ID Governance** (or Entra Suite, or Microsoft 365 E7). **Not** P2, and so **not** E5.
> - **Leaver essentials:** disable the account, **revoke refresh tokens**, remove groups, Teams, licences and access packages.
> - **Exam trap:** **E5 isn't enough.** And disabling the account isn't enough for a leaver: also **revoke the tokens**.

## Purpose

Automates identity tasks at a user's hire date, role change and leave date, driven by HR data, so access matches employment status without manual tickets.

---

## Plain Language

When HR enters a new starter, the account should exist **before day one**, with a Temporary Access Pass waiting for the manager. When someone changes department, old access should go and new access arrive. When someone leaves, everything should be switched off **on their last day**, not when IT notices. Lifecycle Workflows run these steps on a schedule, triggered by dates and attributes that come from the HR system.

**Memory hook:** *Provisioning makes the account. Workflows do the chores around it. Entitlement management hands out the access.*

---

## The Lifecycle Pieces

| Stage | Microsoft feature | Job |
| --- | --- | --- |
| **Source of truth** | HR system (Workday, SuccessFactors, or any HR system) | Hire date, leave date, department, manager |
| **Create and update the account** | **HR-driven inbound provisioning**: Workday / SuccessFactors connectors, or **API-driven inbound provisioning** for any HR system | Creates users in **AD DS** or **Entra ID** and keeps attributes in sync |
| **Hybrid sync** | [[Entra Connect and Cloud Sync]] | Carries AD users and attributes (including hire and leave dates if mapped) to Entra ID |
| **Tasks at hire, move, leave** | **Lifecycle Workflows** | Temporary Access Pass, welcome email, groups, Teams, licences, disable, revoke tokens, delete |
| **Access to resources** | [[Entitlement Management\|Entitlement management]] | Access packages, assigned or removed by LCW tasks or auto-assignment |
| **Access in SaaS apps** | Outbound app provisioning (SCIM) | Creates and **deprovisions** accounts in Salesforce, ServiceNow and others |
| **Periodic check** | Access reviews | Catches what the automation missed |
| **Admin rights** | [[PIM]] | Kept out of the joiner flow. Admin access is eligible and activated separately. |

---

## How a Workflow Is Built

```
Workflow = Template + Execution conditions + Tasks
             (category)    trigger (when) + scope (who)
```

### Triggers

| Trigger | Fires when | Example |
| --- | --- | --- |
| **Time based attribute** | A date attribute is X days before/after today (`employeeHireDate`, `employeeLeaveDateTime`, `createdDateTime`) | 7 days before hire → pre-hire tasks |
| **Attribute changes** | A chosen attribute changes (e.g. department, jobTitle) | Mover: department changed |
| **Group membership change** | User added to or removed from a group | Joined the "Finance" group |
| **Sign-in inactivity** | No sign-in for a set period | Offboard inactive accounts |
| **Run on demand** | An admin runs it for selected users, ignoring conditions | **Real-time termination** of a fired employee |

- Scheduled workflows are evaluated every **3 hours by default** (configurable). Scheduling must be turned on after you create the workflow.
- **Scope** = a rule on user properties (for example `department eq 'Sales'`), or the group for group-based triggers.
- Each task can be **enabled or disabled**, and every run is logged in workflow history for audit.

### Built-in templates (16)

| Category | Templates |
| --- | --- |
| **Joiner** | Onboard pre-hire employee · Onboard new hire employee · Post-Onboarding of an employee · Pre-hire identity verification initiation (preview) · New Hire employee onboarding with identity verification (preview) |
| **Mover** | Real-time employee change (on demand) · Employee group membership changes · Employee job profile change · Transition agent sponsorships when a sponsor changes roles |
| **Leaver** | Real-time employee termination (on demand) · Pre-Offboarding of an employee · Offboard an employee · Post-Offboarding of an employee · Pre-Offboard inactive users · Offboard inactive users · Transition agent sponsorships when a sponsor leaves |

The two agent-sponsorship templates need [[Microsoft Agent 365]] (or E7). They move an AI agent's sponsor to the leaver's manager, so agents never end up without an owner ([[Microsoft Entra Agent ID]]).

### Key built-in tasks

| Category | Tasks |
| --- | --- |
| **Joiner** | **Generate Temporary Access Pass and send it to the user's manager** · Send welcome email · Send onboarding reminder · Enable user account · Verified ID checks (preview) |
| **Joiner / mover** | **Request user access package assignment** · Assign licences · Add user to groups / Teams · Update user attributes |
| **Mover** | Notify manager of the move · Remove access package assignment · Remove selected licences · Remove from selected groups |
| **Leaver** | **Disable user account** · **Revoke all refresh tokens** · Remove from all groups / all Teams · Remove all licences · **Remove all access package assignments** · Cancel pending access package requests · Delete user · Emails to the manager before, on and after the last day |
| **Any** | **Run a custom task extension** ([[Logic Apps]]): call ServiceNow, payroll, an on-prem script, anything |

---

## Reference Designs

**Joiner: ready on day one, passwordless**

```
HR enters new hire  →  inbound provisioning creates the account (disabled)
  −7 days  Onboard pre-hire: generate TAP, email it to the manager
   0 days  Onboard new hire: enable account, add groups/Teams, assign licences,
           request birthright access package, welcome email
  +7 days  Post-onboarding: reminder, extra access
```

The TAP lets the user register **phishing-resistant** methods on day one without ever having a password ([[Authentication Methods and Strengths]]).

**Mover: no access piling up**

```
HR changes department  →  attribute-change trigger
  Remove old access package / groups  →  request new package  →  notify manager
```

**Leaver: cut access on the last day**

```
employeeLeaveDateTime from HR
  −7 days  Pre-offboarding: remove from selected groups, email the manager
   0 days  Offboard: disable account, revoke refresh tokens,
           remove all access packages, groups, Teams and licences
  +30 days Post-offboarding: delete user
Fired immediately?  →  Real-time employee termination (run on demand)
```

- **Revoke refresh tokens** matters: disabling an account doesn't end sessions that already hold tokens. Apps that support [[Continuous Access Evaluation]] react to the disable or revoke in near real time. Others continue until the access token expires.
- **Hybrid users:** the on-premises account is the **source of authority**. Disable it in AD DS (inbound provisioning to AD, or a custom task extension) as well as running the cloud tasks. See the Verification Flag.

---

## Licensing

| Feature | Licence |
| --- | --- |
| HR-driven inbound provisioning (Workday, SuccessFactors) | Entra ID **P1** or higher |
| **Lifecycle Workflows** (and LCW custom extensions) | **Microsoft Entra ID Governance**, Entra Suite, or **Microsoft 365 E7** |
| Agent sponsorship tasks | **Microsoft Agent 365** or E7 |
| Entitlement management basics, access reviews, PIM | Entra ID **P2** (so **E5**) |

- ID Governance is an **add-on**. The tenant still needs P1 or P2 (Microsoft 365 E3 or E5 qualifies).
- License every user **in scope** of a workflow.
- Exam trap: **"The tenant has Microsoft 365 E5 and wants to automate joiner/mover/leaver tasks"** → buy **Entra ID Governance** (or Entra Suite). E5 is not enough. See [[Microsoft 365 Licensing]].

---

## Why Architects Choose It

- **Leavers keep access** in most audits. A workflow tied to the HR leave date closes the gap without tickets.
- **Passwordless onboarding**: the TAP goes to the manager before day one, with no password ever issued.
- **Movers** are where privilege creep happens. Attribute-change triggers remove old access automatically.
- Supports [[Zero Trust]] (verify explicitly, least privilege) and gives audit evidence for every run.
- Keeps **agents** governed when their human sponsor leaves.

## When to Use

- The organization has an HR system and wants identity driven by it.
- Requirements say *on the user's last day*, *before the start date*, *when an employee changes department*.
- Inactive accounts must be found and offboarded automatically.

## When NOT to Use

- **Requesting access with approval** → [[Entitlement Management]].
- **Periodic recertification** → access reviews.
- **Temporary admin roles** → [[PIM]].
- **Group membership by attribute, no tasks needed** → dynamic groups (P1).
- **Just syncing AD users to the cloud** → [[Entra Connect and Cloud Sync]].

---

## Exam Tips

- **"Automate joiner, mover and leaver"**, **"on the employee's last day"**, **"before the hire date"** → **Lifecycle Workflows**, licence **Entra ID Governance**.
- **"Generate a Temporary Access Pass for new hires and send it to their manager"** → the **Onboard pre-hire employee** template.
- **"An employee is dismissed and must lose access immediately"** → **Real-time employee termination** (run on demand). Disable the account **and revoke refresh tokens**.
- **"Workday is the source of truth for accounts"** → HR-driven **inbound provisioning**. LCW does tasks, it doesn't create accounts.
- **"Any HR system, including one with no connector"** → **API-driven inbound provisioning**.
- **"Remove access when users change department"** → mover workflow (attribute-change trigger) or an access package **auto-assignment** policy.
- **"Integrate with an external system during offboarding"** → **custom task extension** (Logic Apps).
- **"Accounts that haven't signed in for 90 days"** → **Offboard inactive users** template (sign-in inactivity trigger), or an access review of inactive users.

## AZ-500 Overlap

AZ-500 covers user creation, groups and PIM. Lifecycle Workflows and HR-driven provisioning are new for SC-100.

## What's New in SC-100

- Designing **identity lifecycle** end to end: HR source → provisioning → workflows → access packages → reviews.
- Knowing which part needs **ID Governance**, so the licence in the design can actually be bought.
- Leaver design that ends **sessions**, not only accounts (token revocation, [[Continuous Access Evaluation]]).
- Agent identity sponsorship as part of lifecycle (Agent 365).

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Lifecycle Workflows vs. HR inbound provisioning** | Runs **tasks** at dates and changes vs. **creates and updates** the account from HR data. You usually need both. |
| **Lifecycle Workflows vs. [[Entitlement Management]]** | Tasks around employment events vs. requestable, approved resource bundles. LCW can request or remove packages. |
| **Lifecycle Workflows vs. access reviews** | Acts automatically at an event vs. asks people to confirm access from time to time. |
| **Lifecycle Workflows vs. dynamic groups** | Timed, multi-step tasks (TAP, emails, disable, delete) vs. instant membership by rule, with no tasks. |
| **Lifecycle Workflows vs. [[PIM]]** | Employment lifecycle vs. just-in-time admin roles. |
| **Disable account vs. revoke refresh tokens** | Stops new sign-ins vs. invalidates existing sessions' refresh tokens. A leaver needs both. |
| **ID Governance vs. P2** | Lifecycle Workflows, auto-assignment, custom extensions, ML-assisted reviews vs. PIM, standard access reviews and entitlement management. |

---

## Keywords

- Joiner-mover-leaver (JML), onboarding, offboarding, pre-hire, last day
- `employeeHireDate`, `employeeLeaveDateTime`, attribute change, sign-in inactivity
- Temporary Access Pass to manager, real-time termination, run on demand
- Revoke refresh tokens, remove licences, remove access packages
- Custom task extension, Logic Apps
- HR-driven provisioning, Workday, SuccessFactors, API-driven inbound provisioning
- Microsoft Entra ID Governance, Entra Suite, Microsoft 365 E7

---

## Related Services

- [[Microsoft Entra ID Governance]]
- [[Entitlement Management]]
- [[Entra ID]]
- [[Entra Connect and Cloud Sync]]
- [[PIM]]
- [[Authentication Methods and Strengths]]
- [[Continuous Access Evaluation]]
- [[Logic Apps]]
- [[Microsoft Entra Agent ID]]
- [[Microsoft Agent 365]]
- [[Microsoft Graph]]
- [[Identity and Access Management (IAM)]]
- [[Microsoft 365 Licensing]]

---

## References

- [What are lifecycle workflows?](https://learn.microsoft.com/en-us/entra/id-governance/what-are-lifecycle-workflows) — Microsoft Learn
- [Understanding lifecycle workflows](https://learn.microsoft.com/en-us/entra/id-governance/understanding-lifecycle-workflows) — Microsoft Learn
- [Lifecycle workflow templates](https://learn.microsoft.com/en-us/entra/id-governance/lifecycle-workflow-templates) — Microsoft Learn
- [Lifecycle workflow built-in tasks](https://learn.microsoft.com/en-us/entra/id-governance/lifecycle-workflow-tasks) — Microsoft Learn
- [ID Governance licensing fundamentals](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals) — Microsoft Learn

---

## Verification Flag

- **Hybrid (synced) users:** confirm which leaver tasks work on synchronized users today. The design here assumes the AD DS account must also be disabled on-premises, because AD is the source of authority.
- **Licensing for inbound provisioning:** P1 for the Workday and SuccessFactors connectors is well established. Confirm the licence for **API-driven** inbound provisioning.
- **Schedule range:** the default is 3 hours. Check the allowed range on the "Customize workflow schedule" page.
