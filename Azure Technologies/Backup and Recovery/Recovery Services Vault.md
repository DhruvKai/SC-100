---
tags:
  - sc100
type: concept
domain:
  - infrastructure
aliases:
  - Recovery Services vault
  - RSV
  - Backup vault
  - Azure Backup vault
  - Immutable vault
---
# Recovery Services Vault

> [!IMPORTANT]
> - **A Recovery Services vault is the safe your backups live in.** You use Azure Backup or Site Recovery, and the vault holds their data, policies and settings.
> - **Backup** = get data **back** to a point in time (ransomware, deletion, corruption).
> - **Site Recovery** = keep **running** by failing over whole VMs (outage, disaster).
> - **Exam trap:** Set **redundancy before the first backup**. It can't be changed once items are protected.

## Purpose

The Azure storage and management resource for [[Azure Backup]] (and Site Recovery). Its security settings (soft delete, immutability, MUA, CMK) decide whether backups survive a ransomware attacker.

---

## Cheat Sheet

### Which vault?

> [!TIP]
> Azure VMs, databases **inside VMs**, file shares and on-premises → **Recovery Services vault**. Blobs, disks, AKS, PostgreSQL and Cosmos DB → **Backup vault**.

| Vault | Protects |
| --- | --- |
| **Recovery Services vault** | **Azure VMs**, **SQL Server in Azure VMs**, **SAP HANA in Azure VMs**, **Azure Files**, **on-prem** via [[MARS Agent\|MARS agent]] / [[Microsoft Azure Backup Server (MABS)\|MABS]] / DPM. Also where **Site Recovery** replication is configured. |
| **Backup vault** (newer) | **Azure Blobs**, **Azure Disks**, **Azure Database for PostgreSQL**, **AKS**, [[Azure Cosmos DB Security\|Cosmos DB]], Data Lake Storage |

Pick the vault by **workload**. They aren't interchangeable.

### When is it the answer?

| Scenario | Answer |
| --- | --- |
| "Back up Azure VMs / SQL in VM / file shares / on-prem servers" | **Azure Backup → Recovery Services vault** |
| "Restore data after **ransomware** encrypts it" | **Backup** (Recovery Services vault), restore a clean point in time |
| "Keep the app **running** if a region goes down" | **[[Azure Site Recovery]]** (configured in a Recovery Services vault) |
| "Attacker with admin rights must **not be able to delete backups**" | **Immutable vault (locked)** + **soft delete** + **MUA via [[Resource Guard]]**. Not a resource lock: [[Immutable Vault vs Resource Lock]] |
| "Deleted backups must be recoverable for a period" | **Soft delete** (14 days free, up to 180 days, now always on) |
| "Backup admin alone must not disable protection" | **Multi-user authorization** with [[Resource Guard]] in another subscription/tenant |
| "Encrypt backups with **our own key**" | **Customer-managed key** in [[Key Vault]]. Enable it **before** protecting any items. |
| "Restore VMs in the **paired region** if the primary is down" | **GRS vault + Cross Region Restore** (opt-in) |
| "Backup traffic must stay **private**" | **Private endpoints** on the vault (SQL/SAP HANA in VM, MARS, MABS/DPM) |
| "One place to manage backup and DR across the estate" | **Resiliency in Azure** (extends what was Azure Business Continuity Center) |

### When is it NOT the answer?

| Need | Use instead |
| --- | --- |
| Store secrets, keys, certificates | [[Key Vault]] (name confusion only) |
| Disk/blob/PostgreSQL/AKS/Cosmos DB backup | **Backup vault** |
| Replicate *storage data* across regions | [[Azure Storage Redundancy\|Storage redundancy]] (GRS/GZRS). That's replication, not backup: deletions and encryption replicate too. |
| Global traffic failover | [[Azure Traffic Manager]] / [[Front Door and Application Gateway\|Front Door]] |
| Point-in-time restore of [[Azure SQL Security\|Azure SQL Database]] (PaaS) | Built-in automated backups of the database service |

---

## Ransomware-Proof Vault Settings

> [!TIP]
> - **Soft delete** = undo a deletion. **Immutable and locked** = it can't be deleted early at all. **MUA** = one person alone can't switch protection off.
> - **Choose redundancy on day one.** It locks once the first backup is configured.

| Setting | What it does | Key fact |
| --- | --- | --- |
| **Soft delete** | Deleted backup data is kept for **14 more days** at no cost | **Soft delete is now always on** in public Azure regions. New tools and the portal can't switch it off. Older questions still say "an attacker disables soft delete". Retention can be set from 14 to 180 days |
| **Immutable vault** | Blocks operations that would delete or shorten backups | Disabled → Enabled → **Enabled and locked**. You can enable it at vault creation, but **you can't lock it then**. **Locking can't be undone.** It can follow the backup policy or a **specific duration**. Covers **vaulted** backups, not operational ones. |
| **MUA + [[Resource Guard]]** | Critical operations (reduce retention, stop protection and delete data, disable immutability) need a **second person's** permission | Put the Resource Guard in a **different subscription/tenant**, owned by security |
| **CMK encryption** | Backups encrypted with your key | Default is platform-managed keys. On a Recovery Services vault, set CMK **before** protecting items. Optional **infrastructure-level encryption** adds a second layer with platform-managed keys, **only if CMK is chosen first**. |
| **RBAC** | **Backup Contributor** (create vault and policies) / **Backup Operator** (back up and restore, can't delete) / **Backup Reader** (monitor) | Least privilege for backup admins |
| **Redundancy** | **GRS** by default. LRS / ZRS also available. | **Can't be changed after backups are configured.** Decide first. |

```
Ransomware question about backups?
  Deletable by a compromised admin?   → Immutable vault (locked) + soft delete
  One admin can disable protection?   → MUA (Resource Guard, separate owner)
  Need to restore in another region?  → GRS + Cross Region Restore
```

---

## Why architects choose it

- Backup is the **last line of defense** against ransomware. Microsoft's ransomware guidance assumes the attacker will go after backups first ([[Ransomware Resiliency and BCDR]]).
- Vault-level controls (immutability, MUA, soft delete) protect backups even from a **compromised Owner or backup admin**. RBAC alone can't.
- One vault model covers Azure, hybrid and on-prem workloads.

## When to use

- Any Azure VM, SQL/SAP HANA in VM, Azure Files or on-prem server backup.
- Configuring Site Recovery for VM disaster recovery.
- Designing ransomware-resilient backups.

## When NOT to use

- Blobs, Disks, PostgreSQL, AKS, Cosmos DB, Data Lake Storage → **Backup vault**.
- Storing keys or secrets → Key Vault.
- Treating geo-replication as backup. It copies deletions and encrypted files too.

---

## Exam Tips

- **Same region rule (Backup):** the vault must be in the **same region** as the resources it backs up.
- **Opposite rule (Site Recovery, region to region):** the vault can be in **any region except the source region**, so it survives the outage. It doesn't have to be the target region. Zone-to-zone DR has no such limit.
- **Separate vaults** for production, non-production and development. A vault is scoped to one subscription, so subscription design drives vault count ([[Azure Landing Zones]]).
- **Immutable *and locked*** is the only irreversible "attacker can't undo this" option. Unlocked immutability can be turned off.
- **Backup Operator can't delete backups.** Use it for day-to-day backup staff.
- Redundancy (GRS/LRS/ZRS) is a **day-one decision**. It locks once items are protected.
- **Backup ≠ Site Recovery:** "restore files from last Tuesday" = Backup. "Fail over the app to another region" = Site Recovery.

## AZ-500 overlap

AZ-500 touched vault security lightly (soft delete, RBAC). Assumed known.

## What's new in SC-100

- Designing backups as a **ransomware control**: immutable + locked, soft delete, MUA with a separately owned Resource Guard.
- Choosing Recovery Services vault vs. Backup vault per workload.
- Combining Backup (data recovery) with Site Recovery (service continuity) in one BCDR design.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Recovery Services vault vs. Backup vault** | VMs, SQL/SAP HANA in VM, Files, on-prem (MARS/MABS/DPM), Site Recovery vs. Blobs, Disks, PostgreSQL, AKS, Cosmos DB, Data Lake Storage. |
| **Azure Backup vs. Site Recovery** | Restore data to a point in time vs. fail over running VMs to another region. Same vault type, different purpose. |
| **Recovery Services vault vs. Key Vault** | Stores backups vs. stores keys, secrets and certificates. |
| **Soft delete vs. immutable vault** | Undo a deletion within 14+ days vs. prevent deletion or retention reduction at all. |
| **Immutable (unlocked) vs. immutable (locked)** | Can be disabled vs. **irreversible**. |
| **Immutable vault vs. resource lock** | Nobody can undo it once locked vs. an Owner can remove it ([[Immutable Vault vs Resource Lock]]). |
| **MUA vs. RBAC** | RBAC decides who can act. MUA requires a **second, independent** authorization ([[Resource Guard]]). |
| **Vault GRS vs. storage account GRS** | Backup copies in the paired region (point-in-time restore) vs. live data replication (no protection from deletion or encryption). |

## Keywords

- Recovery Services vault, Backup vault, Azure Backup
- Soft delete, enhanced soft delete, always-on
- Immutable vault, locked, WORM
- Multi-user authorization (MUA), Resource Guard
- Cross Region Restore, GRS vault
- Backup Contributor / Backup Operator / Backup Reader
- MARS agent, MABS, DPM
- Resiliency (single management pane)

---

## Related Services

- [[Azure Backup]]: the service that uses this vault; workloads, policies, tiers and restore options
- [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] — backup CMK compared with other services
- [[Azure Site Recovery]]: DR replication configured in the vault
- [[Ransomware Resiliency and BCDR]]: where vault design fits the strategy
- [[Resource Guard]]: MUA for the vault
- [[Immutable Vault vs Resource Lock]]: which "lock" the question means, and the order of steps
- [[MARS Agent]] / [[Microsoft Azure Backup Server (MABS)]]: on-prem paths into the vault
- [[Azure Storage Redundancy]]: replication is not backup
- [[Key Vault]]: CMK for vault encryption
- [[PIM]]: JIT access to the Resource Guard

## References

- [Recovery Services vaults overview](https://learn.microsoft.com/en-us/azure/backup/backup-azure-recovery-services-vault-overview) — Microsoft Learn (read 2026-11-30)
- [Backup vaults overview](https://learn.microsoft.com/en-us/azure/backup/backup-vault-overview) — Microsoft Learn
- [Immutable vault concept](https://learn.microsoft.com/en-us/azure/backup/backup-azure-immutable-vault-concept) — Microsoft Learn
- [Azure Backup best practices](https://learn.microsoft.com/en-us/azure/backup/guidance-best-practices) — Microsoft Learn
- [Azure-to-Azure replication tutorial](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-tutorial-enable-replication) — Microsoft Learn
