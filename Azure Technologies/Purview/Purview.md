---
tags:
  - sc100
type: service
domain:
  - apps-data
  - ops-identity-compliance
aliases:
  - Microsoft Purview
  - Azure Purview
---

# Microsoft Purview

> [!IMPORTANT]
> - **Purview looks after your data.** It finds sensitive data, labels it, stops it leaking, and keeps or deletes it to meet the law.
> - **Purview = data. Defender = attacks. Entra = identity. Sentinel = see everything.**
> - **Label = sticker. DLP = guard. Retention = timer. eDiscovery = evidence locker. Audit = CCTV.**
> - The words **attack, malware or compromised account** rule Purview out.
> - **Exam trap:** "Threat" words point to **Defender**, even when the data is sensitive.

![Purview solution areas overview](../../Images/Pasted%20image%2020260804155349.png)

---

## Purpose

Microsoft's unified **data governance, data security, and risk & compliance** platform for data in Microsoft 365, Azure, multicloud, on-premises and SaaS.

---

## Cheat Sheet

### Step 1: Is it Purview at all?

Look at the **noun** the question protects.

| The noun | Go to |
| --- | --- |
| Document, email, file, chat message, record, personal data | **Purview** |
| Attacker, malware, phishing, compromised account | [[Microsoft Defender XDR\|Defender]] |
| Sign-in, user risk, MFA | [[Identity Protection]] / [[Conditional Access]] |
| SaaS **app**, shadow IT | [[SaaS Application Discovery and Control\|Defender for Cloud Apps]] |
| Azure **resource**, misconfiguration | [[Microsoft Defender for Cloud]] / [[Azure Policy]] |
| Logs from everywhere | [[Microsoft Sentinel]] |

### Step 2: Which Purview solution?

| If the question says… | Answer | Remember it as |
| --- | --- | --- |
| "Classify", "encrypt the document", "protection travels with the file" | [[Sensitivity Labels]] | Sticker on the file |
| "Stop users sharing / emailing / uploading" | [[Purview Data Loss Prevention\|DLP]] | Guard at the door |
| "Copy to USB", "print", "clipboard" | [[Purview Data Loss Prevention\|Endpoint DLP]] | Guard on the laptop |
| "Departing employee", "resignation", "HR signals" | [[Insider Risk Management]] | Good employee gone bad |
| "Stricter DLP only for risky users" | [[Insider Risk Management\|Adaptive Protection]] | Risk score tightens the guard |
| "Litigation", "legal hold", "custodian", "export evidence" | [[eDiscovery]] | Evidence locker |
| "Who opened / shared / deleted the file?" | [[Purview Audit\|Audit]] | CCTV |
| "Keep 7 years, then delete" | Data Lifecycle Management | Timer |
| "Immutable record", "file plan", "disposition review" | Records Management | Locked filing cabinet |
| "GDPR / ISO / HIPAA score", "improvement actions" | [[Purview Compliance Manager\|Compliance Manager]] | Scorecard |
| "Harassment", "offensive language", "regulated chat" | Communication Compliance | HR reads flagged chats |
| "Research and trading teams must not talk" | Information Barriers | Wall between people |
| "Approve a Microsoft engineer's access" | Customer Lockbox | Microsoft knocks first |
| "Scan data sources", "glossary", "lineage" | Data Map + Unified Catalog | Google Maps for data |
| "Copilot oversharing", "where is our sensitive data exposed?" | [[Data Security Posture Management (DSPM)\|DSPM]] | Secure Score for data |
| "Encrypted email to Gmail" | [[Microsoft Purview Message Encryption\|Message Encryption]] | Sealed envelope |
| "Microsoft must never be able to decrypt" | [[Double Key Encryption (DKE)\|DKE]] | Two keys, you hold one |
| "We manage the keys for Microsoft 365 data at rest" | [[Microsoft 365 Customer Key\|Customer Key]] | Your root key, features still work |

### Step 3: Check the prerequisite or number

| Solution | Know this |
| --- | --- |
| **Sensitivity label** | Must be **published** with a label policy. A label without encryption or DLP is only a tag |
| **Endpoint DLP** | Device must be **onboarded** first (same onboarding as Defender for Endpoint) |
| **Message Encryption** | **Azure RMS** must be active first |
| **Data Map** | On-premises source → **self-hosted integration runtime**. Azure source → **managed identity** |
| **Data Map permissions** | **Collections**, not Azure RBAC |
| **Audit** | Standard **180 days**. Premium **1 year**, up to **10 years** with an add-on |
| **Insider Risk** | User names are **pseudonymized** by default. A case can be escalated to **eDiscovery** |
| **DKE** | Breaks Copilot, search and co-authoring, so use it for a small top-secret set only |
| **Licence** | Manual labels and basic DLP = **E3**. Auto-labeling, Insider Risk, Endpoint DLP, premium eDiscovery and Audit = **E5** or **Purview Suite**. The Azure data catalog also has a free version. See [[Free vs Premium]] and [[Licenses and Tiers]] |

### The pairs that get swapped

| Pair | One-line split |
| --- | --- |
| Sensitivity label vs. retention label | **Protect** it vs. **keep or delete** it |
| Label vs. DLP | **Says** it's secret vs. **acts** on it |
| DLP vs. Insider Risk | One **action**, right now vs. one **person**, over time |
| DLP vs. Information Barriers | Wall around **data** vs. wall between **people** |
| DLP vs. Communication Compliance | **Sensitive data** in a message vs. **bad conduct** in a message |
| eDiscovery vs. Audit | Finds **content** vs. finds **actions** |
| eDiscovery hold vs. Records Management | **A court case** vs. **a planned schedule** |
| Insider Risk vs. Defender for Cloud Apps | **Real employee** misusing data vs. **stolen account** |
| Compliance Manager vs. Defender for Cloud compliance | **Process and people** controls vs. **Azure resource settings** |

---

## Pages in the Purview Folder

| Page | Covers |
| --- | --- |
| [[Sensitivity Labels]] | Label scopes, protection, publishing |
| [[Purview Data Loss Prevention]] | Policy parts, block with override, endpoint DLP |
| [[Insider Risk Management]] | Risky behaviour by trusted people, Adaptive Protection |
| [[eDiscovery]] | Case, hold, review set, export |
| [[Purview Audit]] | Standard vs. Premium, retention |
| [[Purview Compliance Manager]] | Templates, assessments, score |
| [[Microsoft Purview Message Encryption]] | Encrypted email to anyone |
| [[Double Key Encryption (DKE)]] | Content Microsoft can't decrypt |
| [[Microsoft 365 Customer Key]] | Your root keys for Microsoft 365 at rest |
| [[Priva]] | Privacy sibling: personal data handled badly |

Related concept notes stay in `05 Data`: [[Data Classification and Protection]] and [[Data Security Posture Management (DSPM)]]. Retention practice: [[Lab 08 - Retention Policies]].

---

## The Formal Definition

- Microsoft Purview is a family of solutions in one portal (`purview.microsoft.com`) with **three solution areas**:
  1. **Data Governance**: Data Map, Unified Catalog, lineage. *"What data do we have and what does it mean?"*
  2. **Data Security**: Information Protection, DLP, [[Insider Risk Management]], DSPM, Data Security Investigations. *"Is the data protected, and is anyone misusing it?"*
  3. **Risk & Compliance**: Audit, eDiscovery, Compliance Manager, Data Lifecycle Management, Records Management, Communication Compliance, Information Barriers. *"Can we prove we meet our legal and regulatory obligations?"*
- One **classification engine** sits underneath all three: Sensitive Information Types (SITs), trainable classifiers, EDM and fingerprints. You define it once and every Purview solution (plus Defender for Cloud Apps and Defender for Cloud) recognizes it.
- It used to be three separate products with old names: Azure Purview + Microsoft 365 compliance center + Azure Information Protection (see [Old names](#old-names-the-exam-may-still-use)).
- [[Priva]] sits beside Purview as the **privacy** sibling. It flags risky handling of **personal data** (Privacy Risk Management). Its Subject Rights Requests product retired on 9 May 2026.

### Memory hook: Microsoft's four verbs

| Verb | Purview answer |
| --- | --- |
| **Know** your data | Data Map, classification (SITs, classifiers), Content/Activity Explorer, DSPM |
| **Protect** your data | Sensitivity labels, encryption (Azure RMS), Message Encryption, DKE |
| **Prevent** data loss | DLP, [[Purview Data Loss Prevention\|Endpoint DLP]], Insider Risk Management, Adaptive Protection |
| **Govern** your data | Retention, Records Management, eDiscovery, Audit, Compliance Manager |

---

## Every Purview Solution: What It Is and How to Remember It

### 1. Data Governance

| Solution | What it does | Remember it as |
| --- | --- | --- |
| **Data Map** | Scans and classifies data sources (Azure, AWS S3, on-prem SQL, SaaS) into a metadata map | "Google Maps for your data estate" |
| **Unified Catalog** | Business-friendly search over the Data Map: glossary, data products, data quality | "Library catalog: find data, understand what it means" |
| **Data Lineage** | Shows how data flows and transforms (Data Factory → Synapse → Power BI) | "Family tree of a dataset" |
| **Collections / domains** | Purview's **own** permission hierarchy for who can scan or browse metadata | "Purview RBAC, NOT Azure RBAC" |
| **Self-hosted integration runtime (SHIR)** | Agent installed on a machine that can reach on-prem/private sources so Data Map can scan them | "On-prem source = install SHIR" |

### 2. Data Security

| Solution | What it does | Remember it as |
| --- | --- | --- |
| **Information Protection** (sensitivity labels) | Classifies content and can encrypt, mark (watermark/header) and restrict it. Protection travels with the file | "A sticker that follows the file everywhere" |
| **Data Loss Prevention (DLP)** | Policies that detect sensitive content and **block / warn / audit** sharing in Exchange, SharePoint, OneDrive, Teams, devices, on-prem and non-Microsoft cloud apps | "A security guard at the exit door" |
| **Endpoint DLP** | DLP on the device: USB copy, print, clipboard, upload to browser. Device must be **onboarded to [[Microsoft Defender for Endpoint\|Defender for Endpoint]]** | "DLP on the laptop" |
| **Insider Risk Management** | Correlates **trusted users'** activity (mass download, copy to USB, sharing) with HR signals (resignation date) to flag data theft or leaks. Pseudonymized by default | "Watches **employees** handling data, NOT hackers" |
| **Adaptive Protection** | Raises DLP strictness automatically for users with a high Insider Risk score | "Insider Risk score → tighter DLP for that user" |
| **DSPM** | Posture view: where sensitive data is, how exposed it is, AI/Copilot oversharing risk; recommends policies | "Secure Score, but for data" |
| **Data Security Investigations** | AI-assisted investigation of **which data** was affected after an incident or leak | "After the breach: what data was in it?" |
| **Information Protection scanner** | Discovers and labels files on **on-prem** file shares and SharePoint Server | "Labels for on-prem files" |
| **Message Encryption (OME)** | Encrypted email any recipient can read (Gmail, Yahoo!). Needs **Azure RMS** active first | "Encrypted email to anyone" |
| **Double Key Encryption (DKE)** | Second customer-held key, so **Microsoft can never decrypt**. Breaks Copilot, search and co-authoring | "Top-secret 5% only" |

### 3. Risk & Compliance

| Solution | What it does | Remember it as |
| --- | --- | --- |
| **Audit** (Standard / Premium) | Searchable log of user/admin activity across M365. Premium = longer retention + more events | "CCTV recording of who did what" |
| **eDiscovery** / **Premium eDiscovery** | Find, **hold** and export content for **litigation / investigations**. Premium = review sets, analytics, predictive coding (E5) | "Lawyer's evidence locker" |
| **Compliance Manager** | Regulatory templates → assessments → improvement actions → **compliance score** | "Exam scorecard for GDPR/ISO/HIPAA" |
| **Data Lifecycle Management** | Retention policies/labels: **keep for X years, then delete** | "Keep it / bin it on a timer" |
| **Records Management** | Declare content an immutable **record**, file plan, disposition review | "Locked filing cabinet" |
| **Communication Compliance** | Detects inappropriate, harassing or regulatory-violating **messages** (Teams, Exchange, Viva Engage, Copilot) | "HR/compliance reading flagged chats" |
| **Information Barriers** | **Blocks** communication/collaboration between groups (e.g., research vs. investment banking) | "Ethical wall / Chinese wall" |
| **Customer Lockbox** | You approve or deny a **Microsoft engineer's** access to your content during support | "Microsoft must knock first" |
| **Privileged Access Management (M365)** | Just-in-time approval for **Exchange Online** admin tasks | Not Entra [[PIM]] (that's for roles) |

---

## Architecture

```mermaid
flowchart TD
    Sources["Data sources<br/>(M365, Azure, AWS/GCP, on-prem, SaaS)"] -->|"scan (managed identity / SHIR)"| DataMap["Data Map"]
    DataMap --> Catalog["Unified Catalog + Lineage"]
    Class["Classification engine<br/>(SITs, trainable classifiers, EDM)"] --- DataMap
    Class --> Labels["Sensitivity labels<br/>(Azure RMS encryption)"]
    Class --> DLP["DLP / Endpoint DLP"]
    Class --> DSPM["DSPM<br/>(posture, AI oversharing)"]
    IRM["Insider Risk Management"] -->|"risk score"| AP["Adaptive Protection"] --> DLP
    IRM -->|"escalate case"| ED["eDiscovery (Premium)"]
    DLP -->|"alerts"| XDR["Defender XDR / Sentinel<br/>(incidents)"]
    IRM -->|"alerts"| XDR
    Compliance["Audit · Compliance Manager ·<br/>Retention · Records · Comm. Compliance"]
```

- **Purview feeds Defender, not the other way round.** DLP and Insider Risk alerts surface as incidents in [[Microsoft Defender XDR]] and [[Microsoft Sentinel]]. Purview says *"this data is sensitive"*; Defender says *"this is an attack"*.
- [[SaaS Application Discovery and Control|Defender for Cloud Apps]] **reuses Purview labels and DLP** to protect files inside non-Microsoft SaaS apps.
- [[Microsoft Defender for Cloud]] reuses the Purview classification engine for **sensitive data discovery** in Azure storage and databases (Defender CSPM plan). See [[Data Security Posture Management (DSPM)]].

---

## Why Architects Choose It

- **One taxonomy for the whole estate:** define sensitivity labels and SITs once, enforce them in M365, devices, on-prem, Azure data and SaaS apps.
- **Protection follows the data**, not the network. Labels encrypt the file itself, which fits [[Zero Trust]] "assume breach" when files leave the tenant.
- Turns regulations into **measurable controls**: a Compliance Manager score plus retention, audit and eDiscovery evidence.
- Covers the **insider** half of data risk (departing employees, careless sharing), which perimeter and threat tools don't model.
- Governance (catalog, lineage) shows how far sensitive data has **spread**, the input for scoping protection.

---

## When to Use

- The requirement is about **data**: finding it, labelling it, stopping it leaking, keeping it, or proving how it's handled.
- The data sits in Microsoft 365, on devices, on-premises, in Azure or in other clouds, and needs **one set of labels and rules**.
- The risk is a **person with valid access**, not an attacker.
- Match the exact requirement to a solution in the [Cheat Sheet](#cheat-sheet).

---

## When NOT to Use (Purview Is the WRONG Answer)

| If the question says… | The answer is… | Why not Purview |
| --- | --- | --- |
| Discover **SaaS apps / shadow IT** in use, app risk score, uploaded firewall logs | **Defender for Cloud Apps**: Cloud Discovery ([[SaaS Application Discovery and Control]]) | Purview discovers **data**, not **apps** |
| **Threat behaviour**, anomalous activity, impossible travel, mass download by a **compromised** account, ransomware activity in cloud apps | **Defender for Cloud Apps** anomaly detection / [[Microsoft Defender XDR]] | Purview has no attacker/threat analytics |
| Malware, phishing, Safe Links/Attachments | [[Microsoft Defender for Office 365\|Defender for Office 365]] ([[Securing Microsoft 365]]) | Not a threat-protection product |
| EDR, device attacks, device discovery | Defender for Endpoint ([[Securing Server and Client Endpoints]]) | |
| Pass-the-hash, Kerberoasting, on-prem AD attacks | [[Microsoft Defender for Identity]] | |
| Risky sign-ins, leaked credentials, user risk | [[Identity Protection]] | Identity risk ≠ data risk |
| SIEM, correlate logs, hunting, SOAR | [[Microsoft Sentinel]] | Purview doesn't correlate security events |
| Cloud **resource** misconfiguration, Secure Score, workload protection | [[Microsoft Defender for Cloud]] | Purview scores data and compliance, not resource config |
| Unknown internet-facing assets | [[External Attack Surface Management (EASM)]] | |
| Enforce/deny Azure resource configuration | [[Azure Policy]] | |
| An individual asks for a copy of, or deletion of, **their** personal data (DSAR) | [[eDiscovery]] (older questions: [[Priva]] Subject Rights Requests) | SRR retired 9 May 2026. Learn's request guide now uses eDiscovery search |
| Who can **sign in** / MFA / device compliance at sign-in | [[Conditional Access]] | |
| Manage keys for **Azure** resources (storage, SQL TDE) | [[Key Vault]] CMK | Purview labels/Customer Key cover M365 content |

---

## The Two Traps That Cost Marks

### Trap 1: "Discovery". Discover WHAT?

| Discovering… | Service |
| --- | --- |
| **Sensitive data** (SSNs, PII, credit cards) in M365 / on-prem / multicloud | **Purview** (classification, DSPM, Data Map, IP scanner) |
| Sensitive data inside **Azure storage/databases**, tied to attack paths | **Defender for Cloud** (Defender CSPM, sensitive data discovery) |
| **SaaS apps** people use (shadow IT) | **Defender for Cloud Apps**: Cloud Discovery |
| **Unmanaged devices** on the network | **Defender for Endpoint**: device discovery |
| **OT/IoT devices** | **Defender for IoT** ([[OT and ICS Security]]) |
| **Internet-facing assets** you didn't know you owned | **Defender EASM** |
| **Evidence** for a lawsuit | **Purview eDiscovery** (discovery in the legal sense) |

### Trap 2: "Behaviour". Whose behaviour?

| Behaviour of… | Service | Typical wording |
| --- | --- | --- |
| A **trusted employee** misusing data | **Purview Insider Risk Management** | departing user, resignation, HR connector, data theft, leak by risky user |
| An employee's **messages** | **Purview Communication Compliance** | harassment, offensive language, regulatory chat monitoring |
| **Accounts/sessions in cloud apps**, looking for attacks | **Defender for Cloud Apps** anomaly detection (UEBA) | impossible travel, infrequent country, ransomware activity, **threat behaviour** |
| **Sign-ins** | **Entra ID Protection** | risky sign-in, leaked credentials, user risk |
| **On-prem AD** identities | **Defender for Identity** | lateral movement, pass-the-ticket |
| **All entities across all log sources** | **Sentinel UEBA** | behaviour analytics, entity pages, investigation and hunting |

> **Your missed question:** *"discovery + threat behaviour analysis"* = **Defender for Cloud Apps** (Cloud Discovery + anomaly/threat detection). Purview Insider Risk looks at behaviour too, but only **employees' handling of data**. It does no **threat** analysis and no **app** discovery. The word **threat** rules Purview out.

---

## Exam Tips

- "Label exists but data still leaks" → **DLP is missing**.
- **Legal hold for litigation** → eDiscovery hold, **not** Records Management.
- **Message Encryption first step** → make sure **Azure RMS is active**. SCEP is a distractor.
- **Insider Risk case → formal legal case** → escalate to **eDiscovery (Premium)**.
- **Compliance Manager** scores process/attestation controls across M365 + multicloud. **Defender for Cloud Regulatory Compliance** scores Azure resource configuration.
- "Content search", "eDiscovery (Standard)" and "Advanced eDiscovery" are **retired names**. See [[eDiscovery]].

---

## AZ-500 Overlap

- AZ-500 covers Azure infrastructure security: [[Key Vault]], TDE, storage encryption, Defender for Cloud. Purview barely appears.
- What you already know: encryption at rest, CMK vs. Microsoft-managed keys, RBAC, [[Managed Identities|managed identities]] (used by Data Map scanning).
- Treat almost all of Purview as **new** for SC-100.

---

## What's New in SC-100

- **Design the data protection strategy**: discover → classify → protect → prevent loss → govern, as one connected design.
- Choose the **right Purview solution per requirement**. Most exam questions are "which solution" questions.
- Separate **data risk** (Purview) from **threat risk** (Defender) and **identity risk** (Entra).
- Know the **integration points**: Purview labels in Defender for Cloud Apps, DLP/IRM alerts in Defender XDR, Purview classification in Defender for Cloud DSPM.
- **AI/Copilot data security**: DSPM AI observability, oversharing assessments, labels honoured by Copilot. See [[AI and Copilot Security Architecture]].
- Map **regulations to controls** with Compliance Manager, not just quoting the regulation.

---

## Common Exam Confusion

The short pairs (label vs. DLP, eDiscovery vs. Audit and so on) are in the [Cheat Sheet](#cheat-sheet). These need more detail:

| Compare | Difference |
| --- | --- |
| **Purview vs. Defender for Cloud Apps** | Purview = **data** (classify, label, DLP). Defender for Cloud Apps = **apps and threats** (shadow IT discovery, session control, anomaly detection). MDA *uses* Purview labels/DLP inside SaaS apps. |
| **Purview Insider Risk vs. Defender for Cloud Apps anomaly detection** | Insider Risk: a **legitimate employee** misusing data (intent: theft/leak; HR signals). MDA anomaly: a **compromised or malicious session** (impossible travel, ransomware). Threat → MDA. |
| **Purview Insider Risk vs. Sentinel UEBA** | Insider Risk: data-centric, built-in policy templates, privacy by design. Sentinel UEBA: entity behaviour baselines across all SIEM data, for SOC hunting and investigation. |
| **Purview vs. Defender XDR** | Purview raises data alerts (DLP, IRM). Defender XDR correlates attacks into incidents and can include those Purview alerts. |
| **Purview vs. Defender for Cloud** | Purview: data governance/security/compliance. Defender for Cloud: cloud **resource** posture (CSPM) and workload threat protection (CWPP). |
| **Purview DSPM vs. Defender for Cloud data-aware posture** | Purview DSPM: M365/Fabric/SaaS data estate, AI oversharing. Defender for Cloud: sensitive data in Azure/AWS/GCP data stores, tied to attack paths. See [[Data Security Posture Management (DSPM)]]. |
| **Purview Compliance Manager vs. Defender for Cloud Regulatory Compliance** | Process/attestation controls, M365 + multicloud vs. technical resource configuration against MCSB/ISO. See [[Purview Compliance Manager]]. |
| **Purview vs. Priva** | Organizational compliance vs. **personal data risk** (overexposure, transfers, minimization). See [[Priva]]. |
| **Purview vs. Azure Policy** | Purview governs **data content**. [[Azure Policy]] governs **resource configuration**. |
| **OME vs. sensitivity label encryption** | Both use Azure RMS. OME is email-only and rule-driven. Labels cover files, emails, meetings and sites. See [[Microsoft Purview Message Encryption]]. |
| **DKE vs. Customer Key** | DKE: Microsoft can't decrypt, features break. Customer Key: you own M365 at-rest root keys, features work. See [[Double Key Encryption (DKE)]]. |
| **Customer Lockbox vs. M365 Privileged Access Management vs. Entra PIM** | Approve **Microsoft support** access vs. JIT approval for **Exchange tasks** vs. JIT elevation of **directory/Azure roles**. |
| **Collections vs. Azure RBAC** | Purview metadata permissions vs. permissions on the Azure resource itself. |
| **Managed identity scan vs. SHIR** | Azure-native sources vs. on-prem/private-network sources. |

---

## Old Names the Exam May Still Use

| Old name | Current name |
| --- | --- |
| Azure Purview | Purview Data Map / Unified Catalog |
| Azure Information Protection (AIP), Microsoft Information Protection (MIP) | Purview Information Protection |
| AIP unified labeling scanner | Information Protection scanner |
| Microsoft 365 compliance center (compliance.microsoft.com) | Microsoft Purview portal (purview.microsoft.com) |
| Advanced eDiscovery / eDiscovery (Premium) | Premium eDiscovery |
| Core eDiscovery, Content Search | eDiscovery |
| Advanced Audit | [[Purview Audit\|Audit (Premium)]] |
| Office 365 Message Encryption (OME) | Purview Message Encryption |
| DSPM for AI (classic) | DSPM (AI observability) |

---

## Keywords

- Sensitive information type, trainable classifier, exact data match (EDM), auto-labeling, sensitivity label
- Data loss prevention, policy tip, block external sharing, copy to USB
- Azure RMS, Do Not Forward, encrypted email
- Departing employee, HR connector, data theft, Adaptive Protection
- Retain, delete, disposition, file plan, immutable record
- Litigation, legal hold, custodian, review set
- Compliance score, improvement action, assessment, regulatory template
- Communication Compliance, Information Barriers, ethical wall, Customer Lockbox
- Data Map, Unified Catalog, collection, lineage, business glossary, self-hosted integration runtime
- Copilot oversharing, DSPM

---

## Related Services

- [[Data Classification and Protection]]: discovery → classification → handling → encryption mechanics
- [[Sensitivity Labels]]: label vs. label policy, scopes, publishing
- [[Data Security Posture Management (DSPM)]]
- [[Microsoft Purview Message Encryption]] · [[Mail Flow Rules]]
- [[Double Key Encryption (DKE)]] · [[Microsoft 365 Customer Key]]
- [[Compliance and Privacy]] · [[Purview Compliance Manager]] · [[eDiscovery]] · [[Priva]]
- [[SaaS Application Discovery and Control]]: Defender for Cloud Apps, the "discovery + threat" answer
- [[Microsoft Defender]] · [[Microsoft Defender XDR]] · [[Microsoft Defender for Cloud]] · [[Microsoft Sentinel]]
- [[Identity Protection]] · [[Microsoft Defender for Identity]]
- [[AI and Copilot Security Architecture]] · [[Microsoft Security Copilot]]
- [[Azure Synapse Analytics]] · [[Key Vault]] · [[Zero Trust]]
- [[Microsoft 365 Licensing]] · [[Licenses and Tiers]] · [[Securing Microsoft 365]]
- [[Exam Objectives]] · [[Architecture Decisions]]

---

## References

- [Microsoft Purview overview](https://learn.microsoft.com/en-us/purview/purview): Microsoft Learn
- [Microsoft Purview Data Map](https://learn.microsoft.com/en-us/purview/data-map): Microsoft Learn
- [Microsoft Purview Unified Catalog](https://learn.microsoft.com/en-us/purview/unified-catalog): Microsoft Learn
- [Learn about Insider Risk Management](https://learn.microsoft.com/en-us/purview/insider-risk-management): Microsoft Learn
- [Learn about Communication Compliance](https://learn.microsoft.com/en-us/purview/communication-compliance): Microsoft Learn
- [Learn about Information Barriers](https://learn.microsoft.com/en-us/purview/information-barriers): Microsoft Learn
- [Defender for Cloud Apps overview](https://learn.microsoft.com/en-us/defender-cloud-apps/what-is-defender-for-cloud-apps): Microsoft Learn
- https://aka.ms/purview
