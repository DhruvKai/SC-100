---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
aliases:
  - Watchlist
  - Watchlists
  - Sentinel Watchlist
  - _GetWatchlist
---

# Sentinel Watchlists

> [!IMPORTANT]
> - **A watchlist is your own lookup table inside Sentinel.** You upload a CSV, and your detection rules can read it.
> - **Logs say what happened. A watchlist says why it matters**: this server is critical, this user has left, this IP address is ours.
> - **"Reference data", "enrich", "allowlist", "VIP users", "terminated employees" → watchlist.**
> - Small lists you own → watchlist. Known-bad indicators from a feed → **threat intelligence**. Huge data → **custom log table**.
> - **Exam trap:** A watchlist **does nothing alone**. A rule or query must call it.

## Purpose

Give [[Microsoft Sentinel]] rules, hunts and workbooks the business facts that logs don't contain.

---

## The Idea in One Example

A log says:

> `10.4.7.21` failed to sign in to `SRV-0042` 30 times.

Is that serious? The log can't tell you. A watchlist can:

| Hostname | Owner | Criticality |
| --- | --- | --- |
| SRV-0042 | Payroll team | High |
| SRV-0107 | Test lab | Low |

Join the two, and the alert now reads: *"30 failed sign-ins on a **high-criticality payroll server**, owner: Payroll team."* Same log, far more useful alert. That joining is what **enrich** means.

> [!TIP]
> **Memory hook: the guest list at the door.** The camera (log) sees a face. The guest list (watchlist) tells the guard whether that face is a VIP, a banned person or a former employee.

---

## The Four Things It's For

| Use | Example list | What the rule does with it |
| --- | --- | --- |
| **Enrich** | High-value servers, asset owners | Adds owner and importance to the alert |
| **Allowlist** (fewer false alarms) | Office IP ranges, approved scanners | **Ignores** events that match |
| **Blocklist / focus** | VIP users, break-glass accounts | **Only looks at** events that match, or raises severity |
| **Business data** | Terminated employees, service accounts | Alerts when someone who left signs in |

---

## How It Works

```mermaid
flowchart LR
    CSV["CSV file<br/>(or Azure Storage)"] --> WL["Watchlist<br/>alias + SearchKey"]
    WL --> T["Watchlist table<br/>in the workspace"]
    T -->|"_GetWatchlist('alias')"| Q["Analytics rule, hunt,<br/>workbook, notebook"]
    L["Logs (SigninLogs,<br/>SecurityEvent…)"] --> Q
    Q --> A["Alert with context,<br/>or no false alarm"]
```

| Word | Plain meaning |
| --- | --- |
| **Alias** | The short name you type in queries, such as `ipallowlist` |
| **SearchKey** | The column you'll match on, such as IP address or user name. Joining on it is the fastest way |
| **`_GetWatchlist('alias')`** | Function that returns the list |
| **`_GetWatchlistAlias`** | Function that shows which lists exist |
| **`Watchlist` table** | Where the items are stored in the workspace |

### Create one

1. In the Defender portal: **Microsoft Sentinel → Configuration → Watchlist → New**.
2. Give it a name and an **alias**.
3. Upload a **CSV with a header row**, or start from a template.
4. Choose the **SearchKey** column.
5. Use `_GetWatchlist('alias')` in a rule.

### The three query patterns

**1. Ignore what's known to be good (allowlist):**

```kusto
let trusted = _GetWatchlist('ipallowlist') | project SearchKey;
SigninLogs
| where ResultType != 0
| where IPAddress !in (trusted)
```

**2. Only look at what matters (VIPs):**

```kusto
let vips = _GetWatchlist('vipusers') | project SearchKey;
SigninLogs
| where UserPrincipalName in~ (vips)
```

**3. Add context to every result (enrich):**

```kusto
SecurityEvent
| where EventID == 4625
| lookup kind=leftouter _GetWatchlist('serverowners')
    on $left.Computer == $right.SearchKey
```

**Reading them:** `!in` = not on the list. `in` = on the list. `lookup` = add the list's columns next to each event.

---

## Built-in Templates (preview)

| Template | Use it to spot |
| --- | --- |
| **High Value Assets** | Attacks on critical servers and devices |
| **VIP Users** | Attacks on executives and other key people |
| **Terminated Employees** | Accounts still active after someone left |
| **Service Accounts** | Service accounts behaving like people |
| **Network Addresses** | Which subnet an address belongs to |
| **Identity Correlation** | Several accounts that belong to one person |

Download the template, fill in the CSV and upload it.

---

## Limits and Behaviour

| Topic | Fact |
| --- | --- |
| Local CSV upload | Up to **3.8 MB** |
| Larger file | Up to **500 MB**, through **Azure Storage** (preview) |
| Items per workspace | **10 million** active items, across all lists |
| Changes per workspace | **100,000** a month (create, update, delete) |
| Row size | Up to 10 KB |
| Refresh | Every **12 days**, so the list doesn't expire |
| Table retention | **28 days**. The list itself **stays until you delete it** |
| Bulk update | **Adds and de-duplicates.** It doesn't delete rows that are missing from the new file |
| Changing a list | **Edit it.** Don't delete and recreate it, or old and new rows may show together for a few minutes |
| Role | Create or edit: **Microsoft Sentinel Contributor**, the role that creates and edits Sentinel resources |

> [!TIP]
> **28 days doesn't mean the list disappears.** Sentinel rewrites the rows every 12 days, so there's always a fresh copy.

---

## Watchlists and Several Workspaces

- A watchlist belongs to **one workspace**.
- `_GetWatchlist('alias')` takes a parameter, and cross-workspace queries **don't support functions with parameters**. So keep a copy in **the workspace where the rule runs**.
- **[[Network Watcher and Lighthouse|Azure Lighthouse]] can't manage watchlists** across workspaces.
- **Workspace manager doesn't list watchlists** among the content it can publish.
- Need the same list in many workspaces? Create it in each one, ideally by script through the API.

The other multi-workspace tools are in [[Sentinel Workspaces]].

---

## Why Architects Choose It

- One list feeds many rules. Change the list once instead of editing 20 queries.
- Business teams can supply the data (HR for leavers, IT for critical servers) without writing KQL.
- Fewer false alarms, so analysts spend time on real incidents.

## When to Use

- The rule needs **facts that aren't in any log**: owner, importance, employment status.
- The list is small, changes now and then, and belongs to **you**.
- Several rules, hunts or workbooks share the same exceptions.

## When NOT to Use

- **Known-bad IP addresses, domains or hashes from a feed** → [[Threat Intelligence Management in Sentinel|threat intelligence]]. It handles expiry, confidence and matching.
- **Large or fast-changing data** → a custom log table ([[REST APIs and Security Data Flows|Logs Ingestion API]]).
- **A temporary exception** during one incident → an [[Playbooks and Automation Rules|automation rule]] that closes matching incidents and expires.
- **Blocking a sign-in** → [[Conditional Access]] named locations. A watchlist never blocks anything.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Watchlist vs. threat intelligence** | **Your** facts (servers, staff, trusted IPs) vs. **the attacker's** known addresses and files |
| **Watchlist vs. custom log table** | Small reference list vs. large volume of events |
| **Watchlist vs. automation rule exception** | Lasting, shared, and **no alert is created** vs. temporary, and the incident is **created, then closed** with a reason |
| **Watchlist vs. UEBA** | A list **you** write vs. normal behaviour that **Sentinel learns** |
| **Watchlist vs. Defender XDR critical assets** | Used by Sentinel queries vs. used across the Defender portal ([[Microsoft Security Exposure Management]]) |
| **Watchlist vs. bookmark** | Data you **bring in** vs. a query result you **keep as evidence** |
| **Watchlist vs. named location** | Helps **detect** vs. helps **allow or block** a sign-in |

## If the Question Says…

| It says | Think |
| --- | --- |
| "Enrich alerts with asset criticality" | **Watchlist** (High Value Assets) |
| "Reference data", "correlate logs with a CSV" | **Watchlist** |
| "Alert when a former employee's account is used" | **Watchlist** (Terminated Employees) |
| "Reduce false positives from corporate IP addresses" | **Watchlist** as an allowlist |
| "One central list of exceptions for many rules" | **Watchlist** |
| "Import indicators from a TAXII feed" | **Threat intelligence**, not a watchlist |
| "Distribute rules to 30 workspaces" | **Workspace manager**, not a watchlist |

## Exam Tips

- **Enrich + reference data = watchlist.** Those two words are the giveaway.
- A watchlist does nothing until a query calls it.
- Over 3.8 MB → upload through Azure Storage. Over 10 million items → custom logs.

## AZ-500 Overlap

- Connecting data and writing basic Sentinel rules. Watchlists are barely touched.

## What's New in SC-100

- Choosing between a watchlist, threat intelligence, a custom table and an automation rule for a stated requirement.
- Planning where lists live when there are several workspaces.

## Keywords

- Watchlist, reference data, enrich, correlate, CSV
- `_GetWatchlist`, SearchKey, alias
- Allowlist, blocklist, false positives, alert fatigue
- High-value assets, VIP users, terminated employees, service accounts

## Related Services

- [[Microsoft Sentinel]]
- [[Sentinel Workspaces]]
- [[Sentinel Analytics Rule Types]]
- [[Sentinel Workbooks, Playbooks and Notebooks]]
- [[Threat Intelligence Management in Sentinel]]
- [[Playbooks and Automation Rules]]
- [[Security Operations]]
- [[Insider Risk Management]] — watches leavers' use of data. A watchlist only flags their sign-ins

## References

- [Use watchlists to correlate and enrich event data](https://learn.microsoft.com/en-us/azure/sentinel/watchlists) — Microsoft Learn (checked 2026-12-28)
- [Create watchlists](https://learn.microsoft.com/en-us/azure/sentinel/watchlists-create) — Microsoft Learn (checked 2026-12-28)
- [Build queries or rules with watchlists](https://learn.microsoft.com/en-us/azure/sentinel/watchlists-queries) — Microsoft Learn (checked 2026-12-28)
- [Manage watchlists](https://learn.microsoft.com/en-us/azure/sentinel/watchlists-manage) — Microsoft Learn (checked 2026-12-28)
- [Watchlist template schemas](https://learn.microsoft.com/en-us/azure/sentinel/watchlist-schemas) — Microsoft Learn (checked 2026-12-28)
- [Sentinel service limits](https://learn.microsoft.com/en-us/azure/sentinel/sentinel-service-limits) — Microsoft Learn (checked 2026-12-28)
- [Handle false positives](https://learn.microsoft.com/en-us/azure/sentinel/false-positives) — Microsoft Learn (checked 2026-12-28)
- [Cross-workspace queries](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cross-workspace-query) — Microsoft Learn (function limits, checked 2026-12-28)
- [Sentinel roles](https://learn.microsoft.com/en-us/azure/sentinel/roles) — Microsoft Learn (checked 2026-12-28)
