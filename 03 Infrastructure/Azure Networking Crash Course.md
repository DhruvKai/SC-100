---
tags:
  - sc100
type: concept
domain:
  - infrastructure
aliases:
  - Azure Virtual Network
  - Azure VNet
  - VNet
  - Subnet
  - VNet peering
  - User-defined route
  - UDR
  - Azure networking basics
---

# Azure Networking Crash Course

> [!IMPORTANT]
> - **VNet** = your private network in Azure. One **region**, one **subscription**, and an address range you choose (for example `10.1.0.0/16`).
> - **Subnet** = a slice of the VNet's range. Resources (VM NICs, private endpoints, gateways) live **in a subnet**. Security (NSG) and routing (route table) are attached **per subnet**.
> - **Inside a VNet everything can talk to everything by default.** Segmentation is something **you add** (NSGs, Azure Firewall, UDRs).
> - **VNets are isolated from each other** until you connect them: **peering** (VNet ↔ VNet), **VPN Gateway / ExpressRoute** (VNet ↔ on-prem).
> - **Peering is NOT transitive.** A ↔ Hub ↔ B does **not** let A reach B. That's why hubs have a firewall that routes between spokes.
> - **Address ranges must not overlap** with anything you'll ever connect to (other VNets, on-prem). Plan IPs first.
> - **Exam trap:** **A ↔ Hub ↔ B doesn't connect A to B.** You need a route through the hub firewall.

> [!TIP]
> **Memory hook: Azure networking is an office building.**
>
> | Azure thing | In the building |
> | --- | --- |
> | VNet | The building (walls all round, private inside) |
> | Subnet | A floor |
> | NIC + private IP | A desk with an extension number |
> | NSG | A key-card lock on each floor's door (and on each desk) |
> | Route table (UDR) | Signposts: "all traffic to the street goes via the security desk" |
> | Azure Firewall | The security desk in the lobby (the **hub**) |
> | Peering | A sky bridge to the building next door (only between **two** buildings) |
> | VPN Gateway / ExpressRoute | A private road back to head office (on-prem) |
> | Public IP | The street address visitors use |
> | NAT Gateway | One mailroom that sends all outgoing post |
> | Private endpoint | Moving a supplier's (PaaS) desk **inside** your building |
> | DNS | The reception directory: name → extension number |

## Purpose

The minimum networking vocabulary needed to read SC-100 network scenarios: what each Azure networking piece is, how traffic flows, and which piece secures which flow.

---

## 1. The Building Blocks

| Piece | What it is | Scope |
| --- | --- | --- |
| **Virtual network (VNet)** | Private, isolated network with one or more address spaces | One region, one subscription |
| **Subnet** | Range inside the VNet; spans all availability zones of the region | Inside one VNet |
| **Network interface (NIC)** | A VM's network card; gets a private IP from the subnet | Attached to one VM |
| **Private IP** | Address from the subnet range; dynamic or static | Inside the VNet |
| **Public IP** | Internet-reachable address resource (Standard SKU) | Attached to NIC, LB, gateway, firewall… |
| **[[Network Security Group\|NSG]]** | Stateful allow/deny rules on IP, port, protocol (L3/L4) | Subnet or NIC |
| **Route table (UDR)** | Your own routes overriding Azure's defaults | Subnet |
| **Peering** | Direct private link between two VNets over Microsoft's backbone | Two VNets |
| **[[VPN Gateway]] / [[Azure ExpressRoute\|ExpressRoute]]** | Connects a VNet to on-prem (encrypted internet tunnel / private circuit) | `GatewaySubnet` |
| **NAT Gateway** | Shared outbound-only internet access for a subnet | Subnet |
| **Private endpoint** | A PaaS resource's private IP inside your subnet ([[Private Link]]) | Subnet |
| **Private DNS zone** | Name resolution for private IPs (e.g. `privatelink.blob.core.windows.net`) | Linked to VNets |

**Cost note:** VNets and subnets are free. You pay for peering traffic (per GB), gateways, firewalls, public IPs and NAT Gateway.

---

## 2. IP Addresses in Five Minutes

**CIDR**: the `/n` says how many bits are fixed. Smaller `n` = bigger range.

| Prefix | Addresses | Usable in Azure (minus 5) | Typical use |
| --- | --- | --- | --- |
| `/16` | 65,536 | n/a (VNet size) | A whole VNet |
| `/24` | 256 | 251 | A normal workload subnet |
| `/26` | 64 | 59 | `AzureFirewallSubnet`, `AzureBastionSubnet` minimum |
| `/27` | 32 | 27 | `GatewaySubnet` (recommended minimum) |
| `/29` | 8 | **3** | Smallest subnet Azure allows |

- Use **private ranges** (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- **Azure reserves 5 IPs in every subnet**: e.g. in `10.1.1.0/24`:
  - `.0` network address
  - `.1` default gateway
  - `.2` and `.3` Azure DNS mapping
  - `.255` broadcast
- **No overlaps.** Two VNets with the same range can't be peered. A VNet overlapping on-prem can't be connected by VPN/ExpressRoute. Fixing this later means rebuilding.

> [!TIP]
> **Hook: "Five are mine," says Azure.** Every subnet loses 5 IPs. A `/29` (8 addresses) leaves you **3**.

---

## 3. Subnets: Rules and Special Ones

- A resource's NIC belongs to **one** subnet. Moving between VNets means redeploying.
- **Subnets are a security boundary only when you make them one**: attach an NSG and/or a route table.
- **Subnet delegation**: hands a subnet to a PaaS service that injects itself (e.g. App Service VNet integration, SQL Managed Instance).
- **Private subnet** (`defaultOutboundAccess = false`): VMs get **no automatic internet outbound**. Since **31 March 2026**, new VNets created with the current API make subnets **private by default** (see §8).

**Special subnets (exact names, nothing else inside):**

| Name | For | Size |
| --- | --- | --- |
| `GatewaySubnet` | VPN Gateway, ExpressRoute gateway | `/27` or larger recommended |
| `AzureFirewallSubnet` | [[Azure Firewall]] | `/26` |
| `AzureFirewallManagementSubnet` | Firewall forced-tunnelling / Basic SKU management | `/26` |
| `AzureBastionSubnet` | [[Azure Bastion]] | `/26` or larger |

Application Gateway also needs its **own dedicated subnet** (any name).

---

## 4. Traffic Inside One VNet

```mermaid
flowchart LR
    subgraph VNet["VNet 10.1.0.0/16"]
        subgraph Web["Subnet web 10.1.1.0/24<br/>NSG-web"]
            VM1["VM web"]
        end
        subgraph App["Subnet app 10.1.2.0/24<br/>NSG-app"]
            VM2["VM app"]
        end
        subgraph Data["Subnet data 10.1.3.0/24<br/>NSG-data"]
            PE["Private endpoint<br/>(SQL)"]
        end
    end
    VM1 -->|"allowed: 443"| VM2
    VM2 -->|"allowed: 1433"| PE
    VM1 -.->|"denied by NSG-data"| PE
```

- **Default = flat.** System routes send every in-VNet address directly. The NSG default rule `AllowVnetInBound` (priority 65000) lets it in.
- **To segment** (web → app → data only): add NSG rules with **lower priority numbers** (100–4096) that deny what you don't want. Use **Application Security Groups** to write rules by role ("web servers") instead of IPs.
- NSG on subnet **and** NIC → traffic must pass **both** (inbound: subnet first, then NIC).
- Full rule mechanics: [[Network Security Group]].

---

## 5. Routing: Who Decides Where Packets Go?

Azure creates **system routes** automatically:

| Destination | Next hop |
| --- | --- |
| The VNet's own range | Virtual network (direct) |
| Peered VNet ranges | VNet peering |
| On-prem ranges (learned via gateway / BGP) | Virtual network gateway |
| `0.0.0.0/0` (everything else) | Internet |

**User-defined routes (UDRs)** override them, per subnet, in a **route table**. Next-hop types: **Virtual appliance** (firewall/NVA IP), **Virtual network gateway**, **Virtual network**, **Internet**, **None** (drop).

**How Azure picks a route:**
1. **Longest prefix wins** (`10.1.2.0/24` beats `10.0.0.0/8`).
2. Tie → **UDR** beats **BGP** beats **system** route.

**The classic security pattern (forced tunnelling / egress inspection):**
- On every spoke subnet: route table with `0.0.0.0/0 → next hop: Azure Firewall private IP`.
- Plus spoke-to-spoke prefixes → firewall. That's how spokes talk through the hub despite non-transitive peering.

> [!TIP]
> **Hook: "Longest wins, then U-B-S"** (UDR, BGP, System).

---

## 6. Filtering: Which Lock Goes Where?

| Control | Layer | Placed at | Good for |
| --- | --- | --- | --- |
| [[Network Security Group\|NSG]] (+ ASG) | L3/L4, stateful | Subnet / NIC | Segmentation between tiers, blocking ports. Free |
| [[Azure Firewall]] | L3–L7, FQDN filtering, threat intel; Premium: IDPS, TLS inspection | Hub VNet | Central egress control, spoke ↔ spoke, on-prem ↔ Azure |
| [[Azure Web Application Firewall\|WAF]] on [[Front Door and Application Gateway\|App Gateway / Front Door]] | L7 HTTP(S) | In front of web apps | OWASP attacks (SQLi, XSS) |
| [[DDoS Protection]] | L3/L4 volumetric | VNet (Network) or public IP (IP Protection) | Floods against public IPs |
| [[Network Security Perimeter]] | PaaS boundary | Around PaaS resources | PaaS ↔ PaaS / public access control |

Layering and the decision logic: [[Network Security Architecture]].

---

## 7. Connecting Networks

```mermaid
flowchart TD
    OnPrem["🏢 On-prem"] -->|"VPN Gateway (IPsec) /<br/>ExpressRoute (private circuit)"| Hub
    subgraph Hub["Hub VNet"]
        GW["Gateway<br/>(GatewaySubnet)"]
        FW["Azure Firewall<br/>(AzureFirewallSubnet)"]
        BAS["Bastion<br/>(AzureBastionSubnet)"]
    end
    Hub <-->|peering| S1["Spoke VNet A<br/>(workload 1)"]
    Hub <-->|peering| S2["Spoke VNet B<br/>(workload 2)"]
    S1 -.->|"no direct path:<br/>peering not transitive,<br/>UDR sends via firewall"| S2
```

| Need | Use |
| --- | --- |
| VNet ↔ VNet (same or other region) | **VNet peering** (global peering across regions). Low latency, Microsoft backbone, not encrypted by default |
| Many VNets, shared services, central inspection | **Hub-and-spoke**: hub = firewall + gateway + Bastion; spokes = workloads. See [[Azure Landing Zones]] |
| Hub-and-spoke as a Microsoft-managed service, many branches | [[Azure Virtual WAN]] |
| Manage peering/security rules across hundreds of VNets | [[Azure Virtual Network Manager]] (connectivity configs + **security admin rules** that NSGs can't override) |
| Site ↔ Azure over the internet, encrypted | [[VPN Gateway]] **site-to-site** (IPsec) |
| A single user's laptop ↔ Azure | [[VPN Gateway]] **point-to-site**, or better: [[Global Secure Access\|Entra Private Access]] |
| Site ↔ Azure, private, predictable bandwidth | [[Azure ExpressRoute]] (**not encrypted by default**: add MACsec on ExpressRoute Direct or IPsec over it) |
| Spokes use the hub's VPN/ER gateway | Peering with **gateway transit** (hub) + **use remote gateways** (spoke) |
| Admin RDP/SSH without public IPs | [[Azure Bastion]] |

---

## 8. Internet In and Out

**Inbound (internet → you):**
- **Public IP** on a VM = direct exposure. **Avoid.** Use Bastion for admin and a load balancer or proxy for apps.
- **Standard SKU only.** Basic public IPs retired **30 Sept 2025**. Standard is **secure by default**: closed until an NSG allows traffic.
- Web apps → [[Front Door and Application Gateway|Application Gateway or Front Door]] + WAF. Non-HTTP → [[Azure Load Balancer]] (L4) or Azure Firewall DNAT.

**Outbound (you → internet):**

| Method | Notes |
| --- | --- |
| **Azure Firewall** (via UDR `0.0.0.0/0`) | Inspect, filter by FQDN, log. The security answer |
| **NAT Gateway** | Simple, scalable SNAT with fixed public IPs; no inspection |
| Load balancer outbound rules / instance public IP | Works but less control |
| ~~Default outbound access~~ | Hidden, Microsoft-owned IP. Being phased out: new VNets after **31 March 2026** get **private subnets by default** |

---

## 9. Reaching PaaS Services (Storage, SQL, Key Vault…)

| | **Service endpoint** | **Private endpoint** ([[Private Link]]) |
| --- | --- | --- |
| How | Subnet traffic to the service takes the Azure backbone; service firewall allows "this subnet" | The service gets a **private IP in your subnet** |
| Service still has a public endpoint? | **Yes** (only locked to your subnet) | Can **disable public access** completely |
| Works from on-prem / peered VNets | No | **Yes** |
| Data exfiltration protection | Only with service endpoint policies (Storage) | Mapped to **one resource instance** |
| DNS changes | None | Needs **private DNS zone** |
| Cost | Free | Per hour + per GB |

> [!TIP]
> **Hook: endpoint = "a reserved lane on the public road"; private endpoint = "the shop moves into your building."** The exam prefers **private endpoints**.

When each one is the exam answer: [[Service Endpoint vs Private Endpoint vs Private Link]]. Broader PaaS hardening: [[Securing IaaS and PaaS Services]].

---

## 10. DNS

- **Azure-provided DNS** (default): resolves Azure names and the internet. Reached at the virtual IP **168.63.129.16**.
- **Custom DNS servers** (e.g. domain controllers): set on the VNet.
- **Private DNS zones**: hold private records, linked to VNets. Required so `mystorage.blob.core.windows.net` resolves to the **private endpoint IP**, not the public one.
- **Azure DNS Private Resolver**: lets **on-prem** resolve private DNS zones (and Azure resolve on-prem names) without running DNS VMs.
- **Classic private endpoint failure:** wrong DNS → the name resolves to the public IP → traffic is blocked or goes public.

---

## 11. Seeing the Traffic

| Tool | What |
| --- | --- |
| [[Network Watcher and Lighthouse\|Network Watcher]] | IP flow verify, next hop, connection troubleshoot, packet capture |
| **VNet flow logs** | Who talked to whom. **NSG flow logs are retiring** (no new ones since 30 June 2025, gone 30 Sept 2027). See [[Azure Security Logging]] |
| Traffic Analytics | Visualization on top of flow logs |
| [[Virtual Network TAP]] | Copy of packets to an NDR/IDS appliance |
| Azure Firewall logs | Allowed/denied flows, threat-intel hits → [[Microsoft Sentinel]] |

---

## 12. One Packet's Journey (Putting It Together)

**A VM in Spoke A downloads an update from the internet:**
1. VM → subnet's **NSG outbound** rules check port 443 → allowed.
2. Subnet's **route table**: `0.0.0.0/0 → Azure Firewall` (UDR beats the system "Internet" route).
3. Packet crosses **peering** to the hub.
4. **Azure Firewall** application rule: is `*.windowsupdate.com` allowed? Yes → SNAT to the firewall's public IP.
5. Leaves through the firewall's **Standard public IP**, which is protected by **DDoS Protection** if enabled.
6. Logged in **firewall logs + VNet flow logs** → Sentinel.

**The same VM reads a storage account:**
1. DNS → **private DNS zone** returns the **private endpoint IP**.
2. Traffic stays inside the VNet. The storage account has **public access disabled**.

---

## Why Architects Choose It

- **Topology is security.** Hub-and-spoke centralizes inspection (firewall), entry (gateway) and admin (Bastion), so each workload team can't bypass them.
- **IP planning** decides what can ever be connected. Overlap is a permanent blocker.
- Default-flat VNets and default internet outbound are **convenience, not security**. Architects make segmentation and egress **explicit**.
- PaaS access through **private endpoints** removes public exposure and supports data-exfiltration requirements.

## When to Use

- Reading any SC-100 scenario that mentions VNets, spokes, peering, gateways, subnets or private endpoints.
- Designing segmentation (NSG/ASG per tier), egress control (UDR → firewall) and hybrid connectivity.

## When NOT to Use

- **User-to-app** access for remote staff → identity-based [[Global Secure Access|Entra Private Access]] (ZTNA), not more VPNs and network rules.
- **Choosing** between security controls in depth → [[Network Security Architecture]] and [[Evaluating Network Security and SSE Solutions]]. This note is the vocabulary underneath them.

---

## Exam Tips

- "Spoke A can't reach Spoke B" → **peering isn't transitive**. Fix with UDR → hub firewall (or AVNM connectivity / Virtual WAN).
- "Force all internet traffic through inspection" → **UDR `0.0.0.0/0` → Azure Firewall**.
- "Spokes must use the hub's VPN gateway" → **gateway transit + use remote gateways**.
- "Block traffic between tiers in the same VNet" → **NSG (+ ASG)**. Don't need a firewall for that alone.
- "Org-wide rules that app teams' NSGs can't override" → **AVNM security admin rules**.
- "PaaS reachable only privately, also from on-prem" → **private endpoint + private DNS zone (+ DNS Private Resolver)**.
- "Private endpoint deployed but app still hits the public IP" → **DNS** problem.
- "ExpressRoute must be encrypted" → **MACsec** (ExpressRoute Direct) or **IPsec VPN over ExpressRoute**.
- "VM needs no internet exposure for admin" → **Bastion** (no public IP) and/or JIT.

---

## AZ-500 Overlap

AZ-500 covered configuring NSGs, ASGs, service endpoints, private endpoints, Azure Firewall, Bastion, VPN and peering. You already know the **how**. SC-100 asks **which combination** a design needs and **why**, at the topology level.

## What's New in SC-100

- Topology as a security decision: hub-and-spoke vs. Virtual WAN inside a landing zone.
- Central governance of many VNets: AVNM security admin rules, Azure Policy, Firewall Manager.
- Identity-based access (SSE/ZTNA) **replacing** network-perimeter access for users.
- Recent platform changes: private subnets by default (from 31 March 2026), Basic public IP retired, VNet flow logs replacing NSG flow logs.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **VNet vs. subnet** | Whole isolated network (region-scoped) vs. a slice of it where NSG and route table attach |
| **NSG vs. [[Azure Firewall]]** | Free, distributed L3/L4 allow/deny per subnet/NIC vs. central, paid L3–L7 with FQDN filtering, threat intel, IDPS |
| **NSG vs. route table** | Decides **whether** traffic is allowed vs. **where** it goes |
| **Peering vs. [[VPN Gateway]]** | VNet ↔ VNet over the backbone vs. VNet ↔ on-prem (or legacy VNet-to-VNet) over encrypted IPsec |
| **[[VPN Gateway]] vs. [[Azure ExpressRoute\|ExpressRoute]]** | Encrypted tunnel over the internet vs. private circuit, not encrypted by default |
| **Service endpoint vs. [[Private Link\|private endpoint]]** | Subnet allowed to reach the service's **public** endpoint vs. service gets a **private IP** in your VNet |
| **NAT Gateway vs. Azure Firewall (outbound)** | Simple SNAT, no inspection vs. filtered, logged, inspected egress |
| **Hub-and-spoke vs. [[Azure Virtual WAN]]** | You build and manage the hub VNet vs. Microsoft-managed hub at scale |
| **[[Azure Virtual Network Manager\|AVNM]] security admin rules vs. NSG** | Central rules evaluated **before** NSGs, can't be overridden by app teams vs. local rules |
| **Azure-provided DNS vs. private DNS zone** | Default public/Azure resolution vs. your private records (needed for private endpoints) |

---

## Keywords

- VNet, address space, CIDR, subnet, NIC, private IP, public IP (Standard SKU)
- 5 reserved IPs, `/29` smallest subnet, overlapping address space
- GatewaySubnet, AzureFirewallSubnet, AzureBastionSubnet, subnet delegation, private subnet
- System routes, user-defined route (UDR), next hop virtual appliance, forced tunnelling, `0.0.0.0/0`
- VNet peering, global peering, non-transitive, gateway transit, use remote gateways
- Hub-and-spoke, Virtual WAN, AVNM, security admin rules
- NAT Gateway, default outbound access, SNAT
- Service endpoint, private endpoint, private DNS zone, DNS Private Resolver, 168.63.129.16
- VNet flow logs, Network Watcher, Traffic Analytics

---

## Related Services

- [[Service Endpoint vs Private Endpoint vs Private Link]]
- [[Network Security Group]]
- [[Azure Firewall]]
- [[Azure Firewall Manager]]
- [[Private Link]]
- [[VPN Gateway]]
- [[Azure ExpressRoute]]
- [[Azure Virtual WAN]]
- [[Azure Virtual Network Manager]]
- [[Azure Bastion]]
- [[Azure Load Balancer]]
- [[Front Door and Application Gateway]]
- [[Azure Web Application Firewall]]
- [[DDoS Protection]]
- [[Network Security Perimeter]]
- [[Network Watcher and Lighthouse]]
- [[Virtual Network TAP]]
- [[Network Security Architecture]]
- [[Securing IaaS and PaaS Services]]
- [[Azure Landing Zones]]
- [[Global Secure Access]]
- [[Zero Trust]]

---

## References

- [What is Azure Virtual Network?](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview) — Microsoft Learn
- [Azure Virtual Network FAQ (reserved IPs, sizes)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq) — Microsoft Learn
- [Private IP addresses](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/private-ip-addresses) — Microsoft Learn
- [Virtual network traffic routing](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview) — Microsoft Learn
- [Virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview) — Microsoft Learn
- [Default outbound access in Azure](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access) — Microsoft Learn
- [Hub-spoke network topology in Azure](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke) — Azure Architecture Center
- [[Exam Objectives]]
