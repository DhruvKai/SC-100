---
tags:
  - sc100
type: concept
domain:
  - best-practices
aliases:
  - BCDR
  - Ransomware
---

# Ransomware Resiliency and BCDR

> [!IMPORTANT]
> - **The goal is to recover without paying.** If you can restore, the attacker has nothing to sell you.
> - **Three phases, in this order: recover → limit → prevent.** Prevention is last, because you must assume someone gets in.
> - **Attackers go for the backups first.** A backup they can delete isn't a backup.
> - **Restore order: Identity → Life → Money → Product → Security** ("**I L**ove **M**y **P**et **S**nake").
> - **Exam trap:** The best **prevention** tool is a wrong answer when the question asks what to do **first**. First make sure you can **recover**.

## Purpose

How to design so the business survives a ransomware attack, and how to pick the right control, phase or order in a question.

---

## The Attack as a Story

A person, not just a program, runs the attack. Microsoft calls this **human-operated ransomware**.

```mermaid
flowchart LR
    A["1. Get in<br/>phishing, VPN, open RDP"] --> B["2. Stay and hide<br/>turn off security tools"]
    B --> C["3. Steal credentials<br/>and spread"]
    C --> D["4. Become admin"]
    D --> E["5. Steal data<br/>delete backups"]
    E --> F["6. Encrypt everything<br/>ask for money"]
```

| What the attacker does | What stops it |
| --- | --- |
| Gets in through email, VPN or an open remote port | MFA, [[Microsoft Defender for Office 365\|Defender for Office 365]], [[Azure Bastion]], patching |
| Turns off antivirus, clears event logs | **Tamper protection**, alerts on cleared logs |
| Uses one local admin password on many machines | **[[Windows LAPS]]** |
| Steals a Domain Admin login | **[[PIM]]**, privileged access workstations, [[Privileged Access Tier Models\|tiering]] |
| Deletes the backups | **Immutable vault (locked)**, **[[Resource Guard\|MUA]]**, an offline copy |
| Spreads while you investigate | **Automatic attack disruption** in [[Microsoft Defender XDR]], device isolation |

**Two kinds of blackmail. Backups only solve the first.**

| Blackmail | Answer |
| --- | --- |
| "Pay to get your files **back**" | Protected, tested **backups** |
| "Pay or we **publish** your data" | Stop the theft: least privilege, DLP and labels in [[Purview]], outbound control |

Paying doesn't guarantee you get anything back.

---

## The Three Phases

> [!TIP]
> Match the action to the phase: **backup or restore → 1. Admin accounts, spreading or detection → 2. The front door → 3.**

| | **1. Prepare** (recover) | **2. Limit** (contain) | **3. Prevent** (keep out) |
| --- | --- | --- | --- |
| **In plain words** | We can rebuild without paying | One stolen account can't take everything | It's harder to get in |
| **Controls** | Immutable and offline backups, restore tests, protected recovery documents, data in OneDrive and SharePoint, controlled folder access | PIM, MFA for admins, admin workstations, LAPS, separate admin accounts, Conditional Access sessions, **XDR detection and response** | Patching, remote access with MFA, Defender for Office 365, attack surface reduction rules, security baselines, MFA for everyone |
| **Learn's target** | Within **30 days**: restore time meets the goal | **30–90 days**: all admins on secure workstations, all local passwords random | MFA for all employees within **30 days** |
| **Who sponsors it** | Central IT Operations or CIO | CISO or CIO | Depends on the area. Business leaders sponsor endpoint upkeep |

- **Why recovery comes first:** it takes away the attacker's leverage, even if everything else fails.
- **All three can run at once**, but work on phase 3 must not slow down 1 and 2.

> [!WARNING]
> **Detection and response belongs to phase 2, not phase 3.** It limits the damage after someone is in.

### Phase 1 checklist: prepare

- Back up all critical systems **automatically, on a schedule**.
- Keep copies where an attacker can't change them: **immutable**, or **offline / off-site**.
- Ask for **MFA or a PIN outside the normal sign-in path** before anyone changes online backups.
- **Test restores** regularly with a **"Recover from Zero"** exercise: pretend every system is down.
- Protect the **recovery documents** too: restore steps, network diagrams and the asset database (CMDB). Keep a printed or offline copy.
- Move user files to **OneDrive and SharePoint**: version history and recycle bin let users restore themselves.
- Turn on **controlled folder access** on devices.
- Find and remove **broad write and delete permissions** on shared data.
- Plan a way to talk **without email and chat**. Assume both are down.

### Phase 2 checklist: limit

- Admin accounts: **MFA or passwordless**, **just-in-time** with [[PIM]], used only from **privileged access workstations**.
- Protect and monitor identity systems: domain controllers, Entra Connect ([[Microsoft Defender for Identity]]).
- Stop spreading: random local passwords (**LAPS**), limited service accounts, network segmentation.
- Use **XDR** on the usual entry points: endpoints, email, identity, RDP.
- Alert on **cleared event logs** and **disabled security tools**.
- Don't ignore **everyday malware**. Attackers sell that access to ransomware gangs.
- Know who to call: [[Microsoft Incident Response (DART)]].

### Phase 3 checklist: prevent

| Door | Close it with |
| --- | --- |
| **Remote access** | Patch VPN appliances, require Entra ID and [[Conditional Access]], or replace VPN with [[Microsoft Entra Application Proxy]], [[Global Secure Access]] or [[Azure Bastion]] |
| **Email and Office** | [[Microsoft Defender for Office 365]], AMSI for macros, ASR rules (**audit first, then block**) |
| **Endpoints** | ASR rules, tamper protection, block at first sight, [[Intune]] security baselines, host firewall, retire old systems and protocols |
| **Accounts** | MFA or passwordless for everyone, **Entra Password Protection** extended to AD DS |
| **Servers** | [[Azure Update Manager]], plus [[Azure Arc]] for servers outside Azure |

> **Naming trap:** here **ASR = attack surface reduction**. In disaster recovery, **ASR = [[Azure Site Recovery]]**.

---

## Restore Order

Use it for **what to back up first** and **what to restore first**. It's the same list.

| # | System | Why here |
| --- | --- | --- |
| 1 | **Identity**: AD, Entra Connect, domain controllers | Nobody can sign in to anything without it |
| 2 | **Human life** and safety | People before money |
| 3 | **Financial** systems | The business can pay and be paid |
| 4 | **Product or service** | The business can sell and deliver |
| 5 | **Security**: the minimum needed to monitor | Spot the attacker coming back |

> [!TIP]
> **Security is last, not second.** It feels wrong, but that is the published order. If a case study gives its own order, follow the case.

---

## Protect the Backups

### Which control do I pick?

| The question says… | Answer |
| --- | --- |
| "**Nobody**, including Owners, can delete backups" | **Immutable vault, locked** |
| "A **second person** must approve changes" | **MUA** with a [[Resource Guard]] |
| "**Recover** a deleted backup" | **Soft delete** (14 days, up to 180) |
| "Accidentally delete the **resource**" | **Resource lock** |
| "Backups out of reach of a **compromised network**" | **Offline / off-site** copy, or a **vaulted** backup |
| "Region is **down**" | **GRS** vault + **Cross Region Restore** |
| "Our own **encryption key**" | **Customer-managed key**, set before the first backup |
| "Backup traffic must stay **private**" | **Private endpoint** |
| "MARS server backup, stop deletion" | **Security PIN** ([[MARS Agent]]) |

**Hook: soft delete brings it back. Immutable stops it. MUA asks a friend.**

The difference between the two "locks", with the setup orders: **[[Immutable Vault vs Resource Lock]]**.

### How strong is it?

| Strength | Protection |
| --- | --- |
| Weak | Backup on the same network, same admins |
| **Strong** | Online backup that needs **MFA or a PIN** to change |
| **Strongest** | **Immutable** storage, or fully **offline / off-site** |

Azure Backup also rates each vault's **security level**. **Good** is the default. **Excellent** = immutability locked (or soft delete always-on) **plus MUA**.

### Facts that catch people out

- **Soft delete can't be turned off any more** in Azure public regions. Older questions still say "an admin could disable soft delete": the answer is **MUA / Resource Guard**.
- **Immutability and MUA cover vaulted backups**, not operational ones (snapshots kept with the source).
- **Logically air-gapped vault** = isolated in Microsoft's tenant + can't be deleted + MUA + encrypted. It isn't the same as an offline copy.
- **3-2-1 rule:** **3** copies, on **2** kinds of storage, with **1** off-site.
- **GRS isn't a backup.** It copies deleted and encrypted data too ([[Azure Storage Redundancy]]).
- **Recent backups can be bad.** Some attackers encrypt slowly for weeks. Keep older restore points, and pick one from **before** the attack.
- **AI workloads:** back up model weights, training data, configuration and pipelines. Check the model's integrity after a restore.

---

## During and After an Attack

```mermaid
flowchart LR
    A["Talk on a<br/>safe channel"] --> B["Contain<br/>isolate, don't switch off"]
    B --> C["Investigate"]
    C --> D["Remove<br/>the attacker"]
    D --> E["Restore a<br/>clean backup"]
    E --> F["Fix the cause,<br/>update the plan"]
```

Containing and investigating happen side by side. If you must choose, **contain first**.

### During

- Call in help early: Microsoft Incident Response, security vendors, **law enforcement**.
- **Isolate** infected devices. **Don't switch them off**: memory holds evidence.
- **Disconnect online backups** until the attack is contained.
- Suspend compromised accounts. Keep a few admin accounts working.
- Isolate **one or two known good domain controllers** per domain, so you have something to rebuild from.
- Pause **OneDrive sync and Exchange ActiveSync**.
- Reset **`krbtgt` twice**.

### Restoring safely

1. Work out **when** the attack began.
2. Pick a restore point from **before** that.
3. Restore into an **isolated** environment and **scan** it.
4. Bring back systems in the **restore order**.
5. Let users restore their own files only **after the attacker is out**.

### After

**Lessons learned → root cause → fix the original hole → update the backup plan.**

---

## Backup or Disaster Recovery?

| | **[[Azure Backup]]** | **[[Azure Site Recovery]]** |
| --- | --- | --- |
| **Job** | Go **back in time** | **Keep running** somewhere else |
| **Use for** | Ransomware, deletion, corruption | Region or site outage |
| **After ransomware** | The answer | Not by itself: it copies the encrypted data too |

| Term | Plain meaning | Set by |
| --- | --- | --- |
| **RTO** | How **long** can we be down? | The business |
| **RPO** | How much **data** can we lose? | The business |

**BCDR design points**

- Azure PaaS: use the service's **built-in** geo-replication and **availability zones** first.
- Don't use the **same IP ranges** in production and recovery networks.
- Include **secrets and keys** ([[Key Vault]]) in the recovery plan.
- Keep recovery sites within **data residency** rules.
- Hybrid and multicloud: **Azure Backup** and **Azure Arc** give one place to manage.
- **Test failover** on a schedule. An untested plan is a guess.

**How important is a system?** Security Exposure Management rates assets **Very High, High, Medium or Low** ([[Microsoft Security Exposure Management]]). Rank threats by likelihood, business impact, time to recover and how hard they are to fix.

---

## Security Updates

| Patch what? | With |
| --- | --- |
| Azure VMs | **[[Azure Update Manager]]** |
| Servers on-premises or in AWS / GCP | **Azure Arc** first, then **Azure Update Manager** |
| Laptops and PCs | **[[Intune]]** / Windows Autopatch |
| Older Windows estates | [[Microsoft Configuration Manager]] or [[WSUS]] |
| **See** missing patches | [[Microsoft Defender for Cloud]] |
| **Enforce** patch checks | [[Azure Policy]] |

Full comparison: [[Security Updates and Patch Management]].

---

## If the Question Says X, Think Y

| X | Y |
| --- | --- |
| "**First** thing to do against ransomware" | Backup and recovery plan |
| "Recover **without paying**" | Phase 1 |
| "**Limit** the scope of damage" | Phase 2: privileged access |
| "Same local admin password everywhere" | **Windows LAPS** |
| "Stop untrusted apps changing **files in Documents**" | **Controlled folder access** |
| "Stop attackers **turning off** antivirus" | **Tamper protection** |
| "Office starts a strange child process" | **Attack surface reduction rules** |
| "Contain the attack **automatically**" | **Attack disruption** in Defender XDR |
| "Block traffic to the attacker's server" | **Azure Firewall Premium** IDPS, or network protection on devices |
| "Internal team can't cope" | **Microsoft Incident Response** |
| "**Which system** first?" | **Domain controllers** / identity |
| "Files in OneDrive are encrypted" | **Files Restore / version history** |

---

## Six Orders, Six Triggers

| Trigger word | Order |
| --- | --- |
| **Strategy** | Prepare → limit → prevent |
| **Restore** | Identity → life → money → product → security |
| **Investigate** (Microsoft Incident Response) | Assess → find the affected business apps → compromise recovery |
| **Contain** | Assess scope → preserve systems → prevent the spread |
| **Get files back** | Check backups → stop sync → remove malware → restore on a clean device → sync again |
| **Lock the backups** | Create vault → enable immutability → test → **lock** |

More orders and drills: [[Order Questions Cheat Sheet]].

---

## Test Yourself

Original questions. Cover the right-hand column.

| # | Situation | Answer |
| --- | --- | --- |
| 1 | A hospital is rebuilding after an attack. Patient monitoring, payroll and domain controllers are down. What comes back first? | **Domain controllers.** Then patient monitoring, then payroll |
| 2 | Budget covers one project: phishing protection, or immutable backups. Microsoft's priority? | **Immutable backups.** Recover comes before prevent |
| 3 | An attacker stole an Owner account. Immutability is **enabled**. Are the backups safe? | **No.** They can switch it off. It must be **locked** |
| 4 | Backups are perfect, but the gang threatens to publish customer records. Do the backups help? | **No.** That needs data theft controls |
| 5 | An admin wants to switch off infected servers at once. Right? | **Isolate them instead.** Powering off destroys evidence |
| 6 | Last night's backup restores, but the files are unreadable. Why? | Slow encryption. Use an **older** restore point |
| 7 | VMs replicate to another region with Site Recovery. Is that enough for ransomware? | **No.** It copies the damage. Add **Azure Backup** |
| 8 | Which phase do LAPS and PIM belong to? | **Phase 2**, limit |
| 9 | Which phase does XDR detection belong to? | **Phase 2**, limit |
| 10 | The plan is stored only on the file server. What's wrong? | It will be encrypted too. Keep an **offline copy** |
| 11 | Who decides the RTO? | **The business** |
| 12 | Patch servers in AWS and on-premises from one place. How? | **Azure Arc**, then **Azure Update Manager** |

**10 or more right:** you know it. **Fewer:** reread the section, and try again tomorrow.

---

## Why Architects Choose It

- It assumes breach ([[Zero Trust]]) and still gets the business back.
- It gives a fixed order, so nobody argues about priorities in a crisis.
- Every phase maps to controls you can check.

## When to Use

- Any design question with ransomware, extortion, deleted backups or "recover without paying".
- Deciding what to protect and restore first.
- Ranking security projects when money is short.

## When NOT to Use

- **Plain outage, no attacker** → normal disaster recovery with [[Azure Site Recovery]].
- **Attacker in the identity system, no ransomware** → the systemic identity compromise order in [[Order Questions Cheat Sheet]].
- **As a reason to skip prevention.** It's last in priority, not optional.

## Exam Tips

- **Recover → limit → prevent.** An answer that only prevents is incomplete.
- **Identity first, security last** in the restore order.
- **Most effective single step:** being able to restore everything from storage nobody can change.
- **Locked** immutability beats an Owner. **Enabled** doesn't.
- **Tested** backups. A backup nobody restored doesn't count.
- **Isolate, don't power off.**

## AZ-500 Overlap

AZ-500 covers setting up Azure Backup, vaults, soft delete and backup roles.

## What's New in SC-100

- Putting the work in **priority order**, and saying why.
- Treating backups as an **attack target**.
- Joining backup, privileged access, detection and patching into **one** plan.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Soft delete vs. immutable vault** | Brings a deleted backup back vs. stops the deletion |
| **Immutable vault vs. MUA** | Protects the **data** vs. protects the **settings** |
| **Immutable vault vs. resource lock** | Nobody can undo it once locked vs. an Owner can remove it ([[Immutable Vault vs Resource Lock]]) |
| **Azure Backup vs. Site Recovery** | Go back in time vs. keep running elsewhere |
| **Azure Backup vs. GRS** | Older versions to return to vs. a live copy of the same damage |
| **RTO vs. RPO** | Time down vs. data lost |
| **Ransomware recovery vs. normal DR** | Someone is attacking your backups vs. something broke |
| **Controlled folder access vs. tamper protection** | Protects **files** vs. protects **Defender's settings** |
| **Controlled folder access vs. ASR rules** | Who may change files in protected folders vs. blocking risky behaviour by apps |
| **[[Recovery Services Vault\|Recovery Services vault]] vs. Backup vault** | VMs, SQL in a VM, file shares, on-premises vs. blobs, disks, AKS, PostgreSQL, Cosmos DB |

## Keywords

- Human-operated ransomware, extortion, double extortion
- Prepare, limit, prevent; recover without paying
- Immutable, WORM, offline, off-site, air-gapped, 3-2-1
- Recover from Zero, RTO, RPO, BCDR
- Privileged access, lateral movement, LAPS, PAW
- Attack disruption, controlled folder access, tamper protection

---

## Related Services

- [[Immutable Vault vs Resource Lock]] — the two "locks" and their setup orders
- [[CertCrush Ransomware and Backup]] — RPO and RTO, backups nobody can delete, and the 11-hour restore, step by step
- [[Azure Backup]] · [[Recovery Services Vault]] · [[Resource Guard]] · [[Azure Site Recovery]]
- [[MARS Agent]] · [[Azure Storage Redundancy]] · [[Azure Storage Security]]
- [[Order Questions Cheat Sheet]] · [[Attack Chain Models]]
- [[CertCrush Domain 1 - Best Practices]] — framework picker and recovery that really works
- [[Microsoft Incident Response (DART)]] · [[Security Operations]] · [[Microsoft Defender XDR]]
- [[Securing Privileged Access]] · [[Rapid Modernization Plan (RaMP)]] · [[PIM]] · [[Windows LAPS]]
- [[Securing Active Directory Domain Services (AD DS)]] · [[Identity and Access Management (IAM)]]
- [[Securing Server and Client Endpoints]] · [[Microsoft Defender for Endpoint]] · [[Security Updates and Patch Management]]
- [[Microsoft Cloud Security Benchmark (MCSB)]] · [[Zero Trust]] · [[Defender for Cloud Threat Intelligence Reports]]
- Practice: [[Case Study 1 - Halcyon Freight]] (backup) · [[Case Study 4 - Kestrel Precision Components]] (phases, endpoints)

---

## References

Read on 2027-01-01.

- [Design a resiliency strategy for ransomware](https://learn.microsoft.com/en-us/training/modules/design-resiliency-strategy-common-cyberthreats-like-ransomware/) — the official SC-100 module
- [Phase 1: prepare your recovery plan](https://learn.microsoft.com/en-us/security/ransomware/protect-against-ransomware-phase1) — Microsoft Learn
- [Phase 2: limit the scope of damage](https://learn.microsoft.com/en-us/security/ransomware/protect-against-ransomware-phase2) — Microsoft Learn
- [Phase 3: make it hard to get in](https://learn.microsoft.com/en-us/security/ransomware/protect-against-ransomware-phase3) — Microsoft Learn
- [Human-operated ransomware](https://learn.microsoft.com/en-us/security/ransomware/human-operated-ransomware) — Microsoft Learn
- [Azure backup and restore plan to protect against ransomware](https://learn.microsoft.com/en-us/azure/security/fundamentals/backup-plan-to-protect-against-ransomware) — Microsoft Learn
- [Responding to ransomware attacks](https://learn.microsoft.com/en-us/defender-xdr/playbook-responding-ransomware-m365-defender) — Microsoft Learn
- [Azure Backup security overview](https://learn.microsoft.com/en-us/azure/backup/security-overview) — Microsoft Learn
- [[Exam Objectives]]
