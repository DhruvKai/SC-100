---
tags:
  - sc100
type: concept
domain:
  - infrastructure
  - security-operations
aliases:
  - Security alerts
  - Defender for Cloud security alerts
  - MDC alerts
  - Alert suppression rules
  - Security incidents (Defender for Cloud)
---

# Defender for Cloud Alerts

> [!IMPORTANT]
> - **An alert means "someone is attacking now". A recommendation means "this could be attacked".**
> - **No paid Defender plan, no alerts.** Alerts come from the workload protection (CWPP) plans: Servers, Storage, SQL, Key Vault and so on.
> - **Many related alerts = one security incident.**
> - **False positive you expect again? Suppression rule. Need action? Workflow automation (Logic App). Need it in a SIEM? Defender XDR / Sentinel connector or continuous export.**
> - **Exam trap:** Hide a future **alert** → **suppression rule**. Excuse a **recommendation** → **exemption**.

## Purpose

Threat detections raised by [[Microsoft Defender for Cloud]]'s workload protection plans when a protected resource shows signs of attack, mapped to MITRE ATT&CK and routed to the SOC.

---

## Why Architects Choose It

- **Detection for cloud workloads**: covers what [[Microsoft Defender XDR]] doesn't watch natively, such as storage, databases, Key Vault, the Azure control plane, containers and App Service. See [[Cloud Workload Protection (CWPP)]].
- **SOC-ready**: alerts and incidents show in the **Defender portal** with two-way status sync, and flow to [[Microsoft Sentinel]].
- **Built-in triage context**: severity, MITRE ATT&CK kill chain intent, affected resources, entities and [[Defender for Cloud Threat Intelligence Reports|threat intelligence reports]].
- **Response without code**: the "Take action" tab, [[Defender for Cloud Workflow Automation|workflow automation]] (Logic Apps) and suppression rules for known noise.

---

## Where Alerts Come From

```mermaid
flowchart LR
    subgraph Plans["Defender plans (paid)"]
        SRV["Servers (P1/P2)<br/>via Defender for Endpoint"]
        DB["Databases / SQL"]
        ST["Storage"]
        KV["Key Vault"]
        ARM["Resource Manager"]
        CT["Containers"]
        AS["App Service"]
        API["APIs / AI services"]
    end
    Plans --> AL["Security alert<br/>severity + MITRE intent"]
    AL --> INC["Security incident<br/>(correlated alerts)"]
    AL --> SUP["Suppression rule?<br/>→ Dismissed"]
    AL --> WA["Workflow automation<br/>→ Logic App"]
    AL --> EM["Email notification<br/>(security contacts)"]
    AL --> XDR["Defender portal<br/>(two-way status sync)"]
    XDR --> SEN["Microsoft Sentinel"]
    AL --> CE["Continuous export<br/>→ Log Analytics / Event Hubs"]
```

Detection methods: Microsoft threat intelligence, behavioral analytics and anomaly detection (machine learning baselines per deployment).

---

## Alert Anatomy

| Element | What it tells you |
| --- | --- |
| **Severity** | High / Medium / Low / Informational (table below) |
| **Status** | Active, In progress, Dismissed, Resolved. Change it per alert or in bulk ("Change status"). |
| **MITRE ATT&CK tactic** | "Kill chain intent" of the activity, e.g. Initial Access, Credential Access, Exfiltration |
| **Affected resource + entities** | Resource, IPs, files, processes, accounts |
| **Threat intelligence report** | Activity group / campaign / threat summary PDF where available ([[Defender for Cloud Threat Intelligence Reports]]) |
| **Take action tab** | **Inspect resource context** · **Mitigate the threat** · **Prevent future attacks** · **Trigger automated response** · **Suppress similar alerts** |

### Severity

| Severity | Meaning | Example |
| --- | --- | --- |
| **High** | High probability the resource **is compromised** | Known malicious tool such as Mimikatz runs |
| **Medium** | Suspicious activity, possibly compromised (often ML/anomaly-based) | Sign-in from an unusual location |
| **Low** | Benign positive or a **blocked** attack | Log cleared (often normal admin work) |
| **Informational** | Not alarming alone, matters inside an incident | Seen only as part of a correlated incident |

Severity = the specific trigger + confidence that the intent was malicious.

---

## Key Mechanisms

| Mechanism | What it does | Key facts |
| --- | --- | --- |
| **Security incident** | Correlates related alerts and context into one incident | Can also rule out activity that only looks like attack steps |
| **Suppression rule** | Automatically **dismisses** matching future alerts (expected noise, false positives) | Scope: subscription (portal/REST) or management group (via **Azure Policy**). Alert type Custom or All, optional entity conditions, expiry date or none, **Simulate** before saving. Dismissed alerts stay in the list but don't notify. Create/delete: **Security Admin** or **Owner**. |
| **Email notifications** | Emails security contacts | Default: **subscription Owners** for **High** alerts and attack paths. Add roles or addresses and a minimum severity. Throttled per address: **High 4/day, Medium 2/day, Low 1/day**. Set by **Security Admin, Owner or Contributor**, or the `securityContacts` API. |
| **Workflow automation** | Runs a Logic App when an alert fires | The low-code "evaluate and remediate" answer ([[Defender for Cloud Workflow Automation]]) |
| **Sample alerts** | Creates simulated alerts per plan to test SIEM, email and automation | Alerts page → **Sample alerts**. Needs **Subscription Contributor**. |
| **Retention in portal** | Alerts shown for **90 days**, even if the resource was deleted | Export for longer retention |

---

## Getting Alerts to the SOC

| Destination | Path | Notes |
| --- | --- | --- |
| **Defender portal** ([[Microsoft Defender XDR]]) | Native integration once Defender for Cloud is enabled | Alerts in the XDR queue, incidents merged. **Status syncs both ways.** **Informational** alerts aren't sent. Access: Defender XDR Unified RBAC, or Global Admin / Security Admin. |
| **[[Microsoft Sentinel]]** | **Tenant-based Microsoft Defender for Cloud** connector (Preview, Content hub) alongside the Defender XDR connector | Disconnect the legacy **subscription-based** connector and turn off duplicate incident rules |
| Third-party SIEM / data lake | **Continuous export** → [[Azure Event Hubs]] (or Log Analytics) | See [[Defender for Cloud REST API]] |
| Custom SOAR / ITSM | `Alerts` REST API or workflow automation | |
| Ad hoc report | CSV download from the alerts page | |
| Query at scale | [[Azure Resource Graph]] (`securityresources`) | |

---

## When to Use

- Detecting active threats on Azure, AWS, GCP and Arc-enabled workloads.
- Feeding cloud workload detections into one SOC queue (Defender XDR / Sentinel).
- Auto-responding to cloud threats with Logic Apps.
- Cutting known noise (pen test IPs, scanners) with suppression rules.

## When NOT to Use

- Fixing **misconfigurations** → [[Defender for Cloud Recommendations]] (posture, not threats).
- Hiding a **recommendation** for a resource → **exemption**, not a suppression rule.
- Cross-product correlation with non-Microsoft logs → [[Microsoft Sentinel]] analytics rules.
- Endpoint, email or identity threats on user devices → [[Microsoft Defender XDR]] products.

---

## Exam Tips

- "Alerts about **suspicious authentication** need evaluating and remediating, **minimal development**" → **Logic Apps** via workflow automation.
- "Stop alerts for a known, approved scanner without losing detection elsewhere" → **suppression rule** scoped with entity conditions.
- "Apply suppression to every subscription in a management group" → **Azure Policy**.
- "Security team, not just Owners, must get emails for Medium alerts" → **email notifications**: add roles/addresses, set minimum severity.
- "Test that alerts reach the SIEM" → **sample alerts**.
- "Stream alerts to Splunk / QRadar" → **continuous export → Event Hubs**.
- "Which MITRE tactic was used?" (active attack) → the **alert**. "Which tactic **could** be used?" (weakness) → the **recommendation**.

## AZ-500 Overlap

- Enabling Defender plans, viewing and triaging alerts, changing status.
- Email notifications, suppression rules, sample alerts.
- Workflow automation basics and continuous export.

## What's New in SC-100

- **Designing the alert flow**: which alerts go to the Defender portal, Sentinel, a third-party SIEM or ITSM, and avoiding duplicate incidents when moving to the tenant-based connector.
- **Governing noise at scale**: suppression through Azure Policy at management group level, notification routing as code.
- **Plan selection decides detection coverage**: no plan means no alerts for that resource type (see [[Defender Cheat Sheet]]).

---

## Common Exam Confusion

### Alert vs. recommendation vs. incident

| | Alert | [[Defender for Cloud Recommendations\|Recommendation]] | Security incident |
| --- | --- | --- | --- |
| Means | Attack activity **detected** | Weakness that **could** be exploited | Several related alerts |
| Comes from | Paid Defender plans (CWPP) | Standards / Azure Policy (CSPM) | Alert correlation |
| Affects Secure Score | No | Yes | No |
| Hide it | Suppression rule (dismiss) | Exemption | n/a |
| Act on it | Take action, Logic App | Fix / Quick fix, owner, Enforce/Deny | Investigate in Defender portal / Sentinel |

### Suppression rule vs. exemption vs. dismiss

| | Suppression rule | Exemption | Dismiss |
| --- | --- | --- | --- |
| Applies to | **Future** matching alerts | A **recommendation** on a resource | **One** existing alert |
| Automatic | Yes | Yes (until expiry) | No, manual |

### Defender for Cloud alerts vs. Azure Monitor alerts vs. Sentinel incidents

| | Defender for Cloud alert | [[Azure Monitor Alerts and Action Groups\|Azure Monitor alert]] | Sentinel incident |
| --- | --- | --- | --- |
| Detects | Threats (security) | Metric, log or activity conditions you define (operations) | Correlated threats from any connected source |
| Automation | Workflow automation → Logic App | Action group | Automation rule → playbook |

---

## Keywords

- Security alerts, security incidents, kill chain intent, MITRE ATT&CK
- Severity: High, Medium, Low, Informational
- Take action: inspect resource context, mitigate the threat, prevent future attacks, trigger automated response, suppress similar alerts
- Suppression rules, Simulate, dismissed
- Email notifications, security contacts, notify about alerts with the following severity
- Sample alerts, alert validation
- Tenant-based Defender for Cloud connector, bidirectional sync
- Continuous export, Event Hubs, 90 days

---

## Related Services

- [[Microsoft Defender for Cloud]]
- [[Cloud Workload Protection (CWPP)]]
- [[Defender for Cloud Recommendations]]
- [[Defender for Cloud Workflow Automation]]
- [[Defender for Cloud REST API]]
- [[Defender for Cloud Threat Intelligence Reports]]
- [[Microsoft Defender XDR]]
- [[Microsoft Sentinel]]
- [[Security Operations]]
- [[Playbooks and Automation Rules]]
- [[Logic Apps]]
- [[Azure Event Hubs]]
- [[Azure Resource Graph]]
- [[Azure Monitor Alerts and Action Groups]]
- [[Azure Policy]]
- [[Defender Cheat Sheet]]

---

## References

- [Security alerts and incidents](https://learn.microsoft.com/en-us/azure/defender-for-cloud/alerts-overview) — Microsoft Learn
- [Manage and respond to security alerts](https://learn.microsoft.com/en-us/azure/defender-for-cloud/manage-respond-alerts) — Microsoft Learn
- [Suppress alerts](https://learn.microsoft.com/en-us/azure/defender-for-cloud/alerts-suppression-rules) — Microsoft Learn
- [Configure email notifications](https://learn.microsoft.com/en-us/azure/defender-for-cloud/configure-email-notifications) — Microsoft Learn
- [Alert validation](https://learn.microsoft.com/en-us/azure/defender-for-cloud/alert-validation) — Microsoft Learn
- [Defender for Cloud in the Defender portal](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-integration-365) — Microsoft Learn
