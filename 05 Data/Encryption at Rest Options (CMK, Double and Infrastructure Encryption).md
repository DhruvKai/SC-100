---
tags:
  - sc100
type: concept
domain:
  - apps-data
aliases:
  - Encryption at Rest Options
  - Infrastructure encryption
  - Double encryption
  - Customer-managed keys
  - CMK vs. double vs. infrastructure encryption
---

# Encryption at Rest Options (CMK, Double and Infrastructure Encryption)

> [!IMPORTANT]
> - **CMK = same lock, but YOU hold the key** (in [[Key Vault]]). It answers "who controls the key?"
> - **Infrastructure encryption = a second lock underneath, with Microsoft's key.** It answers "how many layers?" Usually you can only turn it on **when you create the resource**.
> - **Double encryption = two layers.** In most services the second layer is Microsoft's. In **Synapse and Cosmos DB the second layer is your CMK.**
> - **Double Key Encryption (DKE) is NOT double encryption.** DKE is Microsoft 365 labels where Microsoft can never decrypt.
> - **Exam trap:** Many second layers can be switched on **only when you create the resource**. An existing one must be rebuilt.

## Purpose

One map of where you can add a customer-managed key, double encryption and infrastructure encryption across Azure, and what each one actually adds.

---

## The Three Words, Simply

| Word | What it means | Whose key | Typical "when" |
| --- | --- | --- | --- |
| **Platform-managed / Microsoft-managed key (PMK/MMK)** | Default encryption at rest. Always on. | Microsoft | Always |
| **Customer-managed key (CMK)** | Encryption at the **service level** using a key you own in [[Key Vault]] or Managed HSM. You rotate it, and you can **revoke** it (crypto-shredding). | **You** | Most services: anytime. Some: only on new/empty resources. |
| **Infrastructure encryption** | An **extra layer** at the **infrastructure level**, with a different algorithm and a different key | **Microsoft** (always a separate key) | Usually **at creation only**, and can't be turned off |
| **Double encryption** | Umbrella term for "two layers". Which two depends on the service. | Depends (see below) | Depends |

> [!TIP]
> **Two patterns. Learn which pattern a service uses and the rest follows.**
> - **Pattern A, "swap the key"** (Storage, disks, SQL TDE, Event Hubs, Service Bus, Log Analytics): the service layer uses **either** Microsoft's key **or** your CMK. Double encryption comes from a **separate infrastructure layer** (Microsoft's key).
> - **Pattern B, "CMK is the second layer"** ([[Azure Synapse Analytics|Synapse workspace]], [[Azure Cosmos DB Security|Cosmos DB]]): Microsoft's layer stays, and your CMK is **added on top**. Turning on CMK **is** double encryption.

```
Pattern A (Storage, disks, SQL)           Pattern B (Synapse workspace, Cosmos DB)

  [ service layer: MMK  OR  CMK ]           [ layer 2: YOUR CMK          ]  ← optional
  [ infrastructure layer: MMK   ]  ← opt.   [ layer 1: Microsoft's key   ]  ← always on
  ─────────── disk ────────────             ─────────── disk ────────────
```

---

## Where Can You Add a Customer-Managed Key?

| Service | Where you set it | When / restrictions |
| --- | --- | --- |
| **Azure Storage** ([[Azure Storage Security]]) | Storage account → **Encryption** (or per **encryption scope**) | Anytime. Replaces MMK at the service level. |
| **Managed disks** (VMs) | A **disk encryption set (DES)** pointing at the Key Vault key → assign it to the disk | Server-side encryption with CMK |
| **Azure SQL Database** ([[SQL Data Protection (TDE, Ledger, TDS 8.0)]]) | **TDE protector** on the **logical server** (inherited by all databases), or **database-level** CMK | Replaces the service-managed TDE protector |
| **Azure SQL Managed Instance** | TDE protector on the **instance** | Asymmetric (RSA) key |
| **Synapse workspace** ([[Azure Synapse Analytics]]) | Workspace **Security tab**: *double encryption using a customer-managed key* | **Only at workspace creation.** The key can be changed later, but the setting can't. |
| **Synapse standalone dedicated SQL pool (formerly SQL DW)** | **TDE protector on the logical server**, inherited by all its databases | TDE must be **enabled manually** |
| **Cosmos DB** ([[Azure Cosmos DB Security]]) | Account encryption settings | Second layer on top of service-managed keys. Also supported on **existing** accounts. |
| **Event Hubs** ([[Azure Event Hubs]]) | Namespace encryption | **Premium/Dedicated** only. **New or empty** namespaces. |
| **Service Bus** ([[Azure Service Bus]]) | Namespace encryption | **Premium** only. **New or empty** namespaces. |
| **Recovery Services vault** ([[Recovery Services Vault]]) | Vault encryption settings | **New vaults**, before protecting items. **Can't revert** to PMK. Covers vault-standard and vault-archive tiers, **not the snapshot tier**. |
| **Log Analytics** ([[Azure Security Logging]]) | **Dedicated cluster** (CMK needs a dedicated cluster) | New or existing dedicated cluster |
| **Microsoft 365** ([[Microsoft 365 Customer Key]]) | **Customer Key** + data encryption policies (DEPs) | Not Azure CMK. A different product with its own onboarding. |

**What an Azure CMK typically needs** (Storage, SQL TDE, Synapse and others): a key in [[Key Vault]] or Managed HSM, **purge protection** (plus soft delete) on the vault, and a **[[Managed Identities|managed identity]]** for the service with **Get, WrapKey, UnwrapKey** on the key.

---

## Where Can You Add Double / Infrastructure Encryption?

| Service | Name in the portal | The two layers | When |
| --- | --- | --- | --- |
| **Azure Storage** | **Infrastructure encryption** | Service level (MMK **or** CMK) + infrastructure level (**always Microsoft's key**) | **Only at storage account creation** (or encryption scope creation). Can't enable or disable later. GPv2, premium block blob, premium page blob. |
| **Managed disks** | **Double encryption at rest** (DES type *platform and customer keys*) | Your CMK + an infrastructure layer with platform keys | Applies to OS/data disks, snapshots, images. **Not supported on Ultra Disk or Premium SSD v2.** |
| **Synapse workspace** | **Double encryption using a customer-managed key** | Platform keys (layer 1) + **your CMK** (layer 2) | **Only at workspace creation** |
| **Synapse workspace without CMK** | **TDE** on each dedicated SQL pool | Learn: "a service-managed key is used to provide **double encryption** for the data in the dedicated SQL pools" | Per pool, on or off |
| **Cosmos DB** | Customer-managed keys | Service-managed key + your CMK ("encrypted twice") | Transactional storage only |
| **Azure Data Explorer** | **Double encryption** (infrastructure encryption), Security tab of the create wizard | Data in the cluster's storage encrypted twice, two algorithms. The infrastructure layer uses Microsoft-managed keys. | **Only at cluster creation.** Can't be disabled afterwards. |
| **Log Analytics dedicated cluster** | Double encryption (`isDoubleEncryptionEnabled`) | Service level (MMK or CMK) + infrastructure level (**platform-managed keys**) | **Automatic** for clusters created from October 2020 in supported regions. **Can't be changed after the cluster is created.** |
| **Recovery Services vault** | Infrastructure-level encryption | Your CMK + an extra storage-infrastructure layer (**platform-managed keys**) | **Only if you first choose CMK** for the vault |
| **Event Hubs / Service Bus** | Infrastructure (double) encryption (`requireInfrastructureEncryption`) | CMK + infrastructure layer | Set **with CMK** in the ARM template. Event Hubs Premium/Dedicated, Service Bus Premium. CMK itself only on **new or empty** namespaces. |

### Not double encryption, but often confused with it

| Feature | What it actually does |
| --- | --- |
| **Encryption at host** | Encrypts the VM's **temp disk and OS/data disk caches** on the host, so data is encrypted **end to end** into Storage. Temp and ephemeral OS disks use platform keys. Caches follow the disk's key. **Can't be combined with Azure Disk Encryption.** |
| **Azure Disk Encryption (ADE)** | BitLocker/DM-Crypt **inside the guest OS**, keys in Key Vault. **Retires 15 Sept 2028**: new VMs use **encryption at host** (or confidential VMs). No in-place conversion |
| **Always Encrypted** (SQL, Cosmos DB) | **Client-side**, so the server and the DBA never see plaintext. That's encryption **in use**, not at rest. See [[Azure SQL Security]]. |
| **[[Double Key Encryption (DKE)]]** | Microsoft 365 **sensitivity labels** with a second key held **only by you**, so Microsoft can't decrypt that content |
| **[[Microsoft 365 Customer Key]]** | Your root keys for M365 data at rest. Learn says it "complements BitLocker disk encryption". |
| **[[Confidential Computing Enclaves]]** | Encryption **in use** (in memory) |

---

## Why architects choose it

- **CMK** answers a **compliance** requirement: "we must control and be able to **revoke** the key." It adds operational risk: lose or disable the key and the data is gone.
- **Infrastructure / double encryption** answers **defense in depth**: "if one algorithm or key is compromised, the data is still encrypted." It doesn't give you key control unless the second layer is your CMK (Pattern B).
- **Creation-time-only** settings (Storage infrastructure encryption, Synapse double encryption, ADX double encryption) must be decided **during design**. Adding one later means **a new resource + data migration**.

## When to use

- Regulation says the **customer** must own, rotate or revoke keys → **CMK**.
- Regulation or policy says data must be encrypted **twice** / with **two independent layers** → infrastructure or double encryption.
- Regulation says **both** → Pattern B services (Synapse, Cosmos DB) do it with one setting. Pattern A services need **CMK + infrastructure encryption** together.

## When NOT to use

- "Encrypt the data" with no key-control requirement → the default **MMK** already does this.
- Microsoft **must never** be able to decrypt → not CMK. Use [[Double Key Encryption (DKE)]] (M365) or client-side encryption / Always Encrypted / [[Confidential Computing Enclaves]].
- Hiding data from the DBA → Always Encrypted, not TDE with CMK.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **CMK vs. infrastructure encryption** | CMK = **who owns the key** (you). Infrastructure encryption = **how many layers** (one more, Microsoft's key). Independent switches in Pattern A services. |
| **Infrastructure encryption vs. double encryption** | Infrastructure encryption is **one way** to get double encryption (Storage, ADX, disks). In Synapse and Cosmos DB, double encryption comes from **CMK as layer 2**. |
| **Double encryption vs. Double Key Encryption (DKE)** | Double encryption = Azure at-rest layers. DKE = M365 sensitivity labels where one key never leaves you. |
| **Synapse workspace CMK vs. standalone dedicated SQL pool CMK** | Workspace: **Security tab at creation**, covers everything in the workspace. Standalone pool (formerly SQL DW): **TDE protector on the logical server**. |
| **Storage CMK vs. Storage infrastructure encryption** | CMK: **anytime**, your key, service level. Infrastructure: **creation only**, Microsoft key, infrastructure level. |
| **Encryption at host vs. double encryption at rest** | Host = temp disk and caches, end to end. Double encryption = two layers on the disks themselves. |
| **Azure CMK vs. M365 Customer Key** | Azure resources vs. Microsoft 365 workloads |

## Memory Hooks

| If the question says... | Think... |
| --- | --- |
| "**control / revoke / rotate** our own key" | **CMK** in Key Vault |
| "**second layer** of encryption", "**two different algorithms**" | **Infrastructure encryption** (Storage, ADX) |
| "storage account already exists, now needs infrastructure encryption" | **Create a new account** and migrate. Can't be added later. |
| "Synapse, **CMK + double encryption**" | **One setting**: workspace Security tab, **at creation** |
| "Synapse workspace already exists, needs double encryption" | **New workspace**. The setting can't be changed. |
| "dedicated SQL pool (formerly SQL DW), CMK" | **TDE protector on the logical SQL server** |
| "temp disk and cache encrypted too" | **Encryption at host** |
| "Microsoft can never decrypt" | **DKE** (M365) / client-side encryption, **not** CMK |
| "Event Hubs / Service Bus with CMK" | **Premium** (or Event Hubs Dedicated), new/empty namespace |

---

## Exam Tips

- **Creation-only**: Storage infrastructure encryption, Synapse double encryption, ADX double encryption, Log Analytics cluster double encryption, Recovery Services vault CMK (new vaults, before items are protected).
- **Infrastructure encryption needs CMK first** on Recovery Services vaults, Event Hubs and Service Bus. On Storage it doesn't: the service layer can stay on Microsoft's key.
- **Infrastructure encryption always uses a Microsoft-managed key**, even when the service layer uses CMK.
- **Synapse: CMK and double encryption are the same switch.**
- Every CMK needs **purge protection** and a managed identity with **Get / WrapKey / UnwrapKey**.
- Recovery Services vault CMK: **can't go back** to PMK.

## AZ-500 overlap

You know: Key Vault, soft delete and purge protection, TDE with CMK, storage CMK, disk encryption sets, ADE vs. SSE vs. encryption at host. SC-100 adds: choosing **which layer** meets a requirement, spotting **creation-time** decisions, and not confusing double encryption with DKE.

## What's new in SC-100

- Reading a compliance requirement and mapping it to **key control (CMK)** vs. **layer count (double/infrastructure)**.
- Analytics platforms (Synapse, ADX, Log Analytics) concentrate data, so their encryption decisions are architectural and often irreversible.

---

## Related Services

- [[Key Vault]]: where every CMK lives (Managed HSM for single-tenant FIPS 140-3 Level 3)
- [[Key Vault Secrets, Keys and Certificates]]: wrap/unwrap, rotation policy, versionless key URI, Crypto Service Encryption User
- [[Azure Synapse Analytics]]: workspace double encryption, dedicated pool TDE, data lake encryption
- [[Azure Storage Security]]: infrastructure encryption, encryption scopes
- [[SQL Data Protection (TDE, Ledger, TDS 8.0)]]: TDE protector, BYOK vs. CMK
- [[Azure SQL Security]]: Always Encrypted
- [[Azure Cosmos DB Security]]: CMK as a second layer
- [[Recovery Services Vault]]: backup CMK
- [[Azure Event Hubs]] · [[Azure Service Bus]]: Premium-only CMK
- [[Azure Security Logging]]: Log Analytics dedicated cluster CMK
- [[Microsoft 365 Customer Key]] · [[Double Key Encryption (DKE)]]: the Microsoft 365 equivalents
- [[Securing AI Services (Microsoft Foundry)]]: Foundry/Azure OpenAI keys (Microsoft-managed by default, CMK = BYOK, no double encryption)
- [[Data Classification and Protection]]: the CMK vs. MMK decision
- [[Confidential Computing Enclaves]]: encryption in use
- [[Managed Identities]]: how services reach the key
- [[Microsoft Cloud Security Benchmark (MCSB)]]: DP-4 (default encryption), DP-5 (CMK), DP-6 (key management)

---

## References

- [Encryption for Azure Synapse Analytics workspaces](https://learn.microsoft.com/en-us/azure/synapse-analytics/security/workspaces-encryption) — Microsoft Learn (read 2026-12-05)
- [TDE for Azure Synapse standalone dedicated SQL pools](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/transparent-data-encryption-tde-overview) — Microsoft Learn (read 2026-12-05)
- [Enable infrastructure encryption for double encryption of data (Storage)](https://learn.microsoft.com/en-us/azure/storage/common/infrastructure-encryption-enable) — Microsoft Learn (read 2026-12-05)
- [Server-side encryption of Azure managed disks](https://learn.microsoft.com/en-us/azure/virtual-machines/disk-encryption) — Microsoft Learn (read 2026-12-05)
- [TDE for Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-tde-overview) — Microsoft Learn (read 2026-12-05)
- [Customer-managed keys for Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-setup-customer-managed-keys) — Microsoft Learn (read 2026-12-05)
- [Double encryption for Azure Data Explorer](https://learn.microsoft.com/en-us/azure/data-explorer/cluster-encryption-double) — Microsoft Learn (read 2026-12-05)
- [Event Hubs customer-managed keys](https://learn.microsoft.com/en-us/azure/event-hubs/configure-customer-managed-key) — Microsoft Learn (read 2026-12-05)
- [Service Bus customer-managed keys](https://learn.microsoft.com/en-us/azure/service-bus-messaging/configure-customer-managed-key) — Microsoft Learn (read 2026-12-05)
- [Azure Backup encryption with CMK](https://learn.microsoft.com/en-us/azure/backup/encryption-at-rest-with-cmk) — Microsoft Learn (read 2026-12-05)
- [Azure Monitor customer-managed keys](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/customer-managed-keys) — Microsoft Learn (read 2026-12-05)
- [Log Analytics dedicated clusters](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-dedicated-clusters) — Microsoft Learn (read 2026-12-05)
- [Encryption of backup data in Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-encryption) — Microsoft Learn (read 2026-12-05)
- [Synapse security white paper: data protection](https://learn.microsoft.com/en-us/azure/synapse-analytics/guidance/security-white-paper-data-protection) — Microsoft Learn (read 2026-12-05)
- [Microsoft 365 Customer Key overview](https://learn.microsoft.com/en-us/purview/customer-key-overview) — Microsoft Learn (read 2026-12-05)
