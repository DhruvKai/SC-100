---
tags:
  - sc100
type: service
domain:
  - best-practices
  - infrastructure
aliases:
  - Azure Backup service
  - Backup policy
  - Enhanced backup policy
  - Operational backup
  - Vaulted backup
---

# Azure Backup

> [!IMPORTANT]
> - **Azure Backup is the service. A vault is where it keeps your backups.** Pick the vault by workload: [[Recovery Services Vault]] or Backup vault.
> - **A backup survives ransomware only if an attacker can't delete it.** That needs vault settings: **immutability, then locked**, soft delete (now always on), and MUA ([[Resource Guard]]). Order and differences: [[Immutable Vault vs Resource Lock]].
> - **Backup restores data from the past. [[Azure Site Recovery|Site Recovery]] keeps services running.** Ransomware → Backup.
> - **Exam trap:** **Site Recovery copies the ransomware too.** And the vault must be in the **same region** as the resource it backs up.

## Purpose

Azure's built-in backup service for Azure, hybrid and on-premises workloads. Architects design it as the last line of defence in a ransomware recovery plan.

---

## Plain Language

Azure Backup takes copies of your data on a schedule (the **policy**) and keeps them in a **vault**. You restore a copy from a point in time when something breaks: deletion, corruption or ransomware. The vault's settings decide whether a stolen admin account could delete those copies first.

**Memory hook:** *Policy = when and how long. Vault = where and how safe. Tier = how fast and how cheap.*

---

## What Protects What

| Workload | How Azure Backup does it | Vault |
| --- | --- | --- |
| **Azure VMs** | Snapshot through the VM backup extension. App-consistent (VSS on Windows, scripts on Linux). | Recovery Services |
| **SQL Server / SAP HANA in Azure VMs** | Streaming, workload-aware backup. Log backups as often as every **15 minutes**. | Recovery Services |
| **Azure Files** | Share snapshots (snapshot tier). A vaulted option copies data into the vault. | Recovery Services |
| **On-prem files, folders, system state** | [[MARS Agent]], no backup server | Recovery Services |
| **On-prem apps** (SQL, Exchange, SharePoint, Hyper-V, VMware) | [[Microsoft Azure Backup Server (MABS)\|MABS]] or System Center DPM, then MARS to Azure | Recovery Services |
| **Azure Blobs** | **Operational** (continuous, kept in the source storage account) or **vaulted** (copied to the vault) | Backup vault |
| **Azure Disks** | Incremental disk snapshots in **your** resource group (operational tier only) | Backup vault |
| **AKS** | Backup extension in the cluster: snapshots plus a vault tier | Backup vault |
| **Azure Database for PostgreSQL** (flexible server) | Long-term retention backups in the vault | Backup vault |
| **[[Azure Cosmos DB Security\|Cosmos DB]]** | **Vaulted** backup (generally available since November 2026), on top of its own built-in backups | Backup vault |
| **Azure Data Lake Storage** | **Vaulted** backup (generally available since November 2025) | Backup vault |
| **Azure SQL Database (PaaS)** | **Not Azure Backup.** Built-in automatic backups of the service (PITR, long-term retention). | — |

> [!TIP]
> **"Back up Azure SQL Database" → its built-in automatic backups**, not a vault. SQL **in a VM** → Azure Backup, Recovery Services vault.
> **Cosmos DB has both:** built-in backups to undo a mistake, and a vaulted copy for ransomware. Older questions only know the built-in one.

---

## Tiers: Where a Recovery Point Lives

| Tier | Where | Use | Ransomware value |
| --- | --- | --- | --- |
| **Snapshot / operational** | Snapshots near the source (your subscription, or the storage account itself) | **Instant restore**, fastest RTO | Low: in the same blast radius as the source. Deleting the account or resource group can delete them. |
| **Vault-standard** | Inside the vault, isolated from your subscription | Normal recovery | **High**: vault isolation, immutability, soft delete and MUA apply. |
| **Vault-archive** | Long-term, low-cost storage inside the vault | Compliance retention (months to years) | High, but slow and costly to restore early |

- **Blob trap:** **operational** blob backup stays **inside the source storage account**. If the account is deleted or compromised, the backups go with it. For ransomware or account deletion, use **vaulted** blob backup.
- **Disk backup** is snapshot-only, in the same subscription. It isn't offsite.

---

## Azure VM Backup Policies: Standard vs. Enhanced

| | **Standard** | **Enhanced** |
| --- | --- | --- |
| Frequency | Once a day (or weekly) | **Several times a day** (every 4 hours at most often) |
| Instant restore snapshot retention | 1–5 days | Up to 30 days (fewer if you back up every 4 or 6 hours) |
| **Trusted Launch VMs**, Premium SSD v2 / Ultra disks | Portal: not supported. Trusted Launch works only through recent CLI, PowerShell or REST versions | **Yes. This is the exam answer** |
| Zone-resilient snapshots | No | Yes |

**Exam trigger:** *Trusted Launch*, *several backups a day*, *lower RPO for a VM* → **Enhanced policy**.

---

## Restore Options

| Option | What it does | Requirement |
| --- | --- | --- |
| Restore VM / disks | New VM, replace existing disks, or restore disks only | — |
| **File-level recovery** | Mounts a recovery point and copies individual files | — |
| **Cross Region Restore** | Restore in the **paired region** at any time | **GRS** vault, opted in |
| Cross Subscription / Cross Zonal Restore | Restore to another subscription or zone | Allowed in vault settings |
| Point-in-time for SQL / SAP HANA in a VM | Restore to any second within the log chain | Log backups configured |
| Alternate location restore | Restore to a different server or path | — |

**Redundancy is a day-one decision.** A vault's LRS/ZRS/GRS choice locks once items are protected. To get GRS later, **create a new vault**. See [[Azure Storage Redundancy]].

---

## Security: Making Backups Ransomware-Proof

Details live in the vault notes. Here is the design checklist:

| Threat | Control | Note |
| --- | --- | --- |
| Attacker deletes backups | **Soft delete** (14 days free, up to 180 days). Now **always on** in public regions | [[Recovery Services Vault]] |
| Attacker shortens retention or deletes recovery points early | **Immutable vault, locked** (irreversible). Protects **vaulted** backups, not operational ones | [[Immutable Vault vs Resource Lock]] |
| One compromised admin disables protection | **Multi-user authorization** with a **[[Resource Guard]]** in another subscription or tenant. Backup admins get **Backup MUA Operator** just-in-time through [[PIM]]. | [[Resource Guard]] |
| Backups readable by someone with storage access | Encryption at rest (platform keys by default, or **CMK** in [[Key Vault]], set before protecting items) | [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] |
| Backup traffic over the internet | **Private endpoints** on the vault (SQL/SAP HANA in VM, MARS, MABS) | [[Private Link]] |
| On-prem backup agent compromised | MARS **passphrase** + **security PIN** for critical operations | [[MARS Agent]] |
| Excess backup permissions | **Backup Operator** (back up and restore, can't delete) for daily staff. Backup Contributor only for admins. | [[Identity and Access Management (IAM)]] |
| Backups silently stop | Azure Monitor alerts for job failures and security events (such as backup data being deleted) | [[Azure Monitor Alerts and Action Groups]] |

---

## Managing Backup at Scale

| Need | Tool |
| --- | --- |
| Every new VM must be backed up automatically | **[[Azure Policy]]** built-in *DeployIfNotExists* policy that configures backup for tagged VMs into a chosen vault |
| Find unprotected VMs | Azure Policy *audit* ("Azure Backup should be enabled for virtual machines") or the protectable-items view |
| One view of backup and DR across subscriptions, regions and Arc | **Resiliency in Azure** (replaced Business Continuity Center, which replaced Backup center) |
| Trends, storage used, compliance reports | **Backup reports** (diagnostic settings to a Log Analytics workspace) |
| Alerts to the SOC | Azure Monitor alerts, which [[Microsoft Sentinel]] can ingest |

---

## Why Architects Choose It

- **Ransomware recovery** is a design priority in Microsoft's guidance ([[Ransomware Resiliency and BCDR]]). Azure Backup is the native way to have clean, isolated recovery points.
- Vault-level controls (immutability, MUA) protect backups **even from a compromised Owner**. Third-party backups in the same tenant usually rely on RBAC only.
- One service for Azure, Arc and on-prem workloads, managed by policy at landing-zone scale ([[Azure Landing Zones]]).
- No backup infrastructure to run for Azure workloads.

## When to Use

- Point-in-time recovery after ransomware, deletion or corruption.
- Long-term retention for compliance (vault-archive).
- On-prem servers that need offsite, immutable copies (MARS / MABS).

## When NOT to Use

- **Keep running through a regional outage** → [[Azure Site Recovery]].
- **Azure SQL Database** → the service's built-in backups.
- **Geo-replication as a substitute** → GRS on a storage account copies deletions and encrypted files too. Replication isn't backup.
- Disk snapshots alone as a ransomware control: they sit in the same subscription as the attacker.

---

## Exam Tips

- **"Attacker with admin rights must not delete backups"** → immutable vault (**locked**) + soft delete + MUA. RBAC or **resource locks** alone are never enough.
- **"Restore in another region"** → GRS + **Cross Region Restore**. If the existing vault is LRS and already protects items, you need a **new vault**.
- **Same-region rule:** the vault must be in the **same region** as the Azure resources it backs up.
- **Trusted Launch VM** → Enhanced policy.
- **Operational vs. vaulted blob backup:** only **vaulted** survives storage account deletion.
- **SQL in VM** RPO 15 minutes → log backups. **Azure SQL Database** → built-in PITR, not a vault.
- **MARS = files, folders, system state, Windows only.** App-consistent SQL/Exchange or VMware → **MABS/DPM**.
- **Restore order after ransomware:** identity → human life → financial → product or service → security (the minimum). See [[Ransomware Resiliency and BCDR]].

## AZ-500 Overlap

AZ-500 covered vault RBAC and soft delete as configuration tasks. Assumed known.

## What's New in SC-100

- Designing backup as a **ransomware control**, with controls an Owner can't bypass.
- Choosing the **tier** for recovery speed vs. isolation (snapshot vs. vault).
- Governing backup at scale with **Azure Policy** and Resiliency in Azure.
- Placing the Resource Guard under a **separate owner**, matching the [[Privileged Access Tier Models|privileged access]] model.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Azure Backup vs. Site Recovery** | Point-in-time **data** recovery (ransomware, deletion) vs. **failover** of running VMs (outage). Site Recovery replicates corruption and encryption in near real time. |
| **Azure Backup vs. storage redundancy (GRS)** | A copy you can restore from, with history vs. a live replica that mirrors deletions. |
| **Recovery Services vault vs. Backup vault** | VMs, SQL/SAP HANA in VM, Files, on-prem vs. Blobs, Disks, AKS, PostgreSQL, Cosmos DB, Data Lake Storage. |
| **Immutable vault vs. resource lock** | Can't be undone once locked vs. an Owner can remove it ([[Immutable Vault vs Resource Lock]]). |
| **Operational vs. vaulted backup** | Fast, local, same blast radius vs. isolated in the vault, ransomware-resistant. |
| **Soft delete vs. immutability vs. MUA** | Undo a deletion vs. block early deletion entirely vs. need a second person for critical changes. |
| **MARS vs. MABS** | Files and system state with no server vs. app-aware backup through an on-prem server. |
| **Azure Backup vs. PaaS built-in backup** | You configure a vault vs. the service backs itself up (Azure SQL Database. Cosmos DB has both). |

---

## Keywords

- Recovery point, backup policy, RPO, RTO, instant restore
- Enhanced policy, Trusted Launch, multiple backups per day
- Operational backup, vaulted backup, vault-standard, vault-archive
- Cross Region Restore, GRS, same-region vault
- Soft delete, always-on, immutable vault (locked), multi-user authorization, Resource Guard, Backup MUA Operator
- MARS agent, MABS, DPM, file-level recovery
- Resiliency in Azure, Business Continuity Center, Backup center, Backup reports
- "Back up", "restore to a point in time", "ransomware", "deleted by an administrator"

---

## Related Services

- [[Recovery Services Vault]]
- [[Resource Guard]]
- [[Immutable Vault vs Resource Lock]]
- [[Azure Site Recovery]]
- [[Azure Storage Redundancy]]
- [[MARS Agent]]
- [[Microsoft Azure Backup Server (MABS)]]
- [[Ransomware Resiliency and BCDR]]
- [[Key Vault]]
- [[Azure Policy]]
- [[PIM]]
- [[Azure SQL Security]]
- [[Container and Kubernetes Security]]
- [[Case Study 1 - Halcyon Freight]]

---

## References

- [What is Azure Backup?](https://learn.microsoft.com/en-us/azure/backup/backup-overview) — Microsoft Learn
- [Security features to protect hybrid backups](https://learn.microsoft.com/en-us/azure/backup/backup-azure-security-feature) — Microsoft Learn
- [Immutable vault for Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-immutable-vault-concept) — Microsoft Learn
- [Multi-user authorization using Resource Guard](https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization-concept) — Microsoft Learn
- [Back up Azure VMs with Enhanced policy](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-enhanced-policy) — Microsoft Learn
- [Overview of Azure Blob backup](https://learn.microsoft.com/en-us/azure/backup/blob-backup-overview) — Microsoft Learn
- [Azure Backup support matrix](https://learn.microsoft.com/en-us/azure/backup/backup-support-matrix) — Microsoft Learn
- [What's new in Azure Backup](https://learn.microsoft.com/en-us/azure/backup/whats-new) — Microsoft Learn (read 2027-01-01)
