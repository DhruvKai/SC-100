---
tags:
  - sc100
type: concept
domain:
  - infrastructure
---

# CertCrush Infrastructure 2 - Servers and Endpoints

> [!IMPORTANT]
> - **Ask who owns the device before you name a product.** Ours → manage the device. Theirs → protect only the work apps.
> - **Same local admin password everywhere → [[Windows LAPS]].** MFA, EDR and Conditional Access are good, but don't fix it.
> - **Baseline = the settings we agreed. Drift = they changed.** Without a check, a baseline is only a document.
> - **Hardening gives the attacker less to use. EDR sees them use it.** You need both.
> - **Exam trap:** full enrollment for a **personal phone** or a **contractor's laptop**. It works, but it isn't your device.

## Purpose

The video's lesson on servers and endpoints in full: how to write the requirements, and how to choose between four good products.

---

## Six Questions Before Any Product

Write these down first. Then the product choice is easy.

| # | Question | Example of a requirement |
| --- | --- | --- |
| 1 | **Who** signs in, and how? | Admins only from admin workstations |
| 2 | **What does it talk to?** | No management port open to the internet |
| 3 | **What runs on it?** | Only approved apps, unused roles removed |
| 4 | **What can we see?** | Logs in one place, EDR on |
| 5 | **How does it stay patched?** | Monthly window, with an owner for exceptions |
| 6 | **How do we know it's still true?** | A standard, and a check for drift |

**Hook:** *"Who, where, what, see, patch, prove."*

**Question 6 is the one people forget.** A server was perfect when it was built. Eighteen months and one midnight repair later, is it still?

---

## One Standard, Different Tools

Every machine needs hardening, patches, logs and detection. **How** you deliver them depends on the machine.

| Machine | Settings come from | Detection |
| --- | --- | --- |
| Windows laptop, ours | **[[Intune]]** | Defender for Endpoint |
| Windows Server in a domain | **Group Policy** | Defender for Servers |
| Server on-premises or in AWS | **[[Azure Arc]]** + Azure Policy **machine configuration** | Defender for Servers, through Arc |
| Linux server | Machine configuration, or the tool you already use | Defender for Servers |
| Mac, ours | **Intune** | Defender for Endpoint |
| Factory controller | **None.** Treat it as OT | [[CertCrush Infrastructure 3 - Factories and IoT\|A passive sensor]] |

- **Winning answer:** one standard, and one control plane for each family: **Arc and Policy for servers, Intune for clients**.
- **Losing answer:** four different standards, or a spreadsheet for Linux.

> [!NOTE]
> The video says Intune can manage Windows Server. Be careful: servers **don't enroll in Intune** like laptops. Intune can send **Defender security settings** to them through Defender for Endpoint. For the server's own settings, think **Group Policy or machine configuration**.

---

## Who Owns It Decides

| Device | What you may do | Control |
| --- | --- | --- |
| **Ours** | Everything: encryption, PIN rules, full wipe | Intune **enrollment** + compliance + Conditional Access |
| **Employee's own phone** | Protect the **work apps** only | Intune **app protection** |
| **Contractor's laptop** | Nothing on the device itself | Guest account, Conditional Access, work in the **browser** or a **virtual desktop** |

**What app protection does:** a PIN for the app, no copying into private apps, no saving to private storage, and a wipe of **work data only**.

**Words that decide:** "their own phones", "can't require enrollment", "bring your own" → **app protection**.

**Story:** A consultancy has 300 company laptops. Staff read mail on their own phones. 40 contractors use laptops from their own employers.

| Group | Answer | Why not full enrollment? |
| --- | --- | --- |
| 300 laptops | Enroll, baseline, compliance | It **is** the answer here |
| Private phones | App protection | The firm doesn't own them, and staff will refuse |
| 40 contractors | Guest accounts, MFA, browser-only or virtual desktop access | Another company already manages them |

**One set of Conditional Access rules ties it together:**
- The most sensitive apps → only a **compliant device**
- Mail and chat → a compliant device **or** a protected app

> [!NOTE]
> For the contractors, the video says "app protection". On Windows that mainly means a protected **Microsoft Edge** on **personal** PCs. For a laptop another company manages, plan **browser access with session controls** or a virtual desktop.

→ [[Conditional Access]], [[SaaS Application Discovery and Control]]

---

## Antivirus, EDR and Hardening

Two builders park their vans in the street. One has a great alarm. The other is **empty every night**. The empty one isn't better guarded. There's just nothing to steal.

| | **Antivirus** | **EDR** | **Hardening** |
| --- | --- | --- | --- |
| Does | Stops known bad files | Watches behaviour, can **isolate** a device | Removes what an attacker could use |
| Weak against | A stolen password plus Windows' own tools | Somebody must respond | It can't see anything |
| Examples | Microsoft Defender Antivirus | **[[Microsoft Defender for Endpoint]]** | ASR rules, no old protocols, disk encryption, unused features removed |

- **Antivirus only** → not enough.
- **Detection only** → you accept an attack you could have stopped.
- **Attack surface reduction (ASR) rules** block typical tricks: Office starting another program, or stealing passwords from memory (LSASS). **Audit first, then block.**
- On servers, Defender for Endpoint comes with **Defender for Servers**.

---

## Baselines and Drift

A baseline is like one lock standard for 40 houses. Same quality of lock, but **each house has its own key**.

**Use Microsoft's published baseline. Don't write your own.** A new Windows version brings dozens of new settings. Who will review them when the author has left?

**What a good answer contains:**

1. A **published** baseline
2. **Delivery** with the right tool
3. A **check** that it's still true
4. A scope that includes **future** machines
5. **Exceptions** written down, with a reason and an owner

**Why settings drift:** someone turns one off to find a fault, an installer loosens it, or a machine is restored from an old image. Like tyre pressure, it was right once. Measure it again.

| Machine | Who checks? | What happens then? |
| --- | --- | --- |
| Client | Intune compliance | Conditional Access can **block** it |
| Server | Machine configuration | Shown in Azure Policy and Defender for Cloud, and can be **corrected** |

**Two typical wrong options:** "write our own standard" and "set it once in the image".

---

## The Shared Password

**Story:** 4,000 computers were built from one image, all with the same local admin password. An attacker reads it from one laptop. What fixes this?

| Option | Verdict | Why |
| --- | --- | --- |
| MFA for all users | ❌ | The local account doesn't use Entra sign-in |
| EDR on all machines | ❌ | You can watch the attacker walk, but the doors are open |
| Conditional Access with compliant devices | ❌ | Protects cloud apps, not sign-in from one PC to the next |
| A new password for all 4,000 | ❌ | Still **one** password |
| **[[Windows LAPS]]** | ✅ | A **different** password on each machine, changed automatically |

**What LAPS gives you**

- The stolen password opens **one** machine, not 4,000.
- Only people with the right role can read a password. In Entra ID, each read is in the audit log.
- Nobody keeps it in a spreadsheet.

| Device is | Password is stored in |
| --- | --- |
| Joined to **Entra ID** | Entra ID |
| Joined to **AD** | AD |
| Hybrid joined | **One** of the two, your choice |

**LAPS isn't privileged access.** LAPS closes the way from PC to PC through **local** accounts. [[PIM]] and [[Privileged Access Tier Models|admin tiers]] protect **directory** admins. A full design has both.

---

## Words → Answer

| You read | You think |
| --- | --- |
| "Prove that servers still match the standard" | Machine configuration, drift |
| "Servers in our datacentre need Azure's rules" | Azure Arc |
| "Staff refuse to enroll their phones" | App protection |
| "Block devices that don't meet our rules" | Intune **marks** them, Conditional Access **blocks** them |
| "Attackers moved with a local account" | Windows LAPS |
| "Only approved programs may run" | [[App Control for Business and AppLocker\|App Control for Business]] |
| "Isolate an infected laptop" | Defender for Endpoint |

---

## Test Yourself

1. Linux servers in AWS must follow the same settings policy as Azure VMs. How?
2. A perfect server image was built last year. What's missing?
3. An employee loses a private phone with work mail on it. What can you wipe?
4. Intune says a laptop isn't compliant, but the user still opens SharePoint. Why?
5. LAPS is running everywhere. A domain admin signs in to a normal PC. What's the risk?

<details>
<summary><b>Show answers</b></summary>

1. **Azure Arc**, then Azure Policy **machine configuration**.
2. A **drift check**, and a way to correct it.
3. **Only the work data**, with app protection.
4. There's no **Conditional Access** policy that asks for a compliant device.
5. The **domain admin's** sign-in can be stolen there. LAPS doesn't cover it. Use admin tiers and admin workstations.

</details>

---

## Related

- [[CertCrush Domain 3 - Infrastructure]] — the short version
- [[CertCrush Infrastructure 1 - Posture and Attack Paths]]
- [[CertCrush Infrastructure 3 - Factories and IoT]]
- [[Securing Server and Client Endpoints]]
- [[Windows LAPS]]
- [[Intune]]
- [[Azure Arc]]
- [[CertCrush Course]]

## References

- [CertCrush: servers, endpoints and LAPS](https://www.youtube.com/watch?v=QphWoHyxTbU&t=17260s): YouTube
- [Windows LAPS overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview): Microsoft Learn
- [Machine configuration](https://learn.microsoft.com/en-us/azure/governance/machine-configuration/overview): Microsoft Learn
- [Defender for Endpoint security settings management](https://learn.microsoft.com/en-us/intune/intune-service/protect/mde-security-integration): Microsoft Learn
- [App protection for Windows](https://learn.microsoft.com/en-us/intune/intune-service/apps/protect-mam-windows): Microsoft Learn
