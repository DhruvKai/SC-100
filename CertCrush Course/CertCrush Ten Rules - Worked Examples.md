---
tags:
  - sc100
type: concept
aliases:
  - Ten rules in full
---

# CertCrush Ten Rules - Worked Examples

> [!IMPORTANT]
> - **Rules 1–9 are for when the story says nothing. When the story speaks, rule 10 wins.**
> - **Order of use:** rule 10 removes options → rule 5 finds the area → rules 1, 2, 3 pick the winner → rules 4, 7, 9 check it.
> - **Ask of every option:** what is still switched on when nobody is working?
> - **Written down isn't enforced.** A standard says what you want. A policy makes it happen.
> - **Exam trap:** two options name the **same product**. One says "permanent" or "subscription", the other says "eligible" or "resource group". The smaller one wins.

## Purpose

The ten rules from [[Answering Design Questions]], each with a reason, an example and the moment it stops working. The rules are **course advice**. The examples are original and aren't exam questions.

---

## How the Rules Fit Together

```mermaid
flowchart TD
    A["Restate the need<br/>in one sentence"] --> B["Rule 10<br/>Does it break a limit?"]
    B -->|Yes| X["Remove it"]
    B -->|No| C["Rule 5<br/>Identity, data, network,<br/>endpoint or operations?"]
    C --> D["Rules 1, 2, 3<br/>Least access, managed,<br/>built-in"]
    D --> E["Rules 4, 7, 9<br/>Enforced, right scope,<br/>proof and owner"]
```

Rules **6** and **8** aren't a step. Use rule 6 when the verb is prevent or detect, and rule 8 when the story has a repeated task.

---

## Rule 1: Less Standing Access Wins

**Why:** standing access is access that's there all the time, used or not. An attacker can use it at 3 a.m. Wrong options are often a good design with **one limit loosened**.

| Looser (loses) | Tighter (wins) |
| --- | --- |
| Permanent role | **Eligible** role |
| No end date | Ends after two hours |
| People approve themselves | Someone else approves |
| Subscription | Resource group |
| Contributor | A narrow role for the one task |
| Password in a config file | Managed identity with one role |

**Example:** An engineer restarts production VMs about twice a month.

- "Use [[PIM]] to give Virtual Machine Contributor on the subscription, **active**" ❌
- "Use [[PIM]] to make them **eligible** on the resource group, two hours, with approval" ✅

Both say PIM. Only the second leaves nothing switched on.

**Not only people.** A pipeline with a stored secret has standing access. A storage account open to the internet has standing exposure.

**It stops when:** the story gives a reason, such as emergency access accounts, which must always work ([[Conditional Access Design and Deployment]]).

---

## Rule 2: Managed Beats Self-Hosted

**Why:** somebody must patch, watch, renew certificates and fix it on a Friday afternoon. That person only exists if the story says so.

| Self-hosted | Managed |
| --- | --- |
| Keys on a file server | [[Key Vault]] |
| SQL Server on a VM you patch | Azure SQL Database |
| Firewall VM you rebuild for updates | [[Azure Firewall]] |

**Example:** "A small operations team and a growing number of apps" is a quiet sentence that removes everything they'd have to run.

**It stops when** the story has:
- a feature the managed service doesn't have
- a law, contract or regulator that names something else
- something already paid for that does the job

> [!WARNING]
> The video says "we need an HSM" can make self-hosting right. Usually it doesn't. Key Vault **Premium** and **Managed HSM** are managed **and** use HSMs. Self-host only if the story rules those out too.

---

## Rule 3: Built-In Beats Bolt-On

**Why:** fewer parts that can break, it keeps working when the source changes, and there's no code for you to own.

| Bolt-on | Built-in |
| --- | --- |
| Custom log forwarder | Sentinel data connector |
| Extra access proxy in front of a modern app | [[Conditional Access]] |
| Nightly script that emails a list of bad settings | [[Azure Policy]] |
| Marketplace agent with its own console | Defender for Cloud plan |

**Example:** A company wants alerts on unusual access to its Key Vaults. A script that reads the logs each hour works. **Defender for Key Vault** does it with one setting, and alerts go to the same place as the others. → built-in.

**It stops when** there's a real gap: no connector exists for that source, or the platform lacks the control. Then bolt-on is right, and **naming the gap is part of the answer**.

---

## Rule 4: Enforcing Beats Documenting

**Why:** a standard depends on people remembering it. The next resource is created by someone who never read it.

**Example:** "**Ensure** no storage account is open to the public, now or later."

| Option | Today | In six months |
| --- | --- | --- |
| Fix each account and write a standard | ✅ Safe | ❌ New accounts are open |
| Train the developers | 🟡 Maybe | ❌ New developers |
| **Policy with Deny at the management group** | ✅ Safe | ✅ Still safe |

**Know which one really blocks:**

| Policy effect | What it does |
| --- | --- |
| **Audit** | Reports. Blocks nothing |
| **Deny** | **Stops** the bad resource from being created or changed |
| **DeployIfNotExists**, Modify | **Fixes** it. Old resources need a **remediation task** |

**It stops when** the question only asks to report or assess.

→ [[Azure Policy]], [[Azure Policy Scope]]

---

## Rule 5: Identity Before Network

**Why:** identity decides **who may do what**. A network limits **how far** someone gets after something goes wrong.

**Example:** Contractors need one internal app and nothing else.

- Restated: "These **people** reach this **one app**."
- People and an app → **identity**. Entra ID, Conditional Access and [[Global Secure Access|Private Access]].
- Network segments still help, as the second layer.

**Location is a weak signal.** "They're in the office network, so let them in" checks the wrong thing. **Verify explicitly** means looking at the user, the device and the risk, now.

**It stops when** the requirement uses network words: routes, segments, inspecting traffic, movement between subnets.

---

## Rule 6: Prevent Before Detect

**Why:** stopping something beats hearing about it. But **assume breach** says prevention will fail one day. So a full design has both, plus recovery.

| Detect only | Prevent |
| --- | --- |
| Alert on old sign-in protocols | **Block** them with Conditional Access |
| Report on unused admin rights | **Remove** them |
| Alert when a secret is pushed to GitHub | **Push protection** stops it |

- **A detection nobody reads is half a control.** Say who looks at it and what happens next.
- **Protect recovery early.** If the attacker can delete the backups, the other controls are decoration.

**It stops when** the verb is **detect, alert or investigate**.

---

## Rule 7: As High as Needed, No Higher

**Why:** new resources inherit what's assigned above them. It keeps working after the person who set it up has left.

| Need | Scope |
| --- | --- |
| "All current and **future** subscriptions" | **Management group** |
| "Everything in this project" | Resource group |
| "All sales staff" | A **group**, not single users |

**The opposite mistake:** one team needs a strict rule, and someone assigns it at the **root**. Now it breaks apps that have nothing to do with it.

**For data the same idea is: find and classify first.** A control can't protect the right files if nothing says which files matter. → [[Data Classification and Protection]]

**Before you assign, look at what's underneath.** Start with **audit** to see what would break.

---

## Rule 8: Automate What Repeats

**Why:** people are bad at doing the same thing 500 times. A SOC spends much of its day on tasks that never change.

| Automate fully | Ask a person first |
| --- | --- |
| Add details to an incident | Isolate a device in a **hospital ward** |
| Open a ticket and assign it | Stop a **production line** |
| Remove access when someone leaves | Turn off an account the whole company depends on |

**The test:** is the decision **always the same**? Automate it. Does it **depend on the situation**? Add an approval.

**Example:** Phishing reports take the SOC three hours a day. "A playbook adds details and closes clear cases, and a person approves blocking a partner's domain" beats both "hire two analysts" and "block everything automatically".

**The typical wrong option** automates something big with **no approval**.

→ [[Playbooks and Automation Rules]]

---

## Rule 9: Proof and an Owner

**Why:** a control without proof is only an intention.

| Control | Proof | Without an owner… |
| --- | --- | --- |
| Access review | Finished review with decisions | A report nobody opens |
| Posture recommendation | Fixed, or an exemption with an end date | It's still there next year |
| [[External Attack Surface Management (EASM)\|EASM]] | Findings sorted and closed | Only noise |
| Azure Policy | Compliance state | Exemptions pile up |

**A full answer names three things:** the control, the owner, and the proof. Add **how often** it's checked again.

**Tie-breaker:** if an auditor is in the story, choose the option that leaves proof behind.

---

## Rule 10: The Story Beats the Rules

**Why:** money, staff, time and law are part of the problem. A design that ignores them can't be built.

| The story says | So this loses, even if it's "better" |
| --- | --- |
| No new licences this year | The Premium feature |
| Four people in operations | The custom solution |
| On-premises AD stays for two years | Moving everyone to cloud only |
| The regulator names a product | The managed alternative |

**Example, where rule 10 beats rule 1:** The company owns Entra ID **P1** and can't buy more this year. Admin access must be tighter.

- **PIM** is the best answer by rule 1, but it needs **P2** ❌
- What they can do with P1: separate admin accounts, fewer admins, narrower roles, and Conditional Access that demands phishing-resistant MFA ✅

---

## Full Walk-Through

**Story:** A hospital group has 40 clinics and an IT team of five. Lab machines can't be changed. Doctors use one old internal web app from home through a VPN. The board wants less risk from home access **this year**, with **as little to run as possible**. They own Microsoft 365 E5 and can add a small licence.

**Options**

- **A.** Replace the VPN with a bigger one that checks every packet
- **B.** Entra Private Access for the app, with Conditional Access that asks for MFA and a compliant device
- **C.** Rebuild the app for the cloud and retire the VPN
- **D.** Put a reverse proxy on two VMs, and write the sign-in code yourselves

| Step | Thinking | Left |
| --- | --- | --- |
| **1. Restate** | "Doctors at home reach **one app** safely, and five people can run it" | A B C D |
| **2. Strike** (rule 10) | C can't be done this year. D is more to run | A B |
| **3. Check** (rule 5) | Doctors, home, one app → **identity** | B is ahead |
| **4. Compare** (rules 1, 2, 3) | A still opens the network. B opens one app, is managed, and uses Conditional Access they own | **B** |
| **5. Confirm** (rules 4, 7, 9) | Conditional Access enforces it, for a group of doctors, and sign-in logs are the proof | **B** ✅ |

**What was noise:** the lab machines. They'd matter in a different question, about the factory-style network. → [[OT and ICS Security]]

---

## Test Yourself

Which rule decides?

1. A nightly script emails a list of VMs without backup. Or a policy sets up backup by itself.
2. An access package with a yearly review. Or the same package with no review. An auditor is coming.
3. A strict encryption policy at the root. Or at the management group for the finance subscriptions. Only finance needs it.
4. A Conditional Access policy for "trusted locations only". Or one for a compliant device and low risk.
5. The best product for the job. Or the one they already own, which meets the need. The budget is fixed.

<details>
<summary><b>Show answers</b></summary>

1. **Rule 4** (and 3). The policy fixes it. The script only tells you.
2. **Rule 9.** The review leaves proof.
3. **Rule 7.** As high as needed, no higher → the finance management group.
4. **Rule 5.** Location is a weak signal → device and risk.
5. **Rule 10.** The budget is part of the problem → the one they own.

</details>

---

## Related

- [[CertCrush Ten Traps - Worked Examples]] — the mistakes these rules prevent
- [[Answering Design Questions]] — the short version
- [[CertCrush Cheat Sheet]]
- [[CertCrush Course]]
- [[Architecture Decisions]]
- [[Zero Trust]]

## References

- [CertCrush: 10 design rules](https://www.youtube.com/watch?v=QphWoHyxTbU&t=30952s): YouTube
- [Azure Policy effects](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-basics): Microsoft Learn
- [Zero Trust guiding principles](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview): Microsoft Learn
