---
tags:
  - sc100
  - case-study
type: case-study
domain:
  - best-practices
  - applications-data
  - infrastructure
  - ops-identity-compliance
aliases:
  - CS3
  - Varenne Capital
---

# Case Study 3: Varenne Capital

> [!NOTE]
> **Exam simulation.** Original scenario written for practice. It is not a real exam question. Time limit: **25 minutes** for the case and all 12 questions. Answer on paper, then open [[Case Study 3 - Answer Key]].
> No wiki links appear until the answer key, because the real exam gives no hints. Method: [[Case Studies]].

**Tabs:** [[#Overview]] · [[#Existing Environment]] · [[#Problem Statements]] · [[#Requirements]] · [[#Questions]]

---

## Overview

Varenne Capital is an investment management firm that manages portfolios for pension funds, insurers and private clients.

Varenne has offices in Paris, London, New York and Singapore, and 2,400 employees. The employees include 310 portfolio managers and analysts, 180 developers and 90 IT and security staff.

Varenne is regulated in the European Union, the United Kingdom, the United States and Singapore. The Chief Information Security Officer (CISO) has committed to the board to adopt a Zero Trust strategy.

---

## Existing Environment

### Identity and licensing

Varenne has a Microsoft Entra tenant named varennecapital.com. All users are cloud-only.

All users have Microsoft 365 E5 licences. Varenne has no other Microsoft licences.

All Windows and macOS devices are enrolled in Microsoft Intune and onboarded to Microsoft Defender for Endpoint.

### Cloud environment

Varenne uses the following cloud platforms:

- **Azure**: hosts the Client Portal and the Client Data API. Microsoft Defender for Cloud is enabled with foundational CSPM only.
- **Amazon Web Services (AWS)**: hosts a trading analytics platform on Amazon Elastic Kubernetes Service (Amazon EKS). Market data is stored in Amazon S3.
- **Google Cloud**: hosts quantitative research models on Compute Engine virtual machines that run Linux. Results are stored in BigQuery.

Each platform is managed by a different team that uses the native console of the platform. No single team has a view of the security posture across all three platforms.

Varenne uses Microsoft Sentinel as its SIEM.

### Applications

The Client Portal runs on Azure Kubernetes Service (AKS).

The Client Data API is published by using Azure API Management. Fourteen partner banks call the API to retrieve client holdings. Each partner bank has an app registration in varennecapital.com and obtains tokens by using the OAuth 2.0 client credentials flow.

### Development environment

New applications are developed in GitHub Enterprise Cloud. Older .NET applications are maintained in Azure DevOps Repos. Both platforms use pipelines that deploy to Azure.

The pipelines authenticate to Azure by using a service principal. The client secret of the service principal is stored as a pipeline variable and has not been rotated for two years.

A recent internal audit found 46 secrets in the commit history of GitHub repositories.

### AI environment

Varenne built an internal research assistant named Atlas. Atlas uses Azure OpenAI in Microsoft Foundry and retrieves content from research reports that are indexed by Azure AI Search. Some of the research reports are received from third-party brokers.

Varenne has deployed Microsoft 365 Copilot to 200 users as a pilot.

---

## Problem Statements

Varenne identifies the following issues:

- During the Microsoft 365 Copilot pilot, a junior analyst received a summary of a confidential acquisition document from a SharePoint site that the analyst had never visited. The site is shared with "Everyone except external users".
- A broker report that was indexed by Atlas contained hidden text that instructed Atlas to ignore its instructions and reveal its system prompt.
- Two portfolio managers who resigned last year downloaded large numbers of research files during their notice period.
- Proxy logs show that employees upload documents to consumer generative AI websites that are not approved by Varenne.
- Employees have signed in to Microsoft 365 tenants of other organizations from Varenne devices by using accounts that those organizations issued, and uploaded files to those tenants.

---

## Requirements

### Strategy requirements

- The CISO requires a prioritized Zero Trust deployment plan that groups initiatives into business outcomes and assigns accountable owners.

### Multicloud requirements

- The security team must have a single view of security posture across Azure, AWS and Google Cloud, including attack path analysis.
- The solution must minimize the number of agents that must be deployed.
- Runtime threats against the Amazon EKS clusters must be detected.
- Threats against the Google Cloud virtual machines must be detected.

### DevSecOps requirements

- Secrets must be blocked before they are added to GitHub repositories.
- Security findings for code and infrastructure as code (IaC) from GitHub and Azure DevOps must be visible to the security team in a single Microsoft security solution.
- Pipelines must authenticate to Azure without any stored secret.

### API requirements

- Only partner banks that present a valid access token issued by varennecapital.com must be able to call the Client Data API.
- The security team must be alerted when the Client Data API is used in a way that suggests data exfiltration, or when it returns sensitive data unexpectedly.

### AI requirements

- Atlas must detect and block instructions that are hidden in retrieved documents.
- Microsoft 365 Copilot users must not receive content from files that they should not be able to access. The security team must be able to identify oversharing risks before Copilot is rolled out to all users.

### Data and SaaS requirements

- Varenne must detect when employees who have resigned download or exfiltrate unusual amounts of data. The detection must use resignation dates from the HR system.
- Unapproved generative AI websites must be discovered and blocked on managed devices.
- Employees must be prevented from signing in to other organizations' Microsoft 365 tenants from Varenne devices. Collaboration with partner banks in Microsoft Teams by using varennecapital.com accounts must continue to work.

### Business requirements

- Use existing licences wherever possible.
- Minimize administrative effort.

---

## Questions

### Question 1

You need to recommend a solution that meets the multicloud requirement for a single view of security posture.

What should you recommend?

- A. Enable foundational CSPM in Defender for Cloud and connect the AWS and Google Cloud environments.
- B. Enable the Defender CSPM plan in Defender for Cloud and connect the AWS and Google Cloud environments.
- C. Install the Azure Arc agent on all AWS and Google Cloud resources and assign Azure Policy initiatives.
- D. Ingest AWS CloudTrail and Google Cloud audit logs into Microsoft Sentinel.

---

### Question 2

You need to recommend solutions to detect threats against the Amazon EKS clusters and the Google Cloud virtual machines.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Resource | Options |
| --- | --- |
| Amazon EKS clusters | Microsoft Defender for Containers enabled on the AWS connector · Microsoft Defender for Servers · Microsoft Defender for Cloud Apps · Defender CSPM only |
| Google Cloud virtual machines | Microsoft Defender for Servers enabled on the Google Cloud connector · Microsoft Defender for Endpoint installed manually on each virtual machine, without Defender for Cloud · Microsoft Defender for Containers · Microsoft Sentinel with the Google Cloud connector only |

---

### Question 3

You need to recommend a solution that meets the DevSecOps requirements for secrets and security findings.

Which two actions should you recommend? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

- A. Enable push protection in GitHub Advanced Security (Secret Protection) for the GitHub organization.
- B. Connect the GitHub and Azure DevOps environments to Defender for Cloud by using DevOps security connectors.
- C. Store all secrets in Azure Key Vault and reference them from the pipelines.
- D. Create a Microsoft Sentinel analytics rule that detects secrets in GitHub audit logs.
- E. Run a secret scanner as a scheduled weekly pipeline.

---

### Question 4

You need to recommend a solution that meets the DevSecOps requirement for pipeline authentication.

What should you recommend?

- A. Replace the client secret with a certificate that is stored in Azure Key Vault.
- B. Configure workload identity federation for the GitHub Actions workflows and the Azure DevOps service connections.
- C. Assign a system-assigned managed identity to each pipeline.
- D. Rotate the client secret every 30 days by using an Azure Automation runbook.

---

### Question 5

You need to recommend a solution that meets the API requirements.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Requirement | Options |
| --- | --- |
| Allow only callers with a valid token issued by varennecapital.com | A validate-jwt (or validate-azure-ad-token) policy in API Management · A rate-limit-by-key policy in API Management · An IP filter policy that lists the partner banks' addresses · Azure Web Application Firewall (WAF) on Azure Front Door |
| Alert on suspected exfiltration and unexpected sensitive data in responses | Microsoft Defender for APIs · Microsoft Defender for Cloud Apps · Azure Monitor metric alerts on API Management · Microsoft Purview DLP |

---

### Question 6

You need to recommend a solution that meets the AI requirement for Atlas.

What should you recommend?

- A. Azure Web Application Firewall (WAF) in front of the Atlas endpoint
- B. Prompt Shields in Azure AI Content Safety, including detection of document attacks
- C. A Microsoft Purview DLP policy for Atlas responses
- D. Microsoft Entra Conditional Access for the Atlas app registration

---

### Question 7

You need to recommend a solution that meets the AI requirement for Microsoft 365 Copilot.

What should you recommend?

- A. Disable Microsoft 365 Copilot until all SharePoint sites are migrated.
- B. Use Data Security Posture Management (DSPM) for AI in Microsoft Purview to run oversharing assessments, and apply sensitivity labels with encryption to confidential content.
- C. Create a Conditional Access policy that requires a compliant device for Microsoft 365 Copilot.
- D. Create a Defender for Cloud Apps session policy that blocks downloads from SharePoint.

---

### Question 8

You need to recommend a solution that meets the data requirement for employees who have resigned.

What should you recommend?

- A. Microsoft Purview Communication Compliance
- B. Microsoft Purview Insider Risk Management, by using the data theft by departing users policy template and an HR data connector
- C. Microsoft Sentinel user and entity behavior analytics (UEBA)
- D. A Microsoft Purview DLP policy that blocks downloads from SharePoint

---

### Question 9

For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

| Statement | Yes | No |
| --- | --- | --- |
| Varenne must purchase Microsoft 365 E5 Compliance licences to use Insider Risk Management. | ○ | ○ |
| The Defender CSPM plan for the AWS and Google Cloud environments is included in the Microsoft 365 E5 licences. | ○ | ○ |
| The security team can use Microsoft Security Copilot without provisioning Security Compute Units, up to the monthly allowance that comes with Microsoft 365 E5. | ○ | ○ |

---

### Question 10

You need to recommend a framework to meet the strategy requirement.

What should you recommend?

- A. The Microsoft cloud security benchmark
- B. The Microsoft Cybersecurity Reference Architectures (MCRA)
- C. The Zero Trust Rapid Modernization Plan (RaMP)
- D. The Strategy methodology of CAF

---

### Question 11

You need to recommend a solution to discover and block unapproved generative AI websites on managed devices. The solution must meet the business requirements.

What should you recommend?

- A. Microsoft Entra Internet Access with web content filtering
- B. Microsoft Defender for Cloud Apps cloud discovery, with the apps marked as unsanctioned and enforcement through Microsoft Defender for Endpoint
- C. A Conditional Access policy that blocks the generative AI websites
- D. Azure Firewall Premium with web categories

---

### Question 12

You need to recommend a solution to prevent employees from signing in to other organizations' Microsoft 365 tenants from Varenne devices. The solution must meet the data and SaaS requirements.

What should you recommend?

- A. Configure the outbound cross-tenant access settings to block all external tenants.
- B. Configure tenant restrictions v2.
- C. Configure the inbound cross-tenant access settings to block all external tenants.
- D. Remove all guest users from varennecapital.com.

---

**Answers:** [[Case Study 3 - Answer Key]]
