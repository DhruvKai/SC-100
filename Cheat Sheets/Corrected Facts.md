---
tags:
  - sc100
type: cheat-sheet
aliases:
  - Corrections
  - Notes that were wrong
---

# Corrected Facts

> [!IMPORTANT]
> - These notes were wrong or out of date and are now fixed. If you studied them before **4 December 2026**, relearn the right-hand column. The Identity Protection and workspace manager rows were added on **28 December 2026**, the backup, NSG and GitHub rows on **1 January 2027**, and the Purview Audit row on **2 January 2027**.
> - **Section 1** was wrong. **Section 2** was right once, but Microsoft changed it. **Section 3** was never backed by Microsoft Learn.
> - For section 2, learn the old name as well. Older practice questions still use it.
> - **Exam trap:** an old product name in an option isn't automatically wrong. Check whether the **other** options are from the same period.

Each fix was checked against Microsoft Learn. The linked note has the detail and the sources. Small wording fixes aren't listed: see [[What's New]].

---

## The Ten to Relearn First

| # | Don't say | Say |
| --- | --- | --- |
| 1 | EDR on servers needs Defender for Servers Plan 2 | EDR is in **both** plans. Plan 2 adds **agentless scanning, JIT, file integrity monitoring** |
| 2 | Key Vault Premium is FIPS 140-2 Level 2 | New Premium keys are **FIPS 140-3 Level 3**. Pick Managed HSM for **single tenancy** and **sole control** |
| 3 | RaMP is one plan with 30/90-day stages | **Two** RaMPs, and neither has those stages: Zero Trust (access, data governance, SecOps) and privileged access (11 steps) |
| 4 | The Local management group is for data residency | **Local** = workloads on **Azure Local** clusters |
| 5 | SAF has three components | **Four**: business scenarios, security disciplines, technologies, technical solutions |
| 6 | The customer fully owns the application in PaaS | Applications are **shared** in PaaS and in SaaS. Identities are **always** the customer's |
| 7 | Access reviews and access packages need Entra ID Governance | The standard versions are in **P2**. **Lifecycle Workflows** need Entra ID Governance |
| 8 | Credential Guard requires a TPM | It requires **VBS and Secure Boot**. A TPM is **recommended** |
| 9 | Contributor on the Resource Guard is fine for the backup admin | **Backup MUA Operator**, just-in-time. **Never Contributor**: it can delete the guard |
| 10 | Atypical travel is an offline detection | **Atypical** travel is **real-time**. **Impossible** travel is **offline** |

---

## 1. Was Wrong

### Strategy and frameworks

| Note | It said | Correct |
| --- | --- | --- |
| [[Azure Well-Architected Framework (WAF)]] | SE:08 secrets, SE:09 monitoring, SE:10 incident response, SE:12 governance | **SE:08 hardening, SE:09 secrets, SE:10 monitoring, SE:12 incident response** |
| [[Azure Landing Zones]] | Local = data residency | Local = **Azure Local** clusters. For residency, use a location-based management group structure with policies that restrict regions |
| [[Azure Landing Zones]] | Corp = reachable only from inside, Online = public | Corp = **needs the corporate network** through the hub. Online = **may need direct internet access**, or needs no virtual network |
| [[Security Adoption Framework (SAF)]] | Three components, ending in "technology pillars" | **Four**: technologies and technical solutions are separate |
| [[Rapid Modernization Plan (RaMP)]] | Privileged access is staged 30 days, 90 days, beyond | **11 ordered steps**: emergency accounts, then PIM, and admin workstations last |
| [[Shared Responsibility Model]] | Applications: customer in PaaS, Microsoft in SaaS | **Shared** in both |
| [[Shared Responsibility Model]] | Client devices always the customer's. Identity shared in SaaS | Client devices are **shared in SaaS**. Identities are the **customer's everywhere** |
| [[Threat Intelligence]] | The matching analytics rule needs the premium Defender Threat Intelligence license | The rule is **free** |

### Identity

| Note | It said | Correct |
| --- | --- | --- |
| [[Identity Protection]] | Atypical travel is calculated offline | **Real-time**, so Conditional Access can stop the sign-in. **Impossible travel** is the offline one |
| [[Identity Protection]] | "Malware-linked IP address" is a sign-in risk detection | It isn't in Learn's current list. Say **anonymous IP address** or **malicious IP address** |
| [[Entra ID]] | Entitlement management and tenant-wide access reviews need the Governance add-on | Standard versions are in **P2**. Governance adds **Lifecycle Workflows** and advanced features |
| [[Microsoft Defender for Identity]] | Every sensor should use a gMSA | **v2.x** sensor: gMSA. **v3.x** sensor: **LocalSystem**, with no account to create |

### Infrastructure and posture

| Note | It said | Correct |
| --- | --- | --- |
| [[Cloud Workload Protection (CWPP)]], [[Microsoft Defender for Cloud]] | EDR comes only with Defender for Servers Plan 2 | EDR is in **Plan 1 and Plan 2** |
| [[Azure Security Logging]] | Defender for Servers Plan 2 installs the Azure Monitor Agent and its data collection rule | It uses the **Defender for Endpoint agent plus agentless scanning** |
| [[Secure Score Mechanics]] | Control scores are rounded down to whole numbers | Scores are **decimals** |
| [[Secure Score Mechanics]] | Auditing and logging is worth 4 points | **1 point** |
| [[Secure Score Mechanics]] | Every exempted resource leaves the calculation | **Mitigated** counts as healthy. Only **Waiver** removes it |
| [[Trusted Platform Module (TPM)]] | A TPM is a prerequisite for Credential Guard | Recommended. **VBS and Secure Boot** are required |
| [[Azure Bastion]] | A private-only Bastion is reached through Private Link | Bastion **doesn't support Private Link**. Reach it over private connectivity |
| [[Network Security Group]], [[Securing IaaS and PaaS Services]] | An NSG is "stateless-ish" | An NSG is **stateful**. Replies to allowed traffic come back without a second rule |
| [[Network Security Group]] | Subnet NSG is always checked first | Only for **inbound**. **Outbound** checks the NIC NSG first, then the subnet NSG. Both must allow it |
| [[Securing Active Directory Domain Services (AD DS)]] | A gMSA password has 240 characters | It is **240 bytes**, random, changed every 30 days |
| [[Azure Update Manager]] | No license or cost | Free for **Azure VMs**. **Arc-enabled servers** are charged, unless Defender for Servers Plan 2 covers them |

### Applications, data and recovery

| Note | It said | Correct |
| --- | --- | --- |
| [[SaaS Application Discovery and Control]] | Apps with a built-in connector get deep, connector-based **session** control | An **app connector** uses the app's API **out of band**: activity, files at rest, governance actions. Real-time session control is **Conditional Access App Control** (reverse proxy) for every app |
| [[API Management and Security]] | Basic v2 has virtual network integration | Basic v2 has **no private networking**. Private backends start at **Standard v2**. Full isolation needs **Premium or Premium v2** |
| [[Resource Guard]] | Contributor also works for the backup admin | **Backup MUA Operator** through [[PIM]]. Standing access is **Reader** only |
| [[Azure Backup]] | Restore order: identity, then security tooling, then business apps | **Identity → human life → financial → product or service → security** (the minimum). Security is **last** ([[Ransomware Resiliency and BCDR]]) |
| [[Recovery Services Vault]], [[Resource Guard]] | Immutability shown without its limits | It covers **vaulted** backups, can be **enabled** when the vault is created but **not locked** then, and can't be undone once locked ([[Immutable Vault vs Resource Lock]]) |
| [[Recovery Services Vault]] | For region-to-region Site Recovery, the vault goes in the target region | **Any region except the source** |
| [[Azure Monitor Alerts and Action Groups]], [[Azure Automation]] | Runbooks are the only action type that supports Private Link | **Event Hubs** is |
| [[AI and Copilot Security Architecture]] | Managed virtual network is only for hub-based projects, not newer Foundry projects | It's set on the **Foundry resource** at creation (covers Agent Service) and **can't be disabled** later. See [[Securing AI Services (Microsoft Foundry)]] |

---

## 2. Microsoft Changed It

The old answer was right at the time. Learn both, and use the new one for a new design.

| Old answer | Now | Note |
| --- | --- | --- |
| Key Vault Premium: FIPS 140-2 Level 2 | New keys: **FIPS 140-3 Level 3**. Older key versions may still be on Level 2 hardware | [[Key Vault]] |
| Sign-in and user risk policies set up inside ID Protection | Retirement date **1 October 2026**. Build them in **Conditional Access**, one policy per risk | [[Identity Protection]] |
| User risk policy grants "Require password change" | Learn now recommends **Require risk remediation**, which also covers passwordless users. The old control still appears in questions | [[Identity Protection]] |
| Sentinel workspace manager for pushing rules to many workspaces | Not in the **Defender portal**. Use **multitenant management** or **repositories** there. Still the answer when it's the listed option | [[Sentinel Workspaces]] |
| Backup soft delete can be switched off, or set to "always-on" | It's **always on** in public regions. Only very old tool versions could still turn it off for a Recovery Services vault | [[Recovery Services Vault]] |
| Cosmos DB can't be backed up to a vault | **Vaulted backup** is generally available since **November 2026** (Backup vault) | [[Azure Backup]] |
| Pin GitHub Actions to a full commit SHA | Still right. **Workflow dependency lockfiles** are now GitHub's strongest option | [[GitHub Advanced Security]] |
| Azure Dedicated HSM | **Azure Cloud HSM**. Dedicated HSM takes no new customers and ends 31 July 2028 | [[Key Vault]] |
| Priva Subject Rights Requests | Retired 9 May 2026. Use **eDiscovery** for one person's access or erasure request | [[Priva]], [[eDiscovery]] |
| Entra Permissions Management | Retired. **CIEM is in Defender CSPM** | [[Securing Privileged Access]] |
| On-premises management console for Defender for IoT | Retired January 2025. Air-gapped sites use **locally managed sensors** | [[OT and ICS Security]] |
| DDoS Protection Basic and Standard | **Infrastructure protection** (free), and **Network Protection** or **IP Protection** (paid) | [[DDoS Protection]] |
| MITRE ATT&CK Enterprise: 14 tactics | **15**. Defense Evasion is split into **Stealth** and **Defense Impairment**. Sentinel still uses the 14-tactic list | [[Attack Chain Models]] |
| CAF Govern: Five Disciplines | A five-step cycle: **team → assess risks → document policies → enforce → monitor** | [[Cloud Adoption Framework (CAF)]] |
| CAF Manage: Unified Operations model | **Ready, Administer, Monitor, Protect**. Extend monitoring with [[Azure Arc]] | [[Cloud Adoption Framework (CAF)]] |
| CAF Secure: five security disciplines | **Posture modernization, incident preparedness and response, CIA triad, posture sustainment** | [[Cloud Adoption Framework (CAF)]] |
| E5 Security, E5 Compliance | **Microsoft Defender Suite, Microsoft Purview Suite** | [[Microsoft 365 Licensing]] |
| Microsoft 365 E3 has only Exchange Online Protection for email | E3 now includes **Defender for Office 365 Plan 1** | [[Microsoft 365 Licensing]] |
| Azure AI Foundry | **Microsoft Foundry** | [[AI and Copilot Security Architecture]] |
| Azure Disk Encryption for new VMs | Retires **15 Sept 2028**. Use **encryption at host** (or confidential VMs). No in-place conversion | [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] |
| Restricted SharePoint Search | Retiring, no new enablement since 31 July 2026. Use **Restricted Content Discovery** + **SharePoint Advanced Management** | [[Pluralsight SC-100 Course Lessons]] |
| DART and CRSP as two teams | One team: **Microsoft Incident Response** | [[Microsoft Incident Response (DART)]] |
| Sentinel Livestream | Removed. Use **KQL jobs, analytics rules or playbooks** | [[Sentinel Workbooks, Playbooks and Notebooks]] |
| Azure NPM for AKS network policy | Retiring. Microsoft recommends **Azure CNI powered by Cilium** | [[Container and Kubernetes Security]] |
| Azure Spring Apps | Ends 31 March 2028. Use **Azure Container Apps or AKS** | [[Azure App Service]] |
| HTTP Data Collector API (shared key) for custom logs | Support ended **14 Sept 2026**. Use the **Logs Ingestion API** with a DCR | [[Azure Security Logging]], [[REST APIs and Security Data Flows]] |
| Azure Sphere for new secure IoT devices | Retiring **31 July 2031**; MT3620 chip end of life **31 July 2026**. New designs: PSA / SESIP Level 3+ certified silicon | [[Azure Sphere]] |
| Graph security API `/security/alerts` | Retired **15 Oct 2026**. Use **`alerts_v2`** and **`incidents`** | [[REST APIs and Security Data Flows]] |
| Defender for Cloud Apps file policies | Retiring **6 Jan 2027**. Use **Purview DLP** and auto-labeling | [[SaaS Application Discovery and Control]] |
| Seeing which mail an attacker opened needs Audit **Premium** | `MailItemsAccessed` is in Audit **Standard**, on by default for E3 and E5. Premium adds 1-year retention, search records and labels of accessed mail | [[Purview Audit]] |

---

## 3. Not Backed by Microsoft Learn

Removed or reworded. Don't use these as facts in an answer.

| Claim | What to do instead |
| --- | --- |
| Foundational CSPM becomes opt-in for new subscriptions on 27 October 2026 | The announcement is gone from Learn. **Confirm the plan is on** for each subscription, or enforce it with [[Azure Policy]]. See [[Security Posture Assessments]] |
| About 90% of password spray uses legacy authentication | The figure came from a video, not Learn. The point to know is **disable legacy authentication**, because it can't enforce MFA ([[Zero Trust]]) |
| An incident response retainer is the fastest way to reach DART | Not on the current Learn page. Know the **three-step ransomware approach** instead ([[Microsoft Incident Response (DART)]]) |

---

## Test Yourself

Cover the answers.

| Question | Answer |
| --- | --- |
| Cheapest Defender for Servers plan with EDR? | Plan 1 |
| Which plan for JIT VM access? | Plan 2 |
| Premium already meets FIPS 140-3 Level 3. Why pay for Managed HSM? | Single tenancy and sole control of the keys |
| Who is responsible for the application in SaaS? | Shared |
| Which license automates joiner, mover and leaver tasks? | Entra ID Governance |
| Which role does the backup admin activate on the Resource Guard? | Backup MUA Operator |
| Which travel detection can block the sign-in as it happens? | Atypical travel |
| A customer asks for their personal data to be deleted. Which tool? | eDiscovery. Older questions: Priva Subject Rights Requests |
| "Data, compliance and governance" belongs to which RaMP? | The Zero Trust RaMP |
| Where can the vault go for region-to-region Site Recovery? | Any region except the source |

---

## Related

- [[What's New]] — every change, by date
- [[Study Plan]] — review this page in week 1
- [[Frameworks Cheat Sheet]]
- [[CertCrush Course]] — mistakes in a YouTube course, checked against Learn
- [[Architecture Decisions]]
- [[Exam Objectives]]
