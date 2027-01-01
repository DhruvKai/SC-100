---
tags:
  - sc100
type: service
domain:
  - ai-security
  - governance
aliases:
  - Agent 365
  - A365
---

# Microsoft Agent 365

> [!IMPORTANT]
> - **Agent 365 is the "control tower" for AI agents.** One place to see every agent, who owns it, what it can reach, and whether it's behaving.
> - **It doesn't invent new security tools.** It extends the ones you already have to agents: **Entra** (identity and access), **Purview** (data), **Defender** (threats), managed from the **Microsoft 365 admin center**.
> - **Agent ID = the agent's identity card. Agent 365 = the management and security layer on top of it.**
> - **Exam trap:** **Agent ID** gives the identity. Conditional Access and governance for agents need the **Agent 365** licence.

## Purpose

A Microsoft 365 service that provides a **centralized control plane for AI agents**: discover, govern, secure and monitor agents from Microsoft, partners and your own teams across their lifecycle.

---

## In plain words

- Companies now run many AI agents: built in Copilot Studio, built in Foundry, bought from vendors, or set up by staff without asking IT (**shadow agents**).
- Each agent can read data and take actions, much like an employee. Agent 365 treats agents **like employees**: they get an identity, an owner, access rules, data rules, monitoring and an end-of-life process.
- Microsoft calls it "**the observability platform for AI**". The service description calls it a "**centralized control plane for AI agents**". MCRA calls it a "**unified control plane for all AI agents throughout their lifecycle**".

---

## Memory Hooks

| If the question says… | Think |
| --- | --- |
| "Inventory / registry of all agents", "shadow agents", "agent sprawl" | **Agent 365** (Agent Registry) |
| "Conditional Access / risk detection for agents" | **Entra Agent ID** features, **licensed through Agent 365** |
| "DLP, sensitivity labels, insider risk for agents" | **Purview** via Agent 365 |
| "Detect attacks on agents", "block malicious tool calls", "hunt across agents" | **Defender** via Agent 365 |
| "Govern agents built in Copilot Studio, Foundry and third-party platforms" | **Agent 365** |
| "Give the agent an identity" | [[Microsoft Entra Agent ID]] |

---

## Capabilities: who delivers what

Microsoft groups it into **four pillars: management, governance, security, business value**.

| Capability | Delivered by | What it does |
| --- | --- | --- |
| **Agent Registry / Agent Map** | Microsoft 365 admin center | Inventory of all agents (Microsoft, partner, in-house). **Connected Platforms** sync third-party agents in |
| **Identity** | [[Microsoft Entra Agent ID]] | Each agent gets a managed identity |
| **Access control** | Entra | [[Conditional Access]] and [[Identity Protection]] for agents, access packages, lifecycle workflows. Intune adds device compliance; [[Global Secure Access]] monitors agent network traffic |
| **Data security** | [[Purview]] | DLP, sensitivity labels, [[Data Security Posture Management (DSPM)\|DSPM]] AI observability, [[Insider Risk Management]], audit, eDiscovery, Compliance Manager |
| **Threat protection** | [[Microsoft Defender]] | Agent posture management, threat detection, **blocking of risky tool invocations**, investigation and hunting; shadow AI on endpoints |
| **Observability** | Defender + admin center | Unified agent observability logs; usage insights (Agent overview, Agent Card) |
| **Lifecycle** | Admin center (+ Entra lifecycle workflows) | Publish, deploy, block, delete, approve, **reassign owner** |
| **Tools governance** | Admin center | **Tools Registry** for plugins, skills and **MCP servers**; control which tools agents can use |
| **Cost / business value** | Admin center | Spending policies, Copilot Credits, business analytics (preview) |

Microsoft's security framing: a "**distributed security model with centralized visibility**". Each existing product enforces its own controls; Agent 365 gives one view.

---

## Licensing

- **Generally available** for commercial customers, **licensed per user**.
- **Included in Microsoft 365 E7**, or bought as a **standalone subscription** on top of eligible Microsoft 365 plans. Microsoft says it "works best" with **Microsoft 365 E5 as a prerequisite**.
- Features are split into **Core** and **Premium**; most governance, Purview and Defender capabilities are Premium.
- **Conditional Access for agents** needs Agent 365 (E7, or Agent 365 + at least Entra ID P1 / M365 E3). See [[Microsoft Entra Agent ID]] and [[Microsoft 365 Licensing]].
- Since 1 July 2026, **AI agent discovery and posture in Defender** need an Agent 365 licence (see [[Pluralsight SC-100 Course Lessons]]).

---

## Where it appears in MCRA (June 2026)

| MCRA view | Agent 365's role |
| --- | --- |
| Capabilities diagram | Governance: control plane for agents built in **Copilot Studio, Foundry and third-party** solutions |
| Attack chain | **Security Copilot + Agent 365** span the whole chain |
| Security operations | Part of **XDR** with Defender: one analyst workflow across **users, agents and other assets** |
| Adaptive access | **Policy signal source**: agent identity risk feeds Conditional Access |
| Data security architecture | Agent data risk |
| Roles | Posture, policy and compliance management |

See [[MCRA Deck Cheat Sheet]].

---

## Why Architects Choose It

- Agents are a **new identity type with real permissions**. Without inventory and ownership, they become ungoverned service accounts that act on their own.
- Reuses existing Entra, Purview and Defender investments instead of adding a separate AI-security stack.
- Covers agents across platforms (Microsoft, partner, custom), which a per-platform setting can't.
- Supports the AI-era version of [[Zero Trust]]: verify every agent's identity, give agents least privilege, assume every prompt and tool call can be hostile.

---

## When to Use

- An organization has (or expects) many agents across Copilot Studio, Foundry and third-party platforms.
- Need Conditional Access, risk detection or access reviews **for agents**.
- Need to find **shadow agents** and assign owners and sponsors.
- Need DLP and labels to apply to what agents read and produce.
- Need the SOC to investigate agent activity alongside user activity.

---

## When NOT to Use

- Securing the AI **model endpoint** itself (keys, network, encryption, content filters) → [[Securing AI Services (Microsoft Foundry)]].
- Discovering **AI SaaS apps** that users visit (ChatGPT etc.) → [[SaaS Application Discovery and Control|Defender for Cloud Apps]].
- Just giving an agent an identity, with no governance layer needed → [[Microsoft Entra Agent ID]] alone (available to all Entra customers).
- SOC automation **using** AI → [[Microsoft Security Copilot]] (AI *for* security, not security *for* AI).

---

## Architecture

```mermaid
flowchart TD
    Agents["AI agents<br/>Copilot Studio · Foundry · partner · custom · shadow"] --> A365["Microsoft Agent 365<br/>Control plane (M365 admin center)<br/>Registry · lifecycle · tools · cost"]
    A365 --> Entra["Entra<br/>Agent ID · Conditional Access · ID Protection · governance"]
    A365 --> Purview["Purview<br/>DLP · labels · DSPM · IRM · audit"]
    A365 --> Defender["Defender<br/>posture · detection · tool-call blocking · hunting"]
    Defender --> SOC["SOC: one workflow for users + agents"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| Agent 365 vs. [[Microsoft Entra Agent ID]] | Governance and security layer across Entra, Purview and Defender vs. the identity itself |
| Agent 365 vs. [[Microsoft Security Copilot]] | Security **for** agents vs. AI agents **for** security work |
| Agent 365 vs. Purview DSPM (AI) | Full agent control plane vs. the data-risk view of AI use (DSPM's AI observability is one component) |
| Agent 365 vs. [[Securing AI Services (Microsoft Foundry)\|Foundry security controls]] | Governs agents org-wide vs. secures the AI service resource (network, keys, content safety) |
| Agent 365 vs. Defender for Cloud Apps | Agents your organization runs vs. AI SaaS apps your users visit |

---

## AZ-500 Review

Not covered. AZ-500 knowledge of Entra roles, Conditional Access and Purview labels is reused here, now applied to agents.

---

## What's New for SC-100

- Agents are a **new identity and asset class** in MCRA (June 2026), the AI-era version of workload identities.
- The architect's job: make sure every agent has an **owner, a least-privilege identity, data controls and monitoring**, and that the SOC can see agent activity.
- Licensing is a design input: agent Conditional Access and Defender agent posture depend on Agent 365.

---

## Exam Tips

- "Single place to discover, govern and secure all agents" → **Agent 365**.
- "Apply Conditional Access to agents" → Entra Agent ID features **plus an Agent 365 licence**.
- "Agents built in Copilot Studio and Foundry need DLP" → Purview through Agent 365.
- Agent 365 extends **Entra + Purview + Defender**. If an answer offers a brand-new standalone AI firewall, be suspicious.

---

## Common Exam Confusion

- **Agent 365 vs. Entra Agent ID:** Agent ID is free for Entra customers and gives identity. Agent 365 is licensed and adds governance, data and threat controls.
- **Agent 365 vs. Security Copilot:** they appear together on the MCRA attack-chain slide but do opposite jobs.

---

## Keywords

- Microsoft Agent 365, A365
- Control plane for AI agents, observability platform for AI
- Agent Registry, Agent Map, Connected Platforms, Tools Registry
- Shadow agents, agent sprawl, agent owners and sponsors
- Conditional Access for agents, Microsoft 365 E7

---

## Related Services

- [[Microsoft Entra Agent ID]]
- [[AI and Copilot Security Architecture]]
- [[Purview]]
- [[Microsoft Defender]]
- [[Microsoft Defender XDR]]
- [[Conditional Access]]
- [[Data Security Posture Management (DSPM)]]
- [[Microsoft Security Copilot]]
- [[Microsoft 365 Licensing]]
- [[MCRA Deck Cheat Sheet]]

---

## References

- [Microsoft Agent 365 documentation](https://learn.microsoft.com/en-us/microsoft-agent-365/) — Microsoft Learn
- [Microsoft Agent 365 overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview) — Microsoft Learn
- [Microsoft Agent 365 service description](https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-agent-365/microsoft-agent-365) — Microsoft Learn
- [Agent 365 security](https://learn.microsoft.com/en-us/security/security-for-ai/agent-365-security) — Microsoft Learn
- MCRA deck, June 2026 (aka.ms/MCRA)
