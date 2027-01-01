---
tags:
  - sc100
type: cheat-sheet
domain:
  - ops-identity-compliance
---

# Azure Security Logging

> [!IMPORTANT]
> - **Activity log** = who created, changed or deleted a resource. **Resource log** = what happened inside it. **Entra logs** = who signed in and what changed in the directory.
> - **Nothing is sent anywhere until you add a diagnostic setting.** Do it at scale with Azure Policy.
> - **Inside a server you need an agent**: Azure Monitor Agent plus a data collection rule. Outside Azure, add Azure Arc.
> - **Exam trap:** **Turning on Defender for Servers doesn't send Windows events to Sentinel.** You need the agent plus a data collection rule.

Six core log sources architects combine into a centralized logging design.

## Log Sources

| Source                                | Plane          | What it captures                                                                                    |
| ------------------------------------- | -------------- | --------------------------------------------------------------------------------------------------- |
| Activity Log                          | Control plane  | Subscription-level record of every ARM Azure Resource Manager operation (who did what, when)        |
| Azure Resource Logs (Diagnostic logs) | Data plane     | Operations performed _within_ a resource (e.g. queries against a database, requests to a Key Vault) |
| Virtual Machines                      | Data plane     | Guest OS logs (Windows Event Log, Linux syslog) via Azure Monitor Agent                             |
| Azure Storage Analytics               | Data plane     | Insights on requests made to storage accounts                                                       |
| Network flow logs                     | Data plane     | Inbound/outbound traffic via network security groups or virtual networks                            |
| Microsoft Entra ID reports            | Identity plane | Sign-in activity, audit logs, and other directory activity                                          |

## Key Facts

- **Activity Log vs. Resource Log** is the core distinction: Activity Log = "was this resource created/modified/deleted" (control plane); Resource Log = "what happened inside the resource" (data plane). Both route to a Log Analytics workspace, Storage, or Event Hub via diagnostic settings.
- **Network flow logs**: NSG flow logs are retiring — new NSG flow logs can no longer be created (cutoff passed June 30, 2025), and existing ones retire September 30, 2027. **Virtual Network (VNet) flow logs** are the current recommended source; design new solutions around VNet flow logs, not NSG flow logs. Mechanics of the [[Network Watcher and Lighthouse|Network Watcher]] tooling underneath flow logs/Traffic Analytics live in [[Network Watcher and Lighthouse]], not repeated here.
- **Microsoft Entra ID reports** cover both sign-in logs (authentication events) and audit logs (directory changes — e.g., role assignments, app registrations).
- VM guest logs require the Azure Monitor Agent (AMA); Arc-enabled servers extend the same collection to hybrid/on-prem and multicloud VMs.

## Azure Monitor Data Source Categories

> [!TIP]
> No install needed → **Azure platform**. Agent → **infrastructure**. SDK in the code → **application**. You push it by REST API → **custom**.

The exam sorts monitoring data **by the tier it comes from**. Practice questions use the older Learn taxonomy (left column). The current Learn page groups the same data slightly differently (right column).

| Exam category | What it covers | Examples | Collected by | Current Learn grouping |
| --- | --- | --- | --- | --- |
| **Application** | **Performance and functionality of your app code**, on any platform (Azure, other cloud, on-prem) | Requests, page views, exceptions, dependencies, traces, app metrics | **Application Insights** | Apps and workloads → Application data |
| **Infrastructure** | **Guest OS** and **containers** the app runs on | Windows Events, Syslog, perf counters, IIS/text logs, processes/dependencies, AKS/Arc Kubernetes logs and Prometheus metrics | **Azure Monitor Agent + DCR**, VM Insights, Container Insights, managed Prometheus | Infrastructure (VM data, Kubernetes cluster data) |
| **Azure Platform** | Azure **resources**, **subscriptions** and **tenant**, plus **changes** to Azure resources and service health/incidents | Platform metrics, resource logs, **Activity log** (subscription), **Entra ID audit + sign-in logs** (tenant), Service Health, resource changes | Automatic + **diagnostic settings** | Azure resources + Log data from Microsoft Entra ID |
| **Custom sources** | Anything else, sent to Azure Monitor **via the REST API** | Logs Ingestion API (any REST client), custom metrics REST API, Event Hubs ingestion | **Logs Ingestion API** + DCR | Custom sources |

**Memory hook (bottom-up stack):** *Azure Platform* (tenant → subscription → resource) → *Infrastructure* (guest OS / containers) → *Application* (your code) → *Custom* (REST API, anything else).

```
"Performance and functionality" of the app      → Application (App Insights)
"Containers" / "guest OS"                         → Infrastructure (AMA, Container Insights)
"Tenant-level" / "subscription" / "resource changes" / "service health"
                                                  → Azure Platform (Entra logs, Activity log, resource logs)
"REST API to send log data"                       → Custom sources (Logs Ingestion API)
```

- The older **HTTP Data Collector API** (workspace shared key, no transformations) lost support on **14 Sept 2026**. A new design uses the **Logs Ingestion API** with a DCR and an Entra token.
- Every other security API that moves log data (Codeless Connector Framework, Streaming API, Management Activity API): [[REST APIs and Security Data Flows]].

### Exam Scenario (got wrong)

> Hybrid estate (Azure + on-prem), no existing monitoring. Use Azure Monitor and categorize data by source.

| Description | Correct | What I picked | Why I was wrong |
| --- | --- | --- | --- |
| Data about **performance and functionality** | **Application** | Infrastructure | "Performance" pulled me toward servers, but "performance **and functionality**" = **app code** (App Insights). |
| Data about **containers and guest OS** | **Infrastructure** | Azure Platform | Containers and guest OS are **inside** the VM/cluster. The Azure platform can't see them without an agent. |
| Data about **tenant-level operations** | **Azure Platform** | Application | Tenant = **Entra ID** (the top of the Azure platform hierarchy), not your app. |
| **REST APIs** to send log data | **Custom sources** | Custom sources ✅ | — |

**Rule:** if the data exists **without installing anything**, it's **Azure Platform**. If you need an **agent in the OS/cluster**, it's **Infrastructure**. If you need an **SDK in the code**, it's **Application**. If **you push it** via REST, it's **Custom**.

## Diagnostic Settings

> [!TIP]
> **Search it** → Log Analytics. **Keep it cheaply** → Storage. **Stream it to another tool** → Event Hubs.

The resource-level configuration object that actually routes platform logs/metrics to a destination — nothing above reaches Sentinel or long-term storage without one.

- **Destinations** — a Log Analytics workspace (for Sentinel/KQL analysis), a Storage account (cheap long-term/compliance retention), an Event Hub (streaming out to a SIEM or partner tool, see [[Azure Event Hubs]]), or a partner integration — one diagnostic setting can target **multiple destinations simultaneously**.
- **Up to 5 diagnostic settings per resource** — lets the same log data go to Sentinel *and* cold storage at once, a common compliance pattern (hot data for detection, cold data for retention/audit).
- **Category groups** — `audit` (security/compliance-relevant categories only) vs. `allLogs` (everything the resource emits) — simplifies category selection instead of enumerating every log category by hand.
- **Not retroactive** — a diagnostic setting only captures logs from the point it's created forward; turning it on after an incident doesn't backfill what already happened.
- **Enforced at scale via [[Azure Policy]]** (`DeployIfNotExists` effect) — the same governance-at-scale pattern used everywhere else in this vault; manually configuring diagnostic settings resource-by-resource doesn't scale to a portfolio.

## Azure Monitor Agent (AMA) and Data Collection Rules (DCR)

- **AMA is the single, unified successor** to the legacy Log Analytics Agent (MMA/OMS agent) and the Diagnostics extension — both are **retired** (Log Analytics Agent retirement completed August 31, 2024). Any current design should name AMA, not a legacy agent.
- **A Data Collection Rule (DCR) is what tells AMA *what* to collect and *where to send it*** — which Windows Event Log channels, which Syslog facilities, which performance counters, routed to which Log Analytics workspace/table. The agent alone collects nothing without an associated DCR.
- **Multi-homing** — one VM can have multiple DCRs associated for different collection purposes (e.g., one DCR feeding Sentinel's security events table, a separate DCR feeding a performance-monitoring workspace).
- **Does Defender for Cloud need it?** Mostly **no**. [[Cloud Workload Protection (CWPP)|Defender for Servers]] uses the **[[Microsoft Defender for Endpoint|Defender for Endpoint]]** agent plus **agentless scanning**. AMA is needed only for the Plan 2 **free 500 MB/day data allowance**, and for [[Azure SQL Security|Defender for SQL]] servers on machines.
- **Does Sentinel need it?** Yes, explicitly, and it's *not* automatic — Sentinel's Windows Security Events, Syslog/CEF, and most current data connectors are DCR-based, replacing the legacy agent-based connector type. Onboarding these sources requires the architect to actively define/associate the DCR (which event IDs, which facilities). See [[Microsoft Sentinel]].

## Exam Notes

- SC-100 objective explicitly calls out designing **centralized logging and auditing, including [[Purview Audit|Microsoft Purview Audit]]** — these six sources are the raw inputs; the architecture decision is where they converge (typically a Log Analytics workspace feeding [[Microsoft Sentinel]]).
- "Design monitoring to support hybrid and multicloud environments" → Azure Monitor Agent + [[Azure Arc]] is the expected answer for non-Azure/on-prem VM log collection.
- A scenario needing traffic-flow visibility should point to VNet flow logs, not classic NSG flow logs — watch for exam content still referencing the older name.
- These sources are the connectors that feed [[Microsoft Sentinel]] analytics rules and [[Microsoft Defender for Cloud]] posture assessments — the AZ-500-level knowledge is _where each log comes from_; the SC-100 addition is _designing which sources centralize where_ for hybrid/multicloud coverage.
- "Enable logging across a large resource portfolio without manual per-resource configuration" → diagnostic settings deployed via [[Azure Policy]] (`DeployIfNotExists`), not a manual rollout.
- "Onboard Windows Security Events to Sentinel" → **AMA plus a DCR that you define and associate**. Turning on Defender for Servers doesn't do it for you.
- A scenario naming the legacy **Log Analytics Agent (MMA)** or "Diagnostics extension" is describing a retired mechanism — the current answer is always AMA + DCR.

## Comparison

| Compare | Difference |
| --- | --- |
| Legacy Log Analytics Agent (MMA) vs. Azure Monitor Agent (AMA) | MMA/OMS agent and the Diagnostics extension are **retired** (August 31, 2024). AMA is the single current agent for all VM guest log/metric collection, Azure and Arc-enabled alike — any current design names AMA, never MMA. |
| Defender for Servers vs. Sentinel: data collection | Defender for Servers uses the Defender for Endpoint agent and agentless scanning, with no AMA for core protection. Sentinel's Windows Security Events and Syslog/CEF connectors need **AMA + DCR**, which you define. |
| Diagnostic settings vs. Azure Policy-enforced diagnostic settings | A diagnostic setting configured manually applies to one resource. Enforcing diagnostic settings via [[Azure Policy]] (`DeployIfNotExists`) applies the same configuration automatically to every matching resource in scope, including new ones as they're created — the portfolio-scale answer. |

## Related

- [[REST APIs and Security Data Flows]]
- [[Microsoft Sentinel]]
- [[Microsoft Defender for Cloud]]
- [[Security Operations]]
- [[Cloud Workload Protection (CWPP)]]
- [[Azure Arc]]
- [[Azure Policy]]
- [[Network Watcher and Lighthouse]]
- [[Sentinel Workspaces]] — where these logs land, and how many workspaces you need
- [[Sentinel Analytics Rule Types]] — what Sentinel does with the logs once collected
- [[Container and Kubernetes Security]] — Infrastructure-tier container data
- [[Azure Event Hubs]] — diagnostic settings destination for streaming to a third-party SIEM
- [[Azure Monitor Alerts and Action Groups]] — alerting on the logs once collected (action groups, webhooks)
- [[Exam Objectives]]

## References

- [Virtual Network Flow Logs overview](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-overview) — Microsoft Learn
- [Migrate to Virtual Network Flow Logs](https://learn.microsoft.com/en-us/azure/network-watcher/nsg-flow-logs-migrate) — Microsoft Learn
- [Azure Monitor Agent overview](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/agents-overview) — Microsoft Learn
- [Data collection rules (DCR) overview](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-rule-overview) — Microsoft Learn
- [Diagnostic settings overview](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings) — Microsoft Learn
- [Azure Monitor data sources and data collection methods](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/data-sources) — Microsoft Learn
- [Defender for Servers data ingestion benefit](https://learn.microsoft.com/en-us/azure/defender-for-cloud/data-ingestion-benefit) — Microsoft Learn
