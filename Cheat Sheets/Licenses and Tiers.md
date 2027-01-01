---
tags:
  - sc100
type: reference
domain:
  - governance
  - infrastructure
  - identity
aliases:
  - Licenses
  - Product Tiers
  - E3 vs E5
  - P1 vs P2
  - Not in E5
---

# Licenses and Tiers

> [!IMPORTANT]
> - **E3 prevents. E5 also detects and responds.**
> - **P1 = the basics. P2 = risk, just-in-time access and detection.**
> - **Already licensed? Configure it, don't buy.** Not in any Microsoft 365 plan? Buy the Azure product, don't "upgrade to E5".
> - **Free tier = a baseline and a score. Paid or Premium tier = deep inspection, private networking and attack paths.**
> - **GitHub: Team** for private branch rules and buying security add-ons. **Enterprise** for SAML and managed users ([[GitHub Advanced Security]]).
> - **Exam trap:** "Lowest cost" → add the **one missing licence**, not the whole E5.

## Purpose

One page with every licence and product tier SC-100 asks about: what each one has and what it lacks. The full detail is in [[Microsoft 365 Licensing]]. What each service is billed on is in [[Services and Cost]]. Short version, one line per service: [[Free vs Premium]].

---

## Answer Any "Do They Need to Buy?" Question in 3 Steps

1. **Is it already in their licence?** Yes → the answer is **configure it**. Every "buy" or "upgrade" option is wrong.
2. **Is it in any Microsoft 365 plan at all?** No (Azure workloads, SIEM, OT, unknown internet assets) → buy the **Azure product**. "Upgrade to E5" is never right here.
3. **Is it in a Microsoft 365 plan they don't have?** Buy the **smallest thing** that adds it: a standalone plan or an add-on, not full E5.

---

## Part 1: Microsoft 365 Bundles

| Bundle | Has | Doesn't have |
| --- | --- | --- |
| **Microsoft 365 E3** | Entra ID **P1**, Intune P1 + P2, Defender for Endpoint **P1**, Defender for Office 365 **P1** (from July 2026), manual labels, DLP for email/SharePoint/OneDrive, eDiscovery Standard, Audit Standard (180 days) | Entra ID P2, EDR, Defender for Identity, Defender for Cloud Apps, auto-labelling, Insider Risk |
| **Microsoft 365 E5** | Everything in E3, plus Entra ID **P2**, Defender for Endpoint **P2**, Defender for Office 365 **P2**, [[Microsoft Defender for Identity\|Defender for Identity]], Defender for Cloud Apps, auto-labelling, Endpoint DLP, Teams DLP, [[Insider Risk Management\|Insider Risk]], eDiscovery Premium, Audit Premium (1 year), [[Microsoft 365 Customer Key\|Customer Key]], a [[Microsoft Security Copilot\|Security Copilot]] allowance | Anything for Azure workloads or servers. See Part 3 below |
| **E5 Security add-on** (now **Microsoft Defender Suite**) | On top of E3: Entra ID P2 and the whole [[Microsoft Defender XDR\|Defender XDR]] stack (MDE P2, MDO P2, MDI, MDCA) | Compliance features (auto-labelling, Insider Risk, eDiscovery Premium) |
| **E5 Compliance add-on** (now **Microsoft Purview Suite**) | On top of E3: advanced [[Purview]]: auto-labelling, Insider Risk, eDiscovery and Audit Premium, Communication Compliance | Security features (EDR, MDI, Entra ID P2) |
| **Office 365 E5** | Office apps + Defender for Office 365 **P2** + advanced Purview for Microsoft 365 data | **No** MDE, MDI, MDCA, Intune or Entra ID P2. The most common distractor |
| **EMS E5** | Entra ID P2, Intune, MDI, Defender for Cloud Apps, auto-labelling | **No** MDE, **no** MDO |
| **Business Premium** (≤300 users) | E3-class: Entra ID P1, Intune P1, MDO P1, **Defender for Business** | Over 300 users. Defender for Business is a simple MDE, not MDE P2 |
| **Microsoft 365 E7** | E5 + Microsoft 365 Copilot + **Entra Suite** (Governance, Private Access, Internet Access) + [[Microsoft Agent 365\|Agent 365]] | Azure workload protection (still billed on Azure) |

**Sums to remember**

- **Microsoft 365 = Office 365 + EMS + Windows Enterprise**
- **E3 + E5 Security + E5 Compliance ≈ E5** (without Teams Phone and Power BI Pro)
- **Only need threat protection? E5 Security, not full E5.**

---

## Part 2: Plan 1 vs. Plan 2, Product by Product

### Entra ID

| Tier | In plain words | Key features | Comes with |
| --- | --- | --- | --- |
| **Free** | Sign-in and security defaults | SSO, MFA through security defaults | Every tenant |
| **P1** | Access rules | [[Conditional Access]], [[Authentication Methods and Strengths\|authentication strengths]], dynamic groups, [[Microsoft Entra Application Proxy\|App Proxy]], SSPR writeback | E3, Business Premium |
| **P2** | P1 + risk + just-in-time | [[Identity Protection]] risk policies, risk-based Conditional Access, [[PIM]], access reviews, [[Entitlement Management\|access packages]] | E5, E5 Security |
| **ID Governance** | Automated joiner/mover/leaver | [[Lifecycle Workflows]], ML-assisted reviews, reviews of inactive users | Standalone, Entra Suite, E7. **Not in E5** |
| **Workload Identities Premium** | Conditional Access for apps | CA and risk for **service principals** | Standalone. **Not in E5** |

- **P1 shows risky users, but only P2 can act on risk.** P1's risk reports are limited.
- **PIM is P2, not Governance.** Lifecycle Workflows are Governance.

### Defender for Endpoint (laptops and phones)

| Tier | In plain words | Key features |
| --- | --- | --- |
| **P1** (in E3) | Prevent | Antivirus, ASR rules, web protection, device control, **manual** isolate or block |
| **P2** (in E5) | Prevent + detect + hunt | **EDR**, advanced hunting, automated investigation, vulnerability management |
| **DVM add-on** | Extra vulnerability tools | Security baselines, browser extensions, certificate inventory. **Not in E5** |
| **Defender for Business** | Simple P2 for small businesses | Simplified EDR, in Business Premium |

- **One user licence covers 5 devices. Servers are never covered**: use Defender for Servers.

### Defender for Office 365 (email)

| Tier | In plain words | Key features |
| --- | --- | --- |
| **EOP** (every mailbox) | Basic filtering | Anti-spam, anti-malware |
| **P1** (in E3 from July 2026) | Block bad links and files | **Safe Links**, **Safe Attachments**, impersonation protection |
| **P2** (in E5) | P1 + investigate + train | **Threat Explorer**, automated investigation, **[[Attack Simulation Training]]** |

- Older questions assume E3 has only EOP. Pick "add MDO P1" only if no "already licensed" option exists.

### Single plans (no P1 or P2)

- **[[Microsoft Defender for Identity]]** and **Defender for Cloud Apps** have **one plan each**. "Defender for Identity Plan 2" is a made-up distractor.

### Purview Audit and eDiscovery

| Tier | Has | Comes with |
| --- | --- | --- |
| [[Purview Audit\|Audit]] **Standard** | **180 days** of audit logs | E3 |
| Audit **Premium** | **1 year**, extra events, more API bandwidth | E5 |
| **10-year retention** | 10 years | **Add-on on top of E5** |
| [[eDiscovery]] **Standard** | Search, cases, **holds**, export | E3 |
| eDiscovery **Premium** | Custodians, review sets, predictive coding | E5 |

### Information protection

| Need | E3 | E5 |
| --- | --- | --- |
| **Manual** [[Sensitivity Labels\|labels]] and label encryption | ✅ | ✅ |
| **Auto**-labelling, trainable classifiers | ❌ | ✅ |
| [[Purview Data Loss Prevention\|DLP]] for email, SharePoint, OneDrive | ✅ | ✅ |
| DLP for **Teams chat** and **endpoints** (USB, print) | ❌ | ✅ |
| [[Insider Risk Management]], Communication Compliance | ❌ | ✅ |
| [[Microsoft 365 Customer Key\|Customer Key]], [[Double Key Encryption (DKE)\|Double Key Encryption]], Customer Lockbox | ❌ | ✅ |

---

## Part 3: Not in E5 (the Traps)

The tenant has **E5**, and a buy option is on the list. These are the cases where **E5 really isn't enough**.

| Requirement | Why E5 isn't enough | Buy this |
| --- | --- | --- |
| Protect Azure VMs, SQL, storage or AKS | E5 is per user, not per Azure resource | [[Microsoft Defender for Cloud]] plans |
| EDR on **Windows Server / Linux servers** | MDE P2 in E5 covers user devices only | **Defender for Servers** P1 or P2 |
| SIEM for firewalls, AWS, on-prem syslog | Defender XDR isn't a SIEM | [[Microsoft Sentinel]] (E5 only gives **5 MB per user per day** free for Microsoft 365 data) |
| Attack paths, agentless scanning in Azure | Azure posture is billed on Azure | **Defender CSPM** |
| Automate joiner/mover/leaver | P2 has PIM and reviews, not workflows | **Entra ID Governance** |
| Conditional Access for service principals | P2 covers users, not workload identities | **Workload Identities Premium** |
| Replace VPN (ZTNA) or a web gateway (SWG) | Conditional Access isn't a network proxy | **Entra Private Access / Internet Access** ([[Global Secure Access]]) or Entra Suite |
| Security baselines, browser extension inventory | MDE P2 has core vulnerability management only | **Defender Vulnerability Management add-on** |
| Keep audit logs **10 years** | Audit Premium keeps 1 year | **10-Year Audit Log Retention add-on** |
| Monitor OT / factory networks | MDE doesn't watch OT devices | **Defender for IoT** ([[OT and ICS Security]]) |
| Find internet assets nobody knows about | Secure Score sees known resources only | **Defender EASM** ([[External Attack Surface Management (EASM)]]) |
| Catalogue Azure SQL / Data Lake data | E5 Purview covers Microsoft 365 data | **Purview Data Map / Unified Catalog** (pay-as-you-go) |
| Privacy risk management | Separate product | **[[Priva]]** (add-on even with E5) |
| 24×7 managed SOC | Separate service | **Defender Experts for XDR** |
| Copilot for every user | Separate add-on | **Microsoft 365 Copilot** (or E7) |
| Govern AI agents | Separate add-on | **[[Microsoft Agent 365]]** (or E7) |
| More Security Copilot than the allowance | E5 includes 400 SCUs/month per 1,000 users, max 10,000 | **Provisioned SCUs** for the extra |

**And the reverse trap, E5 already has it (configure, don't buy):** [[PIM]], risk-based Conditional Access, Defender for Identity sensors, Defender for Cloud Apps session control, [[Attack Simulation Training]], auto-labelling, Endpoint DLP, eDiscovery Premium, 1-year audit, Customer Lockbox, Customer Key, [[Insider Risk Management]]. More in [[Microsoft 365 Licensing]].

---

## Part 4: Azure Product Tiers

### Defender for Cloud: Foundational CSPM vs. Defender CSPM

| | **Foundational CSPM** (free) | **Defender CSPM** (paid) |
| --- | --- | --- |
| In plain words | Shows what's misconfigured and gives a score | Shows **how an attacker could chain** those problems, and what to fix first |
| Has | Asset inventory, [[Secure Score Mechanics\|Secure Score]], [[Microsoft Cloud Security Benchmark (MCSB)\|MCSB]] recommendations, workflow automation, data export | Everything free, **plus** attack path analysis, Cloud Security Explorer, agentless scanning (vulnerabilities and secrets), sensitive data discovery ([[Data Security Posture Management (DSPM)\|DSPM]]), CIEM, AI and API posture, EASM exposure, regulatory standards beyond MCSB, governance rules |
| Doesn't have | Attack paths, agentless scanning, sensitive data, compliance standards beyond MCSB | Runtime threat detection. That's the **CWPP** plans below |

- **"Attack path", "prioritize by risk", "sensitive data exposed", "agentless"** → Defender CSPM.
- **Confirm Foundational CSPM is on** for each new subscription, or enforce it with [[Azure Policy]]. See [[Security Posture Assessments]].

### Defender for Servers: Plan 1 vs. Plan 2

| | **Plan 1** | **Plan 2** |
| --- | --- | --- |
| In plain words | EDR on servers | EDR + extra server tools |
| Has | [[Microsoft Defender for Endpoint\|Defender for Endpoint]] integration (**EDR**) | Everything in P1, **plus JIT VM access**, **file integrity monitoring**, **agentless scanning**, a free log data allowance, DNS alerts |

- **EDR is in both plans.** "Need Plan 2 for EDR" is wrong. See [[Corrected Facts]].
- **Cheapest with EDR → P1. JIT or FIM → P2.**

### Other Defender for Cloud workload plans (CWPP)

One plan per resource type, no P1/P2. Full list in [[Defender Cheat Sheet]] and [[Cloud Workload Protection (CWPP)]].

| Plan | Adds |
| --- | --- |
| Defender for Storage | **Malware scanning on upload** (billed extra per GB scanned), unusual access |
| Defender for Databases | SQL injection and brute-force alerts, vulnerability assessment |
| Defender for Containers | Image scanning, Kubernetes runtime threats |
| Defender for Key Vault / Resource Manager / App Service / APIs | Unusual access to that resource |

### Azure Firewall: Basic vs. Standard vs. Premium

| | **Basic** | **Standard** | **Premium** |
| --- | --- | --- | --- |
| In plain words | Small business, small traffic | Normal enterprise firewall | Standard + **reads inside encrypted traffic** |
| Throughput | Up to **250 Mbps** | Up to **30 Gbps** | Up to **100 Gbps** |
| Threat intelligence | **Alert only**, can't deny | Alert **and deny** | Alert and deny |
| DNS proxy | ❌ | ✅ | ✅ |
| Web categories | ❌ | ✅ (by FQDN) | ✅ (by **full URL**) |
| FQDN filtering on all ports (network rules) | ❌ | ✅ | ✅ |
| **TLS inspection** (outbound) | ❌ | ❌ | ✅ |
| **IDPS** (67,000+ signatures) | ❌ | ❌ | ✅ |
| **URL filtering** (full path) | ❌ | ❌ | ✅ |

- **"IDPS", "inspect TLS / HTTPS", "filter by full URL path"** → **Premium**, not a third-party NVA. See [[Network Security Architecture]].
- **Inbound** TLS inspection is done by [[Front Door and Application Gateway|Application Gateway]], not the firewall.
- More on rules in [[Azure Firewall]]. Central policy across hubs: [[Azure Firewall Manager]].

### Web Application Firewall and Front Door

| Tier | Has | Doesn't have |
| --- | --- | --- |
| **Front Door Standard** | CDN, WAF **custom rules** (geo-filter, rate limit) | Managed rule sets, bot protection, Private Link to origin |
| **Front Door Premium** | Standard + **managed rule sets**, **bot protection**, **Private Link to the origin** | — |
| **Application Gateway Standard_v2** | Regional L7 load balancing | **No WAF** |
| **Application Gateway WAF_v2** | Standard_v2 + [[Azure Web Application Firewall\|WAF]] | — |

- **"Backend must have no public IP, behind a global entry point"** → Front Door **Premium**.

### DDoS Protection

| Tier | Has |
| --- | --- |
| **Infrastructure protection** (free, old name Basic) | Automatic on every public IP. **Not tuned** to your app |
| **IP Protection** (per IP) | Tuned protection for a few IPs. **No** cost protection, Rapid Response or WAF discount |
| **Network Protection** (old name Standard) | Tuned, whole VNet, **cost protection**, **DDoS Rapid Response**, WAF discount |

- **Fewer than 15 public IPs → IP Protection is cheaper.** Need Rapid Response or cost protection → Network Protection. See [[DDoS Protection]].

### Key Vault

| Tier | Has |
| --- | --- |
| **Standard** | Software-protected keys |
| **Premium** | HSM-protected keys (**FIPS 140-3 Level 3**), shared HSM pool |
| **Managed HSM** | **Single-tenant** HSM, **you alone control** the keys |

- **FIPS Level 3 alone no longer means Managed HSM.** Look for **"single-tenant"** or **"sole control"**. See [[Key Vault]].

### Azure Bastion

| Tier | Has |
| --- | --- |
| **Developer** | Free, one VM at a time, no peering. Not for production |
| **Basic** | Browser RDP/SSH to VMs |
| **Standard** | Basic + native client, IP-based connection, scaling |
| **Premium** | Standard + **session recording**, **private-only** (no public IP) |

- **"Record admin sessions"** or **"Bastion with no public IP"** → **Premium**. See [[Azure Bastion]].

### API Management

| Tier | Has |
| --- | --- |
| **Basic v2** | **No** private networking |
| **Standard v2** | Reaches **private backends** (outbound VNet integration) |
| **Classic Premium** | **Several regions**, **self-hosted gateway** (on-prem), Internal VNet mode |
| **Premium v2** | Full network isolation, but **not** multi-region or self-hosted gateway |

- **"Multi-region" or "gateway on-premises"** → **classic Premium**. See [[API Management and Security]].

### Container Registry, Sentinel, VPN Gateway

| Product | Lower tier | Upgraded tier |
| --- | --- | --- |
| **Container Registry** | Basic / Standard: **no private endpoint** | **Premium**: private endpoints, dedicated agent pools ([[ACR Tasks]]) |
| **[[Microsoft Sentinel]] logs** | **Data lake tier**: very cheap, long retention, **no** real-time detections | **Analytics tier**: costs more, needed for **detections** and fast queries |
| **[[VPN Gateway]]** | **Basic**: legacy, no RADIUS, no IPv6. Avoid | Any newer SKU |

- **Sentinel: high-volume logs, rarely searched, no detections needed** (firewall, proxy, NetFlow) → data lake tier.

---

## Test Yourself

Cover the right column.

| Question | Answer |
| --- | --- |
| E5 tenant wants JIT for admins. Buy what? | Nothing. Configure [[PIM]] |
| E5 tenant wants EDR on Linux servers. Buy what? | Defender for Servers P1 |
| E3 tenant wants EDR on laptops only. Cheapest? | MDE P2 standalone |
| E3 tenant wants XDR across endpoint, identity, email and SaaS. Cheapest? | E5 Security add-on |
| Office 365 E5 tenant wants Defender for Identity. Included? | No. Office 365 E5 has only MDO P2 |
| Need attack path analysis on the free plan? | Upgrade to Defender CSPM |
| Need IDPS and TLS inspection on Azure Firewall Standard? | Upgrade to Premium |
| Azure Firewall Basic sees a known-bad IP. Can it block it? | No, alert only. Standard or Premium can deny |
| Bastion with session recording? | Premium |
| Backend with no public IP behind a global entry point? | Front Door Premium |
| CA for a service principal on E5? | Workload Identities Premium |
| Keep audit logs 10 years on E5? | 10-Year Audit Log Retention add-on |
| Single-tenant HSM, sole control of keys? | Managed HSM |
| Cheapest Defender for Servers plan with EDR? | Plan 1 |

---

## Why Architects Choose It

- Almost every control has a **licence floor**. A design that needs a licence the customer doesn't hold is not finished.
- The exam rewards the **smallest purchase** that meets the requirement, and **no purchase** when the licence already includes it.

## When to Use

- A question says *"has E3"* or *"has E5"* and offers buy or upgrade options.
- A question says *minimize cost* and offers tiers of the same product.
- A requirement names a feature that only one tier has (IDPS, session recording, attack paths, Private Link to origin).

## When NOT to Use

- To decide **which product** fits a problem. Use [[Architecture Decisions]] first, then check the tier here.
- For pricing numbers. The exam tests features per tier, not prices.

## Exam Tips

- **Office 365 E5 ≠ Microsoft 365 E5.** Read the bundle name first.
- **Per-user licences cover only the users who hold them.** Risk policies protect P2 users only. PIM needs P2 for eligible users, approvers and reviewers.
- **"Minimize cost" → narrowest SKU.** "Minimize administrative effort" → built-in feature or one bundle.
- **Old names still appear**: Azure AD P1/P2 = Entra ID P1/P2. Azure ATP = Defender for Identity. Office 365 ATP = Defender for Office 365. MCAS = Defender for Cloud Apps. Azure Security Center = Defender for Cloud. DDoS Basic/Standard = infrastructure protection / Network Protection.

## AZ-500 Overlap

- AZ-500 already covered how to configure each tier (Firewall rules, Bastion, Key Vault, Defender for Cloud plans, PIM).
- SC-100 asks **which tier or licence to recommend**, and whether anything needs buying at all.

## What's New in SC-100

- Licensing as an architecture constraint: E3 vs. E5 vs. add-ons vs. Azure-billed products.
- 2026 changes: MDO P1 and Intune P2 moved into E3, Security Copilot allowance in E5, E5 Security/Compliance renamed Defender Suite/Purview Suite, E7 launched.

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| E5 vs. E5 Security add-on | Full E5 = security + compliance + productivity extras. E5 Security = security only, on top of E3 |
| Entra ID P2 vs. ID Governance | P2 = PIM, access reviews, access packages. Governance = Lifecycle Workflows (joiner/mover/leaver) |
| MDE P2 vs. Defender for Servers | MDE P2 = user devices, per user. Defender for Servers = servers, per server, on Azure |
| Foundational CSPM vs. Defender CSPM | Free list of problems + score vs. paid attack paths, agentless scanning, sensitive data |
| Azure Firewall Premium vs. third-party NVA | Premium already has IDPS and TLS inspection. Pick an NVA only for a vendor feature Premium lacks |
| Key Vault Premium vs. Managed HSM | Both FIPS 140-3 Level 3. Managed HSM = single-tenant, sole key control |
| Defender XDR vs. Sentinel | XDR is in E5 and covers Microsoft products. Sentinel is a SIEM billed on Azure, for everything else too |

## Keywords

- "Already has E5", "do they need to purchase", "minimize cost", "narrowest licence"
- "Upgrade to E5" vs. "add-on" vs. "standalone"
- Foundational CSPM, Defender CSPM, attack path, agentless scanning
- Firewall Premium, IDPS, TLS inspection, URL filtering, alert only
- Plan 1, Plan 2, P1, P2, Premium, Standard, Basic
- Session recording, Private Link to origin, single-tenant HSM, multi-region gateway

## Related Services

- [[Microsoft 365 Licensing]]
- [[Entra ID]]
- [[Microsoft Defender for Cloud]]
- [[Security Posture Assessments]]
- [[Cloud Workload Protection (CWPP)]]
- [[Azure Firewall]]
- [[Network Security Architecture]]
- [[Azure Web Application Firewall]]
- [[DDoS Protection]]
- [[Key Vault]]
- [[Azure Bastion]]
- [[Microsoft Sentinel]]
- [[Microsoft Defender XDR]]
- [[Defender Cheat Sheet]]
- [[Corrected Facts]]

## References

- [Azure Firewall features by SKU](https://learn.microsoft.com/en-us/azure/firewall/features-by-sku) — Microsoft Learn (checked 2026-12-25)
- [Choose the right Azure Firewall SKU](https://learn.microsoft.com/en-us/azure/firewall/choose-firewall-sku) — Microsoft Learn (checked 2026-12-25)
- [Cloud security posture management (CSPM)](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management) — Microsoft Learn
- [Defender for Servers plans](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-servers-overview) — Microsoft Learn
- [Microsoft 365 licensing guidance for security and compliance](https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-365-security-compliance-licensing-guidance) — Microsoft Learn
- Other sources are listed in each linked note.
