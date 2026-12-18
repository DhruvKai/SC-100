---
tags:
  - sc100
  - case-study
type: case-study
domain:
  - ops-identity-compliance
aliases:
  - CS6
  - Pellucid Insurance
---

# Case Study 6: Pellucid Insurance

> [!NOTE]
> **Exam simulation.** Original scenario written for practice. It is not a real exam question. Time limit: **25 minutes** for the case and all 10 questions. Answer on paper, then open [[Case Study 6 - Answer Key]].
> No wiki links appear until the answer key, because the real exam gives no hints. Method: [[Case Studies]].

**Tabs:** [[#Overview]] · [[#Existing Environment]] · [[#Problem Statements]] · [[#Requirements]] · [[#Questions]]

---

## Overview

Pellucid Insurance Group is an insurance company that has its headquarters in Dublin, Ireland. Pellucid has offices in Ireland, the United Kingdom and the Netherlands, and has 9,200 employees.

Three months ago, Pellucid acquired Fenwick Mutual, a UK insurer that has 2,300 employees.

Pellucid is regulated by the Central Bank of Ireland and is subject to the EU Digital Operational Resilience Act (DORA).

---

## Existing Environment

### Pellucid identity

- Pellucid has an on-premises Active Directory Domain Services (AD DS) domain named pellucid.local and a Microsoft Entra tenant named pellucid.ie.
- Users are synchronized by using Microsoft Entra Connect Sync. Authentication is federated by using six Active Directory Federation Services (AD FS) servers and four Web Application Proxy servers. Password hash synchronization is not enabled.
- All Pellucid employees have Microsoft 365 E5 licences.
- Pellucid's HR-driven provisioning sets the employeeHireDate and employeeLeaveDateTime attributes for every employee in Microsoft Entra ID.

### Fenwick identity

- Fenwick has a Microsoft Entra tenant named fenwickmutual.co.uk. All Fenwick users are cloud-only and use Microsoft Entra multifactor authentication (MFA).
- All Fenwick users have Microsoft 365 E3 licences.
- Fenwick will keep its tenant for at least two years.

### Administration

- Pellucid has 14 Global Administrators. All the assignments are permanent.
- Sixty users are permanently assigned the Owner role for Pellucid's Azure subscriptions.
- Pellucid has three regional help desk teams, one each in Ireland, the United Kingdom and the Netherlands. Every help desk technician is assigned the Helpdesk Administrator role for the whole tenant.
- The country attribute of every Pellucid user is set correctly.
- Pellucid has 40 executives. The executives are not assigned any administrator roles.

### Applications and external users

- **Broker Portal**: a web application integrated with Microsoft Entra ID. About 1,300 independent insurance brokers from 110 brokerage firms use it. The brokers currently use local accounts stored in the application database. Most brokerage firms use Microsoft Entra ID; the rest use other email providers.
- **MyPolicy**: a mobile app used by about 800,000 policyholders. Policyholders sign in by using a username and password stored in a custom database.
- **Claims Automation**: a service that runs on an on-premises server in Dublin. It signs in to Microsoft Entra ID as a service principal of a single-tenant app registration by using a client secret.

---

## Problem Statements

Pellucid identifies the following issues:

- Fenwick users cannot access Pellucid's SharePoint sites and Teams teams without separate invitations, and they do not appear in Pellucid's global address list.
- An audit found 37 accounts of former employees that remained enabled for more than 30 days after the employees left.
- Last month, a failure in the Dublin datacenter made the AD FS servers unavailable, and no Pellucid user could sign in to Microsoft 365 for four hours.
- An attacker used an adversary-in-the-middle phishing page to capture the password and MFA response of a Global Administrator.
- Help desk technicians in the Netherlands reset passwords for users in Ireland without approval.

---

## Requirements

### Merger requirements

Pellucid identifies the following requirements for Fenwick:

- Fenwick users must be created in pellucid.ie automatically, must appear in Pellucid's global address list, and must be removed from pellucid.ie when they are removed from fenwickmutual.co.uk.
- Fenwick users must not see consent prompts when they first access Pellucid resources.
- Fenwick users must not be asked to register for MFA again in pellucid.ie.

### Authentication requirements

Pellucid identifies the following authentication requirements:

- AD FS must be decommissioned.
- Users must be able to sign in to Microsoft 365 when the on-premises datacenters are unavailable.
- Microsoft Entra ID Protection must be able to detect leaked credentials for Pellucid users.
- The change must be rolled out to groups of users in stages, with the ability to move a group back.

### Privileged access requirements

Pellucid identifies the following privileged access requirements:

- Except for two emergency access accounts, no user must be permanently assigned the Global Administrator role.
- Activation of the Global Administrator role must require approval.
- Activation of the Global Administrator role must require phishing-resistant MFA, even if the user signed in by using a weaker method.
- Every quarter, a designated reviewer for each subscription must review who can hold the Owner role for that subscription. Users who are not approved must lose the role automatically.

### Help desk requirements

Pellucid identifies the following help desk requirements:

- Each regional help desk team must be able to reset passwords only for users in its own country. New users must be included automatically.
- Only a designated Executive Support team must be able to change the executives' accounts. Other administrators, including Global Administrators, must not be able to change the executives' accounts unless they are explicitly granted access.

### Lifecycle requirements

Pellucid identifies the following lifecycle requirements:

- On each employee's last day, the account must be disabled, removed from all groups and Teams, and the employee's sessions must be revoked. The manager must receive an email.
- Two days before each new employee's hire date, a Temporary Access Pass must be generated and sent to the employee's manager.

### Broker requirements

Pellucid identifies the following requirements for Broker Portal:

- Brokers must request access themselves. A Pellucid partner manager must approve each request.
- Access must expire after 180 days unless it is renewed.
- Each brokerage firm's sponsor must review the firm's brokers every quarter.
- When Pellucid ends its contract with a brokerage firm, the firm's brokers must lose access, and their accounts must be removed from pellucid.ie automatically.

### Policyholder requirements

Pellucid identifies the following requirements for MyPolicy:

- Policyholders must be able to sign up and sign in by using a Google account, a Facebook account, or an email one-time passcode.
- Policyholder identities must be kept separate from the identities of employees.
- The solution must support future growth to millions of users.

### Workload identity requirements

Pellucid identifies the following requirements for Claims Automation:

- Sign-ins by the Claims Automation service principal from outside Pellucid's public IP address ranges must be blocked.
- If the service principal shows signs of compromise, the risk must be detected.

### Licensing requirement

Pellucid must minimize licensing costs.

---

## Questions

### Question 1

You need to recommend how to configure cross-tenant synchronization to meet the merger requirements.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Item | Options |
| --- | --- |
| Tenant in which to create the cross-tenant synchronization configuration | fenwickmutual.co.uk · pellucid.ie · Both tenants · Neither tenant; use Microsoft Entra Connect Sync |
| Inbound cross-tenant access setting in pellucid.ie for Fenwick | Allow users to synchronize into this tenant, and automatically redeem invitations · Block B2B collaboration · Configure tenant restrictions · Allow B2B direct connect |
| Setting that prevents a second MFA registration | Trust multifactor authentication from fenwickmutual.co.uk in Pellucid's inbound trust settings · Trust MFA in Fenwick's outbound settings · Exclude Fenwick users from all Conditional Access policies · Create a named location for Fenwick's IP addresses |

---

### Question 2

You need to recommend a solution to meet the authentication requirements.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Item | Options |
| --- | --- |
| Authentication method | Password hash synchronization · Pass-through authentication · Add AD FS servers in a second datacenter · Certificate-based authentication only |
| Migration approach | Staged rollout by security group · Convert all domains from federated to managed in one change · Create new cloud-only accounts for all users · Enable seamless single sign-on only |

---

### Question 3

You need to recommend a solution for the Global Administrator role. The solution must meet the privileged access requirements.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Item | Options |
| --- | --- |
| Assignment | Eligible assignments in PIM with approval required on activation · Active assignments with an end date · Permanent assignments protected by Conditional Access · Membership of a security group that is assigned the role permanently |
| Phishing-resistant MFA at activation | In the PIM role settings, require a Conditional Access authentication context, and create a Conditional Access policy for that context that requires the phishing-resistant MFA authentication strength · In the PIM role settings, require Azure MFA on activation · Create a Conditional Access policy that targets the Global Administrator directory role and requires phishing-resistant MFA · Create a sign-in risk policy in ID Protection |

---

### Question 4

You need to recommend a solution to meet the help desk requirements.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Requirement | Options |
| --- | --- |
| Regional password resets | An administrative unit per country with a dynamic membership rule based on the country attribute, and the Helpdesk Administrator role assigned at the scope of each administrative unit · A security group per country, with the Helpdesk Administrator role assigned for the whole tenant · A separate Microsoft Entra tenant for each country · Azure RBAC role assignments at the resource group scope |
| Executive accounts | A restricted management administrative unit, with the Executive Support team assigned roles at its scope · A standard administrative unit that contains the executives · PIM for Groups for the executives · The Protected Users group in AD DS |

---

### Question 5

You need to recommend a solution to meet the lifecycle requirements.

What should you recommend?

- A. Lifecycle Workflows: a leaver workflow triggered by employeeLeaveDateTime and a pre-hire workflow triggered by employeeHireDate
- B. Quarterly access reviews of all users in the tenant
- C. Access packages in entitlement management with a 180-day expiration
- D. A scheduled PowerShell script that disables accounts whose employeeLeaveDateTime has passed

---

### Question 6

For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

| Statement | Yes | No |
| --- | --- | --- |
| Pellucid can use Lifecycle Workflows without purchasing additional licences, because all employees have Microsoft 365 E5 licences. | ○ | ○ |
| Fenwick must purchase additional licences before its users can be synchronized by using cross-tenant synchronization. | ○ | ○ |
| Blocking sign-ins by the Claims Automation service principal from outside Pellucid's IP address ranges requires Microsoft Entra Workload ID Premium licences. | ○ | ○ |

---

### Question 7

You need to recommend a solution to meet the broker requirements.

What should you recommend?

- A. Invite each broker as a B2B guest, and add the guests to a security group that is assigned to Broker Portal.
- B. Create an access package in entitlement management with a connected organization for each brokerage firm, approval by a partner manager, a 180-day expiration and quarterly access reviews by the sponsors. Configure the external user lifecycle settings to remove users who lose their last assignment.
- C. Configure cross-tenant synchronization from each brokerage firm's tenant to pellucid.ie.
- D. Configure B2B direct connect with each brokerage firm.

---

### Question 8

You need to recommend an identity solution for MyPolicy.

What should you recommend?

- A. Create an Azure AD B2C tenant, and configure Google and Facebook as identity providers.
- B. Create a Microsoft Entra External ID external tenant, and configure Google, Facebook and email one-time passcode sign-in.
- C. Invite the policyholders as B2B guests in pellucid.ie, and enable email one-time passcode.
- D. Create accounts for the policyholders in pellucid.local, and synchronize them to pellucid.ie.

---

### Question 9

You need to recommend a solution to meet the workload identity requirements.

What should you recommend?

- A. A Conditional Access policy for workload identities that blocks the service principal outside a named location of Pellucid's IP ranges, and the risky workload identities report in ID Protection
- B. A Conditional Access policy that targets all users and blocks access from outside a named location of Pellucid's IP ranges
- C. Replace the client secret with a certificate stored in Azure Key Vault
- D. A user risk policy in ID Protection

---

### Question 10

You need to meet the privileged access requirement for reviewing the Owner role.

What should you use?

- A. Access reviews of Azure resource roles in PIM, with a designated reviewer for each subscription and auto-apply results enabled
- B. Azure Policy with an audit effect for Owner role assignments
- C. A Microsoft Sentinel workbook that lists role assignments
- D. Entitlement management access packages that include the Owner role

---

**Answers:** [[Case Study 6 - Answer Key]]
