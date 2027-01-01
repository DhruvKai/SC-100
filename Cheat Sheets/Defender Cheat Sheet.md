---
tags:
  - sc100
type: cheat-sheet
domain:
  - infrastructure
  - security-operations
aliases:
  - Defender Family Cheat Sheet
  - All Defender products
  - Defender for X cheat sheet
---

# Defender Cheat Sheet

> [!IMPORTANT]
> - **The word after "Defender for" tells you what it protects.** Endpoint = devices, Office 365 = email, Identity = on-premises AD, Cloud Apps = SaaS, Cloud = Azure/AWS/GCP resources.
> - **Two families:** the **Defender XDR family** (people, devices, email, SaaS, licensed through Microsoft 365) and the **Defender for Cloud plans** (cloud resources, billed on Azure).
> - **Defender XDR** joins the alerts into one incident. **Sentinel** adds everything else.
> - **Plans detect. CSPM finds weak settings.** No plan enabled = no alerts for that resource type.
> - **Exam trap:** **Cloud** and **Cloud Apps** are different products. And a Defender plan isn't included in Microsoft 365 E5 when it protects an **Azure resource**.

One page, one line per product. Overview with diagrams: [[Microsoft Defender]]. Alert handling: [[Defender for Cloud Alerts]].

---

## 1. Defender XDR Family (people, devices, email, SaaS)

| Product | Protects | Main job | Exam trigger → this answer |
| --- | --- | --- | --- |
| [[Microsoft Defender XDR]] | Everything below, together | **Correlates** alerts into one incident; automated investigation (AIR), **automatic attack disruption**, advanced hunting (KQL, 30 days) | "one incident across endpoint, email and identity", "stop ransomware spreading automatically", "hunt across products" |
| [[Microsoft Defender for Endpoint\|Defender for Endpoint]] (P1 / P2) | Windows, macOS, Linux, iOS, Android devices | **EDR**: next-gen antivirus, attack surface reduction (ASR) rules, device isolation | "EDR", "isolate the device", "ASR rules", "onboard devices". P2 adds EDR, AIR and hunting. |
| Defender for Business | SMB devices (≤300 users) | Simplified Defender for Endpoint in Business Premium | "small business", "Business Premium" ([[Microsoft 365 Licensing]]) |
| [[Microsoft Defender for Office 365\|Defender for Office 365]] (P1 / P2) | Email, Teams, SharePoint, OneDrive | **Anti-phishing**, Safe Links, Safe Attachments | "malicious links / attachments", "impersonation". P2 adds Threat Explorer, AIR and [[Attack Simulation Training]]. |
| [[Microsoft Defender for Identity\|Defender for Identity]] | **On-premises AD DS** (sensors on DCs, AD FS, AD CS, Entra Connect) | Detects **pass-the-hash, golden ticket, DCSync**, recon, lateral movement | "domain controller", "Kerberos attack", "on-prem AD". Not cloud sign-in risk, which is [[Identity Protection]]. |
| [[SaaS Application Discovery and Control\|Defender for Cloud Apps]] | SaaS apps (Salesforce, Box, M365) | **CASB**: discover shadow IT, app connectors, session control, OAuth app governance | "shadow IT", "block download from unmanaged device" (with CA App Control), "risky OAuth app" |
| Defender Vulnerability Management | Device software and settings | **Risk-based vulnerability** and patch prioritization | "prioritize vulnerabilities by risk", "software inventory". Core in MDE P2, premium is an add-on. |
| Defender for IoT | **OT / ICS** and enterprise IoT devices | Agentless discovery and threat detection (network sensors on a SPAN port) | "factory", "PLC", "SCADA", "OT network" ([[OT and ICS Security]]) |
| [[External Attack Surface Management (EASM)\|Defender EASM]] | Your **internet-facing** assets | **Outside-in** discovery of unknown domains, IPs, certificates | "assets we don't know about", "attacker's view from the internet" |
| Defender Threat Intelligence | n/a (intel) | Microsoft's own **actor profiles and IOCs**, now inside Defender XDR and Sentinel | "Microsoft-curated indicators", "threat actor profile" ([[Threat Intelligence]]) |
| [[Microsoft Security Exposure Management\|Exposure Management]] | Whole estate | Unified **attack surface, attack paths, critical assets**, Secure Score initiatives in the Defender portal | "exposure across all Defender products", "critical asset", "security initiative" |

---

## 2. Defender for Cloud (cloud resources: Azure, AWS, GCP, on-prem via Arc)

| Plan | Protects | Main job | Exam trigger → this answer |
| --- | --- | --- | --- |
| [[Microsoft Defender for Cloud]] | Multicloud and hybrid | **CNAPP**: posture (CSPM) + workload protection (CWPP) | "secure Azure, AWS and GCP from one place", "Secure Score" |
| Foundational CSPM (free) | All Azure resources | MCSB recommendations, Secure Score, asset inventory | "free", "default", "MCSB" ([[Security Posture Assessments]]) |
| **Defender CSPM** (paid) | Cloud estate | **Attack path analysis**, cloud security explorer, agentless scanning, data-aware posture, AI-SPM, DevOps posture, regulatory standards | "attack path", "prioritize by risk", "sensitive data exposure", "internet-exposed VM with a vulnerability" ([[CSPM and CWPP]]) |
| Defender for Servers **P1** | Windows / Linux VMs, Arc servers | Defender for Endpoint integration (EDR) | "EDR on servers, lowest cost" |
| Defender for Servers **P2** | Same | P1 + **JIT VM access**, **file integrity monitoring**, agentless scanning, OS baselines, **500 MB/day free** Log Analytics ingestion, DNS alerts | "JIT", "FIM", "free data ingestion", "agentless malware scan" ([[Cloud Workload Protection (CWPP)]]) |
| Defender for Containers | AKS, EKS, GKE, Arc Kubernetes, registries | **Image vulnerability** scanning, Kubernetes **runtime** threat detection, cluster posture | "scan container images", "Kubernetes runtime threat" ([[Container and Kubernetes Security]]) |
| Defender for Databases: Azure SQL / SQL on machines | SQL databases | **SQL injection**, anomalous access, brute force, vulnerability assessment | "SQL injection alert", "SQL vulnerability assessment" ([[Azure SQL Security]]) |
| Defender for Databases: open-source relational | PostgreSQL, MySQL | Brute force and anomalous access detection | "PostgreSQL brute force" |
| Defender for Databases: Cosmos DB | [[Azure Cosmos DB Security\|Cosmos DB]] | Injection, anomalous access, key extraction | "Cosmos DB suspicious access" |
| Defender for Storage | Blob, Files, Data Lake | **Malware scanning on upload**, sensitive data threat detection, unusual access (Tor, exfiltration) | "malware uploaded to blob" ([[Azure Storage Security]]) |
| Defender for App Service | [[Azure App Service]] web apps | Attacks on web apps, **dangling DNS** detection | "subdomain takeover", "App Service threat" |
| Defender for Key Vault | [[Key Vault]] | **Unusual access** to the vault (Tor, odd IP, mass secret reads) | "suspicious access to secrets". Not code scanning, which is GitHub push protection. See [[Key Vault Secrets, Keys and Certificates]]. |
| Defender for Resource Manager | **Azure control plane** (ARM: portal, CLI, API) | Suspicious **management operations**, exploitation toolkits, odd role assignments | "suspicious operations against Azure resources", "MicroBurst" |
| Defender for DNS (legacy) | Azure DNS queries | DNS tunneling, malicious domains | New subscriptions get DNS alerts through **Servers P2** |
| [[Defender for APIs]] | APIs in **API Management** | **OWASP API Top 10** runtime detection, sensitive data in APIs | "API attack", "OWASP API". Not the Defender for Cloud REST API. |
| Defender for AI Services | Azure OpenAI / [[Securing AI Services (Microsoft Foundry)\|Foundry]] | **Jailbreak / prompt injection**, data leakage, credential theft alerts | "jailbreak attempt", "AI threat protection" |
| DevOps security | GitHub, Azure DevOps, GitLab | IaC, secrets, code and dependency findings in Defender for Cloud | "code to cloud", "IaC scanning", "secrets in repos" ([[DevOps Security]]) |

---

## 3. Look-alike Traps

| Pair | Difference |
| --- | --- |
| **Defender for Cloud vs. Defender for Cloud Apps** | Cloud **resources** (VMs, storage) vs. **SaaS apps** (CASB) |
| **Defender for Cloud vs. Defender XDR** | Cloud workloads (CNAPP) vs. people, devices and email (correlation). Defender for Cloud alerts now also appear in the Defender portal. |
| **Defender for Endpoint vs. Defender for Servers** | The EDR agent vs. the Defender for Cloud plan that **licenses and deploys** it on servers (plus JIT, FIM) |
| **Defender for Identity vs. Entra ID Protection** | **On-prem** AD attacks (DC sensors) vs. **cloud** sign-in and user risk |
| **Defender for Key Vault vs. Key Vault vs. push protection** | Detects attacks on the vault vs. stores secrets vs. keeps secrets out of code |
| **Defender for APIs vs. Defender CSPM API posture vs. Defender for Cloud REST API** | Runtime threats vs. posture findings vs. the API used to automate Defender for Cloud |
| **Defender for Storage vs. Purview** | Threats and malware **in storage** vs. classifying and protecting **data** |
| **Defender EASM vs. Defender CSPM attack paths** | Outside-in (unknown internet assets) vs. inside-out (known resources, how they chain) |
| **Defender for Resource Manager vs. Azure Policy** | **Detects** suspicious ARM operations vs. **prevents** non-compliant configuration |
| **Defender XDR vs. Sentinel** | Microsoft-only XDR incidents vs. SIEM for any source, long retention, custom analytics |

---

## 4. If the Question Says… → Answer

| Question says | Answer |
| --- | --- |
| "Golden ticket", "pass-the-hash", "domain controller" | Defender for **Identity** |
| "Risky sign-in", "leaked credentials", "user risk" | Entra **ID Protection** (not Defender) |
| "Phishing email", "Safe Links" | Defender for **Office 365** |
| "Phishing simulation" | Defender for Office 365 **P2** (Attack Simulation Training) |
| "Isolate a laptop", "EDR" | Defender for **Endpoint** |
| "Shadow IT", "unsanctioned SaaS" | Defender for **Cloud Apps** |
| "JIT VM access", "file integrity monitoring" | Defender for **Servers P2** |
| "Malware uploaded to a storage account" | Defender for **Storage** |
| "Container image vulnerabilities" | Defender for **Containers** |
| "SQL injection alert" | Defender for **SQL** (Databases) |
| "Suspicious access to Key Vault secrets" | Defender for **Key Vault** |
| "Suspicious Azure management operations" | Defender for **Resource Manager** |
| "Subdomain takeover / dangling DNS" | Defender for **App Service** |
| "OWASP API Top 10" | Defender for **APIs** |
| "Jailbreak / prompt injection alerts" | Defender for **AI Services** |
| "Attack path", "cloud security explorer" | **Defender CSPM** |
| "Unknown internet-facing assets" | Defender **EASM** |
| "OT / ICS / SCADA" | Defender for **IoT** |
| "One incident across email, identity and endpoint" | Defender **XDR** |

---

## 5. Licensing in One Line

- **Defender XDR family** → Microsoft 365 licences: E5 / E5 Security include Defender for Endpoint P2, Office 365 P2, Identity and Cloud Apps. E3 gives Defender for Endpoint P1. See [[Microsoft 365 Licensing]].
- **Defender for Cloud plans** → billed on the **Azure subscription**, per resource. No Microsoft 365 licence includes them.

---

## Related

- [[Microsoft Defender]]
- [[Microsoft Defender XDR]]
- [[Microsoft Defender for Cloud]]
- [[Defender for Cloud Alerts]]
- [[Cloud Workload Protection (CWPP)]]
- [[CSPM and CWPP]]
- [[Microsoft Defender for Endpoint]]
- [[Microsoft Defender for Office 365]]
- [[Microsoft Defender for Identity]]
- [[SaaS Application Discovery and Control]]
- [[Identity Protection]]
- [[Microsoft Sentinel]]
- [[Microsoft 365 Licensing]]
- [[Architecture Decisions]]
