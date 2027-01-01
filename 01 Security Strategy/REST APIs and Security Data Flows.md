---
tags:
  - sc100
type: concept
domain:
  - secops
  - infrastructure
  - apps-data
aliases:
  - Security APIs
  - REST APIs in SC-100
  - Defender for REST API
  - API data flows
---

# REST APIs and Security Data Flows

> [!IMPORTANT]
> - **An API is a door for code.** The exam asks two things: **which door** moves the data, and **when the portal's built-in option isn't enough**.
> - **Defender for Cloud REST API = you call Defender. Defender for APIs = Defender guards your APIs.** Two different things.
> - **The REST API wins when the question needs something the portal can't do**: resource group scope, a Logic App target, another tenant, a custom app, or many configs.
> - **A built-in connector beats custom API code** whenever one exists. "Least effort" + a Microsoft source = connector, not API.
> - **Exam trap:** "Least effort" + a built-in connector exists → **connector**. The REST API is then the wrong answer.

Quick revision version: [[REST API Cheat Sheet]].

## Purpose

A map of every REST API that SC-100 uses to move security data in, out, or between Microsoft services, and how to spot when an API is the right answer.

---

## Why Architects Choose It

- **Reach**: an API gets data to places the portal can't, like a non-Microsoft SIEM, a custom risk system, a Power BI dashboard, or another tenant.
- **Scale and repeatability**: an API call in a pipeline gives every subscription, workspace or tenant the same setup. Clicking in the portal doesn't scale.
- **Finer control**: an API often has options that the portal page hides, such as resource group scope, multiple export configs, extra filters and more target types.
- **Response**: SOAR (Sentinel playbooks, Defender for Cloud workflow automation) works by calling APIs that isolate a device, disable a user or block an IP.

> [!TIP]
> - **Think of the portal as a menu and the API as the kitchen.** The menu shows the common dishes. The kitchen can cook anything, but someone has to write the order (code).
> - Exam logic: **pick the menu if the dish is on it. Pick the kitchen only when it isn't.**

---

## When to Use

- The requirement is **below or beside** what the portal offers: resource group scope, a Logic App target, a cross-tenant target, or several configs per subscription.
- A **custom, legacy or in-house app** has to send logs to [[Microsoft Sentinel]] or Log Analytics: use the **Logs Ingestion API**.
- A **SaaS product has a REST API but no built-in Sentinel connector**: use the **Codeless Connector Framework (CCF)**.
- A **third-party SIEM or SOAR** (Splunk, QRadar, ServiceNow) needs Microsoft security data.
- **Security as code**: enable Defender plans, assign standards and deploy Conditional Access policies from a pipeline.
- **Automated response**: a playbook isolates a device, revokes sessions or blocks an indicator.

---

## When NOT to Use

- A **built-in data connector** already exists, such as Defender XDR, Defender for Cloud, Entra ID or Microsoft 365 into Sentinel. Custom API code adds effort and gives nothing back.
- The same setting has to be applied to **hundreds of subscriptions**: use [[Azure Policy]] (DeployIfNotExists) at management group scope, or management group inheritance.
- **Syslog / CEF from appliances**: use the **Azure Monitor Agent** and a DCR, not an API.
- **Azure resource logs and Entra logs**: use **diagnostic settings**, not API polling.
- **To get around permissions**: every API call is still checked against RBAC or Graph permissions. An API is a door, not a master key.

---

## The Name Trap: "Defender" + "API"

This is the part most people get wrong. There are **six** different things.

| Name | What it is | Direction | Pick it when the question says… |
| --- | --- | --- | --- |
| **[[Defender for Cloud REST API]]** (`Microsoft.Security`) | The API **of** Defender for Cloud. You call it to read or configure Defender for Cloud | You → Defender for Cloud | "continuous export at **resource group** level", "export to **Logic Apps**", "**another tenant**", "enable Defender plans **as code**", "Secure Score into Power BI" |
| **[[Defender for APIs]]** (a Defender for Cloud **plan**) | Protects **your** APIs published in **API Management** at runtime | Defender watches your APIs | "**OWASP API Top 10**", "API **abuse** / data exfiltration through an API", "**threat detection** for APIs in APIM" |
| **Defender CSPM: API security posture** | Inventory and misconfiguration findings for your APIs in **APIM, Function Apps, Logic Apps** | Defender scans your APIs | "**unauthenticated** APIs", "**internet-exposed** APIs", "**dormant** APIs", "APIs that expose **sensitive data**" |
| **[[Microsoft Defender XDR]] APIs** (Graph security API + **Streaming API**) | Get XDR incidents, alerts and raw events **out** | XDR → your tool | "third-party SIEM needs **Defender XDR** events / incidents", "**Event Hubs**", "advanced hunting from a script" |
| **[[Microsoft Defender for Endpoint\|Defender for Endpoint]] API** | **Act** on devices: isolate, run AV scan, collect investigation package; add indicators | Your playbook → MDE | "playbook **isolates the machine**", "push **custom indicators** (IP, URL, hash)" |
| **[[SaaS Application Discovery and Control\|Defender for Cloud Apps]] app connectors** | Defender for Cloud Apps calls **the SaaS app's** API | MDCA → SaaS app | "**visibility into activities and files** in Salesforce / Box / GitHub", "**suspend user / quarantine file**" in a SaaS app |

> [!TIP]
> - **"Defender for Cloud REST API"**: you **talk to** Defender.
> - **"Defender for APIs"**: Defender **guards** your APIs.
> - **"App connector"**: Defender **talks to** someone else's API.
> - **Look for the scope word.** "Export / configure / resource group / tenant" → Defender for Cloud REST API. "OWASP / API Management / API attacks" → Defender for APIs.

---

## The Map: Where Every API Moves Data

```mermaid
flowchart LR
    subgraph IN["Data IN to Sentinel / Log Analytics"]
        App["Custom / legacy app"] -->|Logs Ingestion API + DCR| LA
        SaaS["SaaS with a REST API,<br/>no built-in connector"] -->|CCF polls it| LA
        TIP["Custom TIP / feed"] -->|"Upload API (STIX)"| LA
        TAXII["TAXII 2.x server"] -->|TAXII connector pulls| LA
        LA["Sentinel /<br/>Log Analytics"]
    end

    subgraph OUT["Data OUT to a third-party SIEM / tool"]
        XDR["Defender XDR"] -->|Streaming API| EH["Event Hubs /<br/>Storage"]
        MDC["Defender for Cloud"] -->|Continuous export| EH
        Entra["Entra ID logs"] -->|Diagnostic settings| EH
        M365["M365 / Purview audit"] -->|Management Activity API| SIEM
        EH --> SIEM["Splunk / QRadar /<br/>custom risk system"]
        XDR -->|"Graph: incidents, alerts_v2"| SIEM
    end

    subgraph ACT["Response: SOAR calls APIs"]
        PB["Sentinel playbook /<br/>workflow automation<br/>(Logic App)"] -->|MDE API| Iso["Isolate device"]
        PB -->|Microsoft Graph| Rev["Disable user,<br/>revoke sessions"]
        PB -->|ARM API| Blk["Block IP on<br/>firewall / NSG"]
        PB -->|ITSM API| Tkt["ServiceNow ticket"]
    end
```

> [!TIP]
> - **Azure data leaves through Event Hubs.** **Microsoft 365 audit data leaves through the Management Activity API.** **XDR raw events leave through the Streaming API.**
> - **Data comes in through connectors.** If there's no connector: **Logs Ingestion API** (your app pushes) or **CCF** (Sentinel pulls).

---

## 1. Defender for Cloud REST API (`Microsoft.Security`)

Full detail: [[Defender for Cloud REST API]]. Exam essentials:

| Need | Answer |
| --- | --- |
| Continuous export at **resource group** scope | **REST API** (portal and Policy work at subscription level only) |
| Continuous export to **Logic Apps** | **REST API** (`automations` resource). In the portal, use **workflow automation** instead |
| Export to a workspace in **another tenant** | **REST API**. Azure Policy can't, and Lighthouse doesn't fix that |
| **More than one** export config per subscription | **REST API** |
| Same export config on **hundreds** of subscriptions | **[[Azure Policy]]** (DeployIfNotExists) |
| One subscription → Log Analytics or Event Hubs | **Portal** |
| Enable Defender for Servers on every new subscription | `Pricings` API in the subscription vending pipeline (or Azure Policy) |
| Secure Score / recommendations in a **Power BI** dashboard | Secure Score + Assessments API, continuous export to Log Analytics, or [[Azure Resource Graph]] |
| Alerts to a **non-Sentinel** SIEM | **Continuous export → [[Azure Event Hubs]]**, or the `Alerts` API |

> [!TIP]
> - **Memory hook: "R-L-T-M"**: **R**esource group, **L**ogic Apps, **T**enant (another), **M**ultiple configs. Any one of these → **REST API**.
> - Every export config, whether made in the portal, through Policy or through the API, is the same `Microsoft.Security/automations` resource underneath. The API simply exposes all of its options.

**Exam scenario (I got this wrong):** a custom risk-management system tracks compliance across hybrid clouds. It needs continuous export of regulatory compliance data at **resource group level** and to **Logic Apps**. **Answer: Defender for Cloud REST API for both.** Azure Policy is the trap: it rolls a config out at scale, but it can't go below subscription scope or target Logic Apps.

---

## 2. Getting Data INTO Sentinel / Log Analytics

| Source | Mechanism | Notes |
| --- | --- | --- |
| Microsoft first-party (Defender XDR, Defender for Cloud, Entra ID, Microsoft 365, Azure Activity) | **Built-in data connector** | Always the "least effort" answer. Not an API you write |
| Custom, legacy or in-house app, or a script | **Logs Ingestion API** → **data collection rule (DCR)** → table | Authenticates with an **Entra token** (app registration or [[Managed Identities\|managed identity]]). The DCR can **filter and transform** data (and drop PII) before it's stored |
| Same, legacy design | **HTTP Data Collector API** | Uses the **workspace shared key** and has no transformations. **Support ended 14 Sept 2026**. Migrate to the Logs Ingestion API |
| SaaS product with a REST API and no built-in connector | **Codeless Connector Framework (CCF)**: `RestApiPoller` | Sentinel **pulls** from the vendor's API on a schedule. No code or Function App to run. Older pattern: Azure Functions-based connector |
| Firewall / appliance Syslog or CEF | **Azure Monitor Agent + DCR** | **Not** an API answer |
| Threat intel from a TAXII 2.x server | **TAXII connector** (Sentinel pulls) | See [[STIX and TAXII Connectors]] |
| Threat intel from a custom TIP or app | **Upload API** (STIX, push) | Replaces the legacy **TIP connector** (Graph `tiIndicators`). See [[Threat Intelligence Platform (TIP) Connector]] |

> [!TIP]
> - **Push or pull?** Your app **pushes** → Logs Ingestion API. Sentinel **pulls** from a vendor API → CCF. A TIP **pushes** intel → Upload API. Sentinel **pulls** a TAXII feed → TAXII connector.
> - **"Shared key"** in an answer option → the old Data Collector API. **"DCR + Entra token"** → the current Logs Ingestion API.

More on Azure Monitor source categories: [[Azure Security Logging]].

---

## 3. Getting Data OUT to a Third-Party SIEM or Tool

| Data | Best path out | Why |
| --- | --- | --- |
| **Defender XDR** raw events (advanced hunting tables) | **Streaming API** → **Event Hubs** or **Storage account** | Near real time, large volume. Splunk and QRadar read from Event Hubs |
| **Defender XDR** incidents and alerts | **Microsoft Graph security API**: `incidents`, `alerts_v2` | The legacy Graph `/security/alerts` endpoint was **retired 15 Oct 2026** |
| Defender XDR hunting from a script | Graph **advanced hunting** (`runHuntingQuery`) | Runs KQL from code |
| **Defender for Cloud** alerts and recommendations | **Continuous export** → **Event Hubs** | Or the REST API for non-default needs (see section 1) |
| **Entra ID** sign-in and audit logs | **Diagnostic settings** → Event Hubs / Log Analytics / Storage | Graph `auditLogs` is for reports and small pulls, not a SIEM stream |
| Azure **Activity log**, resource logs | **Diagnostic settings** → Event Hubs | Same pipe as Entra |
| **Microsoft 365 / Purview** unified audit log | **Office 365 Management Activity API** | Audit (Premium) gets more bandwidth. See [[Purview Audit]] |
| Sentinel incident → ITSM | **Playbook** (Logic App) calling the ServiceNow or Jira API | Or a built-in ITSM integration |

> [!TIP]
> - **"Third-party SIEM" + Azure / Defender data → Event Hubs is almost always in the answer.**
> - **"Third-party SIEM" + Microsoft 365 audit → Management Activity API.**
> - **"Third-party SIEM" + Defender XDR → Streaming API** (raw events) **or Graph** (incidents).

---

## 4. Microsoft Graph: Identity and Microsoft 365 as Code

[[Microsoft Graph]] is the single REST API for [[Entra ID]], Microsoft 365, [[Intune]] and the Defender XDR security data.

| Need | Graph answer |
| --- | --- |
| Deploy [[Conditional Access]] policies as code / back them up | Graph `identity/conditionalAccess/policies` (often via Microsoft Graph PowerShell or a pipeline) |
| Automate [[PIM]], access reviews, entitlement management | Graph identity governance APIs |
| Read risky users and risk detections ([[Identity Protection]]) | Graph `identityProtection`; for a SIEM, stream through diagnostic settings |
| Playbook response: **disable** a user / **revoke** sessions | Graph: set `accountEnabled` to false, `revokeSignInSessions` |
| See **which apps call Graph**, and what they do | **Microsoft Graph activity logs** (`MicrosoftGraphActivityLogs`) through diagnostic settings. Needs Entra ID **P1 or P2** |
| Provision users into a SaaS app, and deprovision leavers | Entra provisioning service → the app's **SCIM 2.0** REST endpoint |

**Least privilege for apps that call Graph** (an SC-100 design point):
- Use **managed identities** or **[[Workload Identity Federation]]** rather than client secrets.
- Grant **application** permissions only with **admin consent**, and scope them down: **`Sites.Selected`** for SharePoint, **RBAC for Applications** for Exchange Online mailboxes.
- Watch them: Graph activity logs + [[SaaS Application Discovery and Control|App Governance]].

> [!TIP]
> - **Graph = the front door to Entra ID and Microsoft 365.** Anything about users, groups, Conditional Access, PIM, mail or Teams **as code** → Graph.
> - **ARM = the front door to Azure resources.** Anything about VMs, VNets, Key Vault or Defender for Cloud **as code** → ARM / the Defender for Cloud REST API.

---

## 5. Azure Resource Manager and Resource Graph

- **Every Azure change is an ARM REST call**: portal, CLI, PowerShell, Bicep and Terraform all use it. That's why **RBAC and [[Azure Policy]] apply to every path**, and why the **Activity log** records every write.
- **Query posture across many subscriptions** → **[[Azure Resource Graph]]** (KQL; the `securityresources` table holds recommendations, Secure Score and alerts). This is faster than calling the Defender for Cloud API once per subscription.
- **Defender for Cloud Cloud Security Explorer / attack paths** use the cloud security graph, which is not the same thing as Azure Resource Graph.

> [!TIP]
> - **"Query across all subscriptions" → Resource Graph.** **"Change or export Defender for Cloud settings" → Defender for Cloud REST API.**

---

## 6. SaaS and CASB: Who Calls Whose API

| Mechanism | How it works | What you get | What you don't get |
| --- | --- | --- | --- |
| **App connector** (Defender for Cloud Apps) | MDCA calls the **SaaS provider's API** (out of band) | Activity logs, files **at rest**, governance actions (suspend user, quarantine file), SaaS posture (SSPM), OAuth app governance | **Real-time** blocking inside a session |
| **[[Conditional Access]] App Control** | **Reverse proxy**: the session runs through MDCA | **Real-time** session control: block download, copy or upload, inspect content | Data at rest, admin settings |
| **Cloud Discovery** | Firewall or proxy **logs**, or the [[Microsoft Defender for Endpoint\|Defender for Endpoint]] signal | Shadow IT inventory and risk scores | Control inside the apps |

- **Both together**: connect the sanctioned app with an **API connector** for visibility and governance, then route sessions through **App Control** for real-time control.
- Defender for Cloud Apps **file policies** (API-based scans of files at rest) are being retired on **6 Jan 2027**. Microsoft points to **[[Purview Data Loss Prevention]]** and auto-labeling instead.

> [!TIP]
> - **API connector = CCTV recording.** You review it afterwards and can act on it.
> - **App Control = a security guard at the door.** It stops the action as it happens.

---

## 7. Protecting Your Own APIs

When **you** publish an API, the exam expects layers:

| Layer | Service | Job |
| --- | --- | --- |
| Edge | [[Azure Web Application Firewall\|WAF]] on [[Front Door and Application Gateway]] | Block HTTP payload attacks (SQLi, XSS) |
| Gateway | [[API Management and Security\|API Management]] | Check the caller's token (`validate-jwt`), rate limits, quotas, IP filter, versions |
| Posture | **Defender CSPM: API security posture** | Find unauthenticated, exposed, dormant or sensitive-data APIs (APIM, Function Apps, Logic Apps) |
| Runtime threats | **[[Defender for APIs]]** | Alert on OWASP API Top 10 attacks, exfiltration, volumetric abuse and anomalies (APIM) |
| Backend | [[Managed Identities]] + [[Private Link]] | No stored secrets, no public backend |

> [!TIP]
> - **WAF stops bad requests. APIM decides who may call. Defender for APIs notices when an allowed caller misbehaves.**

---

## 8. Response: SOAR Calls APIs

- **Sentinel playbooks** and **Defender for Cloud workflow automation** are [[Logic Apps]]. Each action is an API call made with the Logic App's **managed identity**.
- Typical calls: **MDE** (isolate device, run AV scan, add indicator), **Graph** (disable user, revoke sessions, reset the user's risk), **ARM** (add an NSG or Azure Firewall rule), **ITSM** (open a ticket).
- [[Microsoft Security Copilot]] reaches non-Microsoft tools through **API plugins** (an OpenAPI spec).
- Details: [[Playbooks and Automation Rules]], [[Defender for Cloud Workflow Automation]].

---

## Memory Hooks

| If the question says… | Think… |
| --- | --- |
| "resource group level" + export | **Defender for Cloud REST API** |
| "Logic Apps" + continuous export | **Defender for Cloud REST API** (or workflow automation in the portal) |
| "another tenant" + export | **Defender for Cloud REST API** |
| "all subscriptions" / "at scale" + export | **Azure Policy** (DeployIfNotExists) |
| "OWASP API Top 10" / "API in API Management under attack" | **Defender for APIs** |
| "unauthenticated / exposed / dormant APIs" | **Defender CSPM API security posture** |
| "custom app" / "in-house app" logs to Sentinel | **Logs Ingestion API + DCR** |
| "shared key" ingestion | Legacy **HTTP Data Collector API**; migrate |
| "vendor has a REST API, no connector" | **Codeless Connector Framework** |
| "custom TIP pushes indicators" | **Upload API** (STIX) |
| "Splunk / QRadar needs Defender XDR events" | **Streaming API → Event Hubs** |
| "Splunk needs Defender for Cloud alerts" | **Continuous export → Event Hubs** |
| "SIEM needs Microsoft 365 audit" | **Office 365 Management Activity API** |
| "Conditional Access as code" | **Microsoft Graph** |
| "which app called Graph and read mail?" | **Microsoft Graph activity logs** |
| "query posture across 300 subscriptions" | **Azure Resource Graph** |
| "files and activities inside Box / Salesforce" | **Defender for Cloud Apps app connector** |
| "block download in real time" | **Conditional Access App Control** (not a connector) |
| "playbook isolates the device" | **Defender for Endpoint API** from a Logic App |
| "provision / deprovision users in a SaaS app" | **SCIM** (Entra provisioning) |

---

## Exam Tips

- If an answer option says "REST API", ask: **does the question need something the portal or a connector can't do?** If not, the REST API is a distractor for "least administrative effort".
- **Continuous export questions come in pairs.** The scope question (resource group → REST API) and the target question (Logic Apps → REST API) usually have the same answer.
- **Azure Policy is the at-scale answer, not the fine-grained one.** It works at management group and subscription scope, never resource group exports, never Logic Apps.
- **Defender for APIs needs API Management.** Only REST APIs are covered. APIs behind the APIM **self-hosted gateway** or in **APIM workspaces** aren't onboarded.
- **HTTP Data Collector API** in a *new* design is wrong. **Logs Ingestion API** is the answer.
- **Legacy Graph `/security/alerts`** and the **TIP connector (`tiIndicators`)** are retired or deprecated. Prefer `alerts_v2` / `incidents` and the **Upload API**.

---

## AZ-500 Overlap

- You know **diagnostic settings**, Log Analytics, Sentinel data connectors, continuous export (portal) and Logic App playbooks.
- You know **managed identities** and app registrations as the identities that call APIs.
- You know API Management at a basic level, and WAF.

## What's New in SC-100

- Choosing **which integration path** (connector, diagnostic settings, Event Hubs, a REST API, CCF or Logs Ingestion) is a **design decision** judged on effort, scope and cross-tenant reach.
- The **portal vs. REST API vs. Azure Policy** split for Defender for Cloud continuous export.
- **Defender for APIs vs. Defender CSPM API posture vs. the Defender for Cloud REST API**: three similar names, three different answers.
- Designing for a **third-party SIEM**: Event Hubs, the Streaming API and the Management Activity API.
- **Least-privilege app access** to Graph: `Sites.Selected`, RBAC for Applications, managed identity, Graph activity logs.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Defender for Cloud REST API vs. [[Defender for APIs]]** | The REST API is the **management surface of Defender for Cloud** (export, plans, scores). Defender for APIs is a **protection plan** for APIs you publish in APIM |
| **Defender for APIs vs. Defender CSPM API posture** | Defender for APIs = **runtime threat alerts** (APIM). CSPM = **posture findings** and inventory (APIM, Function Apps, Logic Apps) |
| **REST API vs. [[Azure Policy]] vs. portal** (continuous export) | API = resource group / Logic Apps / cross-tenant / multiple configs. Policy = same config on many subscriptions. Portal = one subscription → Log Analytics or Event Hubs |
| **Logs Ingestion API vs. HTTP Data Collector API** | Logs Ingestion: **DCR**, **Entra token**, transformations, current. Data Collector: **shared key**, no transformations, support ended Sept 2026 |
| **Logs Ingestion API vs. CCF** | Logs Ingestion: **your code pushes**. CCF: **Sentinel pulls** from a vendor API |
| **Streaming API vs. Graph security API** | Streaming: **raw events**, continuous, to Event Hubs or Storage. Graph: **incidents and alerts** on request, from code |
| **Continuous export vs. Sentinel's Defender for Cloud connector** | Export: to **anything** (Event Hubs, Log Analytics, Logic Apps through the API). Connector: **into Sentinel only**, least effort |
| **App connector vs. Conditional Access App Control** | Connector: **API, out of band**, data at rest, governance actions. App Control: **reverse proxy**, real-time session control |
| **Upload API vs. TAXII connector** | Upload: a TIP **pushes** STIX. TAXII: Sentinel **pulls** from a TAXII server |
| **Microsoft Graph vs. ARM** | Graph: Entra ID, Microsoft 365, Intune, XDR. ARM: Azure resources (including Defender for Cloud) |
| **Resource Graph vs. Defender for Cloud REST API** | Resource Graph: **read / query** across subscriptions. REST API: **read and write** Defender for Cloud settings |

---

## Keywords

- REST API, Microsoft.Security, `automations` resource, continuous export, workflow automation
- Resource group scope, cross-tenant export, multiple export configurations
- Defender for APIs, OWASP API Top 10, API security posture, unauthenticated / dormant / external APIs
- Logs Ingestion API, data collection rule (DCR), HTTP Data Collector API, shared key
- Codeless Connector Framework (CCF), RestApiPoller, push connector
- Upload API (STIX), TAXII, `tiIndicators`
- Streaming API, Event Hubs, Graph security API, `alerts_v2`, `incidents`, advanced hunting API
- Office 365 Management Activity API
- Microsoft Graph, Graph activity logs, `revokeSignInSessions`, `Sites.Selected`, RBAC for Applications, SCIM
- Azure Resource Manager, Azure Resource Graph, `securityresources`
- App connector, Conditional Access App Control, SSPM
- Machine actions (isolate device), custom indicators, API plugins

---

## Related Services

- [[Defender for Cloud REST API]] — the deep dive on `Microsoft.Security`.
- [[Defender for APIs]] — protecting APIs you publish.
- [[API Management and Security]] — the gateway layer.
- [[Microsoft Sentinel]] · [[Microsoft Defender XDR]] · [[Microsoft Defender for Cloud]]
- [[Azure Event Hubs]] — the standard pipe to third-party SIEMs.
- [[Azure Security Logging]] — diagnostic settings and Azure Monitor source categories.
- [[Purview Audit]] — Management Activity API.
- [[Threat Intelligence]] · [[STIX and TAXII Connectors]] · [[Threat Intelligence Platform (TIP) Connector]]
- [[SaaS Application Discovery and Control]] — app connectors vs. App Control.
- [[Azure Resource Graph]] · [[Azure Policy]]
- [[Playbooks and Automation Rules]] · [[Defender for Cloud Workflow Automation]] · [[Logic Apps]]
- [[Managed Identities]] · [[Workload Identity Federation]] · [[Entra ID]] · [[Conditional Access]]
- [[Security Operations]]
- [[REST API Cheat Sheet]]

---

## References

- [Continuous export with the REST API](https://learn.microsoft.com/en-us/azure/defender-for-cloud/continuous-export-rest-api) — Microsoft Learn
- [Overview of the Defender for APIs plan](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-apis-introduction) — Microsoft Learn
- [API security posture overview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/api-security-posture-overview) — Microsoft Learn
- [Protect APIs in API Management with Defender for APIs](https://learn.microsoft.com/en-us/azure/api-management/protect-with-defender-for-apis) — Microsoft Learn
- [Migrate from the HTTP Data Collector API to the Logs Ingestion API](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/custom-logs-migrate) — Microsoft Learn
- [Create a pull codeless connector for Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/isv/create-codeless-connector) — Microsoft Learn
- [Integrate your SIEM tools with Microsoft Defender XDR](https://learn.microsoft.com/en-us/defender-xdr/configure-siem-defender) — Microsoft Learn
- [Migrate from legacy alerts to the alerts and incidents API](https://learn.microsoft.com/en-us/graph/alertsv1-alertsv2-migration) — Microsoft Learn
- [Access activity logs in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-access-activity-logs) — Microsoft Learn
- [Global Secure Access and Defender for Cloud Apps coexistence](https://learn.microsoft.com/en-us/entra/global-secure-access/reference-microsoft-defender-cloud-apps-coexistence) — Microsoft Learn
- [Control cloud apps with policies](https://learn.microsoft.com/en-us/defender-cloud-apps/control-cloud-apps-with-policies) — Microsoft Learn
- [[Exam Objectives]]
