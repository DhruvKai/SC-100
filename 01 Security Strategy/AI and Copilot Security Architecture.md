---
tags:
  - sc100
type: concept
domain:
  - best-practices
  - ops-identity-compliance
  - infrastructure
  - apps-data
---

# AI and Copilot Security Architecture

> [!IMPORTANT]
> - First ask: are we **protecting AI**, or **using AI to protect** something else? Only the second is Security Copilot.
> - **Microsoft 365 Copilot sees what the user can already see.** It doesn't break permissions, it exposes bad ones. Fix oversharing before rollout.
> - **Prompt Shields blocks** the attack. **Defender for Cloud detects** it and raises an alert.
> - An AI agent that acts on its own needs its own identity → **Entra Agent ID**.
> - **Exam trap:** "Block a jailbreak" → **Prompt Shields**. **Defender for Cloud** only raises an alert **after** it happened.

## Purpose

How generative AI and Copilot reshape SC-100 architecture in two directions: AI as a new workload to secure (data, apps, agents) and AI as a new capability that secures other things ([[Microsoft Security Copilot]]).

---

## Why Architects Choose It

- AI adoption is happening regardless of security readiness — [[Cloud Adoption Framework (CAF)|CAF]]'s Secure AI guidance treats this as "secure what's being adopted," not "block AI."
- [[Microsoft Security Copilot|Security Copilot]] gives defenders a productivity lift (natural-language KQL, incident summarization, guided response) embedded in tools the SOC already uses, not a new console.
- Microsoft 365 Copilot doesn't grant new access — it *inherits* the signed-in user's existing permissions, turning pre-existing oversharing into an immediately discoverable, exploitable leak. Data governance becomes a prerequisite, not hygiene.
- Autonomous AI agents need their own identity primitive — reusing a shared service principal or embedding secrets in agent code doesn't scale, audit, or support least privilege.

---

## When to Use

- Rolling out Microsoft 365 Copilot, Copilot Chat, or any enterprise generative AI tool — run a [[Data Security Posture Management (DSPM)|Purview DSPM]] data risk assessment first.
- Equipping a SOC with faster triage and investigation — Security Copilot embedded in [[Microsoft Defender XDR]] / [[Microsoft Sentinel]] / [[Entra ID]] / Intune / Purview.
- Building or hosting custom generative AI apps on Azure AI Foundry — [[Microsoft Defender for Cloud]] AI security posture management (AI-SPM) and AI threat protection.
- Any AI agent that authenticates, calls tools, or acts autonomously — provision it through [[Microsoft Entra Agent ID]], not a shared app registration.

---

## When NOT to Use

- Treating Microsoft 365 Copilot as low-risk because "it's just a chat interface" — it surfaces any content the signed-in user can already reach.
- Standing up Security Copilot without planning Security Compute Unit (SCU) capacity and workspace RBAC — uncontrolled cost and access sprawl follow.
- Managing agent identities by hand through app registrations once agent counts grow — that's the scaling problem Agent ID blueprints solve.

---

## Data Security Posture Management (DSPM) for AI

> [!TIP]
> Run the **data risk assessment before** you turn Copilot on. It finds the files that too many people can open.

- Within [[Data Security Posture Management (DSPM)|Purview DSPM]], AI risk lives in a dedicated **AI observability** page — an inventory of AI apps and agents (including [[Microsoft Agent 365]]) active in the last 30 days, with high-risk counts and sensitive-interaction breakdowns.
- **Data Risk Assessments** (under Discover) are the standard pre-Copilot-rollout check — they scan for oversharing (e.g., an over-permissioned SharePoint site) that Copilot would otherwise surface to any user who can already reach it.
- **Activity explorer → AI activities** tracks individual genAI prompts/responses for sensitive-information matches and DLP rule hits, feeding investigation and compliance workflows.
- "DSPM for AI" as a standalone product is now the **classic**, deprecated predecessor — current guidance folds AI risk into the unified Purview DSPM experience above.

For DSPM's general, non-AI data-estate scope — and its comparison to Defender for Cloud's data-aware security posture — see [[Data Security Posture Management (DSPM)]].

---

## Azure AI Services Security

> [!TIP]
> **Jailbreak** = the **user** tries to trick the model. **Indirect prompt injection** = a **document or web page** tricks it. Prompt Shields covers both.

> **Naming:** Azure AI Foundry is now **Microsoft Foundry**. Study material uses both names.

Securing the AI service itself — Azure OpenAI, Azure AI Foundry, and the broader Azure AI services family — as a PaaS workload, following the same network/identity/encryption pattern used everywhere else in this vault, plus AI-specific content filtering that has no equivalent on a normal PaaS resource.

- **Content Safety / Prompt Shields** — Azure AI Content Safety filters harmful content (hate, violence, sexual, self-harm) in both prompts and model output. **Prompt Shields** specifically detects and blocks **jailbreak attempts** (a user directly trying to override system instructions) and **indirect prompt injection** (malicious instructions hidden in third-party content the model processes — a document, email, or web page it's asked to summarize) — the concrete, in-line *preventive* control for the "prompt injection" threat category, distinct from Defender for Cloud's out-of-band *detective* layer (see Comparison). Full AI-specific threat taxonomy (prompt injection, excessive agency, etc.) is in [[Threat Modeling]].
- **Network isolation** — disable public network access on Azure OpenAI/AI Foundry resources by default, then use **Private Link** (same pattern as [[Securing IaaS and PaaS Services]]); the **Foundry resource** also supports a **managed virtual network** (covering Agent Service compute) with modes *allow internet outbound*, *allow only approved outbound* or *disabled*. Approved outbound limits data exfiltration. It's set when the resource is created and **can't be disabled later**. Full control-by-control guide: [[Securing AI Services (Microsoft Foundry)]].
- **Customer-managed keys (CMK)** — encrypt fine-tuned models and stored training data with a customer-managed key in [[Key Vault]] instead of the Microsoft-managed default, the same CMK decision already covered in [[Data Classification and Protection]].
- **RBAC for Foundry** — assign roles at the **Foundry resource** or **project** scope to separate *who can change the model* from *who can only use it*:
  - **Foundry Agent Consumer**: calls agent endpoints only
  - **Foundry User** (was Azure AI User): builds in projects, can't manage models or assign roles
  - **Foundry Project Manager**: builds, publishes agents, can assign only Foundry User
  - **Foundry Account Owner**: creates projects and manages models, can't build in them
  - **Foundry Owner**: all of the above
- **Data-use guarantee** — prompts and completions sent to Azure OpenAI are **not** used to train the underlying foundation models and aren't shared with other customers — a specific, testable compliance/data-residency fact that distinguishes an enterprise Azure AI deployment from a public consumer AI product.

---

## AI Shared Responsibility

> [!TIP]
> When Microsoft hosts the model, **Microsoft runs it. You own what goes in, who can use it, and what its agents may do.**

Extends the general [[Shared Responsibility Model]] to the three AI deployment shapes actually in play — same top-row logic (data/access always customer-owned), applied to AI-specific layers:

| Responsibility | Microsoft 365 Copilot (SaaS AI) | Azure OpenAI / AI Foundry (PaaS AI) | Customer-hosted model (IaaS/custom) |
| --- | --- | --- | --- |
| Foundation model weights, training infra | Microsoft | Microsoft | Customer |
| Hosting infrastructure, platform patching | Microsoft | Microsoft | Customer |
| Fine-tuning/training data, prompts, system instructions | Customer | Customer | Customer |
| Network isolation, RBAC, CMK config | N/A (SaaS-managed) | Customer | Customer |
| Data governance/permissions (oversharing) | Customer | Customer | Customer |
| Content-safety config (Content Safety/Prompt Shields) | Microsoft-managed default | Customer-configured | Customer-configured |
| Agent permission scoping | Customer (via Agent ID) | Customer (via Agent ID) | Customer (via Agent ID) |

- The three responsibility items with **no pre-AI equivalent** — and that are never Microsoft's to own regardless of deployment shape — are training/fine-tuning data provenance, prompt-injection defense configuration, and agent permission scoping. Every other row maps onto the classic IaaS/PaaS/SaaS split in [[Shared Responsibility Model]].
- Microsoft 365 Copilot's row for data governance is the same "SaaS data stays customer-owned" fact that makes oversharing a Copilot risk in the first place (see Purpose above) — the shared-responsibility split is *why* the DSPM data risk assessment is the customer's job, not Microsoft's.
- Moving from a customer-hosted model down to Azure OpenAI/AI Foundry removes infrastructure and patching burden, the same way PaaS removes it for any other workload — it does not remove responsibility for what's actually said to, or done by, the model.

---

## Architecture

```mermaid
flowchart TD
    AI["AI adoption"] --> Attack["AI as attack surface<br/>(secure the AI workload)"]
    AI --> Defense["AI as a defense capability<br/>(AI-assisted security)"]

    Attack --> M365C["Microsoft 365 Copilot<br/>data oversharing risk"]
    Attack --> CustomAI["Custom AI apps<br/>(Azure AI Foundry)"]
    Attack --> AgentID["Agent identities"]

    M365C --> DSPM["Purview DSPM<br/>(AI observability)"]
    CustomAI --> AISPM["Defender for Cloud<br/>AI-SPM + AI threat protection<br/>(detect, out-of-band)"]
    CustomAI --> Native["AI-service-native controls:<br/>Content Safety/Prompt Shields (prevent, in-line),<br/>network isolation, CMK, RBAC"]
    AgentID --> Ent["Microsoft Entra Agent ID<br/>+ Conditional Access + Identity Governance"]

    Defense --> SecCopilot["Microsoft Security Copilot"]
    SecCopilot --> Embedded["Embedded: Defender XDR, Sentinel,<br/>Entra, Intune, Purview"]
    SecCopilot --> Standalone["Standalone portal"]
```

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Deploying M365 Copilot or a genAI app on org data?"] -->|Yes| A1["Purview DSPM:<br/>data risk assessment first"]
    Q1 -->|No| Q2["Building/hosting a custom AI app?"]
    Q2 -->|Yes| A2["Defender for Cloud AI-SPM<br/>+ AI threat protection"]
    A2 --> Q2b["Need to block jailbreak/prompt injection<br/>in-line, before it reaches the model?"]
    Q2b -->|Yes| A2b["Content Safety + Prompt Shields<br/>(in-line, preventive)"]
    Q2 -->|No| Q3["Agent authenticates or acts autonomously?"]
    Q3 -->|Yes| A3["Microsoft Entra Agent ID<br/>+ Conditional Access + governance"]
    Q3 -->|No| Q4["Need faster SOC triage/investigation?"]
    Q4 -->|Yes| A4["Microsoft Security Copilot<br/>(embedded or standalone)"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| Security Copilot vs. Microsoft 365 Copilot | SOC assistant embedded in Defender/Sentinel/Entra/Intune/Purview, measured in Security Compute Units (SCUs), vs. productivity assistant embedded in Office apps, licensed per user, inheriting the signed-in user's existing data permissions. Different products despite the shared name. |
| Defender for Cloud AI-SPM vs. AI threat protection | Posture: assesses configuration/attack paths *before* an incident, vs. runtime: detects active threats (prompt injection, jailbreak, data leakage, credential theft), feeding [[Microsoft Defender XDR]]. Same split as CSPM vs. CWPP elsewhere in [[Microsoft Defender for Cloud]]. |
| Microsoft Entra Agent ID vs. service principal / managed identity | Those authenticate an application or resource; Agent ID is purpose-built for autonomous agents — identity blueprints provision them at scale with parent-child relationships, governed by the same [[Conditional Access]] and Identity Governance controls used for human identities. |
| MCSB v2 AI Security domain vs. Defender for Cloud AI-SPM | [[Microsoft Cloud Security Benchmark (MCSB)\|MCSB]] is the baseline defining what good AI security looks like (MCSB v2 is still **preview**; its AI domain has seven controls, including approved models, layered content filtering, least privilege for agent functions and human-in-the-loop); AI-SPM is the tool that assesses and enforces against it — same Plan/Monitor/Establish relationship MCSB has with every other domain. |
| Content Safety/Prompt Shields vs. Defender for Cloud AI threat protection | Content Safety/Prompt Shields runs **in-line**, inside the AI service's own request/response pipeline — it blocks harmful content or a jailbreak/injection attempt *before* the model ever processes it or a user ever sees the output. AI threat protection is **out-of-band** — it analyzes Azure resource telemetry after the fact and raises an alert in [[Microsoft Defender XDR]]. Same prevent-vs-detect split as AI-SPM vs. AI threat protection, one layer closer to the actual request. |

---

## AZ-500 Review

Not covered at all — Security Copilot, Copilot data risk tooling, Agent ID, Defender for Cloud's AI-specific posture/threat protection, and Azure AI services' own controls (Content Safety, Prompt Shields, AI Foundry network isolation/RBAC) all shipped after AZ-500's scope. Underlying mechanisms (Conditional Access, Purview, Defender for Cloud, Private Link, CMK, RBAC) are still AZ-500 fundamentals; only the AI-specific application of them is new.

---

## What's New for SC-100

- Split "securing AI" into two exam-tested problems: securing AI as a *workload* (data, custom apps, agents) vs. using AI as a *security capability* (Security Copilot).
- Know agent identity as a distinct, governable identity class in [[Entra ID]] — not interchangeable with service principals or [[Managed Identities|managed identities]] — now reachable by [[Conditional Access]] and Identity Governance.
- Recognize Purview DSPM's Data Risk Assessment as the standard pre-Copilot-rollout answer to oversharing risk, not DLP alone.
- Know Defender for Cloud's AI-SPM/AI threat protection as the AI-specific extension of the CSPM/CWPP model already covered in [[Security Posture Assessments]] — same pattern, new workload type.
- Tie AI security decisions back to [[Cloud Adoption Framework (CAF)|CAF]]'s AI adoption lifecycle (Strategy → Plan → Ready → Govern → Secure → Manage) for strategy-level questions.
- Recognize Content Safety/Prompt Shields as the concrete, in-line answer to prompt-injection scenarios — Defender for Cloud's AI threat protection detects after the fact, it doesn't block the request itself.
- Apply the same PaaS network/identity/encryption pattern (Private Link, CMK, RBAC) used across the rest of the vault to Azure OpenAI/AI Foundry — it isn't a special case, just a new resource type wearing the same controls.
- Extend the [[Shared Responsibility Model]] explicitly to AI — a scenario naming Microsoft 365 Copilot, Azure OpenAI, or a customer-hosted model expects you to place training data, prompts, content-safety config, and agent permissions correctly, not just infrastructure/OS.

---

## Licensing and Status (checked 2026-12-04)

- **[[Microsoft Security Copilot|Security Copilot]]**: Microsoft 365 **E5/E7** includes 400 SCUs a month per 1,000 licenses, up to 10,000. Everyone else provisions SCUs.
- **[[Microsoft Entra Agent ID]]**: available to all Entra customers. Extending Entra security features to agents needs **Microsoft Agent 365**.
- **[[Microsoft Agent 365]]**: the control plane for AI agents (registry, lifecycle, plus Entra, Purview and Defender controls for agents). Generally available for commercial customers, per user. Included in Microsoft 365 E7, otherwise a standalone subscription on eligible M365 plans (Microsoft recommends E5 as the prerequisite).

---

## Exam Tips

- "Assess data oversharing risk before a Copilot rollout" → Purview DSPM Data Risk Assessment, not Conditional Access or DLP alone.
- "Assistant embedded in Defender/Sentinel, capacity billed in compute units" → Security Copilot, not Microsoft 365 Copilot.
- "Authenticate and govern an autonomous AI agent at scale" → Microsoft Entra Agent ID with identity blueprints, not a shared service principal.
- Expect AI scenarios blended with an existing SC-100 topic (sensitivity labels, Conditional Access, Zero Trust) rather than AI tested in isolation.
- "Block a jailbreak or prompt injection attempt before it reaches the model" → Content Safety/Prompt Shields, not Defender for Cloud (which only detects after telemetry is emitted).
- "Restrict who can deploy/change a model vs. who can only call it" → a Foundry role scoped to the resource or project (e.g. Foundry User), not a broad Contributor role.
- "Encrypt fine-tuned model data with org-controlled keys" → customer-managed keys in Key Vault, the same CMK pattern as any other PaaS data store.
- "Who is responsible for the training data, prompts, and agent permissions?" → the customer, at every AI deployment shape (SaaS, PaaS, or customer-hosted) — Microsoft's ownership only ever covers the foundation model and infrastructure.

---

## Common Exam Confusion

- **Security Copilot vs. Microsoft 365 Copilot** — see Comparison table; the exam relies on candidates conflating "Copilot" as one product.
- **AI-SPM vs. AI threat protection** — posture/pre-incident vs. runtime/active-incident, same pattern as CSPM vs. CWPP.
- **Agent identity vs. workload identity** — agents are a governed *subset* of non-human identity, not a replacement term for service principals or managed identities.
- **Content Safety/Prompt Shields vs. Defender for Cloud AI threat protection** — in-line prevention inside the request pipeline vs. out-of-band detection after telemetry is emitted; see Comparison above.

---

## Keywords

- Microsoft Security Copilot, Security Compute Units (SCU), embedded vs. standalone experiences
- Microsoft 365 Copilot data security and compliance
- Microsoft Purview DSPM, AI observability, Data Risk Assessment, oversharing
- Microsoft Entra Agent ID, agent identity, identity blueprint
- AI security posture management (AI-SPM), AI threat protection
- Prompt injection, jailbreak, data leakage, data poisoning, credential theft
- Microsoft Agent 365, shadow AI / shadow agents
- MCSB v2 AI Security domain, CAF Secure AI adoption lifecycle
- Azure AI Content Safety, Prompt Shields
- Jailbreak (direct) vs. indirect prompt injection
- Microsoft Foundry (was Azure AI Foundry): managed virtual network, customer-managed keys, Foundry roles
- AI shared responsibility: SaaS Copilot vs. PaaS Azure OpenAI/AI Foundry vs. customer-hosted model

---

## Related Services

- [[Microsoft Cloud Security Benchmark (MCSB)]]
- [[Cloud Adoption Framework (CAF)]]
- [[Conditional Access]]
- [[Microsoft Defender for Cloud]]
- [[Microsoft Sentinel]]
- [[Purview]]
- [[Data Security Posture Management (DSPM)]]
- [[Security Posture Assessments]]
- [[Zero Trust]]
- [[Entra ID]]
- [[Microsoft Entra Agent ID]]
- [[Microsoft Security Copilot]]
- [[Threat Intelligence]]
- [[Securing Microsoft 365]]
- [[Threat Modeling]]
- [[Key Vault]]
- [[Private Link]]
- [[Securing IaaS and PaaS Services]]
- [[Data Classification and Protection]]
- [[Shared Responsibility Model]]
- [[Securing AI Services (Microsoft Foundry)]]
- [[Pluralsight SC-100 Course Lessons]]

---

## References

- [What is Microsoft Security Copilot?](https://learn.microsoft.com/en-us/copilot/security/microsoft-security-copilot) — Microsoft Learn
- [What is Microsoft Entra Agent ID?](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id) — Microsoft Learn
- [Use Microsoft Purview to manage data security & compliance for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/purview/ai-m365-copilot) — Microsoft Learn
- [Prevent oversharing with DSPM for AI data risk assessments](https://learn.microsoft.com/en-us/purview/data-security-posture-management-oversharing) — Microsoft Learn
- [AI security posture management - Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/ai-security-posture) — Microsoft Learn
- [Secure AI - Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai/secure) — Microsoft Learn
- [Azure AI Content Safety overview](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview) — Microsoft Learn
- [Prompt Shields in Azure AI Content Safety](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/jailbreak-detection) — Microsoft Learn
- [Azure AI Foundry network isolation](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/configure-private-link) — Microsoft Learn
- [[Exam Objectives]]
