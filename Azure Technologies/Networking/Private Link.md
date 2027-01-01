---
tags:
  - sc100
type: cheat-sheet
domain:
  - infrastructure
---
# Azure Private Link

> [!IMPORTANT]
> - **Private Link gives a cloud service a private address inside your network**, so traffic never uses the public endpoint.
> - **Private endpoint** = you're the **customer** of a service. **Private Link service** = you're **offering** one.
> - It exists but doesn't work? **Check DNS first**: the name probably still points to the public address. The fix is **private name resolution** (see below).
> - **Exam trap:** The private endpoint exists, but traffic still goes public → **DNS**, not the firewall.
> - Both "private endpoint" and "Private Link" in the options? See [[Service Endpoint vs Private Endpoint vs Private Link#7. Private Endpoint or Private Link When Both Are Listed|how to pick]].

Gives a PaaS resource (or a customer's own service) a private IP inside a consumer's VNet, removing it from the public endpoint path entirely. The *when to use it vs. Service Endpoint* decision already lives in [[Securing IaaS and PaaS Services]] — this page is the mechanism itself.

## Core Capabilities

- **Private Endpoint** — a NIC with a private IP, created in the *consumer's* subnet, mapped to one specific resource instance (a single storage account, SQL server, Key Vault, API Management instance, etc.) — not the whole service, and not the whole subnet the way a Service Endpoint applies. APIM's inbound Private Link use case (Premium tier) is covered in [[API Management and Security]].
- **Private Link Service** — the *provider* side: exposes a Standard Load Balancer-fronted service (the customer's own app/service, not just Microsoft PaaS) to other consumers via Private Link — this is how an organization offers Private Link connectivity to its own multi-tenant service across subscriptions or tenants.
- **Private DNS integration** — resolution of the resource's public FQDN to its new private IP depends on an **Azure Private DNS zone** (`privatelink.<service>.<suffix>`), either auto-registered via the private endpoint's DNS zone group or resolved from on-prem via conditional forwarding.
- **Connection approval workflow** — **Auto-approve** when the consumer has sufficient RBAC on the target resource (same tenant/subscription); **Manual approve** when the provider must explicitly accept each connection request (typical for cross-tenant Private Link Service scenarios) — least-privilege by default for anything outside the provider's own control boundary.
- **Reach** — a private endpoint is reachable from peered VNets, on-prem over [[Azure ExpressRoute|ExpressRoute]]/VPN, and across regions — anywhere the private IP is routable, unlike a Service Endpoint which stops at the Azure backbone.

## Architecture

```mermaid
flowchart LR
    subgraph Consumer["Consumer VNet"]
        PE["Private Endpoint<br/>(private IP, NIC)"]
        DNS["Private DNS zone<br/>privatelink.*.*"]
        PE --- DNS
    end

    subgraph Provider["Provider side"]
        PaaS["PaaS resource<br/>(Storage/SQL/Key Vault)"]
        PLS["Private Link Service<br/>(customer's own app, via Standard LB)"]
    end

    PE -->|connection request| Approval{"Auto-approve<br/>(same tenant, sufficient RBAC)<br/>or Manual approve<br/>(cross-tenant)"}
    Approval --> PaaS
    Approval --> PLS

    OnPrem["On-prem DNS"] -.->|conditional forwarding| DNS
```

## Private Name Resolution (Plain Words)

> [!TIP]
> **Private name resolution** = making the service's **normal name** (`mystorage.blob.core.windows.net`) return the **private endpoint IP** (`10.x`) instead of the public IP.
> **Private endpoint = the private door. Private name resolution = the signpost to that door.** Without the signpost, everyone still walks to the front door (public IP).

**The exam stem:** "A private endpoint was created, but the app still resolves the public IP. What is needed?" → **private name resolution** (private DNS zone, linked to the VNet). Not a new endpoint, not an NSG, not a firewall rule.

**Why the private endpoint alone isn't enough:**

| Step | What happens |
| --- | --- |
| 1. You create the private endpoint | Azure adds an alias: `mystorage.blob.core.windows.net` → `mystorage.privatelink.blob.core.windows.net` |
| 2. A client asks DNS for `mystorage.blob...` | DNS follows the alias to `mystorage.privatelink.blob...` |
| 3a. **No private zone** for `privatelink.blob...` | Public DNS answers → **public IP**. The endpoint exists but nobody uses it |
| 3b. **Private DNS zone** `privatelink.blob.core.windows.net` **linked to the VNet** | It answers with the A record → **10.x private IP**. Traffic uses the endpoint |

The app keeps using the **same name**. No connection string change. Only the DNS answer changes, depending on **where you ask from**.

**What makes it work (check in this order):**

1. **Private DNS zone** with the `privatelink.` name (e.g. `privatelink.blob.core.windows.net`, `privatelink.vaultcore.azure.net`).
2. **A record** for the resource. Easiest: the private endpoint's **DNS zone group** creates it automatically.
3. **Virtual network link** from the zone to **every VNet** that resolves the name (in a hub-spoke: link to the hub or each spoke, as the design needs).
4. **Custom DNS servers** (e.g. domain controllers) must **forward to Azure DNS (168.63.129.16)**, or they never see the private zone.
5. **On-prem clients**: a conditional forwarder for the **public** zone (`blob.core.windows.net`, not `privatelink.blob...`) pointing to the **Azure DNS Private Resolver inbound endpoint**.

**Exam traps:**

| Trap | Why it's wrong |
| --- | --- |
| "Create another private endpoint" | The endpoint works. The name still points to the public IP |
| "Add an NSG / firewall rule" | Network rules don't change which IP the name returns |
| "Change the app to use the private IP" | Breaks TLS (certificate is for the name) and isn't the designed fix |
| "Edit the hosts file" | Works on one machine, not an architecture answer |
| "Create a zone called `blob.core.windows.net`" | Takes over the whole public zone: every other storage account's name breaks. Use the `privatelink.` zone |
| "Public DNS record pointing to 10.x" | Private IPs don't belong in public DNS, and on-prem must use forwarding |
| Peered VNet can't resolve, so "fix peering" | Peering carries traffic, not DNS. **Link the zone** to that VNet |
| On-prem forwarder for `privatelink.blob...` | Forward the **public** zone name. Azure follows the alias itself |

**Who does what:**

| Piece | Job |
| --- | --- |
| Private endpoint | The private IP (the door) |
| Private DNS zone | Holds the name → private IP record (the signpost) |
| Virtual network link | Lets a VNet read the zone |
| Azure DNS (168.63.129.16) | Answers from linked private zones inside Azure |
| Azure DNS Private Resolver | Lets **on-prem** (and other DNS servers) ask Azure DNS, with no DNS VMs |
| Azure Policy (landing zones) | Creates the A records centrally (DeployIfNotExists) so teams can't forget |

## Key Facts

- One private endpoint maps to one resource instance — a fleet of storage accounts needs a private endpoint per account, not one shared across a subnet (that's the Service Endpoint model instead).
- A missing or misconfigured Private DNS zone is the most common reason a private endpoint "doesn't work" — the client still resolves the public FQDN to the public IP unless DNS is wired correctly.
- On-prem clients need either conditional forwarding from their own DNS servers to Azure Private DNS, or **Azure DNS Private Resolver**, to resolve `privatelink.*` names.
- Billed per private endpoint-hour plus data processed — a cost factor at scale (many resources = many endpoints) that a flat, free Service Endpoint doesn't carry.
- NSGs can be applied to a private endpoint's subnet (network policies for private endpoints), but this is an opt-in per-subnet setting, not automatic.

## Exam Notes

- "A partner tenant needs to reach a service we host, without a VPN, and we must approve each connection" → Private Link Service with manual connection approval, not a public endpoint with IP allow-listing.
- "Private endpoint is provisioned but the client still reaches the public endpoint" → check the Private DNS zone/registration first — the classic exam trap.
- "Resolve a private-linked resource's name from an on-prem network" → conditional forwarding to Azure Private DNS (or Azure DNS Private Resolver), not a public DNS record edit.
- Decision-level "Private Link vs. Service Endpoint" (when to recommend each, scenario → answer table, traps) is in [[Service Endpoint vs Private Endpoint vs Private Link]]. This page is the underlying mechanism.

## Comparison

| Compare | Difference |
| --- | --- |
| Private Endpoint vs. Private Link Service | Private Endpoint is the *consumer*-side object — a private IP a VNet uses to reach someone else's service. Private Link Service is the *provider*-side object — what a customer stands up (behind a Standard Load Balancer) to expose their own service to other consumers over Private Link. Consuming Microsoft PaaS only needs a Private Endpoint; offering a private-linked service of your own needs a Private Link Service. |

## Related

- [[Service Endpoint vs Private Endpoint vs Private Link]]
- [[Azure Networking Crash Course]]
- [[Securing IaaS and PaaS Services]]
- [[Network Security Architecture]]
- [[Azure Arc]]
- [[Identity as the Security Perimeter]]
- [[Azure Landing Zones]]
- [[Zero Trust]]
- [[API Management and Security]]
- [[Exam Objectives]]
- [[Network Security Perimeter]] — controls the public side of PaaS services
- [[Azure Storage Security]]
- [[Azure SQL Security]]
- [[Azure Policy]] — DeployIfNotExists creates private endpoint DNS records centrally
- [[Azure Firewall]] — DNS proxy option when the firewall is the VNet's DNS server

## References

- [What is Azure Private Link?](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview) — Microsoft Learn
- [Azure Private Endpoint DNS configuration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns) — Microsoft Learn
- [Azure Private Endpoint DNS integration scenarios](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns-integration) — Microsoft Learn
- [DNS security and private name resolution](https://learn.microsoft.com/en-us/azure/networking/design-guide/dns-security) — Microsoft Learn
- [Azure DNS Private Resolver overview](https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview) — Microsoft Learn
- [Create a Private Link service](https://learn.microsoft.com/en-us/azure/private-link/create-private-link-service-portal) — Microsoft Learn
