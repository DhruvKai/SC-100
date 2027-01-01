---
tags:
  - sc100
type: service
domain:
  - apps-data
aliases:
  - Azure SQL
  - Azure SQL Database
  - Azure SQL Managed Instance
---

# Azure SQL Security

> [!IMPORTANT]
> - **Work from the outside in: network → sign-in → permissions → detection → encryption.**
> - **Row-level security hides rows. Dynamic masking hides characters. Always Encrypted hides it even from the DBA.**
> - **SQL Database = one database, reached through a firewall or Private Link. Managed Instance = a whole server inside your VNet.**
> - **Exam trap:** **Dynamic data masking** isn't encryption, and admins see through it. "Even admins can't see it" → **Always Encrypted**.

## Purpose

The security layers of Azure SQL Database and Azure SQL Managed Instance. Encryption features have their own note: [[SQL Data Protection (TDE, Ledger, TDS 8.0)]].

---

## Layers

| Layer | Use |
| --- | --- |
| **Network** | SQL Database: [[Private Link]], public access off, IP and VNet rules. Managed Instance: deployed into your VNet. |
| **Sign-in** | **Entra ID** (MFA, Conditional Access, [[Managed Identities]] for apps) instead of SQL logins |
| **Permissions** | Database roles with least privilege, **row-level security** |
| **Detection** | Auditing to Storage, Log Analytics or Event Hubs. **Defender for SQL** for SQL injection and brute force. |
| **Encryption** | TLS in transit, TDE at rest (on by default), Always Encrypted in use |
| **Integrity** | Ledger |

## Who Must Not See the Data?

| Requirement | Feature |
| --- | --- |
| Sales staff see **only their own region's rows** | **Row-level security** |
| Support staff see **only the last 4 digits** | **Dynamic data masking** |
| **DBAs must not read** the column at all | **Always Encrypted** |
| Someone steals the **backup file** | **TDE** |
| Prove that nobody **changed** the records | **Ledger** |

---

## Why Architects Choose It

- Each feature answers a different "who are we hiding it from?" question.
- Entra sign-in brings MFA and removes stored passwords from connection strings.
- Audit records can go straight to [[Microsoft Sentinel]]'s workspace.

## When to Use

- Any Azure SQL workload with personal, financial or health data.
- Moving SQL Server to Azure with as few changes as possible → Managed Instance.

## When NOT to Use

- Non-relational data → [[Azure Cosmos DB Security]].
- Analytics platforms → [[Azure Synapse Analytics]].
- Finding sensitive columns across the whole estate → [[Data Security Posture Management (DSPM)]].

---

## Exam Tips

- "Without changing the application" plus "hide part of the value" → **dynamic data masking**. It isn't strong protection: privileged users still see the data.
- "Administrators can't view" → **Always Encrypted**.
- "Users see only their own records" → **row-level security**.
- "Detect SQL injection attempts" → **Defender for SQL** (part of Defender for Databases). "Block them at the web tier" → [[Azure Web Application Firewall|WAF]].
- "Protect SQL with Defender for Endpoint" → **wrong** for Azure SQL, because there is no device. For SQL on a VM, Defender for Endpoint covers **only the machine**. The SQL itself always needs **Defender for Databases** ([[Defender for Cloud vs Defender for Endpoint#Which Defender Protects SQL|which Defender for SQL]]).
- "Only the app subnet may reach the database" → [[Service Endpoint vs Private Endpoint vs Private Link#6. App Subnet and Database Subnet|App Subnet and Database Subnet]].
- "App connects without a password" → **managed identity**.

## AZ-500 Overlap

Most features are AZ-500. The skill is choosing the right one from the requirement.

## What's New in SC-100

- The outline names data security for Azure SQL.
- Watch who the data is hidden from. That word decides the answer.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Dynamic data masking vs. Always Encrypted** | Hides it in the **results** for ordinary users vs. encrypts it so even admins can't read it. |
| **Row-level security vs. dynamic masking** | Which **rows** vs. which **characters**. |
| **Auditing vs. Defender for SQL** | Records what happened vs. alerts on what looks like an attack. |
| **SQL Database vs. Managed Instance (network)** | Public endpoint you restrict vs. inside your VNet. Firewall rules don't apply to Managed Instance. |

---

## Keywords

- Row-level security, dynamic data masking, Always Encrypted
- Entra authentication, auditing, Defender for SQL
- Managed Instance, private endpoint

---

## Related Services

- [[Defender for Cloud vs Defender for Endpoint]]
- [[Service Endpoint vs Private Endpoint vs Private Link]]
- [[SQL Data Protection (TDE, Ledger, TDS 8.0)]]
- [[Data Classification and Protection]]
- [[Managed Identities]]
- [[Private Link]]
- [[Cloud Workload Protection (CWPP)]]
- [[Azure Cosmos DB Security]]
- [[Azure Synapse Analytics]]
- [[Network Security Perimeter]]

---

## References

- [Azure SQL security overview](https://learn.microsoft.com/en-us/azure/azure-sql/database/security-overview?view=azuresql) — Microsoft Learn
- [[Exam Objectives]]
