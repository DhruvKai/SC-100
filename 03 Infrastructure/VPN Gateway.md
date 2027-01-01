---
tags:
  - sc100
type: concept
domain:
  - infrastructure
aliases:
  - VPN
  - VPN Cheat Sheet
  - Azure VPN Gateway
  - OpenVPN
  - SSTP
  - IKEv2
  - Point-to-Site VPN
  - P2S
  - Site-to-Site VPN
  - S2S
---

# VPN Gateway

> [!IMPORTANT]
> - **Site-to-site = a whole office. Point-to-site = one device.**
> - **[[Azure ExpressRoute|ExpressRoute]]** is a private line, not an internet tunnel. It isn't encrypted by default.
> - "Replace the VPN" or "access per app" → **Entra Private Access**, not a new gateway. Side-by-side table in [[Global Secure Access]].
> - Only the **point-to-site** VPN can be replaced that way. **Site-to-site** stays.
> - **Connecting to AWS** is a site-to-site VPN: an Azure VPN Gateway + local network gateway in Azure, and a virtual private gateway + customer gateway in AWS. See [[Azure to AWS Site-to-Site VPN]].
> - **Exam trap:** **Android** clients → **OpenVPN** only. IKEv2 and SSTP don't cover Android.

## Purpose

Azure VPN Gateway's two connectivity models — Site-to-Site (network-to-network) and Point-to-Site (client-to-network) — and which tunneling protocol each P2S client OS can actually use, a frequently tested per-OS matrix.

> **Master VPN page for SC-100.** Simplified section first, details after.

---

## VPN in Plain English

- **VPN Gateway** = Azure's managed box that builds **encrypted tunnels over the internet** into an Azure VNet.
- **Site-to-Site (S2S)** = office network ↔ Azure. One tunnel for everyone at that site. Needs a VPN device on-prem.
- **Point-to-Site (P2S)** = **one laptop/phone** ↔ Azure. The user runs a VPN client.
- **P2S protocol** = the "language" the client speaks: **OpenVPN**, **SSTP** or **IKEv2**. Which one works depends on the **device's OS**.

---

## The Only Table You Need to Memorize (P2S protocol × OS)

> [!TIP]
> - **OpenVPN = everyone. IKEv2 = everyone except Android. SSTP = Windows only.**
> - Entra ID sign-in, MFA or Conditional Access on the VPN → **OpenVPN**.

| Protocol | Windows | macOS | iOS | Linux | Android | Memory hook |
| --- | :-: | :-: | :-: | :-: | :-: | --- |
| **OpenVPN** | ✅ | ✅ | ✅ | ✅ | ✅ | **"Open to everyone"**: all 5, the **only** one with **Android** |
| **IKEv2** | ✅ | ✅ | ✅ | ✅ | ❌ | **Everyone except Android** |
| **SSTP** | ✅ | ❌ | ❌ | ❌ | ❌ | **Microsoft's protocol → Microsoft's OS only** (TLS over 443, firewall-friendly) |

Learn wording: OpenVPN connects from "Android, iOS, Windows, Linux, and Mac". "SSTP is only supported on Windows devices." The native Mac client is used for IKEv2, and Linux uses strongSwan.

### How to answer "Yes / No" statements (the method)

1. Find the protocol's row.
2. Compare the statement's OS list with the **full** row.
3. Watch the word **"only"**. "Only X and Y can use…" is **true only if the row is exactly X and Y**.

| Statement | Row says | Answer |
| --- | --- | --- |
| "Android, Windows and Linux can connect using **OpenVPN**" | All 5 | **Yes** (they're all in the row) |
| "**Only** Windows devices can connect using **SSTP**" | Windows only | **Yes** |
| "**Only** Windows and macOS can connect using **IKEv2**" | Win, macOS, iOS, Linux | **No** (Linux and iOS also can) |
| "Android devices can connect using IKEv2" | No Android | **No** |
| "iOS can connect using SSTP" | Windows only | **No** |
| "macOS can connect using IKEv2" | Includes macOS | **Yes** |
| "Which protocol supports **all** client OSes / **Android**?" | — | **OpenVPN** |

**Traps you hit:**
- "Only Windows for SSTP" sounds too restrictive to be true, but it **is** true.
- "Only Windows and Mac for IKEv2" sounds plausible, but it's **incomplete**: iOS and Linux are missing.

### Authentication × protocol

| Auth method | OpenVPN | IKEv2 | SSTP |
| --- | :-: | :-: | :-: |
| **Azure certificate** | ✅ | ✅ | ✅ |
| **RADIUS** (incl. AD DS via NPS) | ✅ | ✅ | ✅ |
| **Microsoft Entra ID** (MFA / Conditional Access) | ✅ **only** | ❌ | ❌ |

- "Users must sign in to the VPN with **Entra ID / MFA / Conditional Access**" → **OpenVPN** + Azure VPN Client.
- **SSTP** = max **128** concurrent clients, whatever the gateway SKU.
- **Basic SKU**: no RADIUS, no IPv6 (legacy, avoid).

---

## VPN Cheat Sheet: What Should I Pick?

```
Connect a whole OFFICE / datacenter to Azure?
  Over the internet, encrypted, quick to set up → Site-to-Site VPN (VPN Gateway)
  Private circuit, predictable bandwidth/latency → ExpressRoute
  Private circuit AND encryption               → ExpressRoute + S2S VPN over it (or MACsec on ExpressRoute Direct)
  Many branches, hub-and-spoke at scale        → Azure Virtual WAN (S2S/P2S/ExpressRoute in one hub)

Connect ONE user device to Azure?
  Mixed fleet incl. ANDROID                    → P2S with OpenVPN
  Need Entra ID sign-in / MFA / CA             → P2S with OpenVPN (Azure VPN Client)
  Windows only, must pass strict firewalls      → SSTP (TCP 443)
  Windows/macOS/iOS/Linux, no Android           → IKEv2 (or OpenVPN)

Connect Azure VNet ↔ Azure VNet?
  → VNet peering (default) · VNet-to-VNet VPN only if encryption/gateway transit is required

Replace the VPN with ZERO TRUST per-app access?
  → Microsoft Entra Private Access (Global Secure Access) — not a VPN Gateway redesign

Admin RDP/SSH to Azure VMs without public IPs?
  → Azure Bastion — not a VPN
```

### Scenario → answer

| Scenario wording | Answer |
| --- | --- |
| "Branch office to Azure over the internet" | **S2S VPN** |
| "Remote employees' laptops to Azure VNet" | **P2S VPN** |
| "Must not traverse the public internet" | **ExpressRoute** |
| "Mobile workforce on Android, iOS, Windows" | P2S **OpenVPN** |
| "VPN users must be protected by Conditional Access / MFA" | P2S **OpenVPN** + **Entra ID** auth |
| "Corporate firewall only allows outbound 443" | **SSTP** (Windows) or OpenVPN over TCP 443 |
| "Replace VPN, grant per-app access, Zero Trust" | **Entra Private Access** — [[Global Secure Access]] |
| "Force Azure VM internet traffic back through on-prem for inspection" | **Forced tunneling** |

---

## Why Architects Choose It

- A fully-managed VPN gateway (deployed as redundant VMs in a dedicated Gateway subnet) removes the operational burden of running/patching VPN appliances, consistent with the "managed over self-hosted" theme running through [[Securing IaaS and PaaS Services]].
- P2S protocol choice isn't a preference — it's constrained by the client OS. Recommending SSTP for a mixed Android/iOS/Linux fleet simply won't connect those clients; the exam tests whether you know the constraint, not just that VPN Gateway "supports P2S."
- VPN Gateway is the remote-access architecture answer when full Zero Trust per-app access ([[Global Secure Access|Entra Private Access]]) isn't yet the target state — a mobile workforce migrating off branch offices (as in the CompanyA-style scenario) may still need classic network-layer P2S during transition.
- Scales client load without manual resizing — Gateway SKU governs both S2S tunnel count and aggregate P2S throughput, a capacity-planning decision distinct from protocol choice.

---

## When to Use

- Connecting an on-premises network to an Azure VNet over the public internet without a private circuit — **Site-to-Site (S2S)**.
- Connecting individual remote/mobile client devices directly to an Azure VNet — **Point-to-Site (P2S)** — the CompanyA "gradually mobile workforce" pattern.
- A mixed-OS client fleet (Windows, macOS, iOS, Android, Linux) needing the broadest P2S protocol compatibility — **OpenVPN**.
- Legacy Windows-only client fleets where TLS-based firewall traversal matters — **SSTP**.
- Cross-platform clients (Windows, macOS, Linux, iOS; **no Android**, see matrix) needing a fast, resilient, auto-reconnecting tunnel — **IKEv2**.

---

## When NOT to Use

- Recommending SSTP for any non-Windows client — it is Windows-only.
- Assuming IKEv2 covers every OS — Android support is not part of the core IKEv2 P2S set the exam tests (see matrix); don't over-claim its reach the way OpenVPN's is claimed.
- Treating VPN Gateway P2S as the long-term Zero Trust answer for BYOD/mobile-first strategies — it's flat network-layer access once connected; [[Global Secure Access|Entra Private Access]] is the per-app ZTNA replacement architects should be migrating toward.
- Using VPN Gateway for predictable, high-throughput, low-latency connectivity at scale — that's ExpressRoute's use case, not a P2S/S2S internet-tunneled connection.

---

## P2S Protocol Support by OS

| Protocol | Supported client OS |
| --- | --- |
| **OpenVPN** | Android, iOS, Windows, Linux, macOS — the broadest client compatibility of the three. |
| **SSTP (Secure Socket Tunneling Protocol)** | **Windows only.** TLS-based; traverses firewalls well since it looks like ordinary HTTPS traffic. |
| **IKEv2 VPN** | Windows, macOS, Linux, iOS. |

**Exam trap pattern**: statements claiming a protocol is broader or narrower than its actual OS list are the standard "select Yes/No" distractor — verify against this table literally rather than by intuition (e.g., "only Windows and macOS can use IKEv2" is false once Linux/iOS are in scope).

---

## Architecture

```mermaid
flowchart TD
    OnPrem["On-premises network"] -->|S2S tunnel| GW["Azure VPN Gateway<br/>(Gateway subnet, redundant VM instances)"]
    Client["Remote/mobile client device"] -->|P2S tunnel| GW
    GW --> VNet["Azure VNet"]

    subgraph P2SProtocols["P2S protocol choice"]
        OpenVPN["OpenVPN<br/>Android/iOS/Windows/Linux/macOS"]
        SSTP["SSTP<br/>Windows only"]
        IKEv2["IKEv2<br/>Windows/macOS/Linux/iOS"]
    end

    Client -.protocol constrained by client OS.-> P2SProtocols
```

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Connecting a whole on-prem network?"] -->|Yes| S2S["Site-to-Site (S2S)"]
    Q1 -->|No, individual client devices| P2S["Point-to-Site (P2S)"]
    P2S --> Q2["Mixed OS fleet including Android?"]
    Q2 -->|Yes| OpenVPN2["OpenVPN — only protocol covering Android"]
    Q2 -->|No, Windows-only fleet| Q3["Need firewall-friendly TLS tunneling?"]
    Q3 -->|Yes| SSTP2["SSTP"]
    Q3 -->|No| IKEv2b["IKEv2 (also covers macOS/Linux/iOS)"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| **Site-to-Site vs. Point-to-Site** | S2S connects an entire on-prem network (via an on-prem VPN device) to the Azure VNet — many users, one tunnel. P2S connects one client device directly to the VNet — no on-prem VPN device required, used for individual remote/mobile users. |
| **VPN Gateway vs. ExpressRoute** | VPN Gateway tunnels over the public internet (encrypted, variable latency/throughput). ExpressRoute is a private circuit via a connectivity provider (predictable latency/throughput, not internet-routed) — the choice when SLA-grade bandwidth matters more than setup speed. |
| **OpenVPN vs. SSTP vs. IKEv2** | OpenVPN: broadest OS support (includes Android). SSTP: Windows-only, TLS-based, firewall-friendly. IKEv2: strong resume/reconnect behavior, covers Windows/macOS/Linux/iOS but not Android. |
| **Local network gateway vs. AWS customer gateway** | Both are configuration records for the **remote** side. The Azure local network gateway describes AWS. The AWS customer gateway describes Azure. See [[Azure to AWS Site-to-Site VPN]]. |
| **VPN Gateway P2S vs. Entra Private Access** | P2S is flat network-layer access to the VNet once connected — classic VPN trust model. Private Access is per-app, per-protocol, Conditional-Access-evaluated on every request — the Zero Trust replacement (see [[Identity as the Security Perimeter]]). |

---

## AZ-500 Review

AZ-500 covers deploying and configuring VPN Gateway (S2S/P2S setup, gateway SKUs, basic troubleshooting) at the implementation level. It doesn't test the P2S protocol-to-OS compatibility matrix as an architectural decision point, or where VPN Gateway sits relative to the Zero Trust identity-perimeter shift — both are the SC-100 layer added here.

---

## What's New for SC-100

- Treat P2S protocol selection as a client-OS-driven design decision, not a default/preference choice — memorize the matrix rather than reasoning from "OpenVPN sounds modern."
- Position VPN Gateway P2S as a transitional/legacy network-layer control relative to [[Global Secure Access|Entra Private Access]] when a scenario is explicitly migrating toward Zero Trust remote access.
- Recognize the classic "hybrid migration, branch offices going fully mobile" scenario shape as a VPN Gateway P2S protocol-matching question, distinct from a Global Secure Access ZTNA-replacement question — check whether the scenario asks "which protocol" (VPN Gateway) or "how do we replace VPN" (Private Access).

---

## Exam Tips

- Memorize: **OpenVPN = all five** (Android, iOS, Windows, Linux, macOS). **SSTP = Windows only.** **IKEv2 = Windows, macOS, Linux, iOS** (no Android).
- A true/false or Yes/No statement about protocol-OS support should be checked against the table directly — these questions are designed to include one plausible-sounding but wrong claim per statement (e.g., overstating SSTP's reach, or omitting Linux/iOS from IKEv2).
- "Which protocol supports Android P2S clients" always resolves to OpenVPN — it's the only one of the three that does.
- Don't confuse this with Global Secure Access/Entra Private Access questions — if the scenario asks about replacing VPN with Zero Trust access rather than which tunneling protocol to configure, the answer lives in [[Identity as the Security Perimeter]], not here.

---

## Common Exam Confusion

- **Site-to-Site vs. Point-to-Site** — whole network vs. individual client; see Comparison table.
- **OpenVPN vs. IKEv2 OS coverage** — both are cross-platform, but only OpenVPN includes Android; a scenario requiring Android support that picks IKEv2 is a common wrong answer.
- **VPN Gateway vs. ExpressRoute** — internet-tunneled encrypted connectivity vs. private, provider-delivered circuit; see Comparison table.
- **VPN Gateway P2S vs. Entra Private Access (ZTNA)** — legacy flat network access vs. modern per-app Zero Trust access; a scenario explicitly framed around Zero Trust migration wants Private Access, not a VPN Gateway redesign.

---

## Keywords

- Site-to-Site (S2S) VPN, Point-to-Site (P2S) VPN
- OpenVPN, SSTP (Secure Socket Tunneling Protocol), IKEv2
- Gateway subnet, VPN Gateway SKU
- P2S client OS compatibility: Android, iOS, Windows, Linux, macOS
- ExpressRoute vs. VPN Gateway
- Mobile/remote workforce connectivity

---

## Related Services

- [[Azure Networking Crash Course]]
- [[Network Security Architecture]]
- [[Identity as the Security Perimeter]]
- [[Global Secure Access]] — Entra Private Access, the Zero Trust VPN replacement
- [[Conditional Access]] — applies to P2S only with Entra ID auth (OpenVPN)
- [[Azure Firewall]]
- [[Private Link]]
- [[Securing IaaS and PaaS Services]]
- [[Azure Bastion]]
- [[Shared Responsibility Model]]
- [[Evaluating Network Security and SSE Solutions]]
- [[Azure Virtual WAN]]
- [[Azure to AWS Site-to-Site VPN]] — multicloud S2S: component map and build order

---

## References

- [What is OpenVPN?](https://openvpn.net/) — referenced via Microsoft Learn P2S documentation
- [About Point-to-Site VPN](https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-about) — Microsoft Learn
- [What is Azure VPN Gateway?](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways) — Microsoft Learn
