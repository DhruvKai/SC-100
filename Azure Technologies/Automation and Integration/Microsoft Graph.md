---
tags:
  - sc100
type: service
domain:
  - identity
  - security-operations
aliases:
  - Graph
  - Graph API
  - Microsoft Graph API
  - Microsoft Graph PowerShell
  - Graph security API
---

# Microsoft Graph

> [!IMPORTANT]
> - **Microsoft Graph is one reception desk for Microsoft 365, Entra ID, Intune and Defender XDR.** A script hands it a request, and Graph does the job or returns the data.
> - **Graph = people, devices, mail, alerts. ARM = Azure resources.** Don't mix them up with **Azure Resource Graph**, which only *queries* Azure resources.
> - **Automation with Graph = clicks turned into code.** Create users, disable leavers, export Conditional Access, pull incidents.
> - **Secure it like a master key:** least-privilege permissions, a managed identity rather than a secret, and admin consent reviewed.
> - **Exam trap:** **Application** permission reaches the **whole tenant** with no user signed in. **Delegated** never exceeds the signed-in user.

## Purpose

A single REST API (`https://graph.microsoft.com`) for reading and changing data in [[Entra ID]], Microsoft 365, [[Intune]] and [[Microsoft Defender XDR]], used by scripts, playbooks and apps.

---

## Why Architects Choose It

- **One API, one token, many services.** Users, groups, [[Conditional Access]], [[PIM]], mail, Teams, devices and security incidents all sit behind the same endpoint and the same [[OAuth 2.0 and OpenID Connect|OAuth 2.0]] permission model.
- **Identity as code.** Conditional Access policies, access reviews and entitlement management can be backed up, version-controlled and deployed through pipelines (see [[Conditional Access Design and Deployment]]).
- **SOAR response actions.** [[Microsoft Sentinel]] playbooks ([[Logic Apps]]) call Graph to disable a user, revoke sessions or reset risk. That's the "respond" step in [[Playbooks and Automation Rules]].
- **Security data out.** Graph security API: `incidents`, `alerts_v2` and `runHuntingQuery` (advanced hunting from code). See [[REST APIs and Security Data Flows]].
- **One permission model to govern.** Every app that touches tenant data asks for Graph permissions. Reviewing those permissions is how you control app risk ([[SaaS Application Discovery and Control|App Governance]]).

---

## How Automation Uses Graph

```mermaid
flowchart LR
    subgraph Callers["Who calls Graph"]
        PB["Sentinel playbook<br/>(Logic App)"]
        RB["Azure Automation runbook /<br/>Azure Function"]
        PL["CI/CD pipeline<br/>(GitHub Actions, Azure DevOps)"]
        PS["Admin script<br/>(Graph PowerShell SDK)"]
    end
    subgraph Auth["Identity (Entra ID token)"]
        MI["Managed identity"]
        WIF["Workload identity federation"]
        SP["Service principal<br/>(certificate)"]
    end
    PB --> MI
    RB --> MI
    PL --> WIF
    PS --> SP
    MI --> G["graph.microsoft.com"]
    WIF --> G
    SP --> G
    G --> E["Entra ID: users, groups,<br/>CA, PIM, risky users"]
    G --> M["Microsoft 365: mail,<br/>SharePoint, Teams"]
    G --> I["Intune: devices,<br/>compliance"]
    G --> S["Defender XDR: incidents,<br/>alerts, hunting"]
```

### Common automation jobs

| Job | Graph call (simplified) | Typical caller |
| --- | --- | --- |
| Joiner: create accounts from an HR file | `POST /users`, add to groups | Runbook / Entra provisioning |
| Leaver: block access now | `PATCH /users/{id}` with `accountEnabled: false`, then `revokeSignInSessions` | Playbook / runbook |
| Compromised user response | Disable, revoke sessions, confirm compromised (`riskyUsers`) | [[Microsoft Sentinel]] playbook |
| Back up / deploy [[Conditional Access]] | `GET/POST /identity/conditionalAccess/policies` | Pipeline |
| Automate [[PIM]], access reviews | Identity governance APIs ([[Microsoft Entra ID Governance]]) | Pipeline / runbook |
| Read risky users, risk detections | `/identityProtection/riskyUsers`, `riskDetections` ([[Identity Protection]], needs P2) | Report / SIEM |
| Check device compliance | `/deviceManagement/managedDevices` ([[Intune]]) | Report |
| Pull incidents into ITSM | `/security/incidents`, `alerts_v2` | Logic App / connector |
| React to changes, don't poll | **Change notifications** (webhooks / Event Hubs) | App |

> [!TIP]
> - **Polling vs. change notifications:** don't ask "anything new?" every minute. Subscribe and Graph tells you when something changes.
> - **Graph PowerShell SDK** (`Connect-MgGraph`) replaced the retired **AzureAD** and **MSOnline** modules. A script using the old modules is a modernization finding.

---

## Securing Graph Access (the SC-100 part)

| Design point | Recommendation |
| --- | --- |
| **Permission type** | **Delegated** = the app acts as the signed-in user (it can only do what that user can do). **Application** = the app acts as itself, with no user, for unattended automation. Application permissions always need **admin consent**. |
| **Least privilege** | Pick the narrowest permission: `User.Read.All` rather than `Directory.ReadWrite.All`. Use resource-scoped permissions: **`Sites.Selected`** (SharePoint), **RBAC for Applications** (Exchange Online mailboxes). |
| **Credential** | Azure-hosted automation → **[[Managed Identities\|managed identity]]** (no secret). Outside Azure (GitHub, other clouds) → **[[Workload Identity Federation]]**. Otherwise a **certificate**, never a client secret in code. |
| **Granting Graph rights to a managed identity** | There's no portal blade for it. Assign the Graph **app role** to the managed identity's service principal with Graph PowerShell or the API. |
| **Consent control** | Restrict user consent and use the **admin consent workflow**. Illicit consent grants (a malicious app tricks a user into granting Graph access) are a known attack path. |
| **Monitor** | **Microsoft Graph activity logs** (`MicrosoftGraphActivityLogs`, via diagnostic settings, needs Entra ID P1/P2) + **App Governance** in Defender for Cloud Apps for overprivileged or unusual apps. |
| **Restrict where apps sign in from** | [[Conditional Access]] for workload identities (Workload ID Premium licence). |

---

## When to Use

- Automating identity lifecycle: joiners, movers, leavers.
- SOAR response actions on users and sessions (disable, revoke, confirm compromised).
- Conditional Access, PIM and access reviews **as code**.
- Pulling Defender XDR incidents/alerts or running advanced hunting from a script or another tool.
- Reading Microsoft 365, Intune or Entra data for reports and dashboards.

## When NOT to Use

- Managing **Azure resources** (VMs, VNets, Key Vault, Defender for Cloud plans) → ARM / [[Defender for Cloud REST API]].
- **Querying Azure resources at scale** across subscriptions → [[Azure Resource Graph]].
- **Streaming high-volume logs** to a SIEM → diagnostic settings / Streaming API → [[Azure Event Hubs]] (Graph `auditLogs` is for small pulls).
- Microsoft 365 **unified audit log** to a SIEM → Office 365 Management Activity API (see [[Purview Audit]]).
- Pushing threat indicators into Sentinel → **Upload API**. The old Graph `tiIndicators` route is the deprecated [[Threat Intelligence Platform (TIP) Connector]].

---

## Exam Tips

- "Conditional Access / PIM / access reviews **as code**" → **Microsoft Graph**.
- "Playbook must **disable the user and revoke sessions**" → Logic App → **Graph**.
- "Unattended script, no user signed in" → **application** permissions + **admin consent**.
- "Automation in Azure calls Graph, no secrets to manage" → **managed identity**.
- "Which app read the CEO's mailbox through the API?" → **Microsoft Graph activity logs**.
- "Third-party SIEM needs Defender XDR **incidents**" → Graph security API. Raw XDR events → Streaming API.

## AZ-500 Overlap

- App registrations, service principals, managed identities, API permissions and admin consent.
- Delegated vs. application permissions.
- Graph Explorer and the Graph PowerShell SDK at configuration level.

## What's New in SC-100

- Graph as the **automation backbone** of identity governance and SOAR, not just an API to try in Graph Explorer.
- Designing **least privilege for workloads**: resource-scoped permissions (`Sites.Selected`, RBAC for Applications), managed identities, workload identity federation, CA for workload identities.
- Treating **app consent and Graph permissions as attack surface**: monitor with Graph activity logs and App Governance.
- Choosing the **right API**: Graph vs. ARM vs. Resource Graph vs. Event Hubs streaming.

---

## Common Exam Confusion

### Microsoft Graph vs. Azure Resource Graph vs. ARM

| | **Microsoft Graph** | **[[Azure Resource Graph]]** | **Azure Resource Manager (ARM)** |
| --- | --- | --- | --- |
| Covers | Entra ID, Microsoft 365, Intune, Defender XDR | Azure resources + Defender for Cloud posture (`securityresources`) | Azure resources |
| Job | Read **and change** | **Query only**, fast, across subscriptions | Create, change, delete Azure resources |
| Language | REST / OData | KQL | REST (Bicep, Terraform, CLI, PowerShell on top) |
| Example | "Disable this user" | "List every storage account with public access" | "Deploy a Key Vault" / "enable Defender for Servers" |
| Memory hook | **People and productivity** | **Search the inventory** | **Build the infrastructure** |

### Delegated vs. application permissions

| | Delegated | Application |
| --- | --- | --- |
| Acts as | The signed-in user | The app itself |
| Effective rights | Overlap of the app's permission **and** the user's own rights | Everything the permission grants, tenant-wide |
| Consent | User or admin (depends on permission) | **Admin consent always** |
| Use for | Interactive apps, admin tools | Daemons, runbooks, playbooks, pipelines |

### Graph security API vs. Defender for Cloud REST API

| | Graph security API | [[Defender for Cloud REST API]] |
| --- | --- | --- |
| Data | Defender XDR incidents and alerts (endpoint, identity, email, cloud apps) | Azure/multicloud posture, Defender for Cloud alerts, plans, standards |
| Control plane | Microsoft Graph | ARM (`Microsoft.Security`) |

### Managed identity vs. service principal for Graph

| | [[Managed Identities\|Managed identity]] | Service principal (app registration) |
| --- | --- | --- |
| Runs where | Azure resources only | Anywhere |
| Credential | None to manage | Certificate / secret, or federated credential |
| Pick when | Logic App, Function, Automation calls Graph | On-prem script, multi-tenant app, external CI (prefer federation) |

---

## Keywords

- graph.microsoft.com, v1.0 / beta, Graph Explorer
- Microsoft Graph PowerShell SDK, `Connect-MgGraph`
- Delegated permissions, application permissions, admin consent, consent workflow
- `revokeSignInSessions`, `accountEnabled`, confirm compromised
- Conditional Access as code, identity governance APIs
- Graph security API, `incidents`, `alerts_v2`, `runHuntingQuery`
- Change notifications, webhooks
- Microsoft Graph activity logs, `MicrosoftGraphActivityLogs`
- `Sites.Selected`, RBAC for Applications, illicit consent grant

---

## Related Services

- [[Entra ID]]
- [[Identity and Access Management (IAM)]]
- [[Managed Identities]]
- [[Workload Identity Federation]]
- [[OAuth 2.0 and OpenID Connect]]
- [[Conditional Access]]
- [[Conditional Access Design and Deployment]]
- [[PIM]]
- [[Microsoft Entra ID Governance]]
- [[Identity Protection]]
- [[Intune]]
- [[Microsoft Defender XDR]]
- [[Microsoft Sentinel]]
- [[Playbooks and Automation Rules]]
- [[Logic Apps]]
- [[Azure Automation]]
- [[Azure Functions]]
- [[REST APIs and Security Data Flows]]
- [[REST API Cheat Sheet]]
- [[Azure Resource Graph]]
- [[Defender for Cloud REST API]]
- [[SaaS Application Discovery and Control]]
- [[Threat Intelligence Platform (TIP) Connector]]

---

## References

- [Overview of Microsoft Graph](https://learn.microsoft.com/en-us/graph/overview) — Microsoft Learn
- [Microsoft Graph permissions overview](https://learn.microsoft.com/en-us/graph/permissions-overview) — Microsoft Learn
- [Use the Microsoft Graph security API](https://learn.microsoft.com/en-us/graph/api/resources/security-api-overview) — Microsoft Learn
- [Access Microsoft Graph activity logs](https://learn.microsoft.com/en-us/graph/microsoft-graph-activity-logs-overview) — Microsoft Learn
- [Microsoft Graph PowerShell SDK overview](https://learn.microsoft.com/en-us/powershell/microsoftgraph/overview) — Microsoft Learn
