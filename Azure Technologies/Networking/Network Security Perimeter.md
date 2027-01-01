---
tags:
  - sc100
type: service
domain:
  - infrastructure
aliases:
  - NSP
  - Azure Network Security Perimeter
---

# Network Security Perimeter

> [!IMPORTANT]
> - **One fence around your PaaS services**, such as Storage and Key Vault. Inside they can talk. Everything public is blocked unless you allow it.
> - **Private Link = my network reaches one service privately. Perimeter = controls the public side of many services together.**
> - **Start in transition mode to see what would break. Then switch to enforced.**
> - **Exam trap:** "Give the service a **private IP**" → **Private Link**. The perimeter controls the **public** side.

## Purpose

A logical boundary around PaaS resources that sit outside your virtual networks, to control public access and stop data leaving.

---

## How It Works

| Piece | Plain meaning |
| --- | --- |
| **Perimeter** | The fence |
| **Profile** | A set of rules for a group of resources |
| **Resource association** | Putting a service inside the fence |
| **Inbound rule** | Allow callers by IP range or subscription |
| **Outbound rule** | Allow destinations by domain name (FQDN) |

| Mode | What it does |
| --- | --- |
| **Transition** (was Learning) | Default. Helps you learn the access patterns first. |
| **Enforced** | Denies everything public, except traffic inside the perimeter and what you allowed |

Traffic through **private endpoints** is allowed without extra rules.

**Support:** generally available for Storage, Key Vault, Event Hubs, AI Search and Azure Monitor. Preview for Azure SQL Database and Cosmos DB (checked December 2026).

---

## Why Architects Choose It

- One set of rules instead of a separate firewall on every service.
- **Outbound** control helps stop data being copied to a storage account outside the company.
- Access logs in one format for audit.

## When to Use

- Many PaaS services that work together and need the same limits.
- Preventing data exfiltration between PaaS services.
- Services that can't be fully private yet.

## When NOT to Use

- Private access from a VNet or on-premises → [[Private Link]].
- Traffic from VMs to the internet → [[Azure Firewall]].
- Rules between subnets → [[Network Security Group]].

---

## Exam Tips

- "PaaS-to-PaaS" plus "prevent data exfiltration" → **Network Security Perimeter**.
- "Private IP address for the service" → **Private Link**, not a perimeter.
- "Find out who uses it before blocking" → **transition mode**.
- It doesn't replace authentication. Use [[Managed Identities]] as well.

## AZ-500 Overlap

New since most AZ-500 material. You know service firewalls and private endpoints.

## What's New in SC-100

- Think of PaaS as a group with one boundary, not one firewall at a time.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Network Security Perimeter vs. [[Private Link]]** | Boundary around the **public** side of many PaaS services vs. a **private** address for one service. Use both. |
| **Network Security Perimeter vs. service firewall** | Shared rules, inbound and outbound vs. one service, inbound only. |
| **Network Security Perimeter vs. [[Azure Firewall]]** | PaaS resources outside VNets vs. traffic that passes through your network. |
| **Network Security Perimeter vs. Network Security Group** | PaaS services vs. subnets and NICs. Similar initials, different job. |

---

## Keywords

- PaaS boundary, data exfiltration, public network access
- Transition mode, enforced mode, access rule, profile

---

## Related Services

- [[Service Endpoint vs Private Endpoint vs Private Link]]
- [[Private Link]]
- [[Azure Storage Security]]
- [[Key Vault]]
- [[Securing IaaS and PaaS Services]]
- [[Network Security Architecture]]
- [[Azure SQL Security]]
- [[Azure Cosmos DB Security]]
- [[Managed Identities]]

---

## References

- [What is a network security perimeter?](https://learn.microsoft.com/en-us/azure/private-link/network-security-perimeter-concepts) — Microsoft Learn
- [[Exam Objectives]]
