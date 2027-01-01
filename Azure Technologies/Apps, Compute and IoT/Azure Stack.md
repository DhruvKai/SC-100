---
tags:
  - sc100
type: service
domain:
  - infrastructure
  - strategy
aliases:
  - Azure Stack family
  - Azure Stack Hub
  - Azure Local
  - Azure Stack HCI
  - Azure Stack Edge
---

# Azure Stack (Azure Local, Azure Stack Hub, Azure Stack Edge)

> [!IMPORTANT]
> - **"Azure Stack" = Azure running on hardware in your own building**, not in a Microsoft datacenter. It's for data that must stay on-site, places with poor or no internet, and very low latency.
> - **It's a family of three products, not one:**
>   - **Azure Local** (formerly **Azure Stack HCI**): your own servers running VMs and containers, **managed from the Azure portal through [[Azure Arc]]**. The main one today.
>   - **Azure Stack Hub**: a sealed rack that runs **its own mini Azure** (own portal, own ARM). Can run **fully disconnected**.
>   - **Azure Stack Edge**: a **Microsoft-supplied box** for edge compute and AI inference that sends data to Azure.
> - **Security in one line:** same Azure tools (Arc, Policy, Defender for Cloud, Sentinel) reach it, but **you** own the physical security and the site.
> - **Exam trap:** "Manage the servers we already have" → **Azure Arc**. "Data must stay in a country" → first try **Azure Policy allowed locations**.

> [!TIP]
> **Memory hook: "Local = my servers, Hub = my own Azure, Edge = Microsoft's box at the edge."**
> - **Local** → **L**ike Arc-enabled servers, run from the real Azure portal.
> - **Hub** → **H**ermit: can live alone with no internet.
> - **Edge** → **E**quipment Microsoft ships you.

## Purpose

Extends Azure services and management to customer-owned locations for sovereignty, disconnected operation and low-latency edge workloads.

---

## The Three Products

| | **Azure Local** (formerly Azure Stack HCI) | **Azure Stack Hub** | **Azure Stack Edge** |
| --- | --- | --- | --- |
| **What it is** | Hyperconverged cluster OS on **validated hardware you buy** | **Integrated system** (OEM rack) that runs a **subset of Azure services** | **Appliance Microsoft provides** (hardware as a service) |
| **Runs** | VMs, AKS, [[Azure Virtual Desktop]], SQL Server, Arc services | IaaS VMs, storage, [[Key Vault]], Event Hubs, App Service (App Service retires Sept 2029) | Containers / VMs, **GPU AI inference**, data transfer to Azure |
| **Managed from** | **Azure portal via [[Azure Arc]]** | **Its own portal and ARM** (separate from global Azure) | Azure portal |
| **Connectivity** | Connected (periodic sync to Azure). **Disconnected operations** now available, by approval | **Connected or fully disconnected** | Mostly connected (sends data to Azure) |
| **Identity** | Entra ID / AD DS, Arc identity | **Entra ID** (connected) or **AD FS** (disconnected) | Azure / Entra ID |
| **Typical clue** | "Modernize on-prem VMs", "branch offices", "manage on-prem like Azure" | "**Disconnected**", "ships, military, air-gapped", "**same ARM templates** as Azure, on-prem" | "**Factory / retail edge**", "AI inference near the camera", "pre-process data before Azure" |

> [!NOTE]
> Microsoft is moving away from the "Azure Stack" brand. Azure Stack HCI became **Azure Local** in late 2024. Azure Stack Hub and Azure Stack Edge keep their names as separate products. In 2026, Microsoft also positions Azure Local (and **Microsoft 365 Local**) with disconnected operations as part of its **sovereign cloud** offering.

---

## Security Architecture

```mermaid
flowchart LR
    subgraph Site["Your site (datacenter, branch, factory)"]
        Local["Azure Local cluster<br/>(VMs, AKS)"]
        Hub["Azure Stack Hub<br/>(own ARM + portal)"]
        Edge["Azure Stack Edge<br/>(appliance)"]
    end
    Local -->|"Arc (outbound 443)"| Azure["Azure portal / ARM"]
    Edge --> Azure
    Hub -. "optional: connected mode" .-> Azure
    Azure --> Policy["Azure Policy"]
    Azure --> D4C["Defender for Cloud"]
    Azure --> Sentinel["Microsoft Sentinel"]
```

**Azure Local: secure by default**
- **300+ security settings** on by default, with **drift control** that puts them back if changed.
- **Secured-core** hardware, **BitLocker** for data at rest, **Application Control (WDAC)** enforced.
- VMs and the cluster appear in Azure through **Arc**, so [[Azure Policy]], RBAC, [[Microsoft Defender for Cloud]] (Defender for Servers) and [[Azure Update Manager]] work on them.
- In [[Azure Landing Zones]], Azure Local workloads go in the **Local** management group.

**Azure Stack Hub: sealed appliance**
- **Locked-down "assume breach" design**: operators don't get admin rights on the infrastructure.
- Admin tasks go through the **privileged endpoint (PEP)**, a constrained PowerShell session with **Just Enough Administration (JEA)**.
- **Two roles**: **operator** (runs the stack, offers services) and **user/tenant** (consumes them, like a normal Azure subscription).
- **BitLocker** for data at rest; internal traffic encrypted.
- **Disconnected**: no Entra ID, so identity uses **AD FS** against your AD DS. Updates and marketplace items are imported manually.

> [!TIP]
> **Physical security is now yours.** In Azure, Microsoft guards the building. With the Azure Stack family, a stolen server or a cable plugged into the rack is your problem. That's why BitLocker and secured-core are on by default.

---

## Why Architects Choose It

- **Data sovereignty / residency**: data and processing stay in a country, building or classified network.
- **Disconnected or poor connectivity**: ships, mines, military, remote sites.
- **Low latency**: factory control, video analytics at the edge.
- **One operating model**: same Azure portal (Local, Edge) or same ARM templates (Hub), so security policy and tooling don't split into two worlds.
- **Modernize on-prem** without a full migration (Azure Local).

---

## When to Use

- Requirement says data **must not leave** the site or country and public Azure regions don't satisfy it.
- **Air-gapped / disconnected** environment → **Azure Stack Hub** (or Azure Local disconnected operations).
- On-prem VMs and AKS that should be **governed from Azure** → **Azure Local** + [[Azure Arc]].
- **Edge AI inference** or **pre-processing** data before upload → **Azure Stack Edge**.

---

## When NOT to Use

- Data residency is satisfied by an **Azure region** in the right geography → use **public Azure** + [[Azure Policy]] allowed locations. Far cheaper.
- You only need to **manage existing servers** (any hardware, any cloud) from Azure → **[[Azure Arc]]** alone. No new hardware needed.
- Small IoT devices or sensors → [[Azure IoT Edge]] on the device, not a server rack.
- Government compliance that **Azure Government** or a sovereign Azure region already meets.

---

## Exam Tips

- "Run Azure services in a **fully disconnected** / **air-gapped** site" → **Azure Stack Hub** (identity via **AD FS**).
- "Manage on-prem **hyperconverged** VMs from the Azure portal and protect them with Defender for Cloud" → **Azure Local** + **Arc** + **Defender for Servers**.
- "Which management group for workloads on **Azure Local** clusters?" → **Local** (see [[Azure Landing Zones]]; it's **not** a data-residency group).
- "Apply Azure Policy and Defender to existing on-prem servers on any hardware" → **[[Azure Arc]]**, not Azure Stack.
- "AI inference on video at a retail store, upload results to Azure" → **Azure Stack Edge**.
- "Data residency" alone → **Azure Policy allowed locations** first. Azure Stack only when **no Azure region** works.
- Azure Stack Hub admin access → **privileged endpoint (JEA)**, not full admin.

---

## AZ-500 Overlap

AZ-500 doesn't cover the Azure Stack family. You already know the building blocks it reuses: [[Azure Arc]], [[Azure Policy]], Defender for Servers, BitLocker, AD FS. SC-100 adds the **hybrid and sovereignty design choice**: when to bring Azure on-site, and how one security control plane covers it.

---

## What's New in SC-100

- **Hybrid/multicloud design**: the expected answer is **one control plane** ([[Azure Arc]] + [[Microsoft Defender for Cloud]] + [[Microsoft Sentinel]]) covering Azure, Azure Local and other clouds.
- **Sovereignty**: a design that keeps data on-site still needs identity, monitoring and posture management, delivered through Arc (connected) or locally (disconnected).
- **Azure Landing Zones** now include a **Local** management group for Azure Local workloads.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Azure Local vs. Azure Stack Hub** | Local: **your servers**, managed **from global Azure** via Arc, VMs and AKS. Hub: **own Azure instance** with its **own portal and ARM**, can be **fully disconnected** |
| **Azure Local vs. [[Azure Arc]]** | Arc **connects** any existing server or cluster to Azure. Azure Local is a **hardware + OS platform** that uses Arc as its control plane |
| **Azure Stack Edge vs. [[Azure IoT Edge]]** | Stack Edge is a **server appliance**. IoT Edge is a **runtime** on small devices |
| **Azure Stack Hub vs. Azure Stack Development Kit (ASDK)** | ASDK is a **single-server test** version of Hub. Not for production |
| **Azure Stack vs. Azure Policy allowed locations** | Allowed locations **keeps data in chosen Azure regions**. Azure Stack keeps it **on your own premises** |
| **Azure Stack vs. Azure Government / sovereign regions** | Government / sovereign regions are **Microsoft-run** clouds. Azure Stack is **customer-run** hardware |

---

## Keywords

- Azure Stack Hub, Azure Stack HCI, Azure Local, Azure Stack Edge
- Hybrid cloud, on-premises Azure, hyperconverged infrastructure
- Disconnected, air-gapped, sovereign cloud, data sovereignty, Microsoft 365 Local
- Edge compute, GPU inference, data pre-processing
- Privileged endpoint (PEP), Just Enough Administration (JEA), operator vs. user
- Secured-core, BitLocker, drift control, secure by default
- Local management group

---

## Related Services

- [[Azure Arc]]
- [[Azure Landing Zones]]
- [[Microsoft Defender for Cloud]]
- [[Security Posture Assessments]]
- [[Azure Policy]]
- [[Azure Update Manager]]
- [[Microsoft Sentinel]]
- [[Azure Security Logging]]
- [[Azure IoT Edge]]
- [[OT and ICS Security]]
- [[Compliance and Privacy]]
- [[Identity as the Security Perimeter]]
- [[Microsoft Azure Backup Server (MABS)]]

---

## References

- [What is Azure Local?](https://learn.microsoft.com/en-us/azure/azure-local/overview) — Microsoft Learn
- [Disconnected operations for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/disconnected-operations-overview) — Microsoft Learn
- [Security features for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/concepts/security-features) — Microsoft Learn
- [Differences between global Azure and Azure Stack Hub](https://learn.microsoft.com/en-us/azure-stack/operator/compare-azure-azure-stack) — Microsoft Learn
- [Azure Stack Hub infrastructure security controls](https://learn.microsoft.com/en-us/azure-stack/operator/azure-stack-security-foundations) — Microsoft Learn
- [Compare Azure Stack Hub, Azure Stack HCI, and Azure Stack Edge](https://learn.microsoft.com/en-us/training/modules/intro-to-azure-stack/6-azure-stack-portfolio) — Microsoft Learn training
- [Microsoft Sovereign Cloud adds support for running completely disconnected](https://blogs.microsoft.com/blog/2026/02/24/microsoft-sovereign-cloud-adds-governance-productivity-and-support-for-large-ai-models-securely-running-even-when-completely-disconnected/) — Microsoft blog
- [[Exam Objectives]]
