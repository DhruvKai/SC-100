---
tags:
  - sc100
type: cheat-sheet
domain:
  - infrastructure
---
# Microsoft Defender (Family Overview)

> [!IMPORTANT]
> - **Defender is a family name.** The word after it tells you what it protects.
> - **Endpoint** = devices. **Office 365** = email. **Identity** = on-premises AD. **Cloud Apps** = SaaS. **Cloud** = Azure, AWS and GCP resources. **IoT** = factories and smart devices.
> - **Defender XDR** joins their alerts into one story.
> - **Exam trap:** **Defender for Cloud isn't Defender for Cloud Apps.** One protects Azure resources, the other watches SaaS apps.

Umbrella brand for Microsoft's threat protection products. This page helps you pick the product. For every product and plan on one line each, see [[Defender Cheat Sheet]].

---

## Cheat Sheet

### Step 1: What is being protected?

| Protecting… | Product | Main job | Giveaway words |
| --- | --- | --- | --- |
| **Laptops and phones** (servers through Defender for Servers) | [[Microsoft Defender for Endpoint\|Defender for Endpoint]] | Finds and stops attacks on devices (EDR) | "EDR", "isolate the device", "ASR rules" |
| **Email, Teams, files** | [[Microsoft Defender for Office 365\|Defender for Office 365]] | Stops phishing, bad links and attachments | "Safe Links", "phishing", "impersonation" |
| **On-premises Active Directory** | [[Microsoft Defender for Identity\|Defender for Identity]] | Sensors on domain controllers spot identity attacks | "Pass-the-hash", "golden ticket", "domain controller" |
| **SaaS apps** | [[SaaS Application Discovery and Control\|Defender for Cloud Apps]] | Finds and controls cloud apps (CASB) | "Shadow IT", "session control", "impossible travel" |
| **All four above, together** | [[Microsoft Defender XDR]] | Joins their alerts into one incident, and can stop an attack by itself | "One incident across email and endpoint", "attack disruption" |
| **Azure, AWS and GCP resources** | [[Microsoft Defender for Cloud]] | Finds weak settings ([[Security Posture Assessments\|CSPM]]) and protects workloads ([[Cloud Workload Protection (CWPP)\|CWPP]]) | "Secure Score", "multicloud", "attack path" |
| **Factories, smart devices** | Defender for IoT ([[OT and ICS Security]]) | Finds devices and threats without installing agents | "OT", "PLC", "SCADA" |
| **Internet assets you forgot about** | [[External Attack Surface Management (EASM)\|Defender EASM]] | Looks at you from the outside, as an attacker would | "Unknown internet-facing assets" |
| **Weak points across everything** | [[Microsoft Security Exposure Management\|Exposure Management]] | Attack paths and critical assets in one view | "Critical assets", "security initiatives" |

### Step 2: Cloud resource? Which Defender for Cloud plan?

| If the question says… | Plan |
| --- | --- |
| "JIT VM access", "file integrity monitoring" | **Servers Plan 2** |
| "EDR on servers, lowest cost" | **Servers Plan 1** |
| "Malware uploaded to blob storage" | **Storage** ([[Azure Storage Security]]) |
| "SQL injection alert" | **Databases** ([[Azure SQL Security]], [[Azure Cosmos DB Security\|Cosmos DB]]) |
| "Container image scan", "Kubernetes threats" | **Containers** ([[Container and Kubernetes Security]]) |
| "Suspicious access to secrets" | **Key Vault** |
| "Suspicious Azure management operations" | **Resource Manager** |
| "Dangling DNS", "subdomain takeover" | **App Service** |
| "OWASP API Top 10" | **[[Defender for APIs\|APIs]]** |
| "Jailbreak", "prompt injection" | **AI Services** |
| "Attack path analysis", "agentless scanning" | **Defender CSPM** (paid) |
| "Free", "MCSB recommendations", "Secure Score" | **Foundational CSPM** (free) |

### Step 3: Plan 1 or Plan 2?

| Product | Plan 1 | Plan 2 adds |
| --- | --- | --- |
| Defender for Endpoint | **Prevent**: antivirus, ASR rules, manual isolation | **Detect and hunt**: EDR, automated investigation, vulnerability management |
| Defender for Office 365 | **Block**: Safe Links, Safe Attachments | **Investigate and train**: Threat Explorer, automated investigation, [[Attack Simulation Training]] |
| Defender for Servers | **EDR** on servers | JIT, file integrity monitoring, agentless scanning, 500 MB a day of free log data |

### How they fit together

```
Endpoint + Office 365 + Identity + Cloud Apps  → Defender XDR (one incident)
Defender for Cloud alerts                      → Defender XDR as well
Defender XDR + firewalls, AWS, other vendors   → Sentinel
```

### It isn't Defender when…

| The question says… | Answer |
| --- | --- |
| Risky sign-in, leaked credentials, user risk | [[Identity Protection]] |
| Label, DLP, retention, legal hold | [[Purview]] |
| **Prevent** a wrong Azure setting | [[Azure Policy]] |
| Logs from firewalls and other vendors, long retention | [[Microsoft Sentinel]] |
| Filter web requests for SQL injection | [[Azure Web Application Firewall]] |
| Compliance policy or settings on devices | [[Intune]] |

### Names that get swapped

| Pair | Split |
| --- | --- |
| Defender for **Cloud** vs. Defender for **Cloud Apps** | Azure/AWS/GCP **resources** vs. **SaaS apps** |
| Defender for **Cloud** vs. Defender **XDR** | Cloud workloads vs. people, devices and email |
| Defender for **Identity** vs. Entra **ID Protection** | **On-premises** AD vs. **cloud** sign-ins |
| Defender for **Endpoint** vs. Defender for **Servers** | The agent vs. the Azure plan that licenses it on servers |
| Defender **EASM** vs. Defender **CSPM** | From outside, unknown assets vs. from inside, known resources |

### Who pays how?

- **Endpoint, Office 365, Identity, Cloud Apps** → per **user**, Microsoft 365 **E5** or the Defender Suite add-on.
- **Defender for Cloud plans** → per **resource**, on the Azure bill. E5 never includes them.
- Details: [[Licenses and Tiers]] and [[Services and Cost]].

---

## Diagrams

![Defender product map overview](../../Images/Pasted%20image%2020260804162451.png)

![Defender XDR signal correlation](../../Images/Pasted%20image%2020260804162621.png)

---

## Key Facts

- Defender for Cloud is the CSPM/CWPP layer; the workload-specific plans within it (Containers, Databases, Storage, etc.) are enabled per-resource-type.
- Defender XDR does not replace the individual products — it's the correlation/incident layer sitting above them.
- Most Defender products flow their alerts into [[Microsoft Sentinel]] for SIEM-level correlation with everything else — and Sentinel itself now renders inside this same Defender portal rather than a separate console (see [[Microsoft Sentinel]]'s Convergence section).

## Exam Notes

- **Defender for Cloud vs. Azure Policy**: Defender for Cloud evaluates and scores posture (incl. via MCSB); Azure Policy enforces/denies configuration — Defender for Cloud can use Azure Policy under the hood for its assessments. In fact, **Azure Policy drives Secure Score**: full mechanics in [[Azure Policy]].
- CSPM lives in [[Security Posture Assessments]], CWPP in [[Cloud Workload Protection (CWPP)]], and how they combine in [[CSPM and CWPP]].


## Related

- [[Defender for Cloud vs Defender for Endpoint]] — side by side, including SQL and web filtering
- [[Microsoft Sentinel]]
- [[Defender Cheat Sheet]]
- [[Defender for Cloud Alerts]]
- [[Microsoft Defender for Cloud]]
- [[Microsoft Defender XDR]]
- [[Microsoft Defender for Identity]]
- [[Security Posture Assessments]]
- [[Cloud Workload Protection (CWPP)]]
- [[Securing Server and Client Endpoints]]
- [[Licenses and Tiers]]
- [[Purview]] — data, where Defender covers attacks
- [[Zero Trust]]
- [[Exam Objectives]]

## References

- [Microsoft Defender XDR documentation](https://aka.ms/xdr) — Microsoft Learn
