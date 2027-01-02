---
tags:
  - sc100
type: cheat-sheet
---

# Architecture Decisions

> [!IMPORTANT]
> - **Start from the need, not the product.** Find the need on the left, follow the arrow.
> - **Then check the limits in the question:** least effort, lowest cost, region, licence.
> - **Name the scope first**: a person, a device, a resource, a network, or the whole organization.
> - **Read the verb**: *detect*, *prevent*, *assess* and *enforce* lead to different products.
> - **Exam trap:** two answers often work. Choose the one that meets **every** requirement with the **least** extra.

Decision-tree style quick reference. Update as new decision points come up.

| Question | Answer |
| --- | --- |
| Need SIEM? | [[Microsoft Sentinel]] |
| Need endpoint protection (server, client/BYOD, or IoT/OT)? | [[Securing Server and Client Endpoints]] |
| Need cloud posture? | [[Microsoft Defender for Cloud]] |
| Need ransomware/BCDR resiliency strategy? | [[Ransomware Resiliency and BCDR]] |
| Need to secure AI/Copilot adoption, or use AI to defend? | [[AI and Copilot Security Architecture]] |
| Need to secure a Foundry / Azure OpenAI resource (keys, network, encryption, prompts)? | [[Securing AI Services (Microsoft Foundry)]] |
| Need faster SOC triage/investigation via natural-language AI, or a scoped autonomous SOC agent? | [[Microsoft Security Copilot]] |
| Need to know where sensitive data is and who can reach it? | [[Data Security Posture Management (DSPM)]] |
| Need to design the SOC itself (workspace topology, detection coverage)? | [[Security Operations]] |
| Need to source/operationalize threat intelligence (IOCs, actors, TTPs)? | [[Threat Intelligence]] |
| Need to move security data in or out with an API, or protect APIs you publish? | [[REST APIs and Security Data Flows]] · [[REST API Cheat Sheet]] |
| Need remote access to an on-prem **web** app without a VPN? | [[Microsoft Entra Application Proxy]] (non-web → [[Global Secure Access]]) |
| Need Azure services **on your own premises** (sovereign, disconnected, edge)? | [[Azure Stack]] (Azure Local / Hub / Edge) · manage existing servers → [[Azure Arc]] |
| Need to model an attacker's lifecycle (comms narrative vs. SOC coverage mapping) or map a real incident to one? | [[Attack Chain Models]] |
| Need which framework applies at all (Zero Trust/CAF/WAF/MCSB/MCRA/SAF/SFI/CASR)? | [[Frameworks Cheat Sheet]] |
| Need the WAF Security pillar's 12-point checklist or its antipatterns/tradeoffs? | [[Azure Well-Architected Framework (WAF)]] |
| Need common Zero Trust rollout mistakes to sanity-check a design against? | [[Zero Trust]] |
| Need CAF's Govern cycle (team → risks → policies → enforce → monitor)? | [[Cloud Adoption Framework (CAF)]] |
| How many **Bastions** for these VNets? | Fewest VNets that cover all others by **direct** peering; ignore VM count — [[Azure Bastion]] |
| How many **key vaults**? | Applications × environments × regions — [[Key Vault]] |
| How many **subscriptions** for dev/test/prod? | Ideally one per application environment — [[Azure Landing Zones]] |
| Need who owns what across on-prem/IaaS/PaaS/SaaS (or the AI-specific version)? | [[Shared Responsibility Model]] / [[AI and Copilot Security Architecture]] |
| Need to evaluate or secure an OT/ICS/SCADA network? | [[OT and ICS Security]] |
| Need to find internet-facing assets the org doesn't know it owns (shadow IT, subdomain takeover, post-M&A)? | [[External Attack Surface Management (EASM)]] |
| Need to replace VPN or apply identity-aware control to network traffic? | [[Global Secure Access]] (concept: [[Identity as the Security Perimeter]]) |
| Need to review a network design, or choose between SSE and Azure network controls? | Person → SSE, resource → Azure network controls — [[Evaluating Network Security and SSE Solutions]] |
| Need to stop **foreign accounts** on our devices vs. **our accounts** in foreign tenants? | Tenant restrictions v2 vs. outbound cross-tenant settings — [[Evaluating Network Security and SSE Solutions]] |
| Need to connect many branches and regions? | [[Azure Virtual WAN]] |
| Need a private line to Azure, or to encrypt one? | [[Azure ExpressRoute]] + IPsec, or MACsec with ExpressRoute Direct |
| Need network rules that application teams can't override? | Security admin rules — [[Azure Virtual Network Manager]] |
| Need the same firewall policy in many hubs? | [[Azure Firewall Manager]] |
| Need one boundary around many PaaS services, including outbound? | [[Network Security Perimeter]] |
| Need users to **request** access that expires, or managers to **recertify** it? | Entitlement management / access reviews — [[Microsoft Entra ID Governance]] |
| Need partners onboarded on approval and removed when the project ends? | Access package + connected organization — [[Entitlement Management]] |
| Need users holding one access to be unable to request a conflicting one? | Separation of duties (incompatible packages) — [[Entitlement Management]] |
| Need joiner/mover/leaver tasks (TAP before day one, disable and revoke on the last day)? | [[Lifecycle Workflows]] — needs **Entra ID Governance**, not P2/E5 |
| Need accounts created from Workday, SuccessFactors or another HR system? | HR-driven / API-driven inbound provisioning — [[Lifecycle Workflows]] |
| Need phishing-resistant sign-in for admins? | Authentication strength — [[Authentication Methods and Strengths]] |
| Need an Azure resource to call another without a secret? | [[Managed Identities]] |
| Need a different local admin password on every PC? | [[Windows LAPS]] |
| Need LDAP or Kerberos in Azure without running domain controllers? | [[Microsoft Entra Domain Services]] |
| Need to know which weakness leads to a critical asset? | Attack paths and choke points — [[Microsoft Security Exposure Management]] |
| Need protection from phishing links and attachments? | [[Microsoft Defender for Office 365]] |
| Need EDR on laptops and servers? | Plan 2 — [[Microsoft Defender for Endpoint]] |
| Need to stop sensitive data leaving vs. spot a risky employee? | [[Purview Data Loss Prevention]] vs. [[Insider Risk Management]] |
| Need to know who did what in Microsoft 365, and keep it for years? | [[Purview Audit]] |
| Need to hide SQL rows, characters, or everything even from the DBA? | Row-level security / dynamic masking / Always Encrypted — [[Azure SQL Security]] |
| Need storage nobody can change or delete? | Immutable storage — [[Azure Storage Security]] |
| Need to read Cosmos DB items without account keys? | Data plane RBAC — [[Azure Cosmos DB Security]] |
| Need to give partners, other tenants or customers access to your apps? | [[External Identities (B2B and B2C)]] |
| Need to control which programs/scripts can run on Windows? | [[App Control for Business and AppLocker]] |
| Need a model for privileged access / to replace the AD tier model? | Enterprise Access Model — [[Privileged Access Tier Models]] |
| Need to inventory, govern and secure all AI agents (Copilot Studio, Foundry, third-party, shadow)? | [[Microsoft Agent 365]] (identity only → [[Microsoft Entra Agent ID]]) |
| Third-party package (NuGet, pip, npm) has a known flaw: tell me / fix it / stop it being added? | **Dependabot alerts / Dependabot security updates / dependency review** — [[GitHub Advanced Security]] |
| Need to block secrets in code, scan our code, or find vulnerable packages? | Push protection / code scanning / Dependabot — [[GitHub Advanced Security]] |
| Need security **strategy and program** guidance for leaders vs. a technical **architecture** for architects? | [[CISO Workshop]] vs. [[Microsoft Cybersecurity Reference Architectures (MCRA)\|MCRA]] (deck details: [[MCRA Deck Cheat Sheet]]) |
| Explain an attack to the board vs. assess detection coverage? | **PETE** vs. **MITRE ATT&CK** — [[MCRA Deck Cheat Sheet]] |
| Need on-prem AD users in Entra ID (hybrid identity)? | [[Entra Connect and Cloud Sync]] |
| Need to manage Android devices? | [[Android Enterprise]] (via [[Intune]]) |
| Need to back up Azure VMs / on-prem servers, or make backups ransomware-proof? | [[Azure Backup]] into a [[Recovery Services Vault]] |
| Need to scope what an identity/workload can actually do (RBAC, [[Managed Identities\|managed identity]], tenancy)? | [[Identity and Access Management (IAM)]] |
| Need to reduce standing privilege (JIT, bundled access, over-provisioned permissions)? | [[Securing Privileged Access]] |
| Need runtime protection for a running VM/container/database, not just config scoring? | [[Cloud Workload Protection (CWPP)]] |
| Need to prioritize findings across posture + workload + data + permissions signals, or explain Defender for Cloud as a CNAPP? | [[CSPM and CWPP]] |
| Need to secure a VM's network exposure or a PaaS resource's reachability? | [[Securing IaaS and PaaS Services]] |
| Need to evaluate/design network topology, perimeter, or DDoS/WAF/firewall controls? | [[Network Security Architecture]] |
| Need to identify design-time threats for a business-critical app (STRIDE)? | [[Threat Modeling]] |
| Need to secure the pipeline itself (secrets, code, dependencies, IaC)? | [[DevOps Security]] |
| Need to discover, classify, handle (DLP/retention), or encrypt organizational data? | [[Data Classification and Protection]] |
| Need to translate a named regulation into technical/organizational controls, or respond to litigation/legal hold? | [[Compliance and Privacy]] |
| Need to detect privacy-specific risk (personal data overexposure, cross-border transfer)? | [[Priva]] Privacy Risk Management |
| Need to fulfill an individual's data access/erasure request? | [[eDiscovery]] (older questions: [[Priva]] Subject Rights Requests, retired 9 May 2026) |
| Need autonomous attack containment, verdict-based remediation, or cross-workload Defender admin delegation? | [[Microsoft Defender XDR]] |
| Need to **stop** hard-coded secrets being pushed to a repo? | **GitHub push protection** (secret scanning) — [[DevOps Security]] |
| Need to store/protect secrets, keys, or certificates (including HSM-backed)? | [[Key Vault]] — which object and role: [[Key Vault Secrets, Keys and Certificates]] |
| Need to detect suspicious access to a vault? | **Defender for Key Vault** — [[Key Vault]] |
| Need to discover shadow SaaS usage or control an app's session in real time? | [[SaaS Application Discovery and Control]] |
| Need to know which Entra ID license a control requires, or activate a role JIT? | [[Entra ID]] / [[PIM]] |
| Need co-management, zero-touch device provisioning, or JIT local admin elevation? | [[Intune]] |
| Need NSG rule mechanics (service tags, ASGs) or Azure Firewall rule mechanics (NAT/network/application)? | [[Network Security Group]] / [[Azure Firewall]] |
| Is the free version enough, or does the feature need a paid one? | [[Free vs Premium]] |
| SQL on a server: Defender for Cloud or Defender for Endpoint? | SQL attacks → **Defender for Databases**. The machine → **Defender for Servers** (brings Defender for Endpoint). Both are Defender for Cloud plans — [[Defender for Cloud vs Defender for Endpoint]] |
| NSG, Azure Firewall, or both? | [[NSG vs Azure Firewall]] |
| Need a global or regional L7 reverse proxy, or the right DDoS Protection plan? | [[Front Door and Application Gateway]] / [[DDoS Protection]] |
| Need to enforce/deny configuration or understand what drives Secure Score? | [[Azure Policy]] |
| Where to assign a policy? (all + future subscriptions → intermediate root; on-prem connected → Corp; internet-facing → Online; one workload → its subscription) | [[Azure Policy Scope]] |
| Need to prove a device's boot chain wasn't tampered with, or back BitLocker/Windows Hello/Credential Guard with hardware? | [[Trusted Platform Module (TPM)]] |
| Need to publish/secure an API (throttling, token validation, versioning) in front of a backend? | [[API Management and Security]] |
| Need to secure a container image, an AKS cluster, or pod-to-Azure authentication? | [[Container and Kubernetes Security]] |
| Need images rebuilt **automatically when the base image is patched**? | **ACR Tasks base image update trigger** — [[ACR Tasks]] |
| Need to build container images **without local Docker**, or on a **schedule**? | ACR Tasks quick task (`az acr build`) / timer trigger — [[ACR Tasks]] |
| Need image builds to stay inside the VNet for a private-endpoint registry? | ACR Tasks **dedicated agent pool** (Premium) — [[ACR Tasks]] |
| Need an AWS VPC / EKS cluster to talk privately to an Azure VNet? | **S2S VPN**: Azure VPN Gateway + local network gateway, AWS virtual private gateway + customer gateway — [[Azure to AWS Site-to-Site VPN]] |
| Same, but high, predictable bandwidth? | [[Azure ExpressRoute]] + AWS Direct Connect |
| Just need Defender for Cloud to protect EKS/EC2? | AWS connector — **no VPN needed** — [[Microsoft Defender for Cloud]] |
| Users consent to any third-party app? | User consent = **verified publishers + low-impact permissions** + **admin consent workflow** — [[Lab 02 - Configure Entra ID]] |
| No SMS/voice MFA for **one app**? / for the **whole tenant**? | **Custom authentication strength** in CA / **Authentication methods policy** — [[Authentication Methods and Strengths]] |
| Acquired company's Entra tenant: create and remove its users here automatically? | **Cross-tenant synchronization** (source pushes; target allows inbound sync) — [[Lab 04 - Cross-tenant Synchronization]] |
| How many Sentinel workspaces, and in which region or tenant? | One by default. One more per **required** region, separate tenant, or separate owner — [[Sentinel Workspaces]] |
| A team may see only its own logs in the shared Sentinel workspace? | **Resource-context RBAC** or **table-level RBAC** — [[Lab 05 - Security Operations Center]] |
| Several workspaces: **correlate** logs kept in different regions? | **Cross-workspace KQL**, `workspace()` + `union` — [[Sentinel Workspaces]] |
| Several workspaces: **delegate management** to or from another tenant? | **Azure Lighthouse** — [[Network Watcher and Lighthouse]] |
| Several workspaces: **distribute** the same detection rules? | **Workspace manager** (Azure portal, preview). Defender portal: multitenant management or repositories — [[Sentinel Workspaces]] |
| **Enrich** detections with reference data, or allowlist known-good IPs? | **Watchlist** — [[Sentinel Watchlists]] |
| Suspicious **login** vs. stolen **account**? | **Sign-in risk** → MFA vs. **user risk** → password change — [[Identity Protection]] |
| Keep documents N years **after an event** (project end, contract end)? | **Event-based** retention label — [[Lab 07 - Data Classification Framework]] |
| Must **retain** N years, then remove? | Label: **Retain items… then delete** (not "Enforce actions after a specific period", which only deletes) — [[Lab 08 - Retention Policies]] |
| Let a non-admin manage Secure Score actions for one area only? | **Defender XDR Unified RBAC custom role** scoped to that data source — [[Lab 11 - Security Posture Management]] |
| Need Windows Server/AD DS admin tasks delegated without full Domain Admin rights? | [[Securing Privileged Access]] (JEA) |
| Need to detect and score sign-in/user risk for Conditional Access to consume? | [[Identity Protection]] |
| Need browser/native-client RDP-SSH with no public IP on the VM? | [[Azure Bastion]] |
| Need to verify an NSG rule, troubleshoot connectivity, or delegate management across tenants? | [[Network Watcher and Lighthouse]] |
| Need to secure Exchange/SharePoint/Teams mail and collaboration threats, or M365 Secure Score? | [[Securing Microsoft 365]] |
| Need IoT device authentication (X.509/SAS/TPM via IoT Hub/DPS), not just device discovery? | [[IoT Device Authentication and Transport Security]] |
| Need App Service-specific hardening (Easy Auth, deployment slots) beyond generic PaaS network controls? | [[Securing IaaS and PaaS Services]] |
| Need to know which Microsoft 365 SKU or add-on a required control needs (E3 vs. E5 vs. E5 Security/Compliance)? | [[Microsoft 365 Licensing]] |
| Need to stop a single compromised backup admin from deleting backups or weakening their protection? | [[Resource Guard]] (Multi-User Authorization) |
| Need external incident response expertise beyond the internal SOC? | [[Microsoft Incident Response (DART)]] |
| Need ordered quick wins: admin accounts first, or a rapid plan for user access, data governance and security operations? | [[Rapid Modernization Plan (RaMP)]] |
| Need to automate SOC response — and to pick between an automation rule, a playbook, and native XDR response? | [[Playbooks and Automation Rules]] |
| Need to specify security requirements for on-prem AD DS or reduce its attack surface? | [[Securing Active Directory Domain Services (AD DS)]] |
| Need to explain how a Secure Score is calculated, or turn a score target into a remediation plan? | [[Secure Score Mechanics]] |
| Need to back up on-prem/hybrid Windows files or domain-controller system state straight to Azure with no backup server? | [[MARS Agent]] |
| Need application-consistent backup of on-prem SQL/Exchange/SharePoint/VMs, or to protect Linux? | [[Microsoft Azure Backup Server (MABS)]] / DPM (not [[MARS Agent]]) |
| Need to place an account/device/role in the right containment boundary (Control/Management/Data-Workload plane, or a device security level)? | [[Privileged Access Tier Models]] |
| Need to explain why a protected account's ACL keeps reverting, or find orphaned former-admin accounts? | [[AdminSDHolder and SDProp]] |
| Need to turn a named regulation into a scored, tracked compliance posture, or decide where to assign/group an assessment? | [[Purview Compliance Manager]] |
| Need SQL-specific data protection — key-revocable at-rest encryption, tamper-evident history, or mandatory in-transit encryption? | [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] |
| Need content even Microsoft can't decrypt? | [[Double Key Encryption (DKE)]] |
| Need our own key, or a second encryption layer, on an Azure resource? | CMK vs. infrastructure/double encryption — [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] |
| Need to know exactly where/how to turn on a regulatory standard in Defender for Cloud, or how to actually get compliant? | [[Assigning Regulatory Compliance Standards]] |
| Need to automate Defender for Cloud (enable plans, assign standards, pull Secure Score) across many subscriptions via code? | [[Defender for Cloud REST API]] |
| Need to detect Kerberoasting, DCSync, golden ticket, or other on-prem AD attacks? | [[Microsoft Defender for Identity]] |
| Need to package/deploy RBAC + Policy + templates together, or migrate away from Azure Blueprints? | [[Azure Blueprints]] (deprecated — see its migration mapping) |
| Need Windows client update management, or to know when Configuration Manager/Azure Update Manager is still required? | [[Intune]] (client updates) / [[Azure Update Manager]] (server OS) / [[Microsoft Configuration Manager]] (legacy estate) |
| Need to map an AKS/DevOps task to the correct DevSecOps lifecycle stage (Plan/Develop/Build/Deploy/Operate)? | [[DevOps Security]] |
| Need to know whether an active or eligible PIM assignment requires activation, or which settings apply at activation vs. assignment creation? | [[PIM]] |
| Need the full checklist to secure an admin account (what to require before activation, device, monitoring, break-glass)? | [[Privileged Account Hardening]] |
| Need to search, hold, or export content for litigation/investigation, or know that classic eDiscovery Standard/Premium is retired? | [[eDiscovery]] |
| Need to pick the least-privilege Entra role for a Secure Score / Purview / Exchange-alias task without over- or under-scoping? | [[Microsoft Entra Built-in Roles]] |
| Need to know which roles have read/write vs. read-only access to Microsoft Secure Score? | [[Secure Score Mechanics]] |
| Need to onboard an AWS/GCP account to Defender for Cloud, or know the CSPM free-vs-paid tier split? | [[Security Posture Assessments]] |
| Need to patch servers across Azure, on-prem, and AWS/GCP with one tool (Windows + Linux)? | [[Azure Update Manager]] + [[Azure Arc]] — strategy in [[Security Updates and Patch Management]] |
| Need an internal, approval-gated Windows update source, or third-party patches for Azure Update Manager? | [[WSUS]] |
| Integrating (legacy) Update Management with ConfigMgr, updates not from ConfigMgr and no WSUS? | Give the Windows agent **Microsoft Update** access — [[Azure Update Manager]] (full tree under Decision Trees below) |
| Need to know how a posture weakness could be exploited (MITRE ATT&CK tactics/techniques)? | Open the [[Defender for Cloud Recommendations\|Defender for Cloud recommendation]] — not ARG, Quick fix, or the initiative |
| Need to query Defender for Cloud findings across many subscriptions? | [[Azure Resource Graph]] |
| Need data protected while in use — with code changes allowed (smallest TCB)? | SGX enclaves — [[Confidential Computing Enclaves]] |
| Need data protected while in use — lift-and-shift, no code changes? | Confidential VMs (AMD SEV-SNP / Intel TDX) — [[Confidential Computing Enclaves]] |
| Need OWASP Top 10 / SQLi / XSS / bot / geo-blocking protection for a web app? | [[Azure Web Application Firewall]] (Front Door = global edge, App Gateway = regional VNet) |
| Need to authenticate and govern autonomous AI agents at scale? | [[Microsoft Entra Agent ID]] (blueprints + Conditional Access for agents) |
| Need a map of everything Defender for Cloud does and which note covers it? | [[Microsoft Defender for Cloud]] |
| Need robust IoT device authentication + secure transmission for new devices in public/untrusted locations? | X.509 certificates + TLS 1.2 — [[IoT Device Authentication and Transport Security]] (field gateway only for legacy devices) |
| Need TTPs of a specific APT/threat actor from a Defender for Cloud alert? | Activity Group Report — [[Defender for Cloud Threat Intelligence Reports]] |
| Need to share CTI between TIPs using industry-standard formats/protocols with Sentinel? | STIX/TAXII connector (API root + Collection ID) — [[STIX and TAXII Connectors]] |
| Need a TIP/custom app without a TAXII server to push TI into Sentinel? | Upload API (legacy TIP connector = app ID + tenant ID + secret, deprecated) — [[Threat Intelligence Platform (TIP) Connector]] |
| Need to filter noisy TI feeds, link IOCs to actors, or export TI back to partners? | Ingestion rules / relationship builder / TAXII 2.1 export — [[Threat Intelligence Management in Sentinel]] |
| Need to delegate Entra admin rights over only one region/division's users? | [[Administrative Units]] (scoped role assignment) |
| Need to stop even Global Admins modifying executive accounts or sensitive groups? | Restricted management AU — [[Administrative Units]] |
| Need MFA for privileged accounts based on sign-in signals? | [[Conditional Access]] template + **built-in** directory roles (not AUs, not custom roles) |
| Need to passively monitor traffic between VMs for detection? | [[Virtual Network TAP]] |
| Need DDoS protection + faster load times for websites/REST APIs with minimal staff? | [[Azure CDN]] (or Front Door) |
| Need web hosting that autoscales, integrates with Azure DevOps, minimal admin overhead? | [[Azure App Service]] |
| SQL database needs threat alerts: Defender for Endpoint or Defender for Cloud? | **Defender for Cloud** (Defender for Databases) — [[Defender for Cloud vs Defender for Endpoint]] |
| Need to protect remote laptops from phishing/exploit sites in Edge, Chrome and Firefox? | [[Defender for Endpoint Web Protection]] |
| Need low-overhead testing to catch code vulnerabilities after changes? | Fuzzing + security regression testing — [[Application Security Testing]] |
| Need unified governance of on-prem, Kubernetes, AWS and GCP resources in place? | [[Azure Arc]] — Azure Policy on non-Azure resources + GitOps across clusters |
| Need to embed security across every SDLC phase for a new app? | [[Full Lifecycle Application Security Strategy]] (start with documented security requirements) |
| Need encrypted email that Gmail/Yahoo!/Outlook.com recipients can read? | [[Microsoft Purview Message Encryption]] — **first** verify Azure RMS is active |
| Need to encrypt/redirect/disclaim email automatically by condition? | [[Mail Flow Rules]] |
| Need to classify and protect files, emails, meetings or Teams/sites? | [[Sensitivity Labels]] (create, then publish via label policy) |
| Need device/user certificates from on-prem AD CS on Intune devices for Wi-Fi/VPN? | [[SCEP Certificate Infrastructure]] (NDES + Certificate Connector) |
| Need to prevent data exfiltration from an analytics workspace? | Managed VNet + data exfiltration protection — [[Azure Synapse Analytics]] |
| Need backups replicated across availability zones with data kept in the same region? | **ZRS** on the Recovery Services vault — [[Azure Storage Redundancy]] (GRS/GZRS leave the region) |
| Need to restore backups in the paired region during a regional disaster? | **GRS + Cross Region Restore** — [[Azure Storage Redundancy]] |
| Which CAF security discipline covers a dev team adopting DevOps? | **Innovation security** — [[Cloud Adoption Framework (CAF)]] |
| Website traffic surge, keep it available (WAF)? | **Scale out** (horizontal), not scale up — [[Azure Well-Architected Framework (WAF)]] |
| Sentinel: correlate low-impact events (exploit chaining) / turn Defender for Cloud Apps alerts into incidents / catch after-hours logins? | **Fusion / Microsoft Security / Anomaly** — [[Sentinel Analytics Rule Types]] |
| Categorize Azure Monitor data by source (app perf, guest OS/containers, tenant, REST)? | **Application / Infrastructure / Azure Platform / Custom** — [[Azure Security Logging]] |
| Match OAuth 2.0 roles to processes? | Owner **authorizes**, client **requests**, authorization server **gives scoped access**, resource server **accepts tokens** — [[OAuth 2.0 and OpenID Connect]] |
| Evaluate an existing subscription against ISO 27001? | **Add the standard** in Defender for Cloud — [[Assigning Regulatory Compliance Standards]] |
| Continuous export at resource-group level, to Logic Apps, or cross-tenant? | **Defender for Cloud REST API** — [[Defender for Cloud REST API]] |
| Which MCSB control is "protect identity and authentication systems"? | **IM-2**: restrict privileged roles, strong auth for privileged access, audit high-risk activity — [[Microsoft Cloud Security Benchmark (MCSB)]] |
| Deploy Microsoft's updated security baseline across endpoints? | **Intune security baselines** (not OSA, a framework) — [[Intune]] |
| BitLocker on Entra-joined Windows 11 VDI VMs, no agent, OS-level? | **Intune disk encryption policy** (not ConfigMgr, SSE or [[Azure Storage Security\|Defender for Storage]]) — [[Intune]] |
| IoT Hub firewall ports? | **MQTT 8883, AMQP 5671, anything over WebSockets/HTTPS 443** — [[IoT Device Authentication and Transport Security]] |
| Manage client data on mobile devices? | **Conditional Access + app protection policies** (not UEBA) — [[Securing Server and Client Endpoints]] |
| Moving APIs to Azure Functions: what do you get automatically? | **No infrastructure to manage + pay per execution.** Not HSM secrets (Key Vault), not hardened containers, not CDN — [[Azure Functions]] |
| Which Azure Firewall rule type: internet → private server / server → partner custom port / server → FQDN over HTTPS? | **DNAT + network / network / application** — [[Azure Firewall]] |
| Expose one VM on 80/443 only, future VMs private? | **Public IP on that NIC + NSG inbound web rules** (NAT Gateway = outbound only; firewall app rules don't do inbound) — [[Network Security Group]] |
| Defender for Cloud Apps: block download on unmanaged device / risk report from firewall logs / impossible travel? | **CA App Control / Cloud Discovery / Anomaly detection policy** — [[SaaS Application Discovery and Control]] |
| Company must manage keys M365 uses for data at rest: first step after prerequisites? | **Run the Customer Key Onboarding Service**, then DEPs — [[Microsoft 365 Customer Key]] |
| WAF: SQL injection / XSS / HTTP request smuggling? | **Managed rule set** (all are DRS rule groups). Custom = IP/geo/rate; bot rule set = bots — [[Azure Web Application Firewall]] |
| WAF: DRS or CRS? | **DRS 2.2** for anything new. CRS = legacy, Application Gateway only — [[Azure Web Application Firewall]] |
| SSTP only Windows? IKEv2 only Windows + macOS? | **Yes** / **No** (IKEv2 also iOS and Linux; only OpenVPN has Android) — [[VPN Gateway]] |
| Other org's users in Teams shared channels without guest accounts? | **B2B direct connect** — [[External Identities (B2B and B2C)]] |
| Replace VPN with per-app Zero Trust access? | **Entra Private Access** — [[Global Secure Access]] |
| Identify misconfigured Azure resources vs. track overall posture? | **Recommendations** vs. **Secure Score** — [[Secure Score Cheat Sheet]] |
| Assess ISO 27001 compliance of Azure resources? | **Defender for Cloud regulatory compliance** (not Blueprints) — [[Assigning Regulatory Compliance Standards]] |
| Microsoft must never be able to decrypt specific documents? | **Double Key Encryption** — [[Double Key Encryption (DKE)]] |
| Protect SSH/RDP access to server VMs? | **Azure Bastion** (JIT only shrinks the exposure window; NSG = filter; forced tunneling = egress) — [[Azure Bastion]] |
| Evaluate and remediate Defender for Cloud alerts with workflow automation, minimal development? | **Logic Apps** (not Functions = code, Event Hubs = streaming, Azure Monitor webhooks = HTTP callback) — [[Defender for Cloud Workflow Automation]] |
| Stream Azure/Defender security data to Splunk/QRadar/third-party SIEM? | **Event Hubs** (diagnostic settings / continuous export) — [[Azure Event Hubs]] |
| Event Hubs vs. Event Grid vs. Service Bus? | **Stream telemetry / route discrete events / transactional messages** — [[Azure Event Hubs]] |
| Azure Monitor alert must call an Entra-authenticated endpoint? | **Secure webhook** action in the action group — [[Azure Monitor Alerts and Action Groups]] |
| Run PowerShell remediation on on-prem servers from Azure? | **Azure Automation + Hybrid Runbook Worker** — [[Azure Automation]] |
| Sentinel: visualize / automate response / Python-ML hunting? | **Workbook / playbook / notebook** — [[Sentinel Workbooks, Playbooks and Notebooks]] |
| Discover sensitive data, label it, stop it leaking, retain it, prove compliance? | **Purview** (data). Threats, attacks or app discovery → Defender, never Purview — [[Purview]] |
| "Discovery + threat behaviour analysis" of cloud apps? | **Defender for Cloud Apps** (Cloud Discovery + anomaly detection), NOT Purview — [[SaaS Application Discovery and Control]] |
| Departing employee stealing data vs. compromised account in a cloud app? | **Purview [[Insider Risk Management]]** vs. **Defender for Cloud Apps anomaly detection** — [[Purview]] |
| Global routing for a non-HTTP (TCP/UDP) app, or DNS-based failover across regions/on-prem? | **Traffic Manager** (Priority = DR, Performance = latency, Geographic = sovereignty) — [[Azure Traffic Manager]] |
| Global HTTP(S) app needing WAF / TLS offload / caching? | **Front Door**, not Traffic Manager (DNS only, no data path) — [[Front Door and Application Gateway]] |
| Model to stop lower-privileged systems controlling higher ones (cloud + on-prem + partners + APIs)? | **Enterprise Access Model** (not RaMP = roadmap, not Zero Trust = principles, not PIM = control) — [[Privileged Access Tier Models]] |
| On-prem AD employees need cloud access vs. partners/customers need access? | **Entra Sync** (Cloud Sync preferred) vs. **External ID** — [[Entra Connect and Cloud Sync]] |
| Disconnected AD forest after a merger, need HA sync? | **Entra Cloud Sync** — [[Entra Connect and Cloud Sync]] |
| Track GDPR/ISO compliance across M365 with improvement actions and a score? | **Purview Compliance Manager** (Azure resource config → Defender for Cloud regulatory compliance) — [[Purview Compliance Manager]] |
| Which threat modeling step uses STRIDE? | **Identify threats** (after creating the DFD) — [[Threat Modeling]] |
| Manage Android: BYOD / company phone with personal use / work-only / kiosk? | **Work profile / COPE / fully managed / dedicated** (device administrator = legacy) — [[Android Enterprise]] |
| Backups must survive an attacker with admin rights? | **Immutable vault (locked) + soft delete + MUA (Resource Guard)** — [[Immutable Vault vs Resource Lock]] |
| Stop someone deleting a resource **by accident**? | **Resource lock** (an Owner can still remove it) — [[Immutable Vault vs Resource Lock]] |
| Protect a code branch, a release or a GitHub deployment? | Branch: **ruleset** · Release: **immutable release** · Deployment: **environment with reviewers** — [[GitHub Advanced Security]] |
| Which GitHub plan? | Private branch rules, or buying security add-ons → **Team**. SAML, managed users, audit streaming → **Enterprise** — [[GitHub Advanced Security]] |
| Restore data from last week vs. fail over a region? | **Azure Backup** vs. **Site Recovery** (both use a Recovery Services vault) — [[Azure Backup]] |
| Back up a Trusted Launch VM, or several times a day? | **Enhanced backup policy** — [[Azure Backup]] |
| Blob backups must survive deletion of the storage account? | **Vaulted** blob backup (Backup vault), not operational — [[Azure Backup]] |
| Back up Azure SQL Database (PaaS)? | Built-in automated backups, **not** a vault — [[Azure Backup]] |
| Tenant has E5 — does it need to buy anything for this control? | Check the exam traps — [[Microsoft 365 Licensing]]; quick version in [[Licenses and Tiers]] |
| Which tier of a product has the feature (CSPM free vs. paid, Firewall Premium, Bastion Premium, Front Door Premium)? | [[Licenses and Tiers]] |
| Practise reading long scenarios under time pressure? | [[Case Studies]] (7 cases; keys explain every wrong option) |

---

## Decision Trees

Multi-step decisions that don't fit in one table row.

### Patching / update source

```
What are you patching?
  ↓
Windows 10/11 CLIENTS            → Intune update rings / Windows Autopatch
SERVERS (Azure/on-prem/AWS/GCP,
  Windows + Linux)               → Azure Update Manager (+ Azure Arc for non-Azure)
Legacy Windows estate,
  disconnected/low-bandwidth     → Configuration Manager (SUP = WSUS + Distribution Points)
Third-party apps via AUM         → publish them to WSUS

Every Windows machine needs ONE update source:
  ↓
Gets updates from ConfigMgr?     → ConfigMgr SUP (WSUS underneath) is the source
NOT from ConfigMgr + WSUS exists → point the Windows agent at WSUS
NOT from ConfigMgr + no WSUS     → give the Windows agent Microsoft Update access
```

**Legacy question: "Integrate Update Management with ConfigMgr. What's the prerequisite?"**

```
Tick off what the stem already gives you:
  ✔ Update Management added to the Automation account
  ✔ Log Analytics workspace with Update Management enabled
  ✔ ConfigMgr present (current branch 1606+)
  ↓
The one prerequisite left = the Windows agent's update source
  ↓
"Security updates are NOT received from ConfigMgr" + no WSUS mentioned
  ↓
Give the Windows agent access to Microsoft Update ✅
```

| Distractor | Why it's wrong |
| --- | --- |
| Configure ConfigMgr to manage security updates | The stem states "not from ConfigMgr" as a **fact**, not a problem to fix. The goal is to let Update Management do it. |
| Configure the agent to talk to WSUS | No WSUS server exists. Building one isn't a prerequisite, it's a new deployment. |
| Hybrid-join servers and devices | An [[Intune]]/[[Conditional Access]] requirement, not a patching one. |

See [[Azure Update Manager]], [[Microsoft Configuration Manager]], [[WSUS]], [[Security Updates and Patch Management]].

### Backup / storage redundancy

```
Must data stay in ONE region (data residency)?
  ├─ YES → survive a zone/datacenter failure?
  │          ├─ YES → ZRS   ← "replicate across availability zones, same region"
  │          └─ NO  → LRS   (cheapest; rack/drive failures only)
  └─ NO  → survive a REGIONAL outage?
             ├─ restore backups in the paired region → GRS + Cross Region Restore
             ├─ storage account, zones + region      → GZRS (not offered for Recovery Services vaults)
             └─ read the secondary without failover  → RA-GRS / RA-GZRS
```

Recovery Services vault: **default GRS**, options **LRS/ZRS/GRS**, set **before** the first backup. Zones = ZRS, regions = GRS. → [[Azure Storage Redundancy]]

### CAF security disciplines

```
DevOps / DevSecOps / dev team / pace of innovation  → Innovation security
Boundaries, segmentation, network + identity        → Access control
Detect / respond / recover, SOC                     → Security operations
Protect data/apps/infra, brownfield + greenfield    → Asset protection
Posture over time, compliance, delegated decisions  → Security governance
```

Match the discipline to **what's being changed**, not to who's asking. → [[Cloud Adoption Framework (CAF)]]

### Scaling for availability (WAF)

```
Traffic surge + "maintain availability"?
  → SCALE OUT (more instances + load balancer + autoscale)
Can't split the workload (stateful, singleton)?
  → scale up as a stop-gap, then redesign
Slow for distant users (latency)?
  → Front Door / CDN (performance, not capacity)
Async backend work bursts?
  → Queue-based load leveling
```

Availability = **more** instances, not **bigger** ones. → [[Azure Well-Architected Framework (WAF)]]

```
IaaS web estate overwhelming minimal staff + autoscale + Azure DevOps?
  → Azure App Service (PaaS); not VMSS (still IaaS overhead), not Functions (event code)
+ DDoS protection for those websites/REST APIs, low effort?
  → Azure CDN (inherent DDoS at the edge) / Front Door (+ WAF if OWASP is named)
```

Every compute option autoscales. **Minimal admin overhead** decides it. → [[Azure App Service]], [[Azure CDN]]

```
Breach via unpatched OS → move APIs to serverless (Azure Functions):
  ✔ No infrastructure/OS to manage (Microsoft patches)
  ✔ Pay only while code runs (Consumption / Flex)
  ✘ Secrets in HSMs        → only if YOU add Key Vault (Premium) / Managed HSM
  ✘ Hardened containers    → a container platform, not plain Functions
  ✘ Assets on a CDN        → a separate Azure CDN / Front Door decision
```

If the statement needs **another service added on purpose**, it's not an impact of the move. → [[Azure Functions]]

### Sentinel analytics rule type

```
Many weak signals that only matter together (exploit chaining) → Fusion
Alerts already raised by another Microsoft product             → Microsoft Security rule
Unusual for this user (after hours, odd volume)                → Anomaly
Anomalous RDP/SSH login                                        → ML Behavior Analytics
Own KQL logic, minutes matter                                  → NRT (every minute)
Own KQL logic, otherwise                                       → Scheduled
Logs vs. Microsoft TI indicators                               → Threat Intelligence matching analytics
```

In the Defender portal, Fusion and Microsoft Security rules are **off**, and Defender XDR creates and correlates those incidents. → [[Sentinel Analytics Rule Types]]

### Security automation engine

```
Which product raised the event?
  Defender for Cloud alert / recommendation / compliance → Workflow automation → Logic App
  Sentinel incident / alert / entity                     → Automation rule → playbook (Logic App)
  Defender XDR endpoint / identity / email               → Native AIR / attack disruption (no build)
  Azure Monitor metric / log / Activity Log alert        → Action group (email, webhook, Logic App,
                                                           Function, runbook, Event Hub, ITSM)

What must happen?
  Act with minimal development (connectors, approvals)   → Logic Apps
  Custom code / heavy parsing                            → Azure Functions (often called by a Logic App)
  PowerShell on hybrid/on-prem machines                  → Azure Automation (Hybrid Runbook Worker)
  Move the data to another SIEM / data lake              → Event Hubs (continuous export / diagnostic settings)
  Just notify an existing HTTP endpoint                  → Webhook (secure webhook if Entra auth needed)
```

→ [[Defender for Cloud Workflow Automation]], [[Playbooks and Automation Rules]], [[Logic Apps]], [[Azure Event Hubs]], [[Azure Monitor Alerts and Action Groups]]

### Sentinel workbooks, playbooks, notebooks

```
Show it (dashboard, report, trend, compliance view) → Workbook (Azure Monitor Workbooks, KQL)
Do something (notify, enrich, remediate)            → Playbook (Logic App) via automation rule
Analyze in code (Python, ML, external data)         → Notebook (Jupyter + MSTICPy on Azure ML)
  …at data-lake scale, scheduled                    → Data lake notebooks / jobs (VS Code, PySpark)
Saved KQL hunt                                      → Hunting query (not a notebook)
```

→ [[Sentinel Workbooks, Playbooks and Notebooks]]

### Azure Monitor data source category

```
No install needed (resources, Activity log, Entra tenant logs) → Azure Platform
Agent in guest OS / container cluster                          → Infrastructure
SDK in the app code (performance + functionality)              → Application
You push it via REST API                                       → Custom sources
```

→ [[Azure Security Logging]]

### Compliance evaluation and export (Defender for Cloud)

```
Evaluate EXISTING resources against a NAMED standard (ISO/PCI/NIST)?
  → Add the standard (Regulatory compliance → Manage compliance policies)
Microsoft's own baseline / Secure Score?
  → MCSB (= Azure Security Benchmark): already ON by default
Unlock non-default standards?
  → Paid Defender plan (= "enhanced security features"): prerequisite only
Deploy a NEW environment to a compliant pattern?
  → Template Specs + Deployment Stacks + Azure Policy (Blueprints = deprecated)

Continuous export…
  RG scope / Logic Apps / cross-tenant / multiple configs → REST API
  Same config on many subscriptions                        → Azure Policy (DeployIfNotExists)
  One subscription → Log Analytics / Event Hubs            → Azure portal
```

→ [[Assigning Regulatory Compliance Standards]], [[Defender for Cloud REST API]]

### Which API or data path?

```
Defender for Cloud export / config
  R-L-T-M (RG scope, Logic Apps, other Tenant, Multiple configs) → Defender for Cloud REST API
  Many subscriptions                                            → Azure Policy
  One subscription                                              → Portal

Data INTO Sentinel
  Microsoft source                     → Built-in connector
  My app pushes                        → Logs Ingestion API + DCR (not the Data Collector API)
  Vendor REST API, no connector        → Codeless Connector Framework
  TI: TAXII server / TIP pushes        → TAXII connector / Upload API

Data OUT to a third-party SIEM
  Azure, Entra, Defender for Cloud     → Event Hubs (diagnostic settings / continuous export)
  Defender XDR events                  → Streaming API → Event Hubs
  Microsoft 365 audit                  → Office 365 Management Activity API

Identity / Microsoft 365 as code       → Microsoft Graph
Query posture across subscriptions     → Azure Resource Graph

Protect APIs you publish
  Block payload attacks                → WAF
  Who may call, how often              → API Management
  Unauthenticated / exposed APIs       → Defender CSPM API posture
  OWASP API Top 10 attacks             → Defender for APIs
```

→ [[REST APIs and Security Data Flows]], [[REST API Cheat Sheet]], [[Defender for APIs]], [[Microsoft Graph]]

### Identity: OAuth roles, MCSB IM controls, admin MFA

```
OAuth 2.0 flow:  Client REQUESTS → Resource owner AUTHORIZES →
                 Authorization server GIVES SCOPED ACCESS (token) →
                 Resource server ACCEPTS requests with the token

MCSB IM:  IM-2 protect identity system  = restrict privileged roles + strong auth
                                          for privileged access + audit high-risk activity
          IM-3 app identities (managed identity)   IM-6 strong auth/passwordless for all
          IM-7 Conditional Access                  IM-8 secrets exposure

Require MFA for admins (P1)?
  → CA policy from template "Require MFA for admins" + assignment = BUILT-IN roles
     ✗ administrative units   ✗ custom roles   ✗ App Control for Business (device allowlisting)
```

→ [[OAuth 2.0 and OpenID Connect]], [[Microsoft Cloud Security Benchmark (MCSB)]], [[Conditional Access]]

### NSG or Azure Firewall?

```
Address and port only, subnet to subnet, lowest cost?        → NSG
Website names, threat intelligence, central rules and logs?  → Azure Firewall (Standard)
Attack signatures, TLS inspection, full URL?                 → Azure Firewall Premium
Rules that app teams can't override, many networks?          → Virtual Network Manager (admin rules)
Web attack coming in (SQL injection, XSS)?                   → WAF
Traffic flood?                                               → DDoS Protection
```

Usual design: **firewall in the hub, NSGs on every spoke subnet, route table to the firewall.** → [[NSG vs Azure Firewall]]

### Azure Firewall rule type

```
1. Who STARTS the connection?
   OUTSIDE → IN (customers, contractors, partners reaching YOUR private resource)
     → DNAT rule (firewall public IP:port → private IP:port) + network rule
       restrict the source; inbound HTTP(S) needing L7 → WAF, not app rules
   INSIDE → OUT / east-west (your server reaching the internet, partner, other spoke)
     → go to 2
2. Is it HTTP / HTTPS / MSSQL identified by a DOMAIN (FQDN, URL, web category)?
     YES → Application rule   (FQDN tags, web categories; URL filtering = Premium + TLS inspection)
     NO  → Network rule       (IP + port + TCP/UDP/ICMP: RDP, SSH, SQL, SMTP, custom ports)
3. Block known-bad IPs/domains before any rule?
     → Threat intelligence filtering (evaluated first)
```

| Requirement | Rule |
| --- | --- |
| Customers → API endpoint (internet → private) | DNAT + network |
| Contractors → database server (internet → private) | DNAT + network |
| Transaction server → card processor on TCP 6868 | Network |
| Server → `process.payments.com` over HTTPS | Application |
| VMs → Windows Update only | Application (FQDN tag) |

Order: **TI → DNAT → Network → Application → infrastructure FQDNs → deny.** Rules are terminating, so a network rule match skips application rules. → [[Azure Firewall]]

### Microsoft 365 data encryption keys

```
Company must manage/revoke keys M365 uses for data AT REST?
  → Customer Key
     prereqs: licence → 2 Azure subs → service principals → Key Vaults (soft delete + purge
              protection) → create/import RSA keys (no expiry)
     FIRST after prereqs: Customer Key Onboarding Service (Validate → Enable)
     then: data encryption policies (multi-workload / Exchange mailbox / SharePoint-OneDrive)
Microsoft must be UNABLE to decrypt specific content?
  → Double Key Encryption (labels; breaks search/eDiscovery/Copilot for that content)
Protection that travels with the file/email?
  → Sensitivity labels (Azure RMS)
Control Microsoft engineer access?
  → Customer Lockbox
```

→ [[Microsoft 365 Customer Key]], [[Double Key Encryption (DKE)]]

### Defender for Cloud Apps components

```
Uploaded firewall/proxy logs → app risk report (shadow IT) → Cloud Discovery
Block download/copy in-session on unmanaged devices        → Conditional Access App Control
Impossible travel / infrequent country / mass download     → Anomaly detection policy
Risky OAuth app permissions                                → App Governance
Files at rest / activities in Box, Salesforce (via its API) → App connector (out of band, not real time)
"Data encryption policy"                                   → Customer Key, NOT Defender for Cloud Apps
```

→ [[SaaS Application Discovery and Control]]

### Inbound vs. outbound building blocks

```
INBOUND (internet → your VM/app)
  One VM, simple             → Public IP on NIC + NSG allow 80/443 (default DenyAllInBound)
  Many VMs, L4               → Public [[Azure Load Balancer]] + NSG
  Web app needing L7/OWASP   → App Gateway / Front Door + WAF
  Through a central firewall → Azure Firewall DNAT (+ network rule)
  Admin RDP/SSH              → Azure Bastion (no public IP on the VM)
OUTBOUND (your VMs → internet)
  Plain SNAT, scale          → NAT Gateway (outbound ONLY, never inbound)
  Filter by FQDN/category    → Azure Firewall application rule
  Filter by IP/port          → Azure Firewall network rule / NSG outbound rule
GROUPING
  Rules by VM role           → ASG (only works inside an NSG rule)
```

→ [[Network Security Group]], [[Azure Firewall]]

### VM admin access (SSH/RDP)

```
Securely SSH/RDP into Azure VMs from anywhere, no public IP, no open 22/3389?
  → Azure Bastion   (Premium = session recording / private-only)
Shrink the exposure window on a direct path that still exists?
  → JIT VM access (Defender for Servers P2), a complement, not the access solution
Filter which IPs/ports reach a subnet?
  → NSG (building block)
Route/inspect OUTBOUND internet traffic?
  → Forced tunneling / Azure Firewall (unrelated to inbound admin access)
Network-level or per-app private access for many resources?
  → VPN Gateway / Entra Private Access
```

"Protecting SSH **access**" = Bastion. "Reduce **exposure** of open management ports" = JIT. → [[Azure Bastion]], [[Securing IaaS and PaaS Services]]

### Endpoints: baselines, BitLocker, mobile data, IoT ports

```
Deploy/update a security baseline across devices → Intune security baselines
  (OSA = framework, Autopilot = provisioning, Purview = data)
BitLocker, Entra-joined Windows VMs/VDI, no agent → Intune disk encryption policy
  (ConfigMgr needs its client agent; SSE = platform layer; Defender for Storage = threats)
Client data on mobile devices                    → Conditional Access + app protection policies
  (UEBA detects, it doesn't manage data)
IoT Hub ports                                    → MQTT 8883 · AMQP 5671 · WebSockets/HTTPS 443 · never 80
```

Intune isn't mobile-only. It manages Windows 10/11 including Entra-joined Azure VMs (VDI). → [[Intune]], [[Securing Server and Client Endpoints]], [[IoT Device Authentication and Transport Security]]

### Windows app control: App Control for Business vs. AppLocker

```
Default choice (Microsoft): App Control for Business, wherever possible

Block .ps1 / .vbs / .js                     → EITHER
Block .exe / .msi / .dll / .appx            → EITHER
Block .bat / .cmd                           → AppLocker   (App Control scripts = ps1/vbs/js only)
Block drivers (.sys) / kernel-mode code     → App Control
Only reputable apps (no hand-written rules) → App Control (Intelligent Security Graph)
Trust whatever Intune/ConfigMgr deploys     → App Control (Managed Installer)
Different rules per USER on shared PC / VDI → AppLocker   (App Control = device-wide)
Windows 8/8.1 / Server 2012                 → AppLocker   (App Control = Win10 / Server 2016+)
Strongest + per-user tweaks                 → BOTH (App Control baseline + AppLocker per-user)

Which tools manage it?  Intune · ConfigMgr · Group Policy · PowerShell → BOTH
  Built-in (template) policies in Intune/ConfigMgr → App Control only
  AppLocker in Intune → custom OMA-URI only
```

"App Control" in a **Defender for Cloud Apps** question = Conditional Access App Control (SaaS sessions), not Windows. → [[App Control for Business and AppLocker]]

### Purview or not?

```
Question is about DATA (PII, documents, email, records)?
  Classify / label / encrypt           → Purview Information Protection (sensitivity labels)
  Stop sharing / USB / upload          → Purview DLP (Endpoint DLP needs MDE onboarding)
  Employee stealing data (resigning)   → Purview Insider Risk Management
  Keep N years / delete / records      → Data Lifecycle / Records Management
  Litigation / legal hold              → eDiscovery
  Who did what in M365                 → Audit
  Compliance score vs. GDPR/ISO        → Compliance Manager
  Catalog / lineage / scan estate      → Data Map / Unified Catalog (on-prem → SHIR)
  Harassment in chats                  → Communication Compliance
  Stop two groups talking              → Information Barriers
  Person asks for their own data       → Priva (not Purview)
Question is about THREATS (attack, malware, anomaly, compromised)?
  Shadow IT / app discovery / anomaly  → Defender for Cloud Apps
  Risky sign-in                        → Entra ID Protection
  Endpoint / email / AD attacks        → Defender for Endpoint / Office 365 / Identity
  Correlate + hunt                     → Sentinel / Defender XDR
```

"Threat" in the stem rules out Purview. → [[Purview]], [[SaaS Application Discovery and Control]]

### Global vs. regional load balancing

```
HTTP(S)?
  Global   → Front Door        (WAF, caching, TLS offload, Anycast)
  Regional → Application Gateway (WAF, VNet)
Not HTTP (TCP/UDP)?
  Global   → Traffic Manager (DNS) / cross-region Load Balancer (anycast IP, instant failover)
  Regional → Azure Load Balancer
"DNS-based" → Traffic Manager, always
Traffic Manager routing:
  Primary + backup (DR, with Site Recovery) → Priority
  Lowest latency                            → Performance
  Country / data sovereignty                → Geographic (use nested profiles for HA)
  % split, canary                           → Weighted
  Office IP ranges                          → Subnet
  Several IPs at once                       → Multivalue
```

Traffic Manager never sees the traffic, so it's never the WAF/TLS answer. → [[Azure Traffic Manager]], [[Front Door and Application Gateway]]

### External identities: B2B collaboration vs. direct connect vs. External ID

```
Customers / consumers sign up to your app          → Entra External ID, EXTERNAL tenant  (B2C = legacy, no new sales since May 2025)
Partner needs your apps / SharePoint / Teams team  → B2B collaboration (guest object, allowed by default)
  partner on Okta / AD FS                          → + SAML/WS-Fed federation
  partner has no IdP                               → + email one-time passcode
Other Entra org, TEAMS SHARED CHANNELS, no guests  → B2B direct connect (both sides opt in, trust their MFA)
Own company, many tenants, auto add/remove users   → Cross-tenant synchronization
Stop OUR users using foreign tenant accounts       → Tenant restrictions v2 (Universal TR via Global Secure Access)
Partner MANAGES our Azure resources                → Azure Lighthouse (not B2B)
```

→ [[External Identities (B2B and B2C)]]

### Global Secure Access: Private vs. Internet Access

```
Internal app (file share, RDP, SSH, on-prem web)   → Entra PRIVATE Access
  fast VPN migration, IP/FQDN ranges              → Quick Access
  CA policy per app (target state)                → per-app access
  web app only, browser, no client                → Application Proxy
Internet / SaaS browsing, category/FQDN filtering  → Entra INTERNET Access (security profile linked to CA)
M365 only from secured network, no IP lists        → Compliant Network (Microsoft traffic profile, P1/P2)
Block personal / foreign-tenant M365 accounts      → Universal Tenant Restrictions
East-west Azure traffic / VM egress                → Azure Firewall / NSG, not GSA
```

→ [[Global Secure Access]], [[Microsoft Entra Application Proxy]]

### P2S VPN protocol by OS

```
OpenVPN → Windows, macOS, iOS, Linux, ANDROID   (all 5; only one with Android; only one with Entra ID auth)
IKEv2   → Windows, macOS, iOS, Linux            (everyone except Android)
SSTP    → Windows ONLY                          (TCP 443, max 128 clients)
"Only X and Y can use <protocol>" → TRUE only if X and Y is the WHOLE row
```

→ [[VPN Gateway]]

### WAF rule set

```
Attack technique in the request (SQLi, XSS, request smuggling, RCE, LFI/RFI, Log4j, web shells, OWASP) → MANAGED rule set (DRS)
Who / where / how often (IP, country, rate limit, header, URI)                                        → CUSTOM rule
Bots, scrapers, known-malicious IPs                                                                   → BOT PROTECTION rule set
Order: HTTP DDoS rule set (if on) → custom rules → DRS / CRS (anomaly score ≥ 5 blocks)

DRS or CRS?
  New policy, either host            → DRS 2.2 (OWASP CRS + Microsoft Threat Intelligence)
  Front Door                         → DRS only, needs Premium (Standard = custom rules only)
  Application Gateway on CRS 3.2     → supported but legacy, plan the move to DRS 2.2
  Application Gateway on CRS 3.1/3.0 → upgrade now, support ends February 26, 2027
```

→ [[Azure Web Application Firewall]]

### Secure Score vs. recommendations

```
List / fix / remediate / assign owner / exempt    → Defender for Cloud RECOMMENDATIONS
Measure / track / KPI / compare / target %        → SECURE SCORE
Azure/AWS/GCP resources                           → Defender for Cloud score (Azure portal; risk-based Cloud Secure Score in Defender portal)
Identity / MFA / devices / M365 / SaaS            → Microsoft Secure Score (Defender portal)
ISO / PCI / NIST %                                → Regulatory compliance dashboard
```

→ [[Secure Score Cheat Sheet]]

### Compliance framework (ISO 27001 etc.): which tool?

```
Assess / monitor / report % compliant (cloud)     → Defender for Cloud regulatory compliance (add the standard)
Enforce / audit / deny settings                   → Azure Policy built-in regulatory initiative
Deploy a governed environment repeatedly          → Landing zone / Deployment Stacks + Template Specs
                                                    (Azure Blueprints = legacy, retiring 31 Jan 2027)
M365 / process / people controls                  → Purview Compliance Manager
Microsoft's own ISO/SOC reports                   → Service Trust Portal
```

→ [[Azure Blueprints]], [[Assigning Regulatory Compliance Standards]], [[Azure Policy]]

### Microsoft 365 encryption: DKE or not?

```
Microsoft must NEVER be able to decrypt, small top-secret set   → Double Key Encryption
Keys must stay on-prem / in-country under sole control           → Double Key Encryption
We manage/revoke keys for ALL M365 data at rest                  → Customer Key (features keep working)
Our own key behind sensitivity labels, features must work        → BYOK label key
Needs co-authoring / search / eDiscovery / Copilot / Teams chat  → NOT DKE
```

→ [[Double Key Encryption (DKE)]], [[Microsoft 365 Customer Key]]

### Azure encryption at rest: CMK, double or infrastructure?

```
We must own / rotate / revoke the key?
  ↓
Customer-managed key in Key Vault (purge protection, MI with Get/Wrap/Unwrap)

We must have TWO encryption layers?
  ↓
Storage account         → infrastructure encryption (Microsoft key, ONLY at account creation)
Managed disks           → double encryption at rest (CMK + platform key via disk encryption set)
Synapse workspace       → double encryption using CMK (Security tab, ONLY at workspace creation)
Cosmos DB               → add CMK (it IS the second layer)
Azure Data Explorer     → double encryption (ONLY at cluster creation)

Synapse with a SQL pool?
  CMK + double encryption        → ONE workspace setting, at creation
  Dedicated SQL pool encryption  → TDE, per pool
  Data lake files                → storage account CMK / infrastructure encryption
  Standalone pool (formerly SQL DW) → TDE protector on the logical SQL server

Temp disk + caches too?       → encryption at host
Microsoft must never decrypt? → NOT CMK: DKE (M365) / client-side / Always Encrypted
```

→ [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]], [[Azure Synapse Analytics]], [[Azure Storage Security]]

### Securing an AI service (Foundry / Azure OpenAI): which control?

```
Just "encrypt data at rest", least effort      → Nothing to add: Microsoft-managed key is on by default
We must own / rotate / revoke the key          → CMK in Key Vault (= BYOK in the AI docs)
Key made in OUR on-prem HSM                    → BYOK import into Key Vault / Managed HSM, then CMK
Single-tenant HSM mandate                      → CMK in Managed HSM
Double / infrastructure encryption offered?    → Distractor for AI services
No API keys / leaked key                       → Disable local auth + managed identity (+ Azure Policy)
Who may build vs. deploy vs. only call         → Foundry RBAC, narrowest scope
Identity reads/writes too much data            → Data-plane RBAC on the store (Reader on one container)
No public endpoint                             → Public access off + private endpoint
Agents must not send data anywhere             → Managed VNet: allow only approved outbound (creation-only)
Block jailbreak / hidden instructions          → Guardrails + Prompt Shields (blocks inline)
Alert the SOC / inventory AI                   → Defender for Cloud AI threat protection + AI-SPM
Only approved / no preview models              → Azure Policy: approved models / eligibility requirements
AI shows data users shouldn't see              → Fix source permissions, then AI Search document-level access
```

→ [[Securing AI Services (Microsoft Foundry)]], [[AI and Copilot Security Architecture]]

### Enterprise Access Model: is it the answer?

```
"Model / framework" for privileged access, replaces Tier 0/1/2   → Enterprise Access Model
Prioritized plan to secure privileged access fast                → RaMP
Principles (verify explicitly, least privilege, assume breach)   → Zero Trust
Specific control (JIT roles / admin workstation / MFA policy)    → PIM / PAW / Conditional Access
Benchmark of controls for Azure resources                        → MCSB
```

→ [[Privileged Access Tier Models]]

### Entra ID Protection vs. Defender for Identity

```
Attack on ON-PREMISES AD (domain controllers, Kerberos, NTLM, lateral movement)
  → Defender for Identity (sensors on DCs, alerts for the SOC)
Risky CLOUD sign-in or leaked password (Entra ID)
  → Entra ID Protection (risk score, needs P2)
       Act on the risk: MFA, password change, block → Conditional Access
Hybrid: both, joined in Defender XDR

Leaked credentials for SYNCED users?
  Sign-in uses PHS                 → already detected
  Sign-in uses PTA or AD FS        → ALSO enable PHS (sign-in method stays the same)
  Auto-fix                         → P2 user risk CA policy: require password change
  Hybrid reset reaches AD          → SSPR password writeback
Block weak / banned passwords      → Entra Password Protection (DC agent + proxy), not leaked credentials
```

→ [[Microsoft Defender for Identity]], [[Identity Protection]]

### Identity sync vs. External ID

```
YOUR employees in on-prem AD need cloud access     → Entra Sync
     new / disconnected forests / HA                → Cloud Sync
     PTA setup / device writeback / complex rules   → Connect Sync
Your other ENTRA tenant's users                     → Cross-tenant synchronization
PARTNERS                                            → External ID B2B
CUSTOMERS                                           → External ID external tenant
```

→ [[Entra Connect and Cloud Sync]], [[External Identities (B2B and B2C)]]

### Hybrid sign-in when on-premises is down

```
Must sign in to Microsoft 365 with no on-prem  → PHS
PTA or AD FS must stay                         → ALSO enable PHS as a backup (switch by hand)
More PTA agents                                → covers one failed agent, not a lost site
```

→ [[Entra Connect and Cloud Sync]]

### Data residency vs. sovereignty

```
Data must STAY in a country or region          → Azure Policy: Allowed locations
Provider must NOT be able to read it           → Your own keys (Managed HSM or external keys)
Microsoft support must ask first               → Customer Lockbox
Protect data while it is being processed       → Confidential computing
```

→ [[Compliance and Privacy]], [[Key Vault]], [[Customer Lockbox]], [[Confidential Computing Enclaves]]

### API rate limit vs. quota

```
Stop short bursts (429)                        → Rate limit
Cap the total per month or per partner (403)   → Quota
```

→ [[API Management and Security]]

### Threat modeling steps

```
Define requirements → Diagram (DFD) → IDENTIFY threats (STRIDE) → Mitigate → Validate
(Learn 4 phases: Design → Break (STRIDE) → Fix → Verify)
```

→ [[Threat Modeling]]

### Android management

```
Personal phone, enroll OK          → Work profile (personally owned)
Personal phone, no enrollment      → App protection policies (MAM)
Corporate + personal use           → COPE
Corporate, work only               → Fully managed
Kiosk / single purpose             → Dedicated
No Google services                 → AOSP
Device administrator               → legacy, never the answer
```

→ [[Android Enterprise]]

### Backup and DR

```
Restore data to a point in time (ransomware, deletion)       → Azure Backup → Recovery Services vault
Keep running in another region                               → Site Recovery (configured in a Recovery Services vault)
Blobs / Disks / PostgreSQL / AKS                             → Backup vault
Attacker must not delete backups                             → Immutable vault (locked) + soft delete
One admin must not disable protection                        → MUA via Resource Guard
Restore in the paired region                                 → GRS vault + Cross Region Restore
```

→ [[Recovery Services Vault]], [[Azure Site Recovery]], [[Resource Guard]]

### Remote access to an on-premises app

```
Internal WEB app, browser, no client, no VPN          → Entra Application Proxy (Entra pre-auth + CA)
  old Windows-auth app needs SSO                      → App Proxy + Kerberos constrained delegation
  block downloads on unmanaged devices                → App Proxy + Conditional Access App Control
SMB / RDP / SSH / any TCP-UDP                         → Entra Private Access (GSA client)
Public, anonymous web app                             → Front Door / App Gateway + WAF (not App Proxy)
Whole network for IT admins                           → Private Access or VPN Gateway
```

→ [[Microsoft Entra Application Proxy]], [[Global Secure Access]], [[Front Door and Application Gateway]]

### Hybrid: Arc or the Azure Stack family?

```
Govern / protect EXISTING servers, any hardware, any cloud   → Azure Arc (+ Defender for Servers)
Data residency, an Azure region is fine                      → Public Azure + Policy allowed locations
Run VMs / AKS on my own validated servers, run from Azure    → Azure Local (formerly Azure Stack HCI)
Own Azure instance on-site, FULLY disconnected / air-gapped  → Azure Stack Hub (identity: AD FS)
Edge AI inference / pre-process data before upload          → Azure Stack Edge
Small device or sensor runtime                               → Azure IoT Edge
```

→ [[Azure Stack]], [[Azure Arc]], [[Azure Landing Zones]]

### Insider Risk Management: what to set up

```
Departing employees taking data          → Data theft by departing users + HR connector (trigger = resignation date)
Leaks of sensitive files                 → Data leaks template + high-severity DLP policy (trigger = DLP alert)
USB copy / print / personal cloud upload → Onboard devices to Purview (device indicators)
Users disabling security tools           → Security policy violations + Defender for Endpoint
Executives / admins watched more closely → Priority user groups
Reviewer must not see file content       → Analysts role group (Investigators see content)
Hide names during review                 → Pseudonymization (on by default)
Tighten DLP / CA for risky users         → Adaptive Protection
Hand case to legal                       → Escalate to eDiscovery (Premium)
```

→ [[Insider Risk Management]], [[Purview Data Loss Prevention]], [[eDiscovery]]

### Which kind of attack test?

```
Do users fall for phishing / consent prompts?      → Attack simulation training (Defender for Office 365 Plan 2)
Third-party phishing tool's mail is quarantined    → Advanced delivery policy (third-party phishing simulations)
Analysts need malicious mail unfiltered            → Advanced delivery policy (SecOps mailbox)
Test Azure DDoS Protection                         → Approved simulation partners only, own protected public IPs
Pen test Azure resources                           → Allowed, no pre-approval; follow Rules of Engagement; no DoS
How could an attacker reach crown jewels?          → Attack path analysis / Security Exposure Management
Unknown internet-facing assets                     → Defender EASM
Design flaws before building                       → Threat modeling
Rehearse the incident response plan                → Tabletop exercise
Resilience to outages                              → Azure Chaos Studio
```

→ [[Attack Simulation Training]], [[DDoS Protection]], [[Microsoft Security Exposure Management]], [[Threat Modeling]]

### Azure networking basics: which piece?

```
Isolate a workload's network                     → VNet (one region), split into subnets
Block traffic between tiers in one VNet          → NSG (+ ASG) on the subnets
Send traffic somewhere else (e.g. via firewall)  → Route table (UDR), 0.0.0.0/0 → firewall IP
Connect two VNets                                → VNet peering (NOT transitive)
Spoke A ↔ Spoke B                                → UDR via hub Azure Firewall (or AVNM / Virtual WAN)
Spokes share the hub's VPN/ER gateway            → Gateway transit + use remote gateways
Office ↔ Azure over internet                     → VPN Gateway site-to-site
Office ↔ Azure private circuit                   → ExpressRoute (+ MACsec / IPsec if encryption needed)
Outbound internet, simple                        → NAT Gateway
Outbound internet, inspected                     → Azure Firewall
PaaS without public exposure                     → Private endpoint + private DNS zone
On-prem resolves private endpoint names          → Azure DNS Private Resolver
```

→ [[Azure Networking Crash Course]], [[Network Security Group]], [[Private Link]], [[Azure Virtual Network Manager]]

### Service endpoint, private endpoint or Private Link service?

```
YOU offer a service to other VNets / tenants (overlapping IPs, approve each)  → Private Link service (+ their private endpoints)
Reach PaaS from on-prem (VPN / ExpressRoute) or peered VNets                 → Private endpoint + private DNS zone
"Disable public network access" / "private IP" / no public endpoint         → Private endpoint
Only one subnet, lowest cost, public endpoint acceptable, no DNS change     → Service endpoint (+ VNet rule on resource)
Only the app subnet may reach a database VM or Managed Instance              → NSG: allow app subnet, deny VirtualNetwork
Only the app subnet may reach Azure SQL, privately                          → Private endpoint + public access off + NSG (network policies on)
Subnet may reach ONLY approved storage accounts                             → Service endpoint policy
Private endpoint exists but app still gets the public IP                    → Private name resolution (privatelink zone, VNet link, DNS Private Resolver)
Web app must call a private backend (outbound)                              → App Service VNet integration
Users must reach the web app privately (inbound)                            → Private endpoint on the app
```

→ [[Service Endpoint vs Private Endpoint vs Private Link]], [[Private Link]], [[Securing IaaS and PaaS Services]]

### Conditional Access: which feature?

```
No P1, want baseline MFA with zero config              → Security defaults
Need conditions / exceptions                           → Conditional Access (turn security defaults off)
Admins must use phishing-resistant MFA                 → Grant: authentication strength, target built-in roles
Block MFA bypass via old protocols                     → Condition: client apps (EAS + other) → Block legacy auth
Device code phishing                                   → Condition: authentication flows → block device code flow
Only managed, healthy PCs                              → Grant: require compliant device
BYOD phones, data only in protected apps               → Grant: require app protection policy
Unmanaged device: read but no download                 → Session: app enforced restrictions / CA App Control
Stolen session token replayed elsewhere                → Session: token protection
Disabled user still has access for an hour             → Continuous access evaluation
Mid-session IP change must block                       → CAE strict location enforcement
Stronger auth only for one SharePoint site / PIM role  → Authentication context
Require MFA to edit CA policies                        → Protected Actions
Service principal only from our IPs                    → CA for workload identities (Workload ID Premium)
Test impact before enforcing                           → Report-only (+ insights workbook)
Why was this user blocked?                             → What If tool / sign-in logs
New apps keep escaping policies                        → Zero Trust design: All resources + personas
```

→ [[Conditional Access]], [[Conditional Access Policy Components]], [[Conditional Access Design and Deployment]], [[Continuous Access Evaluation]], [[Authentication Context]]

### Which Defender product?

```
What is being attacked?
  Laptops, phones, servers (agent)            → Defender for Endpoint (servers: via Defender for Servers)
  Email, Teams, SharePoint links/files        → Defender for Office 365
  On-prem AD / domain controllers             → Defender for Identity
  Cloud sign-in / user risk                   → Entra ID Protection (not Defender)
  SaaS apps, shadow IT, OAuth apps            → Defender for Cloud Apps
  OT / ICS / factory network                  → Defender for IoT
  Unknown internet-facing assets              → Defender EASM

Azure / AWS / GCP resource?                   → Defender for Cloud plan:
  Weak settings, attack paths                 → Defender CSPM (free: Foundational CSPM)
  VMs (JIT, FIM)                              → Defender for Servers P2
  Containers / images                         → Defender for Containers
  SQL, PostgreSQL, MySQL, Cosmos DB           → Defender for Databases
  Blob malware on upload                      → Defender for Storage
  Key Vault odd access                        → Defender for Key Vault
  Suspicious ARM operations                   → Defender for Resource Manager
  Web app / dangling DNS                      → Defender for App Service
  APIs in API Management                      → Defender for APIs
  AI jailbreak / prompt injection             → Defender for AI Services

Tie it all into one incident                  → Defender XDR (+ Sentinel for non-Microsoft sources)
```

→ [[Defender Cheat Sheet]], [[Microsoft Defender]], [[Cloud Workload Protection (CWPP)]]

### Defender for Cloud alert handling

```
Alert is expected noise (approved scanner)    → Suppression rule (management group: Azure Policy)
One alert is a false positive                 → Dismiss it
Recommendation doesn't apply to a resource    → Exemption (not suppression)
Evaluate + remediate, minimal development     → Workflow automation → Logic App
Security team must get Medium+ emails         → Email notifications (roles / addresses, minimum severity)
Show in the SOC queue                         → Defender portal (built in, two-way status sync)
Into Sentinel                                 → Tenant-based Defender for Cloud connector (drop the legacy one)
Into Splunk / QRadar                          → Continuous export → Event Hubs
Test the pipeline                             → Sample alerts
```

→ [[Defender for Cloud Alerts]], [[Defender for Cloud Workflow Automation]], [[Defender for Cloud REST API]]

### Automating Entra ID / Microsoft 365

```
Playbook must disable user / revoke sessions  → Logic App → Microsoft Graph
Unattended script, no user                    → Application permissions + admin consent
Runs in Azure, no secret                      → Managed identity (assign Graph app role via PowerShell/API)
Runs in GitHub / other cloud                  → Workload identity federation
Old AzureAD / MSOnline scripts                → Microsoft Graph PowerShell SDK
Which app read mailboxes via the API?         → Microsoft Graph activity logs
Query Azure resources, not users              → Azure Resource Graph
```

→ [[Microsoft Graph]], [[Managed Identities]], [[Workload Identity Federation]], [[Azure Resource Graph]]

### Key Vault: secret, key or certificate?

```
App must read a password / connection string      → Secret (+ managed identity, Key Vault Secrets User)
Azure service needs a customer-managed key        → Key (wrap/unwrap; service identity = Crypto Service Encryption User)
Sign or encrypt, private key must never leave     → Key (no export) — HSM type if compliance needs hardware
TLS cert that renews itself                       → Certificate from DigiCert / GlobalSign + AutoRenew
Cert from our internal CA                         → Certificate: CSR → CA signs → merge (no auto-renew)
App needs the PFX file                            → Certificate with an exportable key, read via its secret
Rotate a key automatically                        → Key rotation policy + versionless key URI
Rotate a secret automatically                     → Event Grid SecretNearExpiry → Function / Logic App
Keys generated in our own HSM                     → BYOK import (Premium / Managed HSM)
Release key only to a confidential VM             → Key with release policy (secure key release)
Auditors list items but can't read values         → Key Vault Reader
Contributor could read secrets                    → Switch from access policies to Azure RBAC
Non-secret settings / feature flags               → Azure App Configuration (not Key Vault)
```

→ [[Key Vault Secrets, Keys and Certificates]], [[Key Vault]], [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]]

### Securing a privileged account: which control?

```
Admin uses the same account for email               → Separate, cloud-only admin account
Admin account synced from on-prem AD                → Cloud-native account for Entra roles
Standing Global Admin                               → PIM eligible (only break-glass stays permanent active)
Too many Global Admins                              → Fewer than 5; least-privileged roles instead
Phishing-resistant MFA for admins at sign-in        → CA on directory roles + authentication strength
Phishing-resistant MFA at ACTIVATION                → PIM: require authentication context → CA policy with strength
Fresh reauth every activation                       → Auth context CA policy: sign-in frequency "Every time"
Activate only from a managed / admin device         → Auth context CA policy: require compliant device (PAW)
Two-person rule for Global Admin                    → PIM: require approval (2+ approvers)
Audit trail / change record                         → PIM: justification + ticket number
Short privilege window                              → PIM: max activation 1–2 h for Tier 0
Many roles to activate at once                      → PIM for Groups
Roles granted outside PIM / stale admins            → PIM security alerts
Admins keep access they no longer need              → Access reviews + time-bound eligibility
MFA outage / lockout                                → 2+ emergency accounts: passkey/CBA, excluded, alert on use
```

→ [[Privileged Account Hardening]], [[PIM]], [[Authentication Context]], [[Conditional Access Design and Deployment]]
