---
tags:
  - sc100
type: service
domain:
  - infrastructure
aliases:
  - Microsoft Azure Sphere
  - Seven properties of highly secured devices
  - Guardian module
---

# Azure Sphere

> [!IMPORTANT]
> - **Azure Sphere = an IoT chip that is secure from the inside out**: a microcontroller with a hardware security core (**Pluton**), a locked-down OS, and a Microsoft cloud service that **authenticates** the device and **pushes security updates** for years.
> - **It's retiring.** The service ends on **31 July 2031**. The **MT3620** chip reaches end of life on **31 July 2026** (last orders). **Don't choose it for new designs.**
> - **Why still know it:** older exam questions use it as the answer for "build a **new** IoT device that's secure by design", and its **seven properties of highly secured devices** are still the checklist for judging any IoT device.
> - **Builds a secure device ≠ monitors devices.** Monitoring OT/IoT networks is **[[OT and ICS Security|Defender for IoT]]**.
> - **Exam trap:** "**Monitor** devices on the plant network" → **Defender for IoT**, never Sphere.

> [!TIP]
> **Memory hook: Sphere = "a safe built into the chip, with Microsoft holding the update key."** Defender for IoT = "the CCTV watching the factory network."

## Purpose

A Microsoft platform (chip + OS + cloud security service) for building internet-connected microcontroller devices that meet the seven properties of highly secured devices, now on a retirement path.

---

## The Three Parts

| Part | What it does |
| --- | --- |
| **Azure Sphere MCU** (MediaTek **MT3620**) | Microcontroller with the **Pluton** security subsystem: hardware root of trust, keys never leave the chip |
| **Azure Sphere OS** | Hardened Linux-based OS; apps run in **isolated compartments** |
| **Azure Sphere Security Service** | Cloud service: **certificate-based device attestation** (every boot), **over-the-air OS and app updates**, **failure reporting** |

The device uses its Sphere-issued certificate to authenticate to [[IoT Device Authentication and Transport Security|IoT Hub / DPS]].

**Guardian module pattern (brownfield):** an existing machine that can't be made secure connects **through** a Sphere device. The Sphere device is the only thing on the network, and the old machine never touches the internet directly.

---

## The Seven Properties of Highly Secured Devices

Microsoft's checklist. **Still valid when evaluating any IoT hardware**, Sphere or not.

| # | Property | In one line |
| --- | --- | --- |
| 1 | **Hardware-based root of trust** | Keys and identity protected by hardware that can't be copied (TPM, Pluton, HSM) |
| 2 | **Defense in depth** | Several layers, so one failure doesn't expose everything |
| 3 | **Small trusted computing base** | As little code as possible has full privileges |
| 4 | **Dynamic compartments** | Apps and components isolated from each other |
| 5 | **Certificate-based authentication** | Certificates, not passwords or shared keys |
| 6 | **Failure reporting** | The device reports crashes and attacks to the cloud |
| 7 | **Renewable security** | It keeps receiving security updates for its whole life |

> [!TIP]
> **Mnemonic: "Hard Defense Stays Dynamic, Certified, Reported, Renewed."** (Hardware root, Defense in depth, Small TCB, Dynamic compartments, Certificates, Reporting, Renewable.)

---

## Why Architects Chose It

- **Security by design** for new, low-cost devices without in-house embedded security expertise.
- Microsoft handled **OS patching** and **attestation**, so fleets didn't go unpatched.
- **Guardian module** let old OT/legacy machines connect safely.

## When to Use

- **Existing** Sphere fleets: keep them updated, migrate to **Azure Sphere (Integrated)** before the **legacy service interface** retires (27 Sept 2027), and plan a full replacement before **31 July 2031**.
- Exam answer for older scenarios: "**design a new microcontroller-based IoT device** with hardware root of trust and guaranteed updates."

## When NOT to Use

- **New designs** from 2026 on. Pick hardware with comparable certification instead (Microsoft points to **PSA / SESIP Level 3+** certified silicon).
- **Monitoring** existing OT/IoT networks for threats → [[OT and ICS Security|Defender for IoT]].
- **Gateways and edge compute** → [[Azure IoT Edge]] (device runtime) or [[Azure Stack|Azure Stack Edge]] (server appliance).
- **Authenticating** a device you already have → X.509 / TPM attestation with DPS ([[IoT Device Authentication and Transport Security]]).

---

## Exam Tips

- "**New** IoT microcontroller device, hardware root of trust, Microsoft-managed security updates" → **Azure Sphere** (older questions). For new designs today, think **certified secure silicon + X.509/TPM + DPS**.
- "**Detect** threats on an OT/ICS network without agents" → **Defender for IoT**, not Sphere.
- "Connect a **legacy** machine without exposing it" → Sphere **guardian module** (older answer) or a gateway such as **IoT Edge** / network segmentation.
- "Which properties should an IoT device meet?" → the **seven properties** (hardware root of trust, certificate auth, renewable security…).

---

## AZ-500 Overlap

Not in AZ-500. AZ-500 covers IoT Hub and Defender for IoT basics at most.

## What's New in SC-100

- IoT/OT security is in the outline as **specifying security requirements for IoT devices and OT**. Sphere's seven properties are a ready-made requirements list.
- Know the **retirement**: an answer recommending a retiring platform for a **new** design is a trap in up-to-date questions.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Azure Sphere vs. [[OT and ICS Security\|Defender for IoT]]** | Builds a **secure device** vs. **monitors** devices and OT networks for threats (agentless, passive) |
| **Azure Sphere vs. [[Azure IoT Edge]]** | Secure **microcontroller** platform vs. **container runtime** on a gateway or bigger device |
| **Azure Sphere vs. [[Trusted Platform Module (TPM)\|TPM]]** | Whole platform (chip + OS + update service) vs. **one** hardware root-of-trust component |
| **Azure Sphere vs. [[Azure Stack\|Azure Stack Edge]]** | Tiny device chip vs. server appliance at the edge |
| **Guardian module vs. IoT Edge gateway** | Sphere device shielding one legacy machine vs. a gateway translating protocols for many devices |

---

## Keywords

- Azure Sphere, MT3620, Pluton, microcontroller (MCU)
- Seven properties of highly secured devices, hardware root of trust, renewable security
- Device attestation, certificate-based authentication, OTA updates, failure reporting
- Guardian module, brownfield devices
- Retirement 31 July 2031, PSA / SESIP certified silicon

---

## Related Services

- [[IoT Device Authentication and Transport Security]]
- [[OT and ICS Security]]
- [[Azure IoT Edge]]
- [[Trusted Platform Module (TPM)]]
- [[Securing Server and Client Endpoints]]
- [[Azure Stack]]
- [[Zero Trust]]

---

## References

- [Retirement: Azure Sphere will be retired on July 31, 2031 (AZ557123)](https://mc.merill.net/message/AZ557123) — Azure Updates notice
- [Azure Sphere is retiring in 2031: what you need to know](https://techcommunity.microsoft.com/blog/iotblog/azure-sphere-is-retiring-in-2031---what-you-need-to-know/4504225) — Microsoft Tech Community
- [What's new in Azure Sphere](https://learn.microsoft.com/en-us/azure-sphere/product-overview/whats-new) — Microsoft Learn
- [Retirement of the Azure Sphere legacy service interface (27 Sept 2027)](https://mc.merill.net/message/AZ-azure-sphere-legacy-interface-retirement) — Azure Updates notice
- [[Exam Objectives]]
