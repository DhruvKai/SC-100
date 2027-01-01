---
tags:
  - sc100
type: concept
domain:
  - infrastructure
aliases:
  - App Control for Business
  - Windows Defender Application Control
  - WDAC
  - AppLocker
  - Application control
---

# App Control for Business and AppLocker

> [!IMPORTANT]
> - Both are **allowlists**: only approved programs and scripts may run.
> - **App Control for Business = modern, stronger, whole device.** It's the default choice.
> - **AppLocker = older.** Choose it for **rules per user** or **old Windows versions**.
> - **Exam trap:** the stronger tool isn't always right. "Different rules for different users on one shared device" → **AppLocker**.

## Purpose

Two Windows application-allowlisting mechanisms — App Control for Business (formerly WDAC) and AppLocker — and which one a mitigation requirement actually maps to, a recurring "match the requirement to the control" exam pattern, often framed as mitigating VDI/shared-device risk.

---

## Scenario Cheat Sheet: App Control vs. AppLocker vs. Either

Microsoft's default: **use App Control whenever you can.** AppLocker still gets security fixes but **no new features**.

### Pick by requirement

| Scenario wording in the question | Answer | Deciding detail |
| --- | --- | --- |
| Block **.ps1 / .vbs / .js** scripts | **Either** | Both enforce these three script types |
| Block **.bat / .cmd** batch files | **AppLocker** | App Control's script list is only .ps1/.vbs/.js |
| Block **.exe / .com / .msi / .dll / .appx** | **Either** | Both cover these (DLL rules are optional in AppLocker) |
| Block or allow **drivers (.sys)** / **kernel-mode** code | **App Control** | AppLocker has no kernel-mode policies |
| Allow only **reputable / known-good** apps without writing every rule | **App Control** | Intelligent Security Graph (reputation-based intelligence) |
| Automatically trust apps **deployed by Intune / ConfigMgr** | **App Control** | **Managed Installer**: AppLocker has none |
| **Different rules for different users/groups** on one shared PC / VDI host | **AppLocker** | App Control policies are **device-wide** |
| **Windows 8 / 8.1 / Server 2012** (pre-Win10 devices) | **AppLocker** | App Control needs Windows 10 / Server 2016+ |
| **Mixed** old and new Windows with **the same** policy | **AppLocker** | Learn's first "AppLocker is best when" bullet |
| Need a **security boundary** Microsoft services as one | **App Control** | AppLocker is user-mode only |
| **Multiple policies** side by side (base + supplemental) | **App Control** | Win10 1903+; AppLocker has a single policy |
| Per-app rules / COM object allowlisting / AppId tagging | **App Control** | Not available in AppLocker |
| **Path rules with exclusions** | **AppLocker** | App Control path rules don't support exclusions |
| Strongest posture **and** per-user restrictions on shared devices | **Both together** | Enforce App Control as the baseline, then add AppLocker per-user rules to fine-tune (Learn best practice) |

### Pick by management tool ("which tools can manage it?")

| Tool | App Control for Business | AppLocker |
| --- | --- | --- |
| [[Intune]] | ✅ **Built-in** policies **or** custom | ✅ **Custom only** (OMA-URI / AppLocker CSP) |
| Configuration Manager | ✅ Limited built-in **or** custom (software distribution) | ✅ Custom only (software distribution) |
| Group Policy | ✅ | ✅ (on older Windows: Enterprise/Server editions only) |
| PowerShell / script | ✅ (no cmdlets on Home, but policies still apply) | ✅ |

- Exam answer for "**which tools** can deploy app control policies": **Intune, Configuration Manager, Group Policy, PowerShell**. All four work for **both**.
- The difference: only App Control has **built-in** (template) policies in Intune/ConfigMgr. AppLocker is **custom-policy only** there.
- AppLocker via **MDM** works on all editions. Via **GPO** on older Windows, only Enterprise/Server.

### Not either of these

| Requirement | Use instead |
| --- | --- |
| Stop data leaking out of corporate **mobile** apps (BYOD) | Intune **app protection policies** (MAM) — [[Intune]] |
| Detect malicious **behaviour** in apps that are allowed to run | [[Microsoft Defender for Endpoint]] (EDR) |
| Block risky script/Office/email **behaviours** (e.g. Office spawning child processes, obfuscated scripts) without allowlisting | **Attack surface reduction rules** — [[Microsoft Defender for Endpoint]] |
| Block **SaaS / cloud apps** (shadow IT) | [[SaaS Application Discovery and Control\|Defender for Cloud Apps]] — "App Control" there means **Conditional Access App Control**, not Windows App Control |
| Temporary **admin elevation** for one app | Endpoint Privilege Management — [[Intune]] |

---

## Why Architects Choose It

- Both control *which code is allowed to execute*, but they enforce at different scopes and trust models — picking the wrong one either under-protects (AppLocker's kernel-mode gaps) or over-restricts (App Control for Business's system-wide, no-per-user policy).
- App Control for Business runs partly in **kernel mode**, making it a genuine security boundary Microsoft will service as one — AppLocker is **user-mode only**, so it's a management/compliance convenience, not a hardened security boundary. Architecturally this is the same "trust boundary vs. convenience control" distinction that runs through [[Trusted Platform Module (TPM)]] (hardware root of trust vs. software attestation).
- Shared/VDI devices raise a specific requirement AppLocker uniquely answers: **per-user** application restriction on the same machine — App Control for Business policies are system-wide and can't differentiate users on a shared endpoint.
- Reputation-based allowlisting (via the Intelligent Security Graph) is an App Control for Business-only capability — it lets "allow only reputable apps" scale without hand-maintaining a rule list, which AppLocker cannot do.

---

## When to Use

- Allowing only apps with a known-good reputation to run, without manually authoring every rule — **App Control for Business**, using Microsoft's Intelligent Security Graph (ISG) to classify known-good/known-bad/unknown.
- Hardening VDI/shared-session hosts as a kernel-mode-enforced security boundary — **App Control for Business**.
- Managing application execution on **Windows 8/8.1** or Windows Server 2012/2012 R2 and earlier — **AppLocker** (App Control for Business requires Windows 10/Server 2016 or later).
- Blocking risky script types (`.ps1`, `.vbs`, `.js`) from running — **either** AppLocker or App Control for Business; both support script rules.
- Restricting which specific apps an individual signed-in user can launch on a shared device, while leaving other users on the same machine unaffected — **AppLocker** (per-user/per-group rule scoping).

---

## When NOT to Use

- App Control for Business on legacy OS versions below Windows 10 / Server 2016 — not supported; fall back to AppLocker.
- AppLocker where a genuine kernel-enforced security boundary is required — it's user-mode only and explicitly not treated by Microsoft as a security boundary the same way App Control for Business is.
- App Control for Business when the requirement is per-user differentiation on a shared device — its policies apply system-wide to all users of that device, not scoped per signed-in user.
- Either tool as a substitute for endpoint detection/response — application control prevents *unauthorized* execution; it doesn't detect malicious behavior in *allowed* apps (that's Defender for Endpoint, see [[Securing Server and Client Endpoints]]).

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Requirement: allow only reputable apps<br/>(ISG-based, no manual rule authoring)?"] -->|Yes| ACB["App Control for Business"]
    Q1 -->|No| Q2["Target OS is Windows 8/8.1<br/>or Server 2012/2012 R2?"]
    Q2 -->|Yes| AL["AppLocker — App Control for Business<br/>needs Win10/Server 2016+"]
    Q2 -->|No| Q3["Need per-user app restriction<br/>on a shared/VDI device?"]
    Q3 -->|Yes| AL2["AppLocker — per-user/group scoping"]
    Q3 -->|No| Q4["Blocking script execution<br/>(.ps1/.vbs/.js)?"]
    Q4 -->|Yes| Either["Either — both support script rules"]
    Q4 -->|No, need kernel-mode enforced boundary| ACB2["App Control for Business"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| **App Control for Business vs. AppLocker** | App Control for Business (formerly WDAC): kernel-mode enforcement, a genuine security boundary, Windows 10/Server 2016+ only, policies apply system-wide (no per-user scoping), supports Intelligent Security Graph reputation-based rules. AppLocker: user-mode only (not a hardened security boundary), works back to Windows 8/Server 2012, supports per-user/per-group rule scoping — the answer whenever a requirement needs to differentiate users on the same shared device. |
| **Reputable-apps allowlisting vs. explicit rule authoring** | App Control for Business can defer to Microsoft's Intelligent Security Graph to classify unknown apps by reputation instead of the admin hand-writing every allow rule — AppLocker has no equivalent; every AppLocker rule is explicitly authored. |
| **Application control vs. EDR (Defender for Endpoint)** | Application control (App Control for Business/AppLocker) prevents unauthorized code from running at all. EDR detects and responds to malicious behavior in code that *was* allowed to run. Complementary layers, not substitutes — see [[Securing Server and Client Endpoints]]. |
| **App Control for Business vs. Intune app protection policies (APP)** | Different problem entirely — App Control for Business governs *which Windows executables/scripts are allowed to run on the OS*; Intune APP governs *corporate data handling inside specific mobile apps* (MAM). A VDI/Windows-execution-control scenario points here; a BYOD mobile-data scenario points to [[Securing Server and Client Endpoints\|Intune MAM]]. |

---

## AZ-500 Review

AZ-500 does not cover App Control for Business or AppLocker — Windows application allowlisting sits outside its Azure-resource-centric scope. Both are new territory for SC-100, typically surfacing in VDI/shared-device or endpoint-hardening mitigation scenarios.

---

## What's New for SC-100

- Map a stated mitigation requirement (reputable-apps-only, legacy-OS support, script blocking, per-user restriction) directly onto App Control for Business vs. AppLocker vs. "either" — this is tested as a multi-row matching exercise, not a single pick-one question.
- Know the **kernel-mode vs. user-mode** distinction as the reason App Control for Business is Microsoft's recommended modern control and AppLocker is the legacy/compatibility fallback.
- Recognize VDI risk-mitigation scenarios (shared session hosts, multiple users per machine) as the context where AppLocker's per-user scoping becomes the differentiator over App Control for Business, despite App Control for Business otherwise being the "stronger" control.

---

## Exam Tips

- "Allow only reputable apps to run" → **App Control for Business** (Intelligent Security Graph) — the clearest single-answer signal for this control.
- "Manage apps on Windows 8/8.1 or older Server" → **AppLocker** — App Control for Business's OS floor is Windows 10/Server 2016.
- "Block .ps1, .vbs, .js scripts" → **either AppLocker or App Control for Business** — don't over-select just one when the explanation confirms both qualify.
- "Block **.bat / .cmd**" → **AppLocker** only. "Block **drivers / .sys**" → **App Control** only.
- "Which tools can manage it?" → Intune, Configuration Manager, Group Policy, PowerShell, **for both**. Built-in Intune/ConfigMgr policies exist only for App Control.
- "Trust everything Intune/ConfigMgr deploys" → **Managed Installer** → App Control.
- "Control which apps a specific user can use, on a device shared by multiple users" → **AppLocker** — the per-user/per-group scoping is the deciding detail; App Control for Business policies are system-wide and can't do this.
- Don't default to App Control for Business as "always the better answer" — it's stronger as a boundary, but the per-user requirement and legacy-OS requirement both point to AppLocker specifically.

---

## Common Exam Confusion

- **App Control for Business vs. AppLocker (general)** — kernel-mode security boundary, modern OS only, system-wide policy vs. user-mode convenience control, legacy OS support, per-user scoping. See Comparison table.
- **"Stronger control" vs. "correct control for this requirement"** — App Control for Business is architecturally stronger, but AppLocker is still the *correct* answer whenever the requirement is per-user differentiation or legacy OS support — strength and fit aren't the same axis.
- **Application control vs. Intune MAM/app protection policies** — OS-level execution control vs. mobile app data protection; different device types, different problems, see Comparison table.
- **Application control vs. EDR** — prevention of execution vs. detection/response after execution is allowed; see Comparison table.

---

## Keywords

- App Control for Business, Windows Defender Application Control (WDAC)
- AppLocker
- Kernel-mode vs. user-mode enforcement
- Intelligent Security Graph (ISG), reputable apps
- Per-user / per-group rule scoping (shared devices, VDI)
- Script rules: .ps1, .vbs, .js (both) · .bat, .cmd (AppLocker only) · .sys drivers (App Control only)
- Managed Installer, multiple policies, base/supplemental policy
- Intune OMA-URI / AppLocker CSP, Configuration Manager, Group Policy
- Windows 10/Server 2016+ (App Control for Business) vs. Windows 8/Server 2012+ (AppLocker)
- VDI risk mitigation

---

## Related Services

- [[Securing Server and Client Endpoints]]
- [[Intune]]
- [[Microsoft Defender for Endpoint]]
- [[SaaS Application Discovery and Control]]
- [[Trusted Platform Module (TPM)]]
- [[Microsoft Defender]]
- [[Conditional Access]]
- [[Container and Kubernetes Security]]
- [[Identity Protection]]

---

## References

- [Authorize reputable apps with the Intelligent Security Graph (ISG)](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/use-appcontrol-with-intelligent-security-graph) — Microsoft Learn
- [Requirements to use AppLocker](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/windows-defender-application-control/applocker/requirements-to-use-applocker) — Microsoft Learn
- [App Control for Business and AppLocker overview](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol) — Microsoft Learn
- [App Control and AppLocker feature availability](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/feature-availability) — Microsoft Learn (source of the file-type and management-tool tables)
- [Understand App Control for Business policy design decisions](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/understand-appcontrol-policy-design-decisions) — Microsoft Learn
