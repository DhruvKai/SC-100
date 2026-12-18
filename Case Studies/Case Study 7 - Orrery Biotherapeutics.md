---
tags:
  - sc100
  - case-study
type: case-study
domain:
  - applications-data
  - ops-identity-compliance
aliases:
  - CS7
  - Orrery Biotherapeutics
---

# Case Study 7: Orrery Biotherapeutics

> [!NOTE]
> **Exam simulation.** Original scenario written for practice. It is not a real exam question. Time limit: **25 minutes** for the case and all 10 questions. Answer on paper, then open [[Case Study 7 - Answer Key]].
> No wiki links appear until the answer key, because the real exam gives no hints. Method: [[Case Studies]].

**Tabs:** [[#Overview]] · [[#Existing Environment]] · [[#Problem Statements]] · [[#Requirements]] · [[#Questions]]

---

## Overview

Orrery Biotherapeutics is a biotechnology company that develops gene therapies. Orrery has research sites in Boston (United States) and Basel (Switzerland), and has 2,600 employees.

Orrery runs clinical trials in the United States and the European Union. Orrery's trial records are subject to the US FDA rules for electronic records (21 CFR Part 11). Data about EU trial participants is subject to the GDPR.

---

## Existing Environment

### Microsoft 365

- Orrery has a Microsoft Entra tenant named orrerybio.com. All users have Microsoft 365 E5 licences.
- Users store documents in SharePoint Online and Microsoft Teams.
- Orrery has published four sensitivity labels: Public, General, Confidential and Highly Confidential. Highly Confidential applies encryption that uses Microsoft-managed keys.
- All Windows devices are onboarded to Microsoft Defender for Endpoint.
- Laboratory instrument PCs export results to USB drives. The results are unlabelled files.

### Partners

- Orrery works with 14 contract research organizations (CROs).
- CROs upload trial datasets to an Azure Storage account named stcroingest by using shared access signature (SAS) tokens.

### Azure

Orrery has a subscription named Sub-Research that contains the following resources:

| Resource | Type | Description |
| --- | --- | --- |
| stgenomics | Azure Data Lake Storage Gen2 | Genomic sequencing data |
| sqltrials | Azure SQL Database | Clinical trial data, including participant names, dates of birth and national identification numbers |
| dbx-research | Azure Databricks | Analytics over stgenomics and sqltrials |

- All Azure resources use Microsoft-managed encryption keys.
- An external managed services provider administers sqltrials. The provider's database administrators (DBAs) have full administrative rights on the database.
- Microsoft Defender for Cloud is enabled with the Defender CSPM plan. Defender for Storage is not enabled.

### On-premises

Orrery stores 40 TB of older research documents on Windows file servers in Basel.

---

## Problem Statements

Orrery identifies the following issues:

- A scientist who resigned copied research documents labelled Confidential to a USB drive and uploaded others to a personal cloud storage service before leaving.
- An FDA inspector asked Orrery to prove that clinical trial records had not been changed after the database was locked. Orrery could not provide proof.
- The board requires that Microsoft must never be able to read the formulation documents of a project named Lumen, under any circumstances.
- Data owners do not know where sensitive data is stored in Azure and on the Basel file servers.

---

## Requirements

### Microsoft 365 data requirements

Orrery identifies the following requirements:

- **Lumen documents:** Microsoft must not be able to decrypt the content. Orrery must hold one of the keys in its own environment. There are fewer than 200 Lumen documents. Users open them in Office desktop apps.
- **All Microsoft 365 data:** Data at rest in Exchange Online, SharePoint Online and Teams must be encrypted by using root keys that Orrery controls. If Orrery leaves Microsoft 365, Orrery must be able to make its data unreadable.
- **Devices:** Windows devices must prevent users from copying files labelled Confidential or Highly Confidential to USB drives, and from uploading them to cloud services that Orrery has not approved. Laboratory instrument PCs must still be able to copy unlabelled instrument results to USB drives.
- **Retention:** Documents in the Trials SharePoint site must be retained for 15 years. Nobody, including Global Administrators, must be able to turn off the retention or shorten its period. Trial staff must still be able to edit documents during a trial.

### Azure data requirements

Orrery identifies the following requirements:

- **sqltrials identifiers:** The provider's DBAs must not be able to view national identification numbers or dates of birth in plaintext. The application must still search for participants by national identification number, and must filter participants by date-of-birth ranges.
- **sqltrials integrity:** Orrery must be able to prove cryptographically that trial records were not changed, including by DBAs.
- **Keys:** Encryption keys for stgenomics and sqltrials must be stored in a single-tenant, FIPS-validated hardware security module (HSM) service. Orrery must control the security domain. The keys must work as customer-managed keys for Azure Storage and Azure SQL Database.
- **Uploads:** Files uploaded to stcroingest must be scanned for malware close to the time of upload. Infected files must be moved to a quarantine location automatically. The solution must not require Orrery to deploy virtual machines.
- **Genomics partner:** An AI partner will run its analysis model on stgenomics data in Azure. The data must stay encrypted while it is processed in memory, and Orrery must be able to verify the processing environment before it releases the decryption key.

### Discovery requirements

Orrery identifies the following requirements:

- Data stewards must have a catalog of the data assets in stgenomics, sqltrials and dbx-research, with classifications and data lineage.
- The security team must prioritize security recommendations and attack paths for Azure resources that contain sensitive data.
- Sensitive documents on the Basel file servers must be discovered and labelled automatically.

### Licensing requirement

Orrery must minimize additional licensing costs.

---

## Questions

### Question 1

You need to recommend solutions that meet the Microsoft 365 data requirements for the Lumen documents and for all Microsoft 365 data.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Requirement | Options |
| --- | --- |
| Lumen documents | A sensitivity label that uses Double Key Encryption (DKE) · A sensitivity label that uses encryption with a Microsoft-managed key · Bring your own key (BYOK) for the Azure Rights Management tenant key · Microsoft Purview Message Encryption |
| All Microsoft 365 data at rest | Microsoft 365 Customer Key with data encryption policies · Double Key Encryption for every document · BYOK for the Azure Rights Management tenant key · Microsoft-managed service encryption |

---

### Question 2

You plan to protect the Lumen documents by using DKE.

For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

| Statement | Yes | No |
| --- | --- | --- |
| Users can co-author the Lumen documents in Office for the web. | ○ | ○ |
| eDiscovery and Microsoft 365 Copilot can read the content of the Lumen documents. | ○ | ○ |
| Orrery must deploy and run the DKE key service that holds one of the two keys. | ○ | ○ |

---

### Question 3

You need to recommend a solution that meets the Microsoft 365 data requirement for devices.

What should you recommend?

- A. An endpoint data loss prevention (DLP) policy that blocks copying files labelled Confidential or Highly Confidential to removable USB storage and uploading them to unallowed cloud service domains
- B. An Intune device restriction policy that blocks all removable storage
- C. A Microsoft Defender for Cloud Apps session policy that blocks downloads
- D. A Microsoft Purview Insider Risk Management policy for data theft by departing users

---

### Question 4

You need to recommend a solution that meets the Microsoft 365 data requirement for retention.

What should you recommend?

- A. A retention label that users apply manually to trial documents
- B. A retention policy for the Trials site that retains content for 15 years, with Preservation Lock enabled
- C. An eDiscovery hold on the Trials site
- D. A retention label that declares trial documents as regulatory records, applied automatically

---

### Question 5

You need to recommend solutions for sqltrials. The solutions must meet the Azure data requirements.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Requirement | Options |
| --- | --- |
| Protect identifiers from DBAs | Always Encrypted with secure enclaves · Always Encrypted with deterministic encryption, without enclaves · Dynamic data masking · Transparent data encryption (TDE) with a customer-managed key |
| Prove that records were not changed | Ledger tables with automatic digest storage · Temporal tables · SQL auditing to a Log Analytics workspace · Microsoft Purview Audit (Premium) |

---

### Question 6

You need to recommend a key storage solution that meets the Azure data requirements.

What should you recommend?

- A. Azure Key Vault Standard
- B. Azure Key Vault Premium
- C. Azure Key Vault Managed HSM
- D. Azure Cloud HSM

---

### Question 7

You need to recommend a solution for stcroingest. The solution must meet the Azure data requirement for uploads.

What should you recommend?

- A. Enable Defender for Storage with on-upload malware scanning, and use the scan result events to move infected files to a quarantine container.
- B. Deploy a virtual machine that runs Microsoft Defender Antivirus, and mount the storage account as a network drive.
- C. Create a Microsoft Defender for Cloud Apps file policy for the storage account.
- D. Route uploads through Azure Firewall Premium with intrusion detection and prevention (IDPS).

---

### Question 8

You need to recommend solutions that meet the discovery requirements.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Requirement | Options |
| --- | --- |
| Catalog with classifications and lineage | Microsoft Purview Data Map and Unified Catalog · Sensitive data discovery in Defender CSPM · The Microsoft Purview Information Protection scanner · Azure Resource Graph |
| Prioritize recommendations and attack paths for sensitive resources | Microsoft Purview Data Map and Unified Catalog · Sensitive data discovery in Defender CSPM · The Microsoft Purview Information Protection scanner · Azure Resource Graph |
| Discover and label documents on the Basel file servers | Microsoft Purview Data Map and Unified Catalog · Sensitive data discovery in Defender CSPM · The Microsoft Purview Information Protection scanner · Azure Resource Graph |

---

### Question 9

For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

| Statement | Yes | No |
| --- | --- | --- |
| Orrery can use Double Key Encryption with its existing Microsoft 365 E5 licences. | ○ | ○ |
| Orrery can use Microsoft 365 Customer Key with its existing Microsoft 365 E5 licences. | ○ | ○ |
| Defender for Storage malware scanning is included in Orrery's Microsoft 365 E5 licences. | ○ | ○ |

---

### Question 10

You need to recommend a solution that meets the Azure data requirement for the genomics partner.

What should you recommend?

- A. Confidential virtual machines or confidential containers, with Microsoft Azure Attestation and secure key release from Managed HSM
- B. Encryption at host on standard virtual machines
- C. Infrastructure encryption (double encryption) on stgenomics
- D. A private endpoint for stgenomics and a network security group that allows only the partner's subnet

---

**Answers:** [[Case Study 7 - Answer Key]]
