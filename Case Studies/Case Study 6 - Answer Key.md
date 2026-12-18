---
tags:
  - sc100
  - case-study
type: answer-key
domain:
  - ops-identity-compliance
aliases:
  - CS6 Answers
---

# Case Study 6: Answer Key (Pellucid Insurance)

Back to the case: [[Case Study 6 - Pellucid Insurance]] · Method and score log: [[Case Studies]]

> [!TIP]
> - Every question shows **why the right answer is right** and, for each wrong option, **why it looks right** and **why it still fails**.
> - Identity questions are decided by **who the user is**: our employee, a merged company, a partner, a customer, or a service. Name that first.

---

## Quick Answers

| Q | Answer | Points | Topic |
| --- | --- | --- | --- |
| 1 | Fenwick tenant · Allow sync + auto-redeem · Trust MFA inbound | 3 | Cross-tenant synchronization |
| 2 | Password hash sync · Staged rollout | 2 | AD FS migration |
| 3 | Eligible with approval · Authentication context + authentication strength | 2 | PIM |
| 4 | Dynamic administrative units · Restricted management AU | 2 | Delegated administration |
| 5 | **A** | 1 | Lifecycle Workflows |
| 6 | No · No · Yes | 3 | Licensing |
| 7 | **B** | 1 | Entitlement management |
| 8 | **B** | 1 | Customer identity |
| 9 | **A** | 1 | Workload identities |
| 10 | **A** | 1 | Access reviews |
| | **Total** | **17** | Pass mark for practice: **12/17 (70%)** |

---

## Question 1: Cross-tenant synchronization

**Answer:** Configuration in **fenwickmutual.co.uk** · **Allow users to synchronize into this tenant, and automatically redeem invitations** · **Trust MFA from fenwickmutual.co.uk in Pellucid's inbound trust settings**.

**Decided by:** *"created in pellucid.ie automatically … removed … when they are removed from fenwickmutual.co.uk"*, *"must not see consent prompts"* and *"must not be asked to register for MFA again"*.

**Why this is correct**

- Cross-tenant synchronization is a **push from the source**. The configuration (the sync job, scope and attribute mappings) lives in the **source** tenant: Fenwick.
- The **target** (Pellucid) must agree to receive: its **inbound** setting for Fenwick allows users to sync in. **Automatic redemption**, set on both sides (Fenwick outbound, Pellucid inbound), removes the consent prompt.
- Synced users are created as **B2B members** by default, so they appear in the global address list.
- **Inbound trust settings** decide which claims from the other tenant Pellucid accepts. Trusting Fenwick's MFA claim means Pellucid's Conditional Access accepts the MFA done in Fenwick. No second registration.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| pellucid.ie (configuration) | Pellucid is the parent company, and users are created there | The job runs in the **source**. Pellucid only allows it through inbound settings. |
| Both tenants | Settings are needed on both sides | Access **settings** are on both sides, but the sync **configuration** exists only in the source. |
| Entra Connect Sync | It's the usual sync tool | Connect Sync syncs **AD DS to Entra ID**. Fenwick users are cloud-only, so there's no AD to sync from. |
| Block B2B collaboration | Sounds secure | Blocks the access the merger needs. |
| Tenant restrictions | Cross-tenant control | Controls what **your** users can reach in **other** tenants. Wrong direction. |
| B2B direct connect | No guest accounts, works for Teams shared channels | Creates **no account** in Pellucid, so nothing appears in the address list. |
| Trust MFA in Fenwick's outbound settings | MFA happens in Fenwick | Trust is something the **resource** tenant decides. It's an **inbound** setting in Pellucid. |
| Exclude Fenwick users from Conditional Access | No MFA prompt at all | Removes protection instead of trusting it. Never the right answer. |
| Named location | Skips MFA for known IPs | Fenwick users work from anywhere. Location isn't proof of MFA. |

**Reading lesson:** Cross-tenant questions always have a direction. **Source pushes (configuration and outbound). Target allows (inbound access and trust).**

**Revise:** [[Lab 04 - Cross-tenant Synchronization]] · [[External Identities (B2B and B2C)]] · [[Conditional Access]] · [[Entra Connect and Cloud Sync]]

---

## Question 2: Replacing AD FS

**Answer:** **Password hash synchronization** · **Staged rollout by security group**.

**Decided by:** *"sign in … when the on-premises datacenters are unavailable"*, *"ID Protection must be able to detect leaked credentials"* and *"rolled out to groups of users in stages, with the ability to move a group back"*.

**Why this is correct**

- With **password hash sync**, Microsoft Entra ID checks the password itself. If the Dublin datacenter fails, sign-in still works.
- **Leaked credentials** detection compares hashes found on the dark web with the synced hashes. It needs PHS.
- **Staged rollout** moves selected groups from federated to cloud authentication while the domain stays federated. Remove a group and it goes back to AD FS.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Pass-through authentication | Cloud authentication, passwords stay on-premises | Every sign-in is checked by **on-premises agents**. If the datacenter fails, sign-in fails. No leaked credential detection without PHS. |
| More AD FS servers in a second datacenter | Fixes the single point of failure | Breaks *"AD FS must be decommissioned"*. |
| Certificate-based authentication only | Phishing-resistant and cloud-native | Needs a certificate on every user and device. A huge change, not a replacement for federation, and it doesn't give leaked credential detection. |
| Convert all domains in one change | Fastest way off AD FS | No **stages** and no easy roll back per group. |
| New cloud-only accounts | No dependency on AD | Users lose their existing identity. Massive disruption. |
| Seamless SSO only | Part of a cloud auth setup | It's a **convenience feature** on top of PHS or PTA. It doesn't authenticate anyone by itself. |

**Reading lesson:** *Works when on-prem is down* → PHS, not PTA. *Leaked credentials* → PHS. Two different sentences gave the same answer, which is a good sign you're right.

**Revise:** [[Entra Connect and Cloud Sync]] · [[Identity Protection]] · [[Authentication Methods and Strengths]]

---

## Question 3: Global Administrator activation

**Answer:** **Eligible assignments in PIM with approval** · **PIM requires an authentication context, and a Conditional Access policy for that context requires the phishing-resistant MFA authentication strength**.

**Decided by:** *"no user must be permanently assigned"*, *"must require approval"* and *"must require phishing-resistant MFA, even if the user signed in by using a weaker method"*.

**Why this is correct**

- **Eligible** assignments mean the role is inactive until the user activates it. Approval is a PIM role setting.
- PIM's activation setting can require a **Conditional Access authentication context**. A Conditional Access policy targets that context and requires the **phishing-resistant MFA** authentication strength (FIDO2 security key, passkey, Windows Hello for Business or certificate-based authentication).
- The user must satisfy the stronger method **at the moment of activation**, whatever they used to sign in. That stops the adversary-in-the-middle attack from the problem statement: a captured session can't activate the role.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Active with an end date | Not permanent | Active means the role is **always on** until the end date. No approval at use. |
| Permanent with Conditional Access | Conditional Access protects it | Breaks *no permanent assignments*. |
| Group assigned permanently | Common pattern | Members hold the role permanently. Same failure. |
| PIM requires "Azure MFA" | MFA at activation | Any MFA method passes, including ones that adversary-in-the-middle phishing can capture. Not phishing-resistant. |
| Conditional Access policy targeting the Global Administrator role | The obvious way to protect an admin role | During **activation**, the user doesn't **have** the role yet, so the policy doesn't apply at that moment. Only an authentication context fires during activation. |
| Sign-in risk policy | Reacts to suspicious sign-ins | Risk-based, not a method requirement. An attacker with a good session may score low risk. |

**Reading lesson:** *"Even if the user signed in by using a weaker method"* is the signal for **authentication context**. It's the only control that asks for more **at a specific step**.

**Revise:** [[PIM]] · [[Authentication Context]] · [[Authentication Methods and Strengths]] · [[Conditional Access Policy Components]] · [[Privileged Account Hardening]]

---

## Question 4: Delegated help desk and executives

**Answer:** **An administrative unit per country with dynamic membership on country, and Helpdesk Administrator scoped to each one** · **A restricted management administrative unit, with the Executive Support team assigned at its scope**.

**Decided by:** *"reset passwords only for users in its own country"*, *"New users must be included automatically"*, *"The country attribute … is set correctly"* and *"including Global Administrators, must not be able to change the executives' accounts unless they are explicitly granted access"*.

**Why this is correct**

- **Administrative units** limit a role to a set of users. Helpdesk Administrator scoped to the Ireland AU can reset passwords **only** for Irish users.
- **Dynamic membership** on the country attribute adds new users automatically. The case told you the attribute is reliable for a reason.
- A **restricted management** AU blocks changes to its members by **every** administrator, Global Administrators included, unless that admin has a role assigned **at the AU's scope**. That's exactly the executive requirement.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Security group per country, role for the whole tenant | Groups organize users by country | The role is still **tenant-wide**. A group doesn't limit what the role can touch. This is today's problem. |
| A tenant per country | Strong separation | Huge cost and complexity for a help desk problem. |
| Azure RBAC at resource group | Scoped roles | Azure RBAC is for **Azure resources**. Password resets are a **Microsoft Entra** role. |
| Standard administrative unit | Groups the executives | A standard AU **adds** scoped admins but doesn't **stop** tenant-wide admins. Global Administrators can still change them. |
| PIM for Groups | Protects privileged access | Controls membership of groups. It doesn't stop admins editing user accounts. |
| Protected Users (AD DS) | "Protected" executives | An **AD DS** group that hardens Kerberos. Irrelevant to Entra administration. |

**Reading lesson:** *"Including Global Administrators"* is the phrase for **restricted management**. A normal AU never restricts anyone; it only delegates.

**Also know:** a restricted management AU can only be set **when the AU is created**.

**Revise:** [[Administrative Units]] · [[Microsoft Entra Built-in Roles]] · [[Identity and Access Management (IAM)]]

---

## Question 5: Joiners and leavers

**Answer: A.** Lifecycle Workflows with a leaver workflow on employeeLeaveDateTime and a pre-hire workflow on employeeHireDate.

**Decided by:** *"On each employee's last day … disabled, removed from all groups and Teams … sessions revoked … manager … email"* and *"Two days before each new employee's hire date, a Temporary Access Pass"*. Also: *"HR-driven provisioning sets the employeeHireDate and employeeLeaveDateTime attributes"*.

**Why A is correct**

- Lifecycle Workflows run tasks **on a date**, triggered by employeeHireDate and employeeLeaveDateTime, with an offset (here, minus two days).
- Built-in tasks cover everything in the requirement: generate a TAP and send it to the manager, disable the account, remove from groups and Teams, revoke sessions, email the manager.
- The case states that the date attributes are populated. That's the prerequisite.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| B. Quarterly access reviews | Reviews find accounts that shouldn't exist | Every quarter, not **on the last day**. Leavers could stay enabled for up to three months, which is the audit finding. |
| C. Access packages with expiration | Access expires automatically | Expiry is for **access to resources**, not for disabling an employee account on a date. No TAP. |
| D. PowerShell script | It would work | Custom code to build and maintain, when a built-in feature exists. Exam answers prefer the built-in option. |

**Reading lesson:** *"On the last day"* or *"before the hire date"* = an **event on a date** = Lifecycle Workflows. *"Every quarter"* = access reviews.

**Revise:** [[Lifecycle Workflows]] · [[Microsoft Entra ID Governance]] · [[Entitlement Management]]

---

## Question 6: Licensing

**Answer:** **No** · **No** · **Yes**.

| Statement | Answer | Why |
| --- | --- | --- |
| E5 covers Lifecycle Workflows | **No** | Lifecycle Workflows need **Microsoft Entra ID Governance** (or Entra Suite). E5 includes Entra ID **P2**, which is **not** ID Governance. |
| Fenwick must buy licences for cross-tenant sync | **No** | Cross-tenant sync needs **Entra ID P1** for synced users in the source tenant. Microsoft 365 **E3 includes P1**. |
| Workload ID Premium needed for the service principal block | **Yes** | Conditional Access for **workload identities** (and risky workload identity detection) needs **Workload ID Premium**. P1 and P2 cover users, not service principals. |

**Why each answer is a trap**

- Statement 1 is the classic *"has E5, needs to buy anything?"* trap. E5 has P2. P2 has PIM, access reviews and basic entitlement management, but **not** Lifecycle Workflows.
- Statement 2 looks true because E3 feels like "the small licence". E3 has **P1**, which is all cross-tenant sync needs.
- Statement 3 looks false because people assume E5 or P2 covers "all of Conditional Access". Service principals are a separate SKU.

**Reading lesson:** Sort each feature into its licence before you look at what the company has: **P1** (Conditional Access, sync) · **P2** (PIM, risk, access reviews) · **ID Governance** (Lifecycle Workflows, advanced governance) · **Workload ID Premium** (service principals).

**Revise:** [[Microsoft 365 Licensing]] · [[Microsoft Entra ID Governance]] · [[Conditional Access Policy Components]]

---

## Question 7: Broker access

**Answer: B.** An access package with a connected organization per brokerage firm, partner manager approval, 180-day expiration, quarterly sponsor reviews, and external user lifecycle removal.

**Decided by:** *"request access themselves"*, *"partner manager must approve"*, *"expire after 180 days"*, *"sponsor must review … every quarter"* and *"accounts must be removed from pellucid.ie automatically"*.

**Why B is correct**

- **Entitlement management** lets external users **request** an access package. Approval, expiration and access reviews are built into the package policy.
- A **connected organization** represents each brokerage firm. Ending the contract means removing the connected organization, so its users lose access.
- **External user lifecycle** settings block and then **remove** guests when they lose their last access package assignment.
- It works for firms that use Microsoft Entra ID and for firms that use other email providers (email one-time passcode).

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Invite each broker manually | B2B is the right identity type for partners | No self-service request, no approval workflow, no expiry, no reviews, and guests are never removed. |
| C. Cross-tenant synchronization per firm | Accounts are created and removed automatically | It's for tenants of the **same organization**. Many firms don't use Entra ID. No request or approval. |
| D. B2B direct connect | No guest accounts to clean up | Works only for **Teams shared channels**. Broker Portal is a web app. |

**Reading lesson:** When a requirement lists **request + approve + expire + review**, that's an access package. Each of those words is a setting in its policy.

**Revise:** [[Entitlement Management]] · [[External Identities (B2B and B2C)]] · [[Microsoft Entra ID Governance]]

---

## Question 8: Policyholders

**Answer: B.** A Microsoft Entra External ID external tenant with Google, Facebook and email one-time passcode sign-in.

**Decided by:** *"sign up and sign in by using a Google account, a Facebook account, or an email one-time passcode"*, *"kept separate from the identities of employees"* and *"millions of users"*.

**Why B is correct**

- An **external tenant** is Microsoft's customer identity (CIAM) solution. It is separate from the workforce tenant.
- It supports **self-service sign-up**, **social providers** (Google, Facebook) and **email one-time passcode**.
- It is built to scale to millions of consumer accounts.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Azure AD B2C | The classic customer identity answer, still in many practice tests | **Not sold to new customers since 1 May 2025.** Pellucid is new to customer identity. Existing B2C customers can keep it; new projects go to External ID. |
| C. B2B guests in pellucid.ie | External ID also covers B2B, and OTP is supported | Puts 800,000 customers in the **workforce** tenant. Breaks *kept separate*. B2B is for partners. |
| D. Accounts in AD DS | Pellucid controls them | Customers in the corporate directory: insecure, can't scale, no social sign-in. |

**Reading lesson:** Old answers stay in question banks. If **B2C** appears next to **External ID external tenant** for a **new** project, pick External ID.

**Revise:** [[External Identities (B2B and B2C)]] · [[Entra ID]] · [[Identity and Access Management (IAM)]]

---

## Question 9: Claims Automation service principal

**Answer: A.** Conditional Access for workload identities that blocks sign-ins outside Pellucid's IP ranges, and the risky workload identities report in ID Protection.

**Decided by:** *"Sign-ins by the Claims Automation service principal from outside Pellucid's public IP address ranges must be blocked"*, *"signs of compromise … detected"* and *"single-tenant app registration"*.

**Why A is correct**

- **Conditional Access for workload identities** can block a service principal outside named locations. It supports **single-tenant** service principals, which is why the case said *single-tenant*.
- **ID Protection** detects risk for workload identities (for example, leaked credentials, suspicious sign-ins). Both need Workload ID Premium (see Q6).

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| B. Policy for all users | Named location block is correct in principle | **Users** policies don't apply to service principals. The service would still sign in from anywhere. |
| C. Certificate in Key Vault | Better than a client secret | Improves the credential, but blocks no locations and detects nothing. |
| D. User risk policy | ID Protection detects compromise | **User** risk. Service principals have separate workload identity risk. |

**Also know:** Conditional Access for workload identities can't target **managed identities** or multitenant apps.

**Reading lesson:** In identity questions, **service principal** is a different kind of identity with its own controls and licence. Don't apply user answers to it.

**Revise:** [[Conditional Access Policy Components]] · [[Identity Protection]] · [[Managed Identities]] · [[Workload Identity Federation]]

---

## Question 10: Reviewing Owner access

**Answer: A.** Access reviews of Azure resource roles in PIM, with a designated reviewer per subscription and auto-apply results.

**Decided by:** *"Every quarter, a designated reviewer … must review who can hold the Owner role"* and *"must lose the role automatically"*.

**Why A is correct**

- PIM supports **access reviews of Azure resource roles** at subscription scope, on a recurring schedule.
- Reviews cover both active and eligible assignments ("who **can** hold" the role).
- **Auto-apply** removes assignments that were denied or not reviewed.
- Licence: Entra ID P2, which E5 includes.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| B. Azure Policy audit | Azure Policy is the governance tool for Azure | Policy evaluates **resources**, not role assignments, and nobody reviews or approves anything. |
| C. Sentinel workbook | Lists role assignments | A report. No reviewers, no decisions, no automatic removal. |
| D. Access packages with Owner | Entitlement management has reviews | Owner is a high-privilege role. Microsoft's pattern is **PIM** for privileged roles; access packages are for business access. Also, the requirement is to review **existing** assignments, not request new ones. |

**Reading lesson:** *Recurring review of a role* → access review. *Privileged Azure role* → in PIM.

**Revise:** [[PIM]] · [[Microsoft Entra ID Governance]] · [[Securing Privileged Access]]

---

## Signal vs. Noise

**Sentences that decided answers**

| Section | Sentence (shortened) | Question |
| --- | --- | --- |
| Pellucid identity | **AD FS**, PHS **not enabled** | 2 |
| Pellucid identity | All employees **E5** | 6 |
| Pellucid identity | **employeeHireDate / employeeLeaveDateTime** set | 5 |
| Fenwick | **Cloud-only**, uses Entra MFA | 1 |
| Fenwick | **E3** | 6 |
| Administration | 14 permanent Global Administrators | 3 |
| Administration | Help desk role for the **whole tenant** | 4 |
| Administration | **Country attribute set correctly** | 4 |
| Apps | Brokers: most use Entra ID, **some don't** | 7 |
| Apps | Claims: **single-tenant** service principal, client secret | 9 |
| Problems | Datacenter failure stopped all sign-ins | 2 |
| Problems | Adversary-in-the-middle phishing of a Global Admin | 3 |
| Requirements | *Even if the user signed in by using a weaker method* | 3 |
| Requirements | *Including Global Administrators* | 4 |
| Requirements | *Kept separate from employees* | 8 |

**Noise**

- Office countries, DORA, Central Bank of Ireland
- Number of AD FS and Web Application Proxy servers
- Number of brokerage firms and policyholders (only "millions" growth mattered)
- The 40 executives have no admin roles (relevant only if you thought Privileged Role Administrator rules applied)

---

## Related

- [[Case Studies]] · [[Case Study 1 - Halcyon Freight]] (B2B and cross-tenant access) · [[Case Study 5 - Lindqvist Retail Group]] · [[Case Study 7 - Orrery Biotherapeutics]]
- [[Study Plan]] · [[Architecture Decisions]] · [[Microsoft 365 Licensing]]
