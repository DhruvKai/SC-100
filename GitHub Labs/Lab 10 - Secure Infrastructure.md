---
tags:
  - sc100
  - lab
type: lab
domain:
  - infrastructure
source: https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/10-LAB_SC_100_Lab1_Ex3_Secure_Infrastructure.md
---

# Lab 10 — Secure Infrastructure (Arc + Defender for Servers)

> [!IMPORTANT]
> - **On-prem servers protected by Defender for Cloud** → **onboard to Azure Arc**, then **Defender for Servers** applies like it does to Azure VMs.
> - **Collect Windows event logs** → **Azure Monitor Agent + data collection rule (DCR)**. The legacy Log Analytics agent (MMA) is retired.
> - **Add NIST/ISO/PCI** → Defender for Cloud **regulatory compliance**. Needs a paid plan **other than Servers P1 or APIs P1**.
> - **Exam trap:** The Arc agent connects the server. It doesn't collect logs. That needs **Azure Monitor Agent + DCR**.

**Lab:** 50 min · Azure portal + an on-prem VM · [source](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/10-LAB_SC_100_Lab1_Ex3_Secure_Infrastructure.md)

## Scenario

Contoso acquired Tailwind Traders, which still runs **on-premises file servers**. You must secure them with Contoso's existing cloud stack: Defender for Cloud protection, event log collection, and assessment against **NIST SP 800-53 Rev. 5**.

---

## Questions

### Q1 (single answer)
Tailwind's **on-premises** Windows file servers must get Defender for Cloud recommendations and threat protection. What should you do **first**?

- A. Enable Defender for Storage
- B. Onboard the servers to Azure Arc
- C. Deploy Microsoft Defender for Identity sensors
- D. Replicate them with Azure Site Recovery

### Q2 (single answer)
You need the **Security, System and Application** event logs from those servers in a Log Analytics workspace. What should you deploy?

- A. Diagnostic settings on the Arc machine resource
- B. A data collection rule (Windows Event Logs → Log Analytics), which deploys the Azure Monitor Agent
- C. The Log Analytics agent (MMA)
- D. Windows Event Forwarding to a collector VM

### Q3 (drag and drop: order)
Put the steps in order:
- Add the NIST SP 800-53 Rev. 5 standard
- Onboard the server to Azure Arc
- Create the Log Analytics workspace
- Create the data collection rule for the Arc machine
- Enable the Defender for Servers plan on the subscription

### Q4 (yes/no)
| Statement | Yes | No |
| --- | --- | --- |
| 1. Microsoft cloud security benchmark (MCSB) is assigned by default when Defender for Cloud is enabled. | | |
| 2. With only Defender for Servers **Plan 1** enabled, you can add NIST SP 800-53 to the subscription. | | |
| 3. Adding a compliance standard automatically reconfigures non-compliant resources. | | |

### Q5 (single answer)
The file servers need **file integrity monitoring** and **500 MB/day free** security data ingestion per machine. Which plan?

- A. Defender for Servers Plan 1
- B. Defender for Servers Plan 2
- C. Foundational CSPM (free)
- D. Defender CSPM

---

## Solutions

### Q1 — **B. Azure Arc**
- Arc gives the on-prem server an **Azure resource identity**. Defender for Cloud, Azure Policy, Update Manager and AMA then treat it like an Azure VM.
- A is for Azure Storage accounts, not Windows file shares on-prem. C protects AD, not the server workload. D is disaster recovery.
- See [[Azure Arc]].

### Q2 — **B. DCR + AMA**
- A DCR defines **what** to collect and **where** to send it. Associating it with the Arc machine deploys **AMA** automatically.
- A is for Azure **platform** logs. C is retired. D is an on-prem design that adds a server to manage.
- See [[Azure Security Logging]].

### Q3 — **Workspace → Defender for Servers → Arc onboarding → DCR → NIST standard**
- This is the lab's order. Arc must exist before a DCR can target the machine. The standard comes last because it **assesses** what's already there.

### Q4 — **Yes / No / No**
1. MCSB is the default initiative.
2. Non-default standards need a paid plan **other than** Defender for Servers P1 or Defender for APIs P1. See [[Assigning Regulatory Compliance Standards]].
3. Standards **assess**. Remediation is a separate action, or [[Azure Policy]] with DeployIfNotExists/Modify.

### Q5 — **B. Plan 2**
- FIM, agentless scanning, JIT (for Azure/AWS VMs) and the **500 MB/day** benefit are **Plan 2**. See [[Cloud Workload Protection (CWPP)]].

---

## How to solve the lab

| Task | What you do | Architect's reason |
| --- | --- | --- |
| 1 | Log Analytics workspace `ContosoLA` in `ContosoRG` | Central log store |
| 2 | **Defender for Cloud → Environment settings → subscription → Servers: On** | Protection applies to every server in the scope, Arc included |
| 3 | **Azure Arc → Machines → Onboard existing machine** → download and run the script on the server, signing in interactively | Server becomes an Azure resource |
| 4 | Workspace **Servers: On** · **Data collection rules → Create** `ContosoDCR` → resource = Arc machine → **Windows Event Logs** (Application, Security, System) → destination `ContosoLA` | Event logs for Sentinel and investigations |
| 5 | **Environment settings → subscription → Security policies → NIST SP 800-53 Rev. 5: On** → **Regulatory compliance** dashboard | Continuous control assessment |

## Lab gotchas

- **Interactive script onboarding** suits one server. At scale, use a **service principal** with the *Azure Connected Machine Onboarding* role, or Configuration Manager / Group Policy deployment.
- Enabling the Servers plan **on the workspace** is the older pattern. Today Defender for Servers works through **Defender for Endpoint + agentless scanning**, and AMA matters mainly for the 500 MB benefit and your own log collection.
- File **shares** moved to Azure Files would be protected by Defender for Storage instead, which is a common distractor.

## Related

- [[GitHub Labs]]
- [[Azure Arc]]
- [[Cloud Workload Protection (CWPP)]]
- [[Azure Security Logging]]
- [[Assigning Regulatory Compliance Standards]]
- [[Microsoft Defender for Cloud]]
- [[Azure Update Manager]]
