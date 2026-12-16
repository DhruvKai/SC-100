---
tags:
  - sc100
  - case-study
type: case-study
domain:
  - best-practices
  - infrastructure
  - applications-data
aliases:
  - CS2
  - Meridian Health Partners
---

# Case Study 2: Meridian Health Partners

> [!NOTE]
> **Exam simulation.** Original scenario written for practice. It is not a real exam question. Time limit: **25 minutes** for the case and all 13 questions. Answer on paper, then open [[Case Study 2 - Answer Key]].
> No wiki links appear until the answer key, because the real exam gives no hints. Method: [[Case Studies]].

**Tabs:** [[#Overview]] · [[#Existing Environment]] · [[#Problem Statements]] · [[#Requirements]] · [[#Questions]]

---

## Overview

Meridian Health Partners is a healthcare provider that operates nine hospitals and 22 outpatient clinics in the United States and Canada.

Meridian has 18,000 employees, including 6,500 clinicians, 3,000 billing and administrative staff who work remotely full-time, and 400 IT staff.

Meridian is subject to the Health Insurance Portability and Accountability Act (HIPAA) in the United States and to provincial health privacy laws in Canada. Patient data must be stored only in the United States or Canada.

---

## Existing Environment

### Identity

Meridian has a Microsoft Entra tenant named meridianhealth.org. Users are synchronized from an on-premises Active Directory Domain Services (AD DS) domain by using Microsoft Entra Connect Sync.

All users have Microsoft 365 E5 licences.

### Datacenters and network

Meridian has two on-premises datacenters named DC-East and DC-West. Each datacenter connects to Azure by using a site-to-site VPN.

The datacenters host the following applications:

- **EHR Portal**: a web-based electronic health record application that uses HTTPS
- **PACS Viewer**: a medical imaging application. Clinicians use a desktop client that connects to the PACS servers by using a proprietary TCP protocol on port 11112.
- **Scheduling**: a web application that uses HTTPS and Kerberos authentication

Remote users connect to the datacenters by using a legacy VPN appliance. After connecting, remote users can reach every server in both datacenters.

### Azure environment

Meridian has 41 Azure subscriptions. Most of the subscriptions were created by application teams over the past four years.

All the subscriptions are directly under the tenant root management group. No other management groups exist.

Each application team created its own virtual network. Several virtual networks are peered with each other directly. Some virtual machines have public IP addresses, and Remote Desktop Protocol (RDP) is allowed from the internet to three jump servers.

There is no central inspection of outbound traffic from Azure.

Microsoft Defender for Cloud is enabled on all the subscriptions with only foundational cloud security posture management (CSPM).

### Patient Portal

Meridian hosts a public-facing application named Patient Portal in a subscription named Sub-Portal. Patients across the United States and Canada use Patient Portal to view test results and book appointments.

Patient Portal has the following components:

- An Azure App Service web app
- An Azure SQL Database logical server that has public network access enabled and a firewall rule that allows all Azure services
- The web app connects to the database by using SQL authentication. The password is stored in the app settings of the web app.

### Data

Clinicians share patient documents by using Microsoft SharePoint Online and Microsoft Teams. Exported reports that contain protected health information (PHI) are stored in Azure Blob Storage.

---

## Problem Statements

Meridian identifies the following issues:

- The legacy VPN appliance reached end of support. Last quarter, attackers exploited a vulnerability in the appliance and accessed a billing server in DC-East.
- An external audit found that clinicians sent emails that contain PHI to personal email addresses.
- The cloud governance committee reports that each subscription is configured differently, that security controls are applied inconsistently, and that new subscriptions take up to six weeks to be made ready.
- The Patient Portal team wants an independent review of the security of the Patient Portal design before a major release.

---

## Requirements

### Planned changes

Meridian plans to implement the following changes:

- Adopt the Microsoft Cloud Adoption Framework for Azure (CAF).
- Migrate 300 virtual machines from DC-East to Azure over the next 18 months, and then close DC-East.
- Replace the legacy VPN appliance.

### Governance requirements

Meridian identifies the following governance requirements:

- New subscriptions must be provisioned with network connectivity, role assignments and policy assignments already configured.
- Shared platform services, such as connectivity and identity, must be separated from application workloads.
- Workloads that require connectivity to the on-premises datacenters must be separated from internet-facing workloads.
- Resources must be deployed only to Azure regions in the United States and Canada. The restriction must apply to all existing and future subscriptions and must minimize administrative effort.

### Network requirements

Meridian identifies the following network requirements:

- All outbound internet traffic from Azure virtual networks must be inspected centrally. Inspection must include TLS inspection and intrusion detection and prevention (IDPS).
- Traffic between application virtual networks must pass through the central inspection point.
- Administrators must connect to Azure virtual machines by using RDP or SSH without the virtual machines having public IP addresses.

### Remote access requirements

Meridian identifies the following remote access requirements:

- Remote users must access EHR Portal, PACS Viewer and Scheduling without a network-level VPN.
- Each application must have its own Conditional Access policy.
- Remote users must be able to reach only the applications that they are authorized to use.

### Patient Portal requirements

Meridian identifies the following requirements for Patient Portal:

- The SQL database must not be reachable from the internet.
- The database connection must not use passwords, connection secrets or certificates that Meridian has to store or rotate.
- The web app must be protected from common web exploits, such as SQL injection and cross-site scripting, at a global entry point that serves patients in the United States and Canada.

### Compliance requirements

Meridian identifies the following compliance requirements:

- Meridian must continuously assess its Azure resources against HIPAA controls.
- Meridian must continuously assess its Microsoft 365 environment against HIPAA controls.
- Emails that contain PHI must be blocked when they are sent to recipients outside Meridian. Clinicians must be able to override the block by providing a business justification.

---

## Questions

### Question 1

You are planning the adoption of CAF.

You need to map each activity to the CAF methodology that it belongs to.

Which methodology should you use for each activity? To answer, drag the appropriate methodologies to the correct activities. Each methodology may be used once, more than once, or not at all.

**Methodologies:** Strategy · Plan · Ready · Adopt · Govern · Secure · Manage

| Activity | Methodology |
| --- | --- |
| Deploy the management group hierarchy and the platform landing zone | ________ |
| Define the policies that restrict deployments to approved regions | ________ |
| Migrate the 300 virtual machines from DC-East | ________ |
| Document the business justification and expected outcomes for closing DC-East | ________ |

---

### Question 2

You need to recommend a solution that meets the governance requirements for provisioning new subscriptions.

What should you recommend?

- A. Create Azure Blueprints definitions and assign them to each new subscription.
- B. Deploy Azure landing zones by using a management group hierarchy, policy-driven governance and subscription vending.
- C. Apply a CanNotDelete resource lock to each new subscription.
- D. Enable Defender CSPM on each new subscription.

---

### Question 3

You are designing the management group hierarchy based on the Azure landing zone conceptual architecture.

Where should you place each item? To answer, select the appropriate options in the answer area.

**Answer area**

| Item | Options |
| --- | --- |
| A new application that reads data from the EHR Portal databases in DC-West | Corp · Online · Connectivity · Sandbox |
| Patient Portal | Corp · Online · Connectivity · Sandbox |
| The hub virtual network, the central inspection point and the VPN gateways | Corp · Online · Connectivity · Identity |

---

### Question 4

You need to meet the governance requirement for Azure regions.

Where should you assign the Allowed locations policy?

- A. To the tenant root management group
- B. To an intermediate root management group for Meridian, created under the tenant root management group
- C. To each of the 41 subscriptions
- D. To the resource group of each workload

---

### Question 5

You need to recommend a solution that meets the network requirements.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Requirement | Options |
| --- | --- |
| Central outbound inspection, including TLS inspection and IDPS | Azure Firewall Standard in a hub virtual network · Azure Firewall Premium in a hub virtual network · Network security groups (NSGs) on every subnet · Azure Web Application Firewall (WAF) on Azure Application Gateway |
| Administrative RDP and SSH to virtual machines that have no public IP addresses | Azure Bastion in the hub virtual network · Just-in-time (JIT) VM access on the existing public IP addresses · A point-to-site VPN gateway · An NSG rule that allows TCP 3389 from the administrators' home IP addresses |

---

### Question 6

You need to recommend a solution for the Patient Portal database connection. The solution must meet the Patient Portal requirements.

Which two actions should you recommend? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

- A. Configure a virtual network service endpoint for Microsoft.Sql and keep public network access enabled.
- B. Create a private endpoint for the logical server, disable public network access, and enable virtual network integration for the web app.
- C. Store the SQL authentication password in Azure Key Vault and reference it from the app settings.
- D. Assign a managed identity to the web app and use Microsoft Entra authentication to the database.
- E. Keep the firewall rule that allows all Azure services, and add an IP rule for the outbound addresses of the web app.

---

### Question 7

You need to recommend a solution that meets the remote access requirements.

What should you recommend?

- A. Microsoft Entra Application Proxy
- B. Microsoft Entra Private Access, with an enterprise application for each private application
- C. Microsoft Entra Internet Access
- D. A point-to-site VPN by using Azure VPN Gateway and Conditional Access

---

### Question 8

You are evaluating the licensing for the remote access solution.

Which statement is true?

- A. No additional licences are required, because Microsoft 365 E5 includes all Global Secure Access capabilities.
- B. Microsoft Entra ID P2 licences must be purchased for the remote users.
- C. Microsoft Entra Private Access licences (or Microsoft Entra Suite licences) must be purchased for the remote users.
- D. Microsoft Entra ID Governance licences must be purchased for the remote users.

---

### Question 9

You need to recommend solutions to meet the compliance requirements for continuous HIPAA assessment.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Scope | Options |
| --- | --- |
| Azure resources | The regulatory compliance dashboard in Microsoft Defender for Cloud, with the HIPAA standard added · Microsoft Purview Compliance Manager · The Service Trust Portal · Microsoft Secure Score |
| Microsoft 365 | The regulatory compliance dashboard in Microsoft Defender for Cloud · Microsoft Purview Compliance Manager, with a HIPAA assessment · The Service Trust Portal · Azure Policy guest configuration |

---

### Question 10

You plan to add the HIPAA standard to the regulatory compliance dashboard in Microsoft Defender for Cloud.

What should you do first?

- A. Create a custom Azure Policy initiative that contains the HIPAA controls.
- B. Enable a paid Defender for Cloud plan, such as Defender CSPM, on the subscriptions.
- C. Assign the Microsoft cloud security benchmark to each subscription.
- D. Download the HIPAA audit reports from the Service Trust Portal.

---

### Question 11

You need to recommend a solution to meet the compliance requirement for emails that contain PHI.

What should you recommend?

- A. An Exchange Online mail flow rule that rejects messages that contain the word "patient"
- B. A Microsoft Purview data loss prevention (DLP) policy for Exchange Online that blocks external sharing and allows override with business justification
- C. A Microsoft Purview Insider Risk Management policy for data leaks
- D. A sensitivity label that applies encryption to all email

---

### Question 12

The Patient Portal team needs an independent review of the security of the Patient Portal design before the release.

What should you use?

- A. The Secure methodology of CAF
- B. A Cloud Adoption Security Review
- C. The Security pillar of the Azure Well-Architected Framework and its assessment
- D. The Microsoft cloud security benchmark in Defender for Cloud

---

### Question 13

You need to recommend a solution to protect Patient Portal from common web exploits. The solution must meet the Patient Portal requirements.

What should you recommend?

- A. Azure Web Application Firewall (WAF) on Azure Application Gateway in the Patient Portal virtual network
- B. Azure Front Door Premium with a WAF policy that uses the default rule set
- C. Azure Firewall Premium with IDPS in the hub virtual network
- D. Azure DDoS Network Protection on the Patient Portal virtual network

---

**Answers:** [[Case Study 2 - Answer Key]]
