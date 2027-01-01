---
tags:
  - sc100
type: comparison
domain:
  - infrastructure
aliases:
  - NSG vs Firewall
  - Azure Firewall vs NSG
  - When to use NSG or firewall
---

# NSG vs Azure Firewall

> [!IMPORTANT]
> - **NSG = a lock on each room.** Free. It checks **address and port**, at the subnet or network card.
> - **Azure Firewall = the guard at the main gate.** Paid. It sits in the hub and also checks **website names, known-bad addresses and attack patterns**.
> - **Subnet to subnet in one network → NSG. Website names, one central rule set, or central logs → Azure Firewall.**
> - **Most good designs use both.** The firewall doesn't replace NSGs.
> - **Exam trap:** a deployed firewall inspects **nothing** until a **route table** (`0.0.0.0/0` → firewall's private IP) sends traffic to it. An NSG works as soon as you attach it.

## Purpose

Choose between an [[Network Security Group|NSG]], [[Azure Firewall]], both, or a different network control.

---

## The Three Questions

> [!TIP]
> **Where? What? How many?** Where is the traffic going, what must you check, and how many networks need the same rules?

1. **Where is the traffic going?** Between subnets → NSG. Out to the internet, between networks, or to on-premises → firewall.
2. **What must be checked?** IP address and port → NSG is enough. Website name, threat intelligence, attack signatures, or inside encrypted traffic → firewall.
3. **How many networks need the same rules?** One or two → NSG. Many, run by a central team → firewall with [[Azure Firewall Manager]].

```mermaid
flowchart TD
    A{"Attack hidden in a web request<br/>coming IN? (SQL injection, XSS)"} -->|Yes| W["WAF on Front Door<br/>or Application Gateway"]
    A -->|No| B{"Flood of traffic?"}
    B -->|Yes| D["DDoS Protection"]
    B -->|No| C{"Need website names, threat intelligence,<br/>IDPS or TLS inspection?"}
    C -->|Yes| F["Azure Firewall"]
    C -->|No| E{"One central rule set and log<br/>for many networks?"}
    E -->|Yes| F
    E -->|No| G["NSG"]
    F --> H["Keep NSGs on the subnets too"]
```

---

## Side by Side

| | **NSG** | **Azure Firewall** |
| --- | --- | --- |
| **What it is** | A list of allow and deny rules | A managed firewall service |
| **Where it sits** | On a **subnet** or a **network card** | In its own subnet, `AzureFirewallSubnet` (/26), usually in the **hub** |
| **Layer** | 3 and 4 | 3 to 7 |
| **Checks** | Source, destination, port, protocol, direction | The same, plus **website name (FQDN)** and web category |
| **Names you can use** | Service tags, application security groups | Service tags, IP groups, **FQDN, FQDN tags, web categories** |
| **Threat intelligence** | No | Yes. Basic: alert only. Standard and Premium: alert and deny |
| **Attack signatures (IDPS), TLS inspection, full URL** | No | **Premium only** |
| **Publish a private server (DNAT)** | No | Yes |
| **Hide private addresses going out (SNAT)** | No | Yes |
| **Stateful** | **Yes** | **Yes** |
| **Default** | Allows traffic **inside the virtual network** and **out to the internet**. Blocks internet traffic coming in | **Blocks everything** until you allow it |
| **Who wins** | Lowest priority number. First match stops | Rule **type** first: DNAT → network → application |
| **Needs a route table** | No | **Yes**, in your own hub and spoke |
| **Logs** | [[Azure Security Logging\|Virtual network flow logs]]: addresses and ports | Which rule matched, website name, threats |
| **Many networks** | One by one, or with [[Azure Virtual Network Manager]] | One policy for all, with Firewall Manager |
| **Cost** | **Free** (flow logs are billed) | **Per hour + per GB** |

> [!TIP]
> **Both are stateful.** Replies to allowed traffic come back by themselves. "Stateful" in a question doesn't point to either one.

---

## When to Use Each

**NSG alone is enough when:**

- Only the web subnet may reach the app subnet, and only the app subnet may reach the database subnet.
- One server needs 80/443 open and everything else closed.
- Rules should follow a **role** ("web servers") → NSG rule with an **application security group**.
- The question says **lowest cost**, and IP address and port are enough.

**Add Azure Firewall when:**

- Servers may reach **only named websites**, such as Windows Update.
- All outbound traffic must leave through **one** inspected point.
- Spokes must talk to each other, or to on-premises, and the traffic must be **inspected**.
- Traffic to known-bad addresses must be blocked → **threat intelligence** (Standard).
- Attacks must be found inside the traffic → **IDPS**, **TLS inspection** (Premium).
- A central team needs the same rules in many networks.

**Neither one is the answer when:**

| Need | Right control |
| --- | --- |
| Stop SQL injection or cross-site scripting | [[Azure Web Application Firewall\|WAF]] |
| Absorb a traffic flood | [[DDoS Protection]] |
| Rules that an app team **can't override**, in hundreds of networks | [[Azure Virtual Network Manager]] security admin rules |
| Give a PaaS service a private address | [[Private Link\|Private endpoint]] |
| RDP or SSH to a server without a public IP | [[Azure Bastion]] |
| Open an admin port for a few hours only | Just-in-time access ([[Cloud Workload Protection (CWPP)\|Defender for Servers Plan 2]]) |
| Private servers only need to get **out**, with no filtering | NAT Gateway |
| Pod to pod inside Kubernetes | Network policy ([[Container and Kubernetes Security]]) |
| Filter websites for **people** on laptops | [[Global Secure Access\|Entra Internet Access]] or [[Defender for Endpoint Web Protection]] |
| A named vendor's firewall feature, or a licence the company already owns | Third-party appliance (NVA) |

---

## Using Both: The Usual Design

```mermaid
flowchart LR
    I["Internet"] <--> FW
    OP["On-premises"] <--> FW
    subgraph HUB["Hub network"]
        FW["Azure Firewall<br/>websites, threats, logs"]
    end
    subgraph S1["Spoke 1"]
        W["Web subnet<br/>NSG"] --> DB["Database subnet<br/>NSG"]
    end
    subgraph S2["Spoke 2"]
        X["App subnet<br/>NSG"]
    end
    FW <-->|"route table"| S1
    FW <-->|"route table"| S2
```

- **Inside a spoke → NSG.** Microsoft recommends NSGs for splitting up one network, because they need no route tables.
- **Leaving the spoke → firewall**, because the route table sends it there.
- **If an attacker gets into a subnet**, the NSG still stops them reaching the next one. That's why the firewall alone isn't enough ([[Zero Trust]]: assume breach).
- **Don't put an NSG on `AzureFirewallSubnet`.** Azure protects that subnet itself.

### Who checks the traffic first?

| Order | Control | Note |
| --- | --- | --- |
| 1 | **Security admin rules** (Virtual Network Manager) | **Deny** stops here. **Always allow** skips the NSG. **Allow** goes on to the NSG |
| 2 | **NSG** | In: subnet, then network card. Out: network card, then subnet |
| 3 | **Azure Firewall** | Only if the route table sends the traffic there |

This is the order for traffic **leaving** a server. Every control on the path must allow it.

---

## Order: Send a Spoke's Traffic Through the Firewall

1. Create **`AzureFirewallSubnet`** in the hub (/26).
2. **Deploy the firewall** with a firewall policy. Write down its **private IP**.
3. Create a **route table** with `0.0.0.0/0` → next hop type **Virtual appliance** → the firewall's private IP. Attach it to the **workload subnet**.
4. Add the **rules**: application, network, DNAT.
5. **Test**.

> [!TIP]
> **Hook: "Some Firewalls Route Real Traffic"** = Subnet, Firewall, Route, Rules, Test.

- This is the order in Microsoft's tutorial. On a **live** network, add the rules **before** you attach the route table. The firewall blocks everything by default, so traffic would stop.
- The next hop type is **Virtual appliance**, even though Azure Firewall is a managed service. **Virtual network gateway** and **Internet** are the fakes.
- The route table goes on the **workload** subnet, not on the firewall's subnet.

---

## Scenario → Answer

| The question says | Answer | Why not the other one |
| --- | --- | --- |
| Only the web tier may reach the database tier, same network, lowest cost | **NSG** | A firewall works, but costs money and needs routes |
| Servers may reach only `*.contoso.com` | **Firewall, application rule** | An NSG can't read website names |
| Servers may reach Azure Storage in general, but not the rest of the internet | **NSG with the `Storage` service tag**, plus a deny for `Internet` | The tag covers **everyone's** storage accounts. Only **your** account → private endpoint |
| Windows servers may reach only Windows Update | **Firewall, `WindowsUpdate` FQDN tag** | Update servers change their addresses |
| Find and block attack patterns between spokes | **Firewall Premium, IDPS** | An NSG and Firewall Standard have no IDPS |
| Block known-bad addresses at the lowest firewall cost | **Firewall Standard, alert and deny** | Basic only alerts |
| Every network in 60 subscriptions must block RDP from the internet, and app teams can't undo it | **Virtual Network Manager, security admin rule** | App teams can edit their own NSGs |
| One outbound policy for 12 regional hubs | **Firewall Manager** with a parent policy | NSG rules are local to each network |
| The public web shop is hit by SQL injection | **WAF** | Firewall application rules don't check **inbound** traffic |
| Partner must reach a private server on port 6868 through one public address | **Firewall, DNAT rule**, limited to the partner's addresses | An NSG filters, but can't translate an address |
| The firewall is deployed, but its logs are empty | **Route table is missing** | Nothing sends traffic to it |
| A new subnet can reach the database, and nobody allowed it | **NSG: add a deny for `VirtualNetwork`** | The default rule allows the whole network |

---

## Common Exam Confusion

| Mix-up | The truth |
| --- | --- |
| "The NSG is stateless" | Wrong. Both are stateful |
| "We have a firewall, so remove the NSGs" | Wrong. They work in layers |
| "Use a **service tag** to allow one website" | A tag is a list of **Microsoft's** addresses, not a website name |
| "An **application security group** filters traffic" | It's only a label. The NSG rule does the work |
| "An **application rule** protects my web app" | Application rules are for **outbound** traffic. Inbound web protection is WAF |
| "Allow 443 to any, then list the allowed websites" | The network rule matches first, so the website list is never read |
| "TLS inspection works in Standard" | Premium only |
| **Azure Firewall** or **Windows Firewall** | The network, or one computer |

---

## Self-Test

Answer first, then click.

**1.** A company has one network with three subnets. Only the app subnet may reach the SQL servers on port 1433. Cost must be as low as possible. What do you recommend?

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>An NSG on the SQL subnet.</b> Allow 1433 from the app subnet, then deny <code>VirtualNetwork</code>. Without the deny, the default rule still lets the other subnet in.</p>
<p>Azure Firewall would work, but it costs more and needs route tables between the subnets.</p>
</details>

**2.** The same company now says servers may reach only two partner websites on the internet. The websites change their IP addresses. What do you add?

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Azure Firewall with application rules</b>, plus a route table on the server subnets. The NSG stays.</p>
<p>An NSG can only use addresses, and these change. A service tag doesn't help, because partner websites aren't Microsoft services.</p>
</details>

**3.** Azure Firewall Standard is in the hub, and traffic is routed to it. Security now wants to read encrypted outbound traffic and block known attack patterns. What changes?

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Move to Azure Firewall Premium</b>, and turn on TLS inspection and IDPS.</p>
<p>WAF is wrong here, because it checks web requests coming <b>in</b>. A third-party appliance isn't needed, because Premium already does this.</p>
</details>

**4.** A central team must block SSH from the internet in 200 networks. Each app team owns its NSGs and often changes them. What do you recommend?

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Azure Virtual Network Manager with a security admin rule set to Deny.</b> It's checked before any NSG, so app teams can't open the port again.</p>
<p>Azure Policy can require that an NSG exists, but admin rules are built for this job.</p>
</details>

**5.** Yes or no: adding Azure Firewall to the hub and peering the spokes is enough to inspect spoke-to-spoke traffic.

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>No.</b> You also need route tables in both spokes that point to the firewall's private IP, and a firewall rule that allows the traffic. Peering alone doesn't connect spoke to spoke.</p>
</details>

---

## AZ-500 Overlap

AZ-500 asks how to write the rules. Rule details are in [[Network Security Group]] and [[Azure Firewall]].

## What's New in SC-100

- Choose the **smallest control that meets every requirement**, and say where it goes in the design.
- Know when the answer is **both**, and when it's a third service.

## Keywords

- Segmentation, east-west, micro-segmentation → **NSG**
- Egress filtering, FQDN, central inspection, forced through one point → **Azure Firewall**
- Hub and spoke, route table (UDR), virtual appliance, secured virtual hub

## Related Services

- [[Network Security Architecture]] · [[Azure Networking Crash Course]] · [[Securing IaaS and PaaS Services]]
- [[Evaluating Network Security and SSE Solutions]] · [[Service Endpoint vs Private Endpoint vs Private Link]]
- [[Azure Virtual WAN]] · [[Network Watcher and Lighthouse]] · [[Licenses and Tiers]]
- [[Order Questions Cheat Sheet]] · [[MCQ Practice]] · [[Exam Objectives]]

## References

- [Azure Firewall FAQ](https://learn.microsoft.com/en-us/azure/firewall/firewall-faq): NSG and firewall together, traffic between subnets
- [Azure Firewall features by SKU](https://learn.microsoft.com/en-us/azure/firewall/features-by-sku)
- [Azure Firewall rule processing logic](https://learn.microsoft.com/en-us/azure/firewall/rule-processing)
- [Tutorial: deploy Azure Firewall and policy](https://learn.microsoft.com/en-us/azure/firewall/tutorial-firewall-deploy-portal-policy)
- [How network security groups filter traffic](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works)
- [Security admin rules in Virtual Network Manager](https://learn.microsoft.com/en-us/azure/virtual-network-manager/concept-security-admins)
