---
tags:
  - sc100
type: service
domain:
  - infrastructure
aliases:
  - Firewall Manager
  - Azure Firewall Policy
---

# Azure Firewall Manager

> [!IMPORTANT]
> - **One control room for many firewalls.** Firewall Manager sets the rules, Azure Firewall enforces them.
> - **Parent policy = company rules. Child policy = the team's extra rules.**
> - It also manages **WAF policies** and **DDoS plans**, and puts firewalls into Virtual WAN hubs.
> - **Exam trap:** It **manages** firewalls. It doesn't **inspect** traffic, so it can't replace one.

## Purpose

Central policy and route management for Azure Firewall across regions and subscriptions.

---

## Two Places It Can Protect

| | **Hub virtual network** | **Secured virtual hub** |
| --- | --- | --- |
| Built on | Your own VNet | [[Azure Virtual WAN]] hub |
| Routes to the firewall | You maintain UDRs | Managed for you |
| Partner security services (SECaaS) | Manual | Built in |

## Policy Inheritance

```
Base policy (central IT)          → company-wide rules
   └─ Local policy (region/team)  → inherits the base, adds its own
```

The local policy must be created in the **same region** as the base policy. A finished policy can be used in other regions.

---

## Why Architects Choose It

- The same rules everywhere, without copying them by hand.
- Central IT sets the minimum, and teams still work on their own rules.
- Routes into secured hubs without hand-made UDRs.

## When to Use

- Several Azure Firewalls in different regions or subscriptions.
- Central rules plus local freedom.
- Managing WAF policies for Front Door and Application Gateway together.

## When NOT to Use

- A single firewall with simple rules → Azure Firewall policy on its own.
- Port rules inside VNets that teams can't override → [[Azure Virtual Network Manager]].
- Web attacks → [[Azure Web Application Firewall]] does the blocking.

---

## Exam Tips

- "Consistent policy across many firewalls" → **Firewall Manager**.
- "Global rules, with local teams adding their own" → **base and local policies**.
- "Firewall in a Virtual WAN hub" → **secured virtual hub**.
- It's a management tool. An answer that uses it **instead of** a firewall is wrong.

## AZ-500 Overlap

You know Azure Firewall rules. This manages them at scale.

## What's New in SC-100

- Design rule ownership: what central IT sets and what teams may add.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Firewall Manager vs. [[Azure Firewall]]** | Manages vs. inspects and blocks. |
| **Firewall Manager vs. Virtual Network Manager** | Firewall, WAF and DDoS policy vs. VNet connectivity and admin rules. |
| **Firewall Manager vs. [[Azure Policy]]** | Pushes firewall rules vs. checks resource settings, such as "a firewall must use Premium". |

---

## Keywords

- Firewall policy, base policy, hierarchical policies
- Secured virtual hub, security partner provider

---

## Related Services

- [[Azure Firewall]]
- [[Azure Virtual WAN]]
- [[Azure Web Application Firewall]]
- [[DDoS Protection]]
- [[Azure Virtual Network Manager]]
- [[Network Security Architecture]]
- [[Azure Landing Zones]]

---

## References

- [What is Azure Firewall Manager?](https://learn.microsoft.com/en-us/azure/firewall-manager/overview) — Microsoft Learn
- [Architecture options](https://learn.microsoft.com/en-us/azure/firewall-manager/vhubs-and-vnets) — Microsoft Learn
- [[Exam Objectives]]
