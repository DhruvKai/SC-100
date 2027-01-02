---
tags:
  - sc100
type: index
aliases:
  - Syllabus
  - SC-100 Syllabus
  - Exam Syllabus
  - Skills Measured
---

# Exam Objectives (SC-100 Syllabus)

> [!IMPORTANT]
> - **The whole syllabus on one page.** Left: Microsoft's exact wording. Right: the notes that cover it.
> - **81 objectives, 4 domains.** Domains 2 and 3 carry the most marks (25–30% each).
> - Every note in the vault is linked here at least once. The first link in a row is the best place to start.
> - **Exam trap:** The 21 October 2026 wording is the current one. Older practice material may use retired product names, so match the **job** the question describes, not only the name.

## Purpose

Official SC-100 skills outline, word for word from Microsoft Learn, mapped to the notes.

---

## Source

- [Study guide for Exam SC-100](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-100) — Microsoft Learn
- Skills measured as of **October 21, 2026** (checked 2026-12-28, no newer version announced)
- Passing score: 700
- Preparing for the exam: [[Study Plan]]

---

## Skills at a Glance

| Domain | Weight | Section maps |
| --- | --- | --- |
| 1. Design solutions that align with security best practices and priorities | 20–25% | [[01 Security Strategy]] |
| 2. Design security operations, identity, and compliance capabilities | 25–30% | [[02 Identity]] · [[06 Governance]] |
| 3. Design security solutions for infrastructure | 25–30% | [[03 Infrastructure]] |
| 4. Design security solutions for applications and data | 20–25% | [[04 Applications]] · [[05 Data]] |

---

## 1. Design solutions that align with security best practices and priorities (20–25%)

### Design a resiliency strategy for ransomware and other attacks based on Microsoft Security Best Practices

| Objective | Notes |
| --- | --- |
| Design a security strategy to support business resiliency goals, including identifying and prioritizing threats to business-critical assets | [[Ransomware Resiliency and BCDR]] · [[Attack Chain Models]] · [[Microsoft Security Exposure Management]] · [[CISO Workshop]] |
| Design solutions for business continuity and disaster recovery (BCDR), including secure backup and restore for hybrid and multicloud environments | [[Ransomware Resiliency and BCDR]] · [[Azure Backup]] · [[Recovery Services Vault]] · [[Azure Site Recovery]] · [[MARS Agent]] · [[Microsoft Azure Backup Server (MABS)]] · [[Azure Storage Redundancy]] |
| Design solutions for mitigating ransomware attacks, including prioritization of BCDR and privileged access | [[Ransomware Resiliency and BCDR]] · [[Resource Guard]] · [[Securing Privileged Access]] · [[Rapid Modernization Plan (RaMP)]] · [[Microsoft Incident Response (DART)]] |
| Evaluate solutions for security updates | [[Security Updates and Patch Management]] · [[Azure Update Manager]] · [[WSUS]] · [[Microsoft Configuration Manager]] |

### Design solutions that align with the Microsoft Cybersecurity Reference Architectures (MCRA) and Microsoft Cloud Security Benchmark (MCSB)

| Objective | Notes |
| --- | --- |
| Design solutions that align with best practices for cybersecurity capabilities and controls | [[Microsoft Cybersecurity Reference Architectures (MCRA)]] · [[Microsoft Cloud Security Benchmark (MCSB)]] · [[MCRA Deck Cheat Sheet]] · [[Shared Responsibility Model]] |
| Design solutions that align with best practices for protecting against insider, external, and supply chain attacks | [[Microsoft Cybersecurity Reference Architectures (MCRA)]] · [[Insider Risk Management]] · [[Attack Chain Models]] · [[Secure Future Initiative (SFI)]] · [[GitHub Advanced Security]] |
| Design AI solutions that align to the Microsoft Cloud Security Benchmark | [[AI and Copilot Security Architecture]] · [[Microsoft Cloud Security Benchmark (MCSB)]] · [[Securing AI Services (Microsoft Foundry)]] |
| Design solutions that align with the Zero Trust adoption framework | [[Zero Trust]] · [[Rapid Modernization Plan (RaMP)]] · [[Security Adoption Framework (SAF)]] |

### Design solutions that align with the Microsoft Cloud Adoption Framework for Azure (CAF) and the Azure Well-Architected Framework

| Objective | Notes |
| --- | --- |
| Design a strategy for secure AI adoption | [[AI and Copilot Security Architecture]] · [[Cloud Adoption Framework (CAF)]] · [[Microsoft Agent 365]] |
| Design a new or evaluate an existing strategy for security and governance based on the Microsoft Cloud Adoption Framework for Azure (CAF) and the Azure Well-Architected Framework (WAF) | [[Cloud Adoption Framework (CAF)]] · [[Azure Well-Architected Framework (WAF)]] · [[Cloud Adoption Security Review (CASR)]] · [[Frameworks Cheat Sheet]] |
| Recommend solutions for security and governance based on the Microsoft Cloud Adoption Framework for Azure (CAF) and the Azure Well-Architected Framework | [[Cloud Adoption Framework (CAF)]] · [[Azure Well-Architected Framework (WAF)]] · [[Azure Policy]] · [[Security Adoption Framework (SAF)]] |
| Design solutions for implementing and governing security by using Azure landing zones | [[Azure Landing Zones]] · [[Azure Policy Scope]] · [[Azure Blueprints]] |
| Design a DevSecOps process that aligns with best practices in the Microsoft Cloud Adoption Framework for Azure (CAF) | [[DevOps Security]] · [[Shift left (WAF)]] · [[GitHub Advanced Security]] |

---

## 2. Design security operations, identity, and compliance capabilities (25–30%)

### Design solutions for security operations

| Objective | Notes |
| --- | --- |
| Design a solution for detection and response that includes extended detection and response (XDR) and security information and event management (SIEM) | [[Security Operations]] · [[Microsoft Defender XDR]] · [[Microsoft Sentinel]] · [[Sentinel Workspaces]] · [[Sentinel Analytics Rule Types]] · [[Sentinel Watchlists]] · [[Microsoft Defender]] |
| Design a solution for centralized logging and auditing, including Microsoft Purview Audit | [[Azure Security Logging]] · [[Purview Audit]] · [[Sentinel Workspaces]] · [[Azure Event Hubs]] |
| Design monitoring to support hybrid and multicloud environments | [[Azure Security Logging]] · [[Azure Arc]] · [[Azure Monitor Alerts and Action Groups]] · [[Defender for Cloud Alerts]] · [[Network Watcher and Lighthouse]] · [[Virtual Network TAP]] |
| Design a solution for security orchestration, automation, and response (SOAR), including Microsoft Sentinel and Microsoft Defender XDR | [[Playbooks and Automation Rules]] · [[Logic Apps]] · [[Defender for Cloud Workflow Automation]] · [[REST APIs and Security Data Flows]] · [[Defender for Cloud REST API]] · [[Microsoft Graph]] · [[Azure Automation]] · [[Azure Functions]] · [[Azure Event Grid]] · [[Azure Service Bus]] · [[Power Automate]] |
| Design and evaluate security workflows, including incident response, threat hunting, and incident management | [[Security Operations]] · [[Sentinel Workbooks, Playbooks and Notebooks]] · [[Microsoft Incident Response (DART)]] · [[Threat Intelligence]] · [[STIX and TAXII Connectors]] · [[Threat Intelligence Platform (TIP) Connector]] · [[Threat Intelligence Management in Sentinel]] · [[Defender for Cloud Threat Intelligence Reports]] · [[Microsoft Security Copilot]] |
| Design and evaluate threat detection coverage by using MITRE ATT&CK matrices, including Enterprise, Mobile, and industrial control systems (ICS) | [[Attack Chain Models]] · [[Security Operations]] · [[OT and ICS Security]] · [[Sentinel Initial Access Detection]] |

### Design solutions for identity and access management

| Objective | Notes |
| --- | --- |
| Design a solution for agent identities using Microsoft Entra Agent ID and conditional access policies | [[Microsoft Entra Agent ID]] · [[Microsoft Agent 365]] · [[Conditional Access]] |
| Design a solution for access to software as a service (SaaS), platform as a service (PaaS), infrastructure as a service (IaaS), hybrid/on-premises, and multicloud resources, including identity, networking, and application controls | [[Identity and Access Management (IAM)]] · [[Identity as the Security Perimeter]] · [[Global Secure Access]] · [[Microsoft Entra Application Proxy]] · [[SaaS Application Discovery and Control]] |
| Design a solution for Microsoft Entra ID, including hybrid and multi-cloud environments | [[Entra ID]] · [[Entra Connect and Cloud Sync]] · [[Microsoft Entra Domain Services]] · [[Administrative Units]] · [[Microsoft Entra Built-in Roles]] |
| Design a solution for external identities, including business-to-business (B2B) and decentralized identity | [[External Identities (B2B and B2C)]] · [[Identity as the Security Perimeter]] |
| Design a modern authentication and authorization strategy, including Conditional Access, continuous access evaluation, risk scoring, and protected actions | [[Conditional Access]] · [[Conditional Access Policy Components]] · [[Continuous Access Evaluation]] · [[Identity Protection\|Identity Protection (sign-in and user risk)]] · [[Authentication Context]] · [[Authentication Methods and Strengths]] · [[OAuth 2.0 and OpenID Connect]] |
| Validate the alignment of Conditional Access policies with a Zero Trust strategy | [[Conditional Access Design and Deployment]] · [[Conditional Access]] · [[Zero Trust]] |
| Specify requirements to harden Active Directory Domain Services (AD DS) | [[Securing Active Directory Domain Services (AD DS)]] · [[AdminSDHolder and SDProp]] · [[Microsoft Defender for Identity]] · [[Windows LAPS]] |
| Design a solution to manage secrets, keys, and certificates | [[Key Vault]] · [[Key Vault Secrets, Keys and Certificates]] · [[SCEP Certificate Infrastructure]] · [[Managed Identities]] |

### Design solutions for securing privileged access

| Objective | Notes |
| --- | --- |
| Design a solution for assigning and delegating privileged roles by using the enterprise access model | [[Securing Privileged Access]] · [[Privileged Access Tier Models]] · [[Microsoft Entra Built-in Roles]] |
| Evaluate the security and governance of Microsoft Entra ID, including Microsoft Entra Privileged Identity Management (PIM), entitlement management, and access reviews | [[PIM]] · [[Entitlement Management]] · [[Microsoft Entra ID Governance]] · [[Lifecycle Workflows]] |
| Evaluate the security and governance of Active Directory Domain Services (AD DS), including resilience to common attacks | [[Securing Active Directory Domain Services (AD DS)]] · [[Microsoft Defender for Identity]] · [[AdminSDHolder and SDProp]] |
| Design a solution for securing the administration of cloud tenants, including SaaS and multicloud infrastructure and platforms | [[Securing Privileged Access]] · [[Privileged Account Hardening]] · [[Network Watcher and Lighthouse\|Azure Lighthouse]] |
| Design a solution for cloud infrastructure entitlement management | [[Securing Privileged Access]] · [[CSPM and CWPP]] |
| Evaluate an access review management solution | [[Microsoft Entra ID Governance]] · [[PIM]] |
| Design a solution for secure workstations for privileged access, including remote access | [[Securing Privileged Access]] · [[Azure Bastion]] · [[Securing Server and Client Endpoints]] |

### Design solutions for regulatory compliance

| Objective | Notes |
| --- | --- |
| Translate compliance requirements into security controls | [[Compliance and Privacy]] · [[Microsoft Cloud Security Benchmark (MCSB)]] · [[Purview Compliance Manager]] |
| Design a solution to address compliance requirements by using Microsoft Purview | [[Purview]] · [[Purview Compliance Manager]] · [[eDiscovery]] · [[Purview Audit]] · [[Insider Risk Management]] · [[Priva]] |
| Design Azure Policy solutions to address security and compliance requirements | [[Azure Policy]] · [[Azure Policy Scope]] · [[Azure Resource Graph]] |
| Evaluate and validate alignment with regulatory standards and benchmarks by using Microsoft Defender for Cloud | [[Assigning Regulatory Compliance Standards]] · [[Microsoft Defender for Cloud]] · [[Microsoft Cloud Security Benchmark (MCSB)]] |

---

## 3. Design security solutions for infrastructure (25–30%)

### Design solutions for security posture management in hybrid and multicloud environments

| Objective | Notes |
| --- | --- |
| Evaluate security posture by using Microsoft Defender for Cloud, including the Microsoft Cloud Security Benchmark (MCSB) | [[Security Posture Assessments]] · [[Microsoft Defender for Cloud]] · [[Defender for Cloud Recommendations]] · [[Azure Resource Graph]] |
| Evaluate security posture by using Microsoft Secure Score | [[Secure Score Mechanics]] · [[Security Scoring Dashboards]] · [[Secure Score Cheat Sheet]] |
| Design integrated security posture management solutions that include Microsoft Defender for Cloud in hybrid and multi-cloud environments | [[CSPM and CWPP]] · [[Microsoft Defender for Cloud]] · [[Security Posture Assessments]] |
| Select cloud workload protection solutions in Microsoft Defender for Cloud | [[Cloud Workload Protection (CWPP)]] · [[Defender Cheat Sheet]] · [[Defender for Cloud Alerts]] · [[Defender for APIs]] |
| Design a solution for integrating hybrid and multicloud environments by using Azure Arc | [[Azure Arc]] · [[Azure Stack]] · [[Azure to AWS Site-to-Site VPN]] |
| Design a solution for Microsoft Defender External Attack Surface Management (Defender EASM) | [[External Attack Surface Management (EASM)]] |
| Specify requirements and priorities for a posture management process that uses Microsoft Security Exposure Management attack paths, attack surface reduction, security insights, and initiatives | [[Microsoft Security Exposure Management]] · [[CSPM and CWPP]] |

### Specify requirements for securing server and client endpoints

| Objective | Notes |
| --- | --- |
| Specify security requirements for servers, including multiple platforms and operating systems | [[Securing Server and Client Endpoints]] · [[Microsoft Defender for Endpoint]] · [[App Control for Business and AppLocker]] · [[Trusted Platform Module (TPM)]] · [[Azure Arc]] |
| Specify security requirements for mobile devices and clients, including endpoint protection, hardening, and configuration | [[Securing Server and Client Endpoints]] · [[Intune]] · [[Android Enterprise]] · [[Microsoft Defender for Endpoint]] · [[Defender for Endpoint Web Protection]] |
| Specify security requirements for IoT devices and embedded systems | [[IoT Device Authentication and Transport Security]] · [[Azure Sphere]] · [[Azure IoT Edge]] |
| Evaluate solutions for securing operational technology (OT) and industrial control systems (ICS) by using Microsoft Defender for IoT | [[OT and ICS Security]] |
| Specify security baselines for server and client endpoints | [[Securing Server and Client Endpoints]] · [[Intune]] · [[Microsoft Cloud Security Benchmark (MCSB)]] |
| Evaluate Windows Local Administrator Password Solution (Windows LAPS) solution | [[Windows LAPS]] |

### Specify requirements for securing SaaS, PaaS, and IaaS services

| Objective | Notes |
| --- | --- |
| Specify security baselines for SaaS, PaaS, and IaaS services | [[Securing IaaS and PaaS Services]] · [[Shared Responsibility Model]] · [[Microsoft Cloud Security Benchmark (MCSB)]] |
| Specify security requirements for IoT workloads | [[IoT Device Authentication and Transport Security]] · [[Azure IoT Edge]] · [[OT and ICS Security]] |
| Specify security requirements for web workloads | [[Securing IaaS and PaaS Services]] · [[Azure App Service]] · [[Azure Functions]] · [[Azure Web Application Firewall]] · [[Front Door and Application Gateway]] · [[Azure CDN]] |
| Specify security requirements for containers | [[Container and Kubernetes Security]] · [[ACR Tasks]] |
| Specify security requirements for container orchestration | [[Container and Kubernetes Security]] |
| Evaluate solutions that include Azure AI services security | [[Securing AI Services (Microsoft Foundry)]] · [[AI and Copilot Security Architecture]] |

### Evaluate solutions for network security and Security Service Edge (SSE)

| Objective | Notes |
| --- | --- |
| Evaluate network designs to align with security requirements and best practices | [[Evaluating Network Security and SSE Solutions]] · [[Network Security Architecture]] · [[Azure Networking Crash Course]] · [[Azure Firewall]] · [[Azure Firewall Manager]] · [[Network Security Group]] · [[NSG vs Azure Firewall]] · [[Private Link]] · [[Service Endpoint vs Private Endpoint vs Private Link]] · [[Network Security Perimeter]] · [[Azure Virtual Network Manager]] · [[Azure Virtual WAN]] · [[VPN Gateway]] · [[Azure ExpressRoute]] · [[Azure Bastion]] · [[DDoS Protection]] · [[Azure Load Balancer]] · [[Azure Traffic Manager]] · [[Virtual Network TAP]] · [[Network Watcher and Lighthouse\|Network Watcher]] |
| Evaluate solutions that use Microsoft Entra Internet Access as a secure web gateway | [[Global Secure Access]] · [[Evaluating Network Security and SSE Solutions]] · [[Defender for Endpoint Web Protection]] |
| Evaluate solutions that use Microsoft Entra Internet Access for Microsoft Services, including cross-tenant configurations | [[Global Secure Access]] · [[Evaluating Network Security and SSE Solutions]] · [[External Identities (B2B and B2C)]] |
| Evaluate solutions that use Microsoft Entra Private Access | [[Global Secure Access]] · [[Microsoft Entra Application Proxy]] · [[VPN Gateway]] |

---

## 4. Design security solutions for applications and data (20–25%)

### Evaluate solutions for securing Microsoft 365

| Objective | Notes |
| --- | --- |
| Evaluate security posture for productivity and collaboration workloads by using metrics, including Microsoft Secure Score | [[Securing Microsoft 365]] · [[Security Scoring Dashboards]] · [[Secure Score Cheat Sheet]] |
| Evaluate solutions that include Microsoft Defender for Office 365 and Microsoft Defender for Cloud Apps | [[Microsoft Defender for Office 365]] · [[SaaS Application Discovery and Control\|Defender for Cloud Apps]] · [[Attack Simulation Training]] · [[Mail Flow Rules]] |
| Evaluate device management solutions that include Microsoft Intune | [[Intune]] · [[Microsoft Configuration Manager]] · [[Android Enterprise]] |
| Evaluate solutions for securing data in Microsoft 365 by using Microsoft Purview | [[Purview]] · [[Sensitivity Labels]] · [[Purview Data Loss Prevention]] · [[Insider Risk Management]] · [[Microsoft Purview Message Encryption]] · [[Double Key Encryption (DKE)]] · [[Microsoft 365 Customer Key]] |
| Evaluate data security and compliance controls in Microsoft 365 Copilot | [[AI and Copilot Security Architecture]] · [[Data Security Posture Management (DSPM)]] · [[Sensitivity Labels]] · [[Purview Data Loss Prevention]] |

### Design solutions for securing applications

| Objective | Notes |
| --- | --- |
| Evaluate the security posture of existing application portfolios | [[Full Lifecycle Application Security Strategy]] · [[Application Security Testing]] · [[Cloud Adoption Security Review (CASR)]] |
| Evaluate threats to business-critical applications by using threat modeling | [[Threat Modeling]] |
| Design and implement a full lifecycle strategy for application security | [[Full Lifecycle Application Security Strategy]] · [[Shift left (WAF)]] |
| Design and implement standards and practices for securing the application development process | [[DevOps Security]] · [[Application Security Testing]] · [[GitHub Advanced Security]] |
| Map technologies to application security requirements | [[Securing IaaS and PaaS Services]] · [[Architecture Decisions]] · [[Full Lifecycle Application Security Strategy]] |
| Design a solution for workload identities to authenticate and access Azure resources | [[Managed Identities]] · [[Workload Identity Federation]] · [[OAuth 2.0 and OpenID Connect]] |
| Design a solution for API management and security | [[API Management and Security]] · [[Defender for APIs]] |
| Design solutions that secure applications by using Azure Web Application Firewall (WAF) | [[Azure Web Application Firewall]] · [[Front Door and Application Gateway]] |

### Design solutions for securing an organization's data

| Objective | Notes |
| --- | --- |
| Evaluate solutions for data discovery and classification | [[Data Classification and Protection]] · [[Purview]] · [[Data Security Posture Management (DSPM)]] · [[Sensitivity Labels]] |
| Specify priorities for mitigating threats to data | [[Data Security Posture Management (DSPM)]] · [[Data Classification and Protection]] |
| Evaluate solutions for encryption of data at rest and in transit, including Azure Key Vault and infrastructure encryption | [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] · [[Key Vault]] · [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] · [[Confidential Computing Enclaves]] |
| Design security for data used in AI workloads | [[AI and Copilot Security Architecture]] · [[Securing AI Services (Microsoft Foundry)]] · [[Data Security Posture Management (DSPM)]] |
| Design a security solution for data in Azure workloads, including Azure SQL, Azure Synapse Analytics, and Azure Cosmos DB | [[Azure SQL Security]] · [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] · [[Azure Synapse Analytics]] · [[Azure Cosmos DB Security]] |
| Design a security solution for data in Azure Storage | [[Azure Storage Security]] · [[Azure Storage Redundancy]] |
| Design a security solution that includes Microsoft Defender for Storage and Microsoft Defender for Databases | [[Cloud Workload Protection (CWPP)]] · [[Azure Storage Security]] · [[Azure SQL Security]] · [[Defender for Cloud Alerts]] |

---

## Cuts Across Every Domain

| Topic | Notes |
| --- | --- |
| Licences and cost | [[Free vs Premium]] · [[Licenses and Tiers]] · [[Microsoft 365 Licensing]] · [[Services and Cost]] |
| Choosing between services | [[Architecture Decisions]] · [[services\|Services]] · [[Azure Services Index]] |
| Cheat sheets | [[Defender Cheat Sheet]] · [[Frameworks Cheat Sheet]] · [[Order Questions Cheat Sheet]] · [[Secure Score Cheat Sheet]] · [[REST API Cheat Sheet]] · [[MCRA Deck Cheat Sheet]] |
| Cheat sheets inside notes | [[Purview]] · [[Microsoft Sentinel]] · [[Microsoft Defender]] · [[Global Secure Access\|SSE and ZTNA]] · [[Microsoft Entra Application Proxy]] |
| Fixes and course notes | [[Corrected Facts]] · [[Pluralsight SC-100 Course Lessons]] · [[YT Cheat Sheet]] · [[CertCrush Course]] · [[CertCrush Cheat Sheet]] |
| Practice exams | [[Exam MCQ Sets]] · [[MCQ Set 1]] · [[MCQ Set 2]] · [[MCQ Set 3]] · [[MCQ Practice]] |

---

## Practice by Domain

| Domain | Labs | Case studies |
| --- | --- | --- |
| 1. Best practices | n/a | [[Case Study 1 - Halcyon Freight]] ([[Case Study 1 - Answer Key\|key]]) · [[Case Study 2 - Meridian Health Partners]] ([[Case Study 2 - Answer Key\|key]]) |
| 2. Operations, identity, compliance | [[Lab 01 - Compliance Assessment]] · [[Lab 02 - Configure Entra ID]] · [[Lab 03 - Conditional Access]] · [[Lab 04 - Cross-tenant Synchronization]] · [[Lab 05 - Security Operations Center]] | [[Case Study 5 - Lindqvist Retail Group]] ([[Case Study 5 - Answer Key\|key]]) · [[Case Study 6 - Pellucid Insurance]] ([[Case Study 6 - Answer Key\|key]]) |
| 3. Infrastructure (tick list: [[Infrastructure Topics]]) | [[Lab 09 - Managing External Attack Surface]] · [[Lab 10 - Secure Infrastructure]] · [[Lab 11 - Security Posture Management]] · [[Lab 12 - Endpoint Security]] | [[Case Study 4 - Kestrel Precision Components]] ([[Case Study 4 - Answer Key\|key]]) |
| 4. Applications and data | [[Lab 06 - Shadow IT]] · [[Lab 07 - Data Classification Framework]] · [[Lab 08 - Retention Policies]] | [[Case Study 3 - Varenne Capital]] ([[Case Study 3 - Answer Key\|key]]) · [[Case Study 7 - Orrery Biotherapeutics]] ([[Case Study 7 - Answer Key\|key]]) |

Indexes: [[GitHub Labs]] · [[Case Studies]] · [[00 Lab Journals Home|Lab Journals]]

---

## Exam Tips

- Questions are scenario-based architecture decisions, not feature trivia. Expect "recommend a solution for…".
- Most questions cover generally available features. Preview features appear only if they're commonly used.

---

## Related

- [[00 Home]] · [[Study Plan]] · [[What's New]]
