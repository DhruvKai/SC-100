---
tags:
  - sc100
type: concept
domain:
  - infrastructure
aliases:
  - Evaluating Network Security and Security Service Edge (SSE) Solutions
  - Network security and SSE
  - SSE evaluation
  - SASE
---

# Evaluating Network Security and Security Service Edge (SSE) Solutions

> [!IMPORTANT]
> - **Always ask first: who is connecting to what?** A **person** going to an app or website → **SSE**. A **resource** talking to a resource → **Azure network controls**.
> - **SSE = the company's security gate, moved from the office to the cloud.** It follows the user home, to the airport and to the branch.
> - **Private Access = in to our apps. Internet Access = out to the web. Microsoft services = Microsoft 365, done safely.**
> - **"Evaluate" = find the gap and name the smallest fix.** You aren't asked how to configure it.
> - **Exam trap:** "Users" with Azure Firewall, or "VMs" with Internet Access, is usually the **wrong pairing**.

## Purpose

Work through the exam objective "Evaluate solutions for network security and Security Service Edge (SSE)" from start to finish: judge a network design, then pick the right SSE piece.

**Short on time?** Start with the one-page SSE cheat sheet in [[Global Secure Access]]: every word (SSE, ZTNA, SWG, CASB), VPN vs. Private Access vs. Application Proxy, and the steps to retire a VPN.

Feature detail lives in [[Global Secure Access]]. Azure perimeter detail lives in [[Network Security Architecture]]. This note joins them.

---

## The Objective in Four Lines

| The outline says | In plain words | Think |
| --- | --- | --- |
| Evaluate **network designs** to align with security requirements and best practices | Is this Azure network safe, and what's missing? | Segment, filter, private, monitor |
| Evaluate **Internet Access as a secure web gateway** | Control which websites people reach | Web filter that knows **who** you are |
| Evaluate **Internet Access for Microsoft services**, including **cross-tenant** configurations | Reach Microsoft 365 only through our gate, and only with allowed tenants | Compliant network, tenant restrictions |
| Evaluate **Private Access** | Reach internal apps without a VPN | Zero Trust Network Access (ZTNA) |

---

## Start Here: Who Is Connecting to What?

> [!TIP]
> Find the **subject** of the sentence. *"Users", "employees", "contractors", "branch staff"* → SSE. *"VMs", "subnets", "workloads", "the web app"* → Azure network controls.

| From | To | Answer |
| --- | --- | --- |
| **Person** | Internal app, any protocol | **[[Global Secure Access\|Private Access]]** |
| **Person** | Internal **web** app, browser only, no client | **[[Microsoft Entra Application Proxy\|Application proxy]]** |
| **Person** | Websites and SaaS | **[[Global Secure Access\|Internet Access]]** |
| **Person** | Microsoft 365, only through our gate | **Internet Access for Microsoft services** |
| **Person** | What they do **inside** a SaaS app | **[[SaaS Application Discovery and Control\|Defender for Cloud Apps]]** |
| **Admin** | RDP/SSH to an Azure VM | **[[Azure Bastion]]**, plus just-in-time access |
| **Internet** | Our web app | **[[Azure Web Application Firewall\|WAF]]** and **[[DDoS Protection]]** |
| **VM** | Internet | **[[Azure Firewall]]** |
| **Subnet** | Subnet | **[[Network Security Group]]** |
| **VNet** | Storage, SQL, Key Vault | **[[Private Link]]** |
| **PaaS** | PaaS | **[[Network Security Perimeter]]** |
| **Office network** | Azure network | **[[VPN Gateway]]**, **[[Azure ExpressRoute]]** |
| **Office network** | Another office | **[[Azure Virtual WAN]]** (Global Secure Access doesn't join sites together) |

---

# Part 1: Evaluate the Network Design

> [!TIP]
> Three verbs from the Well-Architected Framework (SE:06): **Segment** (split it up), **Filter** (check what crosses), **Transform** (change it at the border, such as ending and restarting TLS).

## Words You Must Know

| Word | Plain meaning | Usual control |
| --- | --- | --- |
| **Ingress** | Coming in | WAF, firewall |
| **Egress** | Going out | Azure Firewall |
| **North-south** | Crosses the border of your network | Edge controls |
| **East-west** | Moves around inside | NSGs, firewall between segments |
| **Lateral movement** | An attacker walking from one machine to the next | Segmentation |
| **Blast radius** | How much is lost if one thing is hacked | Smaller segments |
| **Forced tunneling** | All outbound traffic must pass one checkpoint | Route to the firewall |

**Memory hook:** north-south = up and out of the building. East-west = along the corridor.

## The Review Checklist

Based on the network controls (NS-1 to NS-10) of the [[Microsoft Cloud Security Benchmark (MCSB)|MCSB]]. Read a design and ask these ten questions.

| Control | Ask | Warning sign in the question | Fix |
| --- | --- | --- | --- |
| **NS-1** Segment | Are workloads separated by risk? | "All resources in one virtual network" | Separate VNets and subnets, NSGs with deny by default |
| **NS-2** Protect PaaS | Can storage or SQL be reached publicly? | "Public endpoint enabled" | [[Private Link]], public access off |
| **NS-3** Firewall at the edge | Does outbound traffic pass a checkpoint? | "VMs go straight to the internet" | [[Azure Firewall]] and user-defined routes |
| **NS-4** Detect intrusions | Is traffic inspected for attacks? | "Must detect known attack signatures" | **Azure Firewall Premium** (IDPS) |
| **NS-5** DDoS | Can the app survive a flood? | "Business-critical public app" | [[DDoS Protection]] |
| **NS-6** WAF | Is the web app checked for injection? | "SQL injection", "OWASP" | [[Azure Web Application Firewall]] |
| **NS-7** Manage centrally | Are the rules the same everywhere? | "Each team has its own rules" | [[Azure Firewall Manager]], [[Azure Virtual Network Manager]] |
| **NS-8** Remove weak protocols | Are old protocols still on? | "SMBv1", "NTLMv1", "TLS 1.0" | Find them with the Sentinel Insecure Protocols workbook, then switch off |
| **NS-9** Private connections | How does on-premises connect? | "Hybrid traffic over the public internet" | [[VPN Gateway]], [[Azure ExpressRoute]], peering |
| **NS-10** Secure DNS | Who answers name lookups? | "DNS tunneling" | Azure DNS, private DNS zones, DNS alerts from Defender for Servers |

**Memory hook:** split it, hide the PaaS, guard the edge, watch it, manage it in one place.

## Spot the Flaw

| Design in the question | What's wrong | Better |
| --- | --- | --- |
| VMs with public IPs for RDP | Open to password guessing from anywhere | [[Azure Bastion]] and just-in-time access |
| WAF in front, but the app server also has a public IP | Attackers go **around** the WAF | Accept traffic only from the WAF |
| Azure Firewall deployed, no user-defined routes | Traffic never passes **through** it | Route `0.0.0.0/0` to the firewall |
| Hub and spoke, and spokes are expected to talk through peering | Peering isn't transitive: spoke A can't reach spoke B through the hub by itself | Route through the hub firewall, or connect them with Virtual Network Manager |
| Private endpoint added, public access left on | The front door is still open | Turn public network access **off** |
| Private endpoint added, no private DNS zone | Names still point to the public address | Link a private DNS zone |
| NSG used to allow `*.contoso.com` | NSGs don't understand domain names | Azure Firewall application rule |
| ExpressRoute chosen because "traffic must be encrypted" | Private, but **not encrypted by default** | Add IPsec, or MACsec with ExpressRoute Direct |
| New subnet, VMs can't reach the internet | New VNets now use **private subnets** by default (API versions after 31 March 2026) | Give an explicit way out: NAT gateway or firewall |
| A VPN gives every contractor the whole network | Too much trust after one login | **Private Access**, one app at a time |

## Which Topology?

| Situation | Choose |
| --- | --- |
| A few VNets, one or two regions, full control | Hub and spoke with your own hub |
| Many branches or regions, little routing work | [[Azure Virtual WAN]] with secured hubs |
| Hundreds of VNets that need the same rules | Add [[Azure Virtual Network Manager]] |
| Feature that Azure Firewall Premium doesn't have | Partner appliance (NVA). Not the default answer. |

---

# Part 2: SSE in Plain Words

## Old Way vs. New Way

```
OLD   Home user → VPN → office firewall → internet / apps     (slow, and the whole network is open)
NEW   Home user → nearest Microsoft edge → only what policy allows
                        │
                  Conditional Access decides: who? which device? how risky?
```

| Old tool | SSE part | Microsoft product |
| --- | --- | --- |
| Web proxy in the office | **SWG**: secure web gateway | **Entra Internet Access** |
| VPN | **ZTNA**: Zero Trust Network Access | **Entra Private Access** |
| Nothing, or app by app | **CASB**: cloud access security broker | **Defender for Cloud Apps** |

**Memory hooks:**

- **SWG = websites. ZTNA = private apps. CASB = SaaS behaviour.**
- **Global Secure Access** is the name for Internet Access and Private Access together.
- **SASE = SSE + the network itself** (such as SD-WAN). SSE is only the security half.

## How Traffic Gets to the Gate

| Way in | Use when | Limits |
| --- | --- | --- |
| **Global Secure Access client** on the device | Laptops and phones anywhere | Needs installing |
| **Remote network**: IPsec tunnel from the branch router | Branch office, printers, guests, devices that can't have a client | **No Private Access.** Rules linked to a user, and Conditional Access on the traffic itself, need the client. Only the **baseline profile** applies. |

Three traffic profiles are checked in this order: **Microsoft → Private → Internet**. Anything that doesn't match isn't sent to the service.

**Memory hook:** **M**y **P**rivate **I**nternet.

> **Trap:** the Internet Access profile **doesn't include** Microsoft 365 destinations. For full coverage, turn on the Microsoft profile as well.

---

# Part 3: Internet Access as a Secure Web Gateway

> [!TIP]
> **A web filter that knows your name.** Marketing may open social media, finance may not, and the rule follows them home.

## How a Rule Reaches a User

```
Filtering policy        "Block social media"
      ↓ grouped into
Security profile        "Finance profile" (lowest number = highest priority)
      ↓ linked to
Conditional Access      Users: Finance
```

- **Baseline profile** = the safety net. It applies to **all** Internet Access traffic, has the lowest priority and needs no Conditional Access policy.
- Put exceptions **above** blocks: allow `msn.com` at 100, block News at 200.

## Which Control?

| Need | Control | TLS inspection? |
| --- | --- | --- |
| Block a type of site, such as gambling | **Web category filtering** | Optional, more accurate with it |
| Block or allow one site | **FQDN filtering** | No |
| Block one **page** or path on an HTTPS site | **URL filtering** (preview) | **Yes** |
| Block known dangerous sites | **Threat intelligence** | Needed for full-URL matches on HTTPS |
| Stop confidential files being uploaded | **Content policy**, "Scan with Purview" ([[Purview Data Loss Prevention]]) | **Yes** |
| Stop malicious prompts reaching AI apps | **Prompt injection protection** | **Yes** |
| See which AI tools people use | **Shadow AI discovery** | Needed to capture the prompt text |

**Why TLS inspection matters:** without it, the gateway sees only the **name on the envelope** (the site). With it, the gateway can **read the letter** (full address, files, prompts).

**Its price:**

- Devices must **trust your certificate authority**.
- Apps with **pinned certificates** break, so bypass them.
- Plan exceptions for private categories such as health and banking, if policy or law requires it.

## Evaluate It

| Requirement | Good fit? |
| --- | --- |
| Same web rules at home and in the office, per user group | ✅ |
| Block users by risk or unhealthy device | ✅ Conditional Access decides |
| Filter what **VMs** in Azure download | ❌ [[Azure Firewall]] |
| Block downloads **inside** an allowed SaaS app | ❌ [[SaaS Application Discovery and Control\|Defender for Cloud Apps]] session policy |
| Protect our own website from attacks | ❌ [[Azure Web Application Firewall\|WAF]] |
| Only Windows laptops with Defender, simple category blocking | Maybe not needed: [[Defender for Endpoint Web Protection]] can do it |

---

# Part 4: Internet Access for Microsoft Services and Cross-Tenant

> [!TIP]
> **Included with Entra ID P1 and P2.** If the question mentions Microsoft 365 and low cost, look here first.

## The Three Features

| Feature | Plain meaning | Question wording |
| --- | --- | --- |
| **Compliant network check** | "You may sign in only if you came through **our** gate" | "Stolen tokens must not work elsewhere", "no IP lists to maintain" |
| **Universal tenant restrictions** | "On our devices, you can't sign in to **other** companies' tenants" | "Prevent data being copied to a personal or unknown tenant" |
| **Source IP restoration** | "The gate passes on your **real** address" | "Sign-in logs show the wrong location", "location policies stopped working" |

**How the compliant network check stops token theft:** a stolen token is replayed from the attacker's network. It didn't come through your gate, so Entra refuses it.

**Setup trap:** the check and source IP restoration both need **Conditional Access signaling** switched on in Global Secure Access. Delete the policies that depend on it **before** switching it off, or you lock users out.

## Cross-Tenant: Four Controls, Four Directions

This is the part people mix up. Ask: **whose account, and whose resources?**

| Whose account? | Going where? | Control |
| --- | --- | --- |
| **Ours** | **Their** tenant | Cross-tenant access, **outbound** settings |
| **Theirs** | **Our** tenant | Cross-tenant access, **inbound** settings |
| **Theirs**, already passed MFA at home | **Our** tenant | Inbound **trust settings** |
| **Theirs** (foreign or personal account), used on **our device or network** | **Their** tenant | **Tenant restrictions v2** |

**Memory hooks:**

- **Outbound = our people leaving. Inbound = visitors arriving. Tenant restrictions = our laptop, someone else's account.**
- Outbound settings can't see a foreign account, because it isn't yours. That's why tenant restrictions exist.

## Three Ways to Apply Tenant Restrictions v2

| Way | Sign-in protected | Data access protected | Needs |
| --- | --- | --- | --- |
| **Universal** (through Global Secure Access) | ✅ | — | Client or remote network. **No proxy.** |
| **Corporate proxy** adds a header | ✅ | — | Your own proxy |
| **Windows** device policy | ✅ | ✅ (preview) | Managed Windows devices |

- "Data access" covers tricks that skip signing in, such as opening a shared file anonymously or bringing in a copied token.
- **v1** was only an allow list on your proxy. **v2** is a policy in cross-tenant access settings.
- Guests signing in to **your own** tenant aren't affected by your tenant restrictions.

> **Trap:** the compliant network check belongs to **one tenant**. A partner's user can't pass it just by using the partner's own Global Secure Access. Check what it does to guests before applying it to everyone.

More detail: [[External Identities (B2B and B2C)]].

---

# Part 5: Private Access

> [!TIP]
> **VPN = a key to the building. Private Access = a guide who walks you to one room**, and checks your badge again if something changes.

## How It Works

```
User + client → Microsoft edge → Conditional Access → private network connector → the app
                                                       (inside your network, calls OUT only)
```

- **No inbound port** is opened. The connector makes outbound connections.
- Put **at least two connectors** in each connector group, for availability.
- Works with any TCP or UDP app: file shares, RDP, SSH, databases, old web apps.

## Quick Access or Per-App?

| | **Quick Access** | **Per-app access** |
| --- | --- | --- |
| Think | One big bag of addresses | One box per app |
| Policy | One for everything in it | A different one for each app |
| Best for | Leaving the VPN fast | Least privilege, the goal |
| Weakness | Can be as wide as the old VPN | More work to set up |

**Migration path:** Quick Access first → **Application discovery** shows who really uses what → create per-app access → shrink Quick Access.

**Memory hook:** **Quick to start, per-app to finish.**

## Extras That Appear in Scenarios

| Need | Feature |
| --- | --- |
| Use internal names such as `files.contoso.local` from home | **Private DNS** |
| Sign in once to apps that use Kerberos | **Single sign-on** with Kerberos |
| Require MFA for on-premises apps that use Kerberos, even for people **in the office** | **Private Access for domain controllers** (sensor on the DC) |
| Office users shouldn't go out to the cloud and back for a local server | **Intelligent Local Access** |
| Partners reach an internal app with their own device and account | **External user access**. They need a guest or member account in your tenant. Their home tenant needs no license. |
| Cut off a disabled user in the middle of an RDP session | **Universal Continuous Access Evaluation** |

**Universal CAE in one line:** when an account is disabled, its password changes or its risk goes high, the user must sign in again within about **2 minutes** or loses every tunnel. It works for apps that know nothing about it.

> **Trap:** one Conditional Access policy can cover **all Microsoft traffic** or **all internet traffic**. For Private Access, you target the **apps** (Quick Access or each per-app one), not the tunnel.

## Evaluate It

| Requirement | Good fit? |
| --- | --- |
| Replace a VPN for remote staff | ✅ |
| MFA for an old app that only speaks SMB or RDP | ✅ |
| Branch office where no client can be installed | ❌ Remote networks don't support Private Access |
| Connect two datacenters | ❌ VPN Gateway, ExpressRoute or Virtual WAN |
| Server-to-server traffic | ❌ NSG, Azure Firewall |
| Internal web app, browser only, unmanaged devices | Application proxy is simpler |

---

## Licensing in One Table

| Piece | License |
| --- | --- |
| Internet Access for Microsoft services | **Entra ID P1 or P2** |
| Internet Access | P1 or P2, **plus** Entra Internet Access or **Entra Suite** |
| Private Access | P1 or P2, **plus** Entra Private Access or **Entra Suite** |
| Both | **Entra Suite** |

---

## Worked Example

**Scenario:** 4,000 staff use a VPN to reach a file server and an old ERP web app. They browse through a proxy in the main office. Data has left through personal Microsoft 365 accounts. Azure hosts a public web shop, and its SQL database has a public endpoint. Management wants fewer appliances.

| Problem | Who → what | Recommendation |
| --- | --- | --- |
| VPN opens the whole network | Person → private apps | **Private Access**: Quick Access first, then per-app for the ERP |
| Proxy only protects the office | Person → internet | **Internet Access** with security profiles per group |
| Data leaves through personal tenants | Person on our device → other tenant | **Universal tenant restrictions** |
| Stolen Microsoft 365 sessions | Person → Microsoft 365 | **Compliant network check** |
| Public web shop | Internet → web app | **WAF** and **DDoS Protection** |
| Public SQL endpoint | App → PaaS | **Private Link**, public access off |
| Web shop servers call out freely | VM → internet | **Azure Firewall** |

Notice that SSE solves the first four, and Azure network controls the last three. **Neither replaces the other.**

---

## Why Architects Choose It

- Users, apps and data have left the office, so the checkpoint has to leave too.
- One policy engine ([[Conditional Access]]) for sign-in **and** network traffic.
- A hacked laptop reaches one app, not the whole network.
- Fewer appliances to patch at the edge.

## When to Use

- VPN replacement, remote or hybrid work, contractors.
- Web filtering by person instead of by IP address.
- Stopping data leaving through other tenants, or stolen tokens being reused.

## When NOT to Use

- Traffic between Azure resources → [[Azure Firewall]], [[Network Security Group]], [[Private Link]].
- Site-to-site links → [[VPN Gateway]], [[Azure ExpressRoute]], [[Azure Virtual WAN]].
- Protecting a public web app → [[Azure Web Application Firewall]].
- Control inside a SaaS session → [[SaaS Application Discovery and Control]].

---

## Exam Tips

- **"Minimize administrative effort"** → managed service over appliance, compliant network over IP lists, Firewall Manager over separate rules.
- **"Least privilege"** with Private Access → **per-app**. **"As quickly as possible"** → **Quick Access**.
- **"Any port or protocol"** → Private Access. **"Web app, no client"** → application proxy.
- **"Users"** and **Azure Firewall** in the same option is often the trap. So is **"VMs"** with **Internet Access**.
- **Compliant network ≠ compliant device.** Gate vs. laptop health.
- Two answers may both work. Choose the one that meets **all** the requirements with the least access.

## AZ-500 Overlap

You can already configure NSGs, Azure Firewall, WAF, Private Link, VPN Gateway and Conditional Access.

## What's New in SC-100

- Judge a whole design and name the gap, instead of configuring one service.
- SSE: Internet Access, Microsoft services with cross-tenant control, Private Access.
- Use identity as the checkpoint for network traffic ([[Identity as the Security Perimeter]]).

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **SSE vs. SASE** | Security from the cloud edge vs. that security plus the wide area network |
| **SWG vs. CASB** | Which **sites** you may open vs. what you may **do** inside a cloud app |
| **Internet Access vs. Azure Firewall** | People browsing vs. Azure workloads |
| **Private Access vs. Private Link** | **People** to private apps vs. **networks** to PaaS services |
| **Private Access vs. [[Microsoft Entra Application Proxy\|application proxy]]** | Any protocol, with a client vs. web apps, without one |
| **Private Access vs. VPN** | One app, checked by policy vs. a network, open once connected |
| **Compliant network vs. named location** | Came through **your** gate vs. comes from a listed IP address |
| **Tenant restrictions vs. outbound access settings** | **Foreign** accounts on our devices vs. **our** accounts in foreign tenants |
| **Baseline profile vs. security profile** | Everyone, always, last vs. chosen users, through Conditional Access |
| **Remote network vs. client** | Whole branch, no user-based policy, no Private Access vs. each user, everything |

---

## Test Yourself

Cover the right side.

| Question | Answer |
| --- | --- |
| Contractors need SSH to one on-premises Linux server, with MFA. No VPN. | Private Access, per-app |
| The branch router can build IPsec tunnels, and no client can be installed. Web filtering is needed. | Remote network, Internet Access profile, baseline security profile |
| HR may open job sites, everyone else may not. | Web category filtering: allow in HR's security profile, linked to Conditional Access. Block in the baseline. |
| Block one folder of an HTTPS site, but allow the rest. | URL filtering with TLS inspection |
| After the SSE rollout, all sign-ins seem to come from Microsoft addresses. | Source IP restoration |
| An employee uses a friend's tenant account on a company laptop. | Tenant restrictions v2 |
| Our employees shouldn't be guests in a certain competitor's tenant. | Outbound cross-tenant access settings |
| Partner users are asked for MFA twice. | Inbound trust settings: trust MFA from their tenant |
| Azure VMs may download updates only from approved domains. | Azure Firewall |
| Two branches must talk to each other privately. | Azure Virtual WAN |

---

## Keywords

- Security Service Edge, SASE, SWG, ZTNA, CASB, identity-aware edge
- Segment, filter, transform; ingress, egress, north-south, east-west, lateral movement, blast radius
- Web category, FQDN and URL filtering, TLS inspection, security profile, baseline profile
- Compliant network, universal tenant restrictions, source IP restoration, Conditional Access signaling
- Cross-tenant access: inbound, outbound, trust settings, tenant restrictions v2
- Quick Access, per-app access, application discovery, connector group, Private DNS, Intelligent Local Access, Universal CAE
- Remote network, traffic forwarding profile, Entra Suite

---

## Related Services

- [[CertCrush Infrastructure 5 - Network Review]] — a four-question method for any network design
- [[Microsoft Entra Application Proxy]]
- [[Global Secure Access]]
- [[Network Security Architecture]]
- [[Identity as the Security Perimeter]]
- [[Conditional Access]]
- [[External Identities (B2B and B2C)]]
- [[SaaS Application Discovery and Control]]
- [[Azure Firewall]]
- [[Network Security Group]]
- [[Private Link]]
- [[Network Security Perimeter]]
- [[Azure Virtual WAN]]
- [[Azure Virtual Network Manager]]
- [[Azure Firewall Manager]]
- [[Azure ExpressRoute]]
- [[VPN Gateway]]
- [[Azure Bastion]]
- [[Azure Web Application Firewall]]
- [[DDoS Protection]]
- [[Purview Data Loss Prevention]]
- [[Zero Trust]]
- [[Azure Landing Zones]]
- [[Microsoft Cloud Security Benchmark (MCSB)]]

---

## References

- [SC-100 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-100) — Microsoft Learn
- [What is Global Secure Access?](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access) — Microsoft Learn
- [Internet Access concepts](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-internet-access) — Microsoft Learn
- [TLS inspection](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-transport-layer-security) — Microsoft Learn
- [Content policies](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-network-content-filtering) — Microsoft Learn
- [Compliant network check](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-compliant-network) — Microsoft Learn
- [Universal tenant restrictions](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-universal-tenant-restrictions) — Microsoft Learn
- [Tenant restrictions v2](https://learn.microsoft.com/en-us/entra/external-id/tenant-restrictions-v2) — Microsoft Learn
- [Cross-tenant access overview](https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-overview) — Microsoft Learn
- [Private Access concepts](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-private-access) — Microsoft Learn
- [Application discovery](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-application-discovery) — Microsoft Learn
- [Private Access for domain controllers](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-domain-controllers) — Microsoft Learn
- [External user access](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-external-user-access) — Microsoft Learn
- [Universal Continuous Access Evaluation](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-universal-continuous-access-evaluation) — Microsoft Learn
- [Remote network connectivity](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-remote-network-connectivity) — Microsoft Learn
- [Well-Architected Framework: networking and connectivity (SE:06)](https://learn.microsoft.com/en-us/azure/well-architected/security/networking) — Microsoft Learn
- [MCSB v2: Network Security](https://learn.microsoft.com/en-us/security/benchmark/azure/mcsb-v2-network-security) — Microsoft Learn
- [Default outbound access](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access) — Microsoft Learn
- [[Exam Objectives]]
