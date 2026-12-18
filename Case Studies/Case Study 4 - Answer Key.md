---
tags:
  - sc100
  - case-study
type: answer-key
domain:
  - best-practices
  - infrastructure
  - ops-identity-compliance
aliases:
  - CS4 Answers
---

# Case Study 4: Answer Key (Kestrel Precision Components)

Back to the case: [[Case Study 4 - Kestrel Precision Components]] · Method and score log: [[Case Studies]]

> [!TIP]
> - Every question shows **why the right answer is right** and, for each wrong option, **why it looks right** and **why it still fails**.
> - The "looks right" column is the important one. It is the reason you would pick it in the exam.

---

## Quick Answers

| Q | Answer | Points | Topic |
| --- | --- | --- | --- |
| 1 | Prepare · Prepare · Limit · Harder · Harder | 5 | Ransomware phases |
| 2 | Defender for IoT OT sensors · SPAN port or TAP | 2 | OT monitoring |
| 3 | **B** | 1 | OT segmentation (Purdue) |
| 4 | **B** | 1 | Windows LAPS |
| 5 | **A, D** | 2 | Endpoint ransomware controls |
| 6 | **B** | 1 | Co-management |
| 7 | **B** | 1 | Patch management |
| 8 | Servers Plan 2 · Azure Arc | 2 | Server protection |
| 9 | Yes · No · No | 3 | Licensing |
| 10 | **B** | 1 | Exposure management |
| 11 | **B** | 1 | Incident response |
| | **Total** | **20** | Pass mark for practice: **14/20 (70%)** |

---

## Question 1: Ransomware phases

**Answer:**

| Action | Phase |
| --- | --- |
| Backups that kestrel.local accounts can't delete or encrypt | **Prepare a recovery plan** |
| Quarterly restore tests of AD DS and ERP | **Prepare a recovery plan** |
| Domain Admins only on DCs and PAWs | **Limit the scope of damage** |
| Remove internet-facing remote tool, MFA for vendors | **Make it harder to get in** |
| ASR rules on Windows devices | **Make it harder to get in** |

**Decided by:** *"Microsoft's guidance for protecting against human-operated ransomware"* (the three phases, in this order: recover, limit, prevent).

**Why this mapping is correct**

- **Prepare a recovery plan** is about being able to recover **without paying**. Anything about backups (protecting them, testing them) is Phase 1. A backup you never tested is not a recovery plan.
- **Limit the scope of damage** is about **privileged access**. Ransomware at scale needs Domain Admin. Tiering admin accounts so they only sign in to Tier 0 stops credential theft from spreading.
- **Make it harder to get in** is about **entry points**: remote access, email, endpoints, patching. The vendor tool was the entry point. ASR rules block common entry techniques on devices.

**Why the tempting wrong mappings fail**

| Tempting mapping | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Backups → Limit the scope of damage | Protected backups "limit" how bad the attack gets | Microsoft puts backups in **Phase 1**. "Limit" is reserved for privileged access. |
| Domain Admin restriction → Make it harder to get in | It stops attackers "getting" admin access | The attacker is **already inside** at this point. Stopping escalation is "limit". |
| ASR rules → Limit the scope of damage | ASR also blocks credential theft from LSASS | Microsoft lists endpoint hardening under getting in. When torn, ask: *does it stop the first foothold?* |
| Vendor MFA → Limit the scope of damage | MFA is an identity control, and Phase 2 is about identity | It protects the **front door**, not admin accounts. |

**Reading lesson:** Phase order is **recover → limit → prevent**. Prevention comes last because Microsoft assumes the attacker will get in. This order is itself a common exam question.

**Revise:** [[Ransomware Resiliency and BCDR]] · [[MCRA Deck Cheat Sheet]] · [[Privileged Access Tier Models]] · [[Securing Active Directory Domain Services (AD DS)]] · [[Azure Backup]]

---

## Question 2: OT discovery and monitoring

**Answer:** **Microsoft Defender for IoT (OT network sensors)** · **SPAN port or network TAP on the OT switches at each plant**.

**Decided by:** *"must not require installing software on the PLCs, HMIs or SCADA servers, and must not send any traffic to the OT devices"* and *"industrial protocols, including PROFINET, Modbus TCP and EtherNet/IP"*.

**Why this is correct**

- Defender for IoT's OT sensor reads a **copy** of the traffic. Nothing is installed on the devices and nothing is sent to them, so a fragile PLC never notices.
- The sensor understands industrial protocols, so it can build an inventory (vendor, model, firmware) and match firmware to known vulnerabilities.
- One sensor per plant, on a SPAN (mirror) port or a TAP on the OT switches, sees that plant's traffic.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Defender for Endpoint device discovery | It discovers unmanaged devices on the network, and Kestrel already has it | It is built for **IT and enterprise IoT** devices. Standard discovery **actively probes** devices, which the requirement forbids and which can crash old PLCs. It doesn't decode PROFINET or Modbus. |
| Defender for Servers Plan 2 | Protects servers, and SCADA runs on a server | Needs an agent on the server. The vendor contract **prohibits** that. It also sees nothing on PLCs. |
| IoT Hub with the micro agent | Has "Defender for IoT" in the name | The micro agent is for **devices you build** that connect to IoT Hub. It's installed **on** the device. Wrong product family. |
| Agent on each PLC and HMI | Agents give the most detail | Breaks *"must not require installing software"* and the vendor contracts. |
| Active scans of OT subnets | Scans find everything | Breaks *"must not send any traffic"*. Active scans are the classic way to stop a production line. |
| Azure Firewall Premium | Has IDPS | It's an Azure firewall. Plant traffic doesn't flow through Azure, and IDPS is not an inventory tool. |

**Reading lesson:** *Can't install anything* + *can't send traffic* = **passive network sensor**. Two constraint phrases in one sentence ruled out five of the eight options.

**Revise:** [[OT and ICS Security]] · [[Securing Server and Client Endpoints]] · [[IoT Device Authentication and Transport Security]]

---

## Question 3: IT/OT segmentation and vendor access

**Answer: B.** Purdue model segmentation: a firewall between IT and OT, an industrial DMZ, and vendors connecting with MFA to a jump host in the DMZ.

**Decided by:** *"must pass through a filtering point"* and *"must not connect directly from the internet to devices on the OT network"*.

**Why B is correct**

- The Purdue model splits a plant into levels. The **industrial DMZ (Level 3.5)** sits between the IT network and the OT network. Nothing crosses from IT to OT directly.
- Vendors land on a **jump host in the DMZ** with MFA, and reach only their machines from there. This closes the exact path used in the Wrocław attack.
- This is enforcement. It stops the traffic, not only reports it.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. NSGs | NSGs are the standard Azure way to filter ports | NSGs filter **Azure** virtual network traffic. The plant networks are on-premises. Wrong control plane. |
| C. Defender for IoT alerts | It would see unauthorized connections | It **detects**. The requirement says traffic must **pass through a filtering point**. A sensor filters nothing. |
| D. Defender for Endpoint on OT devices | Network protection blocks bad connections | Installing software on PLCs, HMIs and SCADA servers is **prohibited**. PLCs can't run it anyway. |

**Reading lesson:** "Must pass through" and "must not connect" are **prevention** words. Any detection-only product is wrong before you read the rest of the option.

**Revise:** [[OT and ICS Security]] · [[Network Security Architecture]] · [[Network Security Group]]

---

## Question 4: Local administrator passwords

**Answer: B.** Windows LAPS policy in Intune, backed up to Microsoft Entra ID, with a reset after use.

**Decided by:** *"retrieve … from the Microsoft Intune admin center"*, *"change automatically after a help desk technician uses it"* and *"must not require installing additional software"*.

**Why B is correct**

- **Windows LAPS** is built into Windows 11. Nothing to install.
- Backing up to **Microsoft Entra ID** makes the password visible in the Intune and Entra admin centers.
- **Post-authentication actions** reset the password automatically after someone uses it.
- Each device gets its own random password, which ends the "same password everywhere" problem that lets attackers move from laptop to laptop.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Legacy Microsoft LAPS | It is "LAPS" and it fixes the shared password | Needs an **MSI installed** on every laptop. Stores in **AD DS only**, so not visible in Intune. No reset after use. Legacy LAPS is deprecated. |
| C. Back up to both AD DS and Entra ID | Two copies sounds safer, and the laptops are hybrid joined | **Not possible.** A hybrid-joined device backs up to **one** directory: Entra ID **or** AD DS. |
| D. PIM for KAdmin | PIM is the usual answer for "just-in-time admin" | PIM manages **Entra and Azure roles**. It can't touch a local account on a laptop. |

**Reading lesson:** "Both directories" looks like the safe, thorough answer. When an option says *both*, check whether the product can actually do both.

**Revise:** [[Windows LAPS]] · [[Intune]] · [[PIM]] · [[Securing Server and Client Endpoints]]

---

## Question 5: Protecting files and Defender Antivirus

**Answer: A and D.** Controlled folder access and tamper protection.

**Decided by:** *"Only trusted applications must be able to modify files in the users' Documents and Desktop folders"* and *"Malware that runs with local administrator rights must not be able to turn off … real-time protection"*.

**Why A and D are correct**

- **Controlled folder access** protects chosen folders (Documents and Desktop by default). Only apps that Microsoft or you trust can change files there. Ransomware running as an unknown process is blocked from encrypting them.
- **Tamper protection** locks Defender's security settings. Even a local administrator, or malware running as one, can't turn off real-time protection. Ransomware gangs routinely try to switch off antivirus first.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| B. Smart App Control | Blocks untrusted apps, so ransomware can't run | It decides which apps may **run** on the whole device. It doesn't protect chosen folders or Defender's settings. It's aimed at consumer devices; managed fleets use **App Control for Business**. |
| C. Network protection | A Defender ransomware-related feature | It blocks connections to **malicious domains**. It protects neither folders nor Defender's settings. |
| E. BitLocker | Encryption protects files | BitLocker protects data on a **stolen** disk. Ransomware runs as the signed-in user and sees the files decrypted. |

**Reading lesson:** Map each option to the **verb** in the requirement. *Modify files in folders* → controlled folder access. *Turn off protection* → tamper protection.

**Revise:** [[Microsoft Defender for Endpoint]] · [[Securing Server and Client Endpoints]] · [[App Control for Business and AppLocker]] · [[Ransomware Resiliency and BCDR]]

---

## Question 6: Compliance reporting from Configuration Manager laptops

**Answer: B.** Enable co-management and switch the compliance policies workload to Intune.

**Decided by:** *"must report their compliance status to Intune so that Conditional Access can require a compliant device"*, *"Configuration Manager must continue to deploy line-of-business applications"* and *"Changes to the laptops must be minimized"*.

**Why B is correct**

- **Co-management** lets Configuration Manager and Intune manage the same device. You move **workloads** one at a time with a slider.
- Moving **only** the compliance policies workload gives Intune the compliance state that Conditional Access reads. Apps stay with Configuration Manager.
- Nothing is wiped or reinstalled, so changes stay small.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Tenant attach | Puts Configuration Manager devices in the Intune admin center, and is the lightest change | Tenant attach gives **visibility and remote actions**. It doesn't make Intune the compliance authority, so Conditional Access can't use Intune compliance. |
| C. Remove the client and re-enrol with Autopilot | Gets you fully cloud-managed | Breaks *"Configuration Manager must continue to deploy line-of-business applications"* and *"minimized changes"*. |
| D. Cloud management gateway | Cloud plus Configuration Manager | It lets Configuration Manager manage laptops **over the internet**. It sends nothing to Intune. |

**Reading lesson:** *Tenant attach = see. Co-management = hand over a workload.* If Conditional Access needs Intune compliance, you need co-management at minimum.

**Revise:** [[Microsoft Configuration Manager]] · [[Intune]] · [[Conditional Access]]

---

## Question 7: One patching solution

**Answer: B.** Connect the on-premises servers to Azure Arc, and use Azure Update Manager with maintenance configurations.

**Decided by:** *"single solution … Windows and Linux servers, both on-premises and in Azure"*, *"scheduled maintenance windows"* and *"must not require deploying new on-premises infrastructure"*.

**Why B is correct**

- **Azure Update Manager** assesses and installs updates for Windows **and** Linux, with **maintenance configurations** as scheduled windows.
- **Azure Arc** makes the VMware servers appear as Azure resources. After that, Update Manager treats them like Azure VMs.
- Arc is a small agent on each server. No new servers or appliances on-premises.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Extend WSUS, scripts for Linux | WSUS already works for Windows | It's **two** solutions, not one, and WSUS doesn't do Linux. Also no single report. |
| C. Azure Automation Update Management | It was the Azure patching answer for years | **Retired** (31 August 2024) together with the Log Analytics agent. Update Manager replaced it. |
| D. Configuration Manager software updates | Kestrel already owns Configuration Manager | Configuration Manager **dropped Linux client support**, so it can't be the single solution. It also needs its own site servers and software update points. |

**Reading lesson:** "Retired" answers still appear in practice tests. If an option names **Automation Update Management**, **MMA** or **Log Analytics agent**, treat it as outdated.

**Revise:** [[Azure Update Manager]] · [[Security Updates and Patch Management]] · [[Azure Arc]] · [[WSUS]] · [[Microsoft Configuration Manager]]

---

## Question 8: Defender for Servers plan

**Answer:** **Defender for Servers Plan 2** · **Connect the on-premises servers to Azure Arc, and enable the plan on the subscription that contains them**.

**Decided by:** *"File integrity monitoring"*, *"opened only on request, for a limited time"* (JIT) and *"must not require installing an additional scanning agent"* (agentless scanning).

**Why this is correct**

- **Plan 2** is the plan that adds **file integrity monitoring**, **just-in-time VM access** and **agentless vulnerability scanning**. All three requirements point to it.
- Defender for Cloud protects on-premises servers once they are **Arc-enabled**. The plan is enabled on the subscription where the Arc resources live.
- *"Licensing costs must be minimized"* doesn't make Plan 1 correct. Cost only decides between options that **both** meet the requirements.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Plan 1 | Already enabled, and cheaper | No FIM, no JIT, no agentless scanning. Fails three requirements. |
| Defender CSPM only | Has agentless scanning | CSPM is **posture**. No FIM, no JIT, no server threat protection. |
| Defender for Endpoint P2 for servers, no Defender for Cloud | EDR on servers | FIM and JIT are **Defender for Cloud** features. |
| Log Analytics agent | Used to be how you onboarded servers | **Retired** (August 2024). Defender for Servers no longer depends on it. |
| VMware as a multicloud connector | Connectors exist for other clouds | Connectors are for **AWS, GCP** and DevOps platforms. On-premises machines come in through **Arc**. |
| Defender for Endpoint only | Kestrel already uses Defender for Endpoint | Gives EDR, but none of the Defender for Cloud features. |

**Reading lesson:** "Minimize cost" is a **tiebreaker**, not a requirement that beats the others. First remove every option that misses a requirement, then pick the cheapest of what's left.

**Revise:** [[Cloud Workload Protection (CWPP)]] · [[Microsoft Defender for Cloud]] · [[Azure Arc]] · [[Microsoft 365 Licensing]]

---

## Question 9: Licensing

**Answer:** **Yes** · **No** · **No**.

| Statement | Answer | Why |
| --- | --- | --- |
| Plan 2 covers Update Manager on Arc servers | **Yes** | Update Manager is free for Azure VMs. For **Arc-enabled** servers it is charged per server, **unless Defender for Servers Plan 2** is enabled on the subscription. |
| E5 covers Defender for Endpoint on servers | **No** | E5 licenses **users** and their devices. Servers need **Defender for Servers** (or Defender for Endpoint for Servers). |
| E5 includes Defender for IoT OT monitoring | **No** | E5 covers **enterprise IoT** (printers, cameras, VoIP phones) through Defender for Endpoint. **OT** monitoring needs **site licences**, sized by the number of devices per site. |

**Why each "No" is a trap**

- Statement 2 looks true because E5 is "everything Defender". Servers are never covered by user licences. This is the same trap as "E5 covers Defender for Cloud": it doesn't.
- Statement 3 looks true because E5 **does** include part of Defender for IoT (enterprise IoT). The exam relies on you not knowing where E5 stops.

**Reading lesson:** "Has E5, needs to buy anything?" Ask: **is the thing a user, a server, an Azure resource, or a plant?** E5 covers only users and their devices.

**Revise:** [[Microsoft 365 Licensing]] · [[OT and ICS Security]] · [[Azure Update Manager]] · [[Cloud Workload Protection (CWPP)]]

---

## Question 10: Attack routes to critical assets

**Answer: B.** Microsoft Security Exposure Management.

**Decided by:** *"combine devices, identities and cloud resources"* and *"highlight the points where many routes meet"* (choke points).

**Why B is correct**

- Exposure Management builds one **exposure graph** from Defender for Endpoint, Defender for Identity, Defender for Cloud and others.
- You mark the domain controllers and ERP servers as **critical assets**. It then shows **attack paths** to them and **choke points**: the single nodes many paths pass through.
- It covers on-premises **and** cloud in the same graph.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Defender CSPM attack path analysis | It literally has "attack path" in the name | Covers **cloud resources** only (Azure, AWS, GCP). The domain controllers and most ERP servers are on-premises. |
| C. Defender for Identity lateral movement paths | Shows how attackers reach sensitive accounts | **Identity only.** No devices from the internet, no cloud. It answers "which accounts expose admins", not the full route. |
| D. Secure Score | Shows what to fix | A list of configuration recommendations. **No routes, no choke points.** |

**Reading lesson:** "Attack path" appears in three products. The **scope words** decide: *cloud only* → Defender CSPM; *identity only* → Defender for Identity; *devices + identities + cloud* → Exposure Management.

**Revise:** [[Microsoft Security Exposure Management]] · [[Microsoft Defender for Identity]] · [[CSPM and CWPP]] · [[Secure Score Mechanics]]

---

## Question 11: Microsoft experts during a major incident

**Answer: B.** Microsoft Incident Response.

**Decided by:** *"investigate the incident, determine how the attackers gained access, and help remove the attackers and recover the environment"* and *"no incident response experience"*.

**Why B is correct**

- Microsoft Incident Response (formerly **DART**) is Microsoft's team for **major compromises**: investigation, root cause, removing the attacker and recovering control (compromise recovery).
- Its published ransomware approach is: **assess the situation → identify the business apps to restore → run compromise recovery**. That is exactly what Kestrel lacked in Wrocław.
- Agreeing terms in advance (proactive services) means the team can start quickly when an incident happens.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Defender Experts for Hunting | Microsoft experts, Defender branding | A **proactive threat-hunting** service. It finds threats and notifies you. It doesn't run your investigation and recovery. |
| C. MSRC | "Response Center" sounds like incident response | MSRC handles **vulnerabilities in Microsoft products**. It doesn't respond to a customer breach. |
| D. FastTrack | Microsoft engineers help you | FastTrack helps you **deploy** Microsoft 365. It is not an incident response service. |

**Reading lesson:** *Customer breached → Microsoft Incident Response. Microsoft product bug → MSRC.* The verbs "investigate, remove, recover" point to incident response.

**Revise:** [[Microsoft Incident Response (DART)]] · [[Security Operations]] · [[Ransomware Resiliency and BCDR]]

---

## Signal vs. Noise

**Sentences that decided answers**

| Section | Sentence (shortened) | Question |
| --- | --- | --- |
| Identity | Office staff E5, production F3 | 9 |
| Endpoints | **Hybrid joined**, Configuration Manager, no co-management | 4, 6 |
| Endpoints | Same KAdmin password everywhere | 4 |
| Servers | **On-prem VMware, not connected to Azure** | 7, 8, 9 |
| Servers | Defender for Servers **Plan 1** | 8 |
| OT | **Industrial protocols** | 2 |
| OT | **Vendor contracts prohibit third-party software** | 2, 3 |
| OT | Router performs no filtering, remote tool open to the internet | 1, 3 |
| Problems | Backup NAS joined to the domain was encrypted | 1 |
| Problems | Couldn't find how Domain Admin was obtained, five-week investigation | 11 |
| Requirements | *Must not send any traffic* | 2 |
| Requirements | *Retrieve from the Intune admin center* · *no additional software* | 4 |
| Requirements | *Modify files in Documents* · *turn off real-time protection* | 5 |
| Requirements | *Continue to deploy line-of-business apps* | 6 |
| Requirements | *FIM* · *opened only on request* · *no additional scanning agent* | 8 |
| Requirements | *Devices, identities and cloud* · *points where many routes meet* | 10 |

**Noise**

- Product line (hydraulic components) and plant locations
- NIS2 (it explains why they care; no question used it)
- The 480 kiosk PCs and F3 licences (a real exam might ask about shared device mode or Defender for Endpoint coverage)
- Firmware no longer updated (supports Q2's vulnerability detection, doesn't decide it)
- RSV-Mfg (no backup vault question this time; see [[Case Study 1 - Halcyon Freight]])
- Sentinel in West Europe

---

## Related

- [[Case Studies]] · [[Case Study 1 - Halcyon Freight]] (backup vault and privileged access) · [[Case Study 5 - Lindqvist Retail Group]]
- [[Study Plan]] · [[Architecture Decisions]] · [[Microsoft 365 Licensing]]
