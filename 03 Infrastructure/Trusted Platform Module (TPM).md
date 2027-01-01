---
tags:
  - sc100
type: concept
domain:
  - infrastructure
aliases:
  - TPM
---
# Trusted Platform Module (TPM)

> [!IMPORTANT]
> - **A TPM is a small safe inside the computer** that keeps keys and start-up measurements away from the operating system.
> - **Secure Boot blocks** untrusted start-up code. **Measured Boot records** what started, so it can be checked later.
> - **BitLocker** uses it to unlock the disk only if the start-up wasn't changed.
> - **Exam trap:** having a TPM doesn't make a device **compliant**. Intune decides that. Credential Guard **doesn't require** a TPM.

## Purpose

The hardware root of trust that anchors device integrity attestation — the foundation Secure Boot, Measured Boot, BitLocker, Windows Hello for Business, and Credential Guard all build on, and the first link in the chain that ultimately produces the Conditional Access compliant-device signal.

---

## Why Architects Choose It

- Software-only attestation can be spoofed by a compromised OS reporting on itself; a TPM is a discrete (dTPM) or firmware-based (fTPM) component that stores keys and boot measurements outside the OS's reach, so a compromised OS can't lie about its own integrity.
- It strengthens Credential Guard, which uses Virtualization-Based Security (VBS) to isolate LSASS secrets even from a kernel-level compromise. Credential Guard **requires VBS and Secure Boot**; a TPM is **recommended, not required**, because it binds the keys to the hardware.
- TPM 2.0 is a baseline hardware requirement Microsoft ties directly into the current OS baseline (Windows 11) — architecturally, "no TPM" now means "can't run the current baseline," not just "reduced security posture."
- Feeds real signal into [[Zero Trust]]'s "verify explicitly" principle for the Endpoints pillar — a device-compliance check in [[Conditional Access]] is only as trustworthy as the attestation chain underneath it, and that chain starts at the TPM, not at the compliance policy itself.

---

## When to Use

- Any scenario requiring proof a device's boot chain wasn't tampered with before granting access — the hardware layer backing "Require compliant device" in [[Conditional Access]].
- Protecting BitLocker volume encryption keys — a TPM-backed key protector releases the key automatically only if boot measurements match expected values, with no PIN prompt on an untampered device, and refuses to release it silently if they don't.
- Enabling Windows Hello for Business — the private key for biometric/PIN sign-in is generated and sealed inside the TPM when one is present, never exportable from it.
- Enabling Credential Guard/VBS to isolate LSASS secrets from kernel-level malware — TPM-backed key protection gives this the strongest assurance level.

---

## When NOT to Use

- Treating TPM presence alone as "the device is secure" — TPM proves the boot chain wasn't tampered with; it says nothing about patch level, malware presence, or app-level risk, which still need Intune compliance policy and [[Microsoft Defender for Endpoint|Defender for Endpoint]].
- Assuming TPM state alone satisfies "Require compliant device" — Conditional Access checks the Intune compliance *policy result*, which takes attestation as one input alongside patch status, encryption, and antivirus health, not TPM by itself.
- Legacy/off-lease hardware without TPM 2.0 — compensating controls (MAM instead of full device trust, tighter network segmentation) are the fallback design, not a Zero Trust violation on their own; see [[Securing Server and Client Endpoints]].

---

## Architecture

```mermaid
flowchart TD
    TPM["TPM 2.0<br/>(dTPM chip or fTPM in firmware)"]

    TPM --> SB["Secure Boot<br/>(UEFI verifies signed bootloader<br/>before running it)"]
    SB --> TB["Trusted Boot<br/>(verifies signed OS loader/kernel<br/>before running them)"]
    TB --> MB["Measured Boot<br/>(hashes every boot component<br/>into TPM PCRs, regardless of trust)"]
    MB --> DHA["Device Health Attestation<br/>(Intune reads PCR measurements)"]
    DHA --> Compliance["Intune device compliance policy<br/>(+ patch, encryption, AV status)"]
    Compliance --> CA["Conditional Access:<br/>Compliant Device signal"]

    TPM --> BL["BitLocker TPM-backed key protector"]
    TPM --> WH["Windows Hello for Business<br/>(sealed private key)"]
    TPM --> VBS["Credential Guard / VBS<br/>(isolates LSASS secrets)"]
```

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Need to prove boot-chain integrity<br/>to Conditional Access?"] -->|Yes| A1["TPM 2.0 + Secure Boot + Measured Boot<br/>→ Device Health Attestation → Compliant Device"]
    Q1 -->|No| Q2["Protecting BitLocker keys from<br/>offline/cold-boot attacks?"]
    Q2 -->|Yes| A2["TPM-backed key protector,<br/>not password-only"]
    Q2 -->|No| Q3["Isolating credentials from a<br/>kernel-level compromise?"]
    Q3 -->|Yes| A3["Credential Guard / VBS<br/>(TPM-backed for strongest assurance)"]
    Q3 -->|No| Q4["Device lacks TPM 2.0?"]
    Q4 -->|Yes| A4["Compensating control: MAM or<br/>network segmentation, not full device trust"]
```

---

## Is a TPM Actually Required?

| Windows feature | TPM required? |
| --- | --- |
| Windows 11 | **Yes, TPM 2.0** |
| Measured Boot, Device Health Attestation | **Yes** (2.0 recommended) |
| Device Encryption (automatic) | **Yes, 2.0** |
| BitLocker | No, but recommended |
| Credential Guard | No, but recommended |
| Windows Hello for Business | No, but recommended |
| Windows Server | Optional, except Host Guardian Service scenarios |

- TPM 2.0 needs **native UEFI** mode, not legacy BIOS.
- Credential Guard is **on by default** from Windows 11 22H2 and Windows Server 2025 on eligible domain-joined devices that aren't domain controllers.

## Comparison

| Compare | Difference |
| --- | --- |
| Secure Boot vs. Trusted Boot vs. Measured Boot | Secure Boot: UEFI firmware verifies the bootloader's signature *before* running it — blocks unsigned/malicious bootloaders outright. Trusted Boot: continues the same verify-before-running model into the OS loader and kernel. Measured Boot: records a cryptographic hash of *every* boot component into TPM PCRs regardless of whether it was trusted or blocked, so a remote attester can later verify exactly what booted — detection/evidence, not gatekeeping. Three complementary stages, often conflated into one. |
| TPM-backed BitLocker vs. password-only BitLocker | TPM-backed releases the key automatically if boot measurements match — transparent to the user, and tamper-evident (a changed boot chain blocks release). Password-only requires manual entry every boot and verifies nothing about boot integrity — TPM adds tamper detection, not just convenience. |
| Device Health Attestation vs. Intune device compliance policy | Device Health Attestation is the narrow TPM/boot-integrity check itself. Device compliance is the broader Intune policy result that combines attestation with patch level, disk encryption, and antivirus status — attestation is one input into compliance, not the whole policy, and it's what actually feeds [[Conditional Access]]'s Compliant Device signal. |
| fTPM vs. dTPM | fTPM (firmware TPM, e.g., Intel PTT, AMD fTPM) runs inside CPU firmware — cheaper, no separate chip. dTPM (discrete TPM) is a physically separate, tamper-resistant chip — higher assurance against physical/hardware-level attacks. Both satisfy the TPM 2.0 requirement; dTPM is the higher-assurance choice for high-security scenarios. |

---

## AZ-500 Review

AZ-500 covers BitLocker and Windows Hello for Business at a configuration level (enabling them, setting policy) and basic Intune device compliance policy creation. It does not cover TPM's role as the underlying hardware root of trust, the Secure Boot/Trusted Boot/Measured Boot chain, or how attestation output specifically becomes the Conditional Access compliant-device signal — that architectural chain is new for SC-100.

---

## What's New for SC-100

- Treat TPM/Secure Boot/Measured Boot as the **foundation** of the device-compliance signal Conditional Access consumes — not an isolated device setting, but the first link in a chain that ends in an identity-layer access decision.
- Recognize TPM 2.0 as a hard baseline tied to current OS/device architecture decisions (Windows 11, Credential Guard/VBS), not an optional hardening add-on.
- Design the compensating-control path explicitly for devices that can't meet the TPM 2.0 baseline (older hardware, some IoT/OT) rather than treating device trust as binary pass/fail across an entire estate.

---

## Exam Tips

- "Prove a device's boot chain wasn't tampered with before granting access" → TPM + Secure Boot + Measured Boot feeding Device Health Attestation, not antivirus status alone.
- "BitLocker key should release automatically only if the device hasn't been tampered with" → TPM-backed key protector, not a password-only protector.
- "Isolate LSASS/credential material from a kernel-level compromise" → Credential Guard/VBS. A TPM makes it stronger but isn't a prerequisite.
- Don't treat "device has a TPM" as equivalent to "device is compliant" — compliance is the broader Intune policy result; TPM attestation is one input into it.

---

## Common Exam Confusion

- **Secure Boot vs. Trusted Boot vs. Measured Boot** — verify-before-running (twice, firmware then OS stage) vs. record-regardless-for-later-verification; full breakdown above.
- **TPM attestation vs. Intune device compliance policy** — one hardware signal vs. the aggregate policy result Conditional Access actually checks.
- **fTPM vs. dTPM** — firmware-based vs. discrete chip; both meet the TPM 2.0 baseline, different physical-attack assurance level.

---

## Keywords

- Trusted Platform Module (TPM), TPM 2.0
- Secure Boot, Trusted Boot, Measured Boot
- Platform Configuration Registers (PCRs)
- Device Health Attestation
- BitLocker TPM-backed key protector
- Windows Hello for Business (TPM-sealed key)
- Credential Guard, Virtualization-Based Security (VBS)
- fTPM vs. dTPM, hardware root of trust
- Conditional Access compliant device signal

---

## Related Services

- [[Azure Sphere]] — Pluton hardware root of trust in an IoT chip
- [[Securing Server and Client Endpoints]]
- [[Zero Trust]]
- [[Conditional Access]]
- [[Intune]]
- [[Identity and Access Management (IAM)]]
- [[Identity as the Security Perimeter]]
- [[Confidential Computing Enclaves]] — Trusted Launch (Secure Boot + vTPM) vs. confidential VMs/enclaves (memory encryption in use).
- [[IoT Device Authentication and Transport Security]]

---

## References

- [Trusted Platform Module technology overview](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/trusted-platform-module-overview) — Microsoft Learn
- [Secure the Windows boot process](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft Learn
- [Device Health Attestation](https://learn.microsoft.com/en-us/windows/security/hardware-security/how-hardware-based-root-of-trust-helps-protect-windows) — Microsoft Learn
- [BitLocker overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/) — Microsoft Learn
- [[Exam Objectives]]
- [TPM recommendations (which features need a TPM)](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/tpm-recommendations) — Microsoft Learn
- [Credential Guard overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/) — Microsoft Learn
