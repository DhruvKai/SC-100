---
tags:
  - sc100
type: service
domain:
  - infrastructure
aliases:
  - Multi-User Authorization
  - MUA
  - Multi-user authorization for Azure Backup
---

# Resource Guard

> [!IMPORTANT]
> - **Two keys, two people.** The backup admin can't turn off protection unless the security team also allows it.
> - It only works if **someone else owns it**: a different subscription, or best of all a different tenant.
> - **Order:** security team creates the guard → picks the operations → gives the backup admin **Reader** → backup admin turns on MUA → access through **PIM**, with an approver.
> - **Not a resource lock.** An Owner can simply remove a lock ([[Immutable Vault vs Resource Lock]]).
> - **Exam trap:** A Resource Guard owned by the **same admins** in the same subscription protects nothing.

## Purpose

A separate Azure resource that enforces **Multi-User Authorization (MUA)** on a Recovery Services vault or Backup vault — destructive backup operations fail unless the requester holds a second, independently owned permission on the Resource Guard.

---

## Why Architects Choose It

- Closes the gap [[Ransomware Resiliency and BCDR]] identifies as the core ransomware failure mode: an attacker who reaches **Backup Contributor** can shorten retention, turn off unlocked immutability, or stop-and-delete backups, then encrypt production with no recovery path. RBAC alone cannot stop this — the role legitimately holds those permissions.
- Introduces **separation of duties as an Azure control**, not a process document: the Backup admin owns the vault, a different Security admin owns the Resource Guard, and neither can act destructively alone.
- Composes with [[PIM]] to keep the second approval **just-in-time** — the Backup admin is *eligible* for access on the Resource Guard, activates with approval and justification for a bounded window, then loses it again. Standing dual-permission would defeat the purpose.
- Placing the Resource Guard in a **different tenant** raises the bar further: a single compromised tenant's Global Administrator cannot grant themselves the second permission.

---

> [!TIP]
> **Soft delete is now always on** in public Azure regions. New tools and the portal can't switch it off. Older questions still say "an attacker disables soft delete". The protected operation still exists, so the exam answer stays the same: **MUA with a Resource Guard**.

## When to Use

- Any production backup estate where a single compromised identity currently has enough privilege to destroy recoverability.
- Ransomware-resilience designs that already have immutability and soft delete but no control over the *administrative* path to disabling them.
- Regulated workloads that must demonstrate separation of duties over data destruction.
- Multi-tenant or MSP scenarios where the customer wants the backup operator (possibly a partner) unable to unilaterally destroy backup data.

---

## When NOT to Use

- As a substitute for **immutability or soft delete** — MUA governs *who may perform* the destructive operation; immutable vaults and soft delete govern *whether the data can be destroyed at all*. Layer all three.
- Without [[PIM]] or an equivalent JIT/approval path — if the Backup admin permanently holds the Resource Guard role, MUA is theatre. The design only works when the second permission is time-bound and approved.
- With the Resource Guard in the same subscription and under the same admins as the vault — a compromise of that admin boundary defeats it.
- For non-backup resources — this is an Azure Backup construct, not a general-purpose approval gate. Org-wide "deny this action" belongs to [[Azure Policy]]; accidental-deletion protection belongs to resource locks.

---

## Architecture

```mermaid
flowchart TD
    subgraph SubA["Subscription/tenant A — Backup admin"]
        Vault["Recovery Services vault<br/>or Backup vault"]
    end

    subgraph SubB["Subscription/tenant B — Security admin"]
        RG["Resource Guard<br/>(lists protected operations)"]
    end

    Vault -->|MUA enabled, references| RG
    BA["Backup admin attempts a<br/>protected operation<br/>(disable soft delete, delete data,<br/>reduce retention, remove MUA)"] --> Check{"Does caller hold the required<br/>role on the Resource Guard?"}
    Check -->|No| Deny["Operation blocked"]
    Check -->|"Yes — activated JIT via PIM<br/>with approval + justification"| Allow["Operation permitted<br/>for the activation window"]
    SecAdmin["Security admin<br/>(owns Resource Guard,<br/>approves PIM requests)"] -.approves.-> Allow
```

**Placement, weakest to strongest:**

| Placement | Strength |
| --- | --- |
| Same subscription as the vault | Weakest — one admin boundary; largely symbolic. |
| Different subscription, same tenant | Good — separates RBAC, still one Entra tenant to compromise. |
| **Different tenant** | Strongest — cross-tenant authentication required; a compromised source-tenant Global Admin cannot self-grant. |

The Resource Guard must be in the **same region** as the vault it protects.

---

## Protected (Critical) Operations

> [!TIP]
> Two operations are **always** protected: **disabling soft delete** and **removing MUA**. Otherwise an attacker would just turn the guard off first.

| Operation | Recovery Services vault | Backup vault |
| --- | --- | --- |
| **Disable soft delete** | **Mandatory** | **Mandatory** |
| **Remove MUA protection** | **Mandatory** | **Mandatory** |
| Delete protection / delete backup instance | Optional | Optional |
| Modify or change backup policy | Optional (on by default) | Optional (off by default) |
| Modify protection | Optional | — |
| Disable immutability | Optional | Optional |
| Modify encryption settings | Optional | Optional |
| Stop backup and retain data | Optional | Optional |
| Get backup security PIN, delete hybrid container | Optional | — |
| Restore | Optional (off by default) | Optional (off by default) |

The two mandatory operations are the ones that would let an attacker disarm the rest. You can't exclude them.

---

## Roles and the JIT Flow

> [!TIP]
> Backup admin: **Reader** every day, **Backup MUA Operator** for a short time through PIM. Never Contributor, because Contributor can delete the guard.

| Who | Access on the Resource Guard | Why |
| --- | --- | --- |
| **Security admin** | Standing: **Backup MUA Admin** | Gatekeeper, approves requests |
| **Backup admin** | Standing: **Reader** only | Enough to link the vault to the Resource Guard |
| **Backup admin, during approved work** | Just-in-time: **Backup MUA Operator**, through [[PIM]] | Runs protected operations, can't delete the Resource Guard |

- The backup admin must **never hold standing** Contributor, Backup MUA Admin or Backup MUA Operator on the Resource Guard.
- Don't grant **Contributor** or **Backup MUA Admin** for JIT. Both can delete the Resource Guard.
- Configure **approvers** in PIM. Without them, requests are approved automatically.
- Cross-tenant: the backup admin is added as a **guest** in the Resource Guard's tenant.
- Anti-pattern: giving the vault's team Owner or Contributor on the Resource Guard's *subscription*. That re-merges the duties MUA was meant to split.

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Can a single compromised backup admin<br/>delete or shorten backups today?"] -->|No| Fine["Existing separation is adequate"]
    Q1 -->|Yes| Q2["Is the data itself protected<br/>from destruction?"]
    Q2 -->|No| Imm["First: immutable vault + soft delete<br/>(protect the data)"]
    Q2 -->|Yes| Q3["Add MUA via Resource Guard<br/>(protect the admin path)"]
    Q3 --> Q4["Who owns the Resource Guard?"]
    Q4 -->|Same admins as the vault| Bad["Ineffective — move it to a<br/>separate subscription or tenant"]
    Q4 -->|Separate security team| Q5["Is their access standing or JIT?"]
    Q5 -->|Standing| Bad2["Ineffective — wire it to PIM<br/>with approval + justification"]
    Q5 -->|JIT via PIM| Good["Separation of duties achieved"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| **Resource Guard / MUA vs. Azure resource lock** | A `CanNotDelete` lock stops deletion of the *resource* and is removable by anyone with the right permission on that same resource — no second party involved. MUA gates *backup-specific data-destructive operations* and requires a permission on a **different resource owned by different people**. |
| **Resource Guard / MUA vs. soft delete** | MUA controls *who may perform* the destructive operation. Soft delete gives a recovery window *after* it happens. Use both. |
| **Resource Guard / MUA vs. immutable vault** | Immutability makes recovery points unmodifiable/undeletable for their retention period regardless of identity; MUA governs the administrative actions around the vault (including attempts to unlock immutability). Immutability protects the data, MUA protects the controls. |
| **Resource Guard / MUA vs. RBAC least privilege** | RBAC decides which identity may act; MUA requires **two independently held** authorizations for the same act. Least privilege alone still leaves a single legitimate identity able to destroy backups. |
| **Resource Guard / MUA vs. [[Azure Policy]] deny** | Azure Policy denies an operation outright, org-wide, with no approved path — good for prohibitions. MUA allows the operation through a controlled, auditable, time-bound approval — good for legitimate-but-dangerous operations. |
| **MFA/security PIN ([[MARS Agent\|MARS]]/classic) vs. MUA** | The security PIN protects backup operations for the legacy MARS agent / classic experience with a shared PIN. MUA is the ARM-native, RBAC-and-PIM-integrated successor pattern for vault-level protection. |

---

## AZ-500 Review

AZ-500 covers Recovery Services vaults, backup RBAC roles (Backup Contributor/Operator/Reader), soft delete, and resource locks at an implementation level. Resource Guard/MUA is generally beyond that scope — the separation-of-duties construct and its PIM pairing are new here.

---

## What's New for SC-100

- Recognize that **RBAC least privilege is insufficient** for backup destruction risk, and that Microsoft's answer is a second, independently owned authorization rather than a tighter role.
- Design the **placement** of the Resource Guard (subscription vs. tenant) as a deliberate blast-radius decision, not a deployment detail.
- Combine MUA with [[PIM]] so the second authorization is JIT and approved — the exam's privileged-access thinking applied to a data-protection control.
- Slot MUA into the layered ransomware model from [[Ransomware Resiliency and BCDR]]: immutability + soft delete protect the *data*; MUA protects the *controls* over that data.

---

## Exam Tips

- "A compromised backup administrator could disable soft delete and delete backups — how do you prevent this?" → **Multi-User Authorization using a Resource Guard**, not a resource lock, not a tighter RBAC role.
- "Ensure the security team must approve destructive backup operations" → Resource Guard in a **separate subscription/tenant**, access granted **just-in-time via [[PIM]]**.
- A Resource Guard in the same subscription, owned by the same admins, is a distractor — the answer must include the ownership separation.
- Resource Guard and vault must be in the **same region**; the Resource Guard is a distinct ARM resource, not a vault setting.
- Disabling soft delete and removing MUA are always protected operations — an answer implying an attacker could simply turn MUA off first is wrong.
- "Which role does the backup admin activate?" → **Backup MUA Operator**, just-in-time. Standing access is **Reader** only.

---

## Common Exam Confusion

- **MUA vs. resource lock** — two-party authorization on backup operations vs. a single-party, self-removable delete guard.
- **MUA vs. immutability** — control over the administrator's action vs. control over the data's mutability.
- **Resource Guard vs. Key Vault purge protection** — different services, same idea: prevent a privileged identity from permanently destroying recovery material (see [[Key Vault]]).
- **"Enable MUA" as a vault checkbox** — it requires creating and referencing a *separate* Resource Guard resource, ideally outside the vault's own control plane.

---

## Keywords

- Multi-User Authorization (MUA), Resource Guard
- Protected / critical operations
- Separation of duties, two-person rule for backups
- Backup admin vs. Security admin
- Cross-subscription / cross-tenant Resource Guard
- JIT authorization via PIM, approval + justification
- Disable soft delete, stop backup with delete data, reduce retention
- Immutable vault, soft delete, Cross Region Restore
- Backup MUA Admin, Backup MUA Operator, Reader on the Resource Guard

---

## Related Services

- [[Azure Backup]]: the service whose critical operations MUA protects
- [[Ransomware Resiliency and BCDR]]
- [[PIM]]
- [[Securing Privileged Access]]
- [[Identity and Access Management (IAM)]]
- [[Key Vault]]
- [[Azure Policy]]
- [[Zero Trust]]
- [[Network Watcher and Lighthouse]]
- [[Microsoft Defender for Cloud]]
- [[MARS Agent]] — the security PIN it uses is the legacy-hybrid predecessor of MUA.
- [[Recovery Services Vault]] — the vault MUA protects; soft delete and immutability alongside it.

---

## References

- [Multi-user authorization using Resource Guard (Azure Backup)](https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization) — Microsoft Learn
- [Configure multi-user authorization using Resource Guard](https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization-concept) — Microsoft Learn
- [Immutable vaults for Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-immutable-vault-concept) — Microsoft Learn
- [[Exam Objectives]]
