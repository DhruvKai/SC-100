---
tags:
  - sc100
type: comparison
domain:
  - infrastructure
  - data
aliases:
  - Service Endpoint
  - Service Endpoints
  - Virtual network service endpoint
  - Service endpoint policy
  - Private endpoint vs service endpoint
  - Private Link vs Service Endpoint
---

# Service Endpoint vs Private Endpoint vs Private Link

> [!IMPORTANT]
> - **Same question every time:** "How does my VNet (or on-prem) reach a PaaS service (Storage, SQL, Key Vault…) **without the public internet**?"
> - **Service endpoint** = the service **keeps its public IP**. Your **subnet** gets a backbone route to it, and the service's firewall allows **that subnet**. Free, simple, **Azure VNets only**.
> - **Private endpoint** = the service gets a **private IP inside your subnet**. Public access can be **switched off**. Works from **on-prem and peered VNets**. Needs **private DNS**. Costs money.
> - **Private Link** = the **technology** behind private endpoints. Exam options say "Azure Private Link" meaning "use a private endpoint". **Private Link service** is the **provider** side: **your own** app offered privately to other VNets or tenants.
> - **Default exam answer for sensitive data = private endpoint (Private Link).** Service endpoint wins only when the question says **cost/simplicity** and a public endpoint is acceptable, or it's about **Storage exfiltration** with **service endpoint policies**.
> - **Exam trap:** The app still reaches the **public** address after you add a private endpoint → **DNS** is the problem. And a private endpoint **doesn't limit access to one subnet**. That takes an **NSG**.

> [!TIP]
> **Memory hook: the shop analogy.**
> - **Service endpoint** = a **reserved lane** on the public road to the shop. The shop still has its street door. Only cars from your street (subnet) are let in. You can't use the lane from home (on-prem).
> - **Private endpoint** = the shop opens a **counter inside your building**. You can **brick up the street door** (disable public access). Anyone with a pass to your building, including people coming from head office over VPN/ExpressRoute, can use it.
> - **Private Link service** = **you** are the shop, opening counters inside **customers'** buildings.
>
> **One-liner:** "Endpoint = **E**xisting public IP. **P**rivate endpoint = **P**rivate IP."

## Purpose

Pick the right private-access pattern for PaaS from the words in an SC-100 scenario.

---

## 1. What Each One Is

```mermaid
flowchart LR
    subgraph SE_Side["Service endpoint"]
        VM1["VM in subnet A<br/>(service endpoint ON)"] -->|"Azure backbone,<br/>source = VNet/subnet ID"| PUB["Storage account<br/>PUBLIC IP<br/>firewall: allow subnet A"]
        OP1["On-prem"] -.->|"❌ not covered,<br/>must use public IP rules"| PUB
    end
    subgraph PE_Side["Private endpoint"]
        VM2["VM in subnet B"] -->|"10.1.2.5<br/>(stays in VNet)"| PE["Private endpoint NIC<br/>10.1.2.5"]
        OP2["On-prem via VPN/ER"] -->|"✅ routable private IP"| PE
        PE --> SA["Storage account<br/>public access DISABLED"]
    end
```

| | **Service endpoint** | **Private endpoint** | **Private Link service** |
| --- | --- | --- | --- |
| What gets created | A setting on a **subnet** (e.g. `Microsoft.Storage`) | A **NIC with a private IP** in your subnet | A provider object in front of a **Standard Load Balancer** |
| Service's address | **Public IP** (unchanged) | **Private IP** in your VNet | Consumers see a private IP in **their** VNet |
| Scope | **Whole service type** from that subnet (all storage accounts) | **One resource instance** (one storage account, one sub-resource like `blob`) | Your own app/service |
| From on-prem (VPN/ExpressRoute) | **No** | **Yes** | Yes (consumer side) |
| From peered VNets | No (only subnets that enabled it) | **Yes** | Yes |
| Can disable public access | No, it relies on the public endpoint | **Yes** | n/a |
| DNS changes | None | **Private DNS zone** (`privatelink.*`) | Consumer side needs DNS |
| Cost | **Free** | Per hour + per GB | Per hour + per GB |
| Exfiltration control | **Service endpoint policies** (Storage only) | Built-in: mapped to **one instance** | Approval workflow |
| Who uses it | Consumer | Consumer | **Provider** (ISV, platform team, partner) |

---

## 2. Service Endpoints in More Detail

- **Enabled per subnet, per service**: `Microsoft.Storage`, `Microsoft.Sql`, `Microsoft.KeyVault`, `Microsoft.AzureCosmosDB`, `Microsoft.ServiceBus`, `Microsoft.EventHub`, `Microsoft.Web` and others.
- **Two halves, both needed:**
  1. Turn on the service endpoint on the **subnet**.
  2. Add a **virtual network rule** on the **resource's firewall** allowing that subnet.
- Traffic leaves with the **VNet's private source address** instead of a public IP, over the **Azure backbone**.
- **On-prem is not covered.** On-prem clients reach the service through its **public** endpoint, so the resource firewall must allow their **public / NAT IPs** (ExpressRoute Microsoft peering NAT IPs).
- **Region:** same region (and paired region for Storage). **Cross-region** for Storage via `Microsoft.Storage.Global`.
- **Service endpoint policies (Storage only):** restrict the subnet to **specific storage accounts**. This stops a compromised VM copying data to an **attacker's** storage account through the same service endpoint.

> [!WARNING]
> A plain service endpoint lets the subnet reach **every** storage account in Azure over the backbone, **including an attacker's**. That's the data-exfiltration gap. Fixes: **service endpoint policies**, or **private endpoints** + blocked internet egress.

---

## 3. Private Endpoints in More Detail

- One private endpoint = **one resource** and **one sub-resource** (a storage account's `blob` and `file` need **two**).
- After creating it, set the resource's **public network access = Disabled**. Now the **only** way in is the private IP.
- **DNS is the make-or-break part:**
  - A **private DNS zone** (e.g. `privatelink.blob.core.windows.net`) maps `mystorage.blob.core.windows.net` → `10.1.2.5`.
  - The zone must be **linked** to every VNet that resolves the name (usually the hub, centrally, in a landing zone).
  - **On-prem** resolves it through **conditional forwarding** to **Azure DNS Private Resolver** (or a DNS forwarder VM).
  - DNS wrong → the client gets the **public IP** → blocked or goes public. The **#1 troubleshooting answer**.
- **NSGs/UDRs on private endpoints are OFF by default.** Turn on **network policies for private endpoints** on the subnet to apply NSG rules and route PE traffic through a firewall.
- **Approval:** **automatic** if you have rights on the target resource. **Manual** (the owner approves) for other subscriptions or tenants.
- Mechanics, approval flow and Private Link service: [[Private Link]].

---

## 4. Private Link Service (Provider Side)

- **When:** **you** host a service (behind a **Standard Load Balancer**) and **customers, partners or other business units** must reach it **privately**, from **their** VNets, often **another tenant**.
- Consumers create a **private endpoint** pointing at your Private Link service. You **approve** each connection.
- **No VNet peering**, no overlapping-IP problems (traffic is NAT'ed), **no public exposure**, and consumers can't reach the rest of your network.
- Exam words: "**SaaS provider**", "**expose to customers in other tenants**", "**without peering or VPN**", "**overlapping address spaces**", "**approve each connection**".

---

## 5. When Is Each the Answer?

```mermaid
flowchart TD
    Q0{"Are YOU providing the service<br/>to other VNets / tenants?"} -->|Yes| PLS["Private Link service<br/>(behind Standard LB) +<br/>consumers' private endpoints"]
    Q0 -->|"No, consuming PaaS"| Q1{"Access needed from on-prem<br/>or peered / other VNets?"}
    Q1 -->|Yes| PE["Private endpoint<br/>+ private DNS zone"]
    Q1 -->|No| Q2{"Must public access be<br/>DISABLED / no public IP at all?"}
    Q2 -->|Yes| PE
    Q2 -->|No| Q3{"Lowest cost / simplest,<br/>public endpoint acceptable?"}
    Q3 -->|Yes| SE["Service endpoint<br/>(+ VNet rule on the resource)"]
    Q3 -->|No| PE
    SE --> Q4{"Storage + stop copying data<br/>to other accounts?"}
    Q4 -->|Yes| SEP["Add service endpoint policy"]
```

### Scenario → answer

| Scenario wording | Answer |
| --- | --- |
| "Access the storage account **from on-premises over ExpressRoute/VPN**, privately" | **Private endpoint** |
| "**Disable public network access**" / "no public endpoint" / "traffic must never traverse the internet" | **Private endpoint** |
| "**Private IP address** for the SQL database / Key Vault" | **Private endpoint** |
| "Prevent **data exfiltration**" (general, sensitive data) | **Private endpoint** (mapped to one instance) + block egress |
| "Restrict VMs in a subnet to **only approved storage accounts**" | **Service endpoint policy** |
| "Allow only a **specific subnet** to reach the storage account, **minimize cost**, **minimal changes**, no DNS changes" | **Service endpoint** |
| "Workloads in **peered** spoke VNets must reach a shared Key Vault privately" | **Private endpoint** (in hub or spoke) + DNS zone linked to all VNets |
| "Offer **our** service to **customers in other tenants** privately; **overlapping IP** ranges; **approve** each connection" | **Private Link service** |
| "Partner already has a Private Link service; **we** must connect" | **Private endpoint** (manual approval by the partner) |
| "Private endpoint created but app **still resolves the public IP**" | **Private name resolution**: private DNS zone, VNet link, or on-prem forwarding (**DNS Private Resolver**). Walkthrough in [[Private Link#Private Name Resolution (Plain Words)\|Private Link]] |
| "On-prem clients can't resolve `privatelink` names" | **Azure DNS Private Resolver** + conditional forwarders |
| "Inspect/filter traffic to private endpoints with **Azure Firewall** or NSGs" | Enable **network policies for private endpoints** on the subnet (+ UDR) |
| "Front Door must reach an origin **with no public access**" | **Front Door Premium + Private Link origin** |
| "Synapse / Data Factory managed VNet must reach SQL privately" | **Managed private endpoint** |
| "Send Azure Monitor / Log Analytics data **privately**" | **Azure Monitor Private Link Scope (AMPLS)** + private endpoint |
| "Govern **PaaS public access** and PaaS ↔ PaaS traffic as one boundary" | [[Network Security Perimeter]] (not an endpoint) |

---

## 6. App Subnet and Database Subnet

**The need:** two subnets. Only the **app** subnet may reach the **database**.

> [!TIP]
> **First ask: is the database already inside my subnet?** Yes → an **NSG** is enough. No, it's a PaaS service with a public address → bring it in with a **private endpoint**, then add the NSG.

```mermaid
flowchart TD
    A{"What does the<br/>database run on?"}
    A -->|"A virtual machine or<br/>SQL Managed Instance"| B["Already in your subnet<br/>NSG: allow the app subnet,<br/>deny the rest"]
    A -->|"Azure SQL Database"| C{"Private IP needed, or<br/>public access must be off?"}
    C -->|Yes| D["Private endpoint<br/>+ private DNS zone<br/>+ public access disabled<br/>+ NSG for the one-subnet rule"]
    C -->|"No, cheapest and simplest"| E["Service endpoint<br/>+ rule allowing the app subnet"]
```

**The NSG on the database subnet:**

| Priority | Source | Destination | Port | Action |
| --- | --- | --- | --- | --- |
| 100 | App subnet (or its application security group) | Database | 1433 | **Allow** |
| 200 | `VirtualNetwork` | Database | Any | **Deny** |

- **Why the deny rule?** The default rule `AllowVNetInBound` lets **every** subnet in the network in. Without rule 200, the app subnet isn't the *only* one.
- **Managed Instance:** Azure adds its own required rules to this NSG. Keep them.

**With a private endpoint, all four pieces are needed:**

| Piece | Without it |
| --- | --- |
| Private endpoint | No private address |
| Private DNS zone linked to the network | The app still gets the public address |
| Public access **disabled** | The public door stays open. **The private endpoint doesn't close it** |
| NSG **plus network policies enabled** on the endpoint's subnet | Every subnet in the network can reach the database |

**Wrong options you may see:**

| Option | Why it's wrong |
| --- | --- |
| Private endpoint **for a VM** | A VM isn't a PaaS service and already has a private IP |
| **Private Link service** | That's for offering **your own** app to others |
| Network peering | Two subnets in the same network are already connected |
| Private endpoint **alone** | It gives a private path, not a "this subnet only" rule |

---

## 7. Private Endpoint or Private Link When Both Are Listed

They feel the same because **Private Link is the technology, and a private endpoint is the piece you create with it.**

> [!TIP]
> **Using it or offering it?** Using someone's service → **endpoint**. Offering your own → **Link service**.

| The options are… | And you need to reach SQL, Storage or Key Vault | Pick |
| --- | --- | --- |
| "Private endpoint" and "Private Link **service**" | You are the customer | **Private endpoint** |
| Only "Azure Private Link" | Same solution, named by its technology | **Azure Private Link** |
| "Private endpoint" and plain "Private Link" | The endpoint is the thing you put in the subnet | **Private endpoint** |

---

## 8. Traps That Look Similar

| Trap | Truth |
| --- | --- |
| **App Service "VNet integration"** vs. **private endpoint** | VNet integration = the app's **outbound** calls go **into** your VNet. Private endpoint = **inbound**: clients reach the app privately. "Users on-prem must reach the web app privately" → **private endpoint**. "The web app must call a VM / private SQL" → **VNet integration** |
| **"Private Link" vs. "private endpoint" in answer options** | Same family. Consuming Microsoft PaaS = private endpoint, which the exam often calls **Private Link**. Only **providing** your own service is a **Private Link service** |
| **Service endpoint = "private"?** | No. Traffic is on the backbone, but the target is still the **public IP**, and the resource still has a public endpoint |
| **"Allow trusted Microsoft services"** checkbox | Lets specific **Azure services** (e.g. Backup, Event Grid) through the resource firewall. Not a network path for **your** VMs |
| **IP firewall rules** on the resource | For **public** clients (e.g. on-prem public NAT IPs). Weaker than either endpoint type |
| **NSG on the private endpoint subnet** | Ignored for PE traffic unless **network policies** are enabled |
| **0.0.0.0/0 UDR to the firewall** | Does **not** catch private endpoint traffic. PEs publish a more specific `/32` route, so the UDR must cover the VNet range or the PE prefix |
| **Peering = access to a PE?** | Yes for the network, **but DNS** must also be linked to that VNet |

---

## Why Architects Choose It

- **Zero Trust "assume breach":** private endpoints remove the PaaS resource from the internet entirely. Service endpoints only narrow who can use the public door.
- **Hybrid estates** (ExpressRoute/VPN) need a routable private IP, and only private endpoints give one.
- **Data exfiltration** requirements push toward **private endpoints** (instance-mapped) or **service endpoint policies** (Storage).
- **Cost at scale:** thousands of private endpoints cost money and DNS effort. Service endpoints are free, so they fit low-sensitivity, VNet-only workloads.
- **Landing zones** centralize the **private DNS zones** in the connectivity subscription and use **Azure Policy** to auto-create DNS records and deny public access ([[Azure Landing Zones]]).

## When to Use

- **Private endpoint:** sensitive data, on-prem or cross-VNet access, public access must be disabled, compliance says "no public endpoint".
- **Service endpoint:** VNet-only access, cost-sensitive, quick hardening, public endpoint acceptable; plus **service endpoint policies** for Storage exfiltration.
- **Private Link service:** you're the provider offering a service privately to other VNets or tenants.

## When NOT to Use

- **Service endpoint** when on-prem must connect privately, or when public access must be disabled.
- **Private endpoint** when you can't fix DNS (it will silently go public or fail). Fix DNS design first.
- **Private Link service** for consuming Microsoft PaaS (that's just a private endpoint).
- Any of them for **user-to-app** remote access. That's [[Global Secure Access|Entra Private Access]].

---

## Exam Tips

- Read for these trigger words:
  - **on-premises / ExpressRoute / private IP / disable public access** → **private endpoint**
  - **cost / minimal administrative effort / specific subnet** → **service endpoint**
  - **customers / other tenants / our service / overlapping IPs** → **Private Link service**
- "**Still reaches the public endpoint**" → **DNS**.
- "**Only these storage accounts**" → **service endpoint policy**.
- [[Microsoft Defender for Cloud]] and [[Azure Policy]] recommendations ("should use private link", "should disable public network access") are how you **enforce** this at scale. The **Microsoft cloud security benchmark** control **NS-2** ("Secure cloud native services with network controls") prefers Private Link: [[Microsoft Cloud Security Benchmark (MCSB)]].
- Private endpoints don't replace **identity**: still use [[Managed Identities]] and Entra auth on the resource.

---

## AZ-500 Overlap

AZ-500 covered **configuring** both: enabling a service endpoint, adding VNet rules, creating a private endpoint and DNS zone. SC-100 asks **which one meets the stated requirement** (on-prem reach, public exposure, exfiltration, cost) and how to **enforce** it estate-wide with policy and central DNS.

## What's New in SC-100

- Choosing by **requirement wording**, not by configuration steps.
- **Central private DNS** in landing zones, policy-driven.
- **Private Link service** for multi-tenant / partner designs.
- **Network Security Perimeter** as the newer PaaS-boundary control alongside private endpoints.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Service endpoint vs. private endpoint** | Public IP kept, subnet-scoped, free, VNet only vs. private IP in your VNet, instance-scoped, paid, works from on-prem, public access can be off |
| **Private endpoint vs. [[Private Link]] service** | Consumer side (reach someone's service) vs. provider side (offer your service) |
| **Service endpoint vs. service endpoint policy** | Opens the backbone path to a service vs. limits it to **specific** storage accounts |
| **Private endpoint vs. App Service VNet integration** | Inbound to the app vs. outbound from the app |
| **Private endpoint vs. [[Network Security Perimeter]]** | Private network path into one resource vs. a logical boundary governing public and PaaS-to-PaaS access for a group of resources |
| **Private endpoint vs. [[VPN Gateway]] / [[Azure ExpressRoute\|ExpressRoute]]** | Brings a PaaS resource **into** the VNet vs. connects **networks** together (you need both for on-prem → PaaS privately) |
| **Private DNS zone vs. DNS Private Resolver** | Holds the `privatelink` records vs. lets on-prem (and other DNS) query them |

---

## Keywords

- Service endpoint, `Microsoft.Storage`, virtual network rule, Azure backbone, service endpoint policy
- Private endpoint, private IP, disable public network access, sub-resource (blob, file, vault, sqlServer)
- Private Link, Private Link service, Standard Load Balancer, connection approval, cross-tenant
- `privatelink` private DNS zone, conditional forwarding, Azure DNS Private Resolver, private name resolution
- Data exfiltration, on-premises over ExpressRoute, overlapping IP addresses
- Managed private endpoint, AMPLS, Front Door Private Link origin, network policies for private endpoints

---

## Related Services

- [[Private Link]]
- [[Securing IaaS and PaaS Services]]
- [[Azure Networking Crash Course]]
- [[Network Security Perimeter]]
- [[Network Security Group]]
- [[Azure Firewall]]
- [[Azure Storage Security]]
- [[Azure SQL Security]]
- [[Key Vault]]
- [[Azure App Service]]
- [[Front Door and Application Gateway]]
- [[Azure Synapse Analytics]]
- [[VPN Gateway]]
- [[Azure ExpressRoute]]
- [[Azure Landing Zones]]
- [[Azure Policy]]
- [[Microsoft Cloud Security Benchmark (MCSB)]]
- [[Zero Trust]]
- [[Global Secure Access]]

---

## References

- [Virtual network service endpoints](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview) — Microsoft Learn
- [Service endpoint policies for Azure Storage](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoint-policies-overview) — Microsoft Learn
- [What is a private endpoint?](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview) — Microsoft Learn
- [Private endpoint DNS configuration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns) — Microsoft Learn
- [Manage network policies for private endpoints](https://learn.microsoft.com/en-us/azure/private-link/disable-private-endpoint-network-policy) — Microsoft Learn
- [What is Azure Private Link service?](https://learn.microsoft.com/en-us/azure/private-link/private-link-service-overview) — Microsoft Learn
- [Cross-region service endpoints for Azure Storage (GA)](https://mc.merill.net/message/AZ-generally-available-crossregion-service-endpoints-for-azure-storage) — Azure Updates
- [[Exam Objectives]]
