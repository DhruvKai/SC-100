---
tags:
  - sc100
type: cheat-sheet
domain:
  - ops-identity-compliance
aliases:
  - Sentinel
---

# Microsoft Sentinel

> [!IMPORTANT]
> - **Sentinel collects logs from everywhere, finds attacks in them and starts the response.** It's the SIEM and SOAR.
> - **Connector** brings data in. **Analytics rule** finds the problem. **Automation rule** sorts it. **Playbook** acts on it. **Workbook** shows it.
> - Sentinel now lives in the **Defender portal** with Defender XDR.
> - **Exam trap:** **Defender XDR** is the best first answer for Microsoft signals. Sentinel wins with **other vendors' logs** or **long retention**.

Cloud-native SIEM + SOAR. Ingests logs into a Log Analytics/Data Lake workspace, correlates them into incidents, and automates response.

## Cheat Sheet

### The order things happen

```
Connector → Table → Analytics rule → Alert → Incident → Automation rule → Playbook
 bring in    store   find             warn    group       sort              act
```

### Which piece do I need?

| If the question says… | Answer | In plain words |
| --- | --- | --- |
| "Ingest logs from AWS, firewalls, on-premises" | **Data connector** | The pipe in |
| "Detect", "raise an alert when…" | **[[Sentinel Analytics Rule Types\|Analytics rule]]** | The tripwire |
| "Assign, tag, close or suppress incidents automatically" | **[[Playbooks and Automation Rules\|Automation rule]]** | The receptionist |
| "Disable the user", "post to Teams", "open a ticket" | **[[Playbooks and Automation Rules\|Playbook]]** | The hands |
| "Dashboard", "report for management" | **[[Sentinel Workbooks, Playbooks and Notebooks\|Workbook]]** | The screen |
| "Python", "machine learning", "Jupyter" | **[[Sentinel Workbooks, Playbooks and Notebooks\|Notebook]]** | The lab |
| "Proactively search for threats" | **Hunting query** | Looking before the alarm rings |
| "Reference data", "VIP list", "allowlist" | **[[Sentinel Watchlists\|Watchlist]]** | The guest list |
| "Known-bad IP addresses", "STIX/TAXII feed" | **[[Threat Intelligence]]** | The wanted posters |
| "Unusual for this user", "entity page" | **UEBA** | Knows what's normal |
| "Rules, connectors and workbooks for one product, ready-made" | **Content hub** solution | The app store |

### Which analytics rule?

| Need | Rule type |
| --- | --- |
| My own query, on a timer | **Scheduled** |
| My own query, as fast as possible | **Near-real-time (NRT)**, every minute |
| Many weak signals that form one attack | **Fusion** |
| Turn another Microsoft product's alerts into incidents | **Microsoft Security** |
| Unusual compared with normal | **Anomaly** |

In the **Defender portal**, Fusion and Microsoft Security rules are off. Defender XDR does that job.

### More than one workspace

| Need | Answer |
| --- | --- |
| Correlate logs in several regions | **Cross-workspace KQL**: `workspace()` + `union` |
| Manage workspaces in another tenant | **Azure Lighthouse** |
| Send the same rules to many workspaces | **Workspace manager** (Azure portal, preview). In the Defender portal: multitenant management or repositories |
| Enrich detections with reference data | **Watchlist**, one copy per workspace |
| Correlate with Defender XDR | Make it the **primary** workspace |

Each one is explained in [[Sentinel Workspaces]].

### Who gets which role?

| Job | Role |
| --- | --- |
| Look only | **Microsoft Sentinel Reader** |
| Look + manage incidents | **Responder** |
| Responder + create rules, workbooks and watchlists | **Contributor** |
| Run playbooks, not build them | **Playbook Operator**, on top of Responder |
| Let automation rules run playbooks (given to Sentinel's own account) | **Automation Contributor** |
| See only the logs of resources they manage | **Resource-context RBAC** |
| See only one type of log | **Table-level RBAC** |

Practice: [[Lab 05 - Security Operations Center]].

### Which log tier?

| Tier | Pick it for |
| --- | --- |
| **Analytics** | Logs that need detections and fast queries |
| **Data lake** | Large, rarely searched logs kept for years, such as firewall logs. Cheaper, no real-time detection |

### Numbers

| Number | Meaning |
| --- | --- |
| **1** | Primary workspace per tenant. One region per workspace |
| **20** | Workspaces in one scheduled rule (5 or fewer recommended) |
| **100** | Workspaces in one log query |
| **2,000** | Publish operations per workspace manager group |
| **2 / 12 years** | Longest searchable / total retention |
| **31 March 2027** | Sentinel leaves the Azure portal |

### Don't mix up

| Pair | Split |
| --- | --- |
| Sentinel vs. [[Microsoft Defender XDR\|Defender XDR]] | **Any** source, long retention vs. **Microsoft** endpoint, identity, email and app signals |
| Sentinel vs. [[Microsoft Defender for Cloud\|Defender for Cloud]] | Collects and correlates logs vs. finds weak settings and protects workloads |
| Automation rule vs. playbook | Sorts, free vs. acts in other systems, paid per run |
| Watchlist vs. threat intelligence | **Your** facts vs. **attackers'** indicators |
| Workbook vs. notebook | Look vs. code |

---

## Core Capabilities

- **Data connectors** — ingest logs from Azure, M365, on-prem, other clouds, third-party. No connector? Your app pushes through the **Logs Ingestion API**, or Sentinel pulls a vendor API with the **Codeless Connector Framework**: see [[REST APIs and Security Data Flows]]
- **Analytics rules** — scheduled, near-real-time (NRT), Microsoft Security, Anomaly, Fusion and other ML-based detections → generate incidents; which type for which need is in [[Sentinel Analytics Rule Types]]
- **Incidents** — grouped alerts with investigation graph
- **Hunting** — proactive KQL queries + **notebooks** (Jupyter on Azure ML, MSTICPy, data lake PySpark) over raw log data
- **Workbooks** — dashboards/visualizations (Azure Monitor Workbooks). Workbooks *show*, playbooks *act*, notebooks *analyze*: see [[Sentinel Workbooks, Playbooks and Notebooks]]
- **Automation rules** — incident-level triage logic (trigger → conditions → ordered actions); the recommended place to attach playbooks — see [[Playbooks and Automation Rules]]
- **Playbooks** — [[Logic Apps]]-based automated response (SOAR)
- **UEBA** — behavioral baselining and anomaly detection
- **Watchlists** — your own reference data (critical servers, VIPs, leavers, trusted IPs) that rules look up: see [[Sentinel Watchlists]]
- **Threat intelligence** — indicator ingestion (TAXII, upload, connectors) feeding analytics rules; architecture-level detail in [[Threat Intelligence]]; connectors in [[STIX and TAXII Connectors]] and [[Threat Intelligence Platform (TIP) Connector]]; curation/export in [[Threat Intelligence Management in Sentinel]]

## Key Facts

- How many workspaces, which region, cross-workspace queries, Lighthouse and workspace manager: [[Sentinel Workspaces]]
- Built on a Log Analytics workspace (or Microsoft Sentinel data lake tier for long-term/low-cost retention)
- Ingestion priced per GB, **per workspace** (or via Microsoft Defender/E5 entitlements). See [[Services and Cost]]
- Retention and hunting can span both the "analytics" tier (hot, query-ready) and the data lake tier (cheaper, long-term)
- Incidents can be created by Sentinel's own analytics rules, or ingested from [[Microsoft Defender XDR]]
- **Portal**: Sentinel is now managed through the **Microsoft Defender portal** as part of the unified security operations platform, not the Azure portal. Many new customers since July 2025 are onboarded and redirected there automatically. Azure portal support ends **March 31, 2027** (moved from July 2026).

## Convergence: Sentinel and Defender

Sentinel and [[Microsoft Defender XDR]] are no longer two products an architect *integrates* — they're delivered as one product surface, and the direction of travel is Sentinel's SIEM/data-platform capability being absorbed into Microsoft Defender rather than the two staying permanently separate-but-connected:

- **One portal, one incident queue** — not a Sentinel console feeding data into a Defender console; both surfaces render from the same Defender portal, and (with a single Primary workspace, see [[Security Operations]]) share one correlated incident list.
- **One licensing motion** — Sentinel ingestion can be covered by Microsoft Defender/E5 entitlements rather than purchased as a fully separate SIEM product.
- **New capability investment ships Defender-portal-first** — [[Microsoft Security Copilot|Security Copilot]] integration, [[Microsoft Security Exposure Management|Security Exposure Management]], and unified RBAC are being built as one platform's features, not bolted onto Sentinel and Defender XDR independently.
- **What this doesn't mean**: Sentinel's SIEM capability (broad-source ingestion, long-term retention, custom analytics/hunting over raw logs) isn't disappearing — it's the reason Sentinel still exists *inside* the unified platform even as XDR's native, deep signal-source detection stays a distinct capability layered under the same product. The architecture reason to add Sentinel is unchanged (see [[Security Operations]]); what changed is that it's no longer a separate product to stand up and connect.

## Exam Notes

- Sentinel = SIEM/SOAR layer; [[Microsoft Defender XDR]] = unified XDR portal correlating endpoint/identity/email/cloud-app signals — they integrate as one product now, Sentinel does not replace XDR-level correlation, and XDR does not replace Sentinel's broad-source ingestion/retention.
- The **unified security operations platform** (Sentinel + Defender XDR + Security Exposure Management, all in the Defender portal) is the current architecture to recommend — don't design around the legacy separate-portals model, and don't describe Sentinel and Defender as separate products requiring a connector to work together.
- MITRE ATT&CK coverage mapping is done via Sentinel's analytics rule gallery — know this maps to the exam's "evaluate threat detection coverage" objective.
- SOAR = Sentinel (detection + orchestration); XDR = Defender suite (endpoint-level detection + native response) — a scenario asking to "automate a multi-system response" points to Sentinel playbooks.
- Automation rules and playbooks are **not** interchangeable: rules do triage/routing for free, playbooks do cross-system work and are billed as Logic Apps. Full breakdown in [[Playbooks and Automation Rules]].

## Related

- [[Lab 05 - Security Operations Center]] — practice questions: Sentinel roles, resource-context RBAC, workbooks
- [[Lab 09 - Managing External Attack Surface]] — EASM data into the Sentinel workspace
- [[Sentinel Workspaces]]
- [[Sentinel Watchlists]]
- [[Playbooks and Automation Rules]]
- [[Microsoft Defender XDR]]
