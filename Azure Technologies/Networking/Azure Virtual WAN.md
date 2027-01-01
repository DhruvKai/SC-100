---
tags:
  - sc100
type: service
domain:
  - infrastructure
aliases:
  - Virtual WAN
  - vWAN
  - Secured virtual hub
---

# Azure Virtual WAN

> [!IMPORTANT]
> - **A ready-made worldwide network hub, run by Microsoft.** Plug in branches, users, ExpressRoute and VNets, and they can all reach each other.
> - **Secured virtual hub = that hub with a firewall in it.**
> - **Many branches or many regions → Virtual WAN. A few VNets and full control → build your own hub and spoke.**
> - **Exam trap:** **Basic** supports site-to-site VPN only. ExpressRoute, user VPN or a hub firewall → **Standard**.

## Purpose

Managed hub-and-spoke networking that joins branch VPN, user VPN, ExpressRoute and VNets, with routing and security in the hub.

---

## Basic vs. Standard

| | Basic | Standard |
| --- | --- | --- |
| Site-to-site VPN | ✅ | ✅ |
| User VPN, ExpressRoute | ❌ | ✅ |
| Hub-to-hub and VNet-to-VNet through the hub | ❌ | ✅ |
| [[Azure Firewall]] or NVA in the hub | ❌ | ✅ |

You can upgrade from Basic to Standard, but not go back.

## Routing Intent

| Policy | What it sends to the firewall in the hub |
| --- | --- |
| **Internet traffic** | Everything going out to the internet |
| **Private traffic** | Branch, VNet and **hub-to-hub** traffic |

**Remember:** to inspect traffic **between hubs**, you need routing intent.

## Own Hub VNet vs. Secured Virtual Hub

| | **Hub virtual network** | **Secured virtual hub** |
| --- | --- | --- |
| Who runs the hub | You | Microsoft |
| Connecting VNets | Peering | Automated hub connections |
| Routes to the firewall | Your own UDRs | Managed centrally |
| Site-to-site VPN scale | 30 connections | 1,000 connections |
| SD-WAN automation, partner security services | Manual | Built in |
| Put your own resources in the hub | ✅ | ❌ (NVAs and WAF go in spokes, apart from supported hub NVAs) |

---

## Why Architects Choose It

- Transit between branches, users and VNets without building and peering it yourself.
- One place to put inspection for many sites.
- Scales to far more sites than a VPN gateway in your own VNet.

## When to Use

- Many branches, or sites on several continents.
- SD-WAN devices that should configure themselves.
- Branch-to-branch traffic over Microsoft's network.

## When NOT to Use

- One region with a few VNets → hub VNet with [[Azure Firewall]] and peering.
- Giving users access to single apps → [[Global Secure Access|Entra Private Access]].
- Custom appliances or shared services inside the hub itself.

---

## Exam Tips

- "Global transit", "hundreds of branches", "SD-WAN" → **Virtual WAN Standard**.
- "Inspect traffic between hubs" → **routing intent** with Azure Firewall in each hub.
- "No user-defined routes to maintain in the spokes" → **secured virtual hub**.
- Basic is never the answer if ExpressRoute, user VPN or a hub firewall is needed.

## AZ-500 Overlap

You know VPN Gateway, peering and Azure Firewall. Virtual WAN packages them.

## What's New in SC-100

- Choose a topology by scale and who should run it.
- Know "secured virtual hub" as the Virtual WAN version of a hub firewall.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Virtual WAN vs. hub VNet** | Microsoft runs the hub and the routing vs. you do. |
| **Virtual WAN vs. [[VPN Gateway]]** | A whole network of connections vs. one gateway in one VNet. |
| **Virtual WAN vs. [[Azure Virtual Network Manager]]** | Connects **sites and VNets** through hubs vs. manages **settings** of many VNets. They work together. |
| **Virtual WAN vs. [[Azure Firewall Manager]]** | The network vs. the place you manage its firewall policy. |

---

## Keywords

- Virtual hub, secured virtual hub, any-to-any, global transit
- SD-WAN, routing intent, branch connectivity

---

## Related Services

- [[Azure Firewall]]
- [[Azure to AWS Site-to-Site VPN]]
- [[Azure Firewall Manager]]
- [[VPN Gateway]]
- [[Azure ExpressRoute]]
- [[Azure Virtual Network Manager]]
- [[Network Security Architecture]]
- [[Azure Landing Zones]]

---

## References

- [What is Azure Virtual WAN?](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about) — Microsoft Learn
- [Routing intent and routing policies](https://learn.microsoft.com/en-us/azure/virtual-wan/how-to-routing-policies) — Microsoft Learn
- [Firewall Manager architecture options](https://learn.microsoft.com/en-us/azure/firewall-manager/vhubs-and-vnets) — Microsoft Learn
- [[Exam Objectives]]
