---
tags:
  - sc100
  - case-study
type: case-study
domain:
  - best-practices
  - infrastructure
  - ops-identity-compliance
aliases:
  - CS4
  - Kestrel Precision Components
---

# Case Study 4: Kestrel Precision Components

> [!NOTE]
> **Exam simulation.** Original scenario written for practice. It is not a real exam question. Time limit: **25 minutes** for the case and all 11 questions. Answer on paper, then open [[Case Study 4 - Answer Key]].
> No wiki links appear until the answer key, because the real exam gives no hints. Method: [[Case Studies]].

**Tabs:** [[#Overview]] · [[#Existing Environment]] · [[#Problem Statements]] · [[#Requirements]] · [[#Questions]]

---

## Overview

Kestrel Precision Components manufactures hydraulic components for agricultural and construction machinery. The company has its headquarters in Stuttgart, Germany.

Kestrel operates four plants in Stuttgart (Germany), Wrocław (Poland), Querétaro (Mexico) and Columbus (Ohio, United States).

Kestrel has 7,400 employees: 1,900 office staff and 5,500 production workers. Kestrel is classed as an important entity under the EU NIS2 Directive.

---

## Existing Environment

### Identity and licensing

Kestrel has an on-premises Active Directory Domain Services (AD DS) forest named kestrel.local that contains a single domain and 12 domain controllers.

Kestrel has a Microsoft Entra tenant named kestrelpc.com. Users are synchronized by using Microsoft Entra Connect Sync with password hash synchronization.

The office staff have Microsoft 365 E5 licences. The production workers have Microsoft 365 F3 licences.

### Endpoints

- The office staff use 2,100 Windows 11 laptops that are Microsoft Entra hybrid joined. The laptops are managed by Microsoft Configuration Manager. Co-management is not configured, and Microsoft Intune is not used for Windows devices.
- Every laptop has a local administrator account named KAdmin. A startup script set the same password on every laptop in 2019. The password has not changed since.
- Microsoft Defender for Endpoint is deployed to the office laptops only.
- The production floors contain 480 shared Windows 11 kiosk PCs that display work instructions.

### Servers

- Kestrel has 310 Windows Server and 70 Linux servers that run on VMware vSphere in two on-premises datacenters in Stuttgart and Columbus.
- Kestrel has 150 Azure virtual machines (Windows and Linux) in a subscription named Sub-Mfg in the West Europe region. The virtual machines run the manufacturing execution system (MES) and the ERP integration services.
- Microsoft Defender for Cloud is enabled on Sub-Mfg with Defender for Servers Plan 1. The on-premises servers are not connected to Azure.
- On-premises Windows servers are patched by using Windows Server Update Services (WSUS). Linux servers are patched manually by using scripts. Each application team patches its own Azure virtual machines. There is no single report of missing updates.

### Operational technology (OT)

- Each plant contains CNC machines, programmable logic controllers (PLCs), human-machine interfaces (HMIs), a SCADA server and several engineering workstations.
- The OT devices communicate by using industrial protocols, including PROFINET, Modbus TCP and EtherNet/IP.
- Several PLCs run firmware that the manufacturer no longer updates.
- The machine vendors' support contracts prohibit installing any third-party software on the PLCs, HMIs and SCADA servers.
- At each plant, the OT network connects to the IT network through a single router that performs no filtering.
- Machine vendors support their equipment by using a remote desktop tool installed on the engineering workstations. The tool accepts connections from the internet.

### Security operations and backup

- Kestrel has a Microsoft Sentinel workspace in West Europe. The security team has six members and no incident response experience.
- On-premises servers are backed up by third-party software to a network-attached storage (NAS) device that is joined to kestrel.local.
- The Azure virtual machines are backed up to a Recovery Services vault named RSV-Mfg.

---

## Problem Statements

Kestrel identifies the following issues:

- Eight months ago, attackers signed in to an engineering workstation at the Wrocław plant through the vendor remote desktop tool by using a reused password. The attackers moved to the IT network, obtained Domain Admin credentials from a file server, and encrypted the file servers, the ERP servers and the backup NAS. Wrocław production stopped for 11 days.
- The security team could not determine how the attackers obtained Domain Admin credentials. The investigation took five weeks.
- Kestrel does not know how many OT devices exist at each plant, or which of them have known vulnerabilities.
- An audit found that the local administrator password is identical on every laptop.
- Management cannot get a single report of missing updates across the on-premises servers and the Azure virtual machines.

---

## Requirements

### Ransomware resiliency requirements

Kestrel will structure its ransomware program by using Microsoft's guidance for protecting against human-operated ransomware.

If a major security incident occurs, Kestrel must be able to engage Microsoft experts to investigate the incident, determine how the attackers gained access, and help remove the attackers and recover the environment.

### OT requirements

Kestrel identifies the following requirements for the plants:

- Discover and inventory all OT devices at each plant, and identify vulnerabilities and threats against them.
- The monitoring solution must not require installing software on the PLCs, HMIs or SCADA servers, and must not send any traffic to the OT devices.
- Traffic between the IT network and the OT network at each plant must pass through a filtering point. Vendor remote access must not connect directly from the internet to devices on the OT network.

### Endpoint requirements

Kestrel identifies the following requirements for the office laptops:

- The local administrator password must be unique on each laptop and must change automatically. The password must also change automatically after a help desk technician uses it.
- Help desk technicians must retrieve local administrator passwords from the Microsoft Intune admin center.
- The solution for local administrator passwords must not require installing additional software on the laptops.
- Only trusted applications must be able to modify files in the users' Documents and Desktop folders.
- Malware that runs with local administrator rights must not be able to turn off Microsoft Defender Antivirus real-time protection.
- The laptops must report their compliance status to Intune so that Conditional Access can require a compliant device. Configuration Manager must continue to deploy line-of-business applications. Changes to the laptops must be minimized.

### Server requirements

Kestrel identifies the following requirements for the servers:

- Kestrel must use a single solution to assess and install operating system updates on Windows and Linux servers, both on-premises and in Azure, by using scheduled maintenance windows.
- The update solution must not require deploying new on-premises infrastructure.
- File integrity monitoring must be enabled for the MES and ERP servers, both on-premises and in Azure.
- Administrative ports on the Azure virtual machines must be opened only on request, for a limited time.
- Vulnerability assessment of servers must not require installing an additional scanning agent.
- Licensing costs must be minimized.

### Exposure requirements

The security team must identify the routes that attackers could use to reach the domain controllers and the ERP servers from internet-facing devices. The analysis must combine devices, identities and cloud resources, and must highlight the points where many routes meet.

---

## Questions

### Question 1

You are designing the ransomware program based on Microsoft's guidance for human-operated ransomware.

You need to assign each action to the phase it belongs to.

Which phase should you use for each action? To answer, drag the appropriate phases to the correct actions. Each phase may be used once, more than once, or not at all.

**Phases:** Prepare a recovery plan · Limit the scope of damage · Make it harder to get in

| Action | Phase |
| --- | --- |
| Store backup copies where accounts from kestrel.local cannot delete or encrypt them | ________ |
| Test the restore of AD DS and the ERP servers every quarter | ________ |
| Restrict Domain Admin sign-ins to domain controllers and privileged access workstations | ________ |
| Remove the internet-facing vendor remote desktop tool and require MFA for all vendor remote access | ________ |
| Enable attack surface reduction (ASR) rules on all Windows devices | ________ |

---

### Question 2

You need to recommend a solution to meet the OT requirements for discovery and monitoring.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Item | Options |
| --- | --- |
| Product | Microsoft Defender for IoT (OT network sensors) · Defender for Endpoint device discovery · Microsoft Defender for Servers Plan 2 · Azure IoT Hub with the Defender for IoT micro agent |
| Deployment | Connect a sensor to a SPAN port or network TAP on the OT switches at each plant · Install an agent on each PLC and HMI · Run active scans of the OT subnets from an onboarded Windows device · Route all OT traffic through Azure Firewall Premium |

---

### Question 3

You need to recommend a solution that meets the OT requirement for traffic between the IT and OT networks and for vendor remote access.

What should you recommend?

- A. Create network security groups (NSGs) that allow only the required ports between the IT and OT networks.
- B. Segment each plant by using the Purdue model: place a firewall between the IT and OT networks, create an industrial DMZ, and make vendors connect with MFA to a jump host in the DMZ.
- C. Deploy Defender for IoT sensors at each plant and configure alerts for unauthorized connections.
- D. Install Defender for Endpoint on the PLCs, HMIs and SCADA servers, and enable network protection.

---

### Question 4

You need to recommend a solution for the local administrator passwords. The solution must meet the endpoint requirements.

What should you recommend?

- A. Deploy legacy Microsoft LAPS by using Group Policy, and store the passwords in AD DS.
- B. Create a Windows LAPS policy in Intune that backs up the passwords to Microsoft Entra ID and resets the password after it is used.
- C. Create a Windows LAPS policy in Intune that backs up each password to both AD DS and Microsoft Entra ID.
- D. Use Microsoft Entra Privileged Identity Management (PIM) to make the KAdmin account eligible for activation.

---

### Question 5

You need to recommend controls for the office laptops that meet the endpoint requirements for files and for Microsoft Defender Antivirus.

Which two controls should you recommend? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

- A. Controlled folder access
- B. Smart App Control
- C. Network protection
- D. Tamper protection
- E. BitLocker Drive Encryption

---

### Question 6

You need to recommend a management approach for the office laptops. The solution must meet the endpoint requirements for compliance reporting.

What should you recommend?

- A. Configure tenant attach in Configuration Manager.
- B. Enable co-management and switch the compliance policies workload to Intune.
- C. Remove the Configuration Manager client and re-enrol the laptops in Intune by using Windows Autopilot.
- D. Deploy a cloud management gateway for Configuration Manager.

---

### Question 7

You need to recommend a solution to meet the server requirements for operating system updates.

What should you recommend?

- A. Extend WSUS to the Azure virtual machines, and keep using scripts for the Linux servers.
- B. Connect the on-premises servers to Azure Arc, and use Azure Update Manager with maintenance configurations.
- C. Use Update Management in Azure Automation with the Log Analytics agent.
- D. Use Configuration Manager software updates for all the servers.

---

### Question 8

You need to recommend a Defender for Cloud configuration that meets the server requirements for file integrity monitoring, administrative ports and vulnerability assessment.

What should you recommend? To answer, select the appropriate options in the answer area.

**Answer area**

| Item | Options |
| --- | --- |
| Plan | Defender for Servers Plan 1 · Defender for Servers Plan 2 · Defender CSPM only · Defender for Endpoint Plan 2 licences for the servers, without Defender for Cloud |
| How to include the on-premises servers | Connect them to Azure Arc, and enable the plan on the subscription that contains the Arc-enabled servers · Install the Log Analytics agent on each server · Add the VMware environment as a multicloud connector · Onboard them to Defender for Endpoint only |

---

### Question 9

For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

| Statement | Yes | No |
| --- | --- | --- |
| If Defender for Servers Plan 2 is enabled on the subscription that contains the Arc-enabled servers, Kestrel is not charged separately for Azure Update Manager on those servers. | ○ | ○ |
| The Microsoft 365 E5 licences of the office staff cover Defender for Endpoint on the on-premises Windows servers. | ○ | ○ |
| OT monitoring by Microsoft Defender for IoT at the four plants is included in the Microsoft 365 E5 licences. | ○ | ○ |

---

### Question 10

You need to recommend a solution to meet the exposure requirements.

What should you recommend?

- A. Attack path analysis in Defender CSPM
- B. Microsoft Security Exposure Management
- C. Lateral movement paths in Microsoft Defender for Identity
- D. Microsoft Secure Score

---

### Question 11

You need to recommend how Kestrel can meet the ransomware resiliency requirement for engaging Microsoft experts during a major incident.

What should you recommend?

- A. Microsoft Defender Experts for Hunting
- B. Microsoft Incident Response
- C. The Microsoft Security Response Center (MSRC)
- D. Microsoft FastTrack

---

**Answers:** [[Case Study 4 - Answer Key]]
