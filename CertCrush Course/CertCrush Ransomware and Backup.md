---
tags:
  - sc100
type: concept
domain:
  - best-practices
---

# CertCrush Ransomware and Backup

> [!IMPORTANT]
> - **Microsoft's order: recovery plan → limit the damage → make it hard to get in.** The video gets this wrong.
> - **A backup isn't a recovery.** Recovery = a copy the attacker can't delete + a restore you've timed.
> - **Two promises:** RPO = how much data you can lose. RTO = how long you can be down. Check **both**.
> - **During a real recovery: take back the accounts first, then restore the data.**
> - **Exam trap:** more copies, more regions or more frequent backups. If the same admin can delete them all, they count as **one** copy.

## Purpose

The video's ransomware and backup lesson in full, with the order corrected. Microsoft's checklists, restore order and control picker are in [[Ransomware Resiliency and BCDR]]. This note explains **how to think** about them.

---

## Why the Attacker Goes for Your Backups

```mermaid
flowchart LR
    A["Get in"] --> B["Become<br/>admin"] --> C["Move<br/>around"] --> D["Destroy<br/>the backups"] --> E["Steal<br/>data"] --> F["Encrypt"]
```

- Encryption is the **last** step. By then the attacker has had admin rights for days.
- Their power over you is two things: **you can't restore**, and **they can publish your data**.
- Every step uses **stolen admin rights**. So these questions look like malware, but they're about **recovery and privileged access**.

**What takes the power away?**

| Their power | What removes it |
| --- | --- |
| You can't restore | Backups they can't delete, and a tested restore |
| They can publish your data | Least access, labels, [[Purview Data Loss Prevention]]. **Backups don't help here** |
| They're admin | [[PIM]], separate admin accounts, admin workstations |

---

## The Right Order

| # | Microsoft's phase | Why here | The video says |
| --- | --- | --- | --- |
| **1** | **Prepare a recovery plan** | You can say no to the ransom, even if everything else fails | Second |
| **2** | **Limit the damage:** privileged access, **and detection and response** | One stolen account can't take everything | First, and detection is a separate step 4 |
| **3** | **Make it hard to get in:** MFA, patching, closing remote access | Slows them down, but takes longest to finish | Third |

**Hook:** *"Recover, restrict, resist."*

> [!WARNING]
> **Two different questions, two different orders.**
> - "What should the company **build first**?" → **recovery plan** first.
> - "We're **under attack now**. What comes before restoring data?" → **take back the admin accounts**. Otherwise you change the locks after giving the burglar a key.

---

## Step 1: Get Two Real Numbers

"It must keep running" is a feeling. Nobody can build it. Turn it into two numbers.

| | **RPO** | **RTO** |
| --- | --- | --- |
| Question | How much **data** can we lose? | How **long** can we be down? |
| Example | 15 minutes of orders | 4 hours from the start of the incident |
| What you buy | More frequent backups, replication, log backups | A system standing ready, practised steps, people awake at 3 a.m. |

**You can keep one promise and break the other:**

| Design | RPO 1 hour? | RTO 4 hours? |
| --- | --- | --- |
| Backup every 15 minutes, restore takes three days | ✅ | ❌ |
| Spare system ready in 20 minutes, data from last night | ❌ | ✅ |
| Hourly backup, restore **tested** at 3 hours | ✅ | ✅ |

Wrong options usually keep **one** promise beautifully. Check the second number.

**How to get honest numbers**

- Don't ask "how long can you be down?" The answer is always "zero".
- Ask what happens at **hour 1, hour 4, day 1 and day 3**. Who phones? What does an hour cost? Is there a fine?
- Write it on one page for each service: **RPO, RTO, and who agreed.** The business decides, not IT.

---

## Step 2: Find What Really Matters

**Start from the business, not from the server list.** What do you sell, deliver or have to do by law? The list is short, and often surprising.

**Then follow the chain down:**

```mermaid
flowchart LR
    A["Order app"] --> B["Database"] --> C["Directory"] --> D["Domain<br/>controllers"] --> E["DNS"]
```

Restore the app first and it sits there doing nothing, because nobody can sign in. **Identity is nearly always first, and nearly always forgotten.**

**Critical isn't the same as sensitive:**

| System | Sensitive? | Critical? | Main control |
| --- | --- | --- | --- |
| Ten years of old customer files | ✅ Very | ❌ Can wait a week | Encryption, access, DLP |
| Public train timetable | ❌ No | ✅ Trains stop | Fast recovery |
| Payment system | ✅ | ✅ | Both |

With **one** list, you get systems that are well encrypted and can't be restored. Make **two**.

---

## Step 3: Backups Nobody Can Delete

Keeping a copy of your house papers next to the originals doesn't help in a fire. You want a safe in another building that even you can't open quickly.

| Layer | What it does | In Azure |
| --- | --- | --- |
| **Immutable** | Nobody can change or delete it before its end date | Immutable vault, **locked** |
| **Soft delete** | Brings back what was deleted | On by default, 14 days, up to 180 |
| **Second person** | One stolen account isn't enough | **MUA** with [[Resource Guard]] |
| **Separate identity** | The backup admin isn't the production admin | Different accounts and roles, best in another subscription or tenant |
| **Separate place** | A copy outside the damaged network | Vaulted or offline copy |

- **Enabled isn't locked.** An admin can switch off an immutable vault that's only enabled. Only **locked** can't be undone.
- **Soft delete is a net, not a wall.** It catches accidents. It doesn't replace immutability.
- **One identity that controls both production and backup is one control, not two.**

**Hybrid and multicloud:** write the standard once, then say how each place meets it. Attackers pick the weakest one, such as tapes with a shared password or AWS snapshots that any developer can delete.

**Story:** A company backs up VMs every night to a vault. The same four admins run production and backup. They want to survive a stolen admin account.

| Option | Verdict | Why |
| --- | --- | --- |
| Back up every hour | ❌ | Helps RPO. The thief deletes 24 copies instead of one |
| Copy the vault to a second region | ❌ | Helps if a region fails. The same account reaches both |
| Alert when a backup is deleted | ❌ | Tells you it's gone |
| **Lock the vault's immutability, and add MUA run by another team** | ✅ | The stolen account can't remove the copies |

→ Setup order: [[Immutable Vault vs Resource Lock]]

---

## Step 4: A Restore You've Practised

Pointing at the lifeboat isn't a drill. Lowering it at night, in bad weather, is how you find the stuck rope.

**The plan must answer:**

1. How long does the **whole** chain take, not only the database?
2. Who runs it? What if they're on holiday?
3. Where are the instructions? **Will they survive the attack?**
4. What comes back first?
5. Who may say "go"? How do you talk if email and chat are down?

**Weak test or real test?**

| Weak | Real |
| --- | --- |
| Restore one file | Restore a whole app with its database, into a clean environment |
| "The backup job was green" | Write down the **time it took** |
| Test a VM | Test bringing back **AD** too. It's a special skill |
| Once, at the start | On a schedule, with a signed result |

**Then compare the time with the RTO.** Too slow? Change the design, or agree on a new number. Doing neither is the wrong answer.

---

## The 11-Hour Restore

**Story:** A logistics company has a warehouse system. Backups run hourly. The RTO is 4 hours. The first real restore test took **11 hours**.

| Time | What happened | Fix | Costs money? |
| --- | --- | --- | --- |
| 2 h | Waiting for somebody to approve it | Approve it in advance, with conditions | No |
| 3 h | A domain controller that wasn't in the instructions | Write down the chain. Identity first | No |
| 4 h | The database | The only real restore work | Maybe |
| 2 h | Settings that one engineer knew by heart | Write them down, or keep them as code | No |

- **None of it was a backup problem.** Seven of the eleven hours go away with paper.
- The database alone takes **4 hours**, which is already the whole RTO. So paper isn't enough. They also need a **faster database recovery**, or a new number.
- **A test is design work**, not a box to tick.

---

## Don't Forget Business Continuity

**BCDR has two halves. Architects often design only the second.**

| Business continuity | Disaster recovery |
| --- | --- |
| The **company** keeps working | The **systems** come back |
| Paper order forms, a phone list, who decides | Restore steps, failover |

"We can restore ordering in six hours" is half a plan. How does the warehouse take orders for those six hours?

---

## Patching, the Everyday Part

Attackers often enter through an internet-facing system that wasn't patched. **Settle the process before the product:**

1. **What** gets updated, on which schedule?
2. **Who** may allow an exception? It needs an owner, an end date and another protection meanwhile.
3. **How** do you prove it? For example, the percentage of critical servers with last month's updates.
4. **What if it can't wait?** Prepare a fast path with a named approver.

- "When it's convenient" means never. Agree on a maintenance window with the business.
- **Servers in many places, one process** → [[Azure Arc]] + [[Azure Update Manager]].
- **PaaS:** Microsoft patches the platform. One reason to choose a managed service.

→ Which tool for which machine: [[Security Updates and Patch Management]]

---

## Test Yourself

1. RPO 30 minutes, RTO 2 hours. Backups run every 15 minutes, and the last full restore took 9 hours. Is the design good?
2. The budget covers one thing this quarter: EDR everywhere, or locked immutable backups with separate admins. Microsoft's priority?
3. The attack is over, and the team wants to restore the file server now. What must come first?
4. An archive of medical records from 1998 and the hospital's bed planning system. Which one is **critical**?
5. The vault has immutability **enabled**. An Owner account was stolen. Safe?

<details>
<summary><b>Show answers</b></summary>

1. **No.** The RPO is fine, the RTO isn't. Nine hours is more than two.
2. **The backups.** Recovery plan first.
3. **Take back the admin accounts:** reset them, end their sessions, clean the admin path. Then identity systems, then data.
4. **Bed planning.** The archive is sensitive, but it can wait.
5. **No.** It must be **locked**.

</details>

---

## Related

- [[Ransomware Resiliency and BCDR]] — Microsoft's phases, checklists and restore order
- [[Immutable Vault vs Resource Lock]]
- [[Resource Guard]]
- [[Azure Backup]]
- [[CertCrush Domain 1 - Best Practices]]
- [[CertCrush Ten Traps - Worked Examples]] — trap 7 is ransomware
- [[CertCrush Course]]
- [[Order Questions Cheat Sheet]]

## References

- [CertCrush: ransomware and backup](https://www.youtube.com/watch?v=QphWoHyxTbU&t=2850s): YouTube (wrong order)
- [Protect your organization against ransomware](https://learn.microsoft.com/en-us/security/ransomware/protect-against-ransomware): Microsoft Learn
- [Immutable vault for Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-immutable-vault-concept): Microsoft Learn
- [Secure by default with soft delete](https://learn.microsoft.com/en-us/azure/backup/secure-by-default): Microsoft Learn
- [Azure Update Manager](https://learn.microsoft.com/en-us/azure/update-manager/overview): Microsoft Learn
