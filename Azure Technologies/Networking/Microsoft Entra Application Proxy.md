---
tags:
  - sc100
type: service
domain:
  - identity
  - infrastructure
aliases:
  - Azure AD Application Proxy
  - Entra application proxy
  - Application Proxy
  - App Proxy
---

# Microsoft Entra Application Proxy

> [!IMPORTANT]
> - **App Proxy lets people reach an internal web app from the internet without a VPN.** Users sign in with Entra ID first, so MFA and [[Conditional Access]] apply, and only then does the request reach the app.
> - **Nothing opens inbound.** A small connector inside the network dials **out** to Microsoft and fetches the traffic. No DMZ, no firewall hole.
> - **Web only.** HTTP/HTTPS apps and web APIs (plus Remote Desktop through RD Gateway). Anything else (SMB, SSH, custom ports) → **[[Global Secure Access|Entra Private Access]]**.
> - **Old name: Azure AD Application Proxy.** Same product.
> - **Exam trap:** **SSH, SMB or any other port** → **Entra Private Access**. App Proxy is web only.

> [!TIP]
> **Memory hook: "the doorman who works from inside."** He never opens the front door to strangers. Microsoft checks the visitor's ID at the gate (Entra sign-in), then the doorman walks the request in through the back corridor he opened himself (outbound connector).

## Purpose

Publishes on-premises (or private-network) web apps to remote users through Entra ID, adding pre-authentication, Conditional Access and SSO without a VPN or inbound firewall ports.

---

## Cheat Sheet

| Question | Answer |
| --- | --- |
| What is it for? | Opening an **internal web app** from outside, without a VPN |
| What does the user need? | A **browser**. No client |
| What do you install? | A **connector** on Windows Server near the app. At least two per group |
| Which ports? | **Outbound 80 and 443** only. Nothing inbound |
| Who checks the user? | **Entra ID**, before the request reaches your network. So MFA and Conditional Access apply |
| Which setting makes that happen? | Pre-authentication = **Microsoft Entra ID**, not Passthrough |
| SSO for an old Windows app? | **Kerberos constrained delegation (KCD)** |
| Licence? | Entra ID **P1 or P2** |
| What can't it do? | SMB, SSH, databases, custom ports. It also doesn't inspect for attacks |

**App Proxy or something else?**

| The user needs… | Pick |
| --- | --- |
| An internal **web** app, in a browser | **Application Proxy** |
| A file share, SSH, RDP, database or any TCP/UDP app | **[[Global Secure Access\|Private Access]]** (ZTNA, needs a client) |
| RDP or SSH to an **Azure VM** | **[[Azure Bastion]]** |
| A **public** website, no sign-in | **[[Front Door and Application Gateway]]** with **[[Azure Web Application Firewall\|WAF]]** |
| The **whole network** | **[[VPN Gateway]]** |

**One-line split:** App Proxy = one web page through a window. Private Access = any app, with a guide. VPN = the whole building. The full side-by-side is in [[Global Secure Access]].

---

## How It Works

```mermaid
flowchart LR
    User["Remote user<br/>(browser)"] -->|"1. https://app.contoso.com"| Svc["App Proxy service<br/>(in Entra ID, cloud)"]
    Svc -->|"2. Sign in + MFA<br/>+ Conditional Access"| Entra["Entra ID"]
    Conn["Private network connector<br/>(Windows Server, inside network)"] -->|"3. Outbound 443 only<br/>(keeps a connection open)"| Svc
    Conn -->|"4. Request + SSO<br/>(KCD / headers / SAML)"| App["Internal web app<br/>(IIS, SharePoint, intranet)"]
```

1. The user opens the **external URL** (`*.msappproxy.net` or your custom domain).
2. **Pre-authentication**: Entra ID signs the user in. MFA, device compliance, risk policies apply here.
3. The **connector** inside the network already holds an **outbound** connection to the service, so it picks up the request.
4. The connector forwards the request to the internal app and handles **SSO** (for example, Kerberos for Windows-auth apps).

**Pieces you deploy:**

| Piece | Detail |
| --- | --- |
| **Connector** | Lightweight agent on Windows Server near the app. **Outbound 443** (and 80 for certificate revocation checks). Now called the **Microsoft Entra private network connector**, the same one Private Access uses |
| **Connector group** | Several connectors for **high availability** and to place connectors near each app's location |
| **Enterprise app** | Each published app is an enterprise application in Entra ID: assign users, add Conditional Access |
| **External URL** | Microsoft domain or a **custom domain** with your own certificate |

---

## Pre-Authentication and SSO

| Setting | Options | Pick |
| --- | --- | --- |
| **Pre-authentication** | **Microsoft Entra ID** (user signs in first) vs. **Passthrough** (no sign-in at the proxy) | **Entra ID**. Passthrough only when the app or its clients can't do it (for example, NDES for [[SCEP Certificate Infrastructure\|SCEP]] devices) |
| **SSO to the app** | **Kerberos constrained delegation (KCD)** for Windows Integrated Auth apps, **header-based**, **SAML**, **password-based**, linked | Match what the app already speaks. No code change needed |

> [!TIP]
> - **Pre-auth = the point of App Proxy.** Without it, you've just built a reverse proxy, and unauthenticated traffic reaches the app.
> - **KCD = "old Windows app, single sign-on, no code change."**

---

## Why Architects Choose It

- **Zero Trust for legacy web apps**: every request is authenticated and evaluated by Conditional Access before it touches the network ([[Zero Trust]] "verify explicitly").
- **Shrinks the attack surface**: no inbound ports, no DMZ servers, no VPN concentrator. Unauthenticated traffic stops at Microsoft's edge.
- **Modern auth for apps that can't do it**: MFA and SSO for apps that only know Kerberos, headers or forms.
- **Replaces AD FS Web Application Proxy (WAP)** and third-party reverse proxies, which helps retire on-prem AD FS (see [[Identity as the Security Perimeter]]).
- **Session control**: published apps can be routed through [[SaaS Application Discovery and Control|Defender for Cloud Apps Conditional Access App Control]] for real-time controls (block download on unmanaged devices).
- **Cheap to add**: included with **Entra ID P1/P2**.

---

## When to Use

- Remote or partner users need an **internal web app** (intranet, SharePoint Server, IIS apps, Remote Desktop web) from **anywhere**, through a **browser**.
- Requirement says **"without a VPN"**, **"no inbound firewall ports"**, **"MFA for an on-premises web app"**, **"SSO to a Kerberos app"**.
- Retiring a **DMZ reverse proxy** or **AD FS WAP**.
- Users on **unmanaged devices** with no client installed.

---

## When NOT to Use

- **Non-HTTP protocols** (SMB file shares, SSH, RDP directly, databases, custom TCP/UDP) → **[[Global Secure Access|Entra Private Access]]** (needs the Global Secure Access client).
- **Public, anonymous web apps** (a company website or customer portal) → [[Front Door and Application Gateway]] with [[Azure Web Application Firewall|WAF]]. App Proxy is for **authenticated** users.
- You need **WAF / payload inspection**: App Proxy authenticates and forwards, it doesn't inspect for SQLi or XSS.
- **Full network access** for IT admins (many apps, many ports) → Private Access or [[VPN Gateway]].
- The app already lives in Azure and supports modern auth → register it in Entra ID directly; no proxy needed.

---

## Exam Tips

- "Publish an **on-premises web app** to remote users with **MFA**, **no VPN**, **no inbound ports**" → **Application Proxy**.
- "Same, but the app uses **SMB / RDP / SSH**" → **Entra Private Access** (App Proxy is web only).
- "Old app uses **Windows Integrated Authentication**, give users **SSO**" → App Proxy with **Kerberos constrained delegation**.
- "Pre-authentication method that enforces **Conditional Access**" → **Microsoft Entra ID**, not Passthrough.
- "**High availability** for published apps" → **two or more connectors in a connector group**.
- "Block **downloads** from a published on-prem app on **unmanaged devices**" → App Proxy + **Conditional Access App Control** (Defender for Cloud Apps).
- **Licence**: Entra ID **P1** (or P2).

---

## AZ-500 Overlap

AZ-500 covered App Proxy setup: install the connector, publish an app, choose pre-authentication, configure SSO. SC-100 asks the **choice** question: App Proxy vs. Private Access vs. VPN vs. Application Gateway/WAF, and how it fits a VPN-retirement or AD FS-retirement plan.

---

## What's New in SC-100

- App Proxy is now part of Microsoft's **Security Service Edge** story: it shares the **private network connector** with **Entra Private Access** ([[Global Secure Access]]). Microsoft positions Private Access as the broader ZTNA product, built on App Proxy.
- Design pattern: **start VPN retirement with App Proxy for web apps**, then move other protocols to Private Access (see [[Evaluating Network Security and SSE Solutions]]).

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **App Proxy vs. [[Global Secure Access\|Entra Private Access]]** | App Proxy: **web apps**, browser, **no client**. Private Access: **any TCP/UDP** app, needs the **Global Secure Access client**. Same connector |
| **App Proxy vs. [[VPN Gateway]]** | VPN puts the device **on the network** (lateral movement risk). App Proxy gives access to **one app** after Entra sign-in |
| **App Proxy vs. [[Front Door and Application Gateway\|Application Gateway]] + [[Azure Web Application Firewall\|WAF]]** | App Gateway: load balancer + WAF for **public** apps, inbound traffic to Azure. App Proxy: **authenticated** users only, outbound connector, no WAF |
| **App Proxy vs. AD FS Web Application Proxy (WAP)** | WAP is the **on-prem** DMZ reverse proxy for AD FS. App Proxy is the **cloud** replacement with Entra pre-auth and Conditional Access |
| **App Proxy vs. [[Microsoft Entra Domain Services]]** | App Proxy **publishes** an on-prem web app. Domain Services gives an app **in Azure** a managed domain (Kerberos/LDAP) |
| **App Proxy vs. Defender for Cloud Apps** | App Proxy **publishes and authenticates**. [[SaaS Application Discovery and Control\|Defender for Cloud Apps]] adds **session control** on top |

---

## Keywords

- Azure AD Application Proxy, Microsoft Entra application proxy, publish on-premises web apps
- Remote access without VPN, no inbound firewall ports, outbound connector
- Private network connector, connector group, msappproxy.net, custom domain
- Pre-authentication (Microsoft Entra ID / Passthrough)
- Kerberos constrained delegation (KCD), Windows Integrated Authentication, header-based SSO
- Replace DMZ reverse proxy, replace AD FS WAP

---

## Related Services

- [[Global Secure Access]]
- [[Evaluating Network Security and SSE Solutions]]
- [[Conditional Access]]
- [[Entra ID]]
- [[Zero Trust]]
- [[Identity as the Security Perimeter]]
- [[VPN Gateway]]
- [[Front Door and Application Gateway]]
- [[Azure Web Application Firewall]]
- [[SaaS Application Discovery and Control]]
- [[SCEP Certificate Infrastructure]]
- [[Securing Active Directory Domain Services (AD DS)]]
- [[Microsoft Entra Domain Services]]

---

## References

- [What is application proxy?](https://learn.microsoft.com/en-us/entra/identity/app-proxy/overview-what-is-app-proxy) — Microsoft Learn
- [Understand Microsoft Entra private network connectors](https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-conceptual-connectors) — Microsoft Learn
- [Security considerations for accessing apps remotely with application proxy](https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-security) — Microsoft Learn
- [Plan a Microsoft Entra application proxy deployment](https://learn.microsoft.com/en-us/entra/identity/app-proxy/conceptual-deployment-plan) — Microsoft Learn
- [Add an on-premises application for remote access](https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-add-on-premises-application) — Microsoft Learn
- [[Exam Objectives]]
