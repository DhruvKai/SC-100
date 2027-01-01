---
tags:
  - sc100
type: concept
status: needs-verification
domain:
  - infrastructure
aliases:
  - Azure to AWS VPN
  - AWS to Azure VPN
  - Multicloud connectivity
  - Multicloud network connectivity
  - Virtual private gateway
  - AWS virtual private gateway
  - Customer gateway
  - Local network gateway
---

# Azure to AWS Site-to-Site VPN (Multicloud Network Connectivity)

> [!IMPORTANT]
> - **Each cloud gets its own VPN gateway at the edge of its network.** In Azure that's an **Azure VPN Gateway** in the VNet's `GatewaySubnet`. In AWS it's a **virtual private gateway** (or **Transit Gateway**) attached to the VPC.
> - **Each side also gets an object describing the other side.** Azure gets a **local network gateway** (meaning "this is AWS"). AWS gets a **customer gateway** (meaning "this is Azure").
> - **Nothing is installed on the cluster nodes.** EKS or AKS nodes reach the other cloud through **route tables** (BGP or static routes) and **security groups / NSGs**.
> - **Network connectivity ≠ management connectivity.** Onboarding an EKS cluster to Defender for Cloud or [[Azure Arc]] needs **no VPN**. It uses the AWS connector and outbound HTTPS.
> - **Exam trap:** "Protect" or "assess" the AWS cluster → **AWS connector**, no VPN. "Communicate privately" → **VPN**.

## Purpose

A private, IPsec-encrypted network path between an Azure VNet and an AWS VPC, so workloads in each cloud talk over private IPs instead of public endpoints.

---

## Plain Language

Think of two office buildings, Azure and AWS, each with its own front door for the tunnel. You install a door in each building: the **Azure VPN Gateway** and the **AWS virtual private gateway**. Each building then needs a card that says where the other building is. In Azure that card is the **local network gateway**. In AWS it's the **customer gateway**. The tunnel runs door to door. The people inside (VMs, EKS and AKS nodes) don't carry anything. The building's signposts (route tables) send them to the door when the address belongs to the other cloud.

**Memory hook:** *Gateway at the edge, a card for the other side, routes for the nodes.*

---

## Azure ↔ AWS Component Map

| Role | Azure | AWS |
| --- | --- | --- |
| The private network | Virtual network (VNet) | VPC |
| **Tunnel endpoint (gateway)** | **Azure VPN Gateway** (route-based, in `GatewaySubnet`) | **Virtual private gateway (VGW)** attached to the VPC, or **Transit Gateway** for many VPCs |
| **Object representing the other cloud** | **Local network gateway**: AWS tunnel outside IP, AWS address space or BGP peer IP + ASN | **Customer gateway**: Azure VPN Gateway public IP + Azure ASN |
| The tunnel itself | **Connection** (S2S IPsec, pre-shared key, BGP on/off) | **Site-to-Site VPN connection** (always 2 tunnels) |
| Route learning | BGP, or static address space on the local network gateway | **Route propagation** on the VPC route tables, or static routes |
| Traffic filtering | NSG, [[Azure Firewall]] | Security groups, network ACLs |
| Private circuit alternative | [[Azure ExpressRoute]] | AWS Direct Connect |

> [!TIP]
> **The naming trap:** each cloud names the object after the remote side as seen from where you stand. Azure's local network gateway describes **AWS**. AWS's customer gateway describes **Azure**. Neither is a device you deploy. They're configuration records.

---

## Build Order (why it goes Azure → AWS → Azure)

Each side needs an IP address that only exists once the other side is built, so the build zig-zags:

| Step | Where | What | Why at this point |
| --- | --- | --- | --- |
| 1 | Azure | VNet + `GatewaySubnet`, then **Azure VPN Gateway** (route-based, **active-active**, BGP ASN e.g. 65000, custom **APIPA** BGP addresses in 169.254.21.0–169.254.22.255) | Creates the **Azure public IPs** that AWS needs. Takes the longest to deploy |
| 2 | AWS | **Customer gateway** for each Azure public IP (Azure ASN) | AWS now knows where Azure is |
| 3 | AWS | **Virtual private gateway** attached to the VPC (or Transit Gateway) | AWS-side tunnel endpoint |
| 4 | AWS | **Site-to-Site VPN connection(s)**: each has **2 tunnels**, a /30 inside CIDR in 169.254.x.x for BGP, and a pre-shared key | Produces the **AWS outside IPs + PSKs** that Azure needs |
| 5 | Azure | **Local network gateway** per AWS tunnel (AWS outside IP, AWS BGP peer IP, AWS ASN) | Azure now knows where AWS is |
| 6 | Azure | **Connection** per local network gateway (S2S IPsec, same PSK, BGP enabled) | Tunnels come up |
| 7 | Both | **Routes**: enable VGW route propagation on the VPC route tables; Azure learns AWS prefixes via BGP. Open security groups and NSGs for the other side's CIDR | **This is how the nodes get connectivity** |

**High availability:** AWS always gives 2 tunnels per VPN connection. Two AWS connections to an **active-active** Azure gateway gives **4 tunnels**, so 4 local network gateways and 4 connections in Azure. An active-standby Azure gateway supports only one custom APIPA address, which is why the Learn design uses active-active.

**Requirement that breaks the design:** **overlapping address spaces**. VNet and VPC CIDRs must not overlap.

---

## Where do the Kubernetes Nodes Fit?

| Question | Answer |
| --- | --- |
| Is a VPN gateway installed on EKS or AKS nodes? | **No.** Gateways are network-edge resources: one per VNet or VPC (or per hub) |
| How do EKS nodes reach Azure? | The node subnets' **route table** sends the Azure CIDR to the **VGW** (propagated). The **security group** allows it |
| How do AKS nodes reach AWS? | The VNet (or the hub, via peering with "use remote gateway") learns AWS prefixes over BGP. NSG and [[Azure Firewall]] allow it |
| Hub-and-spoke? | Put the Azure VPN Gateway in the **hub**. Spokes (AKS) peer to the hub and use the remote gateway |
| Many VPCs? | AWS **Transit Gateway** instead of a per-VPC VGW. On the Azure side, consider [[Azure Virtual WAN]] |

---

## Why architects choose it

- **Private IP connectivity across clouds** with no app traffic on public endpoints. That covers APIs, databases and service-to-service calls.
- **Encrypted in transit** (IPsec/IKE) with no third-party appliance. Both sides use managed gateways.
- **Fast to stand up** compared with private circuits. It's the default first answer for "connect AWS VPC to Azure VNet".
- **Fits hub-and-spoke**: one gateway in the hub serves every spoke.

## When to use

- A workload in AWS (EKS, EC2) must reach Azure resources over **private IPs**, or the other way round.
- The scenario says *encrypted*, *over the internet*, *quickly* or *cost-effective* cross-cloud connectivity.
- Moderate bandwidth and a variable-latency internet path are acceptable.

## When NOT to use

- **Security or management onboarding only** (Defender for Cloud CSPM, Defender for Containers on EKS, Defender for Servers on EC2) → the **AWS connector** in [[Microsoft Defender for Cloud]] and [[Azure Arc]]. No network tunnel is needed.
- **High, predictable bandwidth or a private circuit SLA** → [[Azure ExpressRoute]] + AWS Direct Connect, usually meeting at a colocation or cloud-exchange provider.
- **User access to apps** in either cloud → [[Global Secure Access|Entra Private Access]], not a network-to-network VPN.
- **A single public API** called across clouds → can use a public endpoint protected by [[API Management and Security|Azure API Management]], WAF and mTLS or OAuth, with no VPN. Choose based on the requirement wording.

---

## Exam Tips

- "Which component do you deploy in **AWS**?" → **virtual private gateway** (+ customer gateway + Site-to-Site VPN connection). "In **Azure**?" → **Azure VPN Gateway** (+ local network gateway + connection).
- **Local network gateway = the other side's details**, created in Azure. **Customer gateway = Azure's details**, created in AWS.
- Gateways go **per network** (VNet or VPC, or hub), **never per node**. Nodes only need routes and security rules.
- Gateway **SKU**: route-based VPN (policy-based isn't used for this design). Basic SKU doesn't support BGP or active-active.
- "Encrypted connection between clouds" → S2S VPN is IPsec-encrypted. **ExpressRoute and Direct Connect aren't encrypted by default.**
- "Bring EKS under Defender for Containers" → AWS connector, **not** a VPN.

---

## AZ-500 overlap

- **Already known from AZ-500:** S2S vs. P2S, `GatewaySubnet`, gateway SKUs, local network gateway, pre-shared key, BGP basics, ExpressRoute vs. VPN.
- AZ-500 tests Azure-to-on-premises. The AWS side is new.

## What's new in SC-100

- **Multicloud design:** treating AWS as "just another remote site", mapping Azure objects to AWS objects, and the build order between the two.
- **Separating network connectivity from security onboarding.** Defender for Cloud multicloud uses connectors, not tunnels.
- **Placement in hub-and-spoke** and the choice of VPN vs. ExpressRoute/Direct Connect vs. Private Access.

---

## Related Services

- [[VPN Gateway]]: S2S and P2S, protocols, SKUs
- [[Azure ExpressRoute]]: private circuit alternative (pairs with AWS Direct Connect)
- [[Azure Virtual WAN]]: managed hub for many VPN sites
- [[Network Security Architecture]]: hub-and-spoke, segmentation
- [[Azure Firewall]]: inspecting cross-cloud traffic in the hub
- [[Container and Kubernetes Security]]: EKS and AKS security, Defender for Containers
- [[Microsoft Defender for Cloud]]: AWS connector for posture and workload protection
- [[Azure Arc]]: management plane for AWS machines and Kubernetes clusters
- [[Global Secure Access]]: user-to-app access instead of a network tunnel
- [[Azure Networking Crash Course]]
- [[API Management and Security]]: public, authenticated API alternative to a tunnel

---

## Common Exam Confusion

### VPN gateway vs. local network gateway vs. customer gateway vs. virtual private gateway

| Object | Cloud | What it is | Represents |
| --- | --- | --- | --- |
| Azure VPN Gateway | Azure | Deployed gateway (VMs managed by Azure) in `GatewaySubnet` | Azure's own tunnel endpoint |
| Local network gateway | Azure | Configuration record | **The remote side (AWS)** |
| Virtual private gateway | AWS | Deployed gateway attached to a VPC | AWS's own tunnel endpoint |
| Customer gateway | AWS | Configuration record | **The remote side (Azure)** |

### Site-to-Site VPN vs. ExpressRoute + Direct Connect

| | S2S VPN | ExpressRoute + Direct Connect |
| --- | --- | --- |
| Path | Public internet, IPsec tunnel | Private circuits via a cloud exchange |
| Encrypted by default | Yes | No (add MACsec or IPsec on top) |
| Bandwidth and latency | Variable, gateway SKU bound | High, predictable |
| Setup time and cost | Hours, low | Weeks, high |

### Network tunnel vs. Defender for Cloud AWS connector

| | S2S VPN | AWS connector / Azure Arc |
| --- | --- | --- |
| Purpose | Workload traffic over private IPs | Posture, threat protection and management |
| Needs IP routing between clouds | Yes | No: API-based and outbound HTTPS |
| Exam trigger | "Communicate privately", "connect networks" | "Assess", "protect", "govern", "onboard" |

---

## Keywords

- Connect AWS VPC to Azure VNet
- Virtual private gateway (VGW), Transit Gateway, customer gateway
- Azure VPN Gateway, local network gateway, connection, pre-shared key
- Active-active, BGP, ASN, APIPA 169.254.21.x / 169.254.22.x
- Two tunnels per AWS VPN connection, four tunnels total
- Route propagation, security groups, non-overlapping CIDRs
- ExpressRoute + Direct Connect, cloud exchange
- EKS cluster connectivity to Azure

---

## References

- [How to connect AWS and Azure using a BGP-enabled VPN gateway](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-aws-bgp) — Microsoft Learn
- [Configure BGP for VPN Gateway](https://learn.microsoft.com/en-us/azure/vpn-gateway/bgp-howto) — Microsoft Learn
- [Site-to-Site VPN between AWS and Azure with dynamic routing](https://repost.aws/knowledge-center/vpn-azure-aws-bgp) — AWS re:Post

---

## Verification Flag

- **AWS-side steps and defaults** (VGW ASN 64512, inside tunnel CIDRs, console flow) come from the Learn tutorial and AWS re:Post. Microsoft's tutorial itself says to check AWS documentation for current AWS steps.
- **Microsoft Learn's own SC-100 practice case study** that uses this pattern wasn't checked against this note. Confirm its exact answer wording (for example "virtual private gateway" vs. "Transit Gateway").
