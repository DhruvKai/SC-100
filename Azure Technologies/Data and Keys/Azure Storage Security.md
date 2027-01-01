---
tags:
  - sc100
type: service
domain:
  - apps-data
aliases:
  - Azure Storage
  - Blob Storage security
  - Storage account security
---

# Azure Storage Security

> [!IMPORTANT]
> - **Sign in with Entra ID, not with the account key.** The key opens everything and doesn't say who used it.
> - **SAS = a temporary pass.** The best kind is a **user delegation SAS**, because it's backed by Entra ID.
> - **Soft delete = undo. Immutable = nobody can change or delete it, not even an admin.**
> - **Exam trap:** a **resource lock** protects the storage **account**. Only **immutable storage** protects the **files** inside it ([[Immutable Vault vs Resource Lock]]).

## Purpose

How to control who can reach data in Azure Storage, from where, and how it survives deletion or ransomware.

---

## Ways In, Best to Worst

| Method | Why |
| --- | --- |
| **Entra ID + RBAC** ([[Managed Identities]] for apps) | Named identity, least privilege, Conditional Access for people |
| **User delegation SAS** | Temporary, signed with Entra credentials |
| **Service SAS with a stored access policy** | Can be revoked by changing the policy |
| Service SAS without a policy | **Can't be revoked** on its own. Keep it to one hour or less. |
| Account key (Shared Key) | Full access, no identity. **Disallow it** if you can. |
| Anonymous access | Turn it off |

## Layers

| Layer | Setting |
| --- | --- |
| **Network** | [[Private Link]], public access off, firewall, [[Network Security Perimeter]] |
| **In transit** | Require secure transfer, minimum TLS version |
| **At rest** | Always encrypted. Customer-managed key if you must control it (anytime). Infrastructure encryption for a second layer (Microsoft key, **only at account creation**). See [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)\|encryption at rest options]]. |
| **Recovery** | Soft delete for blobs **and** containers, versioning |
| **Ransomware** | **Immutable storage** (WORM): time-based retention or legal hold |
| **Detection** | **Defender for Storage**: malware scanning, unusual access, sensitive data threats |

**A resource lock protects the account, not the data inside it.**

---

## Why Architects Choose It

- Storage holds backups, logs and exports, so it's a target for both theft and ransomware.
- Identity, network and recovery controls each stop a different attack. A good design has all three.

## When to Use

- Any storage account holding business data.
- Accepting file uploads from outsiders: use malware scanning.
- Keeping logs or records that nobody may alter: use immutability.

## When NOT to Use

- Surviving a region failure → [[Azure Storage Redundancy]]. Copies don't protect against deletion.
- Finding which accounts hold sensitive data → [[Data Security Posture Management (DSPM)]].
- Storing passwords or keys → [[Key Vault]].

---

## Exam Tips

- "Records can't be changed or deleted for 7 years" → **immutable blob storage, time-based retention**.
- "Until the court case ends" → **legal hold**.
- "Give a partner access to one file for a day" → **user delegation SAS**.
- "Block all key-based access" → **disallow Shared Key authorization**.
- "Scan uploaded files for malware" → **Defender for Storage**.
- "Data can't be read even if Microsoft's layer is compromised" → client-side encryption.

## AZ-500 Overlap

You've configured SAS, keys, firewalls and encryption. SC-100 asks for the combination, and why.

## What's New in SC-100

- The outline names data security for Azure Storage and Microsoft Defender for Storage.
- Choose controls by the attack they stop.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **User delegation SAS vs. service SAS** | Signed with Entra credentials vs. signed with the account key. |
| **Soft delete vs. immutable storage** | Brings data back after deletion vs. prevents the deletion. |
| **Time-based retention vs. legal hold** | Fixed period vs. until someone removes it. |
| **Resource lock vs. immutability** | Protects the **account** from deletion vs. protects the **data**. |
| **Defender for Storage vs. Defender CSPM** | Attacks and malware now vs. sensitive data discovery and exposure. |

---

## Keywords

- User delegation SAS, stored access policy, Shared Key
- Immutable, WORM, legal hold, soft delete
- Malware scanning, secure transfer, public network access

---

## Related Services

- [[Service Endpoint vs Private Endpoint vs Private Link]]
- [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] — CMK vs. infrastructure encryption across services
- [[Managed Identities]]
- [[Private Link]]
- [[Network Security Perimeter]]
- [[Azure Storage Redundancy]]
- [[Key Vault]]
- [[Cloud Workload Protection (CWPP)]]
- [[Ransomware Resiliency and BCDR]]
- [[Data Classification and Protection]]
- [[Data Security Posture Management (DSPM)]]

---

## References

- [Security recommendations for Blob storage](https://learn.microsoft.com/en-us/azure/storage/blobs/security-recommendations) — Microsoft Learn
- [Defender for Storage](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-storage-introduction) — Microsoft Learn
- [[Exam Objectives]]
