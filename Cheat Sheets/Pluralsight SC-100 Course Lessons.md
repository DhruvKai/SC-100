---
tags:
  - sc100
type: cheat-sheet
aliases:
  - Tim Warner course notes
  - ps-sc100 lessons
  - Pluralsight course lessons
---

# Pluralsight SC-100 Course Lessons

> [!IMPORTANT]
> - The design rules taught in Tim Warner's Pluralsight SC-100 path (four courses, one per exam domain), rewritten as short revision points.
> - The big theme: **every control answers one risk, and none replaces another.** Read the constraint in the question, then pick the control that answers it.
> - Status words decide answers: **RETIRED = distractor. RETIRING = design on the replacement. RENAMED = learn both names. PREVIEW = still testable.**
> - **Exam trap:** The strongest control is wrong if it **misses the constraint**: cost, effort, region or licence.

## Purpose

Revision points from the course's companion repo (reference pages, "read with these limits" notes, practice-question setups and lab lessons), matched to the **October 21, 2026** skills measured. The repo, its scenarios and the company Globomantics are the author's. The points here are rewritten, and the facts were checked against the Microsoft pages the course links.

Related pages: [[YT Cheat Sheet]], [[Corrected Facts]], [[Study Plan]], [[Exam Objectives]].

---

## How to Study (Course Advice)

- **Check the study guide's version stamp** before booking. The current one is **October 21, 2026**. It changed only two bullets: SOAR is now "security orchestration, **automation**, and response" (2.1), and "Microsoft 365 Copilot" replaces "Copilot for Microsoft 365" (4.1).
- **Preview features can be on the exam** if they're commonly used. A preview label tells you the status, not that the topic is skipped.
- **Read the bullets literally.** "Design a strategy" means **put decisions in order**, not name a product.
- **Trust first-party pages only.** On exam day the answer is what Microsoft recommends.
- Do each domain's **interactive case study** on Learn after the domain.

### The Learn Path Numbering Trap

| Exam domain | Weight | Free Learn path |
| --- | --- | --- |
| 1. Best practices and priorities | 20-25% | Path 01 |
| 2. Security operations, identity, compliance | 25-30% | Path 02 |
| 3. Infrastructure | 25-30% | **Path 04** |
| 4. Applications and data | 20-25% | **Path 03** |

> [!WARNING]
> **Path 03 covers domain 4 and path 04 covers domain 3.** If you study in Learn's order you do apps and data before infrastructure.

### Topics the Free Learn Path Barely Covers

The course counted how often each objective topic appears in the Learn path text. These get a sentence, not a lesson, so study them from product docs:

| Topic | Mentions in Learn | Vault note |
| --- | --- | --- |
| Purview Audit | 9 | [[Purview Audit]] |
| Continuous access evaluation | 9 | [[Conditional Access]] |
| Protected actions | 8 | [[Conditional Access]] |
| Security Service Edge as an architecture | 6 | [[Evaluating Network Security and SSE Solutions]] |
| Azure AI services security | 6 | [[Securing AI Services (Microsoft Foundry)]] |
| Decentralized identity (Verified ID) | 3 | [[External Identities (B2B and B2C)]] |
| Agents as a concept | 1 | [[Microsoft Entra Agent ID]] |

The course also calls these thin: **server security (3.2.1)**, **secure development standards (4.2.4)**, **mapping technologies to app requirements (4.2.5)** and **API management (4.2.7)**. For comparison, Agent ID, landing zones and AI workload security each appear 70+ times.

---

## Course 1: Best Practices (Domain 1)

### Ransomware and Recovery

> [!TIP]
> **Recovery first, then privilege, then the front door.** Ransomware questions keep turning into privileged access questions.

- Microsoft's order: **1. prepare the recovery plan → 2. limit the damage (privileged access) → 3. make it hard to get in.**
- **Your backup priority list is your restore priority list.**
- **Immutable vault** states: Disabled → Enabled → **Enabled and locked**. Locking can't be undone, and that's the point when the attacker already holds admin.
- **Immutability protects the data. Multi-user authorization protects the operations.** The backup admin must **not** hold Contributor on the [[Resource Guard]], or one person can remove both the backups and the control.
- **Soft delete:** the course shows Off / On / **AlwaysOn**. Today it's **always on** in public regions, with retention of 14–180 days.
- A **vaulted blob restore** can only go to a **different storage account**, never the source.
- **Resiliency in Azure** (was Azure Business Continuity Center, and Backup center before that) shows each vault's **security level** across subscriptions.
- **The workload picks the vault type** (Backup vault vs. [[Recovery Services Vault]]), not the other way round.

→ [[Ransomware Resiliency and BCDR]], [[Recovery Services Vault]], [[Resource Guard]]

### Benchmarks and Reference Architectures

- **Defender for Cloud measures MCSB. It doesn't enforce it.** Blocking is a separate [[Azure Policy]] decision.
- **MCSB v1** is GA, assessed by default, has the per-service baselines and the **Azure/AWS/GCP** scope. **MCSB v2** is **preview**, adds the **AI Security** domain (AI-1 to AI-7), and has no published GA date.
- **Always cite a control with its version.** The numbers changed between v1 and v2.
- AI controls in plain words: **AI-1** = use approved models (unknown model origin is an AI-1 problem, not a filtering one). **AI-2** = layered content filtering (input, processing, output). **AI-4** = least privilege for agent functions.
- Supply chain attack controls (code signing, SBOM, vendor risk, time-limited third-party accounts) → cite **DS-2** in v2.
- **Insider threats:** detection matters more than prevention. Use UEBA in [[Microsoft Sentinel]] plus DLP and labels that travel with the data.
- **MCRA** finds gaps and overlaps in capability. It doesn't pick a product.

→ [[Microsoft Cloud Security Benchmark (MCSB)]], [[Microsoft Cybersecurity Reference Architectures (MCRA)]]

### Governance

- **CAF governs the estate over its lifecycle. WAF evaluates one workload.** Mixing them up costs points.
- A **landing zone is an architecture**, not a service you deploy. Archetypes (Corp, Online, Local) are governance profiles.
- Management groups: **six levels deep**, and a subscription has **exactly one parent**. Where a subscription sits decides what it may do.
- **Policy Deny** blocks the request (HTTP 403) before it reaches the resource provider. **Existing resources become non-compliant, not deleted.** Start with Audit, and write a non-compliance message on every Deny.

→ [[Cloud Adoption Framework (CAF)]], [[Azure Well-Architected Framework (WAF)]], [[Azure Landing Zones]]

### Secure AI Adoption

- **Finding AI workloads is easy. Proving someone approved them isn't.** An inventory (Resource Graph, Defender CSPM's AI bill of materials) lists what exists, not whether it passed review.
- A production gate for an AI workload needs a **written data boundary** and a **named risk owner**. Accountability is the Responsible AI principle that puts a name against a risk.
- Since **1 July 2026**, **AI agent discovery and posture need a [[Microsoft Agent 365]] license**. Defender CSPM still finds Foundry accounts and projects.
- AI shared responsibility has three layers: **AI platform, AI application, AI usage**.
- DevSecOps: a **credential scan that fails blocks the merge** even when build and tests pass. In MCSB DevOps Security, **"gating"** is used for static analysis.

→ [[AI and Copilot Security Architecture]], [[Securing AI Services (Microsoft Foundry)]], [[DevOps Security]]

---

## Course 2: SecOps, Identity and Compliance (Domain 2)

The course closes each module with "read with these limits": places where a quick read of the docs gives the wrong recommendation.

### Security Operations

- **One portal doesn't prove every source is collected, correlated or cheaper.** Workspace design, retention and access are still separate decisions.
- **ATT&CK mapping is only metadata** until the telemetry and the detection are **tested**. Use the matrix that matches the environment: Enterprise coverage says nothing about **ICS** or **Mobile**.
- **Arc onboarding isn't log collection.** AMA + data collection rules collect. Syslog/CEF need forwarding.
- **SOAR:** choose enrich, route or contain by confidence and business impact. **Attack disruption** is different from automated investigation and remediation.
- **[[Purview Audit]]:** Standard keeps **180 days**. Premium keeps **1 year** for qualifying activity. **Changing a retention policy can't recreate evidence that's already gone.**

→ [[Microsoft Sentinel]], [[Microsoft Defender XDR]], [[Sentinel Workbooks, Playbooks and Notebooks]]

### Identities and Agents

- **[[Microsoft Entra Agent ID|Agent ID]]:** separate the blueprint, the agent identity, its sponsor, its permissions and its retirement.
- Find the **token's subject** before choosing a Conditional Access target: **delegated** flows target the **human user**, **autonomous** flows target the **agent identity**.
- **Blueprint targeting covers the agent identities made from it, not linked agent-user accounts.** "All users" policies exclude agent users.
- **API-key access skips Entra entirely**, so Conditional Access never sees it.
- **Conditional Access for agents needs Microsoft Agent 365** (in E7, or an add-on). Without it there's no agent targeting option.
- **Verified ID:** checking a credential (issuer, validity, revocation) is **not** the same as granting app access.

### Continuous Authorization and Directory Hardening

- **CAE** works only for supported users, clients, resources and events. Critical events can take **up to 15 minutes**. **A password change or reset is a CAE critical event.**
- **Protected actions** need an **authentication context** on the chosen permissions.
- **Report-only evaluates, it doesn't enforce.** One excluded group doesn't prove a bypass. Check **every** policy that applies, plus real sign-in results (What If).
- **Key Vault certificates** have linked key and secret objects. **Auto-renewal depends on the issuer, and every consumer must pick up the new version.**
- Design Key Vault **data-plane roles** and **network reachability** separately.

→ [[Conditional Access]], [[Key Vault]]

### Privileged Access

- **Cloud-only emergency accounts keep the tenant manageable. They don't restore an AD DS forest.** Plan and test the two recovery paths separately. Keep **at least two** emergency accounts and monitor every use.
- **Plane separation** (control, management, data/workload) is an architecture rule. It isn't a product setting.
- **Unused grants can be for rare jobs.** Treat them as candidates to investigate, because removing them can cause an outage.
- **PIM's resource audit view covers 30 days.** "Unused for 90 days" needs 90 days of retained evidence.
- **Permissions Management is retired.** The answer is **CIEM in Defender for Cloud**.
- Access reviews: check that denied access was **actually removed** and that **no other grant path** remains.

→ [[PIM]], [[Microsoft Entra ID Governance]], [[Securing Privileged Access]], [[Privileged Access Tier Models]]

### Compliance With Evidence

- Map **obligation → control → mechanism → owner → evidence → review frequency → exceptions** before deploying.
- **Classification ≠ labelling ≠ protection.** Finding sensitive data doesn't label it, and protection applies only to supported content.
- **Content retention and audit retention are different settings.**
- The Azure Policy effect that **creates missing settings** is **deployIfNotExists**. It needs a managed identity with rights and a **remediation task** for existing resources.
- **An audit event says who did what. It doesn't prove they were authorized.**
- **A compliance score has limits.** Separate automated checks, manual evidence and controls nobody assessed.
- Domain 2 is 25-30%, **tied with domain 3**. Neither is the single heaviest.

→ [[Azure Policy]], [[Purview Compliance Manager]], [[Assigning Regulatory Compliance Standards]]

---

## Course 3: Infrastructure (Domain 3)

### Posture Management

- **Posture tools cover only what they can see**, so scope is the first decision.
- **Name the score.** Microsoft Secure Score (identities, devices, apps, data), **Cloud Secure Score** (risk-based, Defender portal) and the **classic** score (Azure portal) measure different things. See [[Secure Score Cheat Sheet]].
- One view across clouds: **Azure joins natively, AWS/GCP through connectors, the datacenter through [[Azure Arc]].** Then choose Foundational or Defender CSPM per subscription.
- **Agentless machine scanning reads cloud disk snapshots**, so on-premises servers don't get it.
- **Arc is also a way into the server.** Set extension allowlists before the first server connects. Onboard at scale with a service principal that has only the **Azure Connected Machine Onboarding** role.
- **Pick each Defender plan for a reason.** Turning on every plan is the "maximal answer" trap.
- **Defender EASM** looks from outside. Only **Approved Inventory** is billed. The **EASM inside Defender CSPM is lighter** than standalone Defender EASM.
- **Exposure Management:** classify **critical assets** first (attack paths end there), then fix **choke points** before single findings.
- A key-signed storage request never meets Conditional Access or a JIT role. **Turn off Shared Key.**

→ [[Microsoft Defender for Cloud]], [[External Attack Surface Management (EASM)]], [[Microsoft Security Exposure Management]]

### Endpoints

- **Defender for Servers:** Plan 1 is the floor for every server, and Plan 2 follows criticality. The **onboarding route** decides what a plan can deliver.
- **Ownership decides the control.** Corporate devices enrol in [[Intune]], and their compliance feeds [[Conditional Access]]. Personal devices get **app protection, no enrolment**.
- **IoT devices:** identity in **hardware**, per-device **X.509**, zero-touch provisioning.
- **OT controllers can't run agents**, so a **passive network sensor** (Defender for IoT) does the work. Air-gapped sites use the sensor's own local console. The **on-premises management console is retired** and appears as a distractor.
- **Applying, assessing and approving a baseline exception are separate jobs.** An audit shows drift. It doesn't fix a setting.
- **[[Windows LAPS]]:** a unique rotating password per device, with every read audited. Legacy LAPS is the distractor.

→ [[Securing Server and Client Endpoints]], [[OT and ICS Security]]

### Workloads (SaaS, PaaS, IaaS, Containers, AI)

- **Write each requirement at the layer that can enforce it.**
- **A private endpoint changes network exposure. It doesn't authenticate a device.**
- **Web:** close the direct path to the origin so every request passes the WAF. The app still decides what each caller may do.
- **Containers: fix the source, not the running container.** Rebuild from a fixed base image, block the release on the pipeline scan, and deploy the new digest.
- **AKS:** a private API server controls **who reaches the cluster**, not **where pods send data**. Egress, pod behaviour and data access each need their own control.
- **AI:** content filters, tool permissions and network boundaries answer **different** risks. A content filter governs **what the model says**, not **what its identity can read or write**. Full detail is in [[Securing AI Services (Microsoft Foundry)]].

→ [[Securing IaaS and PaaS Services]], [[Container and Kubernetes Security]]

### Network and SSE

- **Judge a design by what the caller can reach after signing in**, not by whether the tunnel is encrypted.
- **A firewall filters only traffic routed through it**, so check effective routes first. An AVNM security admin **Always Allow** rule **skips NSG evaluation**.
- **Flow logs describe the connection. Application audit explains the action.** New designs use **VNet flow logs**.
- **Internet Access:** a web policy only works on traffic forwarded to it. **Security profiles** group filtering policies, and Conditional Access applies them.
- **Tenant restrictions v2** decides which **outside tenants** your users may sign in to.
- **Private Access** ties **a named identity to one private app and port**, which a site-to-site VPN never did. **Remove the old route** once the new one works.

→ [[Evaluating Network Security and SSE Solutions]], [[Global Secure Access]], [[Azure Virtual Network Manager]]

---

## Course 4: Applications and Data (Domain 4)

### Microsoft 365 and Copilot

- **Secure Score measures adopted controls, not breach likelihood.** Read it as a to-do list.
- **Defender for Office 365: Plan 1 prevents. Plan 2 adds investigation and response.** Pick by how the SOC works.
- **Defender for Cloud Apps: session policies** control what a **user does inside an app**. **App governance** controls what **OAuth apps can reach**.
- **An Intune compliance policy only marks the device. Conditional Access enforces.** "Require app protection policy" protects data on a personal phone with no enrolment.
- **Customer Key** = Microsoft 365 services can still process your content. **DKE** = Microsoft can never decrypt it, so **search, eDiscovery and Copilot can't use it**.
- **Copilot answers only from what the user can already open.** It creates no new access. It exposes existing oversharing.
- Copilot oversharing controls:
  - **DLP for the Microsoft 365 Copilot location**: keeps **labelled items** out of Copilot answers while people keep using the file.
  - **Data risk assessments**: find overshared sites.
  - **SharePoint Advanced Management**: comes with a Copilot licence.
  - **Restricted Content Discovery**: hides a **whole site** from Copilot while you fix its permissions.
  - **Restricted SharePoint Search is retiring.** It's a distractor.
- Copilot interactions reach the **audit log with no extra setup**.

→ [[Securing Microsoft 365]], [[Microsoft Defender for Office 365]], [[SaaS Application Discovery and Control]], [[Microsoft 365 Customer Key]], [[Double Key Encryption (DKE)]]

### Application Security

- **Rank apps by what an attacker can reach**, not by raw finding severity. Defender for Cloud assesses IaaS/PaaS apps, and Defender for Cloud Apps assesses SaaS.
- **Threat modelling happens before code exists**, while a fix is still cheap. Use STRIDE on every element and trust boundary.
- **A valid token doesn't stop broken object-level authorization.** The app must still check ownership.
- **A standard counts only where something enforces it:**
  - **Push protection** blocks a push.
  - **Code scanning merge protection** blocks a merge.
  - **Microsoft Security DevOps** runs analyzers in the pipeline.
  - **Agentless code scanning** (preview) reads repos **outside** the pipeline and **can't break a build**.
- **CodeQL doesn't analyse Bicep.** For IaC in a pipeline use the **Microsoft Security DevOps** extension (Template Analyzer, Checkov). Push protection finds **secrets**, not misconfigurations.
- **Workload identity:** on Azure use a **managed identity**. Outside Azure (GitHub Actions) use **workload identity federation**. A **secret** is the last resort. **Conditional Access for workload identities** covers **single-tenant service principals, not managed identities**.
- **API Management has no WAF of its own.** Put a WAF in front, and restrict the gateway to your Front Door (check the **X-Azure-FDID** header). **Trusted service connectivity retired (15 March 2026)**, so design the gateway-to-backend network path explicitly.
- **WAF placement:** **Front Door** WAF at the global edge, **Application Gateway** WAF inside a region or VNet. Managed rule sets and bot protection on Front Door need **Premium**. Build exclusions from **detection-mode logs**, keep them narrow, then run Prevention.

→ [[Threat Modeling]], [[DevOps Security]], [[Workload Identity Federation]], [[API Management and Security]], [[Front Door and Application Gateway]], [[Azure Web Application Firewall]]

### Data Security

- **Discovery comes before every other data control.** The **Purview Data Map** scans across clouds and holds **metadata only**. **Azure SQL Data Discovery and Classification** works inside one database.
- **Priority order:** classification first. **CMK comes last** as the only data protection control rated **"should have"** rather than "must have" (MCSB **v2** criticality ratings).
- **Encryption at rest comes down to one question: who controls the key that wraps the data keys?** Platform key, then CMK in Key Vault, then **Managed HSM** (single-tenant).
- **Infrastructure encryption uses a Microsoft key** and can only be turned on **at creation**. It leaves nothing for the customer to disable.
- **Azure SQL:** **TDE** protects files at rest. **Always Encrypted** keeps keys on the client, so even DBAs can't read the values. **Dynamic data masking isn't a security boundary.**
- **Synapse:** a managed VNet with **data exfiltration protection** is chosen **at workspace creation**.
- **Cosmos DB:** data-plane RBAC with Entra ID, local auth off. The Defender plan covers **API for NoSQL only**.
- **Storage:** turn **Shared Key off**. Anyone who can list keys has full data access, and Conditional Access on storage needs Shared Key off. **User delegation SAS** still works. **Blob public access only covers anonymous reads**, so turning it off doesn't take the account off the internet.
- **Identity controls stop the caller who isn't allowed. Defender for Storage watches the one who is.** Malware scanning runs on upload.
- **AI data:** an AI index **inherits** its sources' oversharing. **Fix permissions at the source before indexing.** Document-level access control reproduces permissions and can't correct them.

→ [[Data Classification and Protection]], [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]], [[Azure SQL Security]], [[Azure Synapse Analytics]], [[Azure Cosmos DB Security]], [[Azure Storage Security]]

---

## Practice-Question Patterns

The setup of each course practice item, and the control that answers it.

| Constraint in the question | Answer | Trap |
| --- | --- | --- |
| One posture view across Azure + AWS, **no new agents in AWS** | Defender for Cloud with the **AWS connector** (agentless) | Installing Arc/agents on every EC2 instance |
| OT controllers: **no agents, no cloud connection, a local SIEM** | **Defender for IoT** sensor, air-gapped, local console, **API/syslog** to the SIEM | The **retired on-premises management console** |
| Remove a recurring container vulnerability, **keep releases automated** | **Rebuild from a fixed base image**, block release on the pipeline scan | Patching the running container |
| Vendor access: **named accounts, MFA, assigned hosts only** | **Entra Private Access** per-app access + Conditional Access | Site-to-site VPN, Quick Access to everything |
| Keep a **labelled workbook** out of Copilot answers, **people keep using it** | **DLP policy for the Microsoft 365 Copilot location** | Restricted Content Discovery hides the **whole site** |
| Scan **Bicep** in the pipeline and **fail the right stage** | **Microsoft Security DevOps** extension (Template Analyzer, Checkov) | CodeQL (no Bicep), agentless scanning (can't block), push protection (secrets only) |
| Portal on VMs in **one region**, block injection **inside the VNet** | **Application Gateway + WAF** | Front Door Premium: right firewall, wrong place. API Management can't block injection |
| Make **one customer's data unreadable on demand**, **lowest cost** | **CMK in Key Vault Standard**: disable the key | Managed HSM (more than needed). Infrastructure encryption (Microsoft's key) |

---

## Names and Status (Newer Items)

Older names you'll still see. [[Corrected Facts]] lists the ones the vault had wrong.

| You'll see | Current answer |
| --- | --- |
| Azure Disk Encryption for new VMs | **Encryption at host** (or confidential VMs). ADE retires **15 Sept 2028**. Encrypted disks fail to unlock after a reboot, and there's **no in-place conversion** |
| Restricted SharePoint Search | **Restricted Content Discovery** + **SharePoint Advanced Management**. No new enablement since 31 July 2026 |
| Azure OpenAI On Your Data | Secure retrieval through **Azure AI Search / Foundry IQ** |
| Adaptive network hardening | Defender for Cloud **networking recommendations** and **attack path analysis**. Don't base an answer on it |
| Azure Front Door (classic) | **Standard or Premium**. Classic retires **31 March 2027** |
| API Management trusted service connectivity | **Retired 15 March 2026**. Design the network path explicitly |
| Defender for DNS as its own plan | Its alerts come with **Defender for Servers Plan 2** for new subscriptions |
| Always Encrypted with Intel SGX enclaves | End of support **31 October 2027**. Check the enclave type |
| Label-based access protection in Azure SQL | **Retired**. Classification itself is current |
| Sentinel in the Azure portal | **Defender portal only after 31 March 2027**. Threat Intelligence blade → **Intel management** |
| Log Analytics agent (MMA) | **Arc** (Connected Machine agent) + Defender for Endpoint, or direct MDE onboarding |
| Azure Policy guest configuration | **Azure Machine Configuration** |
| Azure AI Foundry / Azure AI services | **Microsoft Foundry** / **Foundry Tools** |

### MCSB v2 DevOps Security Names

> [!WARNING]
> The SC-100 Learn unit headed "MCSBv2 DevOps Security controls" uses the **v1 names**. Use these names from the live v2 page.

| Control | MCSB v2 name |
| --- | --- |
| DS-1 | Conduct threat modeling (the same in v1) |
| DS-2 | Secure the software supply chain |
| DS-3 | Secure the DevOps infrastructure |
| DS-4 | Integrate Static Application Security Testing (SAST) |
| DS-5 | Integrate Dynamic Application Security Testing (DAST) |
| DS-6 | Secure the workload lifecycle |
| DS-7 | Implement DevOps logging and monitoring |

- **Microsoft SDL has no version number.** It's now a set of practices. The five-phase diagram is the older presentation.
- **MCSB v2 PV-3 still suggests Azure Disk Encryption.** Go with the product guidance (encryption at host), because ADE is retiring.

### Where Microsoft's Own Pages Disagree

Learn the mechanism both pages agree on, and don't stake an answer on the maturity label.

| Topic | The disagreement | Safe answer |
| --- | --- | --- |
| Backup soft delete | GA or preview, depending on the page | Now enforced in public regions: it can't be switched off ([[Recovery Services Vault]]) |
| Cloud Security initiative (Exposure Management) | No preview banner in one view, **[Preview]** in the catalog | Don't call it GA. It's a risk-based score with a target |
| OS baseline assessment | Plan 2 in one table, free Foundational CSPM in its footnote | **Defender for Servers Plan 2** + Machine Configuration |
| Foundational CSPM on by default? | An "opt-in from 27 Oct 2026" change was published, then removed | It's **free. Turn it on deliberately** and check each subscription |
| Foundry key model after deployment | Azure OpenAI page: you can switch back. Foundry Tools page: you can't switch | **Decide the key model at creation** |
| Custom data risk assessments | Preview in the Purview portal, not on the Learn page | Check the portal before relying on the label |

---

## Related Notes

- [[Securing AI Services (Microsoft Foundry)]]
- [[AI and Copilot Security Architecture]]
- [[Corrected Facts]]
- [[YT Cheat Sheet]]
- [[Study Plan]]
- [[Exam Objectives]]
- [[Microsoft Cloud Security Benchmark (MCSB)]]
- [[Ransomware Resiliency and BCDR]]
- [[Evaluating Network Security and SSE Solutions]]
- [[Securing Microsoft 365]]
- [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]]

---

## References

- [ps-sc100 course repository (Tim Warner)](https://github.com/timothywarner-org/ps-sc100): the companion files the lessons come from
- [SC-100 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-100): Microsoft Learn
- [Course SC-100T00 (free Learn paths)](https://learn.microsoft.com/en-us/training/courses/sc-100t00): Microsoft Learn
- [MCSB v2 DevOps Security](https://learn.microsoft.com/security/benchmark/azure/mcsb-v2-devops-security): Microsoft Learn
- [MCSB v2 Artificial Intelligence Security](https://learn.microsoft.com/security/benchmark/azure/mcsb-v2-artificial-intelligence-security): Microsoft Learn
- [Migrate from Azure Disk Encryption](https://learn.microsoft.com/azure/virtual-machines/disk-encryption-migrate): Microsoft Learn
- [Restricted SharePoint Search](https://learn.microsoft.com/sharepoint/restricted-sharepoint-search): Microsoft Learn
- [Front Door tier migration](https://learn.microsoft.com/azure/frontdoor/tier-migration): Microsoft Learn
- [Security levels in Resiliency](https://learn.microsoft.com/azure/resiliency/security-levels-concept): Microsoft Learn
- [Quickly protect against ransomware attacks](https://learn.microsoft.com/security/ransomware/protect-against-ransomware): Microsoft Learn
- [Prevent Shared Key authorization](https://learn.microsoft.com/azure/storage/common/shared-key-authorization-prevent): Microsoft Learn
- [Restrict discovery of SharePoint sites and content](https://learn.microsoft.com/sharepoint/restricted-content-discovery): Microsoft Learn
