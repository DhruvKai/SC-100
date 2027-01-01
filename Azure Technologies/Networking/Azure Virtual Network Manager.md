---
tags:
  - sc100
type: service
domain:
  - infrastructure
aliases:
  - Virtual Network Manager
  - AVNM
  - Security admin rules
---

# Azure Virtual Network Manager

> [!IMPORTANT]
> - **Manage hundreds of VNets as one group**: how they connect, what's always blocked, and their routes.
> - **Security admin rules are checked before NSGs.** The central team's "deny" can't be undone by an app team.
> - **Nothing changes until you deploy the configuration to a region.**
> - **Exam trap:** Rules configured but nothing changed → you didn't **deploy** them to the region.

## Purpose

Central management of connectivity, security and routing for many virtual networks across subscriptions.

---

## Security Admin Rules vs. NSG

| | **Security admin rule** | **[[Network Security Group]]** |
| --- | --- | --- |
| Set by | Central network or governance team | Application team |
| Applies to | Whole VNets, through network groups | Subnets and NICs |
| Evaluated | **First** | After |
| Actions | Allow, **Always Allow**, Deny | Allow, Deny |

| Action | What happens next |
| --- | --- |
| **Deny** | Traffic stops. The NSG is never asked. |
| **Allow** | Moves on to the NSG, which can still deny it |
| **Always Allow** | Goes through. The NSG can't block it. |

They don't apply to private endpoints.

## What It Manages

| Configuration | Does |
| --- | --- |
| **Connectivity** | Builds mesh or hub-and-spoke |
| **Security admin** | Company-wide network rules |
| **Routing** | User-defined routes at scale |

**Network groups** can fill themselves using [[Azure Policy]] conditions, so new VNets are covered automatically.

---

## Why Architects Choose It

- Guardrails that application teams can't override, while they keep control of their own NSGs.
- Scope can be a management group, which fits [[Azure Landing Zones]].
- Safer rollout, region by region.

## When to Use

- Block RDP and SSH from the internet everywhere.
- Guarantee that monitoring or patching traffic is never blocked by an NSG.
- Connect many spokes the same way.

## When NOT to Use

- Inspecting traffic or filtering by domain name → [[Azure Firewall]].
- Rules for one subnet → [[Network Security Group]].
- Public access to PaaS → [[Network Security Perimeter]].

---

## Exam Tips

- "Application teams must not be able to override" a network rule → **security admin rule**.
- "Enforce a port block across all subscriptions" → **Virtual Network Manager** with network groups.
- "Always reach the management service, whatever the NSG says" → **Always Allow**.
- Configured but nothing happened → it wasn't **deployed** to the region.

## AZ-500 Overlap

You know NSGs. This is the layer above them.

## What's New in SC-100

- Split network duties: the central team sets limits, teams work inside them.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Security admin rules vs. NSG** | Central, first, whole VNets vs. local, second, subnets and NICs. |
| **Virtual Network Manager vs. [[Azure Policy]]** | Applies the actual network configuration vs. checks or enforces resource settings, such as "every subnet has an NSG". |
| **Virtual Network Manager vs. [[Azure Firewall Manager]]** | VNet connectivity and basic rules vs. firewall and WAF policies. |
| **Virtual Network Manager vs. [[Azure Virtual WAN]]** | Manages your VNets vs. provides a managed transit hub. |

---

## Keywords

- Network group, security admin rule, Always Allow
- Mesh, hub and spoke, centralized network governance

---

## Related Services

- [[Azure Networking Crash Course]]
- [[Network Security Group]]
- [[Azure Firewall]]
- [[Azure Policy]]
- [[Azure Landing Zones]]
- [[Network Security Architecture]]
- [[Azure Virtual WAN]]
- [[Azure Firewall Manager]]

---

## References

- [What is Azure Virtual Network Manager?](https://learn.microsoft.com/en-us/azure/virtual-network-manager/overview) — Microsoft Learn
- [Security admin rules](https://learn.microsoft.com/en-us/azure/virtual-network-manager/concept-security-admins) — Microsoft Learn
- [[Exam Objectives]]
