---
tags:
  - sc100
type: concept
domain:
  - infrastructure
aliases:
  - Android Enterprise management
  - Android work profile
  - Android device administrator
  - Managed Google Play
  - COPE
  - COBO
  - COSU
---
# Android Enterprise

> [!IMPORTANT]
> - **[[Intune]] is the tool. Android Enterprise is Google's management mode that Intune uses.** They aren't competitors.
> - **Personal phone → work profile.** Company phone for work only → **fully managed**. Work and personal → **COPE**. Kiosk → **dedicated**.
> - On other platforms the same job is done by **Apple Business Manager** (iOS) and **Autopilot** (Windows).
> - **Exam trap:** no enrollment allowed → **app protection policies**, not a work profile. **Device administrator** is old and always wrong.

## Purpose

The Google management framework Intune connects to (through **managed Google Play**) to enroll, configure and deploy apps to Android devices, with a separate enrollment profile per ownership model.

---

## Cheat Sheet: Which Android Option?

| Scenario | Android Enterprise option | Old nickname | What gets managed |
| --- | --- | --- | --- |
| **Employee's own phone** (BYOD) | **Personally owned devices with a work profile** | BYOD work profile | Only the **work profile**. Personal side untouched. |
| **Company phone, personal use allowed** | **Corporate-owned devices with a work profile** | **COPE** | Work profile + some device-level controls |
| **Company phone, work only, one user** | **Fully managed** | **COBO** | Whole device |
| **Kiosk, scanner, signage, shared single-purpose device** | **Dedicated** | **COSU** | Whole device, locked to specific apps |
| **No Google services** (e.g. AR/VR headsets, some rugged devices) | **AOSP**: corporate-owned **user-associated** or **userless** | — | Whole device, without Google Mobile Services |
| **BYOD, user refuses enrollment**, protect only corporate data in apps | **No enrollment**: Intune **app protection policies** (MAM) | MAM-WE | Only data inside managed apps ([[Securing Server and Client Endpoints]]) |

```
Is it Android?
├─ Personal device
│    ├─ OK to enroll a work profile?        → Personally owned WORK PROFILE
│    └─ No enrollment at all                → APP PROTECTION POLICIES (MAM-WE)
└─ Corporate device
     ├─ Personal use allowed                → COPE (corporate-owned work profile)
     ├─ Work only, one user                 → FULLY MANAGED
     ├─ Kiosk / single purpose / shared     → DEDICATED
     └─ No Google Mobile Services           → AOSP
```

### Corporate enrollment methods (device must be factory reset)

| Method | When |
| --- | --- |
| **QR code** | Microsoft's recommendation for most scenarios |
| **Zero-touch** | Bought from an **authorized zero-touch reseller**. Enrolls automatically when switched on (bulk). |
| **Knox Mobile Enrollment** | **Samsung** devices in bulk |
| **NFC** / **token** (`afw#setup`) | Manual alternatives. Neither supported for COPE on Android 11. |

---

## The Wrong Answer: Android Device Administrator

- **Device administrator (DA)** is the **legacy** Android management API. Learn says it is **superseded by Android Enterprise**.
- DA management is **deprecated and no longer available for devices with Google Mobile Services (GMS)**.
- **In an exam, "Android device administrator" is the distractor. "Android Enterprise" is the answer.**

---

## Why architects choose it

- **Privacy-preserving BYOD:** the work profile splits work and personal data, so IT can wipe only work data and never sees personal apps.
- **One framework for every ownership model**, from BYOD to kiosks.
- Apps are delivered through **managed Google Play**, with no sideloading.
- Device compliance from Android Enterprise enrollment feeds [[Conditional Access]] (require a compliant device).

## When to use

- Any Android device managed by [[Intune]].
- BYOD Android where the user accepts a work profile.
- Corporate Android fleets, kiosks and frontline devices.

## When NOT to use

- **BYOD where users won't enroll anything** → app protection policies only (MAM without enrollment).
- iOS/iPadOS → Apple Business Manager / Automated Device Enrollment, or user enrollment.
- Windows → Autopilot / Entra join.
- New deployments on **device administrator**: deprecated.

---

## Exam Tips

- **"Manage Android devices with Intune"** → **Android Enterprise**. Setup prerequisite: **connect Intune to a managed Google Play account**.
- **BYOD + separate work and personal data** → **work profile**.
- **Kiosk / single-purpose** → **dedicated device**.
- **Corporate, work-only** → **fully managed**.
- **Corporate + personal use** → **COPE**.
- **Device administrator** = legacy, wrong answer.
- **Data protection without device enrollment** → app protection policies, not Android Enterprise.

## AZ-500 overlap

AZ-500 covers Intune compliance policies and Conditional Access "require compliant device". Assumed known.

## What's new in SC-100

- Matching the **ownership model** (BYOD / COPE / COBO / dedicated) to the management option as part of an endpoint security design.
- Choosing **enrollment (work profile)** vs. **MAM without enrollment** for BYOD, a privacy vs. control trade-off.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Intune vs. Android Enterprise** | Not competitors. Intune = the MDM/MAM service. Android Enterprise = Google's management framework Intune uses for Android. |
| **Android Enterprise vs. device administrator** | Modern framework vs. legacy, deprecated API. Always pick Android Enterprise. |
| **Work profile vs. fully managed** | Work profile manages only a container (BYOD or COPE). Fully managed controls the whole device (corporate, work only). |
| **Fully managed vs. dedicated** | Fully managed = one user's work phone. Dedicated = kiosk or shared single-purpose device. |
| **Work profile (enrolled) vs. app protection policies (unenrolled)** | Work profile enrolls the device and manages a container. MAM protects data inside apps with no enrollment. |
| **Android Enterprise vs. Apple Business Manager vs. Autopilot** | Same role, different OS: Android vs. iOS/macOS vs. Windows. |

## Keywords

- Android Enterprise, managed Google Play
- Personally owned work profile, BYOD
- Corporate-owned work profile (COPE), fully managed (COBO), dedicated (COSU), kiosk
- AOSP, userless, user-associated, no Google Mobile Services
- Zero-touch enrollment, QR code, Knox Mobile Enrollment, `afw#setup`
- Android device administrator (legacy, deprecated)
- App protection policies, MAM without enrollment

---

## Related Services

- [[Intune]]: the MDM that uses Android Enterprise
- [[Securing Server and Client Endpoints]]: MDM vs. MAM decisions
- [[Conditional Access]]: require a compliant device or an app protection policy
- [[SCEP Certificate Infrastructure]]: certificate deployment to Android Enterprise devices
- [[Zero Trust]]: device health as an access signal
- [[Global Secure Access]]: the GSA client runs on Android too

## References

- [Android platform guide: Intune](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/deployment-guide-platform-android) — Microsoft Learn (read 2026-11-30)
- [Corporate-owned Android enrollment methods](https://learn.microsoft.com/en-us/intune/device-enrollment/android/ref-corporate-methods) — Microsoft Learn
- [App protection policies](https://learn.microsoft.com/en-us/intune/app-management/protection/create-policy) — Microsoft Learn
