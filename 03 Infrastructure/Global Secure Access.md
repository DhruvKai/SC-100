---
tags:
  - sc100
type: service
domain:
  - infrastructure
  - identity
aliases:
  - GSA
  - Microsoft Entra Private Access
  - Entra Private Access
  - Private Access
  - Microsoft Entra Internet Access
  - Entra Internet Access
  - Internet Access
  - Internet Access for Microsoft services
  - Security Service Edge
  - SSE
  - ZTNA
  - Zero Trust Network Access
  - SSE Cheat Sheet
  - VPN replacement
  - Secure Web Gateway
  - Universal Tenant Restrictions
  - Compliant Network
---

# Global Secure Access (Entra Internet Access and Private Access)

> [!IMPORTANT]
> - **Private Access = reach inside apps. Internet Access = control outside sites.** Global Secure Access is the name for both.
> - **Private Access** replaces the VPN: users get only the apps they're allowed, checked by Conditional Access.
> - **Internet Access** is a web filter that knows **who** the user is.
> - It's for **people**. Traffic between Azure resources is a job for Azure Firewall, NSGs and Private Link.
> - **Exam trap:** **Remote networks don't support Private Access.** Private apps need the **client** on the device.

## Purpose

Move network access control from "you're on the network, so you're trusted" to "**who you are, what device you're on, and what you're risking**". Use [[Conditional Access]] as the policy engine for network traffic, not just sign-ins.

---

## Cheat Sheet: SSE in One Page

> [!TIP]
> **"SSE replaces the VPN" is only half the story.**
> - **Private Access** replaces the **VPN that people use** to reach internal apps.
> - **Internet Access** replaces the **web proxy**.
> - **Nothing in SSE replaces a site-to-site VPN.** Joining two networks is still [[VPN Gateway]], [[Azure ExpressRoute|ExpressRoute]] or [[Azure Virtual WAN|Virtual WAN]].

### The words

| Word | Stands for | Plain meaning | Microsoft's product |
| --- | --- | --- | --- |
| **SSE** | Security Service Edge | A security gate in the cloud, between people and whatever they open | Global Secure Access + Defender for Cloud Apps |
| **ZTNA** | Zero Trust Network Access | Reach **one private app** after a check, never the whole network | **Entra Private Access** |
| **SWG** | Secure web gateway | A filter for **websites** | **Entra Internet Access** |
| **CASB** | Cloud access security broker | Watches what people do **inside SaaS apps** | [[SaaS Application Discovery and Control\|Defender for Cloud Apps]] |
| **SASE** | Secure Access Service Edge | SSE **plus** the network that joins the sites, such as SD-WAN | SSE plus a network product |
| **App Proxy** | [[Microsoft Entra Application Proxy]] | Publishes an internal **web app** to a browser, with nothing to install | Included in Entra ID P1/P2 |

### The parts

| Part | Plain meaning |
| --- | --- |
| **Global Secure Access client** | App on the laptop or phone that sends traffic to the gate. Private Access always needs it |
| **Private network connector** | Small agent inside your network. It calls **out**, so no inbound port is opened. App Proxy uses the same one |
| **Quick Access** | One big list of addresses. The fast way off the VPN |
| **Per-app access** | One entry per app, each with its own Conditional Access policy. The goal |
| **Traffic forwarding profile** | Chooses which traffic goes through the gate: Microsoft, Private or Internet |
| **Remote network** | IPsec tunnel from a branch office, so its devices need no client. **No Private Access** |
| **Security profile** | Bundle of web filtering rules, linked to a Conditional Access policy |
| **Compliant network** | "You came through **our** gate" |
| **Universal tenant restrictions** | "On our devices, no signing in to **other** companies' tenants" |

### Leaving the VPN: compare the options

| | **P2S VPN** | **Private Access (ZTNA)** | **Application Proxy** | **[[Azure Bastion]]** |
| --- | --- | --- | --- | --- |
| Think | Key to the building | Guide to one room | Service window | Admin entrance |
| User reaches | The network | Chosen apps | One web app | Azure VMs |
| Protocols | Any | Any **TCP or UDP** | **HTTP/HTTPS** (and RD Gateway) | RDP, SSH |
| On the device | VPN client | **Global Secure Access client** | **Browser only** | Browser, or native client on Standard and up |
| Conditional Access | When connecting to the VPN, with Entra ID sign-in | **Per app** | **Per app** | At the Azure sign-in |
| If the laptop is hacked | Attacker can explore the network | Only the allowed apps | Only that web app | Only those VMs |
| Licence | Azure gateway cost | P1 **plus** Private Access or Entra Suite | **P1 or P2** | Azure Bastion cost |

### How to retire a VPN, in order

1. **Web apps first** → Application Proxy, if browser access is enough.
2. **Everything else** → Private Access **Quick Access**, with the same ranges as the VPN.
3. **Application discovery** shows which apps people really use.
4. Create **per-app access** with its own policy, starting with the most sensitive apps.
5. Shrink Quick Access, then **switch off the VPN** for users. Keep site-to-site tunnels.

### Which one do I pick?

```
What's the user trying to reach?
│
├─ INTERNAL / PRIVATE app (on-prem file share, RDP, SSH, legacy web app, app in another cloud)
│     Replace VPN quickly, broad IP/FQDN ranges          → Private Access — Quick Access
│     Least privilege, CA policy per app (target state)  → Private Access — per-app access
│     Only an internal WEB app, browser access, no client → Application Proxy (HTTP/S only)
│     Admin RDP/SSH to AZURE VMs, no public IP           → Azure Bastion
│
├─ PUBLIC INTERNET / SaaS sites
│     Block categories (gambling, social), allow/block FQDNs, per user/group → Internet Access (security profiles + CA)
│     Inspect HTTPS / block malicious sites                                   → Internet Access (TLS inspection, threat intel)
│     Discover / control SaaS apps & sessions after sign-in                   → Defender for Cloud Apps (CASB), not GSA
│
└─ MICROSOFT 365 (Exchange / SharePoint / Teams)
      Only allow M365 access from secured network, no IP lists   → Compliant Network check
      Block personal / other-tenant M365 accounts (exfiltration) → Universal Tenant Restrictions (TRv2)
      Keep Identity Protection IP signals accurate behind SSE    → Source IP restoration
      Only have Entra ID P1/P2, no Suite                         → Microsoft traffic profile (included)
```

### If the question says…

| Scenario wording | Answer |
| --- | --- |
| "Replace VPN with **Zero Trust** access to on-prem apps" | **Private Access** |
| "Quickest way off VPN, keep access to the same IP ranges" | Private Access **Quick Access** |
| "Different CA policy for each internal app" | Private Access **per-app access** |
| "Apply **MFA** to an on-prem app that only speaks **SMB / RDP / non-HTTP**" | **Private Access** (App Proxy is web-only) |
| "Publish an internal **web** app to the internet, browser only" | **Application Proxy** |
| "Block **gambling / social** sites for one department only" | **Internet Access**: web category filtering in a **security profile linked to CA** |
| "Users must access M365 only via the corporate secure network" | **Compliant Network** CA condition |
| "Prevent data exfiltration via **personal or foreign-tenant** M365 accounts" | **Universal Tenant Restrictions** (TRv2) |
| "Need the cheapest option, already licensed for Entra ID P1" | **Internet Access for Microsoft services** |
| "Branch office without installing a client" | **Remote network** (Microsoft/Internet profiles only, **not** Private Access) |
| "Microsoft's SSE solution" | **Global Secure Access** |

### Who needs which licence?

| Piece | Licence |
| --- | --- |
| Application Proxy, Microsoft traffic profile | Entra ID **P1 or P2** |
| Private Access, Internet Access | P1 or P2 **plus** the product or **Entra Suite**. **Not in E5** |
| Defender for Cloud Apps | Microsoft 365 **E5** |

---

## How It Works (one picture)

```
User device
  └─ Global Secure Access CLIENT (Windows / macOS / iOS / Android)
       │  forwards traffic by TRAFFIC FORWARDING PROFILE
       ▼
  Microsoft's SSE cloud edge  ── Conditional Access evaluated here
       │
       ├─ Microsoft traffic profile  → Exchange / SharePoint / Teams   ("Internet Access for Microsoft services")
       ├─ Private Access profile     → Private network CONNECTOR (on-prem / other cloud) → internal app
       └─ Internet Access profile    → Internet / SaaS, filtered (web filtering, TLS inspection, threat intel)
```

- Profiles are evaluated in order: **Microsoft → Private → Internet**.
- **Remote networks** (a branch office connecting without a client) work for **Microsoft traffic** and **Internet Access** profiles, **not** Private Access. Rules linked to a user need the client, so a remote network gets only the **baseline security profile**.
- The client can run **side by side** with non-Microsoft SSE solutions.

---

## The Three Pieces

### 1. Microsoft Entra Private Access (ZTNA)

> [!TIP]
> - **Quick Access** = leave the VPN fast, same ranges as before. **Per-app access** = the real goal, with a separate policy for each app.
> - Web app only, no client wanted → **Application Proxy**. SMB, RDP or anything else → **Private Access**.

**Replaces:** traditional VPN / flat network access.

- Reaches **any private resource, port and protocol**: TCP and UDP apps (SMB 445, RDP 3389, SSH 22, internal web apps), on-prem or in any cloud.
- A **Microsoft Entra private network connector** sits near the apps and **brokers** the connection. It uses **outbound connections only** (443, plus 80 for certificate revocation lists), so no inbound firewall ports are opened. It's the connector family that [[Microsoft Entra Application Proxy|Application Proxy]] uses, and Private Access builds on App Proxy.
- Two granularity levels:

| Mode | What it is | Use |
| --- | --- | --- |
| **Quick Access** | One app holding a group of **FQDNs and IP ranges** | **Fast VPN migration**, "lift and shift" |
| **Per-app access** (Global Secure Access apps) | Each app is an **enterprise app** with **its own Conditional Access** policy | **Target state**: true Zero Trust, least privilege per app |

- Adds **Conditional Access** (MFA, compliant device, risk) and **SSO**, including **Kerberos SSO**, to apps that never supported modern auth.
- License: **Entra ID P1/P2** prerequisite, plus **Entra Private Access** standalone or **Microsoft Entra Suite**.

### 2. Microsoft Entra Internet Access (identity-centric Secure Web Gateway)

**Replaces:** an on-prem web proxy or a third-party cloud SWG for user browsing.

- **Web content filtering**: **web category** filtering and **FQDN** filtering.
- **TLS inspection** (decrypt and inspect HTTPS).
- **Threat intelligence** filtering (block known-malicious destinations).
- **[[Purview Data Loss Prevention|Data loss prevention]]** on web traffic, plus AI-era controls: **prompt injection protection**, **Shadow AI discovery**.
- **Security profiles** bundle the filtering rules. You **link a security profile to a Conditional Access policy**, so different users or groups get different filtering. That's what makes it **identity-aware**, unlike an IP-based proxy.
- The **baseline profile** applies to all Internet Access traffic, at the lowest priority, with no Conditional Access policy needed.
- License: P1/P2 prerequisite, plus **Entra Internet Access** standalone or **Entra Suite**.

### 3. Internet Access for Microsoft services (Microsoft traffic profile)

> [!TIP]
> - **Compliant network** = the traffic came through our secure edge. **Compliant device** = the laptop passed Intune. Different checks.
> - Staff using **other companies' or personal tenants** on our devices → **Universal Tenant Restrictions**.

**Included with Entra ID P1/P2**, so it's the cheapest entry point. Covers **Microsoft 365 traffic** (Exchange, SharePoint, Teams) and adds three exam-relevant features:

| Feature | What it does | Exam phrase |
| --- | --- | --- |
| **Compliant Network check** | A Conditional Access **location** condition ("All Compliant Network locations") requiring traffic to come through **your tenant's** Global Secure Access. No egress-IP lists to maintain. It also reduces **token theft/replay**. | "Allow M365 only from our secured network, without maintaining IP ranges" |
| **Universal Tenant Restrictions** | Enforces **Tenant Restrictions v2** through GSA, with **no on-prem proxy** injecting headers | "Stop users signing in to **other tenants / personal accounts** (data exfiltration)" |
| **Source IP restoration** | Preserves the user's **original public IP** so **Identity Protection** risk detection and **CA location** policies still work behind the SSE | "Keep IP-based risk detections accurate" |

**Universal CAE** (Continuous Access Evaluation) applies across **all three** profiles: access is cut in near-real time when a user is disabled or becomes risky.

---

## Why Architects Choose It

- **VPN = flat trust**: once connected, the network is reachable. **ZTNA** = per-app, per-request, CA-evaluated. This puts [[Zero Trust]] "verify explicitly / least privilege" on the network.
- **One policy engine:** [[Conditional Access]] governs sign-ins **and** network paths, instead of separate VPN, proxy and identity policies.
- **Identity-aware filtering** follows the user anywhere. You don't backhaul traffic to an on-prem proxy.
- **Low-cost entry** through the Microsoft traffic profile (P1/P2) before buying the Suite.

## When to Use

- Retiring a VPN, or securing hybrid/remote access to on-prem or multicloud private apps.
- Identity-based web filtering for a remote workforce.
- Anti-exfiltration for M365 (tenant restrictions) and network-bound CA (Compliant Network).

## When NOT to Use

- **Resource-to-resource (east-west)** traffic inside Azure → [[Azure Firewall]], [[Network Security Group]]. GSA is **user-to-resource**.
- **Workload / server egress** filtering (VMs reaching the internet) → [[Azure Firewall]].
- **PaaS private connectivity** (VNet to storage/SQL) → [[Private Link]].
- **Site-to-site** network links between datacenters and Azure → [[VPN Gateway]] / [[Azure ExpressRoute|ExpressRoute]].
- Admin **RDP/SSH to Azure VMs** with no public IP → [[Azure Bastion]].
- **SaaS session control and shadow-IT discovery** → [[SaaS Application Discovery and Control|Defender for Cloud Apps]] (complements GSA).

---

## Exam Tips

- **Private = inside apps, Internet = outside sites.** Don't swap them.
- "Replace VPN" → Private Access, never "redesign VPN Gateway" (unless the question is about tunnel protocols).
- **Compliant Network ≠ Compliant Device.** Network = traffic came through GSA. Device = [[Intune]] compliance.
- Universal Tenant Restrictions, Compliant Network and source IP restoration are **Microsoft traffic profile** features (P1/P2), not full Internet Access.
- Remote networks don't support **Private Access**.

## AZ-500 Overlap

You know VPN Gateway, Azure Firewall, NSGs, Private Link, Bastion, App Proxy and Conditional Access. New here: the **SSE** model, ZTNA vs. VPN as an **architecture** choice, and network traffic as a **Conditional Access** signal.

## What's New in SC-100

- Network access designed **around identity** ([[Identity as the Security Perimeter]]).
- Choosing Quick Access (migration) vs. per-app (target state).
- Exfiltration control with **Tenant Restrictions v2** without on-prem proxies.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Private Access vs. Internet Access** | **Private** corporate apps (ZTNA, VPN replacement) **vs.** public **internet/SaaS** (SWG, web filtering) |
| **Private Access vs. VPN Gateway (P2S)** | Per-app, CA-evaluated each request **vs.** flat network-layer access once connected — [[VPN Gateway]] |
| **Private Access vs. Application Proxy** | Any **TCP/UDP** app, needs GSA client **vs.** **web apps and web APIs** (plus apps behind Remote Desktop Gateway), no GSA client |
| **Private Access vs. Azure Bastion** | User access to many private apps anywhere **vs.** admin RDP/SSH into **Azure VMs** — [[Azure Bastion]] |
| **Private Access vs. Private Link** | **Users** reaching private apps **vs.** **VNet** reaching PaaS privately — [[Private Link]] |
| **Internet Access vs. Azure Firewall** | **User** browsing, identity-aware **vs.** **workload** traffic in Azure VNets — [[Azure Firewall]] |
| **Internet Access vs. [[Microsoft Defender for Endpoint\|Defender for Endpoint]] web content filtering** | Cloud SWG linked to **CA**/identity, plus TLS inspection **vs.** **device**-based category blocking via MDE — [[Defender for Endpoint Web Protection]] |
| **Global Secure Access vs. Defender for Cloud Apps** | Controls the **network path** **vs.** controls the **SaaS session / app discovery** after sign-in |
| **Compliant Network vs. IP named locations** | Tied to **your tenant's** GSA, no IP maintenance, resists token replay **vs.** static egress IP list |
| **Compliant Network vs. Compliant Device** | Traffic went through GSA **vs.** device passes Intune compliance |
| **Universal Tenant Restrictions vs. Tenant Restrictions v1** | TRv2 via GSA, no proxy **vs.** on-prem proxy injecting headers |
| **Tenant restrictions vs. cross-tenant access settings** | Your users on **your devices/network** using **foreign** accounts **vs.** who can collaborate between tenants — [[External Identities (B2B and B2C)]] |

---

## Keywords

- Security Service Edge (SSE), Global Secure Access, Zero Trust Network Access (ZTNA), Secure Web Gateway (SWG)
- Private Access, Quick Access, per-app access, Global Secure Access app, private network connector, Kerberos SSO
- Internet Access, web category filtering, FQDN filtering, TLS inspection, threat intelligence, security profile, Shadow AI discovery, prompt injection protection
- Microsoft traffic profile, Internet Access for Microsoft services, Compliant Network, Universal Tenant Restrictions, source IP restoration, Universal CAE
- Traffic forwarding profile, Global Secure Access client, remote network
- Microsoft Entra Suite

---

## Related Services

- [[Continuous Access Evaluation]]
- [[Conditional Access Policy Components]]
- [[Microsoft Entra Application Proxy]]
- [[Identity as the Security Perimeter]]
- [[Conditional Access]]
- [[Zero Trust]]
- [[VPN Gateway]]
- [[Azure Bastion]]
- [[Private Link]]
- [[Azure Firewall]]
- [[Network Security Architecture]]
- [[SaaS Application Discovery and Control]]
- [[Defender for Endpoint Web Protection]]
- [[External Identities (B2B and B2C)]]
- [[Identity Protection]]
- [[Intune]]
- [[Entra ID]]
- [[Evaluating Network Security and SSE Solutions]] — the whole exam objective in one note: design checklist, SSE, cross-tenant controls, practice questions.
- [[Azure Virtual WAN]] — connects sites to each other, which remote networks don't
- [[Purview Data Loss Prevention]] — rules behind "Scan with Purview" content policies

---

## References

- [What is Global Secure Access?](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access) — Microsoft Learn (checked 2026-12-28)
- [Private Access concepts](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-private-access) — Microsoft Learn
- [Internet Access concepts](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-internet-access) — Microsoft Learn
- [Traffic forwarding profiles](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-traffic-forwarding) — Microsoft Learn
- [Universal tenant restrictions](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-universal-tenant-restrictions) — Microsoft Learn
- [Compliant network check](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-compliant-network) — Microsoft Learn
- [Private network connectors](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-connectors) — Microsoft Learn
- [Quick Access (common ports)](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-quick-access) — Microsoft Learn
- [Application proxy overview](https://learn.microsoft.com/en-us/entra/identity/app-proxy/overview-what-is-app-proxy) — Microsoft Learn (checked 2026-12-28)
