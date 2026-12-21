---
tags:
  - sc100
  - case-study
type: answer-key
domain:
  - ops-identity-compliance
status: needs-verification
aliases:
  - CS5 Answers
---

# Case Study 5: Answer Key (Lindqvist Retail Group)

Back to the case: [[Case Study 5 - Lindqvist Retail Group]] · Method and score log: [[Case Studies]]

> [!TIP]
> - Every question shows **why the right answer is right** and, for each wrong option, **why it looks right** and **why it still fails**.
> - This case is about **where data lives, who can touch it, and what it costs**. Most wrong answers break one of those three.

---

## Quick Answers

| Q | Answer | Points | Topic |
| --- | --- | --- | --- |
| 1 | Two · Carrow tenant, US region | 2 | Workspace design |
| 2 | **B** | 1 | MSSP access |
| 3 | **B** | 1 | Unified SecOps |
| 4 | No · Yes · No | 3 | Defender portal behaviour |
| 5 | NRT rule · TI map scheduled rules | 2 | Analytics rule types |
| 6 | **A** | 1 | Threat intelligence import |
| 7 | **C** | 1 | Log tiers and cost |
| 8 | Automation rule · Managed identity | 2 | Automated response |
| 9 | **A, B** | 2 | Sentinel roles |
| 10 | No · Yes · No | 3 | Data benefits and licensing |
| 11 | MITRE ATT&CK page · SOC optimization | 2 | Coverage and tuning |
| | **Total** | **20** | Pass mark for practice: **14/20 (70%)** |

---

## Question 1: Workspace design

**Answer:** **Two** workspaces · Carrow's workspace **in carrowoutfitters.com, in a United States region**.

**Decided by:** *"Security logs from Carrow must be stored in the United States … from Lindqvist … in the EU"*, *"Carrow will keep its tenant"* and *"The number of Sentinel workspaces must be minimized"*.

**Why this is correct**

- **Residency** forces at least two workspaces: one in the EU, one in the US. A workspace has one region.
- **Minimize workspaces** stops you at two. Country-level workspaces add cost and management with no requirement behind them.
- Carrow's workspace belongs **in Carrow's tenant**. Key connectors (Microsoft Entra ID, Defender XDR, Microsoft 365) collect only from the tenant the workspace is in. A workspace in lindqvist.se can't pull Carrow's sign-in logs or Defender XDR incidents through those connectors.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| One workspace | Fewest workspaces, cheapest, one place to look | One region can't hold both EU and US data. Fails residency. |
| One per country / per region | "Data residency" makes you think per country | Only **EU vs. US** was required. More workspaces break *minimize*. |
| lindqvist.se, US region | Meets residency and keeps everything in the parent tenant | Tenant-bound connectors can't collect Carrow's Entra and Defender XDR data from another tenant. |
| lindqvist.se, Sweden Central | One central SOC workspace | Fails US residency. |
| carrowoutfitters.com, Sweden Central | Right tenant | Wrong region. Fails US residency. |

**Reading lesson:** Workspace questions are decided by three things: **region (residency)**, **tenant (connectors)** and **count (cost and effort)**. Check all three for each option.

**Revise:** [[Microsoft Sentinel]] · [[Security Operations]] · [[Azure Security Logging]]

---

## Question 2: MSSP access

**Answer: B.** Azure Lighthouse, with eligible authorizations for a Northgate security group.

**Decided by:** *"from Northgate's own tenant"*, *"must not have user accounts in lindqvist.se or carrowoutfitters.com"*, *"just in time, with approval"* and *"When Northgate removes an analyst from its own directory, the analyst's access must end"*.

**Why B is correct**

- **Azure Lighthouse** delegates Azure resources (here, the subsidiaries' workspaces) to groups in the **managing tenant** (Northgate). Analysts sign in with their **own** Northgate accounts. No accounts exist in the customer tenants.
- Authorizations go to a **Northgate group**. Remove an analyst from that group or from Northgate's directory, and access ends.
- **Eligible authorizations** add just-in-time activation with approval, using PIM in Northgate's tenant.
- Roles: Microsoft Sentinel Responder for incidents, plus Playbook Operator to run playbooks.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. B2B guests with PIM | Gives JIT and approval, and it's what they use today | Guest accounts **are** user accounts in the customer tenant. This is the setup the audit criticized: guests stayed enabled after analysts left. |
| C. GDAP | Partner-to-customer delegation without guest accounts | GDAP is for **CSP partners** and grants **Microsoft Entra / Microsoft 365 admin roles**. It doesn't grant Azure RBAC on a Sentinel workspace. |
| D. Cross-tenant synchronization | Accounts follow the source directory automatically | It **creates** accounts in the target tenants. Breaks *no user accounts*. It's meant for one organization's own tenants. |

**Licensing note:** eligible authorizations need **Microsoft Entra ID P2** in the **managing** tenant (Northgate), not in Lindqvist's tenant.

**Reading lesson:** *"No accounts in our tenant"* removes every B2B option. Then ask: is the partner managing **Azure resources** (Lighthouse) or **Microsoft 365 / Entra** (GDAP)?

**Revise:** [[Network Watcher and Lighthouse]] · [[External Identities (B2B and B2C)]] · [[PIM]]

---

## Question 3: Single portal and correlated incidents

**Answer: B.** Onboard LAW-SOC-EU to the Microsoft Defender portal.

**Decided by:** *"single portal for SIEM and XDR incidents"* and *"Related alerts from Sentinel and Defender XDR must be correlated into a single incident"*.

**Why B is correct**

- Onboarding gives **unified security operations**: Sentinel and Defender XDR in one portal.
- After onboarding, the **Defender XDR correlation engine** creates all incidents, including those from Sentinel analytics rules. Sentinel and XDR alerts about the same attack join **one** incident.
- Sentinel in the Azure portal is being retired (**31 March 2027**), so this is also the direction Microsoft requires.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Microsoft Security analytics rule | Brings Defender XDR alerts into Sentinel as incidents | Still **two portals**. It also **creates duplicates** when Defender XDR incidents already flow in through the connector. |
| C. Fusion rule | Fusion is Sentinel's correlation engine | It correlates inside Sentinel only and leaves two portals. After onboarding to the Defender portal, Fusion is **turned off**. |
| D. Workbook side by side | Shows everything on one screen | A workbook is a **report**. It doesn't correlate anything or replace the incident queue. |

**Reading lesson:** *"Single portal"* + *"correlated into a single incident"* is the description of unified SecOps. When you see both, the answer is onboarding to the Defender portal.

**Revise:** [[Microsoft Defender XDR]] · [[Microsoft Sentinel]] · [[Security Operations]]

---

## Question 4: After onboarding to the Defender portal

**Answer:** **No** · **Yes** · **No**.

| Statement | Answer | Why |
| --- | --- | --- |
| Fusion keeps correlating | **No** | Fusion is **disabled** for workspaces onboarded to the Defender portal. The Defender XDR correlation engine replaces it. |
| Sentinel and XDR alerts can share an incident | **Yes** | That is the main benefit of onboarding. All incidents come from the XDR engine. |
| Run a playbook manually on a single alert | **No** | In the Defender portal, playbooks run manually on **incidents** only. Manual runs on an alert or an entity aren't supported. |

**Why each answer is a trap**

- Statement 1 looks true because Fusion is "on by default" in Sentinel. Remember: **Defender portal → XDR engine; Fusion off**.
- Statement 3 looks true because the Azure portal **did** allow running a playbook on an alert. Behaviour changed with the move.

**Reading lesson:** Questions about the Defender portal often test what **changes** after onboarding. Learn the short list: Fusion off, XDR creates all incidents, alert-only rules aren't visible, playbooks run on incidents.

**Revise:** [[Sentinel Analytics Rule Types]] · [[Sentinel Workbooks, Playbooks and Notebooks]] · [[Playbooks and Automation Rules]]

---

## Question 5: Analytics rule types

**Answer:** **NRT rule** · **Scheduled rules created from the TI map templates**.

**Decided by:** *"as quickly as possible"* and *"ISAC indicators … matched against the DNS logs"*.

**Why this is correct**

- **Near-real-time (NRT)** rules run **every minute**. A break-glass sign-in is rare and serious, so minutes matter.
- The ISAC indicators are **your own imported** indicators. The **TI map** rule templates are scheduled rules that join the `ThreatIntelIndicators` table to log tables such as DNS. You enable them from the templates.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Scheduled every 15 minutes | It's what Lindqvist uses for everything, and it works | Up to 15 minutes late. Fails *as quickly as possible* when an NRT rule exists. |
| Anomaly rule | A break-glass sign-in **is** unusual | Anomalies need a baseline, write to the `Anomalies` table, and don't create incidents on their own. You want an alert on **every** sign-in, not unusual ones. |
| Fusion | Serious events, high fidelity | Fusion correlates many weak signals. One sign-in is not a multistage attack. It's also off after Defender portal onboarding. |
| Microsoft Threat Intelligence matching analytics | It's the built-in rule that matches indicators against DNS logs | It matches **Microsoft's** indicators only, not the ISAC's. |
| ML behavior analytics | Machine learning sounds advanced | Built for anomalous **RDP and SSH** logins. Nothing to do with indicators. |
| NRT querying the MDTI portal | NRT is fast | Analytics rules query **workspace tables**, not an external portal. |

**Reading lesson:** "Matched against indicators" has two answers. **Whose indicators?** Microsoft's → TI matching analytics. **Yours** (ISAC, TIP, TAXII) → TI map rules.

**Revise:** [[Sentinel Analytics Rule Types]] · [[Threat Intelligence Management in Sentinel]] · [[Threat Intelligence]]

---

## Question 6: Importing ISAC indicators

**Answer: A.** The Threat Intelligence – TAXII data connector.

**Decided by:** *"The ISAC publishes threat indicators from a TAXII 2.1 server"* and *"imported automatically"*.

**What's an ISAC?** An industry group whose members share threat information. For the exam, read it as "an outside feed that isn't Microsoft's". See [[Threat Intelligence#ISAC explained|ISAC explained]].

**Why A is correct**

- The TAXII connector makes Sentinel **pull** indicators from a TAXII 2.x server on a schedule. No code, no extra platform.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| B. Upload API | The current Microsoft way to bring STIX indicators into Sentinel | The Upload API is a **push** API: **your** TIP or code sends indicators. The ISAC offers a TAXII server to **pull** from. You would have to build the push yourself. |
| C. Defender Threat Intelligence connector | Threat intelligence connector from Microsoft | Brings in **Microsoft's** indicators, not the ISAC's. |
| D. CEF via AMA | Common way to ingest third-party data | CEF is for **log** events from appliances (like the firewalls), not STIX indicators. |

**Reading lesson:** **Push or pull?** Someone pushes to you → Upload API. You pull from a TAXII server → TAXII connector.

**Revise:** [[STIX and TAXII Connectors]] · [[Threat Intelligence Platform (TIP) Connector]] · [[REST APIs and Security Data Flows]]

---

## Question 7: Firewall logs and cost

**Answer: C.** Send the firewall logs to the data lake tier only, with one year of retention.

**Decided by:** *"kept for one year"*, *"available for investigations and for threat hunting"*, *"a few times each month"*, *"No analytics rules use the firewall logs"* and *"costs must be minimized"*.

**Why C is correct**

- The **data lake tier** has very low ingestion and storage cost. It is built for high-volume **secondary** security data, and Microsoft's own examples are firewall, proxy and NetFlow logs.
- The data can still be queried with KQL, hunted with jobs and notebooks, and used for investigations.
- What you lose (analytics rules, real-time queries) is exactly what the case says Lindqvist doesn't need: *"No analytics rules use the firewall logs."*

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Commitment tier | Commitment tiers really do discount analytics ingestion | A discount on the **most expensive** tier. 1.8 TB a day in analytics is still the biggest cost. |
| B. 90 days interactive, one year long-term | Long-term retention is cheaper storage | You still pay **full analytics ingestion** for 1.8 TB a day. Ingestion, not storage, is the big cost. |
| D. Drop the logs | Cheapest of all | Breaks *kept for one year* and *available for investigations*. Firewalls can't hold a year of searchable logs. |

**Reading lesson:** Read the cost requirement **together** with what the data is used for. *Rarely queried + no detections + long retention* = data lake. *Detections needed* = analytics tier.

**Revise:** [[Microsoft Sentinel]] · [[Azure Security Logging]] · [[Sentinel Workbooks, Playbooks and Notebooks]]

---

## Question 8: Automatically disabling compromised accounts

**Answer:** **An automation rule that runs when an incident is created and matches the conditions** · **The managed identity of the logic app**.

**Decided by:** *"When a High severity incident contains a user account … marked as compromised"* and *"must not use stored credentials"*.

**Why this is correct**

- **Automation rules** are Sentinel's trigger for incident-based automation. Conditions can check severity and entities, then run the playbook in seconds.
- A **managed identity** is a credential Azure creates and rotates. Nothing is stored. Grant it only the Graph permission it needs to disable users.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Analytics rule with alert grouping | Analytics rules create the incidents | Grouping decides how alerts join incidents. It doesn't **run a playbook**. |
| Workbook | Part of Sentinel | Workbooks show data. They don't run anything. |
| Recurrence every five minutes | It would find new incidents | Polling: slower, more code, and not tied to the incident event. Automation rules exist for this. |
| Service account password in the connection | It works, and many old playbooks do it | It **is** a stored credential, and it breaks when the password changes. |
| Client secret in Key Vault | Key Vault makes it feel safe | Still a **secret you store and rotate**. Key Vault only moves it. |
| Analyst's credentials | Default for many Logic Apps connectors | A stored delegated credential, and it fails when that analyst leaves. |

**Also know:** Defender XDR **automatic attack disruption** can disable compromised accounts by itself in some high-confidence attacks. The requirement asks for a **specific custom rule**, which is a playbook.

**Reading lesson:** *"Without stored credentials"* is the same trap as *"store or rotate"* in Case 2. Key Vault answers fail it; managed identity passes it.

**Revise:** [[Playbooks and Automation Rules]] · [[Managed Identities]] · [[Logic Apps]] · [[Microsoft Defender XDR]]

---

## Question 9: Tier 1 roles

**Answer: A and B.** Microsoft Sentinel Responder and Microsoft Sentinel Playbook Operator.

**Decided by:** *"assign incidents, change their status, and run existing playbooks"*, *"must not be able to create or modify playbooks"* and *"least privilege"*.

**Why A and B are correct**

- **Responder** = Reader plus managing incidents (assign, change status, comment).
- **Playbook Operator** = list and **run** playbooks. It can't create or edit them.
- Together they give exactly what tier 1 needs and nothing more.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| C. Logic App Contributor | Playbooks are logic apps, so this lets you run them | It also lets you **create and modify** logic apps. Breaks the requirement. |
| D. Automation Contributor | Has "automation" in the name | It's for the **Sentinel service account**, so automation rules can run playbooks. It isn't meant for people. |
| E. Sentinel Contributor | Can do everything in Sentinel | Can create and edit analytics rules, workbooks and more. Not least privilege. |

**Reading lesson:** Running a playbook is a **Logic Apps** permission, not a Sentinel one. That's why Responder alone isn't enough, and why a separate Playbook Operator role exists.

**Revise:** [[Lab 05 - Security Operations Center]] · [[Microsoft Sentinel]] · [[Playbooks and Automation Rules]]

---

## Question 10: Data benefits and licensing

**Answer:** **No** · **Yes** · **No**.

| Statement | Answer | Why |
| --- | --- | --- |
| E5 benefit covers firewall logs | **No** | The E5 benefit covers **Microsoft** data only: Entra sign-in and audit logs, Defender XDR advanced hunting data, Defender for Cloud Apps and similar. Third-party logs are never included. |
| Servers Plan 2 allowance covers Windows Security events | **Yes** | Plan 2 includes a daily allowance (500 MB per server per day) for security data types such as `SecurityEvent`. Usage above the allowance is billed. |
| Carrow's E3 gives the E5 benefit | **No** | The benefit (up to **5 MB per user per day** of eligible Microsoft data) comes with **E5** licences (also E7, A5, F5 Security and G5). E3 has no data benefit. |

**Why each "No" is a trap**

- Statement 1 looks true because the firewalls are "security data", and the benefit is often described as "free security logs". It's free **Microsoft** logs.
- Statement 3 looks true because Carrow is part of the group. The benefit is counted **per licence**, and Carrow's users have E3.

**Revise:** [[Microsoft 365 Licensing]] · [[Microsoft Sentinel]] · [[Cloud Workload Protection (CWPP)]]

---

## Question 11: Coverage and recommendations

**Answer:** **The MITRE ATT&CK page in Sentinel** · **SOC optimization**.

**Decided by:** *"which MITRE ATT&CK techniques are covered by active analytics rules"* and *"recommendations for detections and data sources to add for specific threat scenarios, and for ingested data that is not used"*.

**Why this is correct**

- The **MITRE ATT&CK** page shows a matrix of techniques, with the ones covered by **active** rules highlighted (and the ones available from templates).
- **SOC optimization** gives two kinds of recommendation: **threat-based** (add these detections and data for, say, human-operated ransomware) and **data value** (this table is ingested but not used, so change its tier or stop collecting it).

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| SOC optimization for row 1 | It also talks about MITRE coverage | It **recommends** what to add. The matrix view of what is covered **now** is the MITRE ATT&CK page. |
| MITRE ATT&CK page for row 2 | It shows gaps | It shows **gaps**, but gives no data-cost or threat-scenario **recommendations**. |
| Secure Score | Gives recommendations | Recommends **configuration** changes (posture), not SIEM detections or data tuning. |
| Content hub | Where you install detections | A **catalog** of solutions. It doesn't measure your coverage or usage. |

**Reading lesson:** *"See what's covered"* → MITRE ATT&CK page. *"Tell me what to do next, including cost"* → SOC optimization.

**Revise:** [[Security Operations]] · [[Attack Chain Models]] · [[Microsoft Sentinel]]

---

## Signal vs. Noise

**Sentences that decided answers**

| Section | Sentence (shortened) | Question |
| --- | --- | --- |
| Overview | Carrow remains a separate legal entity | 1 |
| Tenants | **Carrow tenant kept**, Carrow has **E3** | 1, 10 |
| SecOps | **Not onboarded to the Defender portal**, two portals | 3, 4 |
| SecOps | Defender for Servers **Plan 2** on the VM subscriptions | 10 |
| SecOps | **1.8 TB a day** of firewall logs in analytics | 7, 10 |
| SecOps | Rules run every **15 minutes** | 5 |
| SecOps | ISAC publishes from a **TAXII 2.1** server | 5, 6 |
| SecOps | Northgate: guest accounts, **permanent** Sentinel Contributor | 2 |
| Requirements | *US / EU storage* · *minimize workspaces* | 1 |
| Requirements | *Single portal* · *single incident* | 3 |
| Requirements | *As quickly as possible* | 5 |
| Requirements | *Must not use stored credentials* | 8 |
| Requirements | *Run but not create or modify playbooks* | 9 |
| Requirements | *No accounts in our tenants* · *JIT with approval* | 2 |
| Requirements | *No analytics rules use the firewall logs* | 7 |

**Noise**

- Store counts and countries, product lines
- GDPR (residency was stated directly in the requirements)
- 15,000 F3 store staff (a real exam might ask whether F3 gets the E5 benefit: it doesn't)
- The phishing story (it explains the automation requirement; the requirement decides)

---

## Verification Flag

- **Lighthouse and the Defender portal (Q2).** Lighthouse is the long-standing answer for an MSSP managing Sentinel workspaces across tenants, and it still works for Sentinel in the Azure portal. Microsoft Q&A threads from 2025–2026 disagree on whether Lighthouse access carries over to Sentinel data **in the Defender portal**. One recommends B2B plus Defender multitenant management instead. Re-check the Lighthouse and unified SecOps pages on Learn before the exam, and note if the expected answer changes after the Azure portal retirement (31 March 2027).

---

## Related

- [[Case Studies]] · [[Case Study 1 - Halcyon Freight]] (Sentinel ingestion) · [[Case Study 4 - Kestrel Precision Components]] · [[Case Study 6 - Pellucid Insurance]]
- [[Study Plan]] · [[Architecture Decisions]] · [[Microsoft 365 Licensing]]
