---
tags:
  - sc100
type: service
domain:
  - ops-identity-compliance
aliases:
  - Managed identity
  - System-assigned managed identity
  - User-assigned managed identity
---

# Managed Identities

> [!IMPORTANT]
> - **An identity for an Azure resource, with no password to store or leak.** Azure handles it.
> - **System-assigned = one resource, deleted with it. User-assigned = shared, lives on its own.**
> - **It only proves who you are.** You still have to give it a role.
> - **Exam trap:** "Identity is on, but access is denied" → the **role assignment** is missing.

## Purpose

Lets code running on Azure get Entra tokens for other services without any stored credential. No extra cost.

---

## System-Assigned vs. User-Assigned

| | **System-assigned** | **User-assigned** |
| --- | --- | --- |
| Created | With the resource | On its own, first |
| Deleted | With the resource | Only when you delete it |
| Shared between resources | No | **Yes** |
| Roles granted before the resource exists | No | **Yes** |
| Best for | One resource with its own unique permissions, or logging **which resource** did something | Many identical or short-lived resources, strict approval processes |

**Microsoft's general recommendation:** user-assigned.

## The Hidden Risk

**Anyone who can run code on the resource can use its identity.** Someone who can edit a Logic App or run commands on a VM gets every permission that identity holds. Scope the identity tightly, and limit who can change the resource or assign the identity.

---

## Why Architects Choose It

- Removes a common leak: secrets in code and configuration.
- Works with any service that accepts Entra tokens: Storage, SQL, [[Key Vault]], [[Azure Cosmos DB Security|Cosmos DB]], your own APIs.
- Fewer identities and role assignments when resources share one.

## When to Use

- App Service, Functions, VMs, Logic Apps or AKS calling Azure services.
- Reading a secret from Key Vault without storing another secret.
- [[Playbooks and Automation Rules|Sentinel playbooks]] and [[Azure Automation]] runbooks.

## When NOT to Use

- Code outside Azure (GitHub Actions, another cloud) → [[Workload Identity Federation]]. Servers connected with [[Azure Arc]] do get one.
- Kubernetes pods that each need their own identity → Microsoft Entra Workload ID ([[Container and Kubernetes Security]]).
- People signing in → user accounts.

---

## Exam Tips

- "Azure resource to Azure resource, no credentials" → **managed identity**.
- "Hundreds of VMs need the same access" → **user-assigned**.
- "The identity must be deleted with the VM" → **system-assigned**. Old role assignments still need cleaning up.
- "Access needed before the resource is deployed" → **user-assigned**.
- Identity is on but access is denied → the **role assignment** is missing.

## AZ-500 Overlap

You've configured these in AZ-500. SC-100 asks which type fits, and what happens if the resource is compromised.

## What's New in SC-100

- Named in the outline as workload identities for Azure resources.
- Treat "who can run code here?" as part of the identity design.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Managed identity vs. service principal with a secret** | Azure owns the credential vs. you own a secret or certificate. |
| **Managed identity vs. [[Workload Identity Federation]]** | Runs on Azure vs. runs somewhere else that can issue its own token. |
| **Managed identity vs. Key Vault secret** | No secret at all vs. a secret stored safely. Use a stored secret only when the target can't accept Entra tokens. |
| **Managed identity vs. gMSA** | Azure resources and Entra ID vs. Windows services and on-premises AD. |

---

## Keywords

- Secretless, no credentials in code
- System-assigned, user-assigned, service principal, workload identity
- Blast radius, role assignment

---

## Related Services

- [[Identity and Access Management (IAM)]]
- [[Microsoft Graph]] — granting Graph app roles to a managed identity for automation
- [[ACR Tasks]] — task identity to pull from other registries and read Key Vault secrets
- [[Workload Identity Federation]]
- [[Key Vault]]
- [[Key Vault Secrets, Keys and Certificates]] — which data-plane role the identity needs (Secrets User, Crypto Service Encryption User)
- [[Entra ID]]
- [[Azure App Service]]
- [[Azure Functions]]
- [[Logic Apps]]
- [[Azure Storage Security]]
- [[Azure SQL Security]]
- [[Container and Kubernetes Security]]

---

## References

- [What are managed identities?](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) — Microsoft Learn
- [Managed identity best practices](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identity-best-practice-recommendations) — Microsoft Learn
- [[Exam Objectives]]
