---
tags:
  - sc100
type: concept
domain:
  - infrastructure
---
# Network Security Architecture

> [!IMPORTANT]
> - **Match the control to the threat.** Traffic flood → **DDoS Protection**. Web attack such as SQL injection → **WAF**. Outbound or general traffic → **Azure Firewall**. Subnet to subnet → **NSG**.
> - **They stack.** One control never replaces the others.
> - The same firewall rules across many hubs → **[[Azure Firewall Manager]]**.
> - **Exam trap:** SQL injection → **WAF**, not Azure Firewall. Attack cost protection and expert help → **DDoS Network Protection**, not IP Protection.

## Purpose

Evaluating a network design against a workload's actual security requirements — layering perimeter (DDoS, WAF, firewall), segmentation, and policy-centralization controls instead of treating any single control as sufficient.
![Network security layering diagram](../Images/Pasted%20image%2020260804145911.png)

---

## Why Architects Choose It

- The exam objective is explicitly "evaluate a network design against security requirements" — a judgment skill (does this design fit *this* workload's exposure/compliance/blast-radius needs?), not a configuration task.
- Defense in depth means perimeter, segmentation, and identity-aware access are layered together — DDoS/WAF/firewall at the edge, NSGs/hub-spoke inside, [[Identity as the Security Perimeter|SSE]] for user-to-resource traffic, [[Securing IaaS and PaaS Services|Private Link/Service Endpoints]] at the resource itself. No single layer is "the" answer.
- **Azure Firewall Manager** centralizes segmentation/egress policy across many hub VNets or secured virtual hubs so rules don't drift per-region or per-team as the estate grows — a scaling concern the topology choice in [[Azure Landing Zones]] doesn't address by itself.
- **DDoS Network Protection**'s cost protection and Rapid Response support team are what justify layering it onto specific internet-facing, business-critical workloads — not a blanket recommendation for every VNet.

---

## When to Use

- Choosing the network topology itself (Hub & Spoke vs. [[Azure Virtual WAN|Virtual WAN]]) — already covered in [[Azure Landing Zones]]; this note assumes that choice is made and focuses on the security controls layered onto it.
- Public internet-facing HTTP(S) workload needing OWASP-based protection (SQLi, XSS) — **WAF** on [[Front Door and Application Gateway|Application Gateway or Front Door]], layered behind DDoS Protection.
- Centralizing firewall/segmentation policy across many hub VNets or secured virtual hubs — **Azure Firewall Manager**.
- Mission-critical, internet-facing services where the cost-protection guarantee and Rapid Response support matter — **DDoS Network Protection**, layered on top of the infrastructure protection that's already on by default.
- Needing IDS/IPS or a vendor-specific feature Azure Firewall doesn't provide — a third-party **network virtual appliance (NVA)** routed through the hub, after confirming **Azure Firewall Premium** (TLS inspection, IDPS) genuinely can't cover the requirement.
- Replacing VPN for user-to-private-app access — that's [[Global Secure Access|Entra Private Access]] (ZTNA), not this note's perimeter/segmentation layer; choosing between its **Quick Access** (IP/FQDN ranges, fast migration) and **per-app TCP/UDP access** (fuller Zero Trust granularity) is covered there in full, this note only notes where it sits relative to DDoS/WAF/Firewall.

---

## When NOT to Use

- Relying on the free DDoS infrastructure protection alone for a business-critical internet-facing app — it's automatic but untuned, with no cost protection and no Rapid Response.
- Placing a WAF in front of non-HTTP(S) traffic expecting protection — WAF is Layer 7, HTTP(S)-specific; other protocols need Azure Firewall/NSGs instead.
- Deploying a third-party NVA by default — it adds cost, self-managed scaling, and HA responsibility; justified only when Azure Firewall (including Premium) genuinely lacks a required capability.
- Re-solving resource-level reachability (Private Link/Service Endpoint/NSG) here — that's [[Securing IaaS and PaaS Services]]; this note is the topology/perimeter layer above it.

---

## Architecture

```mermaid
flowchart TD
    Internet["Internet"] --> DDoS["DDoS Protection<br/>(infrastructure by default, paid tier for critical apps)"]
    DDoS --> WAF["WAF<br/>(App Gateway / Front Door, L7 HTTP(S))"]
    DDoS --> AzFW["Azure Firewall<br/>(L3–L7, managed via Firewall Manager)"]
    WAF --> Hub["Hub VNet / Secured virtual hub"]
    AzFW --> Hub
    Hub -->|peering| Spoke1["Spoke VNet<br/>(NSGs segment subnets)"]
    Hub -->|peering| Spoke2["Spoke VNet<br/>(NSGs segment subnets)"]
    Spoke1 --> Res1["Resources<br/>(Private Link/Service Endpoint —<br/>see Securing IaaS and PaaS Services, Private Link)"]
    NVA["Third-party NVA<br/>(only if AzFW Premium insufficient)"] -.-> Hub
```

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Internet-facing HTTP(S) app?"] -->|Yes| A1["WAF (App GW/Front Door) +<br/>DDoS Network Protection"]
    Q1 -->|No| Q2["Business-critical internet exposure,<br/>any protocol?"]
    Q2 -->|Yes| A2["DDoS Network Protection"]
    Q2 -->|No| A3["Infrastructure protection is sufficient (default, automatic)"]
    A1 --> Q3["Many hubs/regions needing<br/>consistent firewall policy?"]
    A2 --> Q3
    Q3 -->|Yes| A4["Azure Firewall Manager"]
    Q3 -->|No| A5["Single Azure Firewall instance"]
    A4 --> Q4["Requirement Azure Firewall Premium<br/>(IDPS/TLS inspection) can't meet?"]
    A5 --> Q4
    Q4 -->|Yes| A6["Third-party NVA"]
    Q4 -->|No| A7["Azure Firewall Premium is sufficient"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| WAF vs. Azure Firewall | WAF (on Application Gateway/Front Door) is Layer 7, HTTP(S)-only, and inspects for web-specific threats (OWASP Top 10 — SQLi, XSS). Azure Firewall is a general Layer 3–7 network firewall (FQDN filtering, threat intelligence, any protocol) sitting at the VNet/hub level. A scenario about protecting a web app from injection attacks points to WAF; one about filtering arbitrary outbound traffic points to Azure Firewall. Layered together, not either/or. |
| DDoS infrastructure protection vs. Network Protection | (Old names: Basic vs. Standard.) Free, automatic, every public IP, not tuned vs. paid, tuned to the app's traffic, with cost protection, Rapid Response and a WAF discount. For fewer than 15 public IPs, **IP Protection** is cheaper but lacks those three extras. Full detail in [[DDoS Protection]]. |
| Azure Firewall vs. third-party NVA | Azure Firewall is Microsoft-managed PaaS (auto-scale, no patching, Firewall Manager policy) with Premium tier adding IDPS and TLS inspection. An NVA is a customer-deployed/managed appliance (own scaling, HA, patching) chosen only when a specific vendor feature or existing licensing requirement isn't met by Azure Firewall Premium. |
| Azure Firewall vs. NSG | Full comparison already in [[Securing IaaS and PaaS Services]] — segmentation (NSG) vs. centralized, stateful policy/inspection (Azure Firewall); not repeated here. |
| Perimeter/segmentation controls (this note) vs. Private Access | This note's DDoS/WAF/Firewall/NSG layer protects resource-to-resource and internet-to-resource traffic inside the Azure network; [[Global Secure Access\|Entra Private Access]] replaces VPN for *user*-to-private-app access via Conditional-Access-governed ZTNA (Quick Access vs. per-app TCP/UDP — full decision in that note). Complementary layers, not overlapping ones. |

---

## AZ-500 Review

AZ-500 already covers configuring NSGs, Azure Firewall rules, DDoS Protection plans, WAF policies on Application Gateway/Front Door, and hub-spoke VNet peering at the resource level. That configuration knowledge is assumed here.

---

## What's New for SC-100

- Evaluating a proposed network design against a workload's *stated* security requirements (compliance, blast radius, internet exposure) as an explicit judgment skill, not a configuration checklist.
- Recommending DDoS Network Protection specifically for business-critical, internet-facing workloads based on the cost-protection/Rapid Response justification, rather than "always enable it everywhere."
- Using **Azure Firewall Manager** to centralize policy across many hubs/secured virtual hubs as the estate scales, instead of managing rules per hub.
- Recognizing when **Azure Firewall Premium**'s IDPS/TLS inspection closes the gap that used to require a third-party NVA — an explicit cost/complexity trade-off the exam expects you to weigh before recommending an NVA.

---

## Exam Tips

- "Protect a web app from SQL injection/XSS" → WAF, not Azure Firewall alone.
- "Guarantee cost protection and get expert support during a volumetric attack on a critical internet-facing service" → DDoS **Network Protection**, not IP Protection or the free default.
- A scenario listing many hub VNets/regions with drifting firewall rules → Azure Firewall Manager, not per-hub manual management.
- Don't default to a third-party NVA when the gap described (TLS inspection, IDPS) is exactly what Azure Firewall Premium already covers.

---

## Common Exam Confusion

- **WAF vs. Azure Firewall** — HTTP(S)-specific L7 web protection vs. general L3–L7 network firewall; full comparison above.
- **DDoS infrastructure protection vs. Network Protection** (old names: Basic vs. Standard) — automatic, free, untuned vs. paid, tuned, cost protection + Rapid Response.
- **Azure Firewall vs. third-party NVA** — managed PaaS with Premium IDPS/TLS inspection vs. self-managed appliance for gaps Premium doesn't cover.
- **This note vs. [[Securing IaaS and PaaS Services]]** — topology/perimeter layer (DDoS, WAF, Firewall Manager) vs. resource-level reachability (NSG, Private Link, Service Endpoint); a scenario about one specific resource's exposure points to the other note.

---

## Keywords

- Network design evaluation against security requirements
- Web Application Firewall (WAF), OWASP Top 10
- Azure Firewall Manager, secured virtual hub
- DDoS infrastructure protection, Network Protection, IP Protection; cost protection, Rapid Response
- Azure Firewall Premium: IDPS, TLS inspection
- Network virtual appliance (NVA)
- Defense in depth (perimeter, segmentation, identity)
- Quick Access vs. per-app TCP/UDP access (Private Access, see [[Global Secure Access]])

---

## Related Services

- [[Licenses and Tiers]] — Firewall, Front Door, WAF, DDoS and Bastion tiers side by side
- [[Service Endpoint vs Private Endpoint vs Private Link]]
- [[Azure Networking Crash Course]]
- [[Azure Landing Zones]]
- [[Securing IaaS and PaaS Services]]
- [[Identity as the Security Perimeter]]
- [[Azure Web Application Firewall]]
- [[Azure Firewall]]
- [[Zero Trust]]
- [[Microsoft Defender for Cloud]]
- [[Private Link]]
- [[Network Security Group]]
- [[Azure Firewall]]
- [[Front Door and Application Gateway]]
- [[DDoS Protection]]
- [[Virtual Network TAP]]
- [[Azure CDN]]
- [[Evaluating Network Security and SSE Solutions]] — the whole exam objective in one note: design checklist, SSE, cross-tenant controls, practice questions.
- [[Azure Virtual WAN]]
- [[Azure Firewall Manager]]
- [[Azure Virtual Network Manager]] — rules that application teams can't override
- [[Network Security Perimeter]] — one boundary around PaaS services
- [[Azure ExpressRoute]]

---

## References

- [Azure Firewall Manager overview](https://learn.microsoft.com/en-us/azure/firewall-manager/overview) — Microsoft Learn
- [Azure DDoS Protection overview](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-overview) — Microsoft Learn
- [What is Azure Web Application Firewall?](https://learn.microsoft.com/en-us/azure/web-application-firewall/overview) — Microsoft Learn
- [Azure Firewall Premium features](https://learn.microsoft.com/en-us/azure/firewall/premium-features) — Microsoft Learn
- (https://aka.ms/designpat)
- [[Exam Objectives]]
