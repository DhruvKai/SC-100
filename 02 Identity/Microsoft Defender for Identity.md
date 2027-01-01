---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
aliases:
  - Defender for Identity
  - MDI
  - Azure ATP
  - Azure Advanced Threat Protection
---

# Microsoft Defender for Identity

> [!IMPORTANT]
> - **A burglar alarm for on-premises Active Directory.** It spots attacks such as pass-the-hash, Kerberoasting, DCSync and golden ticket.
> - **Defender for Identity = on-premises AD attacks. Identity Protection = risky cloud sign-ins.**
> - Sensors go on **domain controllers, AD FS, AD CS and Entra Connect** servers. **Miss one and you have a blind spot.**
> - **Exam trap:** The sensor goes on the **AD FS server**, not the Web Application Proxy, and never on a **RADIUS** server.

## Purpose

Sensor-based detection service that watches on-premises **domain controller, AD FS, AD CS, and Microsoft Entra Connect** traffic and event logs directly on the server, correlating attacker behavior (reconnaissance, credential theft, lateral movement, domain dominance) into the [[Microsoft Defender XDR]] incident queue.

---

## Why Architects Choose It

- Cloud-native tools have a blind spot: [[Identity Protection]] scores risk on **Entra ID sign-ins**, [[Microsoft Sentinel]] correlates whatever logs you forward to it — neither natively understands Kerberos ticket abuse, LDAP reconnaissance, or NTLM relay the way a purpose-built AD sensor does. Defender for Identity closes that specific gap.
- It is the **detection half** of the AD DS hardening story: [[Securing Active Directory Domain Services (AD DS)]] specifies the preventive controls (tiering, PAWs, DC hardening); Defender for Identity is what tells you those controls were bypassed.
- Sensors run **directly on the monitored server** (domain controller, AD FS, AD CS, or Entra Connect) and read local network traffic and Windows Events — no SPAN/port-mirroring infrastructure to stand up, unlike the legacy on-prem SIEM agents architects may still expect.
- Because it plugs into the unified [[Microsoft Defender XDR]] queue, an identity alert automatically correlates with endpoint, email, and cloud-app signals from the same attack chain — architects don't stand up a separate identity SOC console.

---

## Prerequisites and Deployment

| Requirement | Detail |
| --- | --- |
| **Instance** | One Defender for Identity instance per Entra tenant, provisioned from the Defender portal. A single instance can ingest sensors from **multiple AD forests** — it is not limited to one forest. |
| **Sensor placement — the four supported server roles** | The sensor installs **directly on** the monitored server, one of exactly four roles: **domain controllers**, **AD FS** federation servers, **AD CS** servers, and **Microsoft Entra Connect** servers (both active *and* staging). It is **not** installed on a generic member server, and **not** on a RADIUS server — see Common Exam Confusion. |
| — AD FS detail | Supported only on the **federation servers**, not required on Web Application Proxy (WAP) servers. |
| — AD CS detail | Supported only on AD CS servers running the **Certification Authority role service**; not needed on offline AD CS servers. |
| — Entra Connect detail | Install on **both the active and staging** Entra Connect servers, not just the active one. |
| **Coverage** | Every domain controller (and every in-scope AD FS/AD CS/Entra Connect server) needs its own sensor — partial coverage leaves detection gaps for attacker paths through the unmonitored server. |
| **Sensor versions** | Follow the OS. **v3.x**: Windows Server **2019 or later** with the September 2026 cumulative update. Activated from the Defender portal, through [[Microsoft Defender for Endpoint\|Defender for Endpoint]] or a separate onboarding package. **v2.x**: Windows Server **2016 or earlier**. Both can run in one workspace. On AD FS, AD CS and Entra Connect servers, v3.x activation is in **preview** and needs at least one v3.x domain controller in the same domain. |
| **Stay on v2.x if you need** | **VPN integration** (RADIUS accounting) or **syslog notifications**. v3.x supports neither, and has limits with [[Azure ExpressRoute\|ExpressRoute]]. |
| **Sensor host specs (v2.x)** | 2 CPU cores, 6 GB RAM, 6 GB disk minimum (10 GB recommended) beyond what the OS/DC role already uses. Supports RODC. Desktop Experience and Server Core both supported; Nano Server is not. |
| **Software dependency (v2.x)** | **Npcap** (packet-capture driver) is installed by the sensor setup for local traffic capture — check for conflicts if Wireshark/WinPcap is already present. .NET Framework 4.7+ is installed automatically if missing (may require a reboot). |
| **Account used to read AD** | **v2.x**: a **Directory Service Account (DSA)**, preferably a **group Managed Service Account (gMSA)** with read access only, never Domain Admin. **v3.x**: the server's **LocalSystem** identity. It **doesn't use a DSA or gMSA**. With any v3.x sensor, select *Automatically use the sensor's local system account*. |
| **Roles/permissions to set up the instance** | Creating the Defender for Identity workspace needs an Entra tenant and a user with the **Security Administrator** Entra role. |
| **Network/connectivity** | **v3.x** uses the Defender for Endpoint URLs. **v2.x** sensors need **outbound HTTPS (443)** to the workspace's own sensor API URL (`https://<workspace>sensorapi.atp.azure.com`) — via proxy, ExpressRoute, or firewall allow-list. Internally, v2.x sensors use DNS (53) and, to resolve names, NTLM-over-RPC (135), NetBIOS (137) or RDP (3389). One of those three is enough; all are recommended. They also take **inbound UDP 1813 from a RADIUS server** if VPN integration is used — this is *the* mechanic behind the "RADIUS server" exam distractor: RADIUS sends signal *to* a sensor, it never hosts one. |
| **Licensing** | Requires **Microsoft Defender for Identity** — included in **Microsoft 365 E5 / A5 / G5**, **Microsoft 365 E5/A5/G5/F5 Security**, **Enterprise Mobility + Security E5**, or purchasable standalone; not included in E3. Full tier breakdown in [[Microsoft 365 Licensing]]. |
| **Time sync** | Servers and domain controllers running the sensor must have clocks synchronized within **5 minutes** of each other — Kerberos-based detections depend on it. |

---

## Defender for Identity vs. Entra ID Protection

> [!TIP]
> - **Defender for Identity = on-premises Active Directory (AD DS).** It watches domain controllers for attacks.
> - **Entra ID Protection = cloud sign-ins (Entra ID).** It scores how risky a login or account is.
> - **Memory hook:** Defender for Identity guards the **servers in your building**. ID Protection guards the **cloud login page**.

| | **Microsoft Defender for Identity** | **[[Identity Protection\|Microsoft Entra ID Protection]]** |
| --- | --- | --- |
| Protects | **On-premises AD DS**, plus AD FS, AD CS and Entra Connect servers | **Entra ID** users and sign-ins |
| How it sees | **Sensors** installed on those servers | Built into Entra ID, nothing to install |
| Looks for | Pass-the-hash, Kerberoasting, DCSync, golden ticket, lateral movement | Leaked credentials, anonymous IP, atypical travel, password spray |
| Gives you | **Alerts** and attack paths in the Defender portal | **User risk** and **sign-in risk** (low, medium, high) |
| What acts on it | SOC analysts, [[Microsoft Defender XDR]] attack disruption | [[Conditional Access]]: require MFA, change password, block |
| Who uses it | Security operations team | Identity team |
| License | Microsoft 365 E5, Defender Suite (was E5 Security), EMS E5 or standalone | **Entra ID P2** |

| The question says… | Answer |
| --- | --- |
| "Domain controller", "Kerberos", "NTLM", "lateral movement", "on-premises AD" | **Defender for Identity** |
| "Risky sign-in", "leaked credentials", "require MFA when risk is high" | **Entra ID Protection** + Conditional Access |
| "Hybrid identity, detect attacks on both sides" | **Both**, joined in Defender XDR |
| "Block the sign-in automatically" | **Conditional Access** using ID Protection risk, never Defender for Identity alone |

> **Newer detail:** Learn now says Defender for Identity can also take signals from Entra ID and other identity providers such as Okta. For exam questions, on-premises AD is still the deciding clue.

---

## When to Use

- Any environment where on-prem AD DS remains authoritative — hybrid identity is the default assumption for SC-100.
- Detecting Kerberoasting, AS-REP roasting, pass-the-hash/pass-the-ticket, DCSync/DCShadow, golden/silver ticket use, and AD FS/AD CS-specific abuse (e.g., ADCS certificate template exploitation).
- Producing **identity security posture assessments** — prioritized recommendations (unsecure account attributes, legacy protocol usage, dormant privileged accounts, risky delegation, exposed credentials) that feed [[Security Posture Assessments|Secure Score]]-style remediation.
- Planting **honeytoken accounts** — decoy accounts with no legitimate use; any authentication attempt against one is a high-confidence compromise signal.

---

## When NOT to Use

- As a replacement for [[Identity Protection]] — that product scores **cloud sign-in/user risk** for Conditional Access; Defender for Identity doesn't produce the risk score Conditional Access needs.
- As a replacement for [[Microsoft Sentinel]] — Defender for Identity ships prebuilt AD-specific analytics but is not a general-purpose SIEM; long-term retention, custom hunting queries, and correlation with non-identity log sources still belong in Sentinel.
- On **[[Microsoft Entra Domain Services]]** — that's a Microsoft-managed domain; there's no DC to install a sensor on, and no Domain Admin-level attack surface to monitor the same way.
- Deployed on only some DCs as a cost-saving measure — partial sensor coverage materially weakens detection (an attacker simply operates against the unmonitored DC).

---

## Architecture

```mermaid
flowchart TD
    DC["Domain Controllers"] --> Sensor1["Defender for Identity sensor"]
    ADFS["AD FS federation servers"] --> Sensor2["Defender for Identity sensor"]
    ADCS["AD CS servers<br/>(CA role service)"] --> Sensor3["Defender for Identity sensor"]
    EntraConnect["Entra Connect servers<br/>(active + staging)"] --> Sensor4["Defender for Identity sensor"]
    RADIUS["RADIUS server<br/>(NOT a sensor host)"] -.UDP 1813 accounting signal.-> Sensor1

    Sensor1 --> Cloud["Defender for Identity cloud service<br/>(per-tenant instance)"]
    Sensor2 --> Cloud
    Sensor3 --> Cloud
    Sensor4 --> Cloud

    Cloud --> Posture["Identity security posture<br/>assessments"]
    Cloud --> Alerts["Attack alerts:<br/>recon, credential theft,<br/>lateral movement, domain dominance"]

    Alerts --> XDR["Microsoft Defender XDR<br/>unified incident queue"]
    Posture --> XDR
    Alerts --> Sentinel["Microsoft Sentinel<br/>(retention, hunting, correlation)"]
```

### Detection Categories

| Stage | Example detections |
| --- | --- |
| Reconnaissance | Account/SMB session enumeration, DNS reconnaissance, user and group membership enumeration |
| Compromised credential | Brute force, password spray, Kerberoasting, AS-REP roasting |
| Lateral movement | Pass-the-hash, pass-the-ticket, overpass-the-hash, remote code execution attempts |
| Domain dominance | DCSync, DCShadow, golden ticket, skeleton key, malicious replication, AD FS/AD CS abuse, [[AdminSDHolder and SDProp\|AdminSDHolder]] tampering |

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Is on-prem AD DS still authoritative?"] -->|No, cloud-only| A1["Defender for Identity not applicable —<br/>Identity Protection covers cloud sign-in risk"]
    Q1 -->|Yes| Q2["Is every DC (and AD FS/AD CS/Entra Connect<br/>if present) covered by a sensor?"]
    Q2 -->|No| A2["Gap — attacker will operate<br/>against the unmonitored DC"]
    Q2 -->|Yes| Q3["Is the tenant licensed for it<br/>(M365 E5/E5 Security, EMS E5, or standalone)?"]
    Q3 -->|No| A3["Under-licensed — E3 does not include it"]
    Q3 -->|Yes| Q4["Need long-term retention or<br/>correlation with non-identity logs?"]
    Q4 -->|Yes| A4["Forward DC audit logs to Sentinel<br/>in addition to Defender for Identity"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| Defender for Identity vs. [[Identity Protection]] | Defender for Identity detects attacks against **on-prem AD** (DC/AD FS/AD CS/Entra Connect sensors). Identity Protection scores **cloud sign-in and user risk** for Conditional Access. Different directories, complementary signals — both surface in Defender XDR. |
| Defender for Identity vs. [[Microsoft Sentinel]] | Defender for Identity is a purpose-built AD detection product with prebuilt analytics and its own alert logic. Sentinel ingests DC audit logs for long-term retention, custom hunting, and correlation with everything else in the environment. Use both, not one instead of the other. |
| Defender for Identity vs. Defender for Endpoint | Identity-plane attack detection from DC/AD FS/AD CS/Entra Connect sensors vs. endpoint EDR on workstations/servers — both feed the same [[Microsoft Defender XDR]] queue but cover different attack surfaces. |
| Sensor deployment vs. legacy SPAN/port-mirroring agents | The modern sensor installs directly on the monitored server and reads local traffic/events — no network tap or mirrored port required, unlike older on-prem monitoring architectures. |
| Sensor host vs. RADIUS server | The sensor is **installed on** a DC/AD FS/AD CS/Entra Connect server. A RADIUS server is never a sensor host — it's a network access control (NAC) component that, if integrated, *sends* accounting signal (UDP 1813) to a sensor running elsewhere. Confusing "sends data to a sensor" with "is a valid sensor host" is the exact trap in this exam topic. |
| Sensor v2.x vs. v3.x | Server 2016 or earlier vs. 2019 or later. v2.x: installed package, gMSA, supports VPN integration and syslog. v3.x: activated from the portal, LocalSystem, neither of those. |

---

## AZ-500 Review

AZ-500 covers *enabling* Defender for Identity at a configuration level — installing the sensor, basic alert triage. It does not cover sensor architecture (DSA/gMSA sizing, multi-forest instance design), identity security posture assessments as a remediation source, or honeytoken account strategy — all new for SC-100, alongside placing Defender for Identity correctly inside the broader Defender XDR/Sentinel detection architecture.

---

## What's New for SC-100

- Treat Defender for Identity as the **identity-plane sensor** in a layered detection architecture — paired with Identity Protection (cloud sign-in risk) and Sentinel (retention/correlation), not a standalone product decision.
- Match the **AD read account** to the sensor: gMSA with read access for v2.x, LocalSystem (nothing to create) for v3.x. Never a Domain Admin account.
- Use **identity security posture assessments** as an architecture input for prioritizing AD DS remediation work, not only as a passive report.
- Recognize the **licensing gate** (E5/EMS E5/standalone, not E3) as a sizing decision in any hybrid identity design.

---

## Exam Tips

- "Detect Kerberoasting / pass-the-hash / golden ticket / DCSync on-prem" → **Defender for Identity**, not Entra ID Protection and not Defender for Endpoint.
- "Some DCs are covered, some aren't, and lateral movement wasn't detected" → the answer is **incomplete sensor coverage**, not a product failure.
- A static-password service account used by a **v2.x** sensor is under-hardened → **gMSA**. Server 2019+ with v3.x → no account needed.
- "VPN integration" or "syslog" with Defender for Identity → **sensor v2.x**.
- A tenant on **Microsoft 365 E3** asking for Defender for Identity is under-licensed — needs E5/E5 Security, EMS E5, or the standalone SKU.
- Decoy account triggering an alert the moment it's touched → **honeytoken account**, not a real user risk detection.
- "Which servers can the sensor be directly installed on?" → **domain controllers, AD FS (federation servers), AD CS (with CA role service), and Microsoft Entra Connect (active + staging)**. A generic non-DC Windows Server and a RADIUS server are both wrong answers — RADIUS only sends accounting signal *to* a sensor, it never hosts one.
- Don't overthink "AD FS environments" scenarios — sensors go on the **federation servers**, explicitly *not* required on WAP servers.

---

## Common Exam Confusion

- **Defender for Identity vs. Identity Protection** — on-prem AD attack detection vs. cloud sign-in/user risk scoring; see full row above.
- **Defender for Identity vs. Sentinel** — purpose-built AD analytics vs. general SIEM retention/correlation; complementary, not competing.
- **Defender for Identity vs. AD DS hardening itself** — Defender for Identity *detects* attacks; [[Securing Active Directory Domain Services (AD DS)]] *prevents* them by reducing the attack surface in the first place.
- **Sensor on AD DS vs. Microsoft Entra Domain Services** — there is no equivalent sensor deployment on Entra Domain Services; you don't own the DCs.
- **Valid sensor hosts vs. RADIUS server** — DC/AD FS/AD CS/Entra Connect are valid sensor hosts; a RADIUS server is a signal *source* (NAC accounting data over UDP 1813) that a sensor elsewhere consumes, never a host itself.
- **AD FS federation server vs. WAP server** — sensors are required on the federation server, not on the Web Application Proxy in front of it.

---

## Keywords

- Defender for Identity sensor, Directory Service Account (DSA), gMSA
- Npcap, per-tenant instance, multi-forest support
- Identity security posture assessments
- Honeytoken account
- Reconnaissance, compromised credential, lateral movement, domain dominance
- Kerberoasting, AS-REP roasting, pass-the-hash, pass-the-ticket, DCSync, DCShadow, golden ticket, skeleton key
- AD FS (federation servers) / AD CS (CA role service) / Microsoft Entra Connect (active + staging) sensor coverage
- RADIUS server is NOT a sensor host — UDP 1813 accounting signal only
- Sensor v2.x (Server 2016-) vs. v3.x (Server 2019+, current recommendation)
- Security Administrator role (workspace creation)
- Microsoft 365 E5 / E5 Security / EMS E5 licensing gate
- Legacy alias: Azure ATP (Azure Advanced Threat Protection)

---

## Related Services

- [[Securing Active Directory Domain Services (AD DS)]]
- [[Identity Protection]]
- [[Microsoft Sentinel]]
- [[Microsoft Defender XDR]]
- [[Microsoft Defender]]
- [[AdminSDHolder and SDProp]]
- [[Privileged Access Tier Models]]
- [[Securing Privileged Access]]
- [[Entra ID]]
- [[Microsoft 365 Licensing]]
- [[Zero Trust]]
- [[Entra Connect and Cloud Sync]] — sensors go on active and staging Connect servers.

---

## References

- [What is Microsoft Defender for Identity?](https://learn.microsoft.com/en-us/defender-for-identity/what-is) — Microsoft Learn
- [Defender for Identity sensor v2.x prerequisites](https://learn.microsoft.com/en-us/defender-for-identity/deploy/prerequisites-sensor-version-2) — Microsoft Learn
- [Configure the Directory Service account](https://learn.microsoft.com/en-us/defender-for-identity/directory-service-accounts) — Microsoft Learn
- [Microsoft Defender for Identity architecture](https://learn.microsoft.com/en-us/defender-for-identity/deploy/deploy-defender-identity) — Microsoft Learn
- [[Exam Objectives]]
- [Deploy the sensor v3.x](https://learn.microsoft.com/en-us/defender-for-identity/deploy/deploy-sensor-v3) — Microsoft Learn
- [What is Microsoft Entra ID Protection?](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection) — Microsoft Learn
