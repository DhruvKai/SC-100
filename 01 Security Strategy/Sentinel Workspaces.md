---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
aliases:
  - Sentinel Workspace
  - Log Analytics Workspace
  - Workspace Design
  - Cross-Workspace Queries
  - Workspace manager
---

# Sentinel Workspaces

> [!IMPORTANT]
> - **Workspace = the log database. Sentinel = the security brain you switch on over it.** No workspace, no Sentinel.
> - **Start with one workspace.** Add another only for residency, a separate tenant, or separate ownership or billing.
> - **Region = where. Tenant = whose. Count = as few as possible.**
> - You can query across workspaces: **100** in a log query, **20** in a scheduled analytics rule.
> - **Lighthouse gets you in. Workspace manager copies the rules. Cross-workspace KQL reads the logs. A watchlist adds context.**
> - **Exam trap:** **100** workspaces in a log query, but only **20** in a scheduled analytics rule.

## Purpose

What a Log Analytics workspace does for [[Microsoft Sentinel]], and how to decide how many you need and where they go.

---

## How It Works, Start to Finish

An attacker signs in to Contoso with a stolen password.

1. A **connector** sends the [[Entra ID]] sign-in log to the workspace.
2. The log lands in a **table** called `SigninLogs`.
3. An **analytics rule** searches that table and sees the strange sign-in ([[Sentinel Analytics Rule Types]]).
4. The rule raises an alert, which becomes an **incident**.
5. An **automation rule** assigns it, and a **playbook** acts on it ([[Playbooks and Automation Rules]]).

Steps 1 and 2 are the workspace's job. Steps 3 to 5 are Sentinel's.

## What a Workspace Decides

| It decides | In plain words |
| --- | --- |
| **Location** | Logs are stored in the workspace's region |
| **Access** | Who can read the logs (Azure RBAC) |
| **Retention** | How long logs are kept: up to 2 years searchable, up to 12 years in total |
| **Bill** | Pay per GB going in, per workspace. See [[Services and Cost]] |

---

## Limits and Rules

| Question | Answer |
| --- | --- |
| How many workspaces can I have? | **No fixed limit** on current pricing tiers (old Free tier: 10) |
| How many in one log query? | **100** |
| How many in one scheduled analytics rule? | **20**, but Microsoft recommends **5 or fewer** |
| How many regions per workspace? | **One** |
| Is Sentinel in every region? | **No.** Check the supported regions list |
| Can logs come from another region? | Yes. You may pay for cross-region transfer |
| Can I move it to another region? | **No.** Create a new workspace there |
| Can I move it to another resource group or subscription? | **Not supported** once Sentinel is on it |

> [!TIP]
> **Stored isn't the same as processed.** Data is **stored** in the workspace's region. Sentinel **processes** Europe's workspaces in Europe and Israel's in Israel. All others are processed in the **US**.

---

## Four Requirements, Four Tools

Once there's more than one workspace, exam questions list requirements like these and ask for the matching tool.

| Requirement | Tool | In plain words |
| --- | --- | --- |
| **Correlate** logs kept in different regions | **Cross-workspace KQL** | Read all the logs together, but leave them where they are |
| **Delegate management** of workspaces in another tenant | **Azure Lighthouse** | The owner lends you the keys |
| **Distribute detection content** to many workspaces | **Workspace manager** | Write a rule once, copy it everywhere |
| **Enrich detections** with reference data | **Watchlist** | Give the rules a lookup list |

> [!TIP]
> Find the **verb**. **Correlate** = query. **Delegate** = Lighthouse. **Distribute** = workspace manager. **Enrich** = watchlist.

**All four in one example.** A security provider looks after ten hospitals, each with its own tenant and workspace.

1. **Lighthouse:** the hospitals give the provider's analysts access, with no guest accounts.
2. **Workspace manager:** the provider writes 50 rules once and publishes them to all ten workspaces.
3. **Cross-workspace KQL:** an analyst checks whether one attacker's IP address appears in any of the ten.
4. **Watchlist:** each workspace has a list of its critical medical servers, so alerts on those stand out.

### 1. Correlate regional logs: cross-workspace KQL

- **Problem:** EU logs must stay in an EU workspace and US logs in a US one. An attacker hits both, and each workspace sees only half.
- **Answer:** one query that names both workspaces and joins them with `union`. Nothing is copied or moved. The query is in [Querying Across Workspaces](#querying-across-workspaces).
- **Works in:** log queries, hunting, workbooks and analytics rules.
- **Watch out:** it gets slower with more workspaces, and the incident appears only where the rule lives.
- **Not this:** copying all logs into one workspace. That would break the residency rule.

### 2. Delegate management: Azure Lighthouse

- **Problem:** you must run Sentinel in **another organization's tenant**, such as a customer or subsidiary, without accounts there.
- **Answer:** they delegate a subscription or resource group to **groups in your tenant**, with a Sentinel role such as Responder. You sign in with your own account.
- **They keep control:** they see your actions in their activity log and can remove access at any time.
- **Watch out:**
  - Lighthouse alone can't deploy data connectors. You also need **GDAP** (delegated admin rights for Microsoft partners).
  - It can't manage **watchlists** across workspaces.
  - Analytics rules are saved **in the customer's tenant**. Workbooks and hunting queries can stay in yours.
- **Not this:** Lighthouse inside **one** tenant. There, normal Azure RBAC is enough.
- **Defender portal:** Microsoft also lists **Entra B2B** and GDAP (preview for Sentinel) for access across tenants. More on Lighthouse: [[Network Watcher and Lighthouse]].

### 3. Distribute detection content: workspace manager

- **Problem:** 30 workspaces need the same rules. Doing that by hand means 30 slightly different versions.
- **Answer:** pick one **central** (parent) workspace, add the others as **members**, put them in a **group**, and **publish** content to the group.

| It publishes | It doesn't publish |
| --- | --- |
| Analytics rules | **Playbooks**, or their links to rules |
| Automation rules (without playbooks) | **Watchlists** (not in the supported list) |
| Parsers, saved searches, functions | Deletions: you can't remove content from members centrally |
| Hunting queries and workbooks | Log data |

- **Needs:** Microsoft Sentinel Contributor on the central workspace **and** every member. Members in **another tenant** also need Lighthouse.
- **Limit:** 2,000 publish operations per group. That's members × items, so 40 workspaces × 50 rules is the maximum.
- **Layouts:** Direct-link, Co-Management and N-Tier. See [[Security Operations]].

> [!TIP]
> **Workspace manager moves rules. It doesn't move logs, and it doesn't give access.**

**It's a preview feature of the Azure portal only.** The Defender portal doesn't have it, and Azure portal support for Sentinel ends **31 March 2027**. Pick it when it's among the options, but know what comes next:

| Need | Use |
| --- | --- |
| Push rules to many **tenants** from the Defender portal | **Multitenant management**, distribution profiles. Also needs Microsoft 365 E5 or Office 365 E5 |
| Keep rules as code, with reviews and versions | **Repositories**: GitHub or Azure DevOps. Also deploys **playbooks** |

### 4. Enrich detections: watchlist

- **Problem:** the log says `SRV-0042`. Nobody can tell that it's the payroll server.
- **Answer:** upload a CSV of critical servers, trusted IP addresses, VIPs or leavers. Rules look values up in it.
- **Watch out:** it lives in **one workspace**, so keep a copy in every workspace that has a rule using it.
- Full explanation, queries and limits: [[Sentinel Watchlists]].

---

## Querying Across Workspaces

Name the other workspace, and use `union` to join the results:

```kusto
union SigninLogs, workspace("<other-workspace-resource-ID>").SigninLogs
| where ResultType != 0
```

- **Sentinel must be enabled on every workspace** in a cross-workspace analytics rule.
- The alert and incident appear **only in the workspace where the rule lives**.
- Near-real-time (NRT) rules can query several workspaces too.
- **Another tenant's workspace?** Get access through **Azure Lighthouse** ([[Network Watcher and Lighthouse]]).

---

## Primary and Secondary Workspaces

In the Defender portal, each tenant has **one primary** workspace and any number of secondary ones.

| | Primary | Secondary |
| --- | --- | --- |
| How many per tenant | **One** | Unlimited |
| Alerts correlated with [[Microsoft Defender XDR]] | ✅ | ❌ |
| Defender XDR incidents synced to it | ✅ | ❌ |
| Incidents shown in the shared queue | ✅ | ✅ |

- Incidents are **never correlated between workspaces**. An attack split over two workspaces shows up as separate incidents.

---

## One Workspace or Several?

| Situation | Answer |
| --- | --- |
| No special requirement | **One** |
| EU logs must stay in the EU, US logs in the US | **One per required region** |
| A subsidiary keeps its own Entra tenant | **One in that tenant.** The Entra ID, Microsoft 365 and Defender XDR connectors only collect from their own tenant |
| Business units must own their data or get separate bills | **Separate workspaces** |
| "We have a lot of data" | **One.** Use a commitment tier or the data lake tier |
| "Team A may only see its own servers' logs" | **One**, with resource-context RBAC |
| "Auditors may only see one type of log" | **One**, with table-level RBAC |

- Managing many workspaces from one SOC (Direct-link, Co-Management, N-Tier): see [[Security Operations]].

## Why Architects Choose It

- **One workspace** gives one place to search, full correlation, simpler access and the best volume discount.
- **Several workspaces** meet legal, tenant or ownership boundaries, at the price of weaker correlation and more work.

## When to Use

- Any Sentinel design: pick the region, tenant and count first, because a workspace is hard to move later.
- Add a workspace when the scenario **names** a residency, tenant, ownership or billing reason.

## When NOT to Use

- Don't add a workspace only to limit who sees which logs. Use RBAC.
- Don't add one per country when the rule only says "EU".
- Don't add one for scale or volume alone.

---

## If the Question Says...

| It says | Think |
| --- | --- |
| "Minimize the number of workspaces" | One per **required** region or tenant, no more |
| "Logs must remain in the EU" | A workspace in an EU region |
| "Query logs in several workspaces", "correlate regional logs" | `workspace()` + `union` |
| "Manage customers' Sentinel from our tenant", "delegate management" | **Azure Lighthouse** |
| "Deploy the same rules to all workspaces", "distribute content" | **Workspace manager** |
| "Enrich detections with reference data" | **[[Sentinel Watchlists\|Watchlist]]** |
| "Users see logs only for resources they manage" | **Resource-context RBAC** |
| "Access to one table only" | **Table-level RBAC** |
| "Correlate Sentinel alerts with Defender XDR" | Make it the **primary** workspace |

## Exam Tips

- Check every workspace option in this order: **region, tenant, count**.
- **100** = log query. **20** = scheduled analytics rule. Don't mix them up.
- A cross-workspace rule doesn't copy data. Each log stays in its own region.
- For non-Azure logs (Syslog, CEF), resource-context RBAC needs a **resource ID set by hand**. [[Azure Arc]] servers have one already.

## AZ-500 Overlap

- Creating a workspace, enabling Sentinel, connecting data and writing basic rules.

## What's New in SC-100

- Deciding how many workspaces, in which region and tenant, and defending that choice.
- Choosing the primary workspace, and knowing what secondary ones lose.
- Choosing RBAC over a new workspace.

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| Log Analytics workspace vs. Sentinel | Stores and queries logs vs. detects and responds on top of them |
| Sentinel workspace vs. Synapse workspace | Log database vs. an analytics environment ([[Azure Synapse Analytics]]). Same word, unrelated |
| Resource-context vs. table-level RBAC | Logs of **resources you manage** vs. **one type of log** for everyone's resources |
| Azure Lighthouse vs. second workspace | **Access** to another tenant's workspace vs. **where** logs are kept |
| Azure Lighthouse vs. workspace manager | Gives **people** access to another tenant vs. copies **content** to other workspaces |
| Cross-workspace query vs. workspace manager | Reads **logs** from many workspaces vs. puts **rules** into many workspaces |
| Primary vs. secondary workspace | Full Defender XDR correlation vs. visible in the queue only |

## Keywords

- Log Analytics workspace, workspace topology, data residency, data sovereignty
- Cross-workspace query, `workspace()`, `union`
- Primary workspace, secondary workspace
- Workspace manager, central workspace, member workspace, distribution profile, repositories
- Azure Lighthouse, GDAP, delegated access
- Watchlist, reference data
- Resource-context RBAC, table-level RBAC
- Commitment tier, minimize the number of workspaces

## Related Services

- [[Microsoft Sentinel]]
- [[Security Operations]]
- [[Sentinel Watchlists]]
- [[Azure Security Logging]]
- [[Sentinel Analytics Rule Types]]
- [[Network Watcher and Lighthouse]]
- [[Microsoft Defender XDR]]
- [[Services and Cost]]
- [[Lab 05 - Security Operations Center]] — practice: RBAC on a shared workspace
- [[Case Study 5 - Lindqvist Retail Group]] — practice: EU and US workspaces in two tenants

## References

- [Extend Microsoft Sentinel across workspaces and tenants](https://learn.microsoft.com/en-us/azure/sentinel/extend-sentinel-across-workspaces-tenants) — Microsoft Learn (checked 2026-12-27)
- [Multiple workspaces in the Defender portal](https://learn.microsoft.com/en-us/azure/sentinel/workspaces-defender-portal) — Microsoft Learn (checked 2026-12-27)
- [Geographical availability and data residency](https://learn.microsoft.com/en-us/azure/sentinel/geographical-availability-data-residency) — Microsoft Learn (checked 2026-12-27)
- [Azure Monitor service limits](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/service-limits) — Microsoft Learn (checked 2026-12-27)
- [Near-real-time rules](https://learn.microsoft.com/en-us/azure/sentinel/near-real-time-rules) — Microsoft Learn (checked 2026-12-27)
- [Design a Log Analytics workspace architecture](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/workspace-design) — Microsoft Learn
- [Manage access to Sentinel data by resource](https://learn.microsoft.com/en-us/azure/sentinel/resource-context-rbac) — Microsoft Learn
- [Onboard to Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/quickstart-onboard) — Microsoft Learn
- [Workspace manager](https://learn.microsoft.com/en-us/azure/sentinel/workspace-manager) — Microsoft Learn (checked 2026-12-28)
- [Transition Sentinel to the Defender portal](https://learn.microsoft.com/en-us/azure/sentinel/move-to-defender) — Microsoft Learn (checked 2026-12-28)
- [Distribution profiles in multitenant management](https://learn.microsoft.com/en-us/defender-xdr/mto-distribution-profiles) — Microsoft Learn (checked 2026-12-28)
- [Deploy custom content from repositories](https://learn.microsoft.com/en-us/azure/sentinel/ci-cd) — Microsoft Learn (checked 2026-12-28)
- [Manage multiple tenants as a service provider](https://learn.microsoft.com/en-us/azure/sentinel/multiple-tenants-service-providers) — Microsoft Learn (checked 2026-12-28)
- [Manage Sentinel workspaces with Azure Lighthouse](https://learn.microsoft.com/en-us/azure/lighthouse/how-to/manage-sentinel-workspaces) — Microsoft Learn (checked 2026-12-28)
