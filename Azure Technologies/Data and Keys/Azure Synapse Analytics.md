---
tags:
  - sc100
type: service
domain:
  - apps-data
aliases:
  - Synapse
  - Synapse Analytics
  - Synapse security baseline
  - Azure Synapse Analytics security baseline
---

# Azure Synapse Analytics

> [!IMPORTANT]
> - **Synapse = one workspace that holds a data lake plus several engines that query it** (SQL, Spark, Data Explorer) and pipelines that move data in.
> - **Encryption in Synapse has four places:** the **workspace** (double encryption with your CMK, only at creation), each **dedicated SQL pool** (TDE), the **data lake storage account** (its own CMK + infrastructure encryption), and **TLS** in transit.
> - **In Synapse, "CMK" and "double encryption" are ONE setting.** Your CMK **is** the second layer.
> - **Data lake files are protected by the storage account's own settings**, not the workspace switch.
> - **Exam trap:** The managed VNet and CMK double encryption can be chosen **only when the workspace is created**.

## Purpose

Microsoft's analytics workspace (dedicated + serverless SQL pools, Apache Spark pools, Data Explorer pools, pipelines). This note covers **every security technology in its MCSB security baseline**: network, identity, privileged access, data protection, policy, threat detection, logging, backup.

---

## What Synapse Is, Simply

Think of a **factory for data**:

| Part | Plain words | Where the data sits |
| --- | --- | --- |
| **Workspace** | The factory building. Security settings live here. | — |
| **Primary storage (ADLS Gen2)** | The **warehouse floor / data lake**: files (CSV, Parquet, Delta) | An **Azure Storage account** you link at creation |
| **Dedicated SQL pool** | A **reserved data warehouse**: you pay for fixed compute, and tables are stored **inside the pool** | Inside the pool (formerly "Azure SQL Data Warehouse") |
| **Serverless SQL pool** | **Pay-per-query SQL** over files in the lake. Built in and always there. Stores no tables of its own. | Reads the lake |
| **Apache Spark pool** | Big-data / Python / notebooks over the lake | Reads/writes the lake |
| **Data Explorer pool** | Fast log and telemetry analytics | Its own storage |
| **Pipelines + integration runtimes** | **Conveyor belts**: copy and transform data in from other sources (same engine as Data Factory) | Moves data. Stores datasets/linked-service definitions. |
| **Synapse Studio** | The web UI where people build and run all of the above | — |

Two flavours of "dedicated SQL pool" matter for encryption questions:

- **Dedicated SQL pool in a Synapse workspace**: encryption follows the **workspace** settings.
- **Standalone dedicated SQL pool (formerly SQL DW)**: lives on a **logical SQL server**, so encryption follows **Azure SQL** rules (TDE protector on the server).

---

## Why architects choose it

- Analytics platforms **concentrate sensitive data** from many sources, so Synapse is a top DSPM / data-exfiltration concern.
- Most security features are **customer-configured and off by default**: managed VNet, private endpoints, CMK, [[Azure SQL Security|Defender for SQL]], auditing, Entra-only auth. Designing them in is the architect's job.
- Two irreversible **creation-time decisions** (managed VNet, double encryption with CMK) must be made up front.

---

## Security profile (from the baseline)

| Attribute | Value |
| --- | --- |
| Product category | Analytics |
| Customer access to host/OS | **No access** (PaaS) |
| Deployable into customer VNet | **True** (Managed workspace VNet) |
| Stores customer content at rest | **True** |

---

## Baseline controls → technologies

| MCSB control | Feature | Supported | Default | Responsibility |
| --- | --- | --- | --- | --- |
| **NS-1** Network segmentation | Virtual Network integration (Managed workspace VNet) | ✅ | Off | Customer |
| NS-1 | NSG support | ✅ | Off | Customer |
| **NS-2** Secure cloud services | Azure Private Link (private endpoints, Private Link Hubs) | ✅ | Off | Customer |
| NS-2 | Disable public network access (toggle + IP firewall rules) | ✅ | Off | Customer |
| **IM-1** Centralized identity | Entra ID auth for data plane | ✅ | Off | Customer |
| IM-1 | Local auth (SQL auth) for data plane | ✅ | Off | Customer (**restrict/disable**) |
| **IM-3** App identities | [[Managed Identities\|Managed identities]] | ✅ | **On** | Microsoft |
| IM-3 | Service principals | ✅ | **On** | Microsoft |
| **IM-7** Conditional access | Conditional Access for data plane | ✅ | Off | Customer |
| **IM-8** Credentials/secrets | Key Vault integration for secrets (linked services, `mssparkutils`) | ✅ | Off | Customer |
| **PA-1** Limit privileged users | Local admin accounts (SQL admin) | ✅ | Off | Customer (emergency use only) |
| **PA-7** Least privilege | **Azure RBAC for data plane** | ❌ | N/A | **Synapse RBAC** handles the data plane |
| **PA-8** Cloud provider support access | Customer Lockbox | ✅ | Off | Customer |
| **DP-1** Discover/classify | Sensitive data discovery & classification (Purview, SQL Data Discovery & Classification) | ✅ | Off | Customer |
| **DP-2** Monitor threats to data | DLP / Advanced Threat Protection (Defender for SQL) | ✅ | Off | Customer |
| **DP-3** Encrypt in transit | TLS | ✅ | **On** | Microsoft |
| **DP-4** Encrypt at rest (default) | Platform-managed keys | ✅ | **On** | Microsoft |
| **DP-5** CMK when required | Data at rest with CMK (workspace double encryption) | ✅ | Off | Customer |
| **DP-6** Key management | Key Vault for keys/secrets/certs | ✅ | Off | Customer |
| **AM-2** Approved services | Azure Policy support | ✅ | Off | Customer |
| **LT-1** Threat detection | Microsoft Defender for SQL | ✅ | Off | Customer |
| **LT-4** Logging | Azure resource logs / SQL auditing | ✅ | Off | Customer |
| **BR-1** Backups | **Azure Backup** | ❌ | N/A | — |
| BR-1 | Service-native backup (dedicated SQL pool restore points) | ✅ | Off | Customer |

> Baseline is based on **MCSB v1.0** and Learn warns it "may contain outdated guidance". See [[Microsoft Cloud Security Benchmark (MCSB)]].

---

## Network security

### Managed workspace VNet (NS-1)

- Chosen **at workspace creation** (Networking tab → *Enable managed virtual network*). It **can't be added or removed later**.
- Benefits:
  - Synapse manages the VNet.
  - **No inbound NSG rules** needed for Synapse management traffic, so misconfigured NSGs can't break the service.
  - **No Spark subnet sizing** for peak load.
  - With **managed private endpoints**, it **protects against data exfiltration**.
- **Data integration + Spark** run inside it. Each Spark cluster gets its **own subnet** (user-level isolation).
- **Dedicated and serverless SQL pools are multitenant** and sit **outside** the managed VNet. Intra-workspace traffic to them uses **auto-created private links**.
- **Managed private endpoints only exist in workspaces with a managed VNet.**

### Data Exfiltration Protection (DEP)

- "Allow outbound data traffic only to approved targets" = **Yes**. Outbound only via **managed private endpoints**.
- Approved targets: same Entra tenant by default. **Add other Entra tenants** explicitly.
- Use the **Managed VNet Integration Runtime (VNET IR)** for pipelines/linked services. A public **Azure IR** reference in a DEP workspace bypasses the model (known issue, UI warning).
- Need public outbound → use a **non-DEP workspace** instead of mixing.

### Public network access + firewall (NS-2)

- **Disable public network access** → connect **only via private endpoints**. Can be changed during or after creation. Firewall rules are kept but **greyed out** and inactive.
- **IP firewall rules** apply when public access is enabled.
- With public access disabled: Git mode still works, but **Publish (Live mode) is blocked**. A **self-hosted IR** still communicates (no private link from SHIR to the control plane).
- **Private Link Hubs** provide private access to **Synapse Studio**.
- **Minimal TLS**: serverless and dev endpoints are **TLS 1.2+**. Workspace dedicated SQL defaults to 1.2+ (can't go below 1.2 after **March 31, 2025**).
- **Connection policy** is fixed at **Default** (Redirect inside Azure, Proxy outside).
- No Azure Policy currently prevents changes to Synapse networking settings.

### NSG (NS-1)

- Use NSGs to restrict and monitor traffic on your subnets (e.g. keep management ports away from untrusted networks).

---

## Identity and privileged access

| Topic | Guidance |
| --- | --- |
| **Entra ID auth** (IM-1) | Make **Entra ID the default** for data plane access. Policy: *An Azure AD administrator should be provisioned for SQL servers*. |
| **SQL auth / local admin** (IM-1, PA-1) | **Restrict or disable**. Keep the SQL admin for **emergency use only**. |
| **Managed identity / service principals** (IM-3) | Enabled by default. The workspace **system-assigned managed identity** accesses storage and Key Vault. |
| **Conditional Access** (IM-7) | Applies to Synapse data plane: location, risky sign-in, managed device. See [[Conditional Access]]. |
| **Secrets** (IM-8) | Store in [[Key Vault]], reference from linked services/`mssparkutils`. Never embed in code. |
| **Customer Lockbox** (PA-8) | Approve or reject Microsoft support access to your data |

### Azure RBAC vs. Synapse RBAC vs. SQL permissions

| Layer | Controls |
| --- | --- |
| **Azure RBAC** | **Management plane**: create/update/delete the workspace, SQL pools, Spark pools, integration runtimes |
| **Synapse RBAC** | **Workspace content**: publish code artifacts, run code on Spark/IR, use credentials/linked services, monitor/cancel jobs. Managed in **Synapse Studio → Manage hub**. |
| **SQL security** | **Primary control for SQL pools** (logins, users, GRANT). Synapse RBAC gives only limited SQL control. |

- Synapse RBAC scopes: **workspace** (top, inherited) → Spark pool, integration runtime, linked service, credential. **Additive** model.
- **Synapse Administrator** assigns roles. The workspace creator gets it automatically. Anyone who can manage **Azure RBAC role assignments** on the workspace can also recover Synapse RBAC.
- Personas: administrators, developers (author but not publish/run on prod), operators (monitor, no code access), security staff (manage endpoints without code/data access).

---

## Data protection

### Encryption: every place you can add it

> [!TIP]
> - **Workspace switch at creation = your CMK as layer 2 over everything in the workspace.** Miss it and you need a **new workspace**.
> - **Dedicated SQL pool = turn TDE on per pool.**
> - **Data lake = storage account settings.** CMK anytime, **infrastructure encryption only when the storage account is created.**
> - Wider map across Azure: [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]].

```
Synapse workspace
│
├─ ① Workspace encryption (covers SQL pools, Spark, Data Explorer, pipelines)
│     Layer 1: platform-managed key ............ always on, Microsoft
│     Layer 2: YOUR customer-managed key ....... "double encryption using a CMK"
│              set on the Security tab AT CREATION ONLY, key lives in Key Vault
│
├─ ② Each dedicated SQL pool: TDE ........ off by default, turn on per pool
│     • workspace WITHOUT CMK → TDE uses a service-managed key
│       (Learn calls this "double encryption" for the pool)
│     • workspace WITH CMK    → still enable encryption per pool
│
├─ ③ Primary ADLS Gen2 storage account (lake files, Spark tables, serverless SQL reads)
│     • Microsoft-managed key ............ default
│     • Customer-managed key ............. storage account → Encryption, anytime
│     • Infrastructure encryption ........ 2nd layer, Microsoft key, ONLY at
│                                          storage account creation
│
└─ ④ In transit: TLS 1.2+ ............... on by default

Standalone dedicated SQL pool (formerly SQL DW), not in a workspace:
   TDE + CMK = TDE protector on the LOGICAL SQL SERVER (all its databases inherit it),
   TDE must be enabled manually.
```

| I want... | Where | When |
| --- | --- | --- |
| **My own key** (CMK) for workspace data | Workspace → **Security tab** → *Enable double encryption using a customer-managed key* → pick a Key Vault key | **Workspace creation only** |
| **Double encryption** for workspace data | **The same setting.** CMK is the second layer. | Workspace creation only |
| Encrypt a **dedicated SQL pool** | **TDE** on that pool (portal or `ALTER DATABASE … SET ENCRYPTION ON`). A paused pool must be resumed first. | Anytime, per pool |
| **My own key** for **data lake files** | **Storage account** → Encryption → customer-managed key | Anytime |
| **Infrastructure / double encryption** for **data lake files** | **Storage account** → *Enable infrastructure encryption* | **Storage account creation only** |
| CMK for a **standalone** dedicated SQL pool (formerly SQL DW) | **Logical SQL server** → TDE protector = Key Vault key | Anytime |
| **Change/rotate** the workspace key | Workspace → **Encryption** page | Anytime (the on/off setting can't change) |

#### Decoding the exam question

> *"Synapse workspace with a SQL pool. Where do you configure the customer-managed key, and where do you configure double encryption?"*

1. **Is it a workspace or a standalone pool (formerly SQL DW)?** Workspace → workspace Security tab. Standalone → logical server TDE protector.
2. **Workspace:** CMK and double encryption are **the same switch** on the workspace, and **only at creation**. The key itself lives in **[[Key Vault]]** (same region, purge protection). The workspace's managed identity gets Get / Wrap / Unwrap.
3. **"Infrastructure encryption" in an option?** That's a **storage account** setting (the data lake), and **only at storage account creation**.
4. **"Existing workspace" in the question?** Learn: the setting "cannot be changed after the workspace is created". So the only route is **a new workspace** and moving the data.
5. **TDE** is set **per dedicated SQL pool**, not on the workspace.

#### Full detail

| Layer | Detail |
| --- | --- |
| **In transit** (DP-3) | On by default (Microsoft) |
| **At rest, platform keys** (DP-4) | On by default |
| **Double encryption with CMK** (DP-5) | 2nd layer with a **customer-managed key in Key Vault**. Chosen **at workspace creation** (Security tab) and **can't be changed later**. One key encrypts **all** workspace data: dedicated + serverless SQL pools, Data Explorer pools, Spark pools, pipelines/IR/datasets. |
| Key requirements | **RSA 2048/3072** or **RSA-HSM**. No EC/oct-HSM. Key Vault in the **same region**, **purge protection enabled**. |
| Key permissions | Workspace managed identity needs **Get, WrapKey, UnwrapKey** (access policy "Application-only" or Key Vault RBAC) |
| Activation | System-assigned MI → workspace **Pending** until you grant key access and **activate**. **User-assigned MI** avoids phased activation (not when Key Vault is behind a firewall). |
| Rotation | Synapse **doesn't auto re-encrypt** on new key versions. Switch to a temp key → wait 15–30 min → switch back. **Keep old key versions enabled/unexpired** until all **dedicated SQL pools are online** and re-encrypted. Offline pools can't resume otherwise. |
| **TDE** | Policy: *TDE on SQL databases should be enabled*. In workspaces **without** double encryption, **TDE with service-managed key** can be toggled per dedicated SQL pool, and Learn says this key "is used to provide double encryption for the data in the dedicated SQL pools". In CMK workspaces, "each dedicated pool is not enabled for encryption by default", so enable it per pool. See [[SQL Data Protection (TDE, Ledger, TDS 8.0)]]. |
| **Primary storage (ADLS Gen2)** | **Not** in Learn's list of components the workspace key encrypts. The Synapse security white paper: the analytic runtimes "don't have any permanent storage and rely on Azure Storage encryption technologies", and SSE is on for ADLS Gen2 and "cannot be disabled". Use the storage account's own encryption: CMK (anytime) and **infrastructure encryption** (only at account creation, always a Microsoft key). See [[Azure Storage Security]]. |
| **Standalone dedicated SQL pool (formerly SQL DW)** | TDE protector set at the **logical server** and inherited by all its databases. Asymmetric key in Key Vault/Managed HSM. TDE must be **enabled manually**. |
| Key management (DP-6) | [[Key Vault]]: KEK/DEK hierarchy, rotation/revocation schedule, BYOK from on-prem HSM |

### Classification and threat protection

- **DP-1**: [[Purview]] scanning + **SQL Data Discovery & Classification** on dedicated SQL pools.
- **DP-2 / LT-1**: **Microsoft Defender for SQL** (Advanced Threat Protection: anomalous access, SQL injection), plus M365 or host-based DLP if required. Policy: *Azure Defender for SQL should be enabled…*. See [[Microsoft Defender for Cloud]].

---

## Governance, logging, backup

| Control | Technology |
| --- | --- |
| **AM-2** | [[Azure Policy]] built-ins for Synapse (audit/deny, deploy-if-not-exists) via Defender for Cloud regulatory compliance |
| **LT-4** | **Resource logs** + **SQL auditing** to Log Analytics/Storage/Event Hub → [[Microsoft Sentinel]]. See [[Azure Security Logging]]. |
| **BR-1** | **Azure Backup not supported.** Use **dedicated SQL pool native restore points / geo-backups**. |

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Azure RBAC vs. Synapse RBAC** | Azure RBAC = **manage the workspace resource** (control/management plane). Synapse RBAC = **use workspace content** (publish, run, credentials). Baseline: Azure RBAC for data plane = **not supported**. |
| **Managed VNet vs. customer VNet injection** | Synapse **manages** the VNet. You don't deploy Synapse into your own subnet. Must be enabled **at creation**. |
| **Managed private endpoint vs. private endpoint** | Managed PE = **outbound** from the Synapse managed VNet to data sources (DEP). Private endpoint / Private Link Hub = **inbound** private access to the workspace/Studio. |
| **Disable public access vs. IP firewall** | Disable = private endpoints only, firewall inactive. Firewall = allow-listed public IPs. |
| **Platform keys vs. CMK double encryption vs. TDE** | Platform = default layer 1. CMK = workspace-wide layer 2, set at creation. TDE (service-managed) = per-pool option in non-CMK workspaces. |
| **Workspace double encryption vs. storage infrastructure encryption** | Workspace: **your CMK** as layer 2 over SQL/Spark/Data Explorer/pipelines, set on the **workspace at creation**. Infrastructure: **Microsoft's key** as layer 2 on the **data lake storage account**, set at **storage account creation**. |
| **Workspace dedicated pool vs. standalone pool (formerly SQL DW)** | Workspace pool: workspace key + per-pool TDE. Standalone: **TDE protector on the logical SQL server**. |
| **Double encryption vs. [[Double Key Encryption (DKE)]]** | Synapse double encryption = two at-rest layers. DKE = Microsoft 365 labels, unrelated to Synapse. |
| **System- vs. user-assigned MI for CMK** | System-assigned = phased activation (Pending). User-assigned = no phased activation, but not with a firewalled Key Vault. |
| **Azure Backup vs. native restore points** | Azure Backup isn't supported. Use dedicated SQL pool restore points. |

---

## AZ-500 overlap

You know SQL firewall rules, private endpoints, TDE/CMK, Defender for SQL, Entra auth for SQL and auditing. SC-100 adds Synapse-specific architecture: **managed VNet + DEP**, **creation-time irreversibility**, **Synapse RBAC layer**, and using the **MCSB baseline** as a design checklist.

---

## What's new in SC-100

- Using **service security baselines** (MCSB) to design and assess PaaS data services. Exam objective: "data security for Azure SQL, **Azure Synapse Analytics**, [[Azure Cosmos DB Security|Cosmos DB]]".
- **Exfiltration-resistant analytics**: managed VNet + DEP + approved tenants + VNET IR.
- **Key ownership** with operational risk: CMK rotation can make pools inaccessible if old keys are disabled too early.

---

## Exam Tips

- Managed VNet and CMK double encryption → **only at workspace creation**.
- Managed private endpoints **require** a managed VNet.
- Prevent data exfiltration → **managed VNet + DEP (approved targets only)**.
- Data plane access control → **Synapse RBAC** (+ SQL permissions), **not Azure RBAC**.
- Backup → **not Azure Backup**. Use native restore points.
- CMK key vault → **purge protection** + same region. MI needs **Get/Wrap/Unwrap**.
- **CMK = double encryption** in Synapse: one switch, workspace Security tab, at creation.
- **Infrastructure encryption** → the **data lake storage account**, only at account creation.
- **TDE** → per **dedicated SQL pool**. Standalone pool (formerly SQL DW) → TDE protector on the **logical server**.
- Defender coverage → **Defender for SQL**.

---

## Keywords

- Azure Synapse Analytics, workspace, dedicated SQL pool, serverless SQL pool, Apache Spark pool, Data Explorer pool, integration runtime
- MCSB security baseline, NS-1, NS-2, IM-1, IM-3, IM-7, IM-8, PA-1, PA-7, PA-8, DP-1–DP-6, AM-2, LT-1, LT-4, BR-1
- Managed workspace virtual network, managed private endpoints, data exfiltration protection (DEP), approved Entra tenants, VNET IR
- Private Link Hubs, disable public network access, IP firewall rules, minimal TLS 1.2
- Microsoft Entra authentication, SQL authentication, Conditional Access, managed identity, mssparkutils
- Synapse RBAC, Synapse Administrator, Synapse Studio Manage hub, Azure RBAC (management plane)
- Customer Lockbox
- Double encryption, customer-managed key, purge protection, WrapKey/UnwrapKey/Get, workspace activation, user-assigned managed identity, key rotation
- Security tab, Encryption page, infrastructure encryption, ADLS Gen2 primary storage account, standalone dedicated SQL pool (formerly SQL DW), logical server TDE protector
- TDE, SQL Data Discovery & Classification, Purview, Defender for SQL, SQL auditing, resource logs
- Restore points, geo-backup, Azure Backup not supported

---

## Related Services

- [[Data Security Posture Management (DSPM)]] — exam objective: data security for Azure SQL / Synapse / Cosmos DB
- [[SQL Data Protection (TDE, Ledger, TDS 8.0)]]
- [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]]: where CMK, double and infrastructure encryption apply across Azure
- [[Azure Storage Security]]: data lake CMK and infrastructure encryption
- [[Azure SQL Security]]: standalone dedicated SQL pool follows Azure SQL rules
- [[Managed Identities]]: the workspace identity that reaches the CMK
- [[Microsoft Cloud Security Benchmark (MCSB)]]
- [[Private Link]]
- [[Network Security Group]]
- [[Key Vault]]
- [[Conditional Access]]
- [[Identity and Access Management (IAM)]] — Azure RBAC vs. data-plane roles
- [[Microsoft Defender for Cloud]] — Defender for SQL, regulatory compliance
- [[Azure Policy]]
- [[Purview]]
- [[Azure Security Logging]]
- [[Securing IaaS and PaaS Services]]

---

## Reading the Baseline

- It's built on **MCSB v1.0**, and Learn warns it "may contain outdated guidance". Use it for which controls exist, not for current product names.
- Its LT-1 text mentions Defender for Key Vault. The offering that applies to Synapse is **Defender for SQL**.
- Learn now tells people new to data warehousing to start with **Microsoft Fabric Data Warehouse**. Know Synapse for existing estates and older questions.

---

## References

- [Azure security baseline for Azure Synapse Analytics](https://learn.microsoft.com/en-us/security/benchmark/azure/baselines/azure-synapse-analytics-security-baseline) — Microsoft Learn (read 2026-10-20)
- [Managed virtual network — Azure Synapse](https://learn.microsoft.com/en-us/azure/synapse-analytics/security/synapse-workspace-managed-vnet) — Microsoft Learn
- [Azure Synapse Analytics encryption](https://learn.microsoft.com/en-us/azure/synapse-analytics/security/workspaces-encryption) — Microsoft Learn (re-read 2026-12-05)
- [TDE for standalone dedicated SQL pools (formerly SQL DW)](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/transparent-data-encryption-tde-overview) — Microsoft Learn (read 2026-12-05)
- [Storage infrastructure encryption](https://learn.microsoft.com/en-us/azure/storage/common/infrastructure-encryption-enable) — Microsoft Learn (read 2026-12-05)
- [Synapse role-based access control](https://learn.microsoft.com/en-us/azure/synapse-analytics/security/synapse-workspace-synapse-rbac) — Microsoft Learn
- [Azure Synapse connectivity settings](https://learn.microsoft.com/en-us/azure/synapse-analytics/security/connectivity-settings) — Microsoft Learn
- [[Exam Objectives]]
