---
tags:
  - sc100
type: index
aliases:
  - Changelog
  - Change Log
---

# What's New

Changelog of vault additions and significant updates, newest first. One entry per push to GitHub.

Maintained per the Changelog rule in `CLAUDE.md` — update this page in the same commit as the change it describes.

---

## 2027-01-02

**Added**

- [[CertCrush Course]] — New folder with notes from a full SC-100 video course: reading order, chapter links, and a table of what the video gets wrong.
- [[Answering Design Questions]] — Five steps, ten rules and ten traps for choosing between two good designs.
- [[CertCrush Domain 1 - Best Practices]] — Framework picker, recovery that works, three kinds of attacker, and questions for any AI workload.
- [[CertCrush Domain 2 - Operations, Identity and Compliance]] — Defender XDR or Sentinel, where logs go, how much to automate, hybrid sign-in, and law to proof.
- [[CertCrush Domain 3 - Infrastructure]] — Service models, posture, factories, IoT device life, containers and network reviews.
- [[CertCrush Domain 4 - Applications and Data]] — Safe Copilot rollout, labels, ranking and retiring apps, APIs, and what data to fix first.
- [[CertCrush Cheat Sheet]] — The whole course on one page.
- [[CertCrush Ransomware and Backup]] — Ransomware and recovery in Microsoft's order, with worked examples and a self-test.
- [[CertCrush Infrastructure 1 - Posture and Attack Paths]] — Free or paid posture, which Defender plans to buy, and what to fix first.
- [[CertCrush Infrastructure 2 - Servers and Endpoints]] — Six questions before any product, who owns the device, drift, and LAPS.
- [[CertCrush Infrastructure 3 - Factories and IoT]] — Why office answers fail in a factory, and IoT devices from purchase to bin.
- [[CertCrush Infrastructure 4 - Service Models, Containers and AI]] — Who owns which layer, containers as a supply chain, AKS, and AI services.
- [[CertCrush Infrastructure 5 - Network Review]] — Four questions for any network design, and why SSE.
- [[CertCrush Ten Traps - Worked Examples]] — Ten ways to lose a point, each with the options explained.
- [[CertCrush Ten Rules - Worked Examples]] — Ten tie-breakers, when each one stops, and a full walk-through.
- [[Exam MCQ Sets]] — New folder with three practice exams: how to use them, timing and scoring.
- [[MCQ Set 1]] — 45 original questions with explained answers. Case study: a ferry company.
- [[MCQ Set 2]] — 45 original questions with explained answers. Case study: a game studio, at the end.
- [[MCQ Set 3]] — 45 original questions with explained answers. Case study: a pension company.

**Updated**

- [[Purview Audit]] — Corrected: seeing which mail was accessed is in Audit **Standard**, not only Premium.
- [[Corrected Facts]] — New Purview Audit row.
- [[Entra Connect and Cloud Sync]] — Who can still sign in when on-premises is down.
- [[OT and ICS Security]] — Working order, vendor access, and three lists to agree before an incident.
- [[IoT Device Authentication and Transport Security]] — Life of a device, from buying to retiring.
- [[Full Lifecycle Application Security Strategy]] — Ranking apps, retiring an app, and dangling DNS records.
- [[Threat Modeling]] — When to model again, and what the result should be.
- [[API Management and Security]] — Rate limit vs. quota.
- [[Compliance and Privacy]] — Residency vs. sovereignty, and from a law to a proof.
- [[Order Questions Cheat Sheet]] — Three new orders: Copilot rollout, retiring an app, retiring an IoT device.
- [[Architecture Decisions]] — Hybrid sign-in, residency vs. sovereignty, and rate limit vs. quota.
- [[Study Plan]] and [[Infrastructure Topics]] — Links to the new infrastructure notes, and to the practice exams for the two mocks.
- [[Case Studies]], [[MCQ Practice]] and [[Exam Objectives]] — Links to the practice exams.

## 2027-01-01

**Added**

- [[MCQ Practice]] — 45 original exam-level questions in five parts, with answers that open and close with a click.
- [[Infrastructure Topics]] — Tick list of every infrastructure topic with a link and one fact each, plus backup and practice links.
- [[Free vs Premium]] — One line per service: what is free, what is paid, and the words that mean "pay". Covers Azure, Entra, Defender, Purview and GitHub.
- [[NSG vs Azure Firewall]] — When to use which, when to use both, and when neither: side-by-side table, flowchart, hub-and-spoke design, setup order, scenarios and a self-test.
- [[Immutable Vault vs Resource Lock]] — Two things called "lock", side by side: who can undo each one, a decision flowchart, the order of steps for both, for Resource Guard and for blob storage, fake options and a self-test.
- [[Case Study 8 - Marlowe Smart Metering]] and [[Case Study 8 - Answer Key]] — New practice case on web apps, containers, IoT devices, client and server endpoints, AI services, GitHub and backup order.
- [[Defender for Cloud vs Defender for Endpoint]] — Everything each product can do, where they meet on servers, which one protects SQL (every scenario, including SQL on a server), which one filters web traffic, and a self-test.

**Updated**

- [[Service Endpoint vs Private Endpoint vs Private Link]] — New sections: app subnet and database subnet, and what to pick when both "private endpoint" and "Private Link" are options.
- [[Ransomware Resiliency and BCDR]] — Rewritten in plain language: the attack story, three phases, restore order, a control picker, what to do during and after an attack, six orders and twelve questions.
- [[GitHub Advanced Security]] — Now covers all of GitHub's security: protecting branches and releases, code owners, environments, pipeline hardening, and the Free, Pro, Team and Enterprise plans compared. Verification flag cleared.
- [[GitHub Advanced Security]] — New section on **Dependabot**: how it finds risky NuGet, pip and npm packages, and alerts vs. security updates vs. version updates vs. dependency review.
- [[DevOps Security]], [[Application Security Testing]], [[Architecture Decisions]] — Dependabot named as GitHub's package check.
- **Every study note** now has a one-look box at the top with an **Exam trap** line. Notes that had no box got a full one.
- **Top boxes** — 23 thin ones now hold more key facts, and two long ones are shorter.
- [[Network Security Group]], [[Azure Firewall]], [[Network Security Architecture]], [[Securing IaaS and PaaS Services]] and [[Azure Networking Crash Course]] — Now point to one full NSG and firewall comparison.
- [[Order Questions Cheat Sheet]] — New row for sending traffic through Azure Firewall. Three new lists (immutable vault, Resource Guard, GitHub), three new drills, and three more orders that feel wrong.
- [[Case Studies]] — Link to the question page.
- [[Study Plan]] — New three-week plan: infrastructure first, then ransomware by scenarios, then two timed mocks.
- [[Azure Backup]] — Corrected the restore order, added vaulted backup for Cosmos DB and Data Lake Storage, and updated soft delete. Verification flag cleared.
- [[Recovery Services Vault]] and [[Resource Guard]] — Soft delete is always on now, immutability covers vaulted backups only, and it can't be locked at creation.
- [[Network Security Group]] and [[Securing IaaS and PaaS Services]] — Corrected: an NSG is stateful, and its diagram now shows the right order (inbound: subnet then NIC, outbound: NIC then subnet).
- [[Microsoft Incident Response (DART)]] — The one exception to "don't turn it off": known good domain controllers.
- [[Case Study 1 - Halcyon Freight]] and its key — Recovery order now matches Microsoft's, and the resource lock explanation is clearer.
- [[Corrected Facts]] — New rows for backup, NSG and GitHub.
- [[Architecture Decisions]], [[services|Services]], [[Services and Cost]], [[Licenses and Tiers]] — Rows for the new and changed notes.
- `CLAUDE.md` — Shorter, without repeated rules. Adds the top-box rule and the exam and privacy rules.

## 2026-12-29

**Updated**

- [[Azure Web Application Firewall]] — New section on DRS vs. CRS: what each one is, a when-to-use-what table, version support dates, paranoia levels and how to move from CRS to DRS. Added the HTTP DDoS rule set, which runs before custom rules.
- [[Front Door and Application Gateway]] — Notes that CRS is Application Gateway only.
- [[Architecture Decisions]] — DRS or CRS decision tree, and the corrected WAF evaluation order.

## 2026-12-28

**Added**

- [[Order Questions Cheat Sheet]] — How to answer "in sequence" (Build list) questions: a five-step method, how to spot fake options, a table that maps the wording to the right list, eleven lists to memorize (six are ransomware), orders that go against instinct, three worked examples and twelve drills with answers.
- [[Sentinel Watchlists]] — What a watchlist is, with a worked example, the four uses (enrich, allowlist, focus, business data), three query patterns, templates, limits, how it behaves with several workspaces, and how it differs from threat intelligence, custom tables and automation rules.

**Updated**

- [[Purview]] — New cheat sheet (is it Purview, which solution, prerequisites and numbers, swapped pairs) and a page list. Removed sections that repeated the same facts.
- [[Microsoft Sentinel]] — New cheat sheet: pipeline, which piece, rule types, several workspaces, roles, log tiers, numbers.
- [[Microsoft Defender]] — New cheat sheet: product by what's protected, Defender for Cloud plan picker, Plan 1 vs. Plan 2, what isn't Defender, swapped names. Replaces the old product map.
- [[Global Secure Access]] — SSE cheat sheet moved to the top and extended: SSE, ZTNA, SWG, CASB and SASE in plain words, VPN vs. Private Access vs. Application Proxy vs. Bastion, and the steps to retire a VPN.
- [[Microsoft Entra Application Proxy]] — New cheat sheet. [[VPN Gateway]] and [[Evaluating Network Security and SSE Solutions]] point to the comparison.
- [[Identity Protection]] — New plain-language section on sign-in risk and user risk: bank card comparison, one attack story, how one feeds the other, detection table, policy setup, guests and apps. Dropped the outdated "malware-linked IP" detection and added the current **Require risk remediation** control.
- [[Sentinel Workspaces]] — New section on four requirements and their tools: cross-workspace KQL (correlate), Azure Lighthouse (delegate), workspace manager (distribute), watchlist (enrich), including what replaces workspace manager in the Defender portal.
- [[Exam Objectives]] — Now the full syllabus in Microsoft's exact wording (81 objectives, October 21, 2026 version), with every note in the vault linked to an objective.
- [[Azure Services Index]] — `Azure Technologies` is now split into ten subfolders, and the index follows them. The Purview pages, including [[Sensitivity Labels]], [[Microsoft Purview Message Encryption]], [[Double Key Encryption (DKE)]] and [[Microsoft 365 Customer Key]] from `05 Data`, share one folder.
- [[Licenses and Tiers]] — Moved to `Cheat Sheets`.
- [[Corrected Facts]] — Rows for the risk detection, the ID Protection risk policies and workspace manager.
- [[Architecture Decisions]], [[services|Services]], [[Services and Cost]] — Rows for watchlists, the multi-workspace tools and the two risk types.

## 2026-12-27

**Added**

- [[Sentinel Workspaces]] — What a workspace does in plain words, limits (100 per log query, 20 per scheduled rule), region and move rules, cross-workspace queries, primary vs. secondary, and when one workspace isn't enough.
- [[Services and Cost]] — Every entry from [[services|Services]] with a cost column (E3/E5, P1/P2, per resource, per GB, free), grouped by how you pay. Includes what each Defender for Cloud plan is billed on (per resource, not per workspace) and what a Sentinel workspace costs.

**Updated**

- [[services|Services]], [[Licenses and Tiers]], [[Microsoft Sentinel]], [[00 Home]] — Link to [[Services and Cost]]. The Sentinel note now says ingestion is billed per workspace.
- [[Microsoft Sentinel]], [[Security Operations]], [[Architecture Decisions]], [[Azure Security Logging]], [[Network Watcher and Lighthouse]] — Link to [[Sentinel Workspaces]]; the decision sheet gets a "how many workspaces?" row.

## 2026-12-25

**Added**

- [[Licenses and Tiers]] — Simple one-page licence and tier reference: Microsoft 365 bundles (E3, E5, add-ons, Office 365 E5, EMS E5, Business Premium, E7) with what each has and lacks; P1 vs. P2 for Entra ID, Defender for Endpoint and Defender for Office 365; a "not in E5" trap table; Azure tiers for Foundational vs. Defender CSPM, Defender for Servers, Azure Firewall Basic/Standard/Premium (checked on Learn), Front Door, Application Gateway, DDoS, Key Vault, Bastion, API Management, Container Registry and Sentinel log tiers.

**Updated**

- [[Microsoft 365 Licensing]], [[Security Posture Assessments]], [[Azure Firewall]], [[Microsoft Defender for Cloud]], [[Network Security Architecture]], [[Architecture Decisions]], [[00 Home]] — Link to the new page.

## 2026-12-21

**Updated**

- [[Threat Intelligence]] — Rewritten in plain language: one attack story from start to finish, a table of 21 acronyms, a "which way in?" table and an "if the question says" table. New section explains what an ISAC is, how to connect one to Sentinel, and how it differs from a TIP, CERT and MISA.
- [[STIX and TAXII Connectors]], [[Threat Intelligence Platform (TIP) Connector]], [[Threat Intelligence Management in Sentinel]], [[Defender for Cloud Threat Intelligence Reports]] — Added a summary box and an "In plain words" section, plus short hooks under the harder parts of the first three. The full consortium scenario now lives only in the STIX and TAXII note.
- [[Case Study 5 - Answer Key]] — Question 6 says what an ISAC is.

## 2026-12-18

**Added**

- [[Case Study 4 - Kestrel Precision Components]] / [[Case Study 4 - Answer Key]] — Manufacturer. 11 questions on Microsoft's three ransomware phases, Defender for IoT OT sensors, Purdue segmentation, Windows LAPS backup directory, controlled folder access and tamper protection, co-management vs. tenant attach, Update Manager with Arc, Servers Plan 2, Exposure Management vs. Defender CSPM attack paths, Microsoft Incident Response, E5 licensing limits.
- [[Case Study 5 - Lindqvist Retail Group]] / [[Case Study 5 - Answer Key]] — Retailer with a separate subsidiary tenant. 11 questions on Sentinel workspace design (region + tenant), MSSP access with Lighthouse eligible authorizations, Defender portal onboarding (Fusion off, playbooks on incidents only), NRT and TI map rules, TAXII vs. Upload API, data lake tier for firewall logs, playbook triggers and managed identity, Responder + Playbook Operator, E5 and Servers Plan 2 data benefits.
- [[Case Study 6 - Pellucid Insurance]] / [[Case Study 6 - Answer Key]] — Insurer after a merger. 10 questions on cross-tenant sync settings and MFA trust, AD FS to PHS with staged rollout, PIM with authentication context and phishing-resistant strength, dynamic and restricted management administrative units, Lifecycle Workflows, entitlement management for partners, External ID vs. B2C, Workload ID Premium, access reviews of Azure roles.
- [[Case Study 7 - Orrery Biotherapeutics]] / [[Case Study 7 - Answer Key]] — Biotech. 10 questions on DKE vs. Customer Key vs. BYOK, DKE trade-offs, endpoint DLP, Preservation Lock vs. regulatory records, Always Encrypted with secure enclaves, ledger tables, Managed HSM vs. Key Vault Premium vs. Cloud HSM, Defender for Storage malware scanning, Purview Data Map vs. Defender CSPM vs. scanner, confidential computing.
- [[Azure Policy Scope]] — Plain-language guide to choosing where to assign a policy: the management group tree, three-question method, wording-to-scope shortcut table, seven worked stems, ten exam traps, exclusion vs. exemption.

**Updated**

- [[Case Studies]] — Index lists cases 4–7. New answer keys explain every option with "why it looks right" and "why it's wrong" columns.
- [[Frameworks Cheat Sheet]] — New *Exam Traps: Which Framework?* section: scope ladder, 16 stem drills with the tempting wrong answer, and six trap patterns.
- [[Purview Data Loss Prevention]] — New *Block with Override* section: the five-step user flow (attempt → policy tip → justification → override → proceed), override options, choosing the action from requirement wording, and traps.
- [[Case Study 2 - Answer Key]] — Questions 4, 11 and 12 now point to the new policy scope page, the DLP override section and the framework drills.
- [[Azure Policy]] · [[Azure Landing Zones]] · [[06 Governance]] · [[Architecture Decisions]] — Link to [[Azure Policy Scope]].
- [[Study Plan]] — Cases 4–7 scheduled in weeks 4–6.
- [[Private Link]] — New *Private Name Resolution (Plain Words)* section: why a private endpoint still resolves the public IP, the `privatelink` alias chain, the five-step fix checklist (zone, A record, VNet link, forward to 168.63.129.16, on-prem forwarder to DNS Private Resolver) and eight exam traps.
- [[Service Endpoint vs Private Endpoint vs Private Link]] · [[Architecture Decisions]] — "Still resolves the public IP" now answers *private name resolution* and links to the walkthrough.

## 2026-12-16

**Added**

- [[GitHub Labs]] — Index for the 12 official SC-100 GitHub labs, rewritten as exam questions. Explains the four tabs on the msfthub SC-100 page and that the GitHub items are labs, not case studies. Links the four Microsoft Learn interactive case studies.
- [[Lab 01 - Compliance Assessment]] — Compliance Manager vs. Defender for Cloud regulatory compliance vs. Azure Policy, per-assessment Assessor access, compliance score.
- [[Lab 02 - Configure Entra ID]] — User consent for verified publishers + low-impact permissions, admin consent workflow, custom authentication strength vs. authentication methods policy.
- [[Lab 03 - Conditional Access]] — Trusted named location, block-outside-trusted policy, report-only and pilot rollout, CAE strict location, authentication strength rules.
- [[Lab 04 - Cross-tenant Synchronization]] — Cross-tenant sync vs. B2B invite, source vs. target settings, external collaboration domain allow list, P1 licensing.
- [[Lab 05 - Security Operations Center]] — Sentinel Reader/Responder/Contributor, resource-group scope, resource-context and table-level RBAC, Playbook Operator, workbooks.
- [[Lab 06 - Shadow IT]] — MDE + Defender for Cloud Apps discovery, blocking requirements (Enforce app access, network protection), app discovery policies, Monitored tag.
- [[Lab 07 - Data Classification Framework]] — Custom SIT vs. EDM vs. trainable classifier vs. fingerprinting, event-based retention, auto-apply licensing.
- [[Lab 08 - Retention Policies]] — Retention policy vs. label, principles of retention, retain-then-delete vs. deletion-only labels, records, Security & Compliance PowerShell.
- [[Lab 09 - Managing External Attack Surface]] — Defender EASM discovery, asset states, data connection to Log Analytics for Sentinel.
- [[Lab 10 - Secure Infrastructure]] — Arc + Defender for Servers for on-prem, AMA + DCR, adding NIST SP 800-53, Plan 1 vs. Plan 2.
- [[Lab 11 - Security Posture Management]] — Defender XDR Unified RBAC custom roles, workload activation, Secure Score action statuses.
- [[Lab 12 - Endpoint Security]] — Intune security baselines, macOS antivirus and FileVault, compliance vs. configuration, security settings management.
- [[Azure to AWS Site-to-Site VPN]] — Multicloud S2S: Azure ↔ AWS component map, Azure→AWS→Azure build order, active-active BGP with 4 tunnels, where EKS/AKS nodes fit (routes, not gateways), VPN vs. ExpressRoute + Direct Connect vs. Defender for Cloud connector.
- [[ACR Tasks]] — Azure Container Registry Tasks: quick, source, base image and timer triggers, multi-step YAML, continuous patching (Copa), agent pools and the network bypass change, comparisons with GitHub Actions/Pipelines, Defender for Containers, webhooks and `az acr import`.
- [[Case Studies]] — New folder of exam-style case studies. The index covers the real exam format, a questions-first reading method, words that rule out options, and a score log.
- [[Case Study 1 - Halcyon Freight]] / [[Case Study 1 - Answer Key]] — Logistics firm. 11 questions on ransomware-proof backup (immutable vault, MUA, Cross Region Restore), Tier 0 hardening, Defender for Identity, PIM licensing, emergency access, Sentinel ingestion via AMA, Defender XDR correlation, B2B cross-tenant trust.
- [[Case Study 2 - Meridian Health Partners]] / [[Case Study 2 - Answer Key]] — Healthcare provider. 13 questions on CAF methodologies, landing zones and subscription vending, Allowed locations scope, Azure Firewall Premium and Bastion, private endpoint and managed identity, Entra Private Access and its licensing, HIPAA compliance tools, DLP, WAF vs. CASR, Front Door WAF.
- [[Case Study 3 - Varenne Capital]] / [[Case Study 3 - Answer Key]] — Investment firm. 12 questions on Defender CSPM across AWS and Google Cloud, Defender for Containers and Servers, GHAS push protection, DevOps connectors, workload identity federation, API Management and Defender for APIs, Prompt Shields, Copilot oversharing, Insider Risk Management, RaMP, shadow AI, tenant restrictions v2.
- [[Azure Backup]] — The backup service in its own note: what protects what, tiers, operational vs. vaulted backup, Standard vs. Enhanced VM policy, restore options, ransomware-proof checklist, management at scale, comparisons.
- [[Entitlement Management]] — Own note: catalogs, resources, policies (who can request, up to three approval stages, expiry), connected organizations and the external user lifecycle (blocked, deleted after 30 days), separation of duties, delegation roles, P2 vs. ID Governance features, comparisons with PIM, dynamic groups and access reviews.
- [[Lifecycle Workflows]] — Identity lifecycle management end to end: HR and API-driven inbound provisioning, workflow triggers, all 16 templates, key joiner/mover/leaver tasks, reference designs (TAP before day one, revoke tokens on the last day), ID Governance licensing trap for E5 tenants.

**Updated**

- [[DevOps Security]], [[Container and Kubernetes Security]], [[Managed Identities]] — Container Registry Tasks mentions now link to [[ACR Tasks]].
- [[Case Studies]] — Links the four Microsoft Learn interactive case studies and [[GitHub Labs]].
- [[00 Home]], [[Study Plan]] — Links to [[GitHub Labs]].
- [[Architecture Decisions]] — Decision rows from the labs: app consent, authentication strength vs. methods policy, cross-tenant sync, Sentinel log-scoped RBAC, event-based and retain-then-delete retention, Unified RBAC delegation.
- [[Purview Compliance Manager]], [[Authentication Methods and Strengths]], [[Conditional Access]], [[External Identities (B2B and B2C)]], [[Microsoft Sentinel]], [[SaaS Application Discovery and Control]], [[Data Classification and Protection]], [[Compliance and Privacy]], [[External Attack Surface Management (EASM)]], [[Azure Arc]], [[Secure Score Mechanics]], [[Intune]] — Each links to its practice lab.
- [[VPN Gateway]], [[Azure ExpressRoute]], [[Azure Arc]], [[Azure Virtual WAN]] — AWS connectivity callout, local vs. customer gateway comparison, links to [[Azure to AWS Site-to-Site VPN]].
- [[Microsoft 365 Licensing]] — Full capability matrix by area (identity, endpoints, email, SaaS, information protection, lifecycle, eDiscovery and audit, SecOps and AI) with the cheapest fix on E3. P1 vs. P2 tables for Entra ID, Defender for Endpoint, Defender for Office 365, Intune, AIP and Defender for Servers. A bundle table that includes E7. Five exam-trap sections (E5 already has it, E5 isn't enough, E3 already has it, narrowest E3 purchase, wording and old names). July 2026 packaging changes. Verification flag.
- [[Recovery Services Vault]] — "Azure Backup" alias moved to the new note; links added.
- [[Resource Guard]], [[Ransomware Resiliency and BCDR]], [[MARS Agent]], [[Microsoft Azure Backup Server (MABS)]], [[Azure Site Recovery]] — Linked to [[Azure Backup]].
- [[Study Plan]] — Timed case studies added to weeks 2, 3 and 6.
- [[Microsoft Entra ID Governance]] — Entitlement management and lifecycle workflow aliases moved to the new notes; links added.
- [[Entra ID]], [[PIM]], [[Securing Privileged Access]], [[External Identities (B2B and B2C)]], [[Identity and Access Management (IAM)]], [[02 Identity]], [[Microsoft 365 Licensing]] — Links now point to the new notes.
- [[services]], [[Architecture Decisions]], [[00 Home]] — Rows and links for the new notes, including entitlement management and lifecycle decisions.

## 2026-12-08

**Added**

- [[MCRA Deck Cheat Sheet]] — Everything from the June 2026 MCRA deck and its speaker notes that the vault didn't have: plain-language MCRA and CISO Workshop explainers, SAF workshops (SCAP, ESA, ADS 1–6), two broken assumptions, four Zero Trust principles (business enablement, assume compromise), left/right of bang, 10 Laws, Immutable Laws, Zero Trust Commandments, antipatterns, attacker prices, PETE, prevalent/proven/potential, ransomware order, incident vs. compromise vs. breach, Open Group capabilities and ABB→product mappings, role duties, five GenAI traits, AI shared responsibility (June 2026), early AI initiatives, VPN retirement, network segmentation journey, MTTR, Data Security and OT reference architectures, CNAPP, patch plan, DevSecOps MVP.
- [[CISO Workshop]] — What it is in plain words, audience (CISO/CIO), Parts A/B/C, delivery options (self-service, CISO Briefing, two-day workshop), vs. MCRA, SAF, SCAP, CAF.
- [[Microsoft Agent 365]] — Control plane for AI agents: four pillars, Agent Registry, which product delivers each capability (Entra, Purview, Defender, admin center), licensing (per user, E7, standalone), where it appears in MCRA, vs. Agent ID and Security Copilot.
- [[GitHub Advanced Security]] — Every feature by product (Secret Protection, Code Security, free tier), GHAzDO packaging and billing, lifecycle placement, Defender for Cloud integration, verb-based exam tips.

**Updated**

- [[Microsoft Cybersecurity Reference Architectures (MCRA)]] — Plain-language explanation, June 2026 changes, ADS/SCAP/ESA placement, links to the new notes.
- [[Security Adoption Framework (SAF)]], [[Microsoft Cloud Security Benchmark (MCSB)]], [[Frameworks Cheat Sheet]] — CISO Workshop mentions now link to the new note.
- [[AI and Copilot Security Architecture]] — Agent 365 described and licensing wording aligned to the service description (E7 or standalone; E5 recommended prerequisite).
- [[Microsoft Entra Agent ID]], [[DevOps Security]], [[Pluralsight SC-100 Course Lessons]] — Linked to the Agent 365 and GHAS notes.
- [[services]], [[Architecture Decisions]] — New rows for the four notes.

## 2026-12-06

**Added**

- [[Privileged Account Hardening]] — How to secure an admin account, layer by layer: dedicated cloud-only account, phishing-resistant MFA, eligible roles and Microsoft's numbers (<5 GAs, <10 privileged assignments), every PIM activation gate and why authentication context beats plain MFA (two-policy pattern, reauth every time), PAW, PIM security alerts, access reviews, emergency access rules, staged rollout.
- [[Key Vault Secrets, Keys and Certificates]] — What's inside a vault and what each part does: the vault resource, secrets, keys (types, operations, envelope encryption, rotation policy, BYOK, secure key release), certificates (key + secret + policy, issuers, auto-renew, exportable), control vs. data plane, all data-plane roles, backup limits, Event Grid events, which object for which scenario.
- [[Microsoft Graph]] — Single API for Entra ID, Microsoft 365, Intune and Defender XDR, explained for automation: common jobs (joiner/leaver, playbook disable and revoke, CA as code, incidents), securing Graph access (delegated vs. application, managed identity, consent, activity logs), vs. Azure Resource Graph and ARM.
- [[Defender for Cloud Alerts]] — Where alerts come from, severity, Take action tab, security incidents, suppression rules, email notification throttling, sample alerts, 90-day retention, routing to the Defender portal, Sentinel (tenant-based connector) and Event Hubs; alert vs. recommendation vs. incident.
- [[Defender Cheat Sheet]] — Every Defender product and Defender for Cloud plan in one table each: what it protects, main job, exam trigger words; look-alike traps, question → answer table, licensing in one line.
- [[REST APIs and Security Data Flows]] — Every REST API SC-100 uses to move security data: the six-way "Defender + API" name trap, a data-flow map, Defender for Cloud REST API (R-L-T-M), data in (Logs Ingestion API, CCF, Upload API), data out (Streaming API, Event Hubs, Management Activity API), Graph, Resource Graph, app connectors, protecting your own APIs, memory hooks.
- [[REST API Cheat Sheet]] — One-page "if the question says… answer…" tables, continuous export portal vs. Policy vs. REST API grid, decision tree, five traps, ten self-test questions.
- [[Defender for APIs]] — Defender for Cloud plan that detects OWASP API Top 10 attacks on APIs in API Management; onboarding, limits (REST only, no self-hosted gateway or workspaces), vs. Defender CSPM API posture, WAF and the Defender for Cloud REST API.
- [[Microsoft Entra Application Proxy]] — Formerly Azure AD Application Proxy: publish on-prem web apps without a VPN; outbound connector, Entra pre-authentication vs. Passthrough, KCD/header SSO, vs. Private Access, VPN, App Gateway + WAF and AD FS WAP.
- [[Azure Stack]] — The family explained: Azure Local (formerly Azure Stack HCI), Azure Stack Hub (own Azure, fully disconnected, AD FS) and Azure Stack Edge; security model (secure by default, PEP/JEA), vs. Azure Arc and Azure Policy allowed locations.
- [[Attack Simulation Training]] — Defender for Office 365 Plan 2 phishing simulations step by step: techniques (incl. OAuth Consent Grant), payloads, training, automations, metrics (report rate); advanced delivery for third-party simulators and SecOps mailboxes; which test fits (pen test rules, DDoS partners, attack paths, tabletop).
- [[Azure Sphere]] — Secure IoT MCU platform and the seven properties of highly secured devices; retiring 31 July 2031 (chip end of life July 2026); vs. Defender for IoT, IoT Edge, TPM.
- [[Azure Networking Crash Course]] — VNet and subnet basics with an office-building memory hook: CIDR and the 5 reserved IPs, special subnets, flat-by-default traffic, system routes vs. UDRs (longest prefix, then UDR-BGP-System), peering and hub-and-spoke diagrams, VPN vs. ExpressRoute, inbound/outbound internet (private subnets by default since 31 March 2026), service vs. private endpoints, DNS, flow logs, one packet's journey.
- [[Service Endpoint vs Private Endpoint vs Private Link]] — When each is the exam answer: shop-analogy hook, side-by-side table, decision flowchart, 16-row scenario → answer table (on-prem, disable public access, exfiltration, partners in other tenants, DNS failures, AMPLS, Front Door, managed private endpoints), service endpoint policies, network policies for private endpoints, and look-alike traps (App Service VNet integration, trusted services, 0.0.0.0/0 UDR).
- [[Conditional Access Policy Components]] — "Who, What, Where, Then, While" hook; every assignment, condition (incl. filter for devices, device code flow), grant and session control (incl. token protection), evaluation flowchart, licensing table, wording → component table; approved client app retired June 2026.
- [[Conditional Access Design and Deployment]] — Zero Trust persona design vs. targeted, 12-policy baseline, security defaults vs. per-user MFA vs. CA vs. Microsoft-managed policies vs. mandatory Azure MFA (phases 1–2), break-glass rules, report-only → What If → pilot rollout, Zero Trust validation checklist.
- [[Continuous Access Evaluation]] — Critical events, claims challenge sequence, 28-hour tokens, strict location enforcement, Universal CAE; vs. sign-in frequency, token protection, revoke sessions.
- [[Authentication Context]] — Step-up inside apps (SharePoint via sensitivity labels, PIM activation, Defender for Cloud Apps) and Protected Actions; vs. authentication strength.

**Updated**

- [[PIM]] — Links to the new admin-hardening note from the role settings and Related sections.
- [[Key Vault]] — Links to the new components note.
- [[Architecture Decisions]] — New trees: which Defender product, Defender for Cloud alert handling, automating Entra ID / Microsoft 365 with Graph, Key Vault secret vs. key vs. certificate, securing a privileged account.
- [[Microsoft Defender]] — Links to the new Defender Cheat Sheet.
- [[Azure Resource Graph]] — Comparison row: Resource Graph vs. Microsoft Graph.
- [[SaaS Application Discovery and Control]] — Corrected: app connectors use the app's API out of band (files at rest, governance); real-time session control is Conditional Access App Control. New section, fixed decision chart, file policies retiring 6 Jan 2027.
- [[Defender for Cloud REST API]] — Summary box with the R-L-T-M hook; Defender for APIs name-trap comparison.
- [[API Management and Security]] — APIM vs. Defender for APIs (enforce vs. detect).
- [[Cloud Workload Protection (CWPP)]] — Defender for APIs scope vs. Defender CSPM API posture.
- [[Azure Security Logging]] — HTTP Data Collector API support ended 14 Sept 2026; use the Logs Ingestion API.
- [[Microsoft Sentinel]] — Logs Ingestion API vs. Codeless Connector Framework when no connector exists.
- [[Architecture Decisions]] — New decision tree: which API or data path; app connector line in the Defender for Cloud Apps tree.
- [[Corrected Facts]] — App connector correction; Data Collector API, legacy Graph alerts API and file policy retirements.
- [[Study Plan]] — REST API Cheat Sheet drill in week 5.
- [[Identity Protection]] — New Leaked Credentials Detection section: how it works, PHS (not PTA) as the prerequisite and PHS alongside PTA/AD FS, prerequisites table (licence, MFA/SSPR registration, password writeback, on-premises password change setting), set-up steps, vs. Entra Password Protection and Defender for Identity.
- [[Entra Connect and Cloud Sync]] — Turn on PHS alongside PTA or AD FS for leaked credential detection.
- [[Architecture Decisions]] — Leaked credentials for synced users, added to the Entra ID Protection vs. Defender for Identity tree.
- [[Architecture Decisions]] — New trees: remote access to an on-prem app (App Proxy vs. Private Access vs. WAF), and hybrid (Arc vs. Azure Local vs. Azure Stack Hub vs. Stack Edge); two top-table rows.
- [[Global Secure Access]], [[Evaluating Network Security and SSE Solutions]], [[Zero Trust]], [[SCEP Certificate Infrastructure]], [[Entra ID]], [[Microsoft Entra Domain Services]], [[Identity as the Security Perimeter]] — Application Proxy mentions now link to the new note.
- [[Azure Arc]], [[Azure Landing Zones]], [[Azure IoT Edge]] — Azure Local / Azure Stack mentions now link to the new note.
- [[Azure Landing Zones]] — Flowchart of the management group → subscription → resource group → resource hierarchy, with a memory hook and the one-parent rule.
- [[Conditional Access]] — Now a hub: "start here" map table and signal → policy → session → CAE diagram linking the four new Conditional Access notes.
- [[Insider Risk Management]] — Step-by-step setup: prerequisites, role groups (Analysts vs. Investigators vs. Approvers), signals (HR connector, device onboarding, Defender for Endpoint, DLP), settings, templates with triggering events, alert → triage → case → action; "Trigger, Track, Triage, Treat" hook; more exam tips and comparisons.
- [[Architecture Decisions]] — New Insider Risk Management set-up tree.
- [[Purview Audit]], [[Microsoft Defender for Endpoint]] — Links to Insider Risk Management.
- [[Architecture Decisions]] — New "Which kind of attack test?" tree.
- [[Corrected Facts]] — Azure Sphere retirement.
- [[Microsoft Defender for Office 365]], [[Securing Microsoft 365]], [[DDoS Protection]], [[Threat Modeling]] — Links to Attack Simulation Training.
- [[IoT Device Authentication and Transport Security]], [[OT and ICS Security]], [[Azure IoT Edge]], [[Trusted Platform Module (TPM)]] — Links to Azure Sphere.

## 2026-12-05

**Added**

- [[Securing AI Services (Microsoft Foundry)]] — How to secure Foundry/Azure OpenAI one risk at a time, and how to answer "built-in encryption vs. CMK vs. BYOK" questions: default Microsoft-managed key, CMK requirements, revoke behaviour, worked examples.
- [[Pluralsight SC-100 Course Lessons]] — Design rules from Tim Warner's four-course SC-100 path: per-domain lessons, "read with these limits" traps, practice-question patterns, Learn path numbering trap, thin topics, newer retirements, MCSB v2 DS names, pages that disagree.
- [[YT Cheat Sheet]] — The SC-100 Security Architecture Cheat Sheet 2026 PDF, transcribed as is, with its boxes and tables.
- [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] — Where you can add a customer-managed key, double encryption and infrastructure encryption across Azure, when each can be set (many only at creation), and "swap the key" vs. "CMK is the second layer" services.

**Updated**

- [[Azure Synapse Analytics]] — Plain-language "what Synapse is" section; map of every encryption place (workspace CMK double encryption, per-pool TDE, data lake storage CMK and infrastructure encryption, standalone SQL DW pool); walkthrough for "where does the CMK / double encryption go" questions.
- [[Architecture Decisions]] — New decision tree: Azure encryption at rest, CMK vs. double vs. infrastructure, with the Synapse breakdown.
- [[Azure Storage Security]] — Infrastructure encryption is creation-only and always uses a Microsoft key.
- [[Recovery Services Vault]] — Optional infrastructure-level encryption (platform-managed keys), available only once CMK is chosen.
- [[AI and Copilot Security Architecture]] — Managed virtual network now on the Foundry resource itself (creation-only, can't be disabled); links to the new AI services page.
- [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] — Azure Disk Encryption retires 15 Sept 2028; use encryption at host.
- [[Architecture Decisions]] — New decision tree: securing an AI service, which control.
- [[Corrected Facts]] — Managed network scope, ADE retirement, Restricted SharePoint Search retiring.
- [[Study Plan]] — Link to the course lessons page (Learn path trap, thin topics).

## 2026-12-04

**Added**

- [[Study Plan]] — six-week revision plan: closed-book drills, week-by-week note order, go/no-go thresholds, scenario-question method, error log.
- [[Corrected Facts]] — every note that was wrong or out of date: what it said, what's correct, what Microsoft renamed or retired, and a ten-question check.
- [[Evaluating Network Security and SSE Solutions]] — Exam objective walkthrough: who connects to what, ten-question design review, SSE (Internet Access, Microsoft services, Private Access), four cross-tenant controls.
- [[Microsoft Defender for Endpoint]] — Endpoint prevention and EDR: Plan 1 prevents, Plan 2 also detects, investigates and manages vulnerabilities; device risk feeds Conditional Access through Intune.
- [[Microsoft Defender for Office 365]] — Email and collaboration protection: Safe Links, Safe Attachments, impersonation (Plan 1); Threat Explorer, automated investigation, attack simulation (Plan 2).
- [[Microsoft Security Exposure Management]] — One map of assets across endpoint, identity and cloud: attack paths, choke points, critical assets, initiatives.
- [[Microsoft Entra ID Governance]] — Entitlement management (request), access reviews (recertify), lifecycle workflows (join, move, leave).
- [[Authentication Methods and Strengths]] — Which sign-in methods are phishing-resistant, and how Conditional Access requires them; Temporary Access Pass for onboarding.
- [[Managed Identities]] — Credential-free identity for Azure resources: system-assigned (one resource) vs. user-assigned (shared).
- [[Windows LAPS]] — Unique, rotated local administrator password per device, backed up to Entra ID or AD DS, not both.
- [[Microsoft Entra Domain Services]] — Microsoft-run AD domain in Azure for legacy LDAP, Kerberos and NTLM apps; no Domain Admin, no schema changes.
- [[Azure Virtual WAN]] — Microsoft-managed global transit network; a secured virtual hub is one with a firewall in it; routing intent inspects hub-to-hub traffic.
- [[Azure ExpressRoute]] — Private circuit to Microsoft, not encrypted by default; MACsec (Direct only) or IPsec on top.
- [[Azure Virtual Network Manager]] — Connectivity, security admin rules (checked before NSGs) and routing for many VNets at once.
- [[Network Security Perimeter]] — One boundary around PaaS services: public access denied by default, inbound and outbound rules, transition and enforced modes.
- [[Azure Firewall Manager]] — Central firewall, WAF and DDoS policy; base and local firewall policies; secured virtual hubs.
- [[Azure Storage Security]] — Entra ID over keys, user delegation SAS, immutable storage, soft delete, Defender for Storage malware scanning.
- [[Azure SQL Security]] — Layered Azure SQL protection: row-level security, dynamic masking, Always Encrypted, auditing, Defender for SQL.
- [[Azure Cosmos DB Security]] — Separate control plane and data plane RBAC, private endpoints, continuous backup, Defender (NoSQL API only).
- [[Purview Data Loss Prevention]] — Detects sensitive content leaving and warns or blocks, across Microsoft 365, devices, on-premises files and AI apps.
- [[Insider Risk Management]] — Finds risky behaviour by trusted users over time, pseudonymized; Adaptive Protection tightens DLP and Conditional Access.
- [[Purview Audit]] — Microsoft 365 activity log: Standard 180 days, Premium 1 year for the main services, 10 years with an add-on.

**Updated**

Checked against Microsoft Learn, verification flags cleared:

- [[Rapid Modernization Plan (RaMP)]] — rewritten: the 11 privileged access steps in order; removed the 30/90-day stages, which aren't on the page.
- [[Microsoft Incident Response (DART)]] — rewritten from the current ransomware approach page; current team names, containment steps, `krbtgt` timing.
- [[Cloud Adoption Framework (CAF)]] — current Govern cycle, Manage steps and Secure areas; older "disciplines" and Unified Operations marked legacy.
- [[Azure Well-Architected Framework (WAF)]] — corrected the Security checklist: SE:08 is hardening, SE:09 secrets, SE:10 monitoring, SE:12 incident response.
- [[Resource Guard]] — full protected-operations table; the backup admin activates Backup MUA Operator, never Contributor.
- [[Recovery Services Vault]] — Site Recovery vault can be in any region except the source.
- [[Azure Bastion]] — new "How many Bastions?" method; Developer SKU, peering and session limits; private-only doesn't use Private Link.
- [[DDoS Protection]], [[Network Security Architecture]] — current tier names, 15-IP cost crossover, Network Protection exclusives.
- [[AI and Copilot Security Architecture]] — Microsoft Foundry name and roles, Security Copilot and Agent 365 licensing.
- [[Global Secure Access]], [[Azure Web Application Firewall]], [[DevOps Security]], [[Security Updates and Patch Management]] — claims confirmed, small additions.
- [[Priva]] — rewritten: Subject Rights Requests retired 9 May 2026, so individual data requests now go through [[eDiscovery]].
- [[Shared Responsibility Model]] — corrected the table: identities are always the customer's; applications are shared in PaaS and SaaS.
- [[Attack Chain Models]] — ATT&CK now has 15 tactics: Defense Evasion split into Stealth and Defense Impairment; Sentinel still uses version 18.
- [[Secure Score Mechanics]] — control scores are decimals, auditing and logging is worth 1 point, mitigated vs. waiver exemptions.
- [[Identity Protection]] — atypical travel is real-time, impossible travel is offline.
- [[Microsoft Defender for Identity]] — the v3.x sensor runs as LocalSystem, not a gMSA.
- [[Entra ID]] — what P2 includes vs. what needs Entra ID Governance.
- [[PIM]], [[Microsoft Entra Agent ID]] — licensing; authentication context status.
- [[Microsoft Entra Built-in Roles]] — confirmed; Defender Unified RBAC added.
- [[Securing Active Directory Domain Services (AD DS)]] — NTLM, SMB signing and Windows LAPS status.
- [[API Management and Security]] — tier table rewritten: Basic v2 has no private networking, full isolation needs Premium or Premium v2.
- [[Trusted Platform Module (TPM)]] — new "is a TPM required?" table; Credential Guard only recommends one.
- [[IoT Device Authentication and Transport Security]] — IoT Hub doesn't check revocation lists, so disable the device identity; TLS dates.
- [[OT and ICS Security]] — the on-premises management console is retired; air-gapped sites use locally managed sensors.
- [[Confidential Computing Enclaves]] — SGX retirement dates; recommend VBS enclaves.
- [[Microsoft 365 Licensing]] — Defender Suite and Purview Suite names replace E5 Security and E5 Compliance.
- [[Microsoft 365 Customer Key]], [[Data Security Posture Management (DSPM)]] — availability key, licensing, scope.
- [[Threat Modeling]] — current SDL steps, STRIDE mapping, OWASP LLM 2025 names.
- [[Azure Security Logging]] — Defender for Servers doesn't install the Azure Monitor Agent; Sentinel connectors need an agent and a DCR.
- [[Azure Monitor Alerts and Action Groups]], [[Azure Automation]] — Event Hubs, not runbooks, is the action type that supports Private Link; DSC and Run As dates.
- [[Azure Functions]], [[Azure App Service]], [[Azure CDN]] — retirement dates for Linux Consumption, Spring Apps and the CDN products.
- [[Azure Event Hubs]] — Basic tier limits, customer-managed key requirements.
- [[Intune]] — baseline list, policies that reach Windows Server, Intune Suite and Autopatch licensing.
- [[Azure Update Manager]] — pricing for Azure VMs vs. Arc-enabled servers.
- [[Purview]], [[eDiscovery]], [[Microsoft Defender for Cloud]] — data request, licensing and CIEM wording.
- [[Network Watcher and Lighthouse]], [[Virtual Network TAP]], [[Power Automate]], [[Logic Apps]], [[Azure Synapse Analytics]] — missing tools, preview limits, current names.
- [[Container and Kubernetes Security]], [[Defender for Endpoint Web Protection]], [[Defender for Cloud Workflow Automation]] — network policy engines, browser differences, Logic Apps type.
- [[Microsoft Sentinel]], [[Sentinel Workbooks, Playbooks and Notebooks]], [[Threat Intelligence]], [[Threat Intelligence Platform (TIP) Connector]], [[Threat Intelligence Management in Sentinel]] — Azure portal end date, Livestream removed, connector dates.
- [[Microsoft Security Copilot]] — agents and capacity models.
- [[Zero Trust]], [[Cloud Adoption Security Review (CASR)]], [[Security Posture Assessments]], [[Secure Score Cheat Sheet]] — study judgment labelled, sources and plan table checked.
- [[Sentinel Analytics Rule Types]], [[Shift left (WAF)]], [[Defender for Cloud REST API]], [[Defender for Cloud Recommendations]], [[Azure Blueprints]], [[Azure Traffic Manager]] — confirmed, no significant changes.

Also updated:

- [[Key Vault]] — new "How many vaults?" method: applications × environments × regions.
- [[Azure Landing Zones]] — new "How many subscriptions?" section and why environments get their own.
- [[Exam Objectives]] — checked against the October 21, 2026 outline.
- [[Compliance and Privacy]], [[Securing Privileged Access]], [[Double Key Encryption (DKE)]] — Priva, Permissions Management and suite name changes.
- [[Architecture Decisions]], [[Frameworks Cheat Sheet]], [[services]], [[Ransomware Resiliency and BCDR]], [[Security Adoption Framework (SAF)]], [[Security Operations]], [[Privileged Access Tier Models]], [[Azure Arc]] — same corrections carried over.

Plain-language summary boxes: one under the title, and one under sections that are hard to remember.

- Frameworks: [[Zero Trust]], [[Cloud Adoption Framework (CAF)]], [[Azure Well-Architected Framework (WAF)]], [[Security Adoption Framework (SAF)]], [[Microsoft Cybersecurity Reference Architectures (MCRA)]], [[Microsoft Cloud Security Benchmark (MCSB)]], [[Secure Future Initiative (SFI)]], [[Cloud Adoption Security Review (CASR)]], [[Frameworks Cheat Sheet]].
- The same for the main notes on ransomware, privileged access, networking, security operations, identity, compliance, posture, endpoints, applications and data.

Memory hooks and corrections:

- [[Rapid Modernization Plan (RaMP)]], [[Frameworks Cheat Sheet]], [[Attack Chain Models]] and the other framework notes — "if the question says…, think…" tables. RaMP now covers both plans: Zero Trust, and privileged access.
- [[Security Adoption Framework (SAF)]], [[Azure Landing Zones]] — SAF component list and the meaning of the Local management group corrected.
- [[Microsoft Defender for Identity]], [[Identity Protection]] — new comparison: on-premises AD attacks vs. risky cloud sign-ins.
- [[Microsoft Defender for Cloud]], [[Cloud Workload Protection (CWPP)]] — EDR is in both Defender for Servers plans, not only Plan 2.
- [[Key Vault]], [[Data Classification and Protection]] — Premium keys are FIPS 140-3 Level 3; Azure Dedicated HSM is retiring and Azure Cloud HSM is its successor.
- [[Global Secure Access]] — baseline security profile, and what a remote network can't do.
- [[DevOps Security]] — new section on hard-coded secrets: push protection blocks them, Key Vault stores them, Defender for Key Vault detects suspicious access.
- [[Key Vault]], [[Architecture Decisions]], [[Full Lifecycle Application Security Strategy]], [[services]] — the same comparison carried over.
- [[Exam Objectives]], [[Architecture Decisions]], [[Azure Services Index]] and the section pages — linked to the new notes.

## 2026-11-30

**Added**

- [[External Identities (B2B and B2C)]] — plain-English intro; B2B collaboration vs. **B2B direct connect** (no guest object, Teams shared channels only, mutual opt-in, MFA trust) vs. cross-tenant sync vs. Entra External ID external tenant; cross-tenant access settings; B2C end-of-sale; full "which one?" cheat sheet.
- [[Global Secure Access]] — Entra Private Access (Quick Access vs. per-app) vs. Internet Access (SWG) vs. Internet Access for Microsoft services (Compliant Network, Universal Tenant Restrictions, source IP restoration); licensing; scenario table and comparisons with VPN, App Proxy, Bastion, Private Link, Azure Firewall, MDE web filtering.
- [[Secure Score Cheat Sheet]] — simplified: Defender for Cloud **recommendations** (list to fix) vs. **Secure Score** (number to track); classic vs. risk-based Cloud Secure Score vs. Microsoft Secure Score; misconceptions.
- [[Entra Connect and Cloud Sync]] — Entra Sync (your workforce from on-prem AD) vs. External ID (partners/customers) cheat sheet; Connect Sync vs. Cloud Sync feature table (HA, disconnected forests, PTA, device writeback, scale); cross-tenant sync and Entra Domain Services distinguished.
- [[Android Enterprise]] — Intune is the tool, Android Enterprise is the Android framework it uses; ownership model → option (work profile / COPE / fully managed / dedicated / AOSP / MAM-WE); corporate enrollment methods; device administrator is legacy.
- [[Recovery Services Vault]] — what the vault is, Backup vs. Site Recovery, Recovery Services vault vs. Backup vault workloads, ransomware-proof settings (locked immutability, always-on soft delete, MUA, CMK, GRS + Cross Region Restore), when it is and isn't the answer.

**Updated**

- [[Microsoft 365 Customer Key]] — "What is the Customer Key Onboarding Service?" in plain English: module, cmdlets, Validate/Enable modes, Learn validation checks, what it doesn't do.
- [[App Control for Business and AppLocker]] — scenario cheat sheet: file types (.bat/.cmd = AppLocker only, .sys = App Control only), management tools (Intune/ConfigMgr/GPO/PowerShell for both; built-in policies App Control only), Managed Installer, "not either of these" table.
- [[Azure Web Application Firewall]] — rule set cheat sheet: managed vs. custom vs. bot protection, threat → DRS rule group mapping (request smuggling = PROTOCOL-ATTACK), evaluation order, trap answers.
- [[VPN Gateway]] — now the master VPN page: plain-English intro, P2S protocol × OS grid, method for "only X can use…" Yes/No questions, auth × protocol, VPN cheat sheet; fixed a line wrongly listing Android under IKEv2.
- [[Double Key Encryption (DKE)]] — absolute use / don't-use scenarios and DKE vs. BYOK vs. Customer Key table.
- [[Azure Blueprints]] — simplified "ISO 27001: which tool?" (assess / enforce / deploy / M365 / Service Trust Portal); verified retirement 31 Jan 2027.
- [[Architecture Decisions]] — decision trees for all of the above plus quick-lookup rows.
- [[Identity as the Security Perimeter]], [[Conditional Access]], [[Network Security Architecture]], [[Exam Objectives]], [[services]] — links retargeted to the new notes; corrected the claim that external-IdP B2B avoids a guest object.
- [[Privileged Access Tier Models]] — Enterprise Access Model cheat sheet: planes and pathways on one screen, when EAM is the answer, when it isn't (RaMP, Zero Trust, PIM/PAW/CA, MCSB, MCRA, CAF, landing zones, RBAC), place-a-role tree, traps.
- [[Purview Compliance Manager]] — simplified 60-second version: lives in the Purview portal, not Azure; template → assessment → controls → improvement actions → score; scoring points, licensing (3 premium templates with E5), roles; "is it the answer?" vs. Defender for Cloud regulatory compliance, Azure Policy, Service Trust Portal.
- [[Threat Modeling]] — the five SDL steps and four Design/Break/Fix/Verify phases, showing STRIDE belongs to the "identify threats" step; exam answering rules.
- [[Architecture Decisions]] — rows and decision trees for EAM, sync vs. External ID, threat modeling steps, Android management, backup and DR.
- [[Intune]], [[Securing Server and Client Endpoints]], [[External Identities (B2B and B2C)]], [[Identity as the Security Perimeter]], [[Entra ID]], [[Azure Site Recovery]], [[Ransomware Resiliency and BCDR]], [[Resource Guard]], [[MARS Agent]], [[Azure Storage Redundancy]], [[Microsoft Defender for Identity]], [[Securing Active Directory Domain Services (AD DS)]], [[services]] — backlinks to the new notes.

## 2026-11-27

**Added**

- [[Azure Load Balancer]] — L4 public/internal, Standard secure-by-default, Gateway LB, HA ports, cross-region tier; vs. App Gateway/Traffic Manager/NAT Gateway.
- [[Azure Site Recovery]] — replication, recovery plans, test failover, Traffic Manager redirection; Site Recovery vs. Backup for ransomware.
- [[Azure Event Grid]] — pub/sub event routing, security hardening, SecretNearExpiry and malware-scan automation; vs. Event Hubs/Service Bus.
- [[Azure Service Bus]] — queues/topics, broker features, Premium for private endpoints/CMK; vs. Event Hubs/Event Grid/Storage queues.
- [[Azure IoT Edge]] — runtime, module identity, transparent/translation gateways, nested edge for Purdue networks.
- [[Power Automate]] — Power Platform flows, connector DLP policies; vs. Logic Apps and Purview DLP.
- [[Azure Traffic Manager]] — DNS-based global routing explained simply; six routing methods, endpoint types, nested profiles; HTTP vs. non-HTTP and global vs. regional load-balancer decision table; vs. Front Door/App Gateway/Load Balancer/CDN/Azure DNS; Site Recovery DR pattern and probe/service-tag notes.

**Updated**

- [[Purview]] — rebuilt as the master Purview note: plain-English definition first, every solution with a memory hook, "Purview is the WRONG answer" table, discovery and behaviour traps (Insider Risk vs. Defender for Cloud Apps anomaly detection vs. Sentinel UEBA), old-name map, hook-word keyword lists.
- [[SaaS Application Discovery and Control]] — Defender for Cloud Apps vs. Purview and anomaly detection vs. Insider Risk comparisons.
- [[Front Door and Application Gateway]] and [[Azure CDN]] — Traffic Manager comparisons now link the new note.
- [[Architecture Decisions]] — Purview/Traffic Manager quick-lookup rows plus "Purview or not?" and "Global vs. regional load balancing" decision trees.
- [[Azure Services Index]] — NSG/ASG/Managed HSM links now point to [[Network Security Group]] and [[Key Vault]]; new service notes listed.
- Broken aliased links fixed across 11 notes — escaped the alias pipe inside tables (e.g. CWPP/DSPM rows in [[Security Posture Assessments]], [[Threat Modeling]], [[Data Classification and Protection]]) and removed the stray escape from bullet links in [[Frameworks Cheat Sheet]].

## 2026-11-26

**Added**

- [[Defender for Cloud Workflow Automation]] — alert/recommendation/compliance triggers → Consumption Logic App, permissions (Security Admin, Logic App Contributor/Operator), Azure Policy at-scale deployment; four-way Logic Apps vs. Functions vs. Event Hubs vs. Azure Monitor webhooks comparison; "evaluate and remediate alerts, minimize development effort" scenario.
- [[Sentinel Workbooks, Playbooks and Notebooks]] — show vs. act vs. analyze: Azure Monitor Workbooks, Logic Apps playbooks, Jupyter/MSTICPy on Azure ML and data lake notebooks (VS Code, PySpark, jobs); permissions, cost, and the hunting query/livestream/bookmark/watchlist confusion table.
- [[Azure Event Hubs]] — streaming concepts (partitions, consumer groups, Capture, Kafka), tiers/retention, security controls, third-party SIEM pattern; Event Hubs vs. Event Grid vs. Service Bus.
- [[Azure Monitor Alerts and Action Groups]] — alert rules, action groups and action types (webhook, secure webhook, Logic App, Function, runbook, Event Hub, ITSM), alert processing rules; which product uses which automation pipeline.
- [[Azure Automation]] — runbooks and Hybrid Runbook Worker; runbook vs. Logic App vs. Function; retired features (Update Management, Run As).

**Updated**

- [[Logic Apps]] — rebuilt on the service template: Consumption vs. Standard table, Defender for Cloud workflow automation, comparisons with Functions/Automation/Event Hubs/webhooks/Power Automate, permissions.
- [[Azure Functions]] — Functions vs. Logic Apps ("minimize development effort"), Automation and Event Hubs comparisons.
- [[Playbooks and Automation Rules]] — Sentinel playbook vs. Defender for Cloud workflow automation, and playbook vs. workbook vs. notebook rows.
- [[Microsoft Sentinel]] and [[Microsoft Defender for Cloud]] — capability lines and exam tips linking the new automation notes.
- [[Architecture Decisions]] — six quick-lookup rows plus "Security automation engine" and "Sentinel workbooks, playbooks, notebooks" decision trees.

## 2026-11-01

**Added**

- [[Azure Storage Redundancy]] — LRS/ZRS/GRS/GZRS (copies, location, durability, residency), Recovery Services vault rules (default GRS, no GZRS, set before first backup, Cross Region Restore needs GRS); ZRS-for-in-region-zones exam scenario.
- [[Microsoft 365 Customer Key]] — Learn-verified setup order (prerequisites → Onboarding Service → data encryption policies), Customer Key vs. DKE/labels/Lockbox/Azure CMK; "what first after prerequisites" scenario.
- [[Azure Functions]] — hosting plans (billing, scale, isolation), security controls (managed identity, Key Vault references, default key storage), and the "move payment APIs to Functions" Yes/No scenario.
- [[Sentinel Analytics Rule Types]] — Scheduled, NRT, Microsoft Security, Anomaly, Fusion, TI matching, ML Behavior Analytics; Defender-portal effect on Fusion and Microsoft Security rules; Fusion/Microsoft Security/Anomaly matching scenario.

**Updated**

- [[Architecture Decisions]] — new Decision Trees section: patching and update source, backup redundancy, CAF security disciplines, WAF scaling, Sentinel rule types, Azure Monitor data categories, compliance evaluation and continuous export, identity (OAuth roles, MCSB IM, admin MFA), endpoints (baselines, BitLocker, mobile data, IoT ports), Azure Firewall rule types, inbound vs. outbound building blocks, VM admin access, M365 encryption keys, Defender for Cloud Apps components; a quick-lookup row for every scenario.
- [[Azure Update Manager]] — why "Configure ConfigMgr to manage security updates" is a trap, and how to find the answer by ticking off the prerequisites the stem already gives.
- [[Cloud Adoption Framework (CAF)]] — the five Secure-methodology security disciplines (legacy, still examined) and the Innovation security vs. Security operations DevOps scenario.
- [[Azure Well-Architected Framework (WAF)]] — PE:05 scale out vs. scale up, autoscale, queue-based load leveling; traffic-surge availability scenario.
- [[Azure Security Logging]] — Azure Monitor data source categories (Application/Infrastructure/Azure Platform/Custom) mapped to current Learn groupings, with a drag-drop scenario.
- [[Assigning Regulatory Compliance Standards]] — detailed option-by-option ISO 27001 scenario (add standard vs. ASB vs. enhanced security vs. Blueprints) and a legacy-name mapping table.
- [[Defender for Cloud REST API]] — continuous export: portal vs. REST API vs. Azure Policy (scope, destinations, cross-tenant); resource-group/Logic Apps scenario.
- [[Microsoft Cloud Security Benchmark (MCSB)]] — IM-1 to IM-8 control table and the IM-2 "protect identity and authentication systems" scenario.
- [[Intune]] — Intune isn't mobile-only (VDI/Entra-joined VMs), security baselines and disk encryption, updated-baseline (vs. OSA) and BitLocker-VDI (vs. ConfigMgr/SSE) scenarios.
- [[IoT Device Authentication and Transport Security]] — IoT Hub protocol ports (MQTT 8883, AMQP 5671, WebSockets/HTTPS 443) and the firewall scenario.
- [[Azure Firewall]] — detailed rule-type architecture decision: DNAT vs. network vs. application (layer, direction, protocols, match fields), Learn-verified processing order (TI → DNAT → network → application → infrastructure → deny), terminating rules, no inbound application rules; e-commerce API/contractor/card-processor scenario.
- [[SaaS Application Discovery and Control]] — anomaly detection policies, plus the component-matching scenario (CA App Control / Cloud Discovery / anomaly detection; "data encryption policy" distractor).
- [[Network Security Group]] — "publish one web VM, keep future VMs private" scenario (public IP + NSG vs. NAT Gateway / firewall application rule / ASG), with a correction (NAT Gateway is outbound-only); NSG vs. NAT Gateway and ASG vs. NSG comparisons.
- [[Azure App Service]] — option-by-option compute table (App Service vs. VMSS vs. Functions vs. Spring Apps vs. AKS) for the minimal-staff/autoscale/DevOps scenario, and the "IaaS stem" and "scale up" wording traps.
- [[Azure Bastion]] — "protect SSH access to server VMs" scenario: Bastion vs. JIT vs. NSG vs. forced tunneling, with a correction (JIT requests are auto-approved for users with the initiate permission, not manually approved); comparison rows vs. NSG, forced tunneling, VPN/ZTNA.
- [[OAuth 2.0 and OpenID Connect]], [[Conditional Access]], [[Securing Server and Client Endpoints]] — got-wrong breakdowns: OAuth role verbs, the "App Control" naming trap, and UEBA vs. APP + CA.
- [[services]], [[Ransomware Resiliency and BCDR]], [[MARS Agent]], [[Microsoft Azure Backup Server (MABS)]], [[Microsoft Sentinel]], section indexes and [[Azure Services Index]] — links to the new notes.

---

## 2026-10-20

**Added**

- [[STIX and TAXII Connectors]] — TAXII 2.0/2.1 import (API root + Collection ID, pull) vs. TAXII 2.1 export; CTI-consortium solution-evaluation series.
- [[Threat Intelligence Platform (TIP) Connector]] — legacy Graph tiIndicators push (app ID + tenant ID + client secret, "Azure Sentinel" target) and its Upload API replacement; why the alert-action answer fails.
- [[Threat Intelligence Management in Sentinel]] — Intel explorer, STIX objects, ingestion rules, relationship builder, TLP, `ThreatIntelIndicators`, TAXII 2.1 export.
- [[Administrative Units]] — scoped delegated admin, restricted management AUs, licensing; CA admin-MFA scenario (CA targets built-in roles, not AUs or custom roles).
- [[Full Lifecycle Application Security Strategy]] — SC-100 training unit: requirements → design → dev/test → pipeline → production → maintain.
- [[Microsoft Purview Message Encryption]] — Azure RMS as the only prerequisite, verification cmdlets, setup order; medical-records-to-Gmail "what first" scenario.
- [[Mail Flow Rules]] — conditions/exceptions/actions logic, properties, message types, OME action.
- [[SCEP Certificate Infrastructure]] — Intune SCEP via Enterprise CA + NDES + Certificate Connector; SCEP vs. PKCS vs. Cloud PKI; OME distractor.
- [[Sensitivity Labels]] — create and publish (classic scheme), scopes, label policies, admin units, timing, remove vs. delete.
- [[Azure Synapse Analytics]] — full MCSB security baseline: managed VNet + DEP, public access/Private Link, Synapse RBAC, CMK double encryption, Defender for SQL, backup.

**Updated**

- [[Privileged Access Tier Models]] — section-by-section walkthrough of the Enterprise access model Learn page (planes, pathways, three requirements, Tier 0/1/2 expansion and splits); "retired" wording corrected to "legacy".
- [[Conditional Access]] — who a policy can and can't target, admin-MFA exam scenario.
- [[Threat Intelligence]], [[Microsoft Sentinel]], [[Security Operations]] — link to the new TI connector and management notes.
- [[Data Classification and Protection]], [[Microsoft Entra Built-in Roles]], [[Securing Privileged Access]], [[Identity and Access Management (IAM)]] — backlinks and exam tips for the new notes.
- [[services]], [[Architecture Decisions]], section indexes, [[Azure Services Index]] and [[Exam Objectives]] updated.

---

## 2026-10-06

**Added**

- [[IoT Device Authentication and Transport Security]] — X.509 + TLS 1.2 for IoT Hub/DPS vs. PSK/SAS, network-layer encryption and field gateways (IoT Edge, legacy devices only); outdoor-sensor exam scenario.
- [[Defender for Cloud Threat Intelligence Reports]] — Activity Group vs. Campaign vs. Threat Summary reports, accessed from an alert; APT/TTPs exam scenario.
- [[Virtual Network TAP]] — passive VM traffic mirroring to a PCAP/IDS collector; TAP vs. SPAN port mirror, packet capture, flow logs, micro-segmentation and sandbox.
- [[Azure CDN]] — edge caching with inherent DDoS protection for websites/REST APIs; CDN vs. Front Door vs. DDoS Protection plans.
- [[Azure App Service]] — PaaS hosting with autoscale + Azure DevOps; compute selection table (App Service vs. Functions vs. Spring Apps vs. VMSS vs. AKS).
- [[Defender for Endpoint Web Protection]] — web threat protection, web content filtering, custom indicators and network protection; Edge/Chrome/Firefox remote-laptop scenario (no proxy).
- [[Application Security Testing]] — SAST vs. DAST vs. IAST vs. RASP vs. fuzzing vs. security regression testing; "minimize testing overhead" AKS scenario.

**Updated**

- [[Threat Intelligence]] — connector configuration requirements (TAXII = API root + Collection ID; TIP/Graph tiIndicators = app ID + directory ID + client secret), CTI consortium solution-evaluation scenario, TIP connector deprecation (June 2026).
- [[Azure Arc]] — "What Arc does NOT do" (no migration, no AWS autoscaling, not Azure-only), hybrid/multicloud governance exam scenario, Arc vs. Azure Migrate / multicloud connectors, keywords.
- [[Securing Server and Client Endpoints]], [[DevOps Security]] — point to the new IoT and testing notes.
- Backlinks added across network, endpoint, DevOps and SecOps notes; [[services]], [[Architecture Decisions]], section indexes and [[Azure Services Index]] updated.

---

## 2026-09-30

**Added**

- [[Security Updates and Patch Management]] — hub for the "evaluate solutions for security updates" Learn unit: four-area patch strategy, cloud-native vs. traditional vs. third-party approaches, CSPM integration, and AI-workload patching considerations.
- [[Azure Update Manager]] — native Windows/Linux server patching for Azure and Arc machines, plus the retired Automation Update Management + Configuration Manager integration (exam scenario: no WSUS and updates not from ConfigMgr → give the Windows agent Microsoft Update access).
- [[WSUS]] — upstream/downstream and autonomous/replica modes, GPO client configuration, deprecation status, and its role as an Azure Update Manager source for third-party updates.
- [[Microsoft Configuration Manager]] — SCCM/MECM components (Software Update Point, ADRs, distribution points), co-management, and when it loses to Azure Update Manager/Intune.
- [[Defender for Cloud Recommendations]] — recommendation anatomy (MITRE ATT&CK tactics/techniques, severity vs. risk level, Quick fix, exempt, governance, Enforce/Deny), with the "management ports → review the recommendation" exam scenario.
- [[Azure Resource Graph]] — cross-subscription KQL querying of posture data, and why it isn't the answer for exploit analysis.
- [[Confidential Computing Enclaves]] — Intel SGX enclaves (DCsv2/DCsv3 EPC limits, trusted/untrusted partitioning, attestation, SDKs) vs. confidential VMs, confidential containers, and Always Encrypted with secure enclaves.
- [[Microsoft Defender for Cloud]] — CNAPP hub page (previously the vault's most-linked missing note): capability map pointing to every CSPM/CWPP/DSPM/DevOps/CIEM/EASM note, Defender for Servers P1/P2 features, and Defender for Cloud vs. XDR/Sentinel/Policy.
- [[Azure Web Application Firewall]] — hosting options (Front Door, Application Gateway, App Gateway for Containers, CDN preview), Detection vs. Prevention, managed/custom/bot rules, and WAF vs. Azure Firewall/DDoS/APIM.
- [[Microsoft Entra Agent ID]] — agent identities and blueprints, CA/ID Protection/governance for agents, and the Agent 365 licensing split.
- [[Microsoft Azure Backup Server (MABS)]] — MABS v4 disk-to-disk-to-Azure architecture, domain/dedicated-server requirements, and MABS vs. MARS vs. DPM.
- [[01 Security Strategy]], [[02 Identity]], [[03 Infrastructure]], [[04 Applications]], [[05 Data]], [[06 Governance]] — section index pages linked from Home (previously blank/missing), each listing its notes and related service pages.

**Updated**

- [[Microsoft 365 Licensing]] — added a "Keep in Mind" E3 vs. E5 cheat sheet (E3 = productivity + basic identity + device management; E5 = E3 + advanced security/compliance/identity), with a per-pillar table and the E5-vs-E5 Security add-on trap. Also updated the note for 2026 repackaging: Defender for Office 365 P1 in E3, Intune Suite features rolling into E3/E5, and the Security Copilot SCU allowance in E5.
- [[Ransomware Resiliency and BCDR]] — Prevent-phase patching now links to [[Azure Update Manager]] and [[Security Updates and Patch Management]].
- [[Securing Server and Client Endpoints]] — server patch-compliance guidance linked to Azure Update Manager, with legacy ConfigMgr/WSUS options.
- [[Intune]] — Configuration Manager, WSUS and server-patching references now point to their own notes.
- [[Azure Arc]] — Update Manager link, plus ConfigMgr as an onboarding-at-scale path.
- [[Exam Objectives]] — security-updates objective re-pointed to the new patching hub; recommendations/ARG and encryption-in-use entries added.
- [[Security Posture Assessments]] — related links to the recommendation-anatomy and Resource Graph notes.
- [[Secure Score Mechanics]] — linked the individual recommendations the score is built from.
- [[Azure Policy]] — linked recommendations (Enforce/Deny), Update Manager (assessment policies) and Resource Graph.
- [[Attack Chain Models]] — linked Defender for Cloud recommendations as a posture-side MITRE ATT&CK mapping, and patching as the MS17-010 control.
- [[Securing IaaS and PaaS Services]] — linked the management-ports/JIT recommendation scenario and confidential computing.
- [[External Attack Surface Management (EASM)]] — Azure Resource Graph is now a wiki link.
- [[Data Classification and Protection]] — encryption-in-use row now links to confidential computing enclaves.
- [[Zero Trust]] — data-pillar Confidential Computing reference linked to its new note.
- [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] — linked Always Encrypted with secure enclaves and Confidential Ledger context.
- [[Trusted Platform Module (TPM)]] — Trusted Launch vs. confidential VMs/enclaves cross-link.
- [[Key Vault]] — Managed HSM as an Azure confidential service, attestation-gated key release.
- [[Secure Future Initiative (SFI)]] — Microsoft's internal use of confidential computing under SFI.
- [[00 Home]] — added Exam Objectives and Azure Services Index links.
- [[Key Vault]] — `Managed HSM` alias so the services-index link resolves.
- [[Network Security Group]] — `ASG` / `Application Security Group` aliases so the services-index link resolves.
- [[Frameworks Cheat Sheet]] — fixed a WAF comparison link that pointed at Azure Firewall instead of Azure Web Application Firewall.
- [[Ransomware Resiliency and BCDR]] — MABS/DPM comparison row now links to the new MABS note.

---

## 2026-09-23

**Added**

- [[OAuth 2.0 and OpenID Connect]] — the four OAuth 2.0 roles (resource owner, client, authorization server, resource server), the authorization code flow, and OAuth (authorization) vs. OIDC (authentication) as separate protocols producing different tokens.
- [[VPN Gateway]] — Site-to-Site vs. Point-to-Site connectivity and the P2S protocol-to-client-OS support matrix (OpenVPN/SSTP/IKEv2), plus where VPN Gateway sits relative to Entra Private Access as the Zero Trust replacement.
- [[App Control for Business and AppLocker]] — kernel-mode vs. user-mode Windows application allowlisting, the Intelligent Security Graph reputable-apps model, and the per-user/legacy-OS scenarios that specifically point to AppLocker over App Control for Business.
- [[Workload Identity Federation]] — federated credential mechanics (issuer/subject/audience) for non-Azure-hosted workloads (Kubernetes pods, CI/CD, other clouds), and why it beats both managed identity (Azure-hosted only) and self-signed certificates (still a stored credential) outside their scope.

**Updated**

- [[Secure Score Mechanics]] — no content change; used to walk through the "highest secure score impact" control-weighting exam pattern (MFA/management ports over vulnerability/patch remediation).
- [[Securing Server and Client Endpoints]] — added a control-selection table for "protect client data accessed on/stored on mobile devices" (App protection policies + Conditional Access vs. UEBA/App Control for Business/user risk policy distractors), and cross-linked [[App Control for Business and AppLocker]].
- [[Identity and Access Management (IAM)]] — cross-linked [[OAuth 2.0 and OpenID Connect]] (delegated/application permissions as the OAuth flow's output) and [[Workload Identity Federation]] (federation mechanics detail).
- [[Entra ID]] — cross-linked [[OAuth 2.0 and OpenID Connect]] from the OIDC/OAuth-based SSO section.
- [[Container and Kubernetes Security]] — cross-linked [[Workload Identity Federation]] for general federation mechanics beyond the AKS-specific case.
- [[Data Classification and Protection]] — added Microsoft Purview Message Encryption (OME) coverage: Azure RMS activation as the required first step before sensitivity labels/mail flow rules, and SCEP as an unrelated device-certificate distractor.

---

## 2026-09-17

**Added**

- [[Microsoft Defender for Identity]] — sensor prerequisites (DSA/gMSA, Npcap, sizing, licensing, connectivity), the four actual sensor-host roles (DC/AD FS/AD CS/Entra Connect — not a generic server, not RADIUS), sensor v2.x vs. v3.x, detection categories, honeytoken accounts, and identity security posture assessments, pulled out of [[Securing Active Directory Domain Services (AD DS)]] into its own deep-dive note.
- [[Azure Blueprints]] — its deprecation, why (Azure Policy already owned enforcement), and the migration mapping to Template Specs (template packaging) + Deployment Stacks (deny-settings, lifecycle tracking) + Azure Policy (assignment).
- [[eDiscovery]] — the current eDiscovery/Premium eDiscovery model in the Microsoft Purview portal, the classic Content Search/Standard/Premium retirement (2025-08-31, except 21Vianet China), and the full terminology shift (Collections→Statistics, manual→automatic Advanced Indexing, Custodian-centric→Case-centric, Jobs→Processes).
- [[Microsoft Entra Built-in Roles]] — least-privilege role selection methodology for tricky, similarly-named Entra roles, the Secure Score read/write role list (Security/Exchange/SharePoint Administrator), and two fully worked exam scenarios.

**Updated**

- [[Securing Active Directory Domain Services (AD DS)]], [[Microsoft Defender]], [[AdminSDHolder and SDProp]], [[Microsoft Defender XDR]], [[Microsoft 365 Licensing]] — cross-linked to [[Microsoft Defender for Identity]].
- [[Azure Policy]], [[Microsoft Cloud Security Benchmark (MCSB)]], [[Azure Landing Zones]] — cross-linked to [[Azure Blueprints]] and corrected stale "Azure Policy/Blueprints" enforcement wording now that Blueprints is deprecated.
- [[Intune]] — added software update coverage (update rings, Windows Autopatch, driver/firmware updates) and when Configuration Manager (SUP/WSUS, Distribution Points) or Azure Update Manager (Windows Server) is still the right answer instead.
- [[DevOps Security]] — added the full DevSecOps lifecycle model (Plan → Develop → Build → Deploy → Operate) with an AKS task-to-stage mapping table, sourced from Microsoft's AKS-specific DevSecOps architecture guide.
- [[Container and Kubernetes Security]] — cross-linked to the DevSecOps lifecycle table in [[DevOps Security]].
- [[PIM]] — full rewrite: terminology table, the active-vs-eligible distinction (and why active needs zero activation steps), the complete activation/assignment-duration/active-creation role-settings breakdown, the Entra-role vs. Azure-resource-role permission split, PIM for Groups, and the full deployment plan.
- [[Purview]], [[Compliance and Privacy]] — cross-linked to [[eDiscovery]].
- [[Secure Score Mechanics]] — added the Secure Score permissions model (Defender Unified RBAC + the Entra global role read/write vs. read-only list) that explains why Exchange/SharePoint Administrator reach Secure Score.
- [[Security Posture Assessments]] — added Foundational CSPM vs. Defender CSPM plan comparison (including the October 27, 2026 opt-in cutover) and the AWS connector's OIDC federation authentication flow (audience/signature/certificate-thumbprint/role-condition validation, no stored AWS keys).
- [[services|Services]], [[Architecture Decisions]] — rows for all new notes and decision points from this push.

---

## 2026-09-14

**Added**

- [[Privileged Access Tier Models]] — deep dive on the legacy AD Tier 0/1/2 model vs. the Enterprise Access Model (Control/Management/Data-Workload planes, User/App/Privileged access pathways), plus the Enterprise/Specialized/Privileged device security levels.
- [[AdminSDHolder and SDProp]] — the AD DS object/process that enforces ACLs on protected groups hourly, the orphaned `adminCount=1` cleanup problem, and its use as a Defender-for-Identity-detected attacker persistence technique.
- [[Purview Compliance Manager]] — Compliance Manager's control/assessment/group/regulatory-template object model, groups' permanence and lack of security boundary, and shared improvement actions.
- [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] — TDE (service-managed vs. customer-managed/BYOK, revocation/rotation timing), Ledger (Merkle tree tamper-evidence, updatable vs. append-only tables), and TDS 8.0 strict encryption (`Encrypt=strict`, TLS before any TDS data).
- [[Double Key Encryption (DKE)]] — the two-key, Microsoft-can't-decrypt architecture for the highest-sensitivity data tier, and the collaboration-feature trade-offs it forces.
- [[Assigning Regulatory Compliance Standards]] — the exact portal workflow (scope, permissions, automated vs. manual assessments) for turning a named regulation into a tracked compliance percentage in Defender for Cloud, and its integration with Purview Compliance Manager.
- [[Defender for Cloud REST API]] — `Microsoft.Security` operation groups and the landing-zone-scale automation use cases they enable (Pricings, Standard Assignments, Secure Scores, Alerts, Governance Rules, multicloud/DevOps connectors).

**Updated**

- [[Securing Privileged Access]], [[Securing Active Directory Domain Services (AD DS)]], [[Identity and Access Management (IAM)]] — cross-linked to [[Privileged Access Tier Models]] and [[AdminSDHolder and SDProp]].
- [[Purview]], [[Compliance and Privacy]] — cross-linked to [[Purview Compliance Manager]].
- [[Data Classification and Protection]], [[Key Vault]] — cross-linked to [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] and [[Double Key Encryption (DKE)]].
- [[Security Posture Assessments]], [[Security Scoring Dashboards]], [[Purview Compliance Manager]] — cross-linked to [[Assigning Regulatory Compliance Standards]] and [[Defender for Cloud REST API]].
- [[services|Services]], [[Architecture Decisions]] — rows for all seven new notes.

---

## 2026-09-10

**Added**

- [[MARS Agent]] — Microsoft Azure Recovery Services agent: direct-to-vault Windows backup of files/folders/volume/system state, full OS compatibility matrix (64-bit only, no Server Core, no Linux), the passphrase / security PIN / soft delete security model, and MARS vs. MABS/DPM vs. VM-extension decisions.

**Updated**

- [[Microsoft 365 Licensing]] — new "Entra ID Protection: capabilities by tier" table (Free/P1 give only *limited* risk reports; risk policies and risk-based Conditional Access need P2), plus matching exam tip and confusion pair.
- [[Identity Protection]] — added a License Requirements section spelling out the Free = P1 reporting limits and the P2-only capabilities; linked to [[Microsoft 365 Licensing]].
- [[services|Services]], [[Architecture Decisions]] — rows for [[MARS Agent]] and the MARS-vs-MABS/DPM decision.
- [[Ransomware Resiliency and BCDR]], [[Resource Guard]], [[Securing Active Directory Domain Services (AD DS)]] — cross-linked to [[MARS Agent]] (DC system state backup, security PIN as the MUA predecessor).

---

## 2026-08-31

**Added**

- [[Microsoft 365 Licensing]] — Office 365 vs. Microsoft 365 vs. EMS, E3 vs. E5, the E5 Security / E5 Compliance add-ons, Business Premium and frontline SKUs, and which security products no M365 license includes.
- [[Resource Guard]] — Multi-User Authorization (MUA) for Azure Backup and Site Recovery: protected operations, cross-subscription/cross-tenant placement, and the JIT approval flow via [[PIM]].
- [[Microsoft Incident Response (DART)]] — DART and CRSP under the Microsoft Incident Response brand, reactive vs. proactive services, retainers, and the ransomware investigation sequence.
- [[Rapid Modernization Plan (RaMP)]] — Zero Trust's execution layer: initiative checklists, named accountable/responsible owners, and the privileged access RaMP's 30/90/beyond staging.
- [[Playbooks and Automation Rules]] — Sentinel automation rules vs. playbooks vs. Defender XDR native response, plus the IR-playbook terminology collision.
- [[Securing Active Directory Domain Services (AD DS)]] — AD DS security requirements and attack surface reduction: privileged group hygiene, PAWs and tier boundaries, DC hardening, gMSA/LAPS/delegation, and Defender for Identity detection.
- [[Secure Score Mechanics]] — how both Secure Scores are calculated: Defender for Cloud's control weighting and `(max ÷ resources) × healthy` formula vs. Microsoft Secure Score's improvement-action points and status effects.
- This page, plus a Changelog rule in `CLAUDE.md`.

**Updated**

- [[services|Services]], [[Architecture Decisions]], [[Frameworks Cheat Sheet]] — rows and decision shortcuts for all seven new notes; RaMP added to the framework relations diagram and confusion pairs.
- [[Ransomware Resiliency and BCDR]] — MUA/[[Resource Guard]] added to the Prepare phase, comparison table, and exam tips.
- [[Zero Trust]], [[Security Adoption Framework (SAF)]] — linked to [[Rapid Modernization Plan (RaMP)]] as the sequencing layer.
- [[Security Operations]], [[Microsoft Sentinel]], [[Logic Apps]] — automation-layer breakdown linked to [[Playbooks and Automation Rules]].
- [[Identity and Access Management (IAM)]], [[Securing Privileged Access]], [[Entra ID]], [[Securing Server and Client Endpoints]] — linked to the new AD DS note.
- [[Security Posture Assessments]], [[Security Scoring Dashboards]], [[Securing Microsoft 365]] — linked to [[Secure Score Mechanics]] and [[Microsoft 365 Licensing]].
- [[00 Home]] — links to this changelog.

---

## 2026-08-28

**Added**

- [[External Attack Surface Management (EASM)]] — outside-in discovery of unknown internet-facing assets: subdomain takeover, certificate sprawl, DNS hygiene, shadow IT, post-M&A exposure.
- [[Shared Responsibility Model]] — customer/Microsoft ownership split across on-prem, IaaS, PaaS, and SaaS.
- [[OT and ICS Security]] — Defender for IoT OT edition, passive sensors, Purdue Model zone/conduit segmentation.
- [[Attack Chain Models]] — Lockheed Martin Cyber Kill Chain vs. MITRE ATT&CK, with NotPetya walked through both.

**Updated**

- [[CSPM and CWPP]], [[Security Posture Assessments]], [[DevOps Security]] — EASM integrated into the CNAPP picture.
- [[AI and Copilot Security Architecture]] — AI-specific shared responsibility.
- [[Network Security Architecture]], [[Securing IaaS and PaaS Services]], [[Securing Server and Client Endpoints]], [[Security Operations]] — OT/ICS and shared responsibility cross-links.
- [[Azure Well-Architected Framework (WAF)]] — Security pillar 12-point checklist and antipatterns.
- [[Cloud Adoption Framework (CAF)]] — Govern methodology, policy MVP, Five Disciplines of Cloud Governance.
- [[Zero Trust]] — common adoption antipatterns.
- [[Frameworks Cheat Sheet]] — "How the Frameworks Relate" diagram.
- [[Threat Intelligence]], [[Threat Modeling]] — attack chain cross-links.

---

## 2026-08-22

**Updated**

- [[Frameworks Cheat Sheet]] — decision shortcut table linked through to each framework note.

---

## 2026-08-21

**Updated**

- [[services|Services]] — Global Secure Access, Entra Private Access (ZTNA), and Entra Internet Access rows added under [[Identity as the Security Perimeter]].

---

## 2026-08-19

**Added**

- [[Priva]] — Subject Rights Requests and Privacy Risk Management, scoped to the Microsoft 365 data estate.

**Updated**

- [[API Management and Security]] — classic vs. v2 tiers and the VNet integration boundary.
- [[Purview]], [[Compliance and Privacy]], [[Data Classification and Protection]], [[Data Security Posture Management (DSPM)]] — Priva cross-links and the Purview/Priva boundary.
- [[00 Home]], [[Exam Objectives]] — link fixes.

---

## Related

- [[00 Home]]
- [[Exam Objectives]]
- [[Architecture Decisions]]
- [[services|Services]]
