---
tags:
  - sc100
  - case-study
type: case-study
domain:
  - ops-identity-compliance
aliases:
  - CS5
  - Lindqvist Retail Group
---

# Case Study 5: Lindqvist Retail Group

> [!NOTE]
> **Exam simulation.** Original scenario written for practice. It is not a real exam question. Time limit: **25 minutes** for the case and all 11 questions. Answer on paper, then open [[Case Study 5 - Answer Key]].
> No wiki links appear until the answer key, because the real exam gives no hints. Method: [[Case Studies]].

**Tabs:** [[#Overview]] · [[#Existing Environment]] · [[#Problem Statements]] · [[#Requirements]] · [[#Questions]]

---

## Overview

Lindqvist Retail Group is a clothing and home goods retailer that has its headquarters in Gothenburg, Sweden. Lindqvist operates 640 stores in Sweden, Norway, Denmark, Finland, Germany and the Netherlands, and has 21,000 employees.

Last year, Lindqvist acquired Carrow Outfitters, a retailer that operates 180 stores in the United States and has 4,000 employees. Carrow will remain a separate legal entity for at least three years.

Lindqvist is subject to the EU General Data Protection Regulation (GDPR).

Lindqvist uses a managed security service provider (MSSP) named Northgate Cyber for 24x7 tier 1 alert triage.

---

## Existing Environment

### Tenants and licensing

Lindqvist has a Microsoft Entra tenant named lindqvist.se. Carrow has a separate Microsoft Entra tenant named carrowoutfitters.com. Carrow will keep its tenant for at least three years.

| Tenant | Users | Licences |
| --- | --- | --- |
| lindqvist.se | 6,000 office staff | Microsoft 365 E5 |
| lindqvist.se | 15,000 store staff | Microsoft 365 F3 |
| carrowoutfitters.com | 4,000 users | Microsoft 365 E3 |

### Security operations

- Lindqvist has a Microsoft Sentinel workspace named LAW-SOC-EU in the Sweden Central region. The workspace has not been onboarded to the Microsoft Defender portal.
- Lindqvist analysts triage Microsoft Defender XDR incidents in the Defender portal and Sentinel incidents in the Azure portal.
- Carrow has no SIEM.
- LAW-SOC-EU collects Microsoft Entra sign-in and audit logs, Defender XDR incidents, DNS logs, and Windows Security events from 400 Azure virtual machines. Defender for Servers Plan 2 is enabled on the subscriptions that contain the virtual machines.
- Palo Alto Networks firewalls in the datacenters and stores send traffic logs to LAW-SOC-EU in the analytics tier. The firewalls generate about 1.8 TB of logs per day.
- Lindqvist has 12 scheduled analytics rules. All the rules run every 15 minutes.
- Lindqvist has two emergency access (break-glass) accounts.
- Lindqvist is a member of a retail industry information sharing and analysis center (ISAC). The ISAC publishes threat indicators from a TAXII 2.1 server.
- Northgate analysts have guest accounts in lindqvist.se and are permanently assigned the Microsoft Sentinel Contributor role on LAW-SOC-EU.

---

## Problem Statements

Lindqvist identifies the following issues:

- Microsoft Sentinel costs are 60 percent over budget. Firewall logs make up about 70 percent of the ingested data.
- Analysts switch between two portals. The same attack often appears as one incident in Sentinel and another in Defender XDR.
- Last month, attackers used a phishing email to compromise a store manager's account. The account was disabled three hours after the first alert.
- An audit found that Northgate has standing access to LAW-SOC-EU, and that the guest accounts of Northgate analysts who left the company remained enabled for months.
- The SOC manager cannot tell which MITRE ATT&CK techniques the current detections cover.

---

## Requirements

### Architecture requirements

Lindqvist identifies the following architecture requirements:

- Security logs from Carrow must be stored in the United States. Security logs from Lindqvist must be stored in the EU.
- Carrow's users must not be migrated to lindqvist.se.
- The number of Sentinel workspaces must be minimized.

### SOC requirements

Lindqvist identifies the following SOC requirements:

- Analysts must use a single portal for SIEM and XDR incidents. Related alerts from Sentinel and Defender XDR must be correlated into a single incident.
- Any sign-in by a break-glass account must create an incident as quickly as possible.
- ISAC indicators must be imported automatically and matched against the DNS logs.
- When a High severity incident contains a user account that Defender XDR marks as compromised, the account must be disabled in Microsoft Entra ID automatically. The automation must not use stored credentials.
- Tier 1 analysts must be able to assign incidents, change their status, and run existing playbooks on incidents. Tier 1 analysts must not be able to create or modify playbooks.
- The SOC manager must see which MITRE ATT&CK techniques are covered by active analytics rules.
- The SOC manager must receive recommendations for detections and data sources to add for specific threat scenarios, and for ingested data that is not used.

### MSSP requirements

Lindqvist identifies the following requirements for Northgate:

- Northgate analysts must manage incidents and run playbooks in the Sentinel workspaces of both Lindqvist and Carrow from Northgate's own tenant.
- Northgate analysts must not have user accounts in lindqvist.se or carrowoutfitters.com.
- Northgate analysts must activate their access just in time, with approval.
- When Northgate removes an analyst from its own directory, the analyst's access must end automatically.

### Cost requirements

Lindqvist identifies the following cost requirements:

- Firewall logs must be kept for one year and must be available for investigations and for threat hunting. Hunting runs a few times each month. No analytics rules use the firewall logs.
- Sentinel costs must be minimized.

---

## Questions

### Question 1

You need to recommend a Sentinel workspace design that meets the architecture requirements.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Item | Options |
| --- | --- |
| Number of Sentinel workspaces | One · Two · One per country · One per store region |
| Location of the workspace for Carrow's logs | In carrowoutfitters.com, in a United States region · In lindqvist.se, in a United States region · In lindqvist.se, in Sweden Central · In carrowoutfitters.com, in Sweden Central |

---

### Question 2

You need to recommend a solution that meets the MSSP requirements.

What should you recommend?

- A. Invite the Northgate analysts as B2B guests in both tenants, and make them eligible for the Microsoft Sentinel Responder role by using PIM.
- B. Onboard the subscriptions that contain both workspaces to Azure Lighthouse, with eligible authorizations for a Northgate security group.
- C. Use granular delegated admin privileges (GDAP) through the Cloud Solution Provider (CSP) program.
- D. Configure cross-tenant synchronization from Northgate's tenant to both tenants.

---

### Question 3

You need to meet the SOC requirement for a single portal and correlated incidents.

What should you do?

- A. Enable the Microsoft Security analytics rule in Sentinel to create incidents from Defender XDR alerts.
- B. Onboard LAW-SOC-EU to the Microsoft Defender portal.
- C. Enable the Fusion rule in Sentinel.
- D. Create a Sentinel workbook that shows Defender XDR and Sentinel incidents side by side.

---

### Question 4

You onboard LAW-SOC-EU to the Microsoft Defender portal.

For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

| Statement | Yes | No |
| --- | --- | --- |
| The Fusion (advanced multistage attack detection) rule continues to correlate alerts in LAW-SOC-EU. | ○ | ○ |
| Alerts from Sentinel analytics rules can be correlated with Defender XDR alerts into the same incident. | ○ | ○ |
| Analysts can run a playbook manually on a single alert in the Defender portal. | ○ | ○ |

---

### Question 5

You need to recommend analytics rules that meet the SOC requirements for break-glass accounts and ISAC indicators.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Requirement | Options |
| --- | --- |
| Sign-ins by break-glass accounts | A scheduled rule that runs every 15 minutes · A near-real-time (NRT) rule · An anomaly rule · The Fusion rule |
| ISAC indicators matched against the DNS logs | Microsoft Threat Intelligence matching analytics · Scheduled rules created from the TI map templates · An ML behavior analytics rule · An NRT rule that queries the Microsoft Defender Threat Intelligence portal |

---

### Question 6

You need to import the ISAC indicators into Sentinel.

What should you use?

- A. The Threat Intelligence – TAXII data connector
- B. The Threat Intelligence Upload API
- C. The Microsoft Defender Threat Intelligence data connector
- D. The Common Event Format (CEF) via AMA data connector

---

### Question 7

You need to recommend a solution for the firewall logs. The solution must meet the cost requirements.

What should you recommend?

- A. Keep the firewall logs in the analytics tier, and move LAW-SOC-EU to a commitment tier.
- B. Keep the firewall logs in the analytics tier with 90 days of interactive retention, and set long-term retention to one year.
- C. Send the firewall logs to the data lake tier only, with one year of retention.
- D. Use an ingestion-time transformation to drop the firewall logs, and keep them on the firewalls.

---

### Question 8

You need to recommend a solution for automatically disabling compromised accounts. The solution must meet the SOC requirements.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Item | Options |
| --- | --- |
| What runs the playbook | An automation rule that runs when an incident is created and matches the conditions · An analytics rule with alert grouping · A workbook · A Logic Apps recurrence trigger that runs every five minutes |
| How the playbook authenticates to Microsoft Entra ID | The managed identity of the logic app · A service account whose password is stored in the Logic Apps connection · An app registration whose client secret is stored in Azure Key Vault · The credentials of the analyst who created the playbook |

---

### Question 9

You need to grant permissions to the tier 1 analysts. The solution must meet the SOC requirements and follow the principle of least privilege.

Which two roles should you assign? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

- A. Microsoft Sentinel Responder
- B. Microsoft Sentinel Playbook Operator
- C. Logic App Contributor
- D. Microsoft Sentinel Automation Contributor
- E. Microsoft Sentinel Contributor

---

### Question 10

For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

| Statement | Yes | No |
| --- | --- | --- |
| The Palo Alto firewall logs are covered by the Microsoft 365 E5 data benefit for Microsoft Sentinel. | ○ | ○ |
| Windows Security events from the 400 virtual machines are partly covered by a daily data allowance that comes with Defender for Servers Plan 2. | ○ | ○ |
| Carrow's Microsoft 365 E3 licences entitle Carrow to the Microsoft 365 E5 data benefit for Microsoft Entra sign-in logs. | ○ | ○ |

---

### Question 11

You need to meet the SOC requirements for the SOC manager.

What should you use? To answer, select the appropriate options in the answer area.

**Answer area**

| Requirement | Options |
| --- | --- |
| See which MITRE ATT&CK techniques are covered by active rules | The MITRE ATT&CK page in Sentinel · SOC optimization · Microsoft Secure Score · The Content hub |
| Recommendations for threat scenarios and for unused data | The MITRE ATT&CK page in Sentinel · SOC optimization · Microsoft Secure Score · The Content hub |

---

**Answers:** [[Case Study 5 - Answer Key]]
