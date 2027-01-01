---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
  - apps-data
aliases:
  - CASB
  - Defender for Cloud Apps
  - Microsoft Defender for Cloud Apps
---

# SaaS Application Discovery and Control

> [!IMPORTANT]
> - **Defender for Cloud Apps is the guard between your users and cloud apps.**
> - **Cloud Discovery** = which apps are people using? **App governance** = which apps did people give access to? **App Control** = what can they do inside the app, right now?
> - **Access policy stops the session starting. Session policy stops one action inside it**, such as a download.
> - **Exam trap:** An **app connector** never blocks in real time. Stop a download as it happens → **session policy**.

## Purpose

Finding unsanctioned SaaS usage (Shadow IT) and applying real-time, in-session control over both sanctioned and unsanctioned apps — via **Microsoft Defender for Cloud Apps (CASB)** — the discovery-and-control layer for application security, distinct from network-perimeter controls. The Microsoft 365-specific counterpart — mail/collaboration threat protection via [[Microsoft Defender for Office 365|Defender for Office 365]] — is covered in [[Securing Microsoft 365]], not repeated here.

---

## Why Architects Choose It

- Employees adopt SaaS apps organically; without discovery, security has no visibility into what's actually in use or how risky it is — **Cloud Discovery** closes that blind spot using existing traffic logs or [[Microsoft Defender for Endpoint|Defender for Endpoint]]'s network signal, with no new network appliance required.
- Not every discovered app deserves equal trust — the **Cloud App Catalog** risk-scores tens of thousands of apps against enterprise-readiness criteria (security, compliance, legal), turning sanction/unsanction into a scored, repeatable decision instead of a gut call.
- **OAuth App Governance** addresses a *different* risk surface than network discovery: third-party apps a user has already *consented to* connect to Microsoft 365 data. A sanctioned tenant and a risky OAuth grant are independent problems, and one control doesn't cover the other.
- **Conditional Access App Control** puts real-time session control (block a download, apply a sensitivity label, require step-up auth) in the actual traffic path of a session — the mechanism that turns a Conditional Access decision into enforced, in-session behavior for a cloud app, not just an allow/block at sign-in.

---

## Cloud Discovery (Shadow IT Discovery)

- **Data sources** — cloud-native traffic signal from Defender for Endpoint-onboarded devices (no extra infrastructure), or uploaded/automated log collection from firewall/proxy logs for network segments without onboarded endpoints.
- Discovered apps are matched against the **Cloud App Catalog** and given a **risk score** based on ~90 factors (compliance certifications, data handling, breach history, etc.).
- Outcome per app: **Sanction** (approved for use), **Unsanction** (blocked — can generate a block script for the firewall/proxy), or left **unreviewed** pending a decision.

## OAuth App Governance

- Evaluates permissions a user has granted a third-party app via Entra ID **app consent** — the risk surface is *delegated/application permission scope*, not network traffic.
- Flags risky patterns automatically: over-broad permission scope, unverified publisher, unusual usage/anomalous behavior after consent — and can require admin review before a grant takes effect.
- Architecture decision: restrict **user consent** for unverified publishers or high-risk permission scopes org-wide, routing those requests to admin consent review instead of leaving default self-service consent open.

## Conditional Access App Control

- A **reverse-proxy** mechanism: Conditional Access routes a sanctioned app's session through Defender for Cloud Apps, enabling real-time session policies without modifying the app itself.
- App Control is the **real-time** part: access and session policies act while the user works. It needs a Conditional Access policy with **Session → Use Conditional Access App Control**.
- It is **not** the same as an **app connector**. See the next section.

## App Connectors (API) vs. App Control (Proxy)

- An **app connector** uses the **SaaS provider's API**. Defender for Cloud Apps reads activity logs and **files at rest**, runs **governance actions** (suspend user, quarantine file), and feeds SaaS posture (SSPM) and OAuth app governance. It works **out of band**, so it can't stop an action as it happens.
- **Conditional Access App Control** puts the session through a **reverse proxy**. It can block a download or a copy **in real time**, but it can't see data already stored in the app.
- Use **both** for a sanctioned app: the connector for visibility and governance, App Control for live session control.
- Defender for Cloud Apps **file policies** (API scans of files at rest) are being retired on **6 Jan 2027**. Microsoft points to [[Purview Data Loss Prevention]] and auto-labeling instead.
- Where every other security API fits: [[REST APIs and Security Data Flows]].

> [!TIP]
> - **App connector = CCTV recording**: you review it later and act on it.
> - **App Control = a guard at the door**: it stops the action as it happens.

## Access and Session Policies

- **Access policies** — block or allow a session from *starting at all*, based on conditions (device compliance, location, sign-in risk) — a pre-session gate.
- **Session policies** — control specific actions *within* an already-started session: block download/upload/copy-paste, apply DLP content inspection, or monitor-only without blocking.

## Threat Detection (Anomaly Detection Policies)

- Built-in **anomaly detection policies** use **UEBA** baselines across connected apps: **impossible travel**, activity from infrequent country, anonymous IP addresses, suspicious inbox rules, mass download, ransomware activity.
- They **detect and alert**. Prevention is session/access policies.

## Exam Scenario (got wrong): pick the Defender for Cloud Apps component

> Defender for Cloud Apps + Entra ID P1, Entra ID as the sole IdP. After account breaches: **control data travel** and **identify app risks** before data loss.

| Requirement | Component | Why |
| --- | --- | --- |
| Prevent **downloading sensitive documents on unmanaged devices** | **Conditional Access App Control** ✅ | Reverse-proxy **session policy**: inspect the file and block the download when the device isn't compliant/managed |
| Create an **app risk report from uploaded firewall logs** | **Cloud Discovery** (I got this wrong) | Cloud Discovery ingests **firewall/proxy logs** (snapshot upload or continuous via log collector) and scores each app against the **Cloud App Catalog** risk factors. "Uploaded logs" + "risk report" = Cloud Discovery, always. |
| Identify **logons indicating impossible travel** | **Anomaly detection policy** ✅ | Built-in UEBA anomaly policy: two sign-ins from locations too far apart for the time between them |
| (distractor) Data encryption policy | ❌ | A **DEP** is a **Microsoft 365 Customer Key** construct (which root keys encrypt M365 data at rest). Not a Defender for Cloud Apps component. See [[Microsoft 365 Customer Key]]. |

```
"Uploaded firewall/proxy logs", "shadow IT", "app risk score/report" → Cloud Discovery
"Block download/upload/copy on unmanaged device", "in-session"       → Conditional Access App Control (session policy)
"Block the session from starting"                                     → CA App Control access policy (or plain Conditional Access)
"Impossible travel", "infrequent country", "mass download" alerts     → Anomaly detection policy
"Risky OAuth app permissions"                                         → App Governance
"Encryption keys for M365 data at rest"                               → Customer Key DEP (not MDA)
```

---

## When to Use

- No visibility into which SaaS apps the org actually uses — Cloud Discovery via existing traffic logs/Defender for Endpoint signal.
- Assessing risk from third-party apps already granted OAuth access to Microsoft 365 data — OAuth App Governance, independent of network discovery.
- Real-time control (block download, force DLP inspection) over a sanctioned app's session, especially one with no native API integration — Conditional Access App Control's reverse-proxy mode.
- Blocking a session before it starts based on device/location/risk — an access policy; controlling what happens *during* a session — a session policy.

---

## When NOT to Use

- Treating Cloud Discovery as complete OAuth risk coverage — it sees network traffic, not consent grants; a fully sanctioned, network-approved app can still carry a risky OAuth permission scope that only App Governance would catch.
- Expecting an **app connector** to block actions in real time. Connectors read through the app's API after the fact. Real-time control needs **Conditional Access App Control**.
- Leaving default self-service user consent open org-wide "for convenience" — the standard recommendation is restricting consent for unverified publishers/high-risk scopes and routing to admin review.
- Using session policies as a substitute for access policies — session policies act only once a session has already started; a scenario needing to prevent the session entirely still needs an access policy.

---

## Architecture

```mermaid
flowchart TD
    Users["Users"] -->|sanctioned app| CAAC["Conditional Access App Control<br/>(reverse proxy)"]
    Users -->|unsanctioned/unknown app| Traffic["Traffic logs /<br/>Defender for Endpoint signal"]

    Traffic --> Discovery["Cloud Discovery<br/>+ Cloud App Catalog risk score"]
    Discovery --> Decision["Sanction / Unsanction / Unreviewed"]

    CAAC --> Access["Access policies<br/>(pre-session block/allow)"]
    CAAC --> Session["Session policies<br/>(in-session block/DLP/monitor)"]

    Consent["User OAuth consent"] --> Gov["OAuth App Governance<br/>(permission scope, publisher, anomalies)"]
    Gov --> AdminReview["Admin consent review<br/>(risky grants)"]

    Decision --> DCA["Defender for Cloud Apps (CASB)"]
    Access --> DCA
    Session --> DCA
    Gov --> DCA
    DCA --> Sentinel["Alerts → Sentinel/Defender XDR"]
```

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["No visibility into SaaS apps in use?"] -->|Yes| A1["Cloud Discovery<br/>(traffic logs / Defender for Endpoint)"]
    Q1 -->|No| Q2["Assessing risk of OAuth permissions<br/>already granted to M365 data?"]
    Q2 -->|Yes| A2["OAuth App Governance"]
    Q2 -->|No| Q3["Need visibility into files and activity<br/>already in a sanctioned app?"]
    Q3 -->|Yes| A3["App connector (API):<br/>files at rest, governance actions, SSPM"]
    Q3 -->|No, need real-time control| Q5["Conditional Access App Control<br/>(reverse proxy): block the session<br/>before it starts?"]
    Q5 -->|Yes| A5["Access policy"]
    Q5 -->|No| A6["Session policy (in-session actions)"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| Cloud Discovery vs. OAuth App Governance | Cloud Discovery finds *unknown* SaaS usage from network traffic signal. OAuth App Governance assesses risk from *already-consented* third-party app permissions to Microsoft 365 data. Different risk surface and data source — one doesn't substitute for the other. |
| Access policy vs. session policy | Access policies gate whether a session is allowed to *start*. Session policies control specific actions *during* an already-started session (block/allow download, DLP, monitor). A scenario needing to prevent access outright needs an access policy; one needing to allow access but restrict in-session actions needs a session policy. |
| App connector (API) vs. Conditional Access App Control (reverse proxy) | The connector calls the SaaS provider's **API**: activity logs, files **at rest**, governance actions (suspend user, quarantine file), SSPM. It works after the fact. App Control **proxies the live session**: block download, copy or upload **in real time**. It can't see stored data. Use both for sanctioned apps. |
| Defender for Cloud Apps vs. [[Purview]] | Defender for Cloud Apps discovers **apps** (shadow IT) and detects **threat behaviour** (anomaly detection). Purview discovers and protects **data** (classification, labels, DLP) and has no threat analytics. "Discovery + threat behaviour analysis" → Defender for Cloud Apps. MDA reuses Purview labels/DLP inside SaaS apps. |
| Anomaly detection vs. Purview [[Insider Risk Management]] | Anomaly detection: compromised or malicious **sessions** (impossible travel, ransomware activity). Insider Risk: **trusted employees** misusing data (departing user, HR signals). |
| Conditional Access App Control vs. Global Secure Access | Full comparison already in [[Identity as the Security Perimeter]] — App Control governs the SaaS session *after* sign-in (in-session policies); Global Secure Access governs the network *path* to a resource pre-connection. Complementary layers, not repeated here. |

---

## AZ-500 Review

AZ-500 does not cover Defender for Cloud Apps, Cloud Discovery, OAuth App Governance, or Conditional Access App Control at all — CASB is entirely new territory for SC-100.

---

## What's New for SC-100

- Design the discovery-to-sanctioning workflow (Cloud Discovery → risk score → sanction/unsanction) as an explicit, repeatable architecture, not a one-time scan.
- Recognize OAuth App Governance as a distinct control from network-based discovery — a scenario about third-party app *permissions* to M365 data is a different answer than one about *unknown app usage*.
- Choose access vs. session policy deliberately based on whether the requirement is to block a session outright or control actions within an allowed one.
- Know the split between the **app connector** (API, out of band: visibility, files at rest, governance) and **App Control** (reverse proxy: real-time session control). Designs for sanctioned apps usually need both.

---

## Exam Tips

- "We don't know what SaaS apps our employees are actually using" → Cloud Discovery, not OAuth App Governance.
- "A third-party app was granted broad Microsoft 365 permissions via user consent — assess its risk" → OAuth App Governance, not Cloud Discovery.
- "Block file download from a sanctioned app on an unmanaged device, but allow the session to start" → a session policy via Conditional Access App Control, not an access policy.
- "Prevent the session from starting at all under certain conditions" → an access policy, not a session policy.
- "Review files already stored in Box and quarantine risky ones" → **app connector**. "Block download in real time" → **App Control**. An app connector never blocks in real time.

---

## Common Exam Confusion

- **Cloud Discovery vs. OAuth App Governance** — network-traffic-based shadow IT discovery vs. consent-based permission risk; full comparison above.
- **Access policy vs. session policy** — pre-session gate vs. in-session action control.
- **App connector vs. App Control**: API, out of band (data at rest, governance) vs. reverse proxy (real-time session control).
- **Defender for Cloud Apps vs. [[Purview]]**: apps + threats vs. data. "Threat behaviour" never points to Purview.
- **Conditional Access App Control vs. Global Secure Access** — see [[Identity as the Security Perimeter]] for the full breakdown; don't re-derive it here.

---

## Keywords

- Microsoft Defender for Cloud Apps (CASB)
- Cloud Discovery, Shadow IT, Cloud App Catalog risk score
- Sanctioned vs. unsanctioned vs. unreviewed apps
- OAuth App Governance, app consent, admin consent review
- Conditional Access App Control, reverse proxy
- Access policy vs. session policy
- App connector (API) vs. Conditional Access App Control (reverse proxy), SSPM, governance actions

---

## Related Services

- [[Lab 06 - Shadow IT]] — practice questions from the official SC-100 GitHub lab
- [[Authentication Context]]
- [[Conditional Access Policy Components]]
- [[Identity as the Security Perimeter]]
- [[Conditional Access]]
- [[Microsoft Defender]]
- [[Data Classification and Protection]]
- [[Zero Trust]]
- [[Identity and Access Management (IAM)]]
- [[Securing Microsoft 365]]
- [[Defender for Endpoint Web Protection]]
- [[Evaluating Network Security and SSE Solutions]] — where the CASB sits next to SWG and ZTNA
- [[REST APIs and Security Data Flows]] — app connectors among all the other security APIs
- [[Purview Data Loss Prevention]] — replacement for file policies

---

## References

- [Microsoft Defender for Cloud Apps overview](https://learn.microsoft.com/en-us/defender-cloud-apps/what-is-defender-for-cloud-apps) — Microsoft Learn
- [Cloud Discovery overview](https://learn.microsoft.com/en-us/defender-cloud-apps/set-up-cloud-discovery) — Microsoft Learn
- [App Governance in Defender for Cloud Apps](https://learn.microsoft.com/en-us/defender-cloud-apps/app-governance-manage-app-governance) — Microsoft Learn
- [Deploy Conditional Access App Control](https://learn.microsoft.com/en-us/defender-cloud-apps/proxy-deployment-aad) — Microsoft Learn
- [Control cloud apps with policies](https://learn.microsoft.com/en-us/defender-cloud-apps/control-cloud-apps-with-policies) — Microsoft Learn
- [Global Secure Access and Defender for Cloud Apps coexistence](https://learn.microsoft.com/en-us/entra/global-secure-access/reference-microsoft-defender-cloud-apps-coexistence) — Microsoft Learn
- [[Exam Objectives]]
