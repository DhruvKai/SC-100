---
tags:
  - sc100
type: cheat-sheet
domain:
  - infrastructure
aliases:
  - Infrastructure Checklist
  - Domain 3 Topics
  - Infrastructure revision
---

# Infrastructure Topics

> [!IMPORTANT]
> - **Every topic in exam domain 3** (infrastructure, 25–30% of the exam), with a link and the one fact to remember.
> - **⭐ = start here.** Endpoints and SaaS, PaaS and IaaS come first.
> - **Ask one question first: what is being protected?** A device, a server, a cloud resource, a network, or a factory.
> - **Exam trap:** the wrong options are good products for a **different** thing. Name the thing, then choose.

## How to Use This Page

1. Read the fact. Can you explain it without opening the note? Tick the box.
2. If not, open the note and read its top box.
3. After each section, do the matching part of [[MCQ Practice]].

Same topics in Microsoft's wording: [[Exam Objectives]]. Day by day: [[Study Plan]].

---

## 1. Server and Client Endpoints

**Test yourself:** [[MCQ Practice]], Part 1.

- [ ] ⭐ [[Securing Server and Client Endpoints]] — company device → manage the **device**. Personal device → protect the **apps**
- [ ] ⭐ [[Defender for Cloud vs Defender for Endpoint]] — a device or a cloud resource? SQL is always Defender for **Cloud**
- [ ] ⭐ [[Microsoft Defender for Endpoint]] — Plan 1 prevents. Plan 2 adds **EDR**
- [ ] ⭐ [[Intune]] — says if a device is healthy. Conditional Access uses the answer
- [ ] ⭐ [[Windows LAPS]] — a different local admin password on every machine
- [ ] [[Android Enterprise]] — personal phone → work profile. No enrollment → app protection policy
- [ ] [[App Control for Business and AppLocker]] — only approved apps run. Rules per user → AppLocker
- [ ] [[Defender for Endpoint Web Protection]] — blocks websites on the device, on any network
- [ ] [[Trusted Platform Module (TPM)]] — keeps keys in hardware. Doesn't make a device compliant
- [ ] [[Azure Update Manager]] — patches **servers**. Laptops → Intune
- [ ] [[Security Updates and Patch Management]] — Defender for Cloud **reports** a missing patch. It doesn't install it
- [ ] [[Microsoft Configuration Manager]] and [[WSUS]] — the on-premises way
- [ ] [[SCEP Certificate Infrastructure]] — gives each device its own certificate

---

## 2. SaaS, PaaS and IaaS

**Test yourself:** [[MCQ Practice]], Parts 2 and 3.

### Virtual machines and platform services

- [ ] ⭐ [[Securing IaaS and PaaS Services]] — IaaS: secure the machine. PaaS: secure **who can reach it** and how they sign in
- [ ] ⭐ [[Service Endpoint vs Private Endpoint vs Private Link]] — "from on-premises" or "private address" → **private endpoint**
- [ ] ⭐ [[Azure Bastion]] — RDP and SSH with no public IP. JIT only shortens the time a port is open
- [ ] [[Shared Responsibility Model]] — data, users and access are always **your** job
- [ ] [[Private Link]] — set up but still going public? Check **DNS**
- [ ] [[Azure App Service]] — VNet integration is **outbound only**
- [ ] [[Azure Functions]] — code that runs on an event. Low-code → Logic Apps
- [ ] [[Azure SQL Security]] — masking isn't encryption. Hide it from admins → **Always Encrypted**
- [ ] [[Azure Storage Security]] — sign in with Entra ID, not the account key
- [ ] [[Key Vault]] — soft delete **and** purge protection

### Web apps

- [ ] ⭐ [[Azure Web Application Firewall]] — detection mode **blocks nothing**
- [ ] [[Front Door and Application Gateway]] — global or one region. Private backend → Front Door **Premium**
- [ ] [[API Management and Security]] — a subscription key isn't proof of identity. Add OAuth
- [ ] [[Azure CDN]] — speed, not web attack protection

### SaaS

- [ ] ⭐ [[SaaS Application Discovery and Control]] — stop a download live → **session policy**
- [ ] [[Securing Microsoft 365]] — email and files → Defender for Office 365

### Containers

- [ ] ⭐ [[Container and Kubernetes Security]] — **Azure Policy prevents**, Defender for Containers **detects**
- [ ] [[ACR Tasks]] — rebuilds images when the base image changes. Doesn't scan

### AI services

- [ ] ⭐ [[Securing AI Services (Microsoft Foundry)]] — private endpoint = who gets **in**. Managed network = what goes **out**
- [ ] [[AI and Copilot Security Architecture]] — Prompt Shields **blocks**. Defender for Cloud **alerts**

---

## 3. IoT and Factories (OT)

**Test yourself:** [[MCQ Practice]], Part 3.

- [ ] ⭐ [[IoT Device Authentication and Transport Security]] — one certificate per device. Stolen → disable it in **IoT Hub**
- [ ] ⭐ [[OT and ICS Security]] — listen only. Never scan or install agents in a factory
- [ ] [[Azure IoT Edge]] — runs cloud software on site, also as a gateway for old devices
- [ ] [[Azure Sphere]] — retiring. Know the name, don't choose it for new designs

---

## 4. Networks and Secure Access

**Test yourself:** [[MCQ Practice]], Part 2.

- [ ] ⭐ [[NSG vs Azure Firewall]] — address and port → NSG. Website names → firewall
- [ ] ⭐ [[Network Security Architecture]] — match the control to the threat
- [ ] ⭐ [[Global Secure Access]] — people. Private Access = **in** to our apps, Internet Access = **out** to the web
- [ ] [[Evaluating Network Security and SSE Solutions]] — ask **who** is connecting to **what**
- [ ] [[Azure Networking Crash Course]] — start here if subnets and routes feel shaky
- [ ] [[Network Security Group]] — the lowest number wins. The whole network is allowed in by default
- [ ] [[Azure Firewall]] — network rules run **before** application rules
- [ ] [[Azure Firewall Manager]] — one policy for many firewalls
- [ ] [[DDoS Protection]] — expert help or money back → **Network Protection**
- [ ] [[Azure Virtual Network Manager]] — admin rules are checked **before** NSGs
- [ ] [[Network Security Perimeter]] — one fence around many PaaS services
- [ ] [[VPN Gateway]] — whole office = site-to-site. One device = point-to-site
- [ ] [[Azure ExpressRoute]] — private, but **not encrypted** by default
- [ ] [[Azure Virtual WAN]] — many branches, one managed hub
- [ ] [[Microsoft Entra Application Proxy]] — internal **web** apps without a VPN
- [ ] [[External Identities (B2B and B2C)]] — partner access across tenants. No guest accounts → **B2B direct connect**
- [ ] [[Azure Load Balancer]] and [[Azure Traffic Manager]] — spread TCP and UDP traffic, or answer by DNS
- [ ] [[Virtual Network TAP]] and [[Network Watcher and Lighthouse|Network Watcher]] — copy traffic, or find out why it's blocked

---

## 5. Posture: Finding Weak Settings

**Test yourself:** [[MCQ Practice]], question 20.

- [ ] ⭐ [[Security Posture Assessments]] — free: score and recommendations. Paid: **attack paths**, agentless scanning
- [ ] ⭐ [[Cloud Workload Protection (CWPP)]] — one paid plan per resource type. No plan, no alerts
- [ ] ⭐ [[Azure Arc]] — connect servers outside Azure **first**, then protect them
- [ ] [[Microsoft Defender for Cloud]] — finds weak settings **and** catches attacks
- [ ] [[CSPM and CWPP]] — unlocked door, or burglar inside
- [ ] [[Microsoft Cloud Security Benchmark (MCSB)]] — the checklist. Defender for Cloud measures it
- [ ] [[Secure Score Cheat Sheet]] and [[Security Scoring Dashboards]] — two products say "Secure Score". Look at **what** is scored
- [ ] [[Defender for Cloud Recommendations]] and [[Defender for Cloud Alerts]] — could be attacked, or is being attacked
- [ ] [[Secure Score Mechanics]] — one fix may not move the score. The resource must pass **everything** in that control
- [ ] [[Azure Resource Graph]] — search all your resources. It only reads
- [ ] [[Defender for APIs]] — detects attacks on your APIs. To block → WAF or API Management
- [ ] [[Assigning Regulatory Compliance Standards]] — ISO or PCI must be **added**. MCSB is already on
- [ ] [[Microsoft Security Exposure Management]] — fix the **choke point** first
- [ ] [[External Attack Surface Management (EASM)]] — internet assets you **don't know** you own
- [ ] [[Azure to AWS Site-to-Site VPN]] — checking AWS settings needs a **connector**, not a VPN
- [ ] [[Azure Stack]] — Azure in your own building

---

## 6. Learn These Next to It: Ransomware and Backup

Another exam domain, but it protects the same servers and storage. **Test yourself:** [[MCQ Practice]], Part 4.

- [ ] ⭐ [[Ransomware Resiliency and BCDR]] — **recover → limit → prevent**
- [ ] ⭐ [[Immutable Vault vs Resource Lock]] — enable, test, then **lock last**
- [ ] ⭐ [[Azure Backup]] — gets data **back**. Site Recovery keeps you **running**
- [ ] [[Recovery Services Vault]] — set redundancy **before** the first backup
- [ ] [[Resource Guard]] — two people are needed to weaken backups
- [ ] [[Azure Site Recovery]] — copies encrypted files too
- [ ] [[Azure Storage Redundancy]] — extra copies aren't a backup
- [ ] [[Microsoft Incident Response (DART)]] — **assess** first. Isolate, don't switch off

---

## 7. Practice

| Type | Where |
| --- | --- |
| **Short questions** | [[MCQ Practice]]: Parts 1, 2 and 3 for infrastructure, Part 4 for ransomware |
| **Full practice exams** | [[Exam MCQ Sets]]: three sets, 13 infrastructure questions in each |
| **Case studies** | [[Case Study 8 - Marlowe Smart Metering]] first, then [[Case Study 4 - Kestrel Precision Components]] |
| **Labs as questions** | [[Lab 09 - Managing External Attack Surface]] · [[Lab 10 - Secure Infrastructure]] · [[Lab 11 - Security Posture Management]] · [[Lab 12 - Endpoint Security]] |
| **Orders** | [[Order Questions Cheat Sheet]] |
| **Which version to pay for** | [[Free vs Premium]] · [[Licenses and Tiers]] |

## Related

- Worked examples: [[CertCrush Infrastructure 1 - Posture and Attack Paths]] · [[CertCrush Infrastructure 2 - Servers and Endpoints]] · [[CertCrush Infrastructure 3 - Factories and IoT]] · [[CertCrush Infrastructure 4 - Service Models, Containers and AI]] · [[CertCrush Infrastructure 5 - Network Review]]
- [[03 Infrastructure]] · [[Defender Cheat Sheet]] · [[Architecture Decisions]] · [[Exam Objectives]] · [[Study Plan]]
