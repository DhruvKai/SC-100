---
tags:
  - sc100
  - case-study
type: answer-key
domain:
  - best-practices
  - ops-identity-compliance
  - infrastructure
aliases:
  - CS1 Answers
---

# Case Study 1: Answer Key (Halcyon Freight)

Back to the case: [[Case Study 1 - Halcyon Freight]] · Method and score log: [[Case Studies]]

---

## Quick Answers

| Q | Answer | Points | Topic |
| --- | --- | --- | --- |
| 1 | Immutable vault (locked) · MUA with a Resource Guard | 2 | Ransomware-proof backup |
| 2 | **B** | 1 | Resource Guard placement and role |
| 3 | **B** | 1 | Cross Region Restore |
| 4 | **C** | 1 | Tier 0 credential protection |
| 5 | Defender for Identity · All 14 DCs + AD FS + Entra Connect | 2 | Identity threat detection |
| 6 | **A** | 1 | PIM licensing |
| 7 | **A, C** | 2 | Emergency access accounts |
| 8 | CEF via AMA (Linux forwarder) · Windows Security Events via AMA + Azure Arc | 2 | Sentinel data collection |
| 9 | **B** | 1 | Incident correlation |
| 10 | **B** | 1 | B2B and cross-tenant trust |
| 11 | Yes · No · No | 3 | Licensing |
| | **Total** | **17** | Pass mark for practice: **12/17 (70%)** |

---

## Question 1: Ransomware-proof backup settings

**Answer:** Box 1 **An immutable vault in the locked state**. Box 2 **Multi-user authorization (MUA) by using a Resource Guard**.

**Decided by:** *"Recovery points for TMS must not be deletable by any user, including Owners, for 30 days"* and *"must require approval from the security team"*.

- **Box 1.** Only a **locked** immutable vault blocks deletion of recovery points before they expire, whoever asks. Locking can't be undone, so an Owner can't switch it off.
- **Box 2.** MUA makes critical operations (reduce retention, stop protection with delete, disable immutability) also need permission on a **Resource Guard** that someone else owns. That is the "approval" in the requirement.

| Distractor | Why it's wrong |
| --- | --- |
| CanNotDelete resource lock | The requirement says *including Owners*, and an **Owner can remove the lock**. It also allows changes, such as a shorter retention. See [[Immutable Vault vs Resource Lock]]. |
| Azure Policy deny | Policy governs how resources are configured. An **Owner can change or exempt the assignment**, so it doesn't bind every user. |
| Enhanced soft delete (30 days) | Deleted data **can be recovered**, but it can still be deleted. The requirement says *must not be deletable*. |
| PIM for the Owner role | Makes Owner time-limited, but an activated Owner can still weaken the backup settings. No second party is involved. |
| Azure Policy audit / Sentinel rule | They detect after the fact. They don't require approval. |

**Reading lesson:** "*including Owners*" rules out every RBAC-based answer. When the requirement names the most powerful role, the answer is a control that sits outside RBAC.

**Revise:** [[Recovery Services Vault]] · [[Resource Guard]] · [[Ransomware Resiliency and BCDR]] · [[Azure Backup]]

---

## Question 2: Resource Guard placement and permissions

**Answer: B.** Deploy the Resource Guard to a subscription the security team owns. Make Backup-Admins **eligible** for **Backup MUA Operator** through [[PIM]].

**Decided by:** *"No single compromised account in Sub-Prod must be able to bypass the security team approval"* and *"principle of least privilege"*.

| Option | Why |
| --- | --- |
| A | Sub-Prod is where the compromised account sits, so the guard must not live there. **Contributor can delete the Resource Guard**, which defeats MUA. |
| **B ✅** | Separate owner, separate subscription (a separate tenant is even stronger). Just-in-time, least-privilege role, so approval runs through PIM. |
| C | Right place, wrong role. **Backup Operator** is a vault role, not the role MUA checks on the guard. It's also permanent, not just-in-time. |
| D | Owner on the guard lets the backup admin remove the protection. Sub-Shared is still owned by IT, not the security team. |

**Reading lesson:** "Separate subscription" is half the answer. The role is the other half. Learn the pair: **Backup MUA Operator + PIM**. See item 9 in [[Corrected Facts]].

**Revise:** [[Resource Guard]] · [[PIM]] · [[Securing Privileged Access]]

---

## Question 3: Recover TMS if West Europe is lost

**Answer: B.** Create a new GRS vault with Cross Region Restore, then move TMS backups to it.

**Decided by:** *"RSV-Prod1 is configured to use locally redundant storage (LRS)"* in Existing Environment, plus *"All the Azure virtual machines in Sub-Prod are backed up to … RSV-Prod1"*.

| Option | Why |
| --- | --- |
| A | ZRS spreads data across zones **in the same region**. It doesn't survive losing West Europe. |
| **B ✅** | GRS copies backup data to the paired region. Cross Region Restore lets you restore there at any time. |
| C | **You can't change vault redundancy once items are protected.** RSV-Prod1 already protects VMs, so this option can't be done. This is the trap. |
| D | Site Recovery gives failover (DR), not recovery from **backup**. It also replicates ransomware-encrypted disks, so it doesn't meet a ransomware recovery goal. |

**Reading lesson:** The deciding fact was in **Existing Environment**, not in the requirement. When an option says "change X", check the existing environment for a reason X can't be changed.

**Revise:** [[Azure Storage Redundancy]] · [[Recovery Services Vault]] · [[Azure Site Recovery]] · [[Azure Backup]]

---

## Question 4: Domain Admin credentials on workstations

**Answer: C.** Separate DA accounts in **Protected Users**, restricted by an **authentication policy silo** to Tier 0 assets and PAWs.

**Decided by:** *"Domain Admin credentials must never be exposed on standard user workstations"* and the problem statement *"Domain Admin credentials are cached on standard user workstations"*.

| Option | Why |
| --- | --- |
| A | **PIM for Groups works only on Microsoft Entra groups**, not on-premises AD DS groups like Domain Admins. |
| B | Windows LAPS protects the **local** administrator account, not domain accounts. |
| **C ✅** | Protected Users stops credential caching, NTLM and weak Kerberos. The silo stops the accounts signing in anywhere outside Tier 0. Separate accounts remove daily use. |
| D | Defender for Identity **detects** lateral movement paths. It doesn't **prevent** exposure. The requirement says *never be exposed*. |

**Reading lesson:** Verbs decide. *Prevent / never* → a hardening control. *Detect / identify* → a monitoring product.

**Revise:** [[Securing Active Directory Domain Services (AD DS)]] · [[Privileged Access Tier Models]] · [[Privileged Account Hardening]] · [[Windows LAPS]]

---

## Question 5: Identity attack detection on AD DS

**Answer:** Box 1 **Microsoft Defender for Identity**. Box 2 **All 14 domain controllers, plus the AD FS servers and the Microsoft Entra Connect server**.

**Decided by:** *"Deploy a Microsoft solution to detect identity-based attacks against the on-premises AD DS environment"*, plus the AD FS farm and Entra Connect Sync in Existing Environment.

- **Box 1.** Kerberoasting, pass-the-hash and DCSync detection on DCs is the core job of [[Microsoft Defender for Identity]].
- **Box 2.** MDI needs a sensor on **every** domain controller. A DC without one is a blind spot. It also supports AD FS, AD CS and Entra Connect servers, and this case has AD FS and Entra Connect.

| Distractor | Why it's wrong |
| --- | --- |
| Defender for Servers Plan 2 | Server EDR (and it covers Azure/Arc servers, not the identity protocol analysis MDI does). |
| Sentinel + Windows Security Events | Possible but needs custom detection work. *Minimize administrative effort* favours MDI's built-in detections. |
| Entra ID Protection | Cloud sign-in risk, not on-premises Kerberos/NTLM traffic. |
| Rotterdam DCs only / one per site | Every DC authenticates users. Unmonitored DCs are where attackers go. |

**Licensing note:** MDI isn't in E3. Office staff and IT operations would need E5 Security or MDI standalone. The question asks about design, not licensing, so the licence isn't tested here.

**Revise:** [[Microsoft Defender for Identity]] · [[Securing Active Directory Domain Services (AD DS)]] · [[Microsoft 365 Licensing]]

---

## Question 6: Licensing for PIM

**Answer: A.** Entra ID P2 for the separate administrative accounts.

**Decided by:** *"Purchase additional licences only if a requirement cannot be met by using the existing licences"*, *"Global Administrators are members of the IT operations team"* (E3 = P1), and *"Administrative accounts … must be separate"*.

| Option | Why |
| --- | --- |
| **A ✅** | PIM needs **P2 for each user who is eligible**. The new admin accounts are the eligible users. The approvers (security team) already have P2 through E5. |
| B | E5 for 1,675 users to cover 11 admins. Massive over-buy. |
| C | Entra ID Governance adds Lifecycle Workflows and advanced reviews. PIM is already in **P2**. See item 7 in [[Corrected Facts]]. |
| D | The approvers' licences don't cover the **eligible** users. Licensing follows whoever benefits. |

**Reading lesson:** Track **who holds which licence** in the licensing table. The Global Administrators were in IT operations (E3), not the security team (E5). That one line decides the question.

**Revise:** [[PIM]] · [[Microsoft 365 Licensing]] · [[Entra ID]]

---

## Question 7: Emergency access accounts

**Answer: A and C.**

**Decided by:** *"must remain usable if halcyon.local, the AD FS farm or Microsoft Entra Connect Sync becomes unavailable"* and *"Any use of the accounts must be detected"*.

| Option | Why |
| --- | --- |
| **A ✅** | Cloud-only `onmicrosoft.com` accounts don't depend on AD DS, federation or sync. |
| B | Synced accounts fail exactly when AD DS or Entra Connect fails. |
| **C ✅** | Microsoft's guidance: alert on **every** sign-in by an emergency account (Azure Monitor or Sentinel). |
| D | The requirement says *assigned permanently*. Eligible accounts depend on PIM and activation, which is a dependency in an emergency. |
| E | Weakens the account and depends on the Rotterdam network. Microsoft recommends **phishing-resistant** MFA (passkey/FIDO2 or certificate) for emergency accounts, not exemption. |

**Reading lesson:** "*Permanently*" in a requirement eliminates every PIM option. Notice when a requirement deliberately goes against best practice for one group of accounts.

**Revise:** [[Securing Privileged Access]] · [[Privileged Account Hardening]] · [[Rapid Modernization Plan (RaMP)]] (step 1 is emergency accounts)

---

## Question 8: Getting logs into Sentinel

**Answer:** Box 1 **CEF via AMA connector by using a Linux log forwarder**. Box 2 **Windows Security Events via AMA, after onboarding the DCs to Azure Arc**.

**Decided by:** *"can forward logs in the Common Event Format (CEF) over Syslog"* and *"must use supported agents that will remain supported"*.

| Distractor | Why it's wrong |
| --- | --- |
| Log Analytics agent (MMA), in either box | **Retired in August 2024.** Fails "supported agents". |
| Logic Apps | Not a log collector for streaming Syslog. |
| Defender for Endpoint | Collects endpoint telemetry, not firewall logs. |
| Azure Activity connector | Azure control-plane events, not Windows Security events. |
| Microsoft Entra ID connector | Cloud sign-in and audit logs, not DC Security events. |

**Why Azure Arc:** the DCs are **on-premises**. The Azure Monitor Agent runs on non-Azure machines only through Azure Arc.

**Revise:** [[Microsoft Sentinel]] · [[Azure Security Logging]] · [[Azure Arc]]

---

## Question 9: Duplicate alerts

**Answer: B.** Connect Defender XDR to Sentinel and work incidents in the Defender portal.

**Decided by:** *"Alerts from endpoints, identities and email that relate to the same attack must be grouped automatically into a single incident"* and *"minimize administrative effort"*.

| Option | Why |
| --- | --- |
| A | Closing informational alerts reduces volume but doesn't **group** related alerts. You might also close real signals. |
| **B ✅** | Defender XDR correlates alerts across endpoint, identity and email into incidents automatically. In the unified Defender portal, Sentinel and XDR incidents are managed in one queue. |
| C | Custom code that you build and maintain. Fails *minimize administrative effort*. |
| D | Creates **more** alerts. Built-in correlation already exists. |

**Licensing caveat:** XDR correlates only what is licensed. On E3, endpoint and email give P1 signals, and identity signals need MDI. Expect a follow-up question on this.

**Revise:** [[Microsoft Defender XDR]] · [[Microsoft Sentinel]] · [[Security Operations]] · [[Playbooks and Automation Rules]]

---

## Question 10: Brightwater access to TMS

**Answer: B.** B2B guests, plus **inbound** cross-tenant access settings that trust MFA and compliant-device claims.

**Decided by:** *"must authenticate by using their brightwatercouriers.co.uk credentials"*, *"must not be prompted for MFA again"* and *"Halcyon must not enroll Brightwater devices"*.

| Option | Why |
| --- | --- |
| A | Tenant restrictions v2 stops **your** users using **foreign** accounts on your devices. It's the opposite direction. |
| **B ✅** | B2B keeps home credentials. Inbound trust accepts the home tenant's MFA and Intune compliance claims, so Halcyon's CA policy can require a compliant device without enrolling it. Business Premium includes Intune, so Brightwater can mark devices compliant. |
| C | Outbound settings control **Halcyon users** going to other tenants. |
| D | Syncing creates **new Halcyon credentials**. Fails the first requirement. It's also the 12-month integration, not the interim fix. |

**Licensing note:** Guests are billed by **MAU** (first 50,000 free). Don't buy P1 seats for them.

**Revise:** [[External Identities (B2B and B2C)]] · [[Conditional Access]] · [[Evaluating Network Security and SSE Solutions]]

---

## Question 11: Licensing statements

| Statement | Answer | Why |
| --- | --- | --- |
| Compliant-device CA for frontline staff without extra licences | **Yes** | Microsoft 365 **F3** includes Entra ID P1 and Intune Plan 1. |
| Sign-in logs for all 6,200 users free through the E5 benefit | **No** | The grant is **5 MB per user per day per E5 licence**. Only the 25 security users hold E5. |
| EDR on office staff laptops with existing licences | **No** | E3 includes Defender for Endpoint **Plan 1**. EDR needs **Plan 2**. |

**Revise:** [[Microsoft 365 Licensing]] (see "Exam Traps")

---

## Signal vs. Noise

Use this to train reading speed. About **60%** of the case decided nothing.

**Sentences that decided answers**

| Section | Sentence (shortened) | Question |
| --- | --- | --- |
| Active Directory | DAs use the same accounts for workstations and admin | 4 |
| Active Directory | AD FS farm with two servers | 5 |
| Entra ID | Entra Connect Sync, password hash sync | 5, 7 |
| Entra ID | 11 GAs, **permanent**, synced, in IT operations | 6, 7 |
| Licensing | Office/IT = E3, frontline = F3, security = E5 | 6, 11 |
| Licensing | Brightwater = Business Premium | 10 |
| Azure | RSV-Prod1 uses **LRS** and already protects VMs | 3 |
| Azure | Backup-Admins are **Owner** on Sub-Prod | 1, 2 |
| Network | Firewalls forward **CEF over Syslog** | 8 |
| Security ops | DC Security event logs | 8 |
| Requirements | *including Owners* · *approval from the security team* · *no single compromised account* | 1, 2 |
| Requirements | *minimize licensing costs* · *minimize administrative effort* | 5, 6, 9 |

**Noise (decided nothing)**

- Country list, warehouses, number of offices
- 4,500 Android handhelds (except as F3 users)
- ExpressRoute and site-to-site VPN details
- The partner's ransomware story (context only; the requirements restate it)
- Recovery order: identity first, then TMS. It matches Microsoft's list: identity → human life → financial → product or service → security (the minimum)
- The 112 service accounts and Kerberoasting (explains *why* MDI, but Q5 is decided by the planned change)

**Reading approach that works:** read the **questions first** and note the nouns (vault, Global Administrator, Brightwater, firewall). Then read **Requirements** fully. Go into **Existing Environment** only to find the noun a question names.

---

## Related

- [[Case Studies]] · [[Case Study 2 - Meridian Health Partners]] · [[Case Study 3 - Varenne Capital]] · [[Case Study 4 - Kestrel Precision Components]] (ransomware phases, OT) · [[Case Study 5 - Lindqvist Retail Group]] (Sentinel) · [[Case Study 6 - Pellucid Insurance]] (identity)
- [[Study Plan]] · [[Corrected Facts]] · [[Architecture Decisions]]
