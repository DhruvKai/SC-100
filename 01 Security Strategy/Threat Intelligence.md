---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
aliases:
  - CTI
  - MDTI
---
# Threat Intelligence

> [!IMPORTANT]
> - **Knowing who attacks, how, and what traces they leave.**
> - **TAXII connector pulls a feed in. Upload API lets a platform push to you. Defender Threat Intelligence = Microsoft's own feed.**
> - **STIX = the language. TAXII = the delivery van.**

## Purpose

Architecting how an organization sources, structures, and operationalizes cyber threat intelligence (CTI) — tactical (indicators) and strategic (actors, TTPs) — so it feeds detection, hunting, and response instead of sitting unused in a feed.

---

## Why Architects Choose It

- CTI turns "unusual activity" into "known-bad, attributed activity" — the difference between a low-confidence anomaly and a high-fidelity, actionable alert.
- STIX gives a shared taxonomy (indicator, threat actor, attack pattern, identity, relationship) across tools and vendors, so intelligence gathered once is reusable across analytics rules, hunting, and reporting instead of siloed per source.
- As of August 2026, Microsoft Defender Threat Intelligence (MDTI) converged directly into [[Microsoft Defender XDR]] and [[Microsoft Sentinel]] — architects no longer license a separate MDTI product; TI capability now ships bundled with the platforms already being designed in [[Security Operations]].
- Traffic Light Protocol (TLP) sensitivity levels make TI sharing a governance decision, not an afterthought — critical when consuming community or commercial feeds that carry redistribution restrictions.

---

## When to Use

- Enriching Sentinel analytics rules and hunting queries with indicators from Microsoft, community, or commercial sources — TAXII connector (industry feeds) or Defender Threat Intelligence connector (Microsoft's own).
- Integrating a third-party threat intelligence platform (TIP) or custom feed — the Threat Intelligence **upload API** (STIX-based REST API).
- Wanting Microsoft's own curated, high-fidelity indicators automatically matched against your logs with minimal setup — the **matching analytics** rule. It's **free**: no premium license needed.
- Tracking an active campaign or actor's relevance to your specific environment (exposure, related incidents) — **Threat Analytics** in Defender XDR, not raw TI objects.

---

## When NOT to Use

- Standing up the legacy Threat Intelligence Platform (TIP) data connector for a new integration — deprecated, with **June 2026** as Microsoft's stop date; use the upload API instead (the TIP connector still appears in exam questions, so know its setup values below).
- Treating every ingested indicator as equally trustworthy — apply ingestion rules (confidence/age filtering) or low-value indicators flood analysts with noise.
- Expecting a standalone MDTI portal or license — it retired August 1, 2026; TI is now bundled into Defender XDR/Sentinel licensing, not a separate purchase. Exception: the premium **connector** page still says to buy the *MDTI API Access* SKU.

---

## Architecture

```mermaid
flowchart TD
    DTI["Defender Threat Intelligence connector<br/>(standard: public/OSINT, premium: MS IOCs)"] --> Store
    TAXII["Threat Intelligence – TAXII connector<br/>(industry STIX/TAXII 2.x feeds)"] --> Store
    Upload["Upload API<br/>(custom TIP / STIX REST)"] --> Store

    subgraph Store["Sentinel TI store (STIX objects)"]
        direction LR
        Ind["Indicator"]
        Actor["Threat actor"]
        Pattern["Attack pattern<br/>(→ MITRE ATT&CK)"]
    end

    Store --> Analytics["Analytics rules /<br/>matching analytics"] --> Incidents["Incidents"]
    Store --> Hunt["Hunting queries + workbooks"]

    TA["Threat Analytics<br/>(Defender XDR analyst reports)"] -.->|complements, not TI objects| Incidents
```

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Want Microsoft's own curated intelligence?"] -->|Yes| A1["Defender Threat Intelligence connector<br/>(matching analytics rule is free)"]
    Q1 -->|No| Q2["Source already speaks STIX/TAXII 2.x?"]
    Q2 -->|Yes| A2["Threat Intelligence – TAXII connector"]
    Q2 -->|No| Q3["Integrating a custom app or TIP?"]
    Q3 -->|Yes| A3["Upload API<br/>(not the legacy TIP connector)"]
    Q3 -->|No| Q4["Need campaign/actor context<br/>for your org, not raw indicators?"]
    Q4 -->|Yes| A4["Threat Analytics (Defender XDR)"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| Threat Intelligence (TI objects) vs. Threat Analytics | TI objects are raw/structured STIX data (indicators, actors, TTPs) that power analytics rules and hunting; Threat Analytics is curated Microsoft analyst reporting on active campaigns/actors, with your org's specific exposure and related incidents attached. Complementary, not interchangeable. |
| Defender TI connector: standard vs. premium | Standard (free): public indicators + open-source intelligence. Premium: adds Microsoft's own indicators and Microsoft-enriched OSINT. The **matching analytics rule is free** and separate from both: it gives a sample of the premium intelligence, and stores only indicators that matched your logs. |
| TAXII connector vs. upload API | TAXII: built-in client polling a TAXII 2.x server on a schedule for STIX bundles — for feeds that already speak the standard. Upload API: STIX-based REST API for custom apps/TIPs that don't run a TAXII server — no data connector required. |
| Upload API vs. legacy TIP data connector | The TIP connector only supports indicators via the older Graph Security `tiIndicators` API and is being deprecated; the upload API is the current path, STIX-based, and supports the full range of STIX objects, not just indicators. |

---

## Connector Configuration Requirements

What each ingestion path needs to be complete — the "Does this solution meet the goal?" series tests missing values.

Deep dives: [[STIX and TAXII Connectors]] (import + TAXII 2.1 export) · [[Threat Intelligence Platform (TIP) Connector]] (legacy Graph push + Upload API) · [[Threat Intelligence Management in Sentinel]] (Intel explorer, ingestion rules, relationships, `ThreatIntelIndicators`, export).

| Connector | Direction | Required values | Where configured |
| --- | --- | --- | --- |
| **Threat Intelligence – TAXII** | **Pull** — Sentinel's TAXII client polls a TAXII 2.0/2.1 server | **API root URL** + **Collection ID** (+ friendly name; username/password only if the server needs them; polling frequency) | Sentinel data connector page in the target workspace |
| **Threat Intelligence – TAXII Export** | Push — Sentinel exports to a TAXII **2.1** server | API root URL + Collection ID + Basic auth or API key | Sentinel data connector page |
| **Threat Intelligence Platforms (TIP)** — deprecated | **Push** — TIP sends indicators via **Microsoft Graph Security `tiIndicators` API** | **Application (client) ID** + **Directory (tenant) ID** + **Client secret**; Graph application permission `ThreatIndicators.ReadWrite.OwnedBy` + **admin consent**; TIP target product **"Azure Sentinel"**, action **"alert"** | App registration in [[Entra ID]] → values entered **in the TIP** → enable connector in Sentinel |
| **Upload API** (TIP replacement) | Push — STIX objects over REST | Entra app registration (app ID, tenant ID, secret) + Sentinel role on the workspace | App registration + TIP/custom app |

**Mnemonic:** TAXII = **API root + collection ID**. TIP/Graph = **all three Entra values: app ID + tenant (directory) ID + client secret**.

### Exam Scenario — CTI consortium (solution evaluation series)

**Goal:** consortium members automatically share CTI between their TIPs, using **industry-accepted formats and protocols**, supported by Sentinel.

| Proposed solution | Meets goal? | Why |
| --- | --- | --- |
| Register app in Entra ID, grant API permissions, add TIP source with the **client secret** | ❌ No | Also needs **application ID** and **directory ID** |
| Retrieve the TAXII server's **API root** and **Collection ID**, configure the data connector in the target workspace | ✅ Yes | STIX/TAXII = industry standard; TAXII shares CTI over HTTPS; Sentinel pulls from the TAXII server |
| Define alert action on the TIP, target product Sentinel, provide **application ID + client secret** | ❌ No | **Directory ID** missing — Graph tiIndicators API push needs all three |

Pattern: an incomplete credential set (missing any of app ID / tenant ID / secret) = **No**. "Industry-accepted formats and protocols" = **STIX/TAXII**.

---

## AZ-500 Review

AZ-500 doesn't cover structured threat intelligence at all — no STIX/TAXII, no TI connectors, no TLP. Its closest touchpoint is reading Defender for Cloud/Sentinel alerts, which assumes intelligence already baked into Microsoft's detections rather than architecting how an org sources and curates its own. Treat this as entirely new for SC-100.

---

## What's New for SC-100

- Know STIX as the shared object model (indicator, threat actor, attack pattern, identity, relationship) — attack pattern objects map to MITRE ATT&CK stages, tying TI directly to the coverage-mapping work in [[Security Operations]]. ATT&CK itself — and how it compares to the Cyber Kill Chain — is covered in [[Attack Chain Models]].
- Know the current, post-convergence architecture: MDTI isn't a separate product or license anymore — design around the bundled capability in Defender XDR/Sentinel.
- Choose the ingestion path deliberately (Defender TI connector, TAXII, or upload API) and know the legacy TIP connector is being retired.
- Apply TLP and ingestion rules as the governance layer for TI at scale (mechanics in [[Threat Intelligence Management in Sentinel]]) — an explicit "how do you operationalize this" answer, not just "turn on a connector."
- Distinguish Threat Intelligence from Threat Analytics as two different, complementary capabilities in the same Defender portal.
- Threat Analytics/TI can feed [[Microsoft Defender XDR|Defender XDR's Attack Disruption]] with the high-confidence campaign context that triggers autonomous containment — TI enriches detection, Attack Disruption acts on it.
- [[Microsoft Security Copilot|Security Copilot]] has an embedded TI query experience — see [[AI and Copilot Security Architecture]]; this note covers the underlying TI architecture it queries.

---

## Exam Tips

- "Ingest Microsoft's own curated indicators with minimal setup" → Defender Threat Intelligence connector, not TAXII. "High-fidelity incidents from Microsoft TI, no extra license" → matching analytics rule.
- "Connect an existing threat intelligence platform via REST API" → upload API, not the legacy TIP connector (a deprecation distractor).
- "Understand an active campaign's relevance to our environment" → Threat Analytics, not raw TI indicators.
- "Industry-accepted formats and protocols" for CTI sharing → **STIX/TAXII**; TAXII connector needs **API root + Collection ID**.
- TIP connector / Graph tiIndicators push needs **application ID + directory (tenant) ID + client secret** — an answer missing any one fails.
- Need attacker/APT context **for a single Defender for Cloud alert** → [[Defender for Cloud Threat Intelligence Reports]] (Activity Group report), not Sentinel TI.
- A scenario describing a standalone MDTI license or portal is testing outdated knowledge — current architecture folds MDTI into Defender XDR/Sentinel at no extra cost.

---

## Common Exam Confusion

- **Threat Intelligence vs. Threat Analytics** — raw/structured TI objects powering detection vs. curated analyst reporting on active campaigns; full comparison above.
- **TAXII connector vs. upload API** — standards-based feed polling vs. custom/TIP REST integration.
- **Defender TI connector standard vs. premium** — free public/OSINT vs. Microsoft indicators + enriched OSINT. Matching analytics needs neither.
- **TAXII (pull) vs. TIP connector (push)** — Sentinel polls a TAXII server with API root + collection ID vs. the TIP pushes through Graph using an Entra app (app ID + tenant ID + secret).
- **Sentinel TI vs. Defender for Cloud threat reports** — machine-consumable indicators vs. per-alert PDF context for a human; see [[Defender for Cloud Threat Intelligence Reports]].

---

## Keywords

- Cyber threat intelligence (CTI): tactical (indicators) vs. strategic (TTPs, threat actors)
- STIX objects: indicator, threat actor, attack pattern, identity, relationship
- TAXII 2.x, Threat Intelligence – TAXII connector
- Threat Intelligence upload API, legacy TIP data connector (deprecated)
- Defender Threat Intelligence (MDTI) connector — standard vs. premium
- Matching analytics (high-fidelity auto-generated incidents)
- Traffic Light Protocol (TLP): White / Green / Amber / Red
- Threat Analytics (Defender XDR active campaign reports)
- Ingestion rules, indicator confidence and expiration
- API root URL, Collection ID (TAXII); Application (client) ID, Directory (tenant) ID, client secret (TIP)
- Microsoft Graph Security tiIndicators API, ThreatIndicators.ReadWrite.OwnedBy
- Consortium / ISAC sharing, TIP-to-TIP CTI sharing

---

## Related Services

- [[REST APIs and Security Data Flows]] — Upload API and TAXII next to the other ingestion APIs
- [[Microsoft Sentinel]]
- [[Microsoft Defender]]
- [[Microsoft Defender XDR]]
- [[Security Operations]]
- [[AI and Copilot Security Architecture]]
- [[Microsoft Security Copilot]]
- [[Zero Trust]]
- [[Attack Chain Models]]
- [[Defender for Cloud Threat Intelligence Reports]]
- [[Entra ID]]
- [[STIX and TAXII Connectors]]
- [[Threat Intelligence Platform (TIP) Connector]]
- [[Threat Intelligence Management in Sentinel]]

---

## References

- [Threat intelligence - Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/understand-threat-intelligence) — Microsoft Learn
- [Connect to STIX/TAXII threat intelligence feeds](https://learn.microsoft.com/en-us/azure/sentinel/connect-threat-intelligence-taxii) — Microsoft Learn
- [Connect your threat intelligence platform to Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/connect-threat-intelligence-tip) — Microsoft Learn (TIP connector; deprecation note, app ID/tenant ID/secret)
- [Threat analytics in Microsoft Defender](https://learn.microsoft.com/en-us/defender-xdr/threat-analytics) — Microsoft Learn
- https://aka.ms/threatactors
- (https://aka.ms/mddr)
- [[Exam Objectives]]
- [Threat intelligence in the Defender portal](https://learn.microsoft.com/en-us/defender-xdr/defender-threat-intelligence) — Microsoft Learn
- [Use matching analytics to detect threats](https://learn.microsoft.com/en-us/azure/sentinel/use-matching-analytics-to-detect-threats) — Microsoft Learn
- [MDTI convergence notice MC1192257](https://mc.merill.net/message/MC1192257) — Message Center mirror
