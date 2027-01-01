---
tags:
  - sc100
  - lab
type: lab
domain:
  - ops-identity-compliance
source: https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/05-LAB_SC_100_Lab1_Ex1_Sentinel.md
---

# Lab 05 — Security Operations Center (Sentinel RBAC)

> [!IMPORTANT]
> - **Sentinel role ladder:** **Reader** (view) → **Responder** (view + **manage incidents**: assign, status, dismiss) → **Contributor** (create/edit workbooks, analytics rules, **install content hub solutions**).
> - **Assign at the resource group that holds the workspace**, so playbooks and workbooks in that group are covered too.
> - **"A team may see only *its* logs"** → **resource-context RBAC** or **table-level RBAC**, not a Sentinel role.
> - **Exam trap:** Managing incidents needs **Responder**, not Contributor. Running playbooks needs a **separate** role.

**Lab:** 45 min · Azure portal · [source](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/05-LAB_SC_100_Lab1_Ex1_Sentinel.md)

## Scenario

Contoso is deploying Microsoft Sentinel as its SIEM. The SOC has **analysts** (view everything, assign and dismiss incidents) and **engineers** (build workbooks and analytics rules, install content hub solutions). A **network team** must see only specific logs. Management wants a dashboard of incidents and their alerts.

---

## Questions

### Q1 (hot area)
Assign the least-privileged role to each group.

| Group | Options |
| --- | --- |
| SOC analysts: view data, incidents and workbooks; assign and dismiss incidents | Microsoft Sentinel Reader / Microsoft Sentinel Responder / Microsoft Sentinel Contributor / Log Analytics Contributor / Owner |
| SOC engineers: create workbooks and analytics rules; install and update content hub solutions | Microsoft Sentinel Reader / Microsoft Sentinel Responder / Microsoft Sentinel Contributor / Log Analytics Contributor / Owner |

### Q2 (single answer)
At what scope should you assign the Sentinel roles?

- A. The management group
- B. The subscription
- C. The resource group that contains the Sentinel workspace
- D. Each individual analytics rule

### Q3 (single answer)
The network team must query **only Azure Firewall logs** in the Sentinel workspace and nothing else. What should you use?

- A. Microsoft Sentinel Reader on the workspace
- B. Resource-context RBAC (Reader on the firewall resources) or table-level RBAC on the firewall tables
- C. A second Sentinel workspace for the network team
- D. Log Analytics Reader on the workspace

### Q4 (hot area)
| Requirement | Options |
| --- | --- |
| 1. Analysts must **run** existing playbooks on incidents but not create them | Microsoft Sentinel Playbook Operator / Logic App Contributor / Microsoft Sentinel Automation Contributor |
| 2. **Automation rules** must be able to trigger playbooks | Grant the Sentinel service account Microsoft Sentinel Automation Contributor on the playbooks' resource group / Grant analysts Owner / Nothing extra is needed |

### Q5 (single answer)
Management wants an interactive dashboard: pick an incident and see its linked alerts, filtered by time range and severity. What should you build?

- A. A playbook
- B. A Sentinel workbook with parameters and KQL queries
- C. A Jupyter notebook
- D. A scheduled analytics rule

### Q6 (yes/no)
| Statement | Yes | No |
| --- | --- | --- |
| 1. Microsoft Sentinel must be enabled on a Log Analytics workspace. | | |
| 2. Microsoft Sentinel Responder can create analytics rules. | | |
| 3. A user with Microsoft Sentinel Reader can change an incident's status. | | |

---

## Solutions

### Q1 — **Analysts: Responder · Engineers: Contributor**
- **Responder** = Reader + manage incidents (assign, status, dismiss). **Contributor** = create and edit Sentinel content and install content hub solutions.
- Owner and Log Analytics Contributor are broader than needed.
- See [[Microsoft Sentinel]] and [[Security Operations]].

### Q2 — **C. The workspace's resource group**
- That's Microsoft's recommended scope: it covers the workspace **and** related resources (workbooks, playbooks) without spilling into the whole subscription.

### Q3 — **B. Resource-context or table-level RBAC**
- **Resource-context RBAC**: users with access to the Azure Firewall resource see only that resource's logs, even in a shared workspace. **Table-level RBAC**: access limited to specific tables.
- A and D expose the whole workspace. C works but adds cost and splits the SOC view, so it isn't least effort.
- See [[Azure Security Logging]].

### Q4 — **1 Playbook Operator · 2 Automation Contributor for the Sentinel service account**
- Playbook Operator can list and run playbooks. Creating them needs Logic App Contributor.
- Automation rules run playbooks **as Sentinel**, so Sentinel itself needs permission on the playbooks' resource group.
- See [[Playbooks and Automation Rules]].

### Q5 — **B. Workbook**
- Workbooks are interactive dashboards built from parameters and KQL. The lab exports the selected incident's `Alerts` as a parameter so a second query shows the linked alerts.
- Playbooks act, notebooks hunt, analytics rules detect.
- See [[Sentinel Workbooks, Playbooks and Notebooks]].

### Q6 — **Yes / No / No**
1. Sentinel is a solution **on top of** a Log Analytics workspace.
2. Analytics rules need **Contributor**.
3. Reader is view-only. Changing status needs **Responder**.

---

## How to solve the lab

| Task | What you do | Architect's reason |
| --- | --- | --- |
| 1 | Create Log Analytics workspace `law-sentinel` in `rg_eastus_soc` | Region = data residency. Workspace = billing and retention boundary |
| 2 | **Microsoft Sentinel → Create → add to workspace** → open **Content hub** | Content hub = solutions (connectors + rules + workbooks) |
| 3 | RG **Access control (IAM)**: **Sentinel Responder** → *SOC Analysts* · **Sentinel Contributor** → *SOC Engineers* | Least privilege by job, assigned to **groups** |
| 4 | Workbook: parameters `TimeRange`, `AlertSeverity`, `ProductName`. Incident query **exports `Alerts`**. Second query filters `SecurityAlert` by `{Alerts}` | Drill-down dashboard without custom code |

## Lab gotchas

- The scenario mentions the **network team** but the lab never configures it. That's exactly the kind of gap the exam asks about (Q3).
- Sentinel is moving into the **Defender portal**. Role names stay the same, but unified SecOps also uses [[Microsoft Defender XDR]] Unified RBAC for Defender data.

## Related

- [[GitHub Labs]]
- [[Microsoft Sentinel]]
- [[Security Operations]]
- [[Sentinel Workbooks, Playbooks and Notebooks]]
- [[Playbooks and Automation Rules]]
- [[Azure Security Logging]]
- [[Lab 09 - Managing External Attack Surface]]
