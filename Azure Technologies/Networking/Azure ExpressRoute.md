---
tags:
  - sc100
type: service
domain:
  - infrastructure
aliases:
  - ExpressRoute
---

# Azure ExpressRoute

> [!IMPORTANT]
> - **A private line from your building to Microsoft.** It doesn't use the internet.
> - **Private doesn't mean encrypted.** Traffic is **not** encrypted by default.
> - **MACsec locks the cable (ExpressRoute Direct only). IPsec locks the whole trip.**
> - **Exam trap:** **Private isn't encrypted.** "Private and encrypted" → add **IPsec**, or **MACsec** with ExpressRoute Direct.

## Purpose

Private, reliable connectivity between on-premises networks and Microsoft's cloud through a connectivity provider.

---

## Encryption Options

| | **MACsec** | **IPsec VPN over ExpressRoute** |
| --- | --- | --- |
| Layer | 2 (the physical link) | 3 (end to end) |
| Protects | Between your router and Microsoft's edge router | Between your network and your **VNet** |
| Works with | **ExpressRoute Direct only** | Any circuit with private peering, through [[VPN Gateway]] or [[Azure Virtual WAN]] |
| Key | Yours, stored in [[Key Vault]] | Negotiated by the VPN |

You can use both together.

## Options to Recognize

| Option | Plain meaning |
| --- | --- |
| **Private peering** | Reach your VNets |
| **Microsoft peering** | Reach Microsoft 365 and public Azure services |
| **Premium** | Reach regions in other parts of the world |
| **Global Reach** | Connect your own sites to each other through Microsoft |
| **Direct** | Plug straight into Microsoft's network, 10 Gbps or more, MACsec available |
| **Two circuits in two locations** | Microsoft's recommendation for maximum resiliency |

---

## Why Architects Choose It

- Steady speed and latency, with an uptime SLA.
- Keeps hybrid traffic away from the public internet.
- Regulated workloads can add encryption on top.

## When to Use

- Large or constant data flows between a datacenter and Azure.
- Policies that forbid the public internet for hybrid traffic.
- Critical hybrid apps that need predictable latency.

## When NOT to Use

- Small sites or a quick start → [[VPN Gateway]].
- Individual remote users → point-to-site VPN or [[Global Secure Access]].
- Routine Microsoft 365 access: Microsoft designed it for the internet and recommends ExpressRoute only for specific cases.

---

## Exam Tips

- "Private connection that must also be **encrypted**" → ExpressRoute **plus IPsec** (or MACsec with Direct). ExpressRoute alone is the trap.
- "Encrypt at layer 2" → **MACsec** → needs **ExpressRoute Direct**.
- "Cheaper backup for ExpressRoute" → site-to-site VPN.
- "Reach [[Azure Storage Security|Azure Storage]] privately from on-premises" → ExpressRoute private peering **plus [[Private Link]]**.

## AZ-500 Overlap

You know VPN Gateway and hybrid connectivity. The encryption options are what SC-100 adds.

## What's New in SC-100

- Separate **private** from **encrypted** in requirements.
- Design resiliency: two circuits in two peering locations, or VPN failover.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **ExpressRoute vs. [[VPN Gateway]]** | Private line, steady speed, not encrypted by default vs. over the internet, encrypted, cheaper. |
| **MACsec vs. IPsec** | One link, layer 2, Direct only vs. end to end, layer 3, any circuit. |
| **ExpressRoute vs. [[Private Link]]** | Connects your **network** vs. gives one **service** a private address. Often used together. |
| **Private peering vs. Microsoft peering** | VNets vs. Microsoft's public services. |

---

## Keywords

- Private connection, dedicated circuit, BGP, peering location
- MACsec, IPsec over ExpressRoute, ExpressRoute Direct
- Global Reach, Premium, maximum resiliency

---

## Related Services

- [[VPN Gateway]]
- [[Azure to AWS Site-to-Site VPN]] — VPN vs. ExpressRoute + AWS Direct Connect for multicloud
- [[Azure Virtual WAN]]
- [[Private Link]]
- [[Network Security Architecture]]
- [[Key Vault]]
- [[Azure Landing Zones]]
- [[Data Classification and Protection]]

---

## References

- [What is Azure ExpressRoute?](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-introduction) — Microsoft Learn
- [About encryption for ExpressRoute](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-about-encryption) — Microsoft Learn
- [[Exam Objectives]]
