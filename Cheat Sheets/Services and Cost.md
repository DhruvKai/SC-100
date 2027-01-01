---
tags:
  - sc100
type: cheat-sheet
status: needs-verification
aliases:
  - Service Costs
  - Services with Cost
  - Who Pays for What
---

# Services and Cost

> [!IMPORTANT]
> - **Protects people (users, laptops, email) → licence per user** (E3, E5, P1, P2).
> - **Protects Azure resources → Defender for Cloud, per resource.** Never in E5.
> - **Collects logs → Sentinel, per GB, per workspace.**
> - **Runs in Azure → per hour, per GB or per request.**
> - **Exam trap:** **Microsoft 365 E5 never pays for Azure resource protection.** And Sentinel costs follow **how much log data** you send.

## Purpose

Every service from [[services|Services]], plus one column: **what you pay for**. No prices, because the exam tests the licence and the billing unit. For what each tier contains, see [[Licenses and Tiers]].

When a new service is added to [[services|Services]], add it here too.

---

## Defender for Cloud: What Each Plan Is Billed On

**It isn't billed per workspace.** You switch plans on per subscription and pay per protected resource. The workspace bill belongs to [[Microsoft Sentinel]] and Log Analytics.

| Plan | Billed per |
| --- | --- |
| Foundational CSPM | **Free** |
| **Defender CSPM** | Billable resource: servers, storage accounts, databases, serverless |
| **Defender for Servers** P1 / P2 | Server |
| Defender for Containers | vCore of the Kubernetes worker nodes |
| Defender for Databases | SQL or open-source instance. Cosmos DB: request units |
| Defender for Storage | Storage account. **Malware scanning: extra, per GB scanned** |
| Defender for App Service | App Service plan instance |
| Defender for Key Vault | Vault |
| Defender for Resource Manager | Subscription |
| [[Defender for APIs]] | Subscription, in five plans sized by API calls |
| Defender for AI Services | Tokens |

- **Where a workspace does come in:** Defender for Servers **P2** includes 500 MB per server per day of free security data in a Log Analytics workspace.
- Plans are free for the first 30 days, except malware scanning.

## What a Sentinel Workspace Costs

| Item | Cost |
| --- | --- |
| Creating a workspace | **Free**. An empty workspace costs nothing |
| Data into the analytics tier | **Per GB**: pay-as-you-go, or a commitment tier from 100 GB/day |
| Data into the data lake tier | Per GB, much cheaper. Queries are billed per GB scanned |
| Free data | Azure Activity, Office 365 audit, alerts from Defender products |
| E5 benefit | 5 MB per user per day of eligible Microsoft 365 data |
| Trial | First 10 GB/day free for 31 days on a new workspace |

- **Commitment tiers apply per workspace.** Splitting data over many workspaces can lose the volume discount, so one workspace is usually cheapest.

---

## All Services

### User licence (Microsoft 365, Entra, Intune)

Bought per user. **Check whether E3 or E5 already includes it before you pick "buy".**

| Service | Cost | Description |
| --- | --- | --- |
| [[Entra ID]] | Per user. **Free** / **P1** (E3) / **P2** (E5) / **ID Governance** (add-on) | License tiers — Free (Security Defaults) vs. P1 (Conditional Access) vs. P2 (Identity Protection, PIM, standard access reviews and access packages) vs. Entra ID Governance (Lifecycle Workflows, advanced governance). |
| [[Conditional Access]] | **Entra ID P1** (E3). Risk-based policies need **P2** (E5) | Entra ID policy engine that grants, blocks, or limits sign-in access based on identity, device, and risk signals. |
| [[Conditional Access Policy Components]] | **Entra ID P1**. Risk conditions **P2**; service principals need **Workload Identities Premium** | Every block of a CA policy: assignments, network, conditions (risk, client apps, filter for devices, device code flow), grant vs. session controls, token protection, evaluation logic (block wins, after first factor), licensing. |
| [[Conditional Access Design and Deployment]] | **Entra ID P1**, or **P2** for risk. Security defaults are **free** | Zero Trust persona design vs. targeted, baseline policy set, security defaults vs. per-user MFA vs. CA vs. Microsoft-managed policies vs. mandatory Azure MFA, break-glass, report-only, What If, Zero Trust validation checklist. |
| [[Continuous Access Evaluation]] | **No extra cost**. Its location controls use Conditional Access (**P1**) | Near-real-time token revocation on critical events (disable, password reset, high user risk) and IP change; strict location enforcement; Universal CAE via Global Secure Access. |
| [[Authentication Context]] | **Entra ID P1**. **P2** if it protects PIM activation | Step-up authentication for parts of apps: SharePoint sites via sensitivity labels, PIM activation, Defender for Cloud Apps; Protected Actions for admin permissions such as editing CA. |
| [[Authentication Methods and Strengths]] | Methods and MFA with security defaults: **free**. Enforcing a strength: **P1**. Hardware keys bought separately | Which sign-in methods are phishing-resistant, and how Conditional Access requires them; Temporary Access Pass for onboarding. |
| [[Identity Protection]] | **Entra ID P2** (E5). P1 gets limited reports only | Entra ID's risk-detection engine — user risk vs. sign-in risk, risk levels, and how risk-based Conditional Access policies consume the score to challenge/block/require password reset. |
| [[PIM]] | **Entra ID P2** (E5), for eligible users, approvers and reviewers | Eligible (activation required) vs. active (no activation, ever) assignment — the core exam distinction; activation-time vs. active-assignment-creation settings, deployment plan, and PIM for Groups extending JIT beyond directory roles. |
| [[Securing Privileged Access]] | **Entra ID P2** for PIM and access packages. Admin workstations are extra hardware | Enterprise Access Model (Control/Management/Data-Workload planes) containing standing privilege — PIM (JIT activation) vs. entitlement management (bundled access) vs. CIEM (right-sizing over-provisioned permissions) vs. privileged access workstations. |
| [[Privileged Account Hardening]] | **Entra ID P2** (PIM), **Intune P1** (compliant device), plus admin workstations | Layer-by-layer admin account security: cloud-only account, phishing-resistant MFA, eligible roles (<5 GAs), PIM activation gates (auth context + strength + compliant device + reauth, approval, justification, ticket, duration), PAW, PIM alerts, access reviews, break-glass. |
| [[Entitlement Management]] | **Entra ID P2** (E5). Advanced features need **ID Governance**. Guests billed per monthly active user | Access packages in catalogs; policies (who can request, up to 3 approval stages, expiry); connected organizations and external user lifecycle (block, then delete after 30 days); separation of duties; delegation roles; P2 vs. ID Governance features. |
| [[Microsoft Entra ID Governance]] | **ID Governance** add-on, Entra Suite or E7. **Not in E5**. Basic access reviews and access packages are in P2 | Entitlement management (request), access reviews (recertify), lifecycle workflows (join, move, leave). |
| [[Lifecycle Workflows]] | **ID Governance** add-on, Entra Suite or E7. **Not in E5** | Joiner-mover-leaver automation: triggers (time-based attribute, attribute change, group change, inactivity, on demand), 16 templates, key tasks (TAP, revoke tokens), HR inbound provisioning; needs Entra ID Governance. |
| [[Administrative Units]] | **Entra ID P1** per administrator of the unit. Members only need Free (dynamic membership: P1 per member) | Entra container of users/groups/devices that scopes role assignments for delegated admin; restricted management AUs block tenant admins; CA can't target AUs or custom roles. |
| [[Microsoft Entra Application Proxy]] | **Entra ID P1** (E3) | Publishes on-prem web apps to remote users with Entra pre-authentication and Conditional Access; outbound-only connector, no VPN; web only (non-web → Private Access). |
| [[Global Secure Access]] | Microsoft traffic profile: **in P1/P2**. The rest: **per-user add-on** or Entra Suite / E7. **Not in E5** | Microsoft's Security Service Edge bundle — extends the Conditional Access policy plane onto network traffic itself; umbrella over Private Access + Internet Access. |
| [[Global Secure Access\|Entra Private Access (ZTNA)]] | **Per-user add-on**, or Entra Suite / E7, on top of P1. **Not in E5** | Per-app, per-protocol Conditional-Access-governed access to private corporate apps, replacing flat VPN tunnels — Quick Access (IP/FQDN ranges) vs. per-app TCP/UDP access. |
| [[Global Secure Access\|Entra Internet Access]] | **Per-user add-on**, or Entra Suite / E7, on top of P1. "For Microsoft services" is **in P1** | Identity-aware cloud SWG for general internet/SaaS traffic; "for Microsoft services" variant adds the Compliant Network CA signal and Universal Tenant Restrictions. |
| [[Identity as the Security Perimeter]] | **Entra ID P1** for Conditional Access; Private / Internet Access is a **per-user add-on** | Network perimeter → identity perimeter shift, made concrete via Global Secure Access — Entra Private Access (ZTNA/VPN replacement) vs. Internet Access (SWG) vs. Internet Access for Microsoft services (Compliant Network, Tenant Restrictions). |
| [[Microsoft Entra Agent ID]] | Identity itself: **free**. Conditional Access and governance for agents: **Agent 365** (or E7) | Governed identities for AI agents — agent identity blueprints (parent–child), CA/ID Protection/governance for agents via Microsoft Agent 365. |
| [[Microsoft Agent 365]] | **Per user**. Standalone or in **E7**. **Not in E5** | Control plane for AI agents: Agent Registry, lifecycle, tools registry, plus Entra (identity, CA), Purview (DLP, labels, DSPM) and Defender (posture, detection) for agents; per user, in M365 E7. |
| [[Intune]] | **Per user**. Plan 1 and 2 in **E3 and E5**. Endpoint Privilege Management in **E5** or the Intune Suite | Microsoft Endpoint Manager (retired brand) → Intune; co-management workload sliding, Windows Autopilot/ESP, and Endpoint Privilege Management (JIT local admin elevation, Intune Suite add-on). |
| [[Microsoft Configuration Manager]] | Covered by **Intune / E3** licences. You also pay for your own servers and SQL | On-prem SCCM/MECM (Intune family) — Software Update Point on WSUS, ADRs, phased deployments, distribution points; co-management with Intune; Windows-only update patching. |
| [[SCEP Certificate Infrastructure]] | **Intune P1**, plus your own AD CS and NDES servers. Cloud PKI alternative: **E5** or Intune Suite | Intune SCEP certificates via AD CS Enterprise CA + NDES + Certificate Connector (+ Entra app proxy); device cert auth for Wi-Fi/VPN — unrelated to email encryption. |
| [[Android Enterprise]] | Google's framework: **free**. Managing the devices needs **Intune P1** | Google's Android management framework that Intune uses (via managed Google Play): personally owned work profile, COPE, fully managed, dedicated, AOSP; device administrator is legacy/deprecated. |
| [[Microsoft Defender]] | Depends on the product: **per user** (Defender XDR family) or **per Azure resource** (Defender for Cloud) | Umbrella family of threat protection products, unified under Defender XDR. |
| [[Microsoft Defender XDR]] | No separate price. Comes with the Defender products you hold; full suite in **E5** or **E5 Security** | AIR (entity-level auto-remediation) vs. Attack Disruption (real-time autonomous containment) vs. Advanced Hunting (native schema) vs. Unified RBAC — the XDR-specific capabilities layered under Sentinel/SOAR in Security Operations. |
| [[Defender for Cloud vs Defender for Endpoint]] | Endpoint: **per user** (E3 or E5). Cloud: **per resource**, on the Azure bill | What each one can do, and which one fits SQL, servers and web filtering. |
| [[Microsoft Defender for Endpoint]] | **Per user, 5 devices**. P1 in **E3**, P2 in **E5**. **Servers not covered**: use Defender for Servers | Endpoint prevention and EDR: Plan 1 prevents, Plan 2 also detects, investigates and manages vulnerabilities; device risk feeds Conditional Access through Intune. |
| [[Defender for Endpoint Web Protection]] | Included in **Defender for Endpoint** (P1, so **E3**) | MDE web threat protection + web content filtering + custom indicators, built on network protection; protects Edge/Chrome/Firefox anywhere, no proxy. |
| [[Microsoft Defender for Office 365]] | **Per user**. P1 in **E3** (since July 2026), P2 in **E5** and Office 365 E5 | Email and collaboration protection: Safe Links, Safe Attachments, impersonation (Plan 1); Threat Explorer, automated investigation, attack simulation (Plan 2). |
| [[Attack Simulation Training]] | **Defender for Office 365 P2** (E5) | Defender for Office 365 Plan 2 phishing simulations (credential harvest, OAuth consent, QR) with auto-assigned training; advanced delivery for third-party simulators; vs. pen test, DDoS partners, attack path analysis. |
| [[Microsoft Defender for Identity]] | **Per user**. In **E5**, E5 Security or EMS E5. One plan only, no P1/P2 | Sensor-based on-prem AD DS/AD FS/AD CS attack detection (Kerberoasting, DCSync, golden ticket) — DSA/gMSA sensor prerequisites, honeytoken accounts, identity security posture assessments, feeds Defender XDR. |
| [[SaaS Application Discovery and Control]] | Defender for Cloud Apps, **per user**. In **E5**, E5 Security or EMS E5. Discovery only: Entra ID P1 | Defender for Cloud Apps (CASB) — Cloud Discovery (Shadow IT) vs. OAuth App Governance vs. Conditional Access App Control; app connector (API, out of band) vs. App Control (reverse proxy, real time); access vs. session policies. |
| [[Microsoft Security Exposure Management]] | **E5**, Defender Suite, or E3 with add-ons. Cloud attack paths need **Defender CSPM** | One map of assets across endpoint, identity and cloud: attack paths, choke points, critical assets, initiatives. |
| [[Securing Microsoft 365]] | **E3** = prevent (Defender for Office 365 P1). **E5** = investigate, plus Defender for Cloud Apps | Ties the M365 domain together — Defender for Office 365 (Plan 1 vs. Plan 2) vs. Defender for Cloud Apps, Secure Score for productivity/collaboration, routed into the unified Defender XDR queue. |
| [[Microsoft 365 Licensing]] | The licence reference itself. See also [[Licenses and Tiers]] | Which SKU unlocks which control — Office 365 vs. Microsoft 365 vs. EMS, E3 vs. E5, the E5 Security/E5 Compliance add-ons, and which security products no M365 license includes (Defender for Cloud, Sentinel, Security Copilot). |
| [[Purview]] | **E3** = manual labels, basic DLP. **E5 / Purview Suite** = advanced. Data Map and Unified Catalog = **Azure pay-as-you-go** | Master note: data governance (Data Map/Catalog), data security (labels, DLP, Insider Risk, DSPM) and risk & compliance (Audit, eDiscovery, Compliance Manager, retention). Hook words, and when Purview is the wrong answer (threats/app discovery → Defender). |
| [[Data Classification and Protection]] | Manual labels: **E3**. Auto-labelling and trainable classifiers: **E5**. CMK: Key Vault charges | Discovery (SITs/EDM/classifiers) → classification (sensitivity labels) → handling (DLP/retention/Rights Management) → encryption (CMK vs. MMK, Always Encrypted) pipeline — the mechanism [[Data Security Posture Management (DSPM)\|DSPM]] scores. |
| [[Sensitivity Labels]] | Manual: **E3**. Automatic: **E5** | Create labels (scopes, encryption, markings) and publish via label policies (groups, admin units, default/mandatory); 24 h replication; remove vs. delete. |
| [[Purview Data Loss Prevention]] | Email, SharePoint, OneDrive: **E3**. Teams chat and endpoints: **E5** | Detects sensitive content leaving and warns or blocks, across Microsoft 365, devices, on-premises files and AI apps. |
| [[Insider Risk Management]] | **E5**, Purview Suite, or the E5 Insider Risk add-on | Finds risky behaviour by trusted users over time, pseudonymized; Adaptive Protection tightens DLP and Conditional Access. |
| [[Purview Audit]] | Standard (180 days): **E3**. Premium (1 year): **E5**. 10 years: **add-on on top of E5** | Microsoft 365 activity log: Standard 180 days, Premium 1 year for the main services, 10 years with an add-on. |
| [[eDiscovery]] | Standard: **E3**. Premium: **E5** | Microsoft Purview eDiscovery / Premium eDiscovery (current) vs. the retired classic Content Search/Standard/Premium model (2025-08-31) — case/hold/review-set workflow, E5 licensing gate for Premium. |
| [[Purview Compliance Manager]] | Baseline included with Microsoft 365. **E5: 3 premium templates free**, more are bought per template | Compliance Manager's object model — regulatory template → assessment → controls (Microsoft managed/your/shared) → improvement actions → compliance score, and groups as a permanent, unscored organizational container. |
| [[Compliance and Privacy]] | Mostly **E5 / Purview Suite**. Priva is a separate add-on | Translating regulation into controls via Purview's six compliance solutions vs. Priva Privacy Risk Management; individual data requests go through eDiscovery. |
| [[Priva]] | **Per-user add-on, even with E5** | Privacy Risk Management: detects overexposed, transferred or stale personal data. Subject Rights Requests retired 9 May 2026, replaced by eDiscovery. |
| [[Microsoft Purview Message Encryption]] | Basic: **E3**. Advanced (revoke, expiry): **E5** | Encrypted email readable on any service (Gmail/Yahoo!/Outlook.com); only prerequisite = Azure RMS active; not compatible with AD RMS. |
| [[Mail Flow Rules]] | Included with **Exchange Online** (any plan) | Exchange Online transport rules — conditions (AND) / exceptions (OR) / actions, priority, test modes; applies OME automatically after Azure RMS is active. |
| [[Microsoft 365 Customer Key]] | **E5**, plus **Key Vault or Managed HSM** in two Azure subscriptions | Customer-controlled root keys for M365 data at rest (Key Vault/Managed HSM, two subscriptions); Onboarding Service is the first step after prerequisites, then data encryption policies; features keep working, unlike DKE. |
| [[Double Key Encryption (DKE)]] | **E5**, plus hosting your own key service | Two-key architecture (one Microsoft-held, one entirely customer-hosted) for the ~5% "crown jewels" tier where Microsoft itself must be structurally unable to decrypt — at the cost of co-authoring/eDiscovery/Copilot support. |
| [[Power Automate]] | **Per user** or **per flow**. Standard connectors come with Microsoft 365, premium connectors cost extra | Power Platform citizen-developer automation; governed by Power Platform DLP connector policies. Security playbooks use Logic Apps instead. |

### Defender for Cloud (per Azure resource)

Billed on the **Azure subscription**, per protected resource. **Never per workspace, and never in E5.** Plan-by-plan units are in the table above.

| Service | Cost | Description |
| --- | --- | --- |
| [[Microsoft Defender for Cloud]] | Foundational CSPM: **free**. Paid plans: **per protected resource**. **Not in E5**. First 30 days free | Microsoft's CNAPP hub — CSPM (Secure Score/MCSB/attack paths) + CWPP plans + DSPM/DevOps/CIEM/EASM across Azure, AWS, GCP and Arc-enabled on-prem; billed on Azure, not M365. |
| [[Security Posture Assessments]] | Foundational CSPM: **free**. Attack paths, agentless scanning: **Defender CSPM**, per billable resource | Continuous MCSB-benchmarked scoring of resource configuration across hybrid/multicloud, via Defender for Cloud Secure Score. |
| [[CSPM and CWPP]] | Posture: free or **Defender CSPM**. Workload protection: **one paid plan per resource type** | How posture (prevent), workload protection (detect/respond), and EASM (outside-in discovery) combine into Defender for Cloud's CNAPP — attack path analysis correlating CSPM + CWPP + DSPM + CIEM + EASM signals into one prioritized risk view. |
| [[Cloud Workload Protection (CWPP)]] | **One paid plan per resource type**. See the plan table above | Runtime protection plans in Defender for Cloud (Servers, Containers, SQL, Storage, APIs) — agentless scanning (periodic baseline) vs. agent-based EDR (real-time, Defender for Servers Plan 1 and 2). |
| [[Defender for Cloud Recommendations]] | **Free** (Foundational CSPM). Risk-based priority and attack paths: **Defender CSPM** | Anatomy of a posture finding — MITRE ATT&CK tactics/techniques, severity vs. risk level, Quick fix, exempt, governance owners, Enforce/Deny, Open query to ARG. |
| [[Defender for Cloud Alerts]] | Only from **paid workload plans**. The free tier gives no threat alerts for a resource type | Threat detections from Defender for Cloud plans — severity, MITRE intent, incidents, suppression rules, email throttling, sample alerts, routing to Defender XDR / Sentinel / Event Hubs. |
| [[Defender for Cloud Threat Intelligence Reports]] | **No extra cost**. Come with alerts from **paid workload plans** | Per-alert PDF threat reports — Activity Group (actor/APT TTPs) vs. Campaign (one attack) vs. Threat Summary (both). |
| [[Assigning Regulatory Compliance Standards]] | MCSB: **free**. Other standards need a **paid Defender for Cloud plan** | Exactly where (Regulatory compliance → Manage compliance policies → scope → Security policies) and how a named standard becomes an Azure Policy initiative assignment, plus automated vs. manual assessment remediation. |
| [[Defender for Cloud REST API]] | **Free** to call. You pay for the plans you switch on with it | `Microsoft.Security` operation groups (Pricings, Standard Assignments, Secure Scores, Alerts, Governance Rules, Security Connectors, etc.) for landing-zone-scale, IaC-driven security automation. |
| [[Defender for Cloud Workflow Automation]] | Feature is **free**. Each **Logic Apps** run is billed | Defender for Cloud alert/recommendation/compliance trigger → Logic App (Consumption); the "evaluate and remediate, minimize development" answer; Azure Policy at-scale deployment. |
| [[Defender for APIs]] | **Per subscription**, five plans sized by **API call volume**, plus overage. Needs API Management | Defender for Cloud plan: runtime threat detection (OWASP API Top 10, exfiltration, anomalies) for REST APIs in API Management; posture for Function/Logic Apps comes from Defender CSPM. Not the Defender for Cloud REST API. |
| [[Data Security Posture Management (DSPM)]] | Purview DSPM: **E5 / Purview Suite**. Cloud data stores: **Defender CSPM** | Two similarly-named products: Purview DSPM (data estate — M365/Azure/Fabric/SaaS) vs. Defender for Cloud data-aware security posture (cloud data stores, feeds attack paths). |
| [[Securing Server and Client Endpoints]] | Clients: **per user** (E3/E5). Servers: **per server** (Defender for Servers P1/P2) | Endpoint type → mechanism mapping — Defender for Servers (CWPP) vs. Intune MDM/MAM (client/BYOD) vs. Windows LAPS (local admin passwords) vs. Defender for IoT Enterprise vs. OT editions. |
| [[DevOps Security]] | Connecting repos: **free**. Code-to-cloud attack paths: **Defender CSPM**. Scanning engine: **per active committer** | Microsoft Defender for DevOps — secret scanning, push protection (blocks secrets at push), SAST (CodeQL), SCA, and IaC scanning across GitHub/Azure DevOps, surfaced via PR annotations and centralized into Defender for Cloud's Secure Score. |
| [[External Attack Surface Management (EASM)]] | **Per discovered asset, per day**, on Azure. **Not in E5** | Outside-in discovery of internet-facing assets the org doesn't know it owns — subdomain takeover, cert sprawl, DNS hygiene, shadow IT, post-M&A exposure — and how to defend each category. |
| [[OT and ICS Security]] | OT: **per site**, by site size. Enterprise IoT: **5 devices per E5 user** | Defender for IoT OT edition — passive/agentless sensors, Purdue Model zone/conduit segmentation, locally managed vs. cloud-connected management console. |
| [[Container and Kubernetes Security]] | AKS nodes at **VM price**. Defender for Containers: **per vCore** of the worker nodes | AKS security across build/cluster/network/runtime — Azure RBAC for Kubernetes Authorization vs. native Kubernetes RBAC, Microsoft Entra Workload ID vs. retired AAD Pod Identity, Defender for Containers (detect) vs. Azure Policy for Kubernetes (prevent). |
| [[Defender Cheat Sheet]] | Mix of **per user** (E3/E5) and **per Azure resource**. The plan table above splits them | One line per Defender product and Defender for Cloud plan: what it protects, main job, exam trigger words, look-alike traps. |

### Microsoft Sentinel (per GB, per workspace)

Billed on **GB ingested into each workspace**. Features inside Sentinel are mostly free; the data isn't.

| Service | Cost | Description |
| --- | --- | --- |
| [[Microsoft Sentinel]] | **Per GB ingested, per workspace**. Pay-as-you-go, or commitment tiers from 100 GB/day. Data lake tier is much cheaper. E5 gives 5 MB per user per day | Cloud-native SIEM + SOAR — ingests logs, correlates incidents, automates response. |
| [[Sentinel Workspaces]] | Workspace: **free**. Data: **per GB**, per workspace. Cross-region transfer may cost extra | Log database under Sentinel: one region and one tenant each, 100 workspaces per log query, 20 per scheduled rule, primary vs. secondary, single vs. multiple. |
| [[Sentinel Watchlists]] | Learn's billing page lists **no separate charge** for the feature | Your own reference data in Sentinel (critical servers, VIPs, leavers, trusted IPs) that rules look up. |
| [[Security Operations]] | Defender XDR: **E5**. Sentinel: **per GB per workspace**. Playbooks: per run | SOC architecture — combining SIEM (Sentinel), XDR (Defender), and SOAR (playbooks) via the unified platform, Sentinel workspace topology (single vs. Direct-link/Co-Management/N-Tier + Primary workspace), MITRE ATT&CK coverage across Enterprise/Mobile/ICS. |
| [[Sentinel Analytics Rule Types]] | **No charge per rule**. You pay for the data. Real-time rules need the analytics tier | Scheduled vs. NRT (every minute) vs. Microsoft Security (incidents from other products' alerts) vs. Anomaly (ML baseline) vs. Fusion (multistage correlation); Fusion/Microsoft Security disabled in the Defender portal. |
| [[Playbooks and Automation Rules]] | Automation rules: **free**. Playbooks: **per Logic Apps run** | The three meanings of SOAR "automation" — Sentinel automation rules (triage/routing, free) vs. playbooks (Logic Apps, billed, cross-system action) vs. Defender XDR native AIR/attack disruption — plus IR playbooks as written procedures. |
| [[Sentinel Workbooks, Playbooks and Notebooks]] | Workbooks: **free**. Playbooks: **per run**. Notebooks: **Azure ML or data lake compute** | Workbook = show (Azure Monitor Workbooks), playbook = act (Logic Apps), notebook = analyze (Jupyter/MSTICPy on Azure ML, data lake PySpark). |
| [[Threat Intelligence]] | Matching analytics and the standard connector: **free**. Ingested indicators: **per GB**. Premium Microsoft indicators: paid | Sourcing/operationalizing CTI via STIX objects — Defender TI connector vs. TAXII vs. upload API — and Threat Intelligence (raw indicators) vs. Threat Analytics (curated campaign reports). MDTI converged into Defender XDR/Sentinel Aug 2026. |
| [[STIX and TAXII Connectors]] | Connector: **free**. Indicators: **per GB**. The feed itself may need a paid membership | Sentinel's open-standard TI path — TAXII 2.0/2.1 import (API root + Collection ID, pull) and TAXII 2.1 export (Basic auth/API key); correct answer for consortium CTI sharing. |
| [[Threat Intelligence Platform (TIP) Connector]] | Connector: **free**. Indicators: **per GB**. The third-party TIP has its own licence | Legacy Graph tiIndicators push (app ID + tenant ID + client secret, ThreatIndicators.ReadWrite.OwnedBy, target "Azure Sentinel") — deprecated June 2026; Upload API replaces it. |
| [[Threat Intelligence Management in Sentinel]] | **No extra feature charge**. Indicators billed **per GB**, and re-ingested every 7–10 days | Intel explorer, STIX object creation, ingestion rules (connectors only), relationship builder, TLP, tags, ThreatIntelIndicators table, TAXII 2.1 export. |
| [[Azure Security Logging]] | Activity Log and Office 365 audit into Sentinel: **free**. Everything else: **per GB** ingested, plus long retention | Six core log sources (Activity Log, Resource Logs, VM guest logs, Storage Analytics, network flow logs, Entra ID reports) that feed centralized logging design. |

### Azure usage (per hour, GB, request or instance)

Billed on the **Azure subscription** for what you run or use.

| Service | Cost | Description |
| --- | --- | --- |
| [[Microsoft Security Copilot]] | **Security Compute Units**. E5 includes 400 per month per 1,000 users (max 10,000). Above that: provisioned per hour | Generative-AI SOC assistant embedded in Defender XDR/Sentinel/Entra/Intune/Purview + standalone portal; SCU-billed capacity, promptbooks, and configurable-autonomy agents (Phishing Triage, CA Optimization, Purview DSPM, Vuln Remediation, TI Briefing). |
| [[Securing AI Services (Microsoft Foundry)]] | **Per token** (or provisioned capacity). Private endpoints and CMK extra. Threat protection: Defender for AI Services | Control-by-risk guide for Foundry/Azure OpenAI: Microsoft-managed key by default vs. CMK/BYOK/Managed HSM, disable local auth, Foundry RBAC, private endpoint and managed network, Prompt Shields, approved-model policy, AI-SPM. |
| [[AI and Copilot Security Architecture]] | Mix: Purview **E5**, Agent 365 **per user**, Defender for AI Services **per token**, Security Copilot **per SCU** | AI's dual architectural role — securing AI as a workload (Purview DSPM, Defender for Cloud AI-SPM, Content Safety/Prompt Shields, Entra Agent ID) vs. using AI as a security capability (Microsoft Security Copilot). |
| [[Logic Apps]] | Consumption: **per action run**. Standard: **per hour** of the hosting plan | Serverless low-code workflow engine — the mechanism behind Sentinel playbooks and Defender for Cloud workflow automation; Consumption vs. Standard (VNet). |
| [[Azure Functions]] | Consumption / Flex: **per execution**. Premium: **per hour**, always on | Serverless event-driven code; Microsoft patches the platform, pay per execution (Consumption/Flex); secrets not HSM-backed unless you add Key Vault references; not a container or CDN service. |
| [[Azure App Service]] | **Per hour of the plan's instances**, not per app | PaaS web/API hosting with autoscale + Azure DevOps — lowest-overhead compute vs. Functions (event-driven), Spring Apps, VMSS (IaaS). |
| [[Azure Automation]] | **Per job minute**, with 500 minutes free each month | PowerShell/Python runbooks, Hybrid Runbook Worker for on-prem; not the engine for Defender for Cloud/Sentinel automation (that's Logic Apps). |
| [[Azure Monitor Alerts and Action Groups]] | **Per alert rule** and per notification. Activity log alerts are **free** | Azure Monitor alert rules → action groups (email/SMS, webhook, secure webhook, Logic App, Function, runbook, Event Hub, ITSM); alert processing rules. |
| [[Network Watcher and Lighthouse]] | Network Watcher: **per GB of flow logs** and per test. **Lighthouse: free** | Two unrelated services on one page — Network Watcher's diagnostic tools (IP flow verify, connection monitor, packet capture) and Azure Lighthouse's cross-tenant delegated administration. |
| [[Azure Arc]] | Connecting and inventory: **free**. Machine configuration policy: **per server** (included in Defender for Servers P2) | Projects non-Azure servers/Kubernetes/SQL Server into Azure Resource Manager (outbound-only agent) — the prerequisite that extends Azure Policy, RBAC, Defender for Cloud, and Sentinel to hybrid/multicloud resources. |
| [[Azure Update Manager]] | Azure VMs: **free**. Arc servers: **per server per day**, free with **Defender for Servers P2** | Native Windows+Linux server patching for Azure VMs and Arc machines — no Log Analytics/Automation dependency; successor to retired Automation Update Management (legacy ConfigMgr integration: agent needs WSUS **or** Microsoft Update). |
| [[Security Updates and Patch Management]] | Azure VMs: **free**. Arc servers: **per server**. Clients: **Intune** (E3) | "Evaluate solutions for security updates" — 4-area patch strategy (assess/prioritize/deploy/verify), cloud-native (Update Manager + Arc) vs. traditional (WSUS/ConfigMgr) vs. third-party, CSPM integration, AI patching considerations. |
| [[Azure Stack]] | Azure Local: **per physical core**. Stack Hub: hardware + usage or capacity. Stack Edge: **monthly device fee** | Azure on your own premises: Azure Local (servers run from Azure via Arc), Azure Stack Hub (own Azure, can be fully disconnected), Azure Stack Edge (Microsoft appliance for edge AI). |
| [[Private Link]] | **Per private endpoint per hour + per GB** | Private Endpoint (consumer) vs. Private Link Service (provider) mechanics — private DNS zone resolution, cross-tenant manual approval, per-resource-instance private IP. |
| [[Azure Firewall]] | **Per hour + per GB**. Basic < Standard < Premium | Rule mechanics — NAT (DNAT) vs. network vs. application rules, processing order, SNAT, Firewall Policy, threat intelligence-based filtering. |
| [[Azure Firewall Manager]] | **Free**. Policy used by one firewall: free. Shared policy: **per policy per region** | Central firewall, WAF and DDoS policy; base and local firewall policies; secured virtual hubs. |
| [[Azure Web Application Firewall]] | Part of **Application Gateway WAF_v2** or **Front Door**. Managed rules need Front Door **Premium** | L7 OWASP/bot protection as a policy on Front Door (global) or Application Gateway (regional) — Detection vs. Prevention mode, managed + custom (geo/rate-limit) rules. |
| [[Front Door and Application Gateway]] | Front Door: **monthly base fee + requests + GB**. Application Gateway: **per hour + capacity units** | Global edge (Anycast, CDN, failover) vs. regional VNet-based L7 reverse proxy — both attach the same WAF engine; Front Door Premium adds Private Link origin. |
| [[Azure CDN]] | **Per GB** delivered | Edge caching with inherent DDoS protection for websites/REST APIs; Front Door Standard/Premium is the successor (adds WAF). |
| [[DDoS Protection]] | Infrastructure: **free**. IP Protection: **per public IP**. Network Protection: **fixed monthly fee** (up to 100 IPs) | Infrastructure protection (free, automatic) vs. DDoS Network Protection (VNet-wide, cost protection, Rapid Response) vs. DDoS IP Protection (per-IP, pay-as-you-go). |
| [[Azure Bastion]] | Developer: **free**. Basic / Standard / Premium: **per hour**, even when idle, + data out | Browser/native-client RDP-SSH with no public IP on the target VM — Basic/Standard/Premium/Developer SKUs, contrasted with JIT VM access. |
| [[Azure Load Balancer]] | **Per hour by number of rules + per GB** | Layer 4 TCP/UDP load balancer in the data path: public/internal, Standard (secure by default), Gateway LB for NVA chaining, HA ports, cross-region anycast tier. |
| [[Azure Traffic Manager]] | **Per DNS query + per endpoint health check** | DNS-based global traffic router (Priority/Weighted/Performance/Geographic/Multivalue/Subnet), any protocol, no data path: no WAF, TLS offload or caching. Non-HTTP global and DR failover answer; HTTP + WAF → Front Door. |
| [[VPN Gateway]] | **Per hour by SKU** + data out | Site-to-Site vs. Point-to-Site connectivity; P2S protocol-to-client-OS matrix (OpenVPN = all platforms incl. Android, SSTP = Windows only, IKEv2 = no Android) — a "select Yes/No per statement" exam pattern. |
| [[Azure to AWS Site-to-Site VPN]] | **Both sides bill**: Azure VPN Gateway per hour, AWS per VPN connection, plus data out | Multicloud S2S: Azure VPN Gateway + local network gateway ↔ AWS virtual private gateway/Transit Gateway + customer gateway; active-active BGP, 4 tunnels; nodes use routes, not gateways. |
| [[Azure ExpressRoute]] | **Monthly per circuit** (metered or unlimited data) + gateway per hour + your provider's bill | Private circuit to Microsoft, not encrypted by default; MACsec (Direct only) or IPsec on top. |
| [[Azure Virtual WAN]] | **Per hub per hour** + gateway scale units + GB. Firewall in the hub is extra | Microsoft-managed global transit network; a secured virtual hub is one with a firewall in it; routing intent inspects hub-to-hub traffic. |
| [[Azure Virtual Network Manager]] | **Per managed virtual network per hour** (older managers: per subscription) | Connectivity, security admin rules (checked before NSGs) and routing for many VNets at once. |
| [[Azure Networking Crash Course\|Azure Virtual Network]] | VNets and subnets: **free**. Peering per GB; gateways, public IPs and NAT Gateway billed | VNet basics crash course: subnets, 5 reserved IPs, special subnets, system routes vs. UDRs, peering (non-transitive), VPN/ExpressRoute, NAT Gateway, service vs. private endpoints, DNS, flow logs. |
| [[Virtual Network TAP]] | Public preview. Price not confirmed. You pay for the collector VM | Passive mirroring of VM traffic (headers + payloads) to a collector for PCAP/IDS — vs. SPAN port mirror, packet capture, flow logs, micro-segmentation, sandbox. |
| [[Network Security Architecture]] | Biggest costs: **Azure Firewall**, **DDoS Network Protection**, gateways. NSGs are free | Layered perimeter/topology design — WAF vs. Azure Firewall, DDoS tiers, Firewall Manager for centralized policy, and when a third-party NVA is actually justified over Azure Firewall Premium. |
| [[Securing IaaS and PaaS Services]] | NSG, service endpoints: **free**. Private endpoints per hour. JIT VM access: **Defender for Servers P2** | Deployment model → network control mapping — NSG/Azure Firewall/Bastion/JIT for IaaS vs. Private Link/Service Endpoint/managed identity for PaaS, enforced portfolio-wide via MCSB/Azure Policy. |
| [[API Management and Security]] | **Per hour by tier**; Consumption is **per call**. Private networking needs higher tiers | Azure API Management as the API-layer policy enforcement point — OAuth2/JWT validation vs. subscription keys, throttling/quotas/versioning, vs. WAF's HTTP-payload protection; classic (Consumption/Developer/Basic/Standard/Premium) vs. v2 (Basic v2/Standard v2/Premium v2) tiers, private backends from Standard v2, Premium or Premium v2; full isolation in Premium or Premium v2; Basic v2 has no private networking. |
| [[ACR Tasks]] | **Per second of build CPU**, plus the registry's **daily tier fee**. Private endpoints need registry **Premium** | Builds images inside Azure Container Registry — quick tasks (`az acr build`), source/base-image/timer triggers, multi-step YAML; base image update trigger = automatic OS/framework patch rebuild; agent pools for VNet builds. |
| [[Key Vault]] | Standard / Premium: **per operation** (HSM keys also per key per month). Managed HSM: **per hour per pool**, much dearer | Standard/Premium/Managed HSM tiers (plus Azure Cloud HSM and Payment HSM), Azure RBAC vs. legacy access policies, soft-delete vs. purge protection — the vault mechanism underneath the CMK decision in Data Classification and Protection. |
| [[Key Vault Secrets, Keys and Certificates]] | **Per operation**. Certificate renewals and HSM keys extra. No charge for the vault itself | Every component inside a Key Vault: secrets (opaque, ≤25 KB, no built-in rotation), keys (RSA/EC/oct-HSM, wrap/unwrap, rotation policy, BYOK, secure key release), certificates (policy, DigiCert/GlobalSign auto-renew, exportable), control vs. data plane, data-plane roles, backup limits, Event Grid events. |
| [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] | Microsoft-managed keys: **free**. CMK: **Key Vault charges** | CMK (who owns the key) vs. infrastructure encryption (extra Microsoft layer, usually creation-only) vs. double encryption; per-service where and when; Synapse/Cosmos DB use CMK as layer 2. |
| [[Confidential Computing Enclaves]] | **Per hour of the confidential VM size** | Encryption in use via Intel SGX enclaves (DCsv3, EPC limits, trusted/untrusted partitioning, attestation) vs. confidential VMs (SEV-SNP/TDX, no code change) and other Azure confidential services. |
| [[Azure Storage Security]] | **Per GB + per operation**. Immutability and soft delete: you pay for the extra data kept. Malware scanning: **per GB scanned** | Entra ID over keys, user delegation SAS, immutable storage, soft delete, Defender for Storage malware scanning. |
| [[Azure Storage Redundancy]] | **Per GB**, rising: LRS < ZRS < GRS < GZRS | LRS (1 datacenter) vs. ZRS (3 zones, same region) vs. GRS/GZRS (+ paired region); Recovery Services vault = LRS/ZRS/GRS, default GRS, set before first backup; Cross Region Restore needs GRS. |
| [[Azure SQL Security]] | **Per vCore or DTU**. Masking, row-level security, Always Encrypted: **no extra cost**. Defender for SQL: per instance | Layered Azure SQL protection: row-level security, dynamic masking, Always Encrypted, auditing, Defender for SQL. |
| [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] | **No extra cost** in Azure SQL. Customer-managed keys: Key Vault charges | TDE (service-managed vs. customer-managed/BYOK, revocation/rotation) vs. Ledger (tamper-evidence, Merkle tree, updatable/append-only tables) vs. TDS 8.0 strict encryption (TLS before any TDS data) — three different threats, one database. |
| [[Azure Cosmos DB Security]] | **Per request unit + GB**. 30-day continuous backup and Defender cost extra | Separate control plane and data plane RBAC, private endpoints, continuous backup, Defender (NoSQL API only). |
| [[Azure Synapse Analytics]] | Dedicated pool: **per hour**. Serverless SQL: **per TB scanned**. Spark: per vCore hour | Analytics workspace security per MCSB baseline — managed VNet + DEP, private endpoints, Entra auth, Synapse RBAC (data plane), CMK double encryption at creation, Defender for SQL. |
| [[Azure Event Hubs]] | **Per throughput or processing unit per hour**, plus events in Standard | Real-time streaming platform (Kafka/AMQP) — the pipe to third-party SIEMs via diagnostic settings/continuous export; vs. Event Grid and Service Bus. |
| [[Azure Event Grid]] | **Per operation**, first 100,000 per month free | Push-based pub/sub event routing (BlobCreated, SecretNearExpiry, malware scan results) to Functions/Logic Apps/webhooks; not for streaming. |
| [[Azure Service Bus]] | Basic / Standard: **per operation**. Premium: **per messaging unit per hour** | Enterprise message broker: queues/topics, FIFO sessions, dead-letter, transactions; Premium for private endpoints and CMK. |
| [[Azure IoT Edge]] | Runtime: **free**. You pay for **IoT Hub** and the device | Containerized edge runtime and field gateway (transparent / protocol / identity translation); nested edge for Purdue-layered OT networks. |
| [[IoT Device Authentication and Transport Security]] | **IoT Hub**: per hub by tier and message volume. Provisioning Service: per operation | IoT Hub/DPS device identity — X.509 + TLS 1.2+ (TPM/HSM-backed) vs. PSK/SAS shared keys vs. network-layer encryption; field gateways (IoT Edge) only for legacy devices. |
| [[Azure Sphere]] | **One-off chip price** with updates included. Retiring July 2031 | Secure IoT microcontroller platform (Pluton chip + OS + attestation/update service); source of the seven properties of highly secured devices; retiring 31 July 2031, not for new designs. |
| [[Azure Backup]] | **Per protected instance** (by size) + **backup storage per GB** | The backup service itself: which workload uses which method and vault, Standard vs. Enhanced VM policy, snapshot / vault-standard / vault-archive tiers, operational vs. vaulted blob backup, restore options (Cross Region Restore), ransomware-proof checklist, Azure Policy at scale. |
| [[Recovery Services Vault]] | Vault: **free**. You pay for what's protected and stored. GRS costs more than LRS | Azure Backup storage for VMs, SQL/SAP HANA in VM, Azure Files and on-prem (MARS/MABS/DPM), plus Site Recovery config; soft delete, immutable (locked) vault, MUA, CMK, GRS + Cross Region Restore. Backup vault = Blobs/Disks/PostgreSQL/AKS/Cosmos DB. |
| [[Immutable Vault vs Resource Lock]] | Immutability and resource locks: **free**. Longer retention means more storage to pay for | Immutable vault that nobody can undo once locked vs. a resource lock that an Owner can remove. |
| [[MARS Agent]] | Agent: **free**. Azure Backup protected instance + storage | Microsoft Azure Recovery Services agent — backs up Windows files/folders/volume/system state direct to a Recovery Services vault (no server); 64-bit Windows only, no app consistency, no CMK; passphrase + security PIN + soft delete as ransomware controls. |
| [[Microsoft Azure Backup Server (MABS)]] | Software: **free** with Azure Backup. Protected instance + storage + your own server | DPM-derived app-consistent backup server (SQL/Exchange/SharePoint/Hyper-V/VMware), disk-to-disk-to-Azure via MARS; no tape, no System Center license. |
| [[Azure Site Recovery]] | **Per protected VM per month**, first 31 days free, + replica storage | VM replication + orchestrated failover/failback (DR); recovery plans, test failover; keeps you running, while Backup restores data (ransomware). |
| [[Ransomware Resiliency and BCDR]] | **Azure Backup** and **Site Recovery** charges. Soft delete and MUA have no separate licence | Microsoft's three-phase strategy (Prepare/Limit/Prevent) treating recover-without-paying as the primary goal; backups as an attacker target. |
| [[External Identities (B2B and B2C)]] | **Per monthly active user**, first **50,000 free**. Cross-tenant sync: Entra ID **P1** | B2B collaboration (guest object, any app, on by default) vs. B2B direct connect (no guest object, Teams shared channels only, mutual opt-in + MFA trust) vs. cross-tenant sync (own multi-tenant org) vs. Entra External ID external tenant (customers; Azure AD B2C end-of-sale May 2025). |
| [[Microsoft Entra Domain Services]] | **Per hour**, by SKU, billed on Azure. Not part of P1/P2 | Microsoft-run AD domain in Azure for legacy LDAP, Kerberos and NTLM apps; no Domain Admin, no schema changes. |
| [[GitHub Advanced Security]] | Plan (Team, Enterprise): **per user**. Secret Protection and Code Security: **per active committer per month**, each. Free on public repos | Branch rules, immutable releases, environments, secret and code scanning, Dependabot and the GitHub plans. GHAzDO for Azure Repos. |
| [[Microsoft Incident Response (DART)]] | **Paid engagement** or prepaid retainer. Not in any licence | Microsoft's IR team (formerly DART/CRSP) — reactive and proactive services, and the assess → identify LOB apps → determine recovery ransomware sequence. |

### Free features (no licence, no meter)

Safe picks when the question says **"minimize cost"**.

| Service | Cost | Description |
| --- | --- | --- |
| [[Azure Policy]] | **Free** for Azure resources. Machine configuration on Arc servers: **per server** | Azure Policy drives Secure Score — MCSB initiative (auto-assigned) → policy compliance → recommendations; Deny vs. Audit effects, remediation tasks, custom initiatives. |
| [[Network Security Group]] | **Free**. Flow logs are billed per GB | Rule mechanics — priority, default rules, service tags vs. Application Security Groups, subnet vs. NIC association (cumulative evaluation). |
| [[NSG vs Azure Firewall]] | NSG: **free**. Azure Firewall: **per hour + per GB** | NSG or Azure Firewall: side-by-side table, decision flowchart, hub-and-spoke design with both, route table order, scenario → answer table, self-test. |
| [[Network Security Perimeter]] | No charge listed on Microsoft Learn (see Verification Flag) | One boundary around PaaS services: public access denied by default, inbound and outbound rules, transition and enforced modes. |
| [[Service Endpoint vs Private Endpoint vs Private Link\|Service Endpoints]] | **Free**. Private endpoints: per hour + per GB | Subnet-level backbone route to a PaaS service's public IP (free, VNet only) vs. private endpoints (private IP, on-prem reachable, public access off) vs. Private Link service (provider side); scenario → answer table, service endpoint policies, DNS and VNet-integration traps. |
| [[Azure Resource Graph]] | **Free** | KQL query engine for resource and Defender for Cloud posture data across subscriptions — reporting/automation, not exploit analysis. |
| [[Managed Identities]] | **Free** | Credential-free identity for Azure resources: system-assigned (one resource) vs. user-assigned (shared). |
| [[Workload Identity Federation]] | **Free**. Conditional Access for service principals: Workload Identities Premium | Secretless auth for non-Azure-hosted workloads (Kubernetes pods, CI/CD, other clouds) via federated credentials (issuer/subject/audience) — vs. managed identity (Azure-hosted only) and self-signed certificates (still a stored, exposure-prone credential). |
| [[OAuth 2.0 and OpenID Connect]] | **Free** (open standards) | The four OAuth roles (resource owner authorizes, client requests, authorization server issues tokens, resource server accepts them) and OAuth (authorization) vs. OIDC (authentication) — the exam's role-matching question pattern. |
| [[Microsoft Entra Built-in Roles]] | **Free**. Custom roles: **P1**. Just-in-time activation: **P2** | Least-privilege role selection for tricky, similarly-named Entra roles — Secure Score read/write list (Security/Exchange/SharePoint Administrator), workload-reach traps. |
| [[Identity and Access Management (IAM)]] | Azure RBAC and built-in roles: **free**. Conditional Access **P1**, PIM **P2** | Authorization architecture — Azure RBAC vs. Entra ID roles, managed identity vs. service principal, tenancy and directory objects (app registration vs. enterprise application), AD DS hardening. |
| [[Entra Connect and Cloud Sync]] | Sync tools: **free**. Password writeback and Connect Health: **P1** | Hybrid sync of YOUR workforce from on-prem AD into Entra ID: Connect Sync (server, full features: PTA, device writeback) vs. Cloud Sync (lightweight agents, HA, disconnected forests, recommended); vs. External ID (outsiders). |
| [[Windows LAPS]] | **Free** with Entra ID Free. Deploying the policy by Intune needs **Intune P1** | Unique, rotated local administrator password per device, backed up to Entra ID or AD DS, not both. |
| [[Microsoft Graph]] | **Free** to call. The data behind it needs its own licence (risk data = P2) | Single REST API for Entra ID, Microsoft 365, Intune and Defender XDR — identity lifecycle and SOAR automation, CA/PIM as code; delegated vs. application permissions, managed identity. Not Azure Resource Graph. |
| [[REST APIs and Security Data Flows]] | APIs: **mostly free**. You pay where the data lands (**Sentinel per GB**, Event Hubs per unit) | Map of every SC-100 API: Defender for Cloud REST API (R-L-T-M export), Logs Ingestion API, CCF, Upload API, Streaming API, Management Activity API, Graph, Resource Graph, app connectors. |
| [[Resource Guard]] | No separate charge listed on Microsoft Learn (see Verification Flag). PIM for its approver: **P2** | Multi-User Authorization (MUA) for Azure Backup/Site Recovery — a separately owned resource that blocks destructive backup operations unless a second, JIT-activated permission is held. |
| [[Azure Blueprints]] | **Free**, but deprecated | Deprecated governance-as-code bundle (RBAC + Policy + ARM template + resource group) — migration path to Template Specs (templates) + Deployment Stacks (deny-settings, lifecycle tracking) + Azure Policy (enforcement). |
| [[App Control for Business and AppLocker]] | **Included in Windows**. Managing at scale: Intune (E3) | Windows application allowlisting — App Control for Business (kernel-mode, Win10/Server2016+, ISG reputable-apps, system-wide) vs. AppLocker (user-mode, legacy OS support, per-user/per-group scoping for shared/VDI devices). |
| [[WSUS]] | Role: **free** with Windows Server. You pay for the server and storage | Deprecated-but-supported Windows Server role for internal, approval-gated distribution of Microsoft updates — the catalog under ConfigMgr's SUP and an update source Azure Update Manager can use. |
| [[Trusted Platform Module (TPM)]] | **Part of the device hardware** | Hardware root of trust — Secure Boot vs. Trusted Boot vs. Measured Boot, Device Health Attestation feeding the Conditional Access compliant-device signal, TPM-backed BitLocker/Windows Hello for Business/Credential Guard. |
| [[Securing Active Directory Domain Services (AD DS)]] | Hardening: **free**. Defender for Identity detection: **E5** | On-prem AD hardening as Tier 0 architecture — empty privileged groups, PAWs and tier deny-logon boundaries, DC attack surface reduction (spooler, SMBv1, NTLM, LDAP signing), gMSA/LAPS, Defender for Identity detection. |
| [[AdminSDHolder and SDProp]] | **Built into AD DS**. Detecting abuse: Defender for Identity (**E5**) | The AD DS object/process that enforces ACLs on protected groups hourly — the orphaned `adminCount=1` cleanup problem and its use as a Defender-for-Identity-detected attacker persistence technique. |
| [[Security Scoring Dashboards]] | Secure Scores and Azure Advisor: **free** | Map of which Microsoft score (Secure Score, Advisor, Compliance Manager, Regulatory Compliance) answers which question. |
| [[Secure Score Mechanics]] | **Free** (both scores) | How the two Secure Scores actually calculate — Defender for Cloud's `(max ÷ resources) × healthy` control weighting vs. Microsoft Secure Score's improvement-action points, partial credit, and status effects. |
| [[Secure Score Cheat Sheet]] | **Free** (both scores) | Simplified: Defender for Cloud recommendations (list to fix) vs. Secure Score (number to track); classic Azure-portal score vs. risk-based Cloud Secure Score vs. Microsoft Secure Score (M365/identity); common misconceptions. |

### Guidance and frameworks (nothing to buy)

Reading, planning and assessment. Only the products they recommend cost money.

| Service | Cost | Description |
| --- | --- | --- |
| [[Zero Trust]] | **Free** guidance. The controls need P1/P2, E3/E5 or Azure spend | Strategic principle — verify explicitly, least privilege, assume breach — used to evaluate every security control. |
| [[Cloud Adoption Framework (CAF)]] | **Free** guidance | Microsoft's roadmap for adopting and operating Azure (Strategy, Plan, Ready, Adopt, Govern, Secure, Manage); sequences when/how security and governance are embedded. |
| [[Cloud Adoption Security Review (CASR)]] | **Free** self-assessment. Microsoft-led version is a paid engagement | Checklist-driven review scoring a baseline-secured landing zone against the CAF Secure methodology; self-assessed or Microsoft-led. |
| [[Azure Landing Zones]] | **Free** templates. You pay for what they deploy (firewall, logs, gateways) | Multi-subscription platform + application environment (management groups, subscription vending, network topology) established in CAF's Ready phase. |
| [[Azure Well-Architected Framework (WAF)]] | **Free** guidance and self-assessment | Five pillars + self-assessment for evaluating a single workload's architecture; Security pillar is WAF's SC-100-relevant piece. |
| [[Microsoft Cybersecurity Reference Architectures (MCRA)]] | **Free** download | Microsoft's downloadable capability-to-Zero-Trust reference architecture deck; target-state and gap-analysis tool. |
| [[MCRA Deck Cheat Sheet]] | **Free** download | Everything in the June 2026 MCRA deck and speaker notes not covered elsewhere: PETE, 10 Laws, Open Group ABB mappings, AI shared responsibility, OT/data security architectures, patch plan. |
| [[Microsoft Cloud Security Benchmark (MCSB)]] | **Free**, assessed by free Foundational CSPM | Prescriptive, cross-cloud control framework (Domain → Control → Subcontrol) pre-mapped to CIS/NIST/PCI-DSS; scored via Secure Score. |
| [[Attack Chain Models]] | **Free** public models | Lockheed Martin Cyber Kill Chain (7 linear stages, narrative/comms) vs. MITRE ATT&CK (non-linear tactics/techniques, SOC coverage mapping) — NotPetya walked through both as a worked example. |
| [[Shared Responsibility Model]] | **Free** concept | Customer/Microsoft ownership split across on-prem/IaaS/PaaS/SaaS — data and identity always customer-owned, physical infra always Microsoft-owned once off-prem; foundation for landing zone baseline scoping. |
| [[Security Adoption Framework (SAF)]] | **Free** guidance. Microsoft-led workshops through Unified support | Microsoft's umbrella, role-aware security modernization model — business scenarios, security disciplines, technologies, technical solutions — integrating MCRA, SDL, Zero Trust/CISO workshops, and IR playbooks into one structure. |
| [[CISO Workshop]] | **Free** videos and slides. Microsoft-led delivery through Unified support | SAF's strategy-and-program workshop for CISO/CIO leaders: Part A context, Part B business alignment, Part C security disciplines; self-service videos or Microsoft Unified briefing/two-day workshop. |
| [[Secure Future Initiative (SFI)]] | Microsoft's internal programme. Nothing to buy | Microsoft's internal, multi-year engineering commitment (launched Nov 2023) — six pillars mapped to Zero Trust and NIST CSF; one of the sources MCSB synthesizes. |
| [[Rapid Modernization Plan (RaMP)]] | **Free** guidance. PIM step needs **P2** | Quick-win plans. Zero Trust RaMP: user access, data/compliance/governance, security operations. Privileged access RaMP: emergency accounts, PIM, MFA, then admin workstations. |
| [[Privileged Access Tier Models]] | **Free** model. Implementing it: **P2** and admin workstations | Legacy AD Tier 0/1/2 model vs. the Enterprise Access Model's Control/Management/Data-Workload planes and User/App/Privileged access pathways; Enterprise/Specialized/Privileged device security levels. |
| [[Threat Modeling]] | Microsoft Threat Modeling Tool: **free** | Design-time STRIDE analysis over a data flow diagram, per business-critical app — Microsoft Threat Modeling Tool; layered with OWASP Top 10 for LLM Applications for AI/agent systems; contrasted with runtime attack path analysis. |
| [[Application Security Testing]] | Depends on the tool. GitHub: **per active committer** | SAST vs. DAST vs. IAST vs. RASP vs. fuzzing vs. security regression testing — pick by SDLC stage and testing overhead. |
| [[Full Lifecycle Application Security Strategy]] | **Free** guidance. Tools are licensed separately | WAF Security pillar SDLC strategy — requirements (accepted risk) → design (threat modeling) → dev/test (SAST/DAST) → pipeline → production → maintain/decommission. |
| [[Evaluating Network Security and SSE Solutions]] | Evaluation method. Products: **per user** (Private / Internet Access) | Exam objective walkthrough: who connects to what, ten-question design review, SSE (Internet Access, Microsoft services, Private Access), four cross-tenant controls. |

---

## Common Exam Confusion

| Compare | Who pays for what |
| --- | --- |
| Defender for Endpoint vs. Defender for Servers | Per **user** (E3/E5) vs. per **server** (Azure). E5 never covers servers |
| Defender for Cloud vs. Sentinel | Per **resource** vs. per **GB in a workspace** |
| Defender for Cloud vs. Defender for Cloud **Apps** | Azure bill vs. in **E5** |
| PIM vs. Lifecycle Workflows | **P2** (in E5) vs. **ID Governance** (not in E5) |
| Automation rule vs. playbook | **Free** vs. per Logic Apps run |
| Service endpoint vs. private endpoint | **Free** vs. per hour + per GB |
| DDoS IP Protection vs. Network Protection | Per IP vs. fixed monthly fee. Under 15 IPs, IP Protection is cheaper |
| Azure VM vs. Arc server in Update Manager | **Free** vs. per server |

## Exam Tips

- **"Minimize cost" + already has E5 → configure, don't buy.**
- **"Minimize cost" + Azure network filtering → NSG or service endpoint** if they meet the requirement. Both are free.
- **Not in E5:** Defender for Cloud, Sentinel, ID Governance, Private Access, Priva, Agent 365.

## Keywords

- "Minimize cost", "already licensed", "without purchasing additional licences"
- Per user, per resource, per GB, per workspace, commitment tier
- E3, E5, P1, P2, add-on, pay-as-you-go

## Related Services

- [[Licenses and Tiers]]
- [[Microsoft 365 Licensing]]
- [[Microsoft Defender for Cloud]]
- [[Microsoft Sentinel]]
- [[Defender Cheat Sheet]]
- [[Architecture Decisions]]

## References

- [Defender for Cloud pricing](https://azure.microsoft.com/en-us/pricing/details/defender-for-cloud/) — Microsoft (checked 2026-12-27)
- [Plan costs and understand Microsoft Sentinel pricing](https://learn.microsoft.com/en-us/azure/sentinel/billing) — Microsoft Learn (checked 2026-12-27)
- [Azure Update Manager pricing](https://azure.microsoft.com/en-us/pricing/details/azure-update-management-center/) — Microsoft (checked 2026-12-27)
- [Azure Firewall Manager pricing](https://azure.microsoft.com/en-us/pricing/details/firewall-manager/) — Microsoft (checked 2026-12-27)
- [Azure Virtual Network Manager pricing](https://azure.microsoft.com/en-us/pricing/details/virtual-network-manager/) — Microsoft (checked 2026-12-27)
- [Azure Arc pricing](https://azure.microsoft.com/en-us/pricing/details/azure-arc/core-control-plane/) — Microsoft (checked 2026-12-27)
- [Defender for IoT billing](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/billing) — Microsoft Learn (checked 2026-12-27)
- [Administrative units](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/administrative-units) — Microsoft Learn (checked 2026-12-27)
- Microsoft 365 licence rows follow [[Microsoft 365 Licensing]] and [[Licenses and Tiers]].

## Verification Flag

Only the services in the References list were checked against a pricing page. Re-check these before relying on them:

- **Defender for Cloud units** for Servers, Databases, App Service and Storage accounts: the pricing page now groups plans under one "Defender Workload Unit" and didn't state these units clearly.
- **Defender EASM** (per asset per day): the pricing table didn't load.
- **[[Network Security Perimeter]]** and **[[Resource Guard]]**: Microsoft Learn lists no charge, but doesn't say "free" either.
- **[[Virtual Network TAP]]**: still in preview, no price found.
- **Other Azure usage rows** (networking, compute, storage, messaging, backup): billing units are from general knowledge, not checked one by one.
