---
tags:
  - sc100
  - case-study
type: case-study
domain:
  - best-practices
  - ops-identity-compliance
  - infrastructure
aliases:
  - CS1
  - Halcyon Freight
---

# Case Study 1: Halcyon Freight

> [!NOTE]
> **Exam simulation.** Original scenario written for practice. It is not a real exam question. Time limit: **25 minutes** for the case and all 11 questions. Answer on paper, then open [[Case Study 1 - Answer Key]].
> No wiki links appear until the answer key, because the real exam gives no hints. Method: [[Case Studies]].

**Tabs:** [[#Overview]] · [[#Existing Environment]] · [[#Problem Statements]] · [[#Requirements]] · [[#Questions]]

---

## Overview

Halcyon Freight is a logistics company that provides road freight, warehousing and last-mile delivery services in Northern Europe.

Halcyon has a main office in Rotterdam and branch offices in Hamburg, Antwerp and Gdansk. The company also operates 19 warehouses across the Netherlands, Germany, Belgium and Poland.

Halcyon has 6,200 employees, organized as shown in the following table.

| Group | Number of users | Description |
| --- | --- | --- |
| Office staff | 1,400 | Finance, sales, customer service, planning and management |
| Frontline staff | 4,500 | Warehouse operatives and drivers |
| IT operations | 275 | Infrastructure, service desk and application support |
| Security team | 25 | Security architecture, SOC analysts and governance |

Halcyon recently acquired a company named Brightwater Couriers. Brightwater is based in Manchester and has 600 users.

---

## Existing Environment

### Active Directory

The network contains an on-premises Active Directory Domain Services (AD DS) forest named halcyon.local. The forest contains a single domain and 14 domain controllers that run Windows Server 2022. Four of the domain controllers are in the Rotterdam office. The other domain controllers are in the branch offices and the two largest warehouses.

The forest contains 38 user accounts that are members of the Domain Admins group. Members of the Domain Admins group use the same accounts to sign in to their workstations, read email and administer the domain.

The forest contains 112 service accounts. Many of the service accounts have service principal names (SPNs) configured and passwords that have not been changed for more than five years.

An Active Directory Federation Services (AD FS) farm that contains two servers provides federation for two legacy partner portals.

Brightwater has a separate AD DS forest named brightwater.local that is not trusted by halcyon.local.

### Microsoft Entra ID

Halcyon has a Microsoft Entra tenant named halcyonfreight.com. Microsoft Entra Connect Sync synchronizes all the users in halcyon.local to the tenant by using password hash synchronization.

The tenant contains 11 user accounts that are assigned the Global Administrator role permanently. All the accounts are synchronized from halcyon.local. The Global Administrators are members of the IT operations team.

The tenant has no emergency access accounts.

Brightwater has a separate Microsoft Entra tenant named brightwatercouriers.co.uk.

### Microsoft 365 licensing

Halcyon has the licences shown in the following table.

| Users | Licence |
| --- | --- |
| Office staff and IT operations | Microsoft 365 E3 |
| Frontline staff | Microsoft 365 F3 |
| Security team | Microsoft 365 E5 |

Brightwater users have Microsoft 365 Business Premium licences in the brightwatercouriers.co.uk tenant.

### Devices

Halcyon has the following devices:

- 1,650 Windows 11 laptops that are joined to Microsoft Entra ID and enrolled in Microsoft Intune
- 4,500 shared Android handheld scanners that are enrolled in Intune as Android Enterprise dedicated devices
- 240 on-premises servers that run Windows Server 2019 or Windows Server 2022
- 180 Azure virtual machines that run Windows Server 2022

Brightwater devices are enrolled in the Intune instance of the brightwatercouriers.co.uk tenant.

### Azure environment

Halcyon has three Azure subscriptions named Sub-Prod, Sub-Dev and Sub-Shared. All the subscriptions are in the West Europe region and are associated with the halcyonfreight.com tenant.

Sub-Prod hosts the Transport Management System (TMS). The TMS consists of a web front end that runs on Azure virtual machines and a database that runs on SQL Server on Azure virtual machines. The TMS web front end is published to the internet and uses Microsoft Entra ID for authentication.

All the Azure virtual machines in Sub-Prod are backed up to a Recovery Services vault named RSV-Prod1 in Sub-Prod. RSV-Prod1 is configured to use locally redundant storage (LRS). The on-premises servers are backed up by using Microsoft Azure Backup Server (MABS) to RSV-Prod1.

The members of a group named Backup-Admins are assigned the Owner role for Sub-Prod. Soft delete is enabled on RSV-Prod1 by using the default settings.

### Network environment

The Rotterdam office connects to West Europe by using Azure ExpressRoute. The branch offices and warehouses connect to the Rotterdam office by using site-to-site VPNs. Remote users connect by using a third-party VPN solution.

All internet traffic from the offices passes through third-party next-generation firewalls. The firewalls can forward logs in the Common Event Format (CEF) over Syslog.

### Security operations

The SOC has six analysts. The SOC uses an on-premises third-party SIEM named LogVault. The LogVault support contract expires in nine months.

LogVault collects logs from the firewalls and the Security event logs of the domain controllers.

The Microsoft Defender portal is used only to investigate alerts for devices and mailboxes of the security team.

---

## Problem Statements

Halcyon identifies the following issues:

- Six months ago, a ransomware attack against a business partner began with a compromised VPN account. Before encrypting servers, the attackers used a compromised administrator account to delete the partner's backups. The Halcyon board has asked for assurance that the same attack would fail against Halcyon.
- A penetration test found that service accounts can be targeted by Kerberoasting and that Domain Admin credentials are cached on standard user workstations.
- The penetration test also found that any member of Backup-Admins can shorten the backup retention and stop protection with deletion of the backup data in RSV-Prod1.
- SOC analysts report that they spend most of their time closing duplicate alerts that describe the same attack.
- In a recent West Europe incident, Halcyon could not have restored TMS from backup if the region had remained unavailable.

---

## Requirements

### Planned changes

Halcyon plans to implement the following changes:

- Replace LogVault with Microsoft Sentinel before the LogVault support contract expires.
- Integrate Brightwater into the halcyonfreight.com tenant within 12 months. Until the integration is complete, the Brightwater dispatch team must be able to access the TMS web front end.
- Deploy a Microsoft solution to detect identity-based attacks against the on-premises AD DS environment.

### Business requirements

Halcyon identifies the following business requirements:

- Minimize licensing costs. Purchase additional licences only if a requirement cannot be met by using the existing licences.
- Minimize administrative effort.
- During recovery from a ransomware incident, the identity infrastructure must be restored first, followed by TMS. Other systems are restored after TMS.

### Identity requirements

Halcyon identifies the following identity requirements:

- The Global Administrator role must be activated only when needed, must require approval from a member of the security team, and must be time-limited.
- Administrative accounts in Microsoft Entra ID must be separate from the accounts used for daily work and must not depend on halcyon.local.
- No more than two accounts may be assigned the Global Administrator role permanently. These accounts must remain usable if halcyon.local, the AD FS farm or Microsoft Entra Connect Sync becomes unavailable, or if a Conditional Access policy is misconfigured. Any use of the accounts must be detected.
- Sign-ins by office staff that are evaluated as high risk must be blocked.
- Domain Admin credentials must never be exposed on standard user workstations.

### Brightwater requirements

Halcyon identifies the following requirements for Brightwater users who access TMS:

- Brightwater users must authenticate by using their brightwatercouriers.co.uk credentials.
- Brightwater users must not be prompted for MFA again if they already completed MFA in their home tenant.
- Access to TMS must be allowed only from devices that are marked as compliant. Halcyon must not enroll Brightwater devices.

### Backup and recovery requirements

Halcyon identifies the following backup and recovery requirements:

- Recovery points for TMS must not be deletable by any user, including Owners, for 30 days after they are created.
- Stopping protection with data deletion or reducing backup retention for RSV-Prod1 must require approval from the security team.
- No single compromised account in Sub-Prod must be able to bypass the security team approval.
- TMS must be recoverable from backup if the West Europe region becomes unavailable.

### Security operations requirements

Halcyon identifies the following security operations requirements:

- Alerts from endpoints, identities and email that relate to the same attack must be grouped automatically into a single incident.
- The firewall logs and the domain controller Security event logs must be collected by Microsoft Sentinel.
- Solutions must use supported agents that will remain supported after the migration.

---

## Questions

### Question 1

You need to recommend a solution to meet the backup and recovery requirements for the deletion of recovery points and for the approval of changes to RSV-Prod1.

What should you include in the recommendation? To answer, select the appropriate options in the answer area.

**Answer area**

| Requirement | Options |
| --- | --- |
| Recovery points cannot be deleted by any user for 30 days | A resource lock (CanNotDelete) on RSV-Prod1 · An Azure Policy deny assignment · An immutable vault in the locked state · Enhanced soft delete with a 30-day retention |
| Stopping protection or reducing retention requires security team approval | Multi-user authorization (MUA) by using a Resource Guard · Microsoft Entra Privileged Identity Management (PIM) for the Owner role · An Azure Policy audit assignment · A Microsoft Sentinel analytics rule |

---

### Question 2

You plan to deploy a Resource Guard to protect RSV-Prod1.

You need to recommend where to deploy the Resource Guard and which permissions to grant to the members of Backup-Admins. The solution must meet the backup and recovery requirements and follow the principle of least privilege.

What should you recommend?

- A. Deploy the Resource Guard to Sub-Prod. Assign Backup-Admins the Contributor role for the Resource Guard.
- B. Deploy the Resource Guard to a subscription that is owned by the security team. Make Backup-Admins eligible for the Backup MUA Operator role for the Resource Guard by using PIM.
- C. Deploy the Resource Guard to a subscription that is owned by the security team. Assign Backup-Admins the Backup Operator role for the Resource Guard permanently.
- D. Deploy the Resource Guard to Sub-Shared. Assign Backup-Admins the Owner role for the Resource Guard.

---

### Question 3

You need to recommend a solution to ensure that TMS can be recovered if the West Europe region becomes unavailable. The solution must minimize administrative effort.

What should you recommend?

- A. Change the redundancy of RSV-Prod1 to zone-redundant storage (ZRS).
- B. Create a new Recovery Services vault that uses geo-redundant storage (GRS) and has Cross Region Restore enabled, and then configure TMS backups to use the new vault.
- C. Change the redundancy of RSV-Prod1 to GRS and enable Cross Region Restore.
- D. Deploy Azure Site Recovery to replicate the TMS virtual machines to North Europe.

---

### Question 4

You need to recommend a solution to prevent Domain Admin credentials from being exposed on standard user workstations.

What should you include in the recommendation?

- A. Use PIM for Groups to make the Domain Admins group eligible.
- B. Deploy Windows Local Administrator Password Solution (Windows LAPS) to all the workstations.
- C. Create separate Domain Admin accounts, add them to the Protected Users group, and use an authentication policy silo to restrict sign-in to Tier 0 assets and privileged access workstations.
- D. Deploy Microsoft Defender for Identity and configure lateral movement path reports.

---

### Question 5

You are designing the solution to detect identity-based attacks against halcyon.local.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Item | Options |
| --- | --- |
| Product | Microsoft Defender for Identity · Microsoft Defender for Servers Plan 2 · Microsoft Sentinel with the Windows Security Events connector · Microsoft Entra ID Protection |
| Where to install the sensor | The four domain controllers in Rotterdam only · One domain controller in each site · All 14 domain controllers, plus the AD FS servers and the Microsoft Entra Connect server · The Microsoft Entra Connect server only |

---

### Question 6

You need to recommend a licensing solution that meets the identity requirements for the Global Administrator role. The solution must meet the business requirements.

What should you recommend?

- A. Purchase Microsoft Entra ID P2 licences for the separate administrative accounts.
- B. Purchase Microsoft 365 E5 licences for all office staff and IT operations users.
- C. Purchase Microsoft Entra ID Governance licences for the 11 Global Administrators.
- D. No additional licences are required, because the approvers already have Microsoft 365 E5 licences.

---

### Question 7

You need to recommend a configuration for the accounts that will be assigned the Global Administrator role permanently.

Which two actions should you recommend? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

- A. Create the accounts as cloud-only accounts that use the onmicrosoft.com domain.
- B. Synchronize the accounts from halcyon.local so that they can be recovered from AD DS.
- C. Configure an alert that is triggered whenever either account signs in.
- D. Make the accounts eligible for the Global Administrator role by using PIM.
- E. Exempt the accounts from MFA when they sign in from a named location for the Rotterdam office.

---

### Question 8

You need to recommend how to collect the firewall logs and the domain controller Security event logs in Microsoft Sentinel. The solution must meet the security operations requirements.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Data source | Options |
| --- | --- |
| Firewall logs | The Log Analytics agent on a Windows server · The Common Event Format (CEF) via AMA connector by using a Linux log forwarder · An Azure Logic Apps workflow · Microsoft Defender for Endpoint |
| Domain controller Security event logs | The Windows Security Events via AMA connector, after onboarding the domain controllers to Azure Arc · The Log Analytics agent installed directly on the domain controllers · The Azure Activity connector · The Microsoft Entra ID connector |

---

### Question 9

You need to recommend a solution to reduce the time that SOC analysts spend on duplicate alerts. The solution must meet the security operations requirements and minimize administrative effort.

What should you recommend?

- A. Create Microsoft Sentinel automation rules that close all informational alerts.
- B. Connect Microsoft Defender XDR to Microsoft Sentinel and manage incidents in the Microsoft Defender portal.
- C. Create a Logic Apps workflow that compares alert titles and closes duplicates.
- D. Create a Microsoft Sentinel scheduled analytics rule for each Defender product.

---

### Question 10

You need to recommend a solution that allows the Brightwater dispatch team to access TMS. The solution must meet the Brightwater requirements.

What should you include in the recommendation?

- A. Configure tenant restrictions v2 in halcyonfreight.com.
- B. Invite the Brightwater users as B2B guests and configure the inbound cross-tenant access settings for brightwatercouriers.co.uk to trust MFA and compliant device claims.
- C. Configure the outbound cross-tenant access settings in halcyonfreight.com to allow brightwatercouriers.co.uk.
- D. Deploy Microsoft Entra Connect Sync in brightwater.local to synchronize the Brightwater users to halcyonfreight.com.

---

### Question 11

For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

| Statement | Yes | No |
| --- | --- | --- |
| A Conditional Access policy that requires a compliant device can be applied to the frontline staff without purchasing additional licences. | ○ | ○ |
| Microsoft Entra sign-in logs for all 6,200 users can be ingested into Microsoft Sentinel without ingestion charges by using the Microsoft 365 E5 data benefit. | ○ | ○ |
| Endpoint detection and response (EDR) is available for the laptops of the office staff by using the existing licences. | ○ | ○ |

---

**Answers:** [[Case Study 1 - Answer Key]]
