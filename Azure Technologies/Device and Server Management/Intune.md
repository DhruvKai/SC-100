---
tags:
  - sc100
type: cheat-sheet
domain:
  - infrastructure
  - apps-data
aliases:
  - Microsoft Endpoint Manager
  - MEM
---

# Microsoft Intune (formerly Microsoft Endpoint Manager)

> [!IMPORTANT]
> - **Intune manages devices and the apps on them**: phones, laptops and cloud PCs.
> - **Enroll the device → MDM. Protect only the work apps → MAM.**
> - **Intune says whether a device is healthy. Conditional Access uses that answer at sign-in.**
> - **Laptops → Intune updates. Servers → Azure Update Manager.**
> - **Exam trap:** **Intune doesn't patch servers.** Azure Update Manager does.

Cloud-native unified endpoint management platform. **Microsoft Endpoint Manager (MEM)** was the 2019 umbrella brand for Intune + Configuration Manager together; Microsoft retired that marketing name starting late 2023, folding everything back under **Microsoft Intune** — a scenario or older material naming "MEM" or "the Endpoint Manager admin center" is describing the current Intune admin center under its previous name. MDM vs. MAM architecture is already covered in [[Securing Server and Client Endpoints]] — this page covers the rest of the platform.

## Core Capabilities

- **Intune** — cloud-native MDM/MAM (full architecture in [[Securing Server and Client Endpoints]]).
- **[[Microsoft Configuration Manager|Configuration Manager (ConfigMgr)]]** — the on-prem/legacy management product Intune's cloud-native model is superseding; still relevant for orgs with existing investment.
- **Co-management** — hybrid state where a device is enrolled in *both* ConfigMgr and Intune simultaneously, with individual **workloads** (compliance policies, device configuration, endpoint protection, resource access policies, client apps, Office Click-to-Run apps) independently "slid" from ConfigMgr authority to Intune authority as an org migrates — not an all-or-nothing cutover.
- **Windows Autopilot** — zero-touch device provisioning: a device's hardware ID is pre-registered, so a new/reset machine self-enrolls into Entra ID and Intune out of the box, with the **Enrollment Status Page (ESP)** blocking user access until required compliance policies and apps finish provisioning.
- **Endpoint Analytics** — proactive device health/performance telemetry (startup time, app reliability) to catch degrading endpoints before they become a support or security problem.
- **Intune Suite** — an add-on to Intune Plan 1, also included in some Microsoft 365 bundles (E5 since the July 2026 packaging change), covering advanced capabilities including **Endpoint Privilege Management (EPM)**, Remote Help, Advanced Endpoint Analytics, Enterprise App Management, and Cloud PKI.
- **Endpoint Privilege Management (EPM)** — lets a **standard (non-admin) user** elevate *specific, approved* applications or tasks to run with admin rights, without the user ever holding standing local admin — the local-device equivalent of the JIT-elevation pattern [[PIM]] applies at the directory/Azure RBAC layer.
- **Software updates (Windows client)** — Intune's native update stack for Windows 10/11 devices:
  - **Update rings (Windows Update for Business policy)** — deferral periods, deadlines, and active hours for feature and quality updates, delivered straight from Microsoft with no on-prem infrastructure; **Delivery Optimization** lets peer devices cache content locally to reduce WAN usage.
  - **Windows Autopatch** — a Microsoft-*managed* automation layer on top of update rings that also handles Microsoft 365 Apps update channels, Microsoft Edge, and Teams rollout; included with Microsoft 365 Business Premium, A3+, E3+ and F3, and also covers drivers, firmware and hotpatch — reduces update rings to something Microsoft operates for you rather than something you tune yourself.
  - **Driver and firmware update policies** — Intune can also manage Windows driver/firmware rollout alongside quality updates.
  - This is **client-only**. Server OS patching (Azure VMs, [[Azure Arc|Arc-enabled]], on-prem) is a different product — **[[Azure Update Manager]]** — see [[Security Updates and Patch Management]].

## Architecture

```mermaid
flowchart TD
    ConfigMgr["Configuration Manager<br/>(on-prem, legacy)"] -->|slide workloads| CoMgmt["Co-management"]
    CoMgmt --> Intune["Intune<br/>(cloud-native MDM/MAM)"]

    NewDevice["New/reset device"] -->|hardware ID pre-registered| Autopilot["Windows Autopilot"]
    Autopilot -->|ESP blocks access until ready| Intune

    Intune --> Analytics["Endpoint Analytics<br/>(health/performance)"]
    Intune -.Intune Suite.-> EPM["Endpoint Privilege Management<br/>(JIT local admin elevation)"]
    Intune -.Intune Suite.-> CloudPKI["Cloud PKI"]
```

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Existing Configuration Manager investment?"] -->|Yes| A1["Co-management: slide workloads to<br/>Intune incrementally, not a day-one cutover"]
    Q1 -->|No| A2["Greenfield: pure cloud-native Intune"]
    A1 --> Q2["Need zero-touch provisioning for<br/>new/reset devices?"]
    A2 --> Q2
    Q2 -->|Yes| A3["Windows Autopilot + Enrollment Status Page"]
    Q2 -->|No| Q3["Need standard users to run specific<br/>admin-requiring tasks without standing admin?"]
    Q3 -->|Yes| A4["Endpoint Privilege Management (Intune Suite)"]
    Q3 -->|No| Q4["Need rotating local admin passwords instead?"]
    Q4 -->|Yes| A5["Windows LAPS (see Securing Server and Client Endpoints)"]
    A2 --> Q5["Patching Windows client devices?"]
    Q5 -->|Yes, minimal admin effort| A6["Windows Autopatch"]
    Q5 -->|Yes, custom deferral/rings| A7["Intune update rings<br/>(Windows Update for Business policy)"]
    Q5 -->|No, patching server OS| A8["Azure Update Manager, not Intune<br/>(see Ransomware Resiliency and BCDR)"]
    Q1 -->|Disconnected/low-bandwidth sites,<br/>or devices not Entra-joined/Intune-enrolled| A9["Keep Configuration Manager<br/>Software Update Point + Distribution Points"]
```

## Intune Is Not Mobile-Only

A common misread: Intune manages **Windows 10/11, macOS, iOS/iPadOS, Android and Linux**. That includes **Entra-joined Azure VMs** used as **VDI** (Azure Virtual Desktop personal hosts, Windows 365 Cloud PCs, dedicated Windows 11 VMs). **VDI = virtual desktop infrastructure** (desktops hosted as VMs), not mobile devices. If a Windows 11 VM is Entra-joined and MDM-enrolled, Intune manages it like a laptop.

**Why it's "agentless":** Windows has the **MDM client built into the OS** (OMA-DM/CSPs). Intune configures BitLocker, baselines, firewall etc. without installing anything. [[Microsoft Configuration Manager]] needs its **client agent** plus on-prem site infrastructure.

## Security Baselines and Disk Encryption (Endpoint security)

| Feature | What it is | Where |
| --- | --- | --- |
| **Security baselines** | Microsoft-recommended, pre-configured groups of settings. Types include **Windows** (10/11), **[[Microsoft Defender for Endpoint\|Defender for Endpoint]]**, **Microsoft Edge**, **Microsoft 365 Apps**, **Windows 365**, **HoloLens 2**. CIS and STIG baselines are **audit-only**. Microsoft publishes **new baseline versions**, and you **update the profile to the new version** (review the changes, then deploy). | Endpoint security → Security baselines |
| **Disk encryption policy** | **BitLocker** profiles (Windows) and **FileVault** (macOS): encryption method, startup authentication, recovery key escrow to **Entra ID** | Endpoint security → Disk encryption |
| **Endpoint security policies** | Antivirus, firewall, ASR, EDR, account protection. **Antivirus, ASR rules, EDR and firewall** also reach **Windows Server** that isn't enrolled in Intune, via **Defender for Endpoint security settings management**. Device control doesn't | Endpoint security |

### Exam Scenario (got wrong): Deploy an updated security baseline

> Baselines enforce posture on server and client endpoints. Microsoft releases a **posture update** with settings against recent **ransomware TTPs**. It's tested with no operational impact. What should be used to **deploy the updated baseline across the enterprise**?

| Option | Verdict | Why |
| --- | --- | --- |
| **Microsoft Intune** | ✅ | Intune **security baselines** are versioned. Microsoft ships the update, and you move the baseline profile to the new version and deploy it to device groups. It's the deployment and enforcement tool. |
| Microsoft Operational Security Assurance (OSA) | ❌ (my pick) | OSA is a **framework / set of best practices** (Microsoft's operational security practices) for **assessing** operational security and prioritizing gaps. It's **guidance, not a tool**, so it can't push settings to any device. |
| Windows Autopilot | ❌ | **Provisioning** (zero-touch enrollment of new or reset devices). It hands the device to Intune, and Intune applies the baseline. Autopilot doesn't manage baselines. |
| Microsoft Purview | ❌ | **Data** governance/protection (classification, DLP, compliance). Not device configuration. |

**Trap:** "posture" + "operational security" in the stem pattern-matches **Operational** Security Assurance. But the question asks *what to use to deploy*. A framework never deploys anything. **Tool vs. framework:** if the verb is *deploy/enforce/configure*, pick a **product**.

### Exam Scenario (got wrong): BitLocker for VDI, no agent

> VDI in Azure: each employee has a **dedicated Windows 11 Enterprise VM**, **Entra ID-joined**. Implement **BitLocker** on all VDI instances. The tool must **not require an agent**, and encryption must be **manageable at the OS level**.

| Option | Verdict | Why |
| --- | --- | --- |
| **Microsoft Intune** | ✅ | Entra-joined Windows 11 is MDM-manageable with the **built-in MDM client, no agent**. **Endpoint security → Disk encryption → BitLocker** profile manages encryption **inside the OS**, with recovery keys escrowed to Entra ID. |
| Microsoft Endpoint Configuration Manager | ❌ (my pick) | Has BitLocker management, but **requires the ConfigMgr client agent** and on-prem site infrastructure (management point etc.). It's built around domain/hybrid estates, not cloud-only Entra-joined Azure VMs. Fails "no agent". |
| Azure Storage Server-Side Encryption (SSE) | ❌ | AES-256 encryption of managed disks **at the storage/platform layer**. On by default and can't be disabled. **Not visible or manageable in the guest OS**, and it isn't BitLocker. Fails "manageable at the OS level". |
| Microsoft [[Azure Storage Security\|Defender for Storage]] | ❌ | **Threat protection** for storage accounts (malware scanning, anomalous access, sensitive-data threat detection). It doesn't encrypt anything. |

**Decision rule:**

```
Encrypt Windows VM/desktop disks…
  ├─ Inside the guest OS (BitLocker), no agent, Entra-joined → Intune disk encryption policy
  ├─ Inside the guest OS, on-prem/hybrid estate with ConfigMgr client → ConfigMgr BitLocker Management
  ├─ Platform/storage layer, nothing to manage → SSE (default, PMK or CMK)
  └─ Host-level incl. temp disk & caches → Encryption at host
"Protect storage from malware/threats" → Defender for Storage (not encryption)
```

## Key Facts

- Co-management workloads move independently — an org can shift device configuration to Intune while ConfigMgr still owns app deployment, and vice versa, during the transition window.
- Autopilot's Enrollment Status Page is what closes the "unmanaged window" gap — a device isn't usable until compliance and required app provisioning finish, not just until enrollment completes.
- EPM isn't in **Intune Plan 1**. It needs the **Intune Suite** or a bundle that includes it (such as Microsoft 365 E5 since July 2026) — an explicit cost/scope decision, the same pattern as the [[Microsoft Entra ID Governance|Entra ID Governance]] add-on in [[Entra ID]].
- EPM elevates a *specific approved app or task*, not the user's whole session — a narrower blast radius than making someone a local admin outright.
- Windows Autopatch doesn't replace update rings conceptually — it *is* Microsoft-managed update rings plus Microsoft 365 Apps/Edge/Teams rollout; choosing it trades tuning control for operational effort.
- Configuration Manager stays relevant for software updates specifically where Intune has no on-prem content-caching equivalent at scale (very large, bandwidth-constrained, or disconnected sites) or where devices aren't Entra-joined/hybrid-joined and Intune-enrolled at all.
- Neither Intune update rings nor Windows Autopatch patch Windows **Server** — that's [[Ransomware Resiliency and BCDR|Azure Update Manager]], a completely separate product and control plane.

## Exam Notes

- A scenario naming "Microsoft Endpoint Manager" or "the Endpoint Manager admin center" is testing the retired brand name — current architecture answers should say Intune.
- "Migrate from Configuration Manager without a disruptive cutover" → co-management with workload sliding, not a forced full migration.
- "New laptops should self-provision with zero on-site IT touch, and stay locked down until compliant" → Windows Autopilot + Enrollment Status Page.
- "Let a developer run one specific installer that needs admin rights, without making them a local admin" → Endpoint Privilege Management, not [[Windows LAPS]] and not a standing local admin group membership.
- "Patch Windows 10/11 clients with minimal ongoing admin effort" → Windows Autopatch, not a hand-tuned update ring or ConfigMgr.
- "Patch Windows Server across Azure, Arc-enabled, and on-prem" → Azure Update Manager — naming Intune here is a distractor, Intune update rings don't cover Server SKUs.
- "Branch office with poor bandwidth needs locally cached update content at scale" → keep/retain Configuration Manager's Software Update Point + Distribution Points, not pure cloud-delivered update rings.
- "Deploy Microsoft's updated security baseline across the enterprise" → **Intune security baselines**. Not OSA (a framework), not Autopilot (provisioning), not Purview (data).
- "BitLocker on Entra-joined Windows 11 VDI VMs, no agent, managed at OS level" → **Intune disk encryption policy**. Not ConfigMgr (agent), not SSE (platform layer), not Defender for Storage (threat protection).

## Comparison

| Compare | Difference |
| --- | --- |
| MEM (legacy name) vs. Microsoft Intune (current) | Same product; Microsoft retired the "Microsoft Endpoint Manager" umbrella brand in late 2023 and consolidated back to "Microsoft Intune" as the name for the whole suite (Intune + Configuration Manager + Autopilot + Intune Suite). A naming trap, not a product distinction. |
| Configuration Manager vs. Intune vs. Co-management | Configuration Manager: on-prem, legacy management. Intune: cloud-native MDM/MAM. Co-management: both simultaneously, with individual workloads incrementally shifted from ConfigMgr to Intune authority — the migration path, not a third permanent architecture. |
| Endpoint Privilege Management vs. Windows LAPS vs. PIM | Three different layers reducing standing privilege: **EPM** elevates a specific app/task on a device for a standard user, without granting local admin. **Windows LAPS** (see [[Securing Server and Client Endpoints]]) rotates and randomizes the *local admin account's password* per device — a different local admin doesn't get created or avoided, the credential is just managed. **PIM** (see [[Securing Privileged Access]]) governs standing *directory/Azure RBAC role* privilege, JIT-activated — a completely different scope (cloud roles, not the local device). |
| Windows Autopilot vs. standard MDM enrollment | Autopilot: zero-touch, hardware-ID-pre-registered, self-provisioning with an Enrollment Status Page gate. Standard MDM enrollment: a user or IT admin manually enrolls the device into Intune after imaging/setup — more manual effort, no built-in "block until compliant" provisioning gate. |
| Intune update rings vs. Windows Autopatch vs. Configuration Manager (SUP/WSUS) vs. Azure Update Manager | **Update rings**: self-managed Windows client deferral/deadline policy, cloud-delivered. **Windows Autopatch**: Microsoft-managed automation over update rings + M365 Apps/Edge/Teams. **ConfigMgr SUP/WSUS**: on-prem content caching and staged rollout for Windows client at scale, disconnected sites, or non-Entra-joined devices. **Azure Update Manager**: the unrelated product that patches **Server** OS across Azure/Arc-enabled/on-prem — never a Windows-client answer. |

## AZ-500 Review

AZ-500 doesn't cover Intune Suite, co-management workload sliding, Windows Autopilot, or Endpoint Privilege Management at all — device management deployment architecture is new territory for SC-100, consistent with [[Securing Server and Client Endpoints]]'s existing AZ-500 framing for MDM/MAM.

## Keywords

- Microsoft Endpoint Manager (MEM) — retired brand name for Microsoft Intune
- Configuration Manager (ConfigMgr), co-management, workload sliding
- Windows Autopilot, Enrollment Status Page (ESP), hardware ID pre-registration
- Endpoint Analytics
- Intune Suite (add-on, or included in some Microsoft 365 bundles)
- Endpoint Privilege Management (EPM), JIT local admin elevation
- Cloud PKI
- Update rings, Windows Update for Business policy, deferral/deadlines, active hours
- Windows Autopatch, Delivery Optimization
- Configuration Manager Software Update Point (SUP), [[WSUS]], Distribution Points
- Azure Update Manager (Windows Server — not Intune's scope)

## Related

- [[Lab 12 - Endpoint Security]] — practice questions from the official SC-100 GitHub lab
- [[Conditional Access Policy Components]]
- [[Securing Server and Client Endpoints]]
- [[Microsoft Configuration Manager]] — agent-based alternative (distractor in the BitLocker VDI scenario)
- [[Trusted Platform Module (TPM)]] — BitLocker's hardware key protector
- [[Microsoft Cloud Security Benchmark (MCSB)]] — server/infrastructure baseline vs. Intune client baselines
- [[Purview]] — data governance, distractor in the baseline scenario
- [[SCEP Certificate Infrastructure]] — NDES + Certificate Connector for SCEP certificate profiles
- [[Securing Privileged Access]]
- [[PIM]]
- [[Entra ID]]
- [[Conditional Access]]
- [[Securing Microsoft 365]]
- [[Ransomware Resiliency and BCDR]]
- [[Azure Arc]]
- [[Exam Objectives]]
- [[Android Enterprise]] — the Google framework Intune uses for Android (work profile, COPE, fully managed, dedicated).

## References

- [What is Microsoft Intune?](https://learn.microsoft.com/en-us/mem/intune/fundamentals/what-is-intune) — Microsoft Learn
- [Co-management for Windows devices](https://learn.microsoft.com/en-us/mem/configmgr/comanage/overview) — Microsoft Learn
- [Windows Autopilot overview](https://learn.microsoft.com/en-us/autopilot/windows-autopilot) — Microsoft Learn
- [What is Endpoint Privilege Management?](https://learn.microsoft.com/en-us/mem/intune/protect/epm-overview) — Microsoft Learn
- [Manage Windows software updates in Intune](https://learn.microsoft.com/en-us/mem/intune/protect/windows-update-for-business-configure) — Microsoft Learn
- [What is Windows Autopatch?](https://learn.microsoft.com/en-us/windows/deployment/windows-autopatch/overview/windows-autopatch-overview) — Microsoft Learn
- [Intune security baselines](https://learn.microsoft.com/en-us/intune/device-security/security-baselines/overview) — Microsoft Learn
- [Defender for Endpoint security settings management](https://learn.microsoft.com/en-us/mem/intune/protect/mde-security-integration) — Microsoft Learn
