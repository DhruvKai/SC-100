---
tags:
  - sc100
type: cheat-sheet
domain:
  - secops
  - infrastructure
  - apps-data
aliases:
  - API Cheat Sheet
  - Defender REST API cheat sheet
---

# REST API Cheat Sheet

> [!IMPORTANT]
> - **Portal or connector first. REST API only when the question needs something they can't do.**
> - **R-L-T-M → REST API**: **R**esource group scope, **L**ogic Apps target, another **T**enant, **M**ultiple configs.
> - **Many subscriptions → Azure Policy. One subscription → portal. Odd requirement → REST API.**
> - **Defender for Cloud REST API = you call Defender. Defender for APIs = Defender guards your APIs.**
> - **Exam trap:** "Least effort" → the **portal, connector or Azure Policy**. Don't pick the API just because it can do everything.

Full explanations: [[REST APIs and Security Data Flows]] · deep dives: [[Defender for Cloud REST API]], [[Defender for APIs]].

---

## 1. Which "Defender + API"?

| Clue in the question | Answer |
| --- | --- |
| Export / configure / **resource group** / **another tenant** / **Logic Apps** / plans **as code** | **Defender for Cloud REST API** |
| **OWASP API Top 10**, API **attacks**, APIs in **API Management** | **Defender for APIs** |
| **Unauthenticated / exposed / dormant** APIs, Function Apps, Logic Apps | **Defender CSPM API security posture** |
| Third-party SIEM wants **Defender XDR** data | **Streaming API** (events) or **Graph security API** (incidents) |
| Playbook **isolates a device** / adds an **indicator** | **Defender for Endpoint API** |
| Visibility into **files and activities in a SaaS app** | **Defender for Cloud Apps app connector** |

> [!TIP]
> - **"Defender for Cloud REST API" → you talk to Defender.**
> - **"Defender for APIs" → Defender guards your APIs.**
> - **"App connector" → Defender talks to someone else's API.**

---

## 2. Defender for Cloud Continuous Export

| Requirement | Portal | Azure Policy | **REST API** |
| --- | --- | --- | --- |
| Subscription scope | ✅ | ✅ | ✅ |
| **Resource group** scope | ❌ | ❌ | ✅ |
| Event Hubs / Log Analytics | ✅ | ✅ | ✅ |
| **Logic Apps** target | ❌ (use workflow automation) | ❌ | ✅ |
| **Another tenant** | ❌ | ❌ | ✅ |
| **Several** configs per subscription | ❌ (one) | ❌ | ✅ |
| Same config on **hundreds** of subscriptions | ❌ | ✅ (DeployIfNotExists) | possible, but more work |

**Trap:** "compliance" + "policy" sounds like Azure Policy. Policy only **rolls out** exports at scale. It can't go to resource group level or target Logic Apps.

---

## 3. If the Question Says… Answer…

### Data INTO Sentinel / Log Analytics

| Says | Answer |
| --- | --- |
| Microsoft source (XDR, Entra, Defender for Cloud, M365) | **Built-in data connector** |
| Custom / in-house / legacy **app** sends logs | **Logs Ingestion API + DCR** |
| "Shared key", "Data Collector API" | **Legacy**, support ended Sept 2026 → migrate to **Logs Ingestion API** |
| Vendor has a **REST API**, no connector | **Codeless Connector Framework (CCF)** |
| Firewall Syslog / CEF | **Azure Monitor Agent + DCR** (not an API) |
| Custom TIP **pushes** indicators | **Upload API** (STIX) |
| Sentinel **pulls** a TAXII feed | **TAXII connector** |

### Data OUT to a Third-Party SIEM / Tool

| Says | Answer |
| --- | --- |
| Splunk / QRadar + **Defender XDR** events | **Streaming API → Event Hubs** (or Storage) |
| Code needs XDR **incidents / alerts** | **Graph** `incidents`, `alerts_v2` (legacy `/security/alerts` retired Oct 2026) |
| Splunk + **Defender for Cloud** alerts | **Continuous export → Event Hubs** |
| Splunk + **Entra ID / Azure** logs | **Diagnostic settings → Event Hubs** |
| SIEM + **Microsoft 365 audit** | **Office 365 Management Activity API** |
| **Power BI** of Secure Score | **Continuous export to Log Analytics**, Secure Score API or **Resource Graph** |

### Identity and Microsoft 365 as Code

| Says | Answer |
| --- | --- |
| Conditional Access / PIM / access reviews **as code** | **Microsoft Graph** |
| Playbook **disables user / revokes sessions** | **Graph** (`revokeSignInSessions`) |
| "Which app called Graph?" | **Graph activity logs** (P1/P2) |
| App needs **one** SharePoint site / some mailboxes only | **`Sites.Selected`** / Exchange **RBAC for Applications** |
| Provision / deprovision users in a SaaS app | **SCIM** |
| App calling an API without secrets | **Managed identity** / workload identity federation |

### Azure Resources

| Says | Answer |
| --- | --- |
| Query posture across **many subscriptions** | **Azure Resource Graph** |
| Enable Defender plans on **every new subscription** | `Pricings` API in the vending pipeline, or **Azure Policy** |
| "Every change, portal or code, must obey RBAC and Policy" | It's all **ARM** underneath, so yes |

### SaaS (Defender for Cloud Apps)

| Says | Answer |
| --- | --- |
| Files at rest, activity logs, suspend user in Box / Salesforce | **App connector** (API) |
| Block download **in real time** on unmanaged devices | **Conditional Access App Control** (reverse proxy) |
| Unknown apps in use | **Cloud Discovery** (logs) |

### Protect Your Own APIs

| Says | Answer |
| --- | --- |
| Block SQLi / XSS to the API | **WAF** |
| Validate tokens, rate limit, quotas | **API Management** |
| Detect OWASP API Top 10 abuse | **Defender for APIs** |
| Find unauthenticated / exposed APIs | **Defender CSPM** API posture |

---

## 4. Decision Tree

```
Moving security data or settings with code?
│
├─ Defender for Cloud export or config?
│    ├─ RG scope / Logic Apps / other tenant / many configs → REST API
│    ├─ Same on many subscriptions                          → Azure Policy
│    └─ One subscription                                    → Portal
│
├─ Data INTO Sentinel?
│    ├─ Microsoft source           → Built-in connector
│    ├─ My app pushes              → Logs Ingestion API + DCR
│    ├─ Vendor REST API, no conn.  → Codeless Connector Framework
│    ├─ Syslog / CEF               → AMA + DCR
│    └─ Threat intel               → TAXII (pull) / Upload API (push)
│
├─ Data OUT to another SIEM?
│    ├─ Azure / Entra / Defender for Cloud → Event Hubs
│    ├─ Defender XDR events                → Streaming API → Event Hubs
│    └─ Microsoft 365 audit                → Management Activity API
│
├─ Identity / M365 as code?            → Microsoft Graph
├─ Query Azure at scale?               → Azure Resource Graph
└─ Protect APIs I publish?
     ├─ Block payload attacks          → WAF
     ├─ Who may call / how often       → API Management
     ├─ Posture findings               → Defender CSPM
     └─ Runtime attack alerts          → Defender for APIs
```

---

## 5. Five Traps

1. **"REST API" offered when a built-in connector exists.** If the question says "least administrative effort", the connector wins.
2. **Azure Policy for resource group export.** Policy is subscription and management group scale only.
3. **Defender for APIs for continuous export.** Wrong product. Export is the Defender for Cloud REST API.
4. **HTTP Data Collector API in a new design.** Legacy. Use the Logs Ingestion API.
5. **App connector for real-time blocking.** Connectors are out of band. Real time needs App Control.

---

## 6. Test Yourself

<details>
<summary>1. Export Defender for Cloud regulatory compliance data at resource group level to a custom risk tool. Which method?</summary>

**Defender for Cloud REST API.** The portal and Azure Policy are subscription level only.
</details>

<details>
<summary>2. Same scenario, but the target is a Logic App.</summary>

**Defender for Cloud REST API** (`automations` resource). In the portal, use workflow automation. Continuous export there only offers Event Hubs and Log Analytics.
</details>

<details>
<summary>3. Send continuous export to the same Log Analytics workspace from 250 subscriptions.</summary>

**Azure Policy** (DeployIfNotExists) at management group scope.
</details>

<details>
<summary>4. Detect data exfiltration through APIs published in API Management.</summary>

**Defender for APIs.**
</details>

<details>
<summary>5. An in-house app must send its security logs to Sentinel with transformations that remove PII.</summary>

**Logs Ingestion API** with a **data collection rule** (the DCR transformation removes the PII).
</details>

<details>
<summary>6. Splunk must receive Defender XDR advanced hunting events in near real time.</summary>

**Defender XDR Streaming API → Event Hubs.**
</details>

<details>
<summary>7. A third-party SIEM needs the Microsoft 365 unified audit log.</summary>

**Office 365 Management Activity API.**
</details>

<details>
<summary>8. Find all APIs in Function Apps that accept unauthenticated calls.</summary>

**Defender CSPM API security posture.** Defender for APIs covers APIM only.
</details>

<details>
<summary>9. Review files already stored in Box and quarantine the risky ones.</summary>

**Defender for Cloud Apps app connector** (API).
</details>

<details>
<summary>10. Deploy the same Conditional Access policies to three tenants from a pipeline.</summary>

**Microsoft Graph** (Conditional Access policies API).
</details>

---

## Related

- [[REST APIs and Security Data Flows]]
- [[Microsoft Graph]]
- [[Defender for Cloud REST API]]
- [[Defender for APIs]]
- [[API Management and Security]]
- [[Azure Security Logging]]
- [[Azure Event Hubs]]
- [[Threat Intelligence]]
- [[SaaS Application Discovery and Control]]
- [[Architecture Decisions]]
