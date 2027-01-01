---
tags:
  - sc100
type: concept
domain:
  - infrastructure
aliases:
  - Defender for Cloud API
  - Microsoft.Security REST API
---
# Defender for Cloud REST API

> [!IMPORTANT]
> - **This is the API you call to manage Defender for Cloud from code**: export data, enable plans, read Secure Score.
> - **R-L-T-M → REST API**: **R**esource group scope, **L**ogic Apps target, another **T**enant, **M**ultiple export configs. The portal and Azure Policy can't do these.
> - **Not the same as [[Defender for APIs]]**, which is a plan that protects APIs you publish in API Management.
> - **Exam trap:** **PIM, Conditional Access and Entra roles** belong to **Microsoft Graph**, not this API.

Big picture of every API in SC-100: [[REST APIs and Security Data Flows]] · quick revision: [[REST API Cheat Sheet]].

## Purpose

What the `Microsoft.Security` REST API (the programmatic surface under [[Microsoft Defender for Cloud]]) is actually for — which operation groups exist, and the architecture use cases each one enables beyond what the portal gives you.

---

## Why Architects Choose It

- Every portal action in Defender for Cloud — enabling a plan, assigning a standard, reading Secure Score, reviewing an alert — has a corresponding REST operation, which is what makes Defender for Cloud **automatable at landing-zone scale** rather than something configured subscription-by-subscription by hand.
- It's the mechanism behind **infrastructure-as-code security baselines** — enabling Defender plans, assigning regulatory standards, and setting security contacts as part of a subscription-vending pipeline (Bicep/ARM/Terraform calling the same REST surface) rather than a manual post-provisioning checklist.
- It's how Defender for Cloud data reaches systems the portal doesn't — a custom executive dashboard, a non-Sentinel SIEM, a governance tool that needs Secure Score/recommendation data as structured JSON instead of a screenshot.
- Some operations (bulk governance rule assignment, custom recommendations, DevOps connector management at scale) have no efficient portal equivalent for large estates — the API is the only practical way to operate them at scale.

---

## When to Use

- Enabling/configuring Defender for Cloud **plans and sub-plans programmatically** across many subscriptions as part of a landing zone pipeline — the `Pricings` operations (`PUT /providers/Microsoft.Security/pricings/{pricingName}`).
- Assigning regulatory compliance standards or reading compliance results at scale, instead of toggling each subscription manually in the portal — `Standard Assignments`, `Regulatory Compliance Standards/Controls/Assessments`.
- Pulling **Secure Score, control-level scoring, and recommendation (assessment) data** into a custom dashboard or executive report — `Secure Scores`, `Secure Score Controls`, `Secure Score Control Definitions`, `Assessments`, `Assessments Metadata`, `Sub Assessments` (per-resource findings, e.g. individual vulnerabilities under one recommendation).
- Exporting or forwarding **security alerts** into a SIEM/SOAR that isn't natively connected — `Alerts`, `Alerts Suppression Rules` (managing noise programmatically rather than per-alert in the portal).
- Configuring **security notification routing** (who gets emailed on high-severity alerts) as code — `Security Contacts`.
- Onboarding and managing **multicloud connectors** (AWS/GCP) and **DevOps connectors** (GitHub, GitLab, Azure DevOps) at scale for many accounts/orgs — `Security Connectors`, `Azure DevOps Orgs/Projects/Repos`, `Git Hub Owners/Repos`, `Git Lab Groups/Projects/Subgroups`, `DevOps Configurations/Policies/Policy Assignments`.
- Driving **remediation accountability at scale** — assigning an owner and SLA to a recommendation programmatically across many resources — `Governance Rules`, `Governance Assignments`.
- Adding org-specific checks Microsoft doesn't ship — `Custom Recommendations`.
- Automating a response to a state change (a failed assessment, a new alert) via a registered automation resource — `Automations` (the resource that wires Defender for Cloud events to Event Hubs/Log Analytics/Logic Apps, configurable as code).
- SQL-specific vulnerability management as code — `Sql Vulnerability Assessment Scans/Scan Results/Baseline Rules/Settings`.

---

## When NOT to Use

- As a substitute for [[Microsoft Sentinel]]'s native Defender for Cloud data connector for routine SIEM ingestion — the connector already streams alerts/recommendations without custom API polling code; reach for the raw REST API when the target isn't Sentinel, or the data shape needed isn't what the connector provides.
- For one-off, single-subscription changes an admin can make faster in the portal — the API's value is **scale and repeatability**, not replacing every portal click.
- As a way to bypass RBAC — every call is still authorized against the caller's Azure RBAC permissions on the target scope; the API doesn't grant access, it exposes the same permission model programmatically.
- To manage identity/directory-side controls (Conditional Access, PIM) — those are [[Microsoft Graph]]/Entra ID APIs, a different control plane entirely (see [[Identity and Access Management (IAM)]]).

---

## Architecture

```mermaid
flowchart TD
    subgraph Posture["Posture & scoring"]
        SS["Secure Scores /<br/>Secure Score Controls"]
        Assess["Assessments /<br/>Sub Assessments"]
    end
    subgraph Compliance["Regulatory compliance"]
        StdA["Standard Assignments"]
        RCS["Regulatory Compliance<br/>Standards / Controls / Assessments"]
    end
    subgraph Config["Plan & policy config"]
        Pricing["Pricings<br/>(enable/configure Defender plans)"]
        Contacts["Security Contacts"]
        Gov["Governance Rules /<br/>Governance Assignments"]
    end
    subgraph Detection["Detection & response"]
        Alerts["Alerts /<br/>Alerts Suppression Rules"]
        Auto["Automations<br/>(trigger Logic Apps / Event Hub / Log Analytics)"]
    end
    subgraph Onboarding["Multicloud & DevOps onboarding"]
        Conn["Security Connectors<br/>(AWS / GCP)"]
        DevOps["Azure DevOps / GitHub / GitLab<br/>orgs, repos, policies"]
    end

    Pipeline["IaC pipeline / automation script"] --> Pricing
    Pipeline --> StdA
    Pipeline --> Contacts
    Pipeline --> Conn
    Pipeline --> Gov

    SIEM["Custom SIEM / dashboard"] --> Alerts
    SIEM --> SS
    SIEM --> RCS
```

---

## Notable Operation Groups

| Operation group | Use case |
| --- | --- |
| `Pricings` | Enable/disable a Defender plan and sub-plan (e.g., `VirtualMachines` plan with `subPlan=P1/P2`) at subscription or resource scope — the API behind programmatic Defender plan rollout. |
| `Assessments` / `Assessments Metadata` / `Sub Assessments` | Read recommendation-level and per-resource finding-level posture data — the raw data behind Secure Score and the Regulatory compliance dashboard. |
| `Secure Scores` / `Secure Score Controls` / `Secure Score Control Definitions` | Read the calculated Secure Score and its control-level breakdown — see [[Secure Score Mechanics]] for the formula this data feeds. |
| `Standard Assignments` / `Regulatory Compliance Standards` / `Regulatory Compliance Controls` / `Regulatory Compliance Assessments` | Programmatically assign a standard to a scope and read its control/assessment-level compliance results — the API form of [[Assigning Regulatory Compliance Standards]]. |
| `Alerts` / `Alerts Suppression Rules` | Read/dismiss security alerts and manage suppression rules at scale. |
| `Security Contacts` | Configure who receives security notification emails, and at what severity — as code. |
| `Governance Rules` / `Governance Assignments` | Assign an owner and remediation SLA to a recommendation across resources — accountability at scale. |
| `Custom Recommendations` | Register organization-specific checks Microsoft doesn't ship natively. |
| `Automations` | Manage the resource that triggers a Logic App/Event Hub/Log Analytics export when a Defender for Cloud event (alert, assessment change) occurs. |
| `Security Connectors` | Onboard/manage AWS accounts and GCP projects as multicloud connectors. |
| `Azure DevOps Orgs/Projects/Repos`, `Git Hub Owners/Repos`, `Git Lab Groups/Projects/Subgroups`, `DevOps Configurations/Policies/Policy Assignments` | Manage DevOps security connectors and policies (see [[DevOps Security]]) across many repos/orgs. |
| `Sql Vulnerability Assessment *` | Manage SQL vulnerability assessment scans, results, and baseline rules programmatically. |

---

## Continuous Export: Portal vs. REST API vs. Azure Policy

**Continuous export** streams Defender for Cloud data as it changes, or as weekly snapshots. Exportable data: **recommendations** (+ severity, security findings), **Secure Score** (+ controls), **security alerts**, **regulatory compliance**, **attack paths**. Under the hood every export configuration is an **`Microsoft.Security/automations`** resource, the same resource type that powers **workflow automation** (Logic Apps).

| Method | Scope | Destinations | Extras / limits |
| --- | --- | --- | --- |
| **Azure portal** (Environment settings → subscription → Continuous export) | **Subscription only** | Event Hubs, Log Analytics | **One** export configuration per subscription. Target can be in another **subscription**, but not another tenant. |
| **REST API** (`Automations`) | **Subscription or resource group** | Event Hubs, Log Analytics, **Logic Apps** (the automation action types) | **Multiple** configurations per subscription, tags, finer filters, and **cross-tenant** targets (the only supported way to export to another tenant). |
| **Azure Policy** (DeployIfNotExists) | Subscription(s), assigned at **management group** scale | Event Hubs, Log Analytics | At-scale rollout for many subscriptions. **No cross-tenant**, and Lighthouse doesn't fix that. |

```
Need to export Defender for Cloud data continuously…
  ├─ Scope = RESOURCE GROUP?                  → REST API
  ├─ Destination = LOGIC APPS?                → REST API (automations resource)
  │                                              (portal: use "Workflow automation" instead)
  ├─ Destination in ANOTHER TENANT?           → REST API
  ├─ More than one config per subscription?   → REST API
  ├─ Same config on 100s of subscriptions?    → Azure Policy (DeployIfNotExists)
  └─ One subscription → LA / Event Hub        → Azure portal
```

### Exam Scenario (got wrong)

> Defender for Cloud monitors compliance for Azure workloads. Resources also live in other hybrid clouds, and a **custom risk management system** tracks compliance and remediation across them. Design **continuous export of regulatory compliance data**.

| Requirement | Answer | Why the others fail |
| --- | --- | --- |
| **Export at the resource group level** | **Defender REST API** | Portal and Azure Policy configure exports at **subscription** level only. |
| **Export to Azure Logic Apps** | **Defender REST API** ✅ | The portal's Continuous export page only offers **Event Hubs** and **Log Analytics** tabs. Azure Policy is for enforcement and deploy-at-scale. |

**Trap:** "Azure Policy" feels right because compliance and policy go together. But Policy only helps **roll out** an export config across subscriptions. It can't go below subscription scope or target Logic Apps. **Anything non-default (RG scope, Logic Apps, cross-tenant, multiple configs) = REST API.**

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Rolling out Defender plans/standards<br/>across many subscriptions via IaC?"] -->|Yes| A1["Pricings + Standard Assignments<br/>in the landing zone pipeline"]
    Q1 -->|No| Q2["Need alert data in a non-Sentinel<br/>SIEM/SOAR?"]
    Q2 -->|Yes| A2["Alerts API (or the Sentinel<br/>connector if the target is Sentinel)"]
    Q2 -->|No| Q3["Need Secure Score/recommendation data<br/>in a custom dashboard?"]
    Q3 -->|Yes| A3["Secure Scores + Assessments API"]
    Q3 -->|No| Q4["Need to assign remediation owners/SLAs<br/>across hundreds of resources?"]
    Q4 -->|Yes| A4["Governance Rules + Governance Assignments"]
    Q4 -->|No| Q5["Onboarding many AWS/GCP accounts<br/>or DevOps orgs?"]
    Q5 -->|Yes| A5["Security Connectors /<br/>DevOps connector operation groups"]
    Q5 -->|No| A6["A single, one-off portal change<br/>is simpler — skip the API"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| Defender for Cloud REST API vs. Sentinel's Defender for Cloud connector | The connector is a purpose-built, low-effort ingestion path *into Sentinel specifically*. The raw REST API is general-purpose — needed when the destination isn't Sentinel, or when writing (assigning plans/standards) rather than just reading alerts. |
| `Pricings` API vs. portal plan toggle | Same underlying action (enable a Defender plan), but the API is idempotent and scriptable across many subscriptions — the portal toggle doesn't scale past a handful of subscriptions managed by hand. |
| `Standard Assignments`/`Regulatory Compliance *` API vs. Manage compliance policies (portal) | Same underlying Azure Policy initiative assignment described in [[Assigning Regulatory Compliance Standards]] — the API version is how that workflow gets embedded in a landing zone pipeline instead of performed manually per subscription. |
| Defender for Cloud REST API vs. [[Defender for APIs]] | This API **manages Defender for Cloud** (export, plans, scores). Defender for APIs is a **Defender for Cloud plan** that detects attacks on APIs you publish in [[API Management and Security\|API Management]]. |
| Defender for Cloud REST API vs. Microsoft Graph Security API | Defender for Cloud's API is scoped to Azure/multicloud *resource* posture, alerts, and compliance. Microsoft Graph's security surface (and Defender XDR's own APIs) covers identity/endpoint/email alerts and incidents — a different product family, relevant to [[Microsoft Defender XDR]] instead. |

---

## AZ-500 Review

AZ-500 doesn't test the Defender for Cloud REST API directly — API-driven automation of security posture at landing-zone scale is new SC-100 architecture territory, building on the portal-level Defender for Cloud knowledge AZ-500 assumes.

---

## What's New for SC-100

- Recognize the REST API as the mechanism that turns Defender for Cloud from a per-subscription portal tool into a landing-zone-scale, IaC-driven security baseline — the architecture answer to "enforce this consistently across 200 subscriptions."
- Know `Pricings` by name as the operation that enables Defender plans as code — a common "how do we guarantee every new subscription has Defender for Servers enabled" design answer.
- Know `Standard Assignments`/`Regulatory Compliance *` as the programmatic counterpart to the manual "Manage compliance policies" workflow in [[Assigning Regulatory Compliance Standards]].
- Recognize `Governance Rules`/`Governance Assignments` as the API-driven answer to "hold resource owners accountable for remediation SLAs" at scale — a governance, not just a technical, capability.
- Distinguish this API's scope (Azure/multicloud resource posture) from Microsoft Graph Security/Defender XDR APIs (identity/endpoint/email) — different product surfaces the exam can conflate.

---

## Exam Tips

- "Ensure every newly vended subscription automatically has Defender for Servers enabled" → call the `Pricings` API from the landing zone pipeline, not a manual post-provisioning step.
- "Assign PCI DSS to 300 subscriptions consistently" → `Standard Assignments` via the API (or assign once at management group scope — see [[Assigning Regulatory Compliance Standards]]), not per-subscription portal toggling.
- "Feed Secure Score into an executive Power BI dashboard" → `Secure Scores`/`Assessments` API, not a manual export.
- "Alerts need to reach a third-party SOAR platform that isn't Sentinel" → the `Alerts` REST API (or the `Automations` resource to push events out), not assuming Sentinel is the only path.
- "Continuous export at **resource group** level" or "export to **Logic Apps**" or "export to a workspace in **another tenant**" → **REST API**. Portal and Azure Policy are subscription-level.
- A scenario about Conditional Access, PIM, or Entra ID role automation pointing to this API is a trap — that's Microsoft Graph/Entra ID's API surface, not Defender for Cloud's.

---

## Common Exam Confusion

- **Defender for Cloud REST API vs. Sentinel connector** — general-purpose read/write API vs. purpose-built Sentinel ingestion path.
- **Defender for Cloud REST API vs. Microsoft Graph Security API** — Azure/multicloud resource posture vs. identity/endpoint/email security data.
- **Defender for Cloud REST API vs. [[Defender for APIs]]**: the management API of Defender for Cloud vs. a protection plan for APIs published in API Management. Similar names, unrelated answers. "Export / resource group / Logic Apps / tenant" → this API. "OWASP API Top 10 / API attacks" → Defender for APIs.
- **`Pricings` API vs. `Standard Assignments` API** — enabling a Defender *plan* (what protects the resource) vs. assigning a *regulatory standard* (what you're measured against) — easy to conflate, different operations.

---

## Keywords

- `Microsoft.Security` resource provider, Defender for Cloud REST API
- Pricings (enable Defender plans as code)
- Assessments, Sub Assessments, Assessments Metadata
- Secure Scores, Secure Score Controls, Secure Score Control Definitions
- Standard Assignments, Regulatory Compliance Standards/Controls/Assessments
- Alerts, Alerts Suppression Rules
- Security Contacts, Governance Rules, Governance Assignments, Custom Recommendations
- Automations (Logic App/Event Hub/Log Analytics trigger resource)
- Security Connectors (multicloud), DevOps connector operation groups
- SQL Vulnerability Assessment API operations
- Infrastructure as code, landing zone security baseline

---

## Related Services

- [[Microsoft Defender for Cloud]]
- [[Security Posture Assessments]]
- [[Assigning Regulatory Compliance Standards]] — the manual portal workflow this API automates.
- [[Secure Score Mechanics]] — the calculation behind the data this API exposes.
- [[Azure Policy]] — the underlying assignment mechanism for standards.
- [[Microsoft Sentinel]] — native connector vs. raw API, compared above.
- [[Azure Landing Zones]] — where this API gets embedded as IaC.
- [[DevOps Security]] — DevOps connector operation groups.
- [[Playbooks and Automation Rules]] — `Automations` resource, Logic Apps integration.
- [[Defender for Cloud Workflow Automation]] — the portal feature the `Automations` resource backs (alert/recommendation/compliance → Logic App).
- [[Azure Event Hubs]] — continuous export streaming target for third-party SIEMs.
- [[Defender for APIs]] — the similarly named plan that protects your APIs; not this API.
- [[REST APIs and Security Data Flows]] — every API in SC-100 and where it moves data.
- [[Azure Resource Graph]] — query Secure Score and recommendations across subscriptions without calling this API per subscription.

---

## References

- [Microsoft Defender for Cloud REST APIs](https://learn.microsoft.com/en-us/rest/api/defenderforcloud/) — Microsoft Learn
- [Pricings - Update](https://learn.microsoft.com/en-us/rest/api/defenderforcloud/pricings/update) — Microsoft Learn
- [Set up continuous export in the Azure portal](https://learn.microsoft.com/en-us/azure/defender-for-cloud/continuous-export) — Microsoft Learn
- [Export alerts and recommendations with continuous export](https://learn.microsoft.com/en-us/azure/defender-for-cloud/benefits-of-continuous-export) — Microsoft Learn
- [[Exam Objectives]]
- [Continuous export with the REST API](https://learn.microsoft.com/en-us/azure/defender-for-cloud/continuous-export-rest-api) — Microsoft Learn
- [Automations: create or update](https://learn.microsoft.com/en-us/rest/api/defenderforcloud/automations/create-or-update) — Microsoft Learn
