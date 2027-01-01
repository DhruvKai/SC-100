---
tags:
  - sc100
  - case-study
type: case-study
domain:
  - infrastructure
  - applications-data
aliases:
  - CS8
  - Marlowe Smart Metering
---

# Case Study 8: Marlowe Smart Metering

> [!NOTE]
> **Exam simulation.** Original scenario written for practice. It is not a real exam question. Time limit: **30 minutes** for the case and all 12 questions. Answer on paper, then open [[Case Study 8 - Answer Key]].
> No wiki links appear until the answer key, because the real exam gives no hints. Method: [[Case Studies]].

**Tabs:** [[#Overview]] · [[#Existing Environment]] · [[#Problem Statements]] · [[#Requirements]] · [[#Questions]]

---

## Overview

Marlowe Smart Metering makes electricity meters that send readings to the cloud. Energy companies in Ireland and the Netherlands buy the meters and use Marlowe's software to bill households.

Marlowe has 1,400 employees: 300 in the Cork head office, 250 software developers and 850 field technicians.

---

## Existing Environment

### Identity and devices

- Marlowe has a Microsoft Entra tenant named marlowemetering.com. All users have Microsoft 365 E5 licences.
- Head office users have Windows 11 laptops that are enrolled in Microsoft Intune and onboarded to Microsoft Defender for Endpoint.
- Field technicians read their work email on their personal iOS and Android phones. The phones are not enrolled.
- Marlowe plans to buy 400 Android tablets. Each tablet will run only the meter installation app and will be shared by technicians who work different shifts.

### Azure

Marlowe has a subscription named Sub-Meter in the North Europe region.

| Resource | Type | Description |
| --- | --- | --- |
| app-portal | Azure App Service web app | Customer portal. Has a public endpoint. Connects to sql-billing by using a user name and password that are stored in the app settings |
| sql-billing | Azure SQL Database | Billing data. Has a public endpoint |
| aks-platform | Azure Kubernetes Service (AKS) cluster | Runs 40 microservices in separate namespaces, including one named payments |
| acrmarlowe | Azure Container Registry | Stores the container images |
| iot-meters | Azure IoT Hub | Receives meter readings |
| 12 virtual machines | Windows Server | Engineering tools. Have public IP addresses for Remote Desktop |
| rsv-meter | Recovery Services vault | Backs up the virtual machines. Immutability is disabled |

Microsoft Defender for Cloud uses only the free foundational capabilities.

### On-premises

The Cork datacenter has 60 Windows and Linux servers. They are not connected to Azure.

### Development

- Developers store code in 320 private GitHub repositories that belong to an organization on the GitHub Team plan. Developers sign in with personal GitHub accounts.
- The main branch of each repository has a branch protection rule that requires a pull request and one approval. All other settings of the rule use the default values.
- Meter firmware is distributed to the energy companies as GitHub releases.

### AI

Marlowe is testing a support chatbot that uses a model deployed in Microsoft Foundry. The chatbot authenticates by using an API key.

---

## Problem Statements

Marlowe identifies the following issues:

- A developer with administrator permissions merged untested code to a main branch without an approval.
- A former developer still had access to private repositories two months after leaving.
- A cloud storage key was found in the history of a private repository.
- Base images in acrmarlowe are updated only when a developer remembers to rebuild them.
- During a test, a container in the development namespace ran in privileged mode and called an API in the payments namespace.
- The previous meter model used one shared key for all meters. When a meter was stolen, Marlowe had to update every meter.

---

## Requirements

### Web application requirements

- The customer portal must be available to users in two countries through one global address and must be protected against SQL injection.
- app-portal and sql-billing must not be reachable from the internet directly.
- app-portal must connect to sql-billing without a stored credential.

### Container requirements

- Privileged containers must be prevented from starting.
- Each microservice must access Azure Key Vault with its own identity and without a stored secret.
- Only the billing namespace must be able to call the payments namespace.
- Images must be rebuilt automatically when their base image changes.
- Known vulnerabilities in the images in acrmarlowe must be reported.

### Meter requirements

- New meters must register with Azure automatically the first time they are switched on.
- Each meter must have its own identity.
- One stolen meter must be blocked without affecting other meters.

### Endpoint and server requirements

- Work data on the technicians' personal phones must be protected without enrolling the phones.
- The new tablets must allow only the meter installation app.
- A head office laptop that is evaluated as high risk must lose access to Microsoft 365 until the risk is resolved.
- The Cork servers must have endpoint detection and response and file integrity monitoring, managed in the same place as the Azure virtual machines.
- Administrators must connect to the Azure virtual machines without public IP addresses on the virtual machines. Administrative sessions must be recorded.

### Development requirements

- Developer accounts must be created and disabled by Microsoft Entra ID. Personal GitHub accounts must not be used.
- Secrets must be blocked before they reach a repository.
- Firmware files and their tags must not change after a release is published.

### AI requirements

- The chatbot must not use API keys.
- Attempts to manipulate the model through user input must be blocked before the model responds.

### Backup requirements

- No user, including an Owner, must be able to delete the recovery points in rsv-meter before they expire.
- Marlowe must confirm that the retention settings are correct before the protection becomes permanent.

---

## Questions

### Question 1

You need to recommend a design for app-portal that meets the web application requirements.

What should you include in the recommendation? To answer, select the appropriate options in the answer area.

**Answer area**

| Traffic | Options |
| --- | --- |
| From users to app-portal | Azure Front Door Premium with WAF and a Private Link origin · Azure Front Door Standard with WAF and access restrictions · Azure Traffic Manager and a network security group · Azure Firewall with a DNAT rule |
| From app-portal to sql-billing | Virtual network integration and a private endpoint for sql-billing · A private endpoint for app-portal only · A firewall rule on sql-billing that allows all Azure services · A site-to-site VPN |

---

### Question 2

You need to recommend how app-portal should authenticate to sql-billing. The solution must meet the web application requirements.

What should you recommend?

- A. Move the password to Azure Key Vault and use a Key Vault reference.
- B. Enable a managed identity for app-portal and grant it access to the database.
- C. Create a service principal and store its client secret in the app settings.
- D. Enable App Service built-in authentication.

---

### Question 3

You need to recommend controls for aks-platform that meet the container requirements.

What should you recommend for each requirement? To answer, select the appropriate options in the answer area.

**Answer area**

| Requirement | Options |
| --- | --- |
| Prevent privileged containers from starting | Microsoft Defender for Containers · Azure Policy for Kubernetes · A network security group · Microsoft Sentinel |
| Give each microservice its own identity for Key Vault | A managed identity on the cluster nodes · Microsoft Entra Workload ID · A Kubernetes secret · A shared access signature |
| Allow only the billing namespace to call the payments namespace | A network security group on the AKS subnet · A Kubernetes network policy · Azure Firewall · Azure RBAC for Kubernetes Authorization |

---

### Question 4

You need to recommend a solution for the images in acrmarlowe.

What should you recommend for each requirement? To answer, select the appropriate options in the answer area.

**Answer area**

| Requirement | Options |
| --- | --- |
| Rebuild images when the base image changes | Azure Container Registry Tasks · Azure Update Manager · Microsoft Defender for Containers · GitHub Dependabot alerts |
| Report known vulnerabilities in stored images | Azure Container Registry Tasks · Microsoft Defender for Containers · Azure Policy for Kubernetes · Microsoft Defender External Attack Surface Management |

---

### Question 5

You need to recommend a solution for the new meters. The solution must meet the meter requirements.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Item | Options |
| --- | --- |
| Registration and authentication | IoT Hub Device Provisioning Service with X.509 certificates · A shared access key for each country · An IoT Edge gateway in each household · Microsoft Entra device registration |
| Action when a meter is stolen | Revoke the certificate at the certification authority only · Disable the meter's identity in IoT Hub and block its enrollment · Regenerate the IoT Hub keys · Isolate the meter by using Microsoft Defender for Endpoint |

---

### Question 6

You need to recommend a solution for each group of client devices.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Devices | Options |
| --- | --- |
| Personal phones of the technicians | Intune app protection policies and a Conditional Access policy that requires one · An Android Enterprise work profile · A Conditional Access policy that requires a compliant device · Full Intune enrollment |
| New Android tablets | Android Enterprise dedicated devices · Android Enterprise work profile · Android device administrator · Intune app protection policies only |
| Head office laptops evaluated as high risk | Intune compliance policy that uses the Defender for Endpoint risk level, and Conditional Access · A sign-in risk policy · Windows LAPS · Attack surface reduction rules |

---

### Question 7

You need to recommend a solution for the Cork servers that meets the endpoint and server requirements.

What should you recommend?

- A. Connect the servers to Azure Arc and enable Microsoft Defender for Servers Plan 1.
- B. Connect the servers to Azure Arc and enable Microsoft Defender for Servers Plan 2.
- C. Enroll the servers in Microsoft Intune and assign a security baseline.
- D. Migrate the servers to Azure by using Azure Migrate.

---

### Question 8

You need to recommend a solution for administrative access to the Azure virtual machines.

What should you recommend?

- A. Just-in-time (JIT) virtual machine access
- B. Azure Bastion Standard
- C. Azure Bastion Premium
- D. A network security group that allows Remote Desktop from the Cork office only

---

### Question 9

You need to recommend controls for the chatbot that meet the AI requirements.

What should you recommend for each requirement? To answer, select the appropriate options in the answer area.

**Answer area**

| Requirement | Options |
| --- | --- |
| No API keys | Store the key in Azure Key Vault · Disable local authentication and use a managed identity · Rotate the key every day · A private endpoint |
| Block manipulation attempts before the model responds | Prompt Shields · Defender for Cloud threat protection for AI services · A customer-managed key · Microsoft Purview Audit |

---

### Question 10

You need to recommend a GitHub solution that meets the development requirements for developer accounts and secrets.

Which two actions should you recommend? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

- A. Move to GitHub Enterprise Cloud with Enterprise Managed Users.
- B. Keep GitHub Team and invite the developers as B2B guests.
- C. Purchase GitHub Secret Protection and enable push protection.
- D. Purchase GitHub Code Security and enable code scanning.
- E. Store all the repository secrets in Azure Key Vault.

---

### Question 11

For each of the following statements about the GitHub environment, select Yes if the statement is true. Otherwise, select No.

NOTE: Each correct selection is worth one point.

| Statement | Yes | No |
| --- | --- | --- |
| With the current branch protection settings, a repository administrator can merge to the main branch without an approval. | ○ | ○ |
| If Marlowe enables release immutability today, the firmware releases that were published last year become immutable. | ○ | ○ |
| A ruleset can apply to the main branch at the same time as the existing branch protection rule. | ○ | ○ |

---

### Question 12

You need to configure rsv-meter to meet the backup requirements.

Which three actions should you perform in sequence? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.

**Actions**

- Lock the immutability setting of the vault.
- Add a CanNotDelete resource lock to the vault.
- Enable immutability for the vault.
- Test the backup, retention and restore operations.
- Create a Microsoft Sentinel analytics rule for deleted backups.

---

Finished? Mark your answers with [[Case Study 8 - Answer Key]].
