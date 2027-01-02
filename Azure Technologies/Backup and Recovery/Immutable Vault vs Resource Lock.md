---
tags:
  - sc100
type: concept
domain:
  - best-practices
  - infrastructure
aliases:
  - Resource lock
  - Resource locks
  - CanNotDelete lock
  - Immutable vault vs. resource lock
  - Vault lock
---

# Immutable Vault vs. Resource Lock

> [!IMPORTANT]
> - **Two different things are called "lock".** One protects **backups**. The other stops **accidents**.
> - **Immutable vault, locked** = backups can't be deleted early by anyone, and **nobody can undo it**.
> - **Resource lock** = a "do not delete" sticker on an Azure resource. **An Owner can peel it off.**
> - **Order: create the vault → enable immutability → test → lock.** You can't lock at creation, and you can't unlock later.
> - **Exam trap:** **Enabled isn't locked.** Until you lock it, an admin can still turn immutability off.

## Purpose

Tell apart the controls that sound like "lock the backups", and know the order to set each one up.

---

## The One Question That Decides It

**Who can undo it?**

```mermaid
flowchart TD
    Q["Who must be stopped?"] --> A["Someone who makes a mistake"]
    Q --> B["One bad or stolen admin account"]
    Q --> C["Everyone, even the Owner"]
    A --> A1["Resource lock"]
    B --> B1["Resource Guard (MUA)"]
    C --> C1["Immutable vault, locked"]
```

| Control | In plain words | Who can undo it? |
| --- | --- | --- |
| **Resource lock** | A sticker that says "do not delete" | **Owner** or **User Access Administrator**, alone |
| **Immutable vault, enabled** | A safe on a timer, and the timer can still be switched off | **Backup Contributor**, alone |
| **Immutable vault, enabled and locked** | The same safe, with the off switch removed | **Nobody** |
| **[[Resource Guard]] (MUA)** | A door with two keys, held by two people | Backup admin **plus** the security team |
| **Soft delete** | A recycle bin | Nobody in Azure public regions: it's now always on |

---

## Side by Side

| | **Resource lock** | **Immutable vault** | **Resource Guard (MUA)** |
| --- | --- | --- | --- |
| **Protects** | The Azure **resource** | The **recovery points** in the vault | The **dangerous operations** on the vault |
| **Works on** | Subscription, resource group or any resource. Not management groups | [[Recovery Services Vault]] and Backup vault only | The same two vault types |
| **States or types** | **CanNotDelete** · **ReadOnly** | **Disabled → Enabled → Enabled and locked** | Linked to the vault, or not |
| **Blocks** | Deleting (CanNotDelete), or deleting and changing (ReadOnly) | Deleting backups early and shortening retention that would delete them | Chosen operations until a second person approves |
| **Still allows** | CanNotDelete allows **changes**, such as a shorter backup policy | **Longer** retention, and stopping backup while **keeping** the data | Anything that isn't a protected operation |
| **Reversible?** | Yes | Only **before** it's locked | Yes, with approval |
| **Exam words** | "accidental deletion", "prevent changes to a resource" | "no one, including Owners", "WORM", "irreversible", "until they expire" | "second person", "security team must approve" |

> [!WARNING]
> **"Lock" is the trap word.** If the thing to protect is a **backup** and the threat is an **attacker or an admin**, a resource lock is the wrong answer.

---

## The Orders

### A. Make backups impossible to delete (immutable vault)

**Hook: build → fill → switch on → test → lock.**

1. **Create the vault** (Recovery Services vault or Backup vault, by workload)
2. **Set the backup policy** and protect the items
3. **Enable immutability**: vault → **Properties** → **Immutable vault** → **Settings**
4. Choose the length: **based on the backup policy** (default) or **for a specific duration**
5. **Test** that the retention is right
6. **Lock** it

| Fixed by | Rule |
| --- | --- |
| **Learn** | You can **enable** at vault creation, but you **can't lock** at creation |
| **Learn** | The lock option appears only **after** immutability is enabled |
| **Logic** | Test **before** the lock, because the lock is permanent. It also fixes the specific duration |
| **Not fixed** | Steps 2 and 3 can swap, because immutability can be enabled when the vault is created |

### B. Need a second person (Resource Guard)

**Hook: security builds it → backup admin may look → backup admin links it → PIM opens it.**

| Step | Who | Does what |
| --- | --- | --- |
| 1 | **Security admin** | Creates the **Resource Guard**: same **region** as the vault, different **subscription or tenant** |
| 2 | **Security admin** | Chooses the protected operations |
| 3 | **Security admin** | Gives the backup admin **Reader** on the guard |
| 4 | **Backup admin** | Enables **MUA** on the vault and selects the guard |
| 5 | **Security admin** | Makes the backup admin **eligible** for **Backup MUA Operator** in [[PIM]], and adds an **approver** |

**Why Reader comes before enabling MUA:** the backup admin can't link a guard they can't see.

**Using it later:** request the role → security approves → do the task → the role expires.

### C. Lock a storage container (not a vault)

**Hook: same idea, different product.**

1. Create the container
2. Add a **time-based retention policy** (it starts **unlocked**, for testing)
3. Test
4. **Lock** the policy. Learn suggests within 24 hours

After the lock you can **extend** the time but never shorten it. For an unknown end date, use a **legal hold**. See [[Azure Storage Security]].

### D. Delete something that has a resource lock

**Remove the lock → delete the resource.** A CanNotDelete lock on one resource also blocks deleting its whole resource group.

---

## How to Fix This Kind of Question

1. **Circle what is being protected.** Backup data, or an Azure resource?
2. **Circle who is the threat.** Accident, one admin, or everyone including Owners?
3. **Cross out the fakes**, using the table below.
4. **Place the last step first.** In an immutability order, **lock is always last**.
5. **Check each pair:** can this step happen if the one before it hasn't?

| Fake step | Why it's out |
| --- | --- |
| "Add a CanNotDelete lock to the vault" | An Owner can remove it, and retention can still be shortened |
| "Lock immutability while creating the vault" | Not possible. Enable, then lock |
| "Disable soft delete first" | Immutability never needs it, and it can't be disabled now |
| "Give the backup admin Contributor on the Resource Guard" | They could delete the guard |
| "Put the Resource Guard in the vault's resource group" | The same admins would own both |

---

## Why Architects Choose It

- **Immutability, locked:** the only control that holds when the attacker is already an Owner.
- **Resource Guard:** keeps risky work possible, but never for one person alone.
- **Resource lock:** free and quick protection against mistakes on production resources.
- **Use them together:** immutability protects the data, the guard protects the settings, the resource lock protects the resource from accidents.

## When to Use

- "Backups must survive a compromised administrator" → **locked immutable vault** and **MUA**.
- "Security must approve changes to backup settings" → **Resource Guard**.
- "Stop someone deleting the production virtual network by mistake" → **CanNotDelete lock**.
- "Nobody may change this resource" → **ReadOnly lock**.

## When NOT to Use

- **Locking immutability before testing retention.** A mistake stays, and you pay for the storage.
- **Immutability for operational backups** of blobs, files and disks. It covers **vaulted** backups only.
- **A CanNotDelete lock on the resource group Azure Backup creates.** Backups fail, because the service can't clean up old restore points.
- **A resource lock to protect data.** Locks cover the **control plane** only. Blobs in a locked storage account can still be deleted.

---

## Exam Tips

- **"Including Owners"** or **"any user"** → **locked** immutable vault. Not RBAC, not a resource lock.
- **"Enabled"** isn't enough when the threat is an admin. Look for **"enabled and locked"**.
- **Lock is always the last step**, and it can't be undone.
- **Accidental** → resource lock. **Malicious** → immutability or MUA.
- A resource lock **overrides permissions**: even an Owner is blocked until they remove it.
- Locks are **inherited**, and the **most restrictive** one wins.
- Immutability blocks **shortening** retention. **Increasing** it is allowed.

---

## Test Yourself

Cover the answers.

| Question | Answer |
| --- | --- |
| A stolen Owner account must not be able to delete backups. Which control? | Immutable vault, **enabled and locked** |
| Interns keep deleting a shared virtual network by accident. Which control? | **CanNotDelete** resource lock |
| The security team must approve any reduction in backup retention. Which control? | **MUA** with a Resource Guard |
| Can you lock immutability while you create the vault? | No. Enable it, then lock it in the vault's properties |
| Who can switch off immutability that is enabled but not locked? | A **Backup Contributor** |
| Does a CanNotDelete lock stop someone shortening a backup policy? | No. It blocks deletion, not changes |
| What does the backup admin need before they can enable MUA? | **Reader** on the Resource Guard |

**Put these in order (one is fake):** A. Lock immutability · B. Create the Recovery Services vault · C. Add a CanNotDelete lock to the vault · D. Enable immutability · E. Check the retention settings

**Answer:** **B → D → E → A**. C is the fake: an Owner can remove it.

---

## AZ-500 Overlap

AZ-500 covers resource locks and basic soft delete.

## What's New in SC-100

- Choosing by **threat**: accident, one admin, or any admin.
- Immutability, MUA and their setup order as part of a ransomware design.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Immutable vault vs. resource lock** | Protects **backups** from everyone, for good vs. protects a **resource** until an Owner removes the lock |
| **Immutable vault vs. immutable blob storage** | Setting on a **backup vault** vs. policy on a **storage container, account or blob version** |
| **Resource Guard vs. resource lock** | Needs a **second person** vs. one Owner can remove it. Only the names look alike |
| **Resource Guard vs. immutable vault** | Who may change the **settings** vs. whether the **data** can be deleted |
| **Soft delete vs. immutable vault** | Brings a deleted backup **back** vs. **stops** the deletion |
| **ReadOnly vs. CanNotDelete** | No changes and no deletion vs. changes allowed, no deletion |
| **Resource lock vs. [[Azure Policy]]** | Stops changes to **one existing** resource vs. sets rules for **how resources are built** |

## Keywords

- Resource lock, management lock, CanNotDelete, Delete, ReadOnly, Read-only
- Immutable vault, Enabled and locked, irreversible, WORM
- Multi-user authorization, Resource Guard, Backup MUA Operator
- Accidental deletion, "including Owners", "cannot be undone"

---

## Related Services

- [[Ransomware Resiliency and BCDR]] — where these controls fit in the plan
- [[CertCrush Ransomware and Backup]] — why the locked vault needs a separate admin
- [[Recovery Services Vault]] · [[Azure Backup]] · [[Resource Guard]]
- [[Azure Storage Security]] — immutable blobs and legal hold
- [[Order Questions Cheat Sheet]] — the same orders, with drills
- [[PIM]] · [[Azure Policy]] · [[Azure Policy Scope]]
- [[Case Study 1 - Halcyon Freight]] — practice

## References

Read on 2027-01-01.

- [Immutable vault concept](https://learn.microsoft.com/en-us/azure/backup/backup-azure-immutable-vault-concept) — Microsoft Learn
- [Manage Immutable vault operations](https://learn.microsoft.com/en-us/azure/backup/backup-azure-immutable-vault-how-to-manage) — Microsoft Learn
- [Configure multi-user authorization using Resource Guard](https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization) — Microsoft Learn
- [Lock your Azure resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources) — Microsoft Learn
- [Immutable storage for blob data](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-storage-overview) — Microsoft Learn
- [Secure by default with soft delete](https://learn.microsoft.com/en-us/azure/backup/secure-by-default) — Microsoft Learn
