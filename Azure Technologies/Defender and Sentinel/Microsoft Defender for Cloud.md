---
tags:
  - sc100
type: service
domain:
  - infrastructure
aliases:
  - Defender for Cloud
  - MDC
  - Azure Security Center
  - ASC
---

# Microsoft Defender for Cloud

> [!IMPORTANT]
> - **Defender for Cloud protects cloud resources. Defender XDR protects people, devices, email and apps.**
> - **Two jobs: find weak settings (CSPM) and catch attacks on running resources (CWPP).**
> - **A recommendation says "fix this". An alert says "someone is attacking".**
> - **Exam trap:** **Microsoft 365 E5 doesn't cover Azure VMs, SQL or storage.** Those need Defender for Cloud plans.

## Purpose

Microsoft's **CNAPP** (Cloud-Native Application Protection Platform). It assesses posture (CSPM) and protects running workloads (CWPP) across Azure, AWS, GCP and on-prem (via [[Azure Arc]]), and adds DevOps, data and permissions signals.

> Hub note. The details live in the linked notes; this page is the map.

---

## Why Architects Choose It

- **One platform for multicloud posture and workload protection**: Azure natively, AWS/GCP via connectors, on-prem via Arc.
- **Posture built on [[Azure Policy]]**: standards (MCSB by default) → recommendations → Secure Score. Governance and scoring use the same engine.
- **Risk-based prioritization**: the Cloud Security Graph correlates misconfigurations, vulnerabilities, exposure, identities and sensitive data into **attack paths**, instead of a flat list.
- **SOC integration**: alerts flow into [[Microsoft Defender XDR]] and [[Microsoft Sentinel]]. Defender for Cloud is also surfaced in the **Defender portal** ([[Microsoft Security Exposure Management|Exposure Management]] / Cloud infrastructure).
- **Billed on the Azure subscription**, per protected resource. It isn't part of any Microsoft 365 license (see [[Microsoft 365 Licensing]]).

---

## Capability Map

| Pillar | What it does | Deep-dive note |
| --- | --- | --- |
| **CSPM** (Foundational free / Defender CSPM paid) | Secure Score, MCSB, recommendations, attack paths, Cloud Security Explorer, agentless scanning | [[Security Posture Assessments]] |
| Secure Score | Weighted score from recommendations | [[Secure Score Mechanics]] |
| Recommendations | Findings: MITRE ATT&CK mapping, Quick fix, exempt, governance | [[Defender for Cloud Recommendations]] |
| Regulatory compliance | Named standards (PCI, ISO, NIST, custom) | [[Assigning Regulatory Compliance Standards]] |
| **CWPP** (workload plans) | Servers P1/P2, Containers, SQL/Databases, Storage, App Service, Key Vault, Resource Manager, APIs, AI services | [[Cloud Workload Protection (CWPP)]] |
| CSPM + CWPP together | Cloud Security Graph, attack paths, EASM | [[CSPM and CWPP]] |
| **DSPM** | Sensitive data discovery and exposure in cloud stores | [[Data Security Posture Management (DSPM)]] |
| **DevOps security** | GitHub / Azure DevOps / GitLab connectors: IaC, secrets and code scanning, code-to-cloud mapping | [[DevOps Security]] |
| Containers | Image scanning, runtime, Kubernetes posture | [[Container and Kubernetes Security]] |
| **CIEM** | Over-permissioned identities across clouds. Part of Defender CSPM; the separate Entra Permissions Management product is retired | [[Securing Privileged Access]] |
| EASM | Unknown internet-facing assets | [[External Attack Surface Management (EASM)]] |
| AI security posture | AI-SPM, threat protection for AI services | [[AI and Copilot Security Architecture]] |
| Automation | Workflow automation (→ Logic Apps), continuous export (→ Event Hubs / Log Analytics), REST API | [[Defender for Cloud Workflow Automation]], [[Defender for Cloud REST API]], [[Logic Apps]], [[Azure Event Hubs]] |
| Querying | KQL over posture data | [[Azure Resource Graph]] |
| Hybrid onboarding | Non-Azure servers/K8s/SQL | [[Azure Arc]] |

---

## Key Server-Side Features (Defender for Servers)

| Feature | Plan |
| --- | --- |
| [[Microsoft Defender for Endpoint\|Defender for Endpoint]] integration (EDR) | P1 + P2 |
| **JIT VM access** (management ports) | **P2** |
| File integrity monitoring | P2 |
| Agentless vulnerability/secret/malware scanning | P2 (also Defender CSPM) |
| Free data ingestion allowance to Log Analytics | P2 |
| Update recommendations (missing OS patches) | Surfaced as recommendations; patch with [[Azure Update Manager]] |

---

## When to Use

- Posture management and compliance across Azure + AWS + GCP + on-prem.
- Runtime protection of IaaS/PaaS/containers/data services.
- Prioritizing cloud risk by attack path and exposure.
- Feeding cloud alerts into a unified SOC (XDR/Sentinel).

## When NOT to Use

- Users, endpoints, email, SaaS apps → [[Microsoft Defender XDR]] products (Endpoint, Office 365, Identity, Cloud Apps).
- SIEM/log correlation across all sources → [[Microsoft Sentinel]].
- Enforcing configuration at deploy time on its own → [[Azure Policy]] (Deny effect). Defender for Cloud *reports* on it and can offer Enforce/Deny.
- Microsoft 365 tenant posture → Microsoft Secure Score ([[Security Scoring Dashboards]]).

---

## Architecture

```mermaid
flowchart LR
    subgraph Sources["Environments"]
        Az["Azure subscriptions"]
        AWS["AWS / GCP<br/>(OIDC connectors)"]
        OnP["On-prem / other<br/>(Azure Arc)"]
        Dev["GitHub / Azure DevOps / GitLab"]
    end
    Sources --> MDC["Microsoft Defender for Cloud"]
    MDC --> CSPM["CSPM<br/>MCSB → recommendations → Secure Score<br/>attack paths, compliance"]
    MDC --> CWPP["CWPP plans<br/>Servers, Containers, DBs, Storage..."]
    CWPP --> Alerts["Security alerts"]
    Alerts --> XDR["Defender XDR / Sentinel"]
    CSPM --> Gov["Governance, Enforce/Deny,<br/>workflow automation"]
```

---

## Architecture Decisions

```
Need cloud posture / Secure Score / MCSB?
  ↓
Foundational CSPM (free) → Defender CSPM for attack paths, agentless, DSPM, compliance

Need runtime protection for a workload?
  ↓
Enable the matching CWPP plan (Servers P2 for EDR + JIT + FIM)

AWS / GCP?          → multicloud connector
On-prem servers?    → Azure Arc first

Need to know how a weakness could be exploited?
  ↓
Open the recommendation (MITRE ATT&CK tactics/techniques)

Need incidents correlated with endpoint/identity/email?
  ↓
Defender XDR / Sentinel
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| Defender for Cloud vs. [[Microsoft Defender XDR]] | Cloud **resources** (Azure/AWS/GCP/servers/containers/PaaS) vs. **users, endpoints, email, identity, SaaS**. They share the Defender portal and incident queue. |
| Defender for Cloud vs. [[Microsoft Sentinel]] | CNAPP generating alerts vs. SIEM/SOAR correlating everything |
| Defender for Cloud vs. [[Azure Policy]] | Assessment, scoring and protection vs. the rule engine underneath (MCSB is an Azure Policy initiative) |
| Foundational CSPM vs. Defender CSPM | Free baseline vs. paid attack paths, agentless scanning, DSPM, compliance, governance (see [[Security Posture Assessments]]) |
| Recommendation vs. alert | Posture weakness vs. detected threat activity |
| Defender for Cloud Secure Score vs. Microsoft Secure Score | Azure/multicloud resource posture vs. M365 identity/app/device posture |
| Azure Security Center vs. Defender for Cloud | Old name (plus "Azure Defender" for the paid plans) vs. the current name |

---

## AZ-500 Overlap

AZ-500 covered enabling plans, reading Secure Score, remediating recommendations, JIT VM access, workflow automation and regulatory compliance at subscription level. That's assumed.

## What's New in SC-100

- Design Defender for Cloud as an **org-wide multicloud CNAPP**: connectors, Arc, management-group scope, plan selection per workload.
- **Prioritize by risk** (attack paths, Exposure Management), not by recommendation count.
- **Evaluate compliance** against named standards, and extend with custom standards/recommendations.
- Integrate with the unified SOC (Defender portal, XDR, Sentinel).
- Foundational CSPM is free, but **confirm it's on for new subscriptions**: an opt-in change was announced for October 2026, then removed from Learn (see [[Security Posture Assessments]]).

---

## Exam Tips

- "Protect Azure VMs/SQL/storage" → Defender for Cloud plans. **Not** M365 E5.
- "Assess AWS/GCP" → connectors. "On-prem" → Arc first.
- "Attack paths / agentless scanning / DSPM" → **Defender CSPM** (paid).
- "JIT" or "file integrity monitoring" on servers → **Defender for Servers Plan 2**. EDR alone → **Plan 1** is enough.
- "MITRE tactics for a misconfiguration" → review the **recommendation**.
- "Prove compliance to PCI/ISO" → regulatory compliance dashboard, not Secure Score.
- "Evaluate and remediate alerts with workflow automation, minimal development" → **Logic Apps** ([[Defender for Cloud Workflow Automation]]). Not Functions, Event Hubs or Azure Monitor webhooks.
- "Stream alerts/recommendations to a third-party SIEM" → continuous export → **Event Hubs**.

## Common Exam Confusion

- **Defender for Cloud vs. Defender XDR**: resources vs. users/endpoints/email/SaaS.
- **Secure Score (Defender for Cloud) vs. Microsoft Secure Score**: same name, different scope.
- **Recommendation vs. alert**, and **initiative vs. recommendation** (see [[Defender for Cloud Recommendations]]).
- **Servers Plan 1 vs. Plan 2**: P2 adds JIT, FIM, agentless scanning and the data ingestion benefit.

---

## Keywords

- CNAPP, CSPM, CWPP, DSPM, CIEM
- Foundational CSPM vs. Defender CSPM
- Secure Score, MCSB, regulatory compliance dashboard
- Recommendations vs. security alerts
- Attack path analysis, Cloud Security Explorer, Cloud Security Graph
- Defender for Servers P1/P2, JIT VM access, FIM
- Multicloud connectors, Azure Arc
- Workflow automation, continuous export
- Azure Security Center (old name)

---

## Related Services

- [[Defender for Cloud vs Defender for Endpoint]] — side by side, including SQL and web filtering
- [[Defender for Cloud Alerts]] — severity, suppression rules, email notifications, routing to Defender XDR / Sentinel
- [[Defender Cheat Sheet]] — every Defender product and plan on one page
- [[Licenses and Tiers]] — Foundational vs. Defender CSPM, Servers P1 vs. P2, and what E5 doesn't cover
- [[Defender for APIs]] — the plan for APIs in API Management (not the Defender for Cloud REST API)
- [[Defender for Cloud REST API]] — managing Defender for Cloud from code
- [[REST APIs and Security Data Flows]]
- [[Security Posture Assessments]]
- [[Cloud Workload Protection (CWPP)]]
- [[CSPM and CWPP]]
- [[Defender for Cloud Recommendations]]
- [[Secure Score Mechanics]]
- [[Assigning Regulatory Compliance Standards]]
- [[Defender for Cloud REST API]]
- [[Defender for Cloud Workflow Automation]]
- [[Logic Apps]]
- [[Azure Event Hubs]]
- [[Microsoft Cloud Security Benchmark (MCSB)]]
- [[Azure Policy]]
- [[Azure Arc]]
- [[Azure Resource Graph]]
- [[Data Security Posture Management (DSPM)]]
- [[External Attack Surface Management (EASM)]]
- [[DevOps Security]]
- [[Container and Kubernetes Security]]
- [[Microsoft Defender XDR]]
- [[Microsoft Sentinel]]
- [[Microsoft Defender]]
- [[Securing IaaS and PaaS Services]]
- [[Azure Update Manager]]
- [[Microsoft 365 Licensing]]
- [[Defender for Cloud Threat Intelligence Reports]]
- [[Azure App Service]]

---

## References

- [What is Microsoft Defender for Cloud?](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction) — Microsoft Learn
- [Security policies, standards and recommendations](https://learn.microsoft.com/en-us/azure/defender-for-cloud/security-policy-concept) — Microsoft Learn
- [Defender for Servers plan options](https://learn.microsoft.com/en-us/azure/defender-for-cloud/plan-defender-for-servers-select-plan) — Microsoft Learn
- [Defender for Servers overview (plan features)](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-servers-overview) — Microsoft Learn
