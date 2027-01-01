---
tags:
  - sc100
  - lab
type: lab
status: needs-verification
domain:
  - infrastructure
source: https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/09-LAB_SC_100_Lab1_Ex2_DfEASM.md
---

# Lab 09 — Managing External Attack Surface (Defender EASM)

> [!IMPORTANT]
> - **Find internet-facing assets you don't know you own** (any cloud or host, no agents, no connectors) → **Defender EASM**.
> - **Asset states:** **Approved Inventory** (yours, monitored and scanned daily) · **Dependency** (third-party infrastructure your assets rely on) · **Monitor only** · **Candidate** · **Requires investigation**.
> - **Send EASM data to Sentinel** → EASM **data connection** to a **Log Analytics** workspace (or Azure Data Explorer).
> - **Exam trap:** Unknown internet assets → **EASM**. Defender for Cloud sees only what's **connected**.

**Lab:** 45 min · Azure portal · [source](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/09-LAB_SC_100_Lab1_Ex2_DfEASM.md)

## Scenario

Contoso wants to know its **external** attack surface, including assets hosted by other cloud providers, and wants the findings in Sentinel for monitoring. Dashboards should show only assets Contoso is responsible for.

---

## Questions

### Q1 (single answer)
Contoso suspects that departments created internet-facing websites and IPs on **AWS and third-party hosts** that IT never registered. No connectors or agents exist there. What finds them?

- A. Defender CSPM with the AWS connector
- B. Microsoft Defender External Attack Surface Management (EASM)
- C. Defender for Cloud Apps Cloud Discovery
- D. Azure Resource Graph

### Q2 (hot area)
Set the EASM state for each asset.

| Asset | Options |
| --- | --- |
| 1. `shop.contoso.com`, confirmed as owned and run by Contoso | Approved Inventory / Dependency / Monitor only / Candidate |
| 2. An AWS-hosted IP run by a vendor that serves Contoso's website | Approved Inventory / Dependency / Monitor only / Candidate |
| 3. A newly discovered domain that *might* be Contoso's, not yet confirmed | Approved Inventory / Dependency / Monitor only / Candidate |

### Q3 (single answer)
Which assets appear in EASM **dashboard charts** and are **scanned daily**?

- A. All discovered assets
- B. Only Approved Inventory
- C. Approved Inventory and Dependency
- D. Only assets with a label

### Q4 (single answer)
The SOC wants EASM asset and insight data in **Microsoft Sentinel** to enrich incidents. What should you configure?

- A. A Sentinel data connector for Defender for Cloud
- B. An EASM data connection to the Sentinel Log Analytics workspace
- C. Diagnostic settings on the EASM resource to a storage account
- D. A STIX/TAXII feed

### Q5 (yes/no)
| Statement | Yes | No |
| --- | --- | --- |
| 1. EASM needs an agent or a cloud connector to discover assets. | | |
| 2. EASM can find assets the organization doesn't know it owns. | | |
| 3. Before EASM can export to Log Analytics, the EASM API app needs role assignments on the workspace's resource group. | | |

---

## Solutions

### Q1 — **B. Defender EASM**
- EASM works **outside-in** from seeds (organization name, domains, IP blocks) and internet-wide crawl data. It doesn't care where the asset is hosted.
- A sees only **connected** accounts. C finds SaaS **usage** by users, not your exposed hosts. D lists Azure resources only.
- See [[External Attack Surface Management (EASM)]].

### Q2 — **1 Approved Inventory · 2 Dependency · 3 Candidate**
- **Dependency** = owned by a third party but part of your attack surface because it supports your assets. That's what the lab sets for the Amazon-hosted IP.
- **Candidate** = related to your seeds but not confirmed.

### Q3 — **B. Only Approved Inventory**
- That's why newly discovered assets must be reviewed and moved to the right state. Otherwise dashboards are noisy or miss real assets.

### Q4 — **B. EASM data connection to Log Analytics**
- EASM's **Data connections** export assets and insights to **Log Analytics** (or **Azure Data Explorer**), where Sentinel can use them in analytics and hunting.
- See [[Microsoft Sentinel]].

### Q5 — **No / Yes / Yes**
1. No agents or connectors are needed. That's what separates it from CSPM.
2. That's its core value.
3. The lab assigns **Reader, Log Analytics Contributor, Monitoring Contributor, Monitoring Metrics Publisher** to the EASM API app and registers **microsoft.insights**.

---

## How to solve the lab

| Task | What you do | Architect's reason |
| --- | --- | --- |
| 1 | Create **Microsoft Defender EASM** resource `EASM` in `rg_eastus_soc` | One workspace per organization being mapped |
| 2 | Search organization **Contoso Ltd.** → **Start attack surface discovery** | Seeds drive discovery |
| 3 | IAM on the workspace's RG: EASM API app gets **Reader, Monitoring Contributor, Log Analytics Contributor, Monitoring Metrics Publisher**. Register `microsoft.insights`. **Data connections → Log Analytics**: workspace ID, content **All**, frequency **Daily** | Puts outside-in data into the SOC |
| 4 | **Dashboards → Attack surface summary / Security posture** → open-port web server → **label** it "Open ports" | Labels drive triage queues |
| 5 | **Inventory** search by label → asset hosted on Amazon → **State: Dependency**. Bulk set all *Web Component contains Amazon* → Dependency | Dashboards show only what Contoso is responsible for |

## Lab gotchas

- Old CVEs on an asset can come from **earlier discovery runs**. Check **Recent / Last seen** before raising an incident.
- EASM is **outside-in**. [[Microsoft Defender for Cloud|Defender CSPM]] and [[Microsoft Security Exposure Management|Exposure Management]] are **inside-out** (they see connected resources). Exam scenarios that say "unknown" or "not onboarded" point to EASM.

## Related

- [[GitHub Labs]]
- [[External Attack Surface Management (EASM)]]
- [[Microsoft Security Exposure Management]]
- [[Microsoft Sentinel]]
- [[Security Posture Assessments]]
- [[Lab 05 - Security Operations Center]]

## Verification Flag

- **Asset state definitions** (Monitor only vs. Requires investigation): re-check the wording on Learn's "asset states" page.
