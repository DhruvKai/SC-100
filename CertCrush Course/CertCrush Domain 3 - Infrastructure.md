---
tags:
  - sc100
type: concept
domain:
  - infrastructure
---

# CertCrush Domain 3 - Infrastructure

> [!IMPORTANT]
> - **First ask what you're allowed to touch.** No agent on a PaaS host. No patch on a 20-year-old controller.
> - **Defender for Cloud is three things:** free posture, paid posture (Defender CSPM), and workload protection plans.
> - **Fix the choke point first.** One fix that breaks many attack paths beats ten separate fixes.
> - **Factory (OT): safety first.** Look without touching. Nobody stops a machine without the site manager.
> - **Exam trap:** a **private endpoint without private DNS** looks finished, but apps still use the public address.

## Purpose

The useful extras from the video's six lessons on infrastructure, in short.

**In full, with examples:** [[CertCrush Infrastructure 1 - Posture and Attack Paths]] · [[CertCrush Infrastructure 2 - Servers and Endpoints]] · [[CertCrush Infrastructure 3 - Factories and IoT]] · [[CertCrush Infrastructure 4 - Service Models, Containers and AI]] · [[CertCrush Infrastructure 5 - Network Review]]

---

## The Service Model Removes Options

| Model | You control | Answers that are impossible |
| --- | --- | --- |
| **IaaS** | The OS and up | — |
| **PaaS** | App, data, identity, network settings | Installing an agent, patching the OS |
| **SaaS** | Data, identity, settings | Network rules inside it, WAF in front of it |
| **OT device** | Mostly the network around it | Agents, active scans, quick reboots |

Cross these out before you compare anything. → [[Shared Responsibility Model]]

---

## Posture: Condition or Event?

| Need | Use |
| --- | --- |
| List of weak settings, secure score | **Foundational CSPM** (free) |
| **Attack paths**, agentless scanning, risk ranking, CIEM | **Defender CSPM** (paid) |
| Alert when something **bad is happening** | A **workload plan** (Servers, Storage, SQL, Containers) |
| Internet-facing things **nobody knew about** | [[External Attack Surface Management (EASM)\|EASM]] |

- **Pick plans with a reason.** Turning on all of them is the wrong option when cost is in the story.
- **Connect AWS at the organization level**, so new accounts join by themselves.
- **EASM needs someone to sort the findings.** Without an owner it's only a longer list (course advice).
- **Reducing the attack surface means removing things**, not guarding them.

→ [[Microsoft Defender for Cloud]], [[CSPM and CWPP]]

---

## Endpoints and Servers

Choose in this order (course advice): **who owns the device → who manages it → which product.**

| Device | Control |
| --- | --- |
| Company laptop | Intune compliance + Conditional Access |
| **Personal phone** | Intune **app protection** (protects the app, not the phone) |
| Server on-premises or in another cloud | [[Azure Arc]] + Defender for Servers |
| Same local admin password everywhere | [[Windows LAPS]] |

- **Intune marks the device. Conditional Access blocks it.** You need both.
- **A baseline drifts.** Set it once and check it always.

→ [[Securing Server and Client Endpoints]]

---

## Factories and OT

| Office IT | Factory OT |
| --- | --- |
| Secrecy comes first | **Safety → keeps running → correct data → secrecy** |
| Patch this month | Patch at the next planned shutdown |
| Install an agent | **Passive sensor**, no agent |
| Devices check who is asking | Old protocols **trust everyone** |

**Order:** list what's there, passively → separate the networks → control vendor access → watch for alerts.

**Vendor access:** a **jump host in the buffer zone (level 3.5)**, time-limited, approved and recorded. Never a permanent VPN to the machines.

**During an incident (course advice):** agree three lists before anything happens.

| List | Example | Who decides |
| --- | --- | --- |
| Already approved | Block the vendor connection | SOC |
| Needs a yes | Cut the link between office and factory | SOC + site manager |
| **Never alone** | Anything that touches a controller (level 1) | **Site manager** |

→ [[OT and ICS Security]]

---

## Life of an IoT Device

```mermaid
flowchart LR
    A["Buy"] --> B["Set up"] --> C["Run"] --> D["Update"] --> E["Retire"]
```

| Stage | Ask for |
| --- | --- |
| **Buy** | Support end date, signed firmware, SBOM, a security contact |
| **Set up** | **Its own** identity for each device, never one shared key |
| **Run** | Monitor, and separate its network |
| **Update** | Small group first, then the rest, with a way back |
| **Retire** | **Revoke the identity → wipe the keys → throw it away** (course advice) |

**Hook:** *"Lock it out, wipe it, bin it."* A device in the bin with a working identity can still connect.

→ [[IoT Device Authentication and Transport Security]]

---

## Containers: Five Places

| Place | Control |
| --- | --- |
| **Build** | Scan the image, trusted base image |
| **Registry** | Private access, scan again, signed images |
| **Admission** | Azure Policy refuses bad images |
| **Running** | Defender for Containers |
| **Nodes** | Patch, harden |

**AKS in four words:** who gets in (Entra + RBAC), what pods can reach in Azure (**workload identity**), which pods talk (**network policy**), and the nodes (hardening). → [[Container and Kubernetes Security]]

**AI services:** if only one control is allowed, **identity beats network**. A private endpoint with a shared key still has a shared key.

---

## Reviewing a Network Design

Ask four questions (course advice):

1. Which **verb**? Filter, inspect, connect privately, or hide?
2. Which **paths cross a trust boundary**? Include traffic going **out**.
3. If one machine is taken over, **what can it reach**?
4. Is this really an **identity** problem?

| Traffic | Control |
| --- | --- |
| **Servers** going out | [[Azure Firewall]] |
| **Users** going out | [[Global Secure Access\|Entra Internet Access]] |
| Users to **one private app** | [[Global Secure Access\|Entra Private Access]] |
| Web traffic in, **one region** | Application Gateway + WAF |
| Web traffic in, **worldwide** | Front Door + WAF |
| App to Azure service, private | Private endpoint **+ private DNS zone** |

→ [[Evaluating Network Security and SSE Solutions]], [[Front Door and Application Gateway]]

---

## Exam Tips

- "Which one do we fix first?" → **attack path, choke point**. Not the highest CVSS score.
- "We can't install anything" → agentless scanning, or Defender for IoT sensors in a factory.
- "A contractor needs one app" → Private Access, not VPN.
- "Branches send all web traffic through head office" → Internet Access.

---

## Related

- [[CertCrush Course]]
- [[Answering Design Questions]]
- [[CertCrush Domain 2 - Operations, Identity and Compliance]]
- [[CertCrush Domain 4 - Applications and Data]]
- [[Infrastructure Topics]]
- [[Cloud Workload Protection (CWPP)]]

## References

- [CertCrush, Domain 3](https://www.youtube.com/watch?v=QphWoHyxTbU&t=14623s): YouTube
- [Private endpoint DNS](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns): Microsoft Learn
- [Cloud security posture management](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management): Microsoft Learn
- [Security best practices for IoT solutions](https://learn.microsoft.com/en-us/azure/iot/iot-overview-security): Microsoft Learn
