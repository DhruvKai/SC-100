---
tags:
  - sc100
type: concept
domain:
  - infrastructure
---

# CertCrush Infrastructure 5 - Network Review

> [!IMPORTANT]
> - **You get a finished design and one requirement. Find what's missing.** Don't build a new one.
> - **Four questions:** what did they ask? What crosses the border? What can a hacked machine reach? Is it really about identity?
> - **Subnet to subnet → NSG. Named websites → Azure Firewall. People going out → Internet Access. People coming in → Private Access.**
> - **Look at traffic going out.** It's the forgotten direction.
> - **Exam trap:** a firewall in the hub with **no routes** to it. The rules are right, but the traffic never passes through.

## Purpose

The video's lesson on network review and SSE in full, with a method you can use on any diagram. Every feature and licence is in [[Evaluating Network Security and SSE Solutions]].

---

## The Four Questions

### 1. What did they really ask?

Similar words, different controls:

| They say | They mean | Control |
| --- | --- | --- |
| "Not reachable **from the internet**" | No public address | Private endpoint, public access off |
| "Not reachable **from other departments**" | Separation inside | NSG, firewall |
| "**Inspected**" | Somebody looks into the traffic | Azure Firewall, WAF |
| "**Recorded**" | Logs | Firewall logs, flow logs |
| "**Encrypted**" | Nobody can read it on the way | TLS, VPN. **ExpressRoute alone isn't encrypted** |

### 2. What crosses the border?

Draw the border, then list what crosses it, **in both directions**. Most designs show what comes in and forget what goes out.

### 3. If one machine is hacked, what can it reach?

A strong wall around one big open room still fails. Small rooms with doors between them, like fire doors: nobody notices them until there's a fire.

### 4. Is it about identity?

A stolen password walks through every open route. If two options are both network designs and one also checks the **user and device**, that one usually wins.

**Hook:** *"Ask, border, blast, badge."*

---

## NSG or Azure Firewall?

| | **[[Network Security Group\|NSG]]** | **[[Azure Firewall]]** |
| --- | --- | --- |
| Where | On each subnet or network card | One place, in the hub |
| Understands | Addresses, ports, protocols | Also **names** such as `update.contoso.com` |
| Cost | Free | Paid for each hour and GB |
| Use for | "Finance must not reach Development" | "Servers may **only** reach these update sites" |

→ Full comparison: [[NSG vs Azure Firewall]]

---

## Hub and Spoke

```mermaid
flowchart TD
    OP["Office"] --- HUB["Hub<br/>firewall, VPN, Bastion"]
    HUB --- P["Spoke<br/>Production"]
    HUB --- D["Spoke<br/>Development"]
    HUB --- S["Spoke<br/>Shared services"]
```

- One workload in each spoke. Shared things in the hub.
- **Peering doesn't pass traffic on.** Production and Development can't talk through the hub **by themselves**.
- If they **should** talk, send the traffic through the firewall with **user-defined routes (UDR)**.

---

## Example: Developers and Production Data

**Story:** Production, Development and Shared Services are three VNets. Shared Services has the firewall, and the other two connect to it. Routes send traffic between them through the firewall. **Developers must not reach the production database, and every attempt must be recorded.**

| Option | Verdict | Why |
| --- | --- | --- |
| DDoS Network Protection | ❌ | Against floods from the internet. Nobody asked |
| WAF in front of the public app | ❌ | Against web attacks. Developers don't come that way |
| Private endpoint for the database | ❌ | Removes the **internet** path. Developers are **inside** |
| **Deny rule in the hub firewall, with logging** | ✅ | Blocks the inside path **and** records it |

- **Two parts in the requirement:** *not reach* and *recorded*. Check both.
- **The hidden condition:** it only works because the **routes** go through the firewall. The video doesn't say so. Without them, the rule blocks nothing and logs nothing.

---

## Traffic Going Out

Think of a delivery door with a list of vans that may drive in and out.

**An allow list for outgoing traffic does three jobs:**

1. Stops **data** leaving
2. Stops malware **calling home**
3. **Shows** the attempt. That's often the first sign of an attack

| Who goes out? | Control |
| --- | --- |
| **Servers** in Azure | [[Azure Firewall]] |
| **People** on laptops | [[Global Secure Access\|Entra Internet Access]] |

A design can pass every test for incoming traffic and still fail, because **nobody said what may go out**.

---

## Private Endpoint or Service Endpoint?

| | **Private endpoint** | **Service endpoint** |
| --- | --- | --- |
| The service gets | A **private address** in your network | Keeps its **public** address, and trusts your subnet |
| From the office (VPN, ExpressRoute) | ✅ | ❌ |
| Needs private DNS | ✅ **Yes** | No |
| Cost | Paid | Free |
| Choose when | "No public access", or access from on-premises | "Only this subnet", and **simple and cheap** is stressed |

Microsoft recommends **private endpoints**. Two mistakes that leave the work half done:

- **No private DNS zone** → apps still use the public address
- **Public access still on** → the front door is open

→ [[Service Endpoint vs Private Endpoint vs Private Link]]

---

## DDoS

| | Basic protection | **IP Protection** | **Network Protection** |
| --- | --- | --- | --- |
| Cost | Free, always on | Per public IP | Per plan |
| Tuned to your app, with reports | ❌ | ✅ | ✅ |
| **Rapid response team**, cost protection | ❌ | ❌ | ✅ |

- A public app that **must stay up** → paid protection.
- **Nothing is public** → it's the wrong answer. → [[DDoS Protection]]

---

## Why SSE?

**The old way:** someone at home opens a video call. The traffic travels to the company's datacentre 800 km away, gets checked, and travels back to a server one kilometre from the house. Slow and expensive.

**SSE (security service edge):** the check moves to the cloud, close to the user. Like a club with a branch in every city. Microsoft's version is **[[Global Secure Access]]**.

"Remote work is slow because everything goes through head office" → **SSE**, not a bigger datacentre line.

| | **Internet Access** | **Private Access** |
| --- | --- | --- |
| Direction | **Out** to websites and SaaS | **In** to your own apps |
| Replaces | The web proxy | The VPN |
| Gives | Web filters that know **who** you are | **One app**, not a network |
| How | Client, or a tunnel from a branch | Client, plus a **connector** next to the app that only calls **out** |

**The big advantage:** [[Conditional Access]] now also decides about **network** traffic. One set of rules for identity and network.

---

## Example: The Contractor

**Story:** A contractor needs one old internal app for three months.

| | VPN | Private Access |
| --- | --- | --- |
| Gets | An address **inside** your network | **One app** |
| Can look around? | Yes, unless you block it | No |
| Open port on your side | Yes | **No** |
| Checks device and risk | Mostly at the start | With Conditional Access |

→ **Private Access.** Words that point to it: "replace the VPN", "third party", "stop lateral movement".

---

## Whose Tenant?

**The pair people mix up most:**

| Question | Control |
| --- | --- |
| Which partners may **work with us**? | **Cross-tenant access settings** |
| Can someone on **our laptop** sign in to a **foreign** tenant? | **Tenant restrictions** |
| Sign-in only if you came **through our gate** | **Compliant network check** |

**Story:** An employee opens a private tenant in the browser on a company laptop, and uploads files there. Blocking the website doesn't work, because it's the same Microsoft 365 address you use yourself. → **Universal tenant restrictions**.

> [!TIP]
> You write the tenant restrictions policy **inside** the cross-tenant access settings. Global Secure Access then applies it everywhere. Two purposes, one place to set them up.

These functions for Microsoft 365 traffic come with **Entra ID P1 or P2**. You don't need the full Internet Access licence.

---

## Test Yourself

Find the gap in each design.

1. Hub with firewall, two spokes, all rules written. The firewall logs are empty.
2. SQL has a private endpoint. Apps still connect to a public address.
3. Every incoming path is filtered. A hacked VM sends data to an unknown site.
4. Contractors use the VPN with MFA. The auditor says they can see too much.
5. Branches send web traffic to head office first. Users complain.

<details>
<summary><b>Show answers</b></summary>

1. **No user-defined routes** to the firewall.
2. **No private DNS zone.**
3. **No rule for outgoing traffic** → Azure Firewall with an allow list.
4. **Too much after sign-in** → Private Access, one app each.
5. **SSE** → Entra Internet Access, with a tunnel from each branch.

</details>

---

## Related

- [[CertCrush Domain 3 - Infrastructure]] — the short version
- [[CertCrush Infrastructure 4 - Service Models, Containers and AI]]
- [[Evaluating Network Security and SSE Solutions]]
- [[Network Security Architecture]]
- [[NSG vs Azure Firewall]]
- [[Global Secure Access]]
- [[CertCrush Course]]

## References

- [CertCrush: network review to SSE](https://www.youtube.com/watch?v=QphWoHyxTbU&t=21391s): YouTube
- [Hub-spoke network](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke): Microsoft Learn
- [Service endpoints](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview): Microsoft Learn
- [DDoS Protection tiers](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-sku-comparison): Microsoft Learn
- [Universal tenant restrictions](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-universal-tenant-restrictions): Microsoft Learn
