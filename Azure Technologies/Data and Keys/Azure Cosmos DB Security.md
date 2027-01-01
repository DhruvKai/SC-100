---
tags:
  - sc100
type: service
domain:
  - apps-data
aliases:
  - Azure Cosmos DB
  - Cosmos DB
---

# Azure Cosmos DB Security

> [!IMPORTANT]
> - **Two separate sets of permissions:** one to manage the account, one to read the data. Being an account admin isn't the same as having a data role.
> - **Use Entra ID and managed identities. Account keys open everything.**
> - **Private endpoint plus public access off** is the normal network design.
> - **Exam trap:** **Azure Contributor** manages the account but has no Entra data role. "Can't read items" → add a **data plane role**.

## Purpose

The security controls of Azure Cosmos DB, Microsoft's globally distributed NoSQL database.

---

## Layers

| Layer | Use |
| --- | --- |
| **Network** | [[Private Link]] and public access off. [[Network Security Perimeter]] support is in preview. |
| **Manage the account** (control plane) | Azure RBAC |
| **Read and write items** (data plane) | **Cosmos DB's own data plane RBAC** |
| **Apps** | [[Managed Identities]] |
| **In transit / at rest** | TLS. Always encrypted at rest, customer-managed keys optional. |
| **In use** | **Always Encrypted** (client-side) |
| **Recovery** | **Continuous backup** with point-in-time restore |
| **Detection** | **Defender for Azure Cosmos DB**, for the **NoSQL API only** |

**Microsoft's advice:** use **different identities** for managing the account and for using the data.

---

## Why Architects Choose It

- Keys give full access with no name attached. RBAC gives least privilege and a log of who did what.
- Continuous backup lets you go back to the moment before a bad deletion.

## When to Use

- Global apps with non-relational data.
- Apps that must not hold database keys.

## When NOT to Use

- Relational data → [[Azure SQL Security]].
- Files and blobs → [[Azure Storage Security]].

---

## Exam Tips

- "Read items without account keys" → **data plane RBAC** with a managed identity.
- "Azure Contributor can't query items with Entra ID" → a **data plane role** is missing.
- "Detect suspicious access to Cosmos DB" → **Defender for Azure Cosmos DB** (part of Defender for Databases).
- "Restore to just before the mistake" → **continuous backup**.
- "Cosmos DB for MongoDB" plus Defender → check support. Learn lists only the NoSQL API.

## AZ-500 Overlap

AZ-500 covers encryption, firewalls and keys. Splitting control plane and data plane is the part to remember.

## What's New in SC-100

- The outline names data security for Azure Cosmos DB.
- Apply the same pattern as Storage and SQL: identity, network, encryption, detection, recovery.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Control plane vs. data plane RBAC** | Manage the account vs. read and write the data. |
| **Account keys vs. data plane RBAC** | Full access, no identity vs. named identity, least privilege. |
| **Cosmos DB vs. Azure SQL security** | Same ideas. SQL also has row-level security, masking and Ledger. |

---

## Keywords

- Data plane RBAC, account key, continuous backup
- Defender for Databases, NoSQL

---

## Related Services

- [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] — CMK is a second layer on top of service-managed keys
- [[Azure SQL Security]]
- [[Azure Storage Security]]
- [[Managed Identities]]
- [[Private Link]]
- [[Cloud Workload Protection (CWPP)]]
- [[Data Security Posture Management (DSPM)]]
- [[Key Vault]]

---

## References

- [Secure your Azure Cosmos DB for NoSQL account](https://learn.microsoft.com/en-us/azure/cosmos-db/security) — Microsoft Learn
- [Defender for Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-defender-for-cosmos) — Microsoft Learn
- [[Exam Objectives]]
