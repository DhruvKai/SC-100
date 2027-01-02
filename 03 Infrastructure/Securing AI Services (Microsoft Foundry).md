---
tags:
  - sc100
type: concept
domain:
  - infrastructure
  - apps-data
aliases:
  - Securing Microsoft Foundry
  - Azure AI services security
  - Foundry Tools security
  - Azure OpenAI security
  - AI service encryption
---

# Securing AI Services (Microsoft Foundry)

> [!IMPORTANT]
> - Foundry data is **already encrypted at rest** with a Microsoft-managed key. "Turn on encryption" is never the fix.
> - Pick a **customer-managed key (CMK)** only when the question says the company must **own, rotate or revoke** the key. In these questions **BYOK means CMK**.
> - Encryption doesn't stop the AI risks. **Match the threat to the control:** prompt attack → **Prompt Shields**. Leaked API key → **disable local auth**. Too much access → **Foundry RBAC**. Data leaving → **private endpoint and managed network**.
> - Each control answers a different risk. **None of them replaces another.**
> - **Exam trap:** **Private endpoint** = who can get **in**. **Managed network** = where agents can send data **out**.

## Purpose

How to secure an AI service on Azure (Microsoft Foundry, Azure OpenAI, Foundry Tools), and how to pick the right option when a question lists encryption, network and identity choices side by side. Exam objective **3.3.6** (Azure AI services security), with the data side from **4.3.4** (data used in AI workloads).

For the wider picture (Copilot, Security Copilot, Agent ID, AI shared responsibility) see [[AI and Copilot Security Architecture]].

---

## Names First

| You'll see | Current name | Note |
| --- | --- | --- |
| Azure AI Foundry | **Microsoft Foundry** | Docs also carry a **Foundry (classic)** experience. Check which one a page describes |
| Azure AI services | **Foundry Tools** | Objective 3.3.6 still says "Azure AI services". Know both names |
| Content filtering | **Guardrails and controls** | Pages titled "content filtering" belong to the classic docs |
| Azure OpenAI On Your Data | Secure retrieval through **Azure AI Search / Foundry IQ** | Don't design around On Your Data. Treat it as a wrong answer |

---

## The Controls, One Risk Each

> [!TIP]
> Read this table as **"what goes wrong → what stops it"**. In an exam question, find the risk first and the answer falls out.

| # | Risk | Control | Exam wording that points here |
| --- | --- | --- | --- |
| 1 | An **API key** leaks or gets shared | **Disable local authentication** (`disableLocalAuth = true`). Every call must then use a [[Entra ID\|Microsoft Entra]] token. Enforce it with the built-in [[Azure Policy]] *"Azure AI Services resources should have key access disabled"*. Apps call with [[Managed Identities\|managed identities]] | "no keys", "keyless", "every call must be authenticated by Entra ID", "audit who called" |
| 2 | People or apps have **more access than they need** | **Foundry RBAC** at the narrowest scope (resource or project). Also scope the **workload identity's data access** (for example Storage Blob Data **Reader** on one container, not Contributor on the account) | "least privilege", "developers must not deploy models", "the assistant should only read" |
| 3 | Service reachable from the **internet** | **Disable public network access** and add a **private endpoint** ([[Private Link]]). Or allow only **selected networks** (IP rules or VNet service endpoints) | "no public endpoint", "only from the corporate VNet", "traffic must stay on the Microsoft backbone" |
| 4 | Agents or tools **send data out** | **Managed virtual network** on the Foundry resource, mode **Allow only approved outbound** | "prevent data exfiltration from agents", "only approved outbound destinations" |
| 5 | Data at rest must be under **company key control** | **Customer-managed key** in [[Key Vault]] or Managed HSM. The default is a Microsoft-managed key | "we must rotate / revoke the key", "crypto-shred", "regulator requires customer-held keys" |
| 6 | **Jailbreak, prompt injection**, harmful output | **Guardrails** (content filters) + **Prompt Shields**. They block inline, before the model answers | "block jailbreak attempts", "instructions hidden in a document", "filter hate/violence" |
| 7 | Someone deploys an **unapproved model** | Built-in Azure Policy **"Foundry model deployments should only use approved models"** (Deny or Audit). A second policy, *"…should meet eligibility requirements"*, can deny **preview** models | "only approved models", "block preview models", "govern model choice at scale" |
| 8 | Nobody notices an **attack or bad setup** | [[Microsoft Defender for Cloud]]: **AI security posture management** (AI bill of materials, attack paths) + **AI threat protection** (Defender for AI Services: jailbreak, data leakage, credential theft alerts into [[Microsoft Defender XDR]]) | "inventory AI workloads", "detect", "alert the SOC" |
| 9 | The AI **shows users data they shouldn't see** | Fix permissions **at the source** first. **Document-level access control** in Azure AI Search trims results to what the caller can open; [[Purview]] for Foundry adds audit, labels and DLP | "the assistant must respect SharePoint permissions", "grounding data", "oversharing" |

> [!WARNING]
> The managed network **can't be switched off** once it's on, and you set it when you **create** the Foundry resource. Removing it means redeploying.

---

## How to Answer "How Do You Secure This AI Service?"

> [!IMPORTANT]
> **Three steps:**
> 1. Find the **requirement word** (key control? least privilege? no internet? block jailbreaks?).
> 2. Pick the control that answers **that** word, and only that one.
> 3. Cross out options that are **already on by default**, that belong to **another service**, or that are **retired**.

### Step 1: The Encryption Options

These options come up together. Pick by **who must control the key**.

| Option | What it is | Pick it when the question says… | Don't pick it when… |
| --- | --- | --- | --- |
| **Built-in encryption / Microsoft-managed keys** (the default) | Always on. **AES-256, FIPS 140-2**. Microsoft owns and rotates the key | "encrypt data at rest" **and** "least admin effort / lowest cost / no key management" | The company must control, rotate or revoke the key |
| **Customer-managed key (CMK)** in Key Vault | Your key wraps the data keys. You rotate it, and you can **disable it to cut off the data** | "we control the key", "rotate on our schedule", "revoke access on demand", "lowest-cost way to make data unreadable on demand" (Key Vault **Standard** is enough) | Only "encrypted" is required. CMK adds work and risk (lose the key, lose the data) |
| **BYOK** (bring your own key) | Microsoft's Azure OpenAI page says CMK is **"also known as Bring your own key (BYOK)"**. If the question says the key is **made in our own on-prem HSM**, that's importing it into Key Vault or Managed HSM. It's still used as the CMK | Same as CMK. Choose the BYOK wording if the key must be **generated outside Azure** | Treat it as a different technology from CMK. It isn't |
| **CMK in Managed HSM** | Single-tenant HSM, **FIPS 140-3 Level 3**, sole control | "single-tenant HSM", "dedicated HSM", "Microsoft must have no access to the key store" | Only "control the key" or "lowest cost". Plain Key Vault is enough |
| **Double / infrastructure encryption** | A second encryption layer | **Not offered** on the AI services encryption pages. Treat it as a distractor | Always, for Foundry. It belongs to Storage, managed disks, Synapse and others ([[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)\|encryption at rest options]]) |
| **Encryption at host / Azure Disk Encryption** | VM disk encryption | Never for an AI service. These are VM features, and **ADE is retiring (15 Sept 2028)** | Always, for Foundry |
| **"Microsoft must never be able to read it"** | Client-side encryption or [[Double Key Encryption (DKE)\|DKE]] | The model **must read the data to use it**. A hosted model can't meet this, and DKE content can't be used by Copilot either | Always, as a way to "secure" an AI service that has to process the data |

> [!TIP]
> **Encryption protects the disk, not the conversation.** If the threat is a jailbreak, a leaked key, too much access or data leaving through the network, **no encryption option is the answer**.

### Step 2: What CMK Needs (Verified on Microsoft Learn)

- **Key store:** [[Key Vault]]. The Foundry page also allows **Managed HSM**, but the older Azure OpenAI page says Key Vault only.
- **Vault settings:** **soft delete + purge protection** must be on.
- **Identity:** the Foundry resource's **managed identity** (system- or user-assigned) needs **get, wrap key, unwrap key**. That's the **Key Vault Crypto User** role with RBAC.
- **Location:** the key store must be in the **same region** as the Foundry resource. The Azure OpenAI page adds the **same Entra tenant**, though the subscription can differ.
- **Key:** **RSA or RSA-HSM, 2048-bit**. The Azure OpenAI page allows only 2048. The Foundry page says 2048 minimum.
- **When:** Foundry allows CMK **at creation or by updating** an existing resource.
- **What it covers (Foundry):** data in the resource's storage, including **project artifacts, uploaded files, evaluation data** and **fine-tuned models**. Compute instance OS and temp disks **aren't** covered, and serverless compute uses Microsoft-managed keys.
- **Rotation:** rotating doesn't re-encrypt the data. On Azure OpenAI you point the resource at the new key URI. Leave out the key version and Foundry follows the latest version automatically.

### Step 3: What Revoking the Key Does

| Service | Effect of disabling or deleting the CMK |
| --- | --- |
| Foundry | Data becomes **inaccessible until the key is restored** |
| Azure OpenAI | Blocks training-data downloads, new fine-tuning and **deploying** fine-tuned models. **Fine-tuned models already deployed keep running** |

> [!WARNING]
> **Microsoft's pages disagree** on switching keys after deployment. The Azure OpenAI page lets you go back to Microsoft-managed keys. The Foundry Tools page says you **can't switch either way after deployment**. Design answer: **decide the key model at creation**.

---

## Worked Examples

Questions in the exam's style, written for this vault.

| Scenario | Answer | Why the other options lose |
| --- | --- | --- |
| Customer prompts and fine-tuning data must be encrypted at rest. Keep admin effort to a minimum. | **Nothing to add.** Microsoft-managed keys already encrypt it | CMK adds key management the question didn't ask for. Double encryption isn't an AI services option |
| Regulator requires the company to rotate the encryption key yearly and revoke access if the contract ends. | **CMK in Key Vault** (soft delete + purge protection, managed identity with wrap/unwrap) | Microsoft-managed keys can't be revoked by the customer. Managed HSM is strength nobody asked for |
| Same, but the key must be generated in the company's own on-prem HSM. | **BYOK**: import the key into Key Vault / Managed HSM, then use it as the CMK | Generating the key in Azure breaks the "our HSM" requirement |
| Mandate: keys in a **single-tenant**, FIPS 140-3 Level 3 HSM under sole customer control. | **CMK in Managed HSM** | Key Vault is multi-tenant |
| A shared API key for Azure OpenAI was found in a public repo. Stop this from happening again. | **Disable local auth** + managed identities, enforced by Azure Policy | Rotating the key fixes today only. CMK and private endpoints don't stop key-based calls |
| A support chatbot must not be tricked by hidden instructions in uploaded documents. | **Prompt Shields** (indirect attack detection) in guardrails | Defender for Cloud only **alerts** after the fact. Encryption and network controls don't read prompts |
| The customer assistant can write draft orders, and it should only read customer records. | **Least-privilege RBAC on the data**: Storage Blob Data Reader on the one container | Content filters govern what the model **says**, not what its identity can **read or write** |
| Developers keep deploying preview models in production projects. | Azure Policy **"…should meet eligibility requirements"** with preview models denied | RBAC decides **who** deploys, not **which** model |
| An internal agent must not call arbitrary internet sites. | **Managed virtual network, Allow only approved outbound** | A private endpoint controls **inbound** only |
| Security team wants alerts on jailbreak attempts and an inventory of every AI deployment. | Defender for Cloud **AI threat protection** + **AI-SPM** | Prompt Shields blocks, but it doesn't give the SOC an inventory or alerts |

---

## Why Architects Choose It

- An AI service is a **PaaS resource with extra risks**. The usual PaaS pattern (Entra auth, private endpoint, CMK, RBAC, Defender) still applies, plus AI-only controls (guardrails, Prompt Shields, model approval policy).
- **Keyless access** gives an audit trail per identity and removes the most common real-world leak (a pasted API key).
- **Model approval policy** turns "which models are allowed" into an enforced guardrail, not a wiki page.
- **Inbound and outbound are separate decisions.** A private endpoint decides who can reach the service. The managed network decides where agents can send data.

## When to Use

- Any Foundry, Azure OpenAI or Foundry Tools deployment holding company or customer data.
- Agents that call tools or other services. Scope their identities and outbound traffic.
- Regulated data where the key-control requirement is explicit: CMK.
- Retrieval over SharePoint or storage data: document-level access control, after fixing source permissions.

## When NOT to Use

- **CMK by reflex.** If the question only says "encrypted", the default already meets it.
- **Managed network on a resource you may need to change later.** It can't be disabled or relaxed without redeploying.
- **Content filters as an access control.** They don't stop an identity reading data it was given.
- **Azure OpenAI On Your Data** or **Restricted SharePoint Search** in a new design. Both are on their way out.

---

## Exam Tips

- Default encryption for AI services is **on, AES-256, FIPS 140-2, Microsoft-managed**. You can't turn it off.
- **CMK = BYOK** on Microsoft's Azure OpenAI page. The requirement is **soft delete + purge protection, managed identity, same region, RSA 2048**.
- **Lowest-cost key control** → CMK in **Key Vault Standard**. **Single-tenant HSM** → **Managed HSM**.
- **Revoke the CMK on Azure OpenAI**: already-deployed fine-tuned models **keep running**.
- **Block** a prompt attack → Prompt Shields. **Detect and alert** → Defender for Cloud AI threat protection.
- **No API keys** → `disableLocalAuth` + the Azure Policy "should have key access disabled".
- Managed network modes: **Allow internet outbound / Allow only approved outbound / Disabled**. It's set at creation and can't be disabled later.
- An AI index **inherits** the oversharing in its sources. Document-level access control **reproduces** permissions. It can't **correct** them.
- Purview sensitivity label enforcement in Azure AI Search is still **preview**. ADLS Gen2 and SharePoint ACL trimming are **GA**.

## AZ-500 Overlap

- Key Vault, CMK mechanics, managed identities, private endpoints, RBAC and Azure Policy are all AZ-500 basics.
- AZ-500 covered Cognitive Services keys and network rules. **Disable local auth** and Entra-only access are the same idea, applied to Foundry.

## What's New in SC-100

- Foundry-specific controls: **guardrails, Prompt Shields, model deployment policies, managed network for agents, Foundry RBAC roles**.
- **Defender for AI Services** and **AI-SPM** as the posture and detection layer for AI.
- **Data for AI**: fixing oversharing before indexing, and document-level access control in Azure AI Search.
- The architect's job is to **pick the control that fits the stated risk**, not to stack every control.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| Microsoft-managed key vs. CMK vs. Managed HSM | **Default, zero effort** vs. **you rotate and revoke** (Key Vault) vs. **you rotate and revoke in a single-tenant HSM**. Pick by who must control the key, and stop at the cheapest that meets it |
| CMK vs. BYOK | Same thing in Microsoft's AI docs. BYOK just stresses the key was **created outside Azure** and imported |
| CMK vs. double / infrastructure encryption | CMK changes **who owns the key**. Double encryption adds **a second layer**. AI services don't offer double encryption |
| Prompt Shields vs. Defender for Cloud AI threat protection | **Inline, blocks** before the model answers vs. **after the fact, alerts** the SOC |
| Private endpoint vs. managed virtual network | **Inbound**: who can reach Foundry vs. **outbound**: where Foundry's agents can send data |
| Disable local auth vs. private endpoint | **How** callers prove who they are (keys vs. Entra tokens) vs. **where** they can call from |
| Foundry RBAC vs. data-plane RBAC on storage | Who can **build or deploy** in Foundry vs. what the workload identity can **read or write** in the data store |
| Model approval policy vs. Foundry RBAC | **Which models** may be deployed vs. **who** may deploy |
| Document-level access control vs. fixing permissions | **Reproduces** source permissions at query time vs. **corrects** them. Fix the source first |

---

## Keywords

- Microsoft Foundry, Foundry Tools, Azure AI services, Azure OpenAI
- Microsoft-managed keys, AES-256, FIPS 140-2, encrypted by default
- Customer-managed key, bring your own key (BYOK), Key Vault, Managed HSM, purge protection, wrap/unwrap key
- Disable local authentication, `disableLocalAuth`, key access disabled, keyless
- Private endpoint, public network access disabled, selected networks, trusted Azure services
- Managed virtual network, allow only approved outbound, data exfiltration
- Guardrails and controls, content filters, Prompt Shields, jailbreak, indirect prompt injection
- Approved models policy, eligibility requirements, deny preview models
- AI security posture management, AI bill of materials, Defender for AI Services
- Document-level access control, Azure AI Search, Foundry IQ, oversharing

---

## Related Services

- [[CertCrush Infrastructure 4 - Service Models, Containers and AI]] — why identity beats network for AI services
- [[AI and Copilot Security Architecture]]
- [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]]
- [[Key Vault]]
- [[Managed Identities]]
- [[Private Link]]
- [[Network Security Perimeter]]
- [[Azure Policy]]
- [[Microsoft Defender for Cloud]]
- [[Microsoft Defender XDR]]
- [[Purview]]
- [[Data Security Posture Management (DSPM)]]
- [[Securing IaaS and PaaS Services]]
- [[Shared Responsibility Model]]
- [[Microsoft Entra Agent ID]]
- [[Threat Modeling]]
- [[Microsoft Cloud Security Benchmark (MCSB)]]
- [[Double Key Encryption (DKE)]]
- [[Pluralsight SC-100 Course Lessons]]

---

## References

- [Azure OpenAI encryption of data at rest](https://learn.microsoft.com/en-us/azure/foundry-classic/openai/encrypt-data-at-rest): Microsoft Learn
- [Customer-managed keys for Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/concepts/encryption-keys-portal): Microsoft Learn
- [Customer-managed keys for Foundry Tools](https://learn.microsoft.com/en-us/azure/ai-services/encryption/cognitive-services-encryption-keys-portal): Microsoft Learn
- [Disable local authentication in Foundry Tools](https://learn.microsoft.com/en-us/azure/ai-services/disable-local-auth): Microsoft Learn
- [Configure virtual networks for Foundry Tools](https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-virtual-networks): Microsoft Learn
- [Configure managed virtual network for Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/managed-virtual-network): Microsoft Learn
- [Built-in policies for model deployment in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/model-deployment-policy): Microsoft Learn
- [Role-based access control for Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry): Microsoft Learn
- [Guardrails and controls overview in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview): Microsoft Learn
- [Prompt Shields in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/content-filter-prompt-shields): Microsoft Learn
- [AI threat protection in Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/ai-threat-protection): Microsoft Learn
- [AI security posture management](https://learn.microsoft.com/en-us/azure/defender-for-cloud/ai-security-posture): Microsoft Learn
- [Document-level access control in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview): Microsoft Learn
- [Specify security requirements for AI workloads (SC-100 Learn unit)](https://learn.microsoft.com/en-us/training/modules/specify-requirements-securing-saas-paas-iaas-services/6-evaluate-ai-services-security): Microsoft Learn
- [Design security for data used in AI workloads (SC-100 Learn unit)](https://learn.microsoft.com/en-us/training/modules/design-solutions-secure-organization-data/4a-design-security-data-ai-workloads): Microsoft Learn
- [[Exam Objectives]]
