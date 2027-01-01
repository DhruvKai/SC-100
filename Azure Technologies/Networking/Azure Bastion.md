---
tags:
  - sc100
type: cheat-sheet
domain:
  - infrastructure
---
# Azure Bastion

> [!IMPORTANT]
> - **Bastion is a secure front desk for RDP and SSH.** Admins connect to it over HTTPS, and the VMs need no public IP.
> - **Bastion = how admins get in. JIT = how long a port stays open.**
> - Record admin sessions, or make it private-only → **Premium**.
> - **Exam trap:** "**No public IP at all** on the VM" → **Bastion**. JIT only shortens the time the port is open.

Browser- (or native-client-) based RDP/SSH to a VM with **no public IP required on the VM itself** — traffic is brokered through the Bastion host over TLS 443. The *when to use it vs. JIT VM access* decision already lives in [[Securing IaaS and PaaS Services]]; this page is the mechanism and SKU mechanics.

## Core Capabilities

- **Deployment** — deployed **per virtual network**, not per VM or subscription, in a dedicated **AzureBastionSubnet** (/26 or larger, nothing else in it, no UDRs). One Bastion also serves **peered** VNets. The *target* VM never needs a public IP.
- **Basic / Standard tier** — both support peering. Basic is fixed at 2 instances. Standard adds native client, **IP-based connection** (VMs by private IP, including on-premises over VPN/[[Azure ExpressRoute|ExpressRoute]]), shareable links, custom ports and **2–50 instances**.
- **Premium tier** — adds session recording (to a Storage account) and a fully private-only deployment option (no public IP on the Bastion host itself, so it's reached over private connectivity; Bastion doesn't support Private Link).
- **Developer SKU** — free, shared, one VM at a time. Needs **no AzureBastionSubnet and no public IP**, and has **no peering support**. Not for production.

## Architecture

```mermaid
flowchart LR
    User["Admin (browser or native client)"] -->|TLS 443| Bastion["Azure Bastion<br/>(AzureBastionSubnet)"]
    Bastion -->|RDP/SSH over private IP| VM["Target VM<br/>(no public IP)"]
```

## Key Facts

- No inbound NSG rule opening RDP/SSH (3389/22) from the internet is ever needed — Bastion reaches the VM over its private IP inside the VNet.
- Session recording and private-only deployment are Premium-only — a scenario requiring either names that tier specifically.
- Bastion removes the exposure entirely (no public IP/open port, full stop); [[Securing IaaS and PaaS Services|JIT VM access]] narrows the *time window* a port is open when a public IP/direct path still exists — complementary, not interchangeable (full comparison in [[Securing IaaS and PaaS Services]]).

## How Many Bastions? (sizing questions)

> [!TIP]
> **Count connected networks, not VMs.** Networks peered directly to the Bastion's network share it. One Bastion needs one `AzureBastionSubnet`.

Given some VNets and VMs, how many Bastions and subnets are needed? **Count connected VNets, not VMs.**

1. Ignore the VM count. One dedicated Bastion serves many VMs.
2. Draw the peerings. Regional and global peering both work.
3. Pick the fewest VNets so that every VNet with VMs either **has** a Bastion or is **directly peered** to one that does. That number is the answer.
4. Subnets = Bastions. Each dedicated Bastion needs one `AzureBastionSubnet`, however many VM subnets the VNet has.
5. Choose the tier **last**, from features and concurrent sessions.

| Layout | Bastions | AzureBastionSubnets |
| --- | --- | --- |
| 1 VNet, 4 subnets, 40 VMs | 1 | 1 |
| Hub peered to 5 spokes, VMs in all | 1 (in the hub) | 1 |
| 3 VNets, no peering | 3 | 3 |
| A–B peered, C separate | 2 | 2 |
| A–B and B–C peered, A–C not | 1, in **B** | 1 |

- **Peering isn't transitive.** In the last row, a Bastion in A reaches B but not C. One in B reaches both.
- **Two tenants** → at least one Bastion each. Peered VNets in different *subscriptions* of one tenant can share.
- **[[Azure Virtual WAN|Virtual WAN]]** → Bastion can't go inside the virtual hub. Put it in a spoke VNet and use IP-based connection (Standard or higher).
- **Developer** has no peering support, so it never covers other VNets.
- **"Minimum number"** → use the method above. If the scenario demands isolation between environments, separate Bastions can be right.

**Does the tier change the count?** Rarely. It changes capacity:

| Tier | Instances | Max RDP sessions | Max SSH sessions |
| --- | --- | --- | --- |
| Basic | 2 (fixed) | 40 | 80 |
| Standard / Premium | 2–50 | 1,000 | 2,000 |

More sessions than Basic allows → move to Standard and add **instances**, not more Bastions.

## Exam Notes

- "Eliminate public IP exposure on VM management ports entirely" → Azure Bastion, not just NSG rules or JIT alone.
- "Recommend a solution for **protecting SSH/RDP access** to VMs" → **Azure Bastion**. JIT = exposure-window hardening, NSG = filter, forced tunneling = egress routing.
- "Connect using a native RDP/SSH client, not just the browser" → Standard tier or higher.
- "Record and audit privileged administrative sessions" → Premium tier's session recording.
- "Bastion host itself must have no public IP" → Premium tier's private-only deployment.

## Exam Scenario (got wrong): Protect SSH access to server VMs

> CompanyA (health services) is moving to a **fully mobile workforce** and migrating servers, user VMs and appliances to Azure. Recommend a solution for **protecting SSH access to server VMs**.

| Option | Verdict | What it actually does | Why it is / isn't the answer |
| --- | --- | --- | --- |
| **Azure Bastion** | ✅ | Managed PaaS jump host in **AzureBastionSubnet**. Admins connect over **TLS 443** (portal browser session, or native client on Standard+), and Bastion opens **SSH/RDP to the VM's private IP**. | Purpose-built **secure SSH/RDP access**. The VM needs **no public IP** and **port 22 is never opened to the internet**. Access is gated by **Entra ID sign-in + Azure RBAC** (so Conditional Access/MFA apply), works from **anywhere** (fits the mobile workforce), and there's no VPN to run. |
| Just-in-time (JIT) VM access | ❌ (my pick) | Defender for Cloud (**Defender for Servers Plan 2**) feature. It keeps 22/3389 **denied by NSG/Azure Firewall rules** and, on request, **temporarily opens** the port to the requester's source IP for a set time, then closes it. | It **reduces** exposure (time + source IP) but the VM still needs a **reachable path** (usually a public IP), and while open, **port 22 is exposed**. It's a **hardening control on direct access**, not a secure access solution. Best as a **complement** to Bastion. |
| Network security groups (NSGs) | ❌ | L3/L4 allow/deny rules by IP, port and protocol on a subnet/NIC | A **filter**, not an access solution. To allow SSH you'd still have to open 22 to some source, and it gives no identity check, no TLS brokering, no audit. Bastion still needs NSGs underneath. |
| Forced tunneling | ❌ | Routes a VNet's **outbound internet-bound** traffic (0.0.0.0/0 UDR) to on-prem or an NVA/Azure Firewall for inspection | **Egress control**. It has nothing to do with **inbound** admin SSH. (It can even break VMs with public IPs, because return traffic gets tunnelled.) |

**Why JIT was tempting:** it's the other famous "protect management ports" feature, and Secure Score recommends it ("management ports should be protected with JIT"). The tiebreaker is the question wording: **"protecting SSH *access*"** means *how admins securely connect*, which is Bastion. "Reduce the *attack surface/exposure window* of open management ports" would be JIT.

> ⚠️ The practice-test explanation says JIT "requires the **manual approval** of every access attempt". That's inaccurate. Learn describes an **Azure RBAC check** on the requester (`.../jitNetworkAccessPolicies/initiate/action`), after which Defender for Cloud opens the port. It describes no separate human approver.

```
Admins need to SSH/RDP into Azure VMs securely?
  ↓
Remove public IP + no open 22/3389 from internet, connect from anywhere?
  → Azure Bastion  (Premium: session recording, private-only)
Keep some direct path but shrink the exposure window?
  → JIT VM access (Defender for Servers P2) — complements Bastion
Just filter which IPs/ports reach a subnet?
  → NSG (a building block, not an access solution)
Inspect/route OUTBOUND internet traffic?
  → Forced tunneling / Azure Firewall (egress, unrelated to admin access)
Whole network-level access to many resources?
  → VPN Gateway (P2S/S2S) or Entra Private Access (ZTNA)
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| Azure Bastion vs. JIT VM access | Full comparison in [[Securing IaaS and PaaS Services]] — Bastion removes the public IP/open port requirement entirely; JIT narrows the exposure window when direct access still exists. |
| Azure Bastion vs. NSG | Secure brokered access (identity + TLS, no public IP) vs. a port/IP filter. Bastion relies on NSGs. NSGs alone don't provide secure access. |
| Azure Bastion vs. forced tunneling | Inbound admin access vs. outbound internet traffic routing. Different direction, different problem. |
| Azure Bastion vs. [[VPN Gateway]] / Entra Private Access | Per-VM RDP/SSH only vs. network-level (VPN) or per-app ZTNA access to many private resources ([[Identity as the Security Perimeter]]). |
| Basic vs. Standard vs. Premium | Standard adds native client, IP-based connection and scaling over Basic. Premium adds session recording and private-only deployment: the tier to name for audit recording or a fully private management plane. |

## AZ-500 Review

AZ-500 already covers deploying Azure Bastion and connecting to a VM through it at a configuration level. SC-100 adds: choosing the right tier for the scenario (session recording, private-only) and treating Bastion as one layer in a broader IaaS network architecture alongside NSGs, Azure Firewall, and JIT VM access — see [[Securing IaaS and PaaS Services]].

## Keywords

- Azure Bastion, AzureBastionSubnet
- Basic vs. Standard vs. Premium vs. Developer SKU
- Native client support, IP-based connection
- Session recording, private-only deployment
- No public IP on target VM
- One Bastion per group of directly peered VNets, AzureBastionSubnet /26

## Related Services

- [[Azure Landing Zones]] — a shared Bastion sits in the hub VNet
- [[Securing IaaS and PaaS Services]]
- [[Network Security Group]]
- [[Azure Firewall]]
- [[Private Link]]
- [[PIM]]
- [[Cloud Workload Protection (CWPP)]] — JIT VM access lives in Defender for Servers Plan 2
- [[VPN Gateway]]
- [[Identity as the Security Perimeter]] — Entra Private Access as the ZTNA alternative
- [[Conditional Access]] — applies to the Entra sign-in that gates Bastion
- [[Exam Objectives]]

## References

- [Azure Bastion overview](https://learn.microsoft.com/en-us/azure/bastion/bastion-overview) — Microsoft Learn
- [Azure Bastion configuration settings (SKUs/features)](https://learn.microsoft.com/en-us/azure/bastion/configuration-settings) — Microsoft Learn
- [Azure Bastion and VNet peering](https://learn.microsoft.com/en-us/azure/bastion/vnet-peering) — Microsoft Learn
- [Azure Bastion FAQ](https://learn.microsoft.com/en-us/azure/bastion/bastion-faq) — Microsoft Learn
- [Azure Bastion SKU comparison](https://learn.microsoft.com/en-us/azure/bastion/bastion-sku-comparison) — Microsoft Learn
- [Virtual network FAQ (transitive peering)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq) — Microsoft Learn
- [Just-in-time VM access](https://learn.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-overview) — Microsoft Learn
