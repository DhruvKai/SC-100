---
tags:
  - sc100
  - case-study
type: answer-key
domain:
  - best-practices
  - infrastructure
  - applications-data
aliases:
  - CS2 Answers
---

# Case Study 2: Answer Key (Meridian Health Partners)

Back to the case: [[Case Study 2 - Meridian Health Partners]] · Method and score log: [[Case Studies]]

---

## Quick Answers

| Q | Answer | Points | Topic |
| --- | --- | --- | --- |
| 1 | Ready · Govern · Adopt · Strategy | 4 | CAF methodologies |
| 2 | **B** | 1 | Landing zones, subscription vending |
| 3 | Corp · Online · Connectivity | 3 | Landing zone placement |
| 4 | **B** | 1 | Policy scope |
| 5 | Azure Firewall Premium · Azure Bastion | 2 | Hub network |
| 6 | **B, D** | 2 | PaaS private access, passwordless |
| 7 | **B** | 1 | VPN replacement (SSE) |
| 8 | **C** | 1 | Global Secure Access licensing |
| 9 | Defender for Cloud regulatory compliance · Compliance Manager | 2 | Continuous compliance |
| 10 | **B** | 1 | Compliance standard prerequisite |
| 11 | **B** | 1 | DLP |
| 12 | **C** | 1 | WAF vs. CAF vs. CASR |
| 13 | **B** | 1 | Global web protection |
| | **Total** | **21** | Pass mark for practice: **15/21 (70%)** |

---

## Question 1: CAF methodologies

**Answer:**

| Activity | Methodology | Why |
| --- | --- | --- |
| Deploy management groups and platform landing zone | **Ready** | Ready prepares the environment: landing zones. |
| Define the region policies | **Govern** | Govern defines cloud policies and enforces them (here with [[Azure Policy]]). |
| Migrate 300 VMs | **Adopt** | Adopt = migrate and modernize workloads. |
| Business justification for closing DC-East | **Strategy** | Strategy = motivations and business outcomes. |

**Distractors:** **Plan** is the digital estate, skills and the adoption plan. **Secure** runs through every phase. It is not "anything with policy in it". **Manage** is operating the workloads after deployment.

**Reading lesson:** "Policy" doesn't automatically mean Secure. Restricting **regions** is a governance and compliance policy. Secure is for things like threat protection and access control.

**Revise:** [[Cloud Adoption Framework (CAF)]] · [[Frameworks Cheat Sheet]]

---

## Question 2: Provisioning ready-to-use subscriptions

**Answer: B.** Azure landing zones with a management group hierarchy, policy-driven governance and **subscription vending**.

**Decided by:** *"New subscriptions must be provisioned with network connectivity, role assignments and policy assignments already configured"* and the problem *"take up to six weeks to be made ready"*.

| Option | Why |
| --- | --- |
| A | **Azure Blueprints is deprecated** (phased retirement from 31 July 2026, retired 31 January 2027). Microsoft points to Template Specs, Deployment Stacks and landing zones. Older questions may still offer it. |
| **B ✅** | Subscription vending creates a subscription that already has its network peering, RBAC and policy inherited from its management group. |
| C | A lock prevents deletion. It configures nothing. |
| D | Defender CSPM assesses posture. It doesn't provision anything. |

**Revise:** [[Azure Landing Zones]] · [[Azure Blueprints]] · [[Azure Policy]]

---

## Question 3: Landing zone placement

**Answer:** **Corp** · **Online** · **Connectivity**.

**Decided by:** *"Workloads that require connectivity to the on-premises datacenters must be separated from internet-facing workloads"* and *"Shared platform services, such as connectivity and identity, must be separated"*.

| Item | Placement | Why |
| --- | --- | --- |
| App reading EHR data in DC-West | **Corp** | It needs the corporate network through the hub. |
| Patient Portal | **Online** | Public-facing, needs direct internet access. |
| Hub, firewall and gateways | **Connectivity** | A platform landing zone, owned by the platform team. |

**Trap:** Sandbox is for experiments, never production. The **Identity** subscription holds domain controllers and identity services, not the hub.

**Revise:** [[Azure Landing Zones]] · [[Network Security Architecture]] · item 4 and the Corp/Online row in [[Corrected Facts]]

---

## Question 4: Where to assign Allowed locations

**Answer: B.** The intermediate root management group.

**Decided by:** *"must apply to all existing and future subscriptions and must minimize administrative effort"*.

| Option | Why |
| --- | --- |
| A | Works technically, but Microsoft's landing zone guidance is **not to assign policy at tenant root**. Use an intermediate root that you control. Tenant root assignments also hit every subscription in the tenant, including ones you don't govern. |
| **B ✅** | Every subscription under it inherits the policy, including future ones that vending places there. One assignment. |
| C | 41 assignments, and every future subscription needs another. Fails *minimize administrative effort*. |
| D | Even more assignments, and new resource groups escape the policy. |

**Note:** also exempt global services, or use the built-in "Allowed locations" with `global` added, so global resources aren't blocked.

**Revise:** [[Azure Policy Scope]] (simple decision method and traps) · [[Azure Policy]] · [[Azure Landing Zones]]

---

## Question 5: Hub network controls

**Answer:** **Azure Firewall Premium in a hub virtual network** · **Azure Bastion in the hub virtual network**.

**Decided by:** *"TLS inspection and intrusion detection and prevention (IDPS)"* and *"without the virtual machines having public IP addresses"*.

| Distractor | Why it's wrong |
| --- | --- |
| Azure Firewall Standard | No TLS inspection, and threat intelligence only (signature-based IDPS is **Premium**). |
| NSGs on every subnet | Layer 3/4 allow/deny. No TLS inspection or IDPS, and not central. |
| WAF on Application Gateway | **Inbound** web protection, not outbound inspection. |
| JIT on existing public IPs | Keeps the public IPs the requirement removes. |
| Point-to-site VPN | Brings back network-level VPN access. It's also broader than RDP/SSH to specific VMs. |
| NSG rule for home IPs | Needs public IPs and stays exposed to the internet. |

**Bastion note:** one Bastion in the hub reaches VMs in **peered** spokes. The spokes need routes through the firewall (UDRs) to meet *"Traffic between application virtual networks must pass through the central inspection point"*.

**Revise:** [[Azure Firewall]] · [[Azure Bastion]] · [[Network Security Group]] · [[Network Security Architecture]]

---

## Question 6: Patient Portal database

**Answer: B and D.**

**Decided by:** *"must not be reachable from the internet"* and *"must not use passwords, connection secrets or certificates that Meridian has to store or rotate"*.

| Option | Why |
| --- | --- |
| A | A service endpoint keeps the server's **public** endpoint. Traffic is only restricted by source subnet, so it is still internet-reachable. |
| **B ✅** | A private endpoint gives the server a private IP. Disabling public network access closes the internet path. VNet integration lets the web app reach the private endpoint. |
| C | Moves the password to Key Vault, but it is still a **password Meridian stores and rotates**. |
| **D ✅** | A managed identity is passwordless. Azure issues and rotates its credentials. |
| E | "Allow all Azure services" lets **any** Azure customer's resources through the firewall. It's a known bad setting, and it keeps the public endpoint. |

**Reading lesson:** Microsoft rewrote this requirement so that C would fail. Look for the word that rules out the half-measure: here, *store or rotate*.

**Revise:** [[Private Link]] · [[Service Endpoint vs Private Endpoint vs Private Link]] · [[Managed Identities]] · [[Azure SQL Security]] · [[Azure App Service]]

---

## Question 7: Replacing the VPN

**Answer: B.** Microsoft Entra Private Access, with an enterprise application per private app.

**Decided by:** *"PACS Viewer … desktop client … proprietary TCP protocol on port 11112"*, *"without a network-level VPN"*, *"Each application must have its own Conditional Access policy"* and *"reach only the applications that they are authorized to use"*.

| Option | Why |
| --- | --- |
| A | Application Proxy handles **web** apps (EHR Portal and Scheduling would work), but **not the PACS TCP client**. This is the trap: two of three apps fit. |
| **B ✅** | Private Access handles any TCP/UDP app through the Global Secure Access client. Per-app enterprise applications give one CA policy per app and least-privilege reach. |
| C | Internet Access is the secure web gateway for **internet and SaaS** traffic, not private apps. |
| D | Still a network-level VPN with broad reach. That is what got Meridian breached. |

**Quick Access vs. per-app:** Quick Access (one app holding many ranges) is the fast migration step. *"Each application must have its own Conditional Access policy"* requires **per-app** enterprise applications.

**Reading lesson:** The deciding fact (port 11112) was in **Existing Environment**. Whenever a question lists several apps, check every app's protocol.

**Revise:** [[Global Secure Access]] · [[Microsoft Entra Application Proxy]] · [[Evaluating Network Security and SSE Solutions]] · [[Zero Trust]]

---

## Question 8: Licensing for Private Access

**Answer: C.**

| Option | Why |
| --- | --- |
| A | **E5 doesn't include Private Access or Internet Access.** E5 (Entra ID P1/P2) includes only the **Microsoft traffic profile**. |
| B | Users already have P2 through E5. P1 or P2 is a **prerequisite**, not the Private Access licence. |
| **C ✅** | Private Access standalone, or **Entra Suite** (which also includes Internet Access, ID Governance and Verified ID). **Microsoft 365 E7** includes Entra Suite too. |
| D | Governance covers lifecycle and access reviews, not network access. |

**Reading lesson:** "All users have E5" is a setup for "do they need to buy anything?". Here the answer is yes. See Trap 2 in [[Microsoft 365 Licensing]].

**Revise:** [[Microsoft 365 Licensing]] · [[Global Secure Access]]

---

## Question 9: Continuous HIPAA assessment

**Answer:** Box 1 **Defender for Cloud regulatory compliance dashboard, with HIPAA added**. Box 2 **Purview Compliance Manager, with a HIPAA assessment**.

| Distractor | Why it's wrong |
| --- | --- |
| Compliance Manager for Azure | Compliance Manager's home is Microsoft 365. Azure resource **policy evaluation** is Defender for Cloud. |
| Service Trust Portal | Microsoft's **own** audit reports (Microsoft's side of shared responsibility). It doesn't assess **your** configuration. |
| Secure Score | A posture score, not a mapping to HIPAA controls. |
| Defender for Cloud for Microsoft 365 | Defender for Cloud assesses cloud resources (Azure, AWS, GCP), not the M365 tenant. |
| Azure Policy guest configuration | Settings inside VMs, not M365. |

**Revise:** [[Assigning Regulatory Compliance Standards]] · [[Purview Compliance Manager]] · [[Compliance and Privacy]] · [[Shared Responsibility Model]]

---

## Question 10: Prerequisite for adding HIPAA

**Answer: B.** Enable a paid Defender for Cloud plan.

**Decided by:** Existing Environment: *"Defender for Cloud is enabled … with only foundational cloud security posture management (CSPM)"*.

| Option | Why |
| --- | --- |
| A | HIPAA is a built-in standard. No custom initiative needed. |
| **B ✅** | Standards other than MCSB need **a paid plan** on the scope. Defender for Servers Plan 1 and Defender for APIs Plan 1 don't count. Defender CSPM does. |
| C | MCSB is **already** on by default. |
| D | Evidence of Microsoft's compliance, not a prerequisite for assessing yours. |

**Reading lesson:** "Foundational CSPM only" is a deliberate fact. It exists so that this question has an answer.

**Revise:** [[Assigning Regulatory Compliance Standards]] · [[Microsoft Defender for Cloud]] · [[Microsoft Cloud Security Benchmark (MCSB)]]

---

## Question 11: PHI in email

**Answer: B.** A Purview DLP policy for Exchange Online with override and business justification.

| Option | Why |
| --- | --- |
| A | Keyword rules give many false positives and have **no user override with justification**. DLP has sensitive information types for health data. |
| **B ✅** | DLP detects PHI with sensitive information types, blocks external recipients, and supports **override with business justification** and policy tips. |
| C | Insider Risk Management **scores user risk** over time. It doesn't block a message. |
| D | Encrypting all email doesn't stop sending to personal addresses, and it adds no override. |

**Licensing:** Exchange DLP is in E3 and E5, so nothing to buy.

**Revise:** [[Purview Data Loss Prevention]] (see *Block with Override: What the User Sees*) · [[Insider Risk Management]] · [[Sensitivity Labels]] · [[Mail Flow Rules]]

---

## Question 12: Independent review of one workload

**Answer: C.** The Well-Architected Framework Security pillar and its assessment.

**Decided by:** *"an independent review of the security of the Patient Portal design"*. That is **one workload**.

| Option | Why |
| --- | --- |
| A | CAF Secure is organization-wide security adoption guidance, not a workload design review. |
| B | **CASR checks the landing zone**, not one workload. |
| **C ✅** | WAF is workload-level. The Well-Architected Review (Security pillar) is the workload assessment tool. |
| D | MCSB scores resource configuration continuously. It's not a design review. |

**Reading lesson:** Name the **scope** first: organization → CAF; landing zone → CASR; one workload → WAF. Your weakest score area was CAF/WAF alignment, so drill this one.

**Revise:** [[Frameworks Cheat Sheet]] (16 drills in *Exam Traps: Which Framework?*) · [[Azure Well-Architected Framework (WAF)]] · [[Cloud Adoption Security Review (CASR)]] · [[Cloud Adoption Framework (CAF)]]

---

## Question 13: Global web protection

**Answer: B.** Azure Front Door Premium with a WAF policy.

**Decided by:** *"at a global entry point that serves patients in the United States and Canada"*.

| Option | Why |
| --- | --- |
| A | Application Gateway WAF is **regional**. It protects, but it isn't a global entry point. |
| **B ✅** | Front Door is global and runs WAF at the edge (managed OWASP rule set, bot protection in Premium). |
| C | Azure Firewall inspects network and outbound traffic. It is not an L7 web-exploit filter for public apps. |
| D | DDoS Network Protection covers L3/L4 volumetric attacks, not SQL injection or XSS. |

**Revise:** [[Front Door and Application Gateway]] · [[Azure Web Application Firewall]] · [[DDoS Protection]]

---

## Signal vs. Noise

**Sentences that decided answers**

| Section | Sentence (shortened) | Question |
| --- | --- | --- |
| Overview | Data only in the US or Canada | 4 |
| Identity | All users have E5 | 8, 11 |
| Datacenters | **PACS: desktop client, proprietary TCP** | 7 |
| Datacenters | VPN gives reach to every server | 7 |
| Azure | All subscriptions under tenant root, no other management groups | 2, 4 |
| Azure | **Foundational CSPM only** | 10 |
| Patient Portal | Public network access + "allow all Azure services" + SQL auth | 6 |
| Problems | Six weeks to make subscriptions ready | 2 |
| Problems | Independent review of **the Patient Portal design** | 12 |
| Requirements | *TLS inspection and IDPS* · *no public IPs* | 5 |
| Requirements | *own Conditional Access policy* per app | 7 |
| Requirements | *override … business justification* | 11 |
| Requirements | *global entry point* | 13 |

**Noise**

- Number of hospitals, clinics and employees
- Canada's provincial laws (only the residency rule mattered)
- Directly peered VNets (supports Q5 but doesn't decide it)
- The 300-VM migration timeline (only "Adopt" in Q1)
- PHI in Blob Storage (no question; a real exam might ask about Defender for Storage or private endpoints)

---

## Related

- [[Case Studies]] · [[Case Study 1 - Halcyon Freight]] · [[Case Study 3 - Varenne Capital]] · [[Case Study 4 - Kestrel Precision Components]] · [[Case Study 7 - Orrery Biotherapeutics]]
- [[Study Plan]] · [[Architecture Decisions]] · [[Microsoft 365 Licensing]]
