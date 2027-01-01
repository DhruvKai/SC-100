---
tags:
  - sc100
type: cheat-sheet
domain:
  - infrastructure
---

# Azure DDoS Protection

> [!IMPORTANT]
> - **DDoS Protection stops floods of traffic. It doesn't stop clever web requests**, which is WAF's job.
> - Every public IP already gets **free basic protection**.
> - **Network Protection** = whole virtual networks, plus expert help and cost credits. **IP Protection** = a few addresses, cheaper below 15, without those extras.
> - **Exam trap:** "Expert help during the attack" or "money back" → **Network Protection**. IP Protection has neither.

Network-layer (L3/L4) volumetric and protocol attack mitigation — a different attack surface than [[Azure Web Application Firewall|WAF]]'s application-layer (L7) protection; when to pay for it is framed in [[Network Security Architecture]], this page covers the tiers.

> **Naming:** the free default is now **DDoS infrastructure protection** (was "Basic"). The paid tiers are **DDoS Network Protection** (was "Standard") and **DDoS IP Protection**. Old questions still say Basic and Standard.

## Core Capabilities

- **Scope** — DDoS Protection mitigates **volumetric** (traffic-flooding) and **protocol** (e.g., SYN flood) attacks at the network layer. It does **not** cover application-layer attacks (SQLi, XSS, bad bots) — that's WAF's job, layered on top, not a substitute.
- **Infrastructure protection** — automatic, always-on, no extra cost, covers **every public IP** by default. Not tuned to a specific app, no cost protection.
- **DDoS Network Protection** — a plan applied to **virtual networks**; one plan serves many subscriptions in a tenant. Exclusive to this tier: **DDoS Rapid Response**, **cost protection** (credits for scale-out during a documented attack), **WAF discount**, and Basic-SKU public IPs.
- **DDoS IP Protection** — the same engine (adaptive tuning, metrics, alerts, mitigation reports, flow logs), enabled **per public IP** with no plan. Cheaper below **15** public IPs. Above 15, Network Protection costs less.

## Architecture

```mermaid
flowchart TD
    Internet["Internet traffic"] --> Basic["Infrastructure protection<br/>(always-on, every public IP)"]
    Basic --> Q{"Business-critical,<br/>internet-facing?"}
    Q -->|Whole VNet| NetProt["DDoS Network Protection<br/>(VNet-wide policy)"]
    Q -->|A few specific IPs| IPProt["DDoS IP Protection<br/>(per-IP, pay-as-you-go)"]
    NetProt --> WAF["WAF (L7) — layered on top,<br/>see Network Security Architecture"]
    IPProt --> WAF
```

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Internet-facing and business-critical?"] -->|No| A1["Infrastructure protection is enough —<br/>already active"]
    Q1 -->|Yes| Q2["More than 15 public IPs, or need<br/>cost protection / Rapid Response?"]
    Q2 -->|Yes| A2["DDoS Network Protection<br/>(cost protection + Rapid Response + WAF discount)"]
    Q2 -->|No, just a few specific public IPs| A3["DDoS IP Protection<br/>(lower cost, per-IP)"]
```

## Key Facts

- Infrastructure protection needs no action. The only design question is whether to *add* a paid tier on top.
- Adaptive tuning needs a baseline learning period against real traffic — it isn't instantly as effective the moment a paid tier is enabled.
- Cost protection, Rapid Response and the WAF discount are exclusive to Network Protection. IP Protection has the same detection and mitigation engine without them.

## Exam Notes

- "Protect every public IP across a VNet under one policy, with Rapid Response support and a cost-protection guarantee" → DDoS Network Protection, not IP Protection.
- "Protect a handful of specific public IPs without adopting a full VNet-wide plan" → DDoS IP Protection.
- "Zero-config, always-on baseline for every public IP" → infrastructure protection. It's already there.
- A scenario describing SQL injection or bot traffic against a web app is a WAF question, not a DDoS Protection question — different OSI layer entirely (see [[Network Security Architecture]]).

## Comparison

| Compare | Difference |
| --- | --- |
| Infrastructure protection vs. paid tiers | Free, automatic, untuned vs. paid, tuned to the app's real traffic, with metrics, alerts and reports. Justified for business-critical, internet-facing workloads, not everywhere. |
| DDoS Network Protection vs. DDoS IP Protection | Per VNet with a plan, and the only tier with cost protection, Rapid Response and the WAF discount vs. the same engine per public IP, cheaper for fewer than 15 IPs. |
| DDoS Protection vs. WAF | DDoS Protection mitigates network-layer (L3/L4) volumetric/protocol attacks. WAF (see [[Network Security Architecture]]) mitigates application-layer (L7) attacks like SQLi/XSS. Layered together for full-stack coverage, not interchangeable. |

## AZ-500 Review

AZ-500 already covers enabling DDoS Network Protection on a VNet at the resource level — that configuration knowledge is assumed here. SC-100's addition is choosing **Network Protection vs. IP Protection** as an explicit cost/scope trade-off, and layering DDoS Protection with WAF for combined L3–L7 defense (see [[Network Security Architecture]]).

## Keywords

- DDoS infrastructure protection (automatic, free; was Basic)
- DDoS Network Protection (VNet-wide, cost protection, Rapid Response)
- DDoS IP Protection (per-IP, pay-as-you-go)
- Adaptive tuning
- Volumetric and protocol attacks (L3/L4) vs. application-layer (L7)
- DDoS Rapid Response (DRR)
- Cost-protection guarantee

## Related

- [[Attack Simulation Training]] — DDoS testing only through approved simulation partners
- [[Network Security Architecture]]
- [[Azure Web Application Firewall]]
- [[Front Door and Application Gateway]]
- [[Azure Firewall]]
- [[Securing IaaS and PaaS Services]]
- [[Exam Objectives]]
- [[Azure CDN]]

## References

- [Azure DDoS Protection overview](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-overview) — Microsoft Learn
- [Azure DDoS Protection SKU comparison](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-sku-comparison) — Microsoft Learn
- [Azure DDoS Protection FAQ](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-faq) — Microsoft Learn
