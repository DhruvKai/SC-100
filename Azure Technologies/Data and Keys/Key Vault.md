---
tags:
  - sc100
type: cheat-sheet
domain:
  - ops-identity-compliance
  - apps-data
aliases:
  - Managed HSM
  - Azure Key Vault
---

# Azure Key Vault

> [!IMPORTANT]
> - **A safe for three things: secrets** (passwords you read), **keys** (used inside the safe, never taken out) and **certificates**.
> - **Soft delete = a recycle bin. Purge protection = nobody can empty the bin early**, not even an admin.
> - **Key Vault = shared building. Managed HSM = your own building.**
> - Apps open it with a **[[Managed Identities|managed identity]]**, so no password is stored anywhere.
> - **Exam trap:** **Soft delete alone isn't enough** against a bad admin. You also need **purge protection**.

Stores and manages secrets, keys, and certificates centrally, backed by HSM-grade protection at the Premium/Managed HSM tiers. The customer-managed-key (CMK) architecture decision itself is covered in [[Data Classification and Protection]] — this page is the vault mechanism underneath it.

## Core Capabilities

- **Three object types**, each with a distinct purpose: **Secrets** (connection strings, API keys, passwords — opaque blobs the app retrieves), **Keys** (cryptographic keys used for encrypt/decrypt/sign/verify operations, the key material itself never leaves the vault), **Certificates** (TLS/client certs, with Key Vault handling renewal and tying the private key to a managed key object). Every component in detail — key types and operations, rotation policy, BYOK, certificate policy and issuers, the full data-plane role list, backup limits, Event Grid events — is in [[Key Vault Secrets, Keys and Certificates]].
- **Service tiers** — **Standard** (software-protected keys), **Premium** (HSM-protected keys, FIPS 140-3 Level 3), and **Managed HSM** (a separate resource type: a dedicated, single-tenant pool of FIPS 140-3 Level 3 HSMs giving full administrative control over the HSM itself) — an escalating compliance/isolation ladder, not just a pricing tier. Full HSM background and the two additional non-Key-Vault HSM services (Cloud HSM, Payment HSM) are below.
- **Soft-delete** — deleted objects (and now entire vaults) are retained for a configurable period (7–90 days) before permanent purge; this is mandatory on all vaults, not an opt-in setting anymore.
- **Purge protection** — during the soft-delete retention window, blocks *permanent* deletion even by an Owner/Global Admin — the specific control that stops a compromised or malicious admin from destroying key material outright (see [[Ransomware Resiliency and BCDR]]).
- **Access model** — Azure RBAC (recommended) with vault-specific data-plane roles (**Key Vault Administrator**, **Key Vault Secrets User**, **Key Vault Crypto Officer/User**, **Key Vault Reader**) vs. the legacy **vault access policy** model, which grants all-or-nothing permissions per vault with no per-object scoping.
- **Network security** — firewall rules (trusted Microsoft services, selected VNets) and Private Link; full mechanism detail in [[Private Link]] and [[Securing IaaS and PaaS Services]], not repeated here.
- **Managed identity** is the recommended way for an app to authenticate to Key Vault — full comparison against service principals in [[Identity and Access Management (IAM)]].

## Architecture

```mermaid
flowchart TD
    Vault["Key Vault<br/>(Standard / Premium)"] --> Secrets["Secrets"]
    Vault --> Keys["Keys"]
    Vault --> Certs["Certificates"]
    HSM["Managed HSM<br/>(dedicated FIPS 140-3 Level 3 pool)"] -.->|higher isolation, full HSM admin| Vault

    App["App / service<br/>(managed identity)"] -->|authN, no stored secret| Vault
    Vault -->|RBAC or access policy| Access["Data-plane access control"]
    Vault --> SoftDelete["Soft-delete (mandatory)<br/>+ purge protection"]
```

---

## Hardware Security Modules (HSM) and the Full Tier Ladder

An HSM is dedicated, tamper-resistant/tamper-evident hardware purpose-built to generate, store, and use cryptographic keys — key material is created and used *inside* the device and never exported in plaintext, even to the service operating it. Azure offers HSM-backed protection across **four** distinct services, forming a ladder from shared to dedicated:

```mermaid
flowchart LR
    Std["Key Vault Standard<br/>(software keys, no HSM)"] --> Prem["Key Vault Premium<br/>(shared HSM pool, FIPS 140-3 L3)"]
    Prem --> MHSM["Key Vault Managed HSM<br/>(dedicated HSM pool, PaaS-managed,<br/>FIPS 140-3 L3)"]
    MHSM --> Ded["Azure Cloud HSM<br/>(single-tenant cluster, full HSM admin,<br/>PKCS#11 / JCE / CNG, FIPS 140-3 L3)"]
    Ded -.->|specialized niche| Pay["Azure Payment HSM<br/>(PCI PTS HSM for card/PIN processing)"]
```

- **FIPS level no longer separates Premium from Managed HSM.** Keys created in Premium today are protected by **FIPS 140-3 Level 3** HSMs. Older Premium key versions may still sit on Level 2 hardware. What separates them is **single tenancy** and **key sovereignty** (only you control the keys). Older questions still assume Premium = Level 2, Managed HSM = Level 3.
- **Key Vault Premium** — HSM-protected keys, but the HSM hardware itself is a **shared, multi-tenant pool** Microsoft operates; the customer gets key-level isolation from other tenants, not hardware-level isolation.
- **Key Vault Managed HSM** — a dedicated, **single-tenant** partition of FIPS 140-3 Level 3 HSMs, still delivered as a fully-managed PaaS resource (Microsoft handles patching, availability, scaling). The customer gets its own **security domain** — an encrypted blob capturing the HSM's cryptographic state, used to initialize or restore the HSM to a known security posture — and full local RBAC over it, but not physical/firmware-level control.
- **Azure Cloud HSM** — a separate service, **not part of Key Vault**: a single-tenant HSM cluster where you hold full administrative control and your apps use standard interfaces (PKCS#11, JCE/JCA, KSP/CNG). Microsoft handles availability and patching. For moving on-premises HSM applications to Azure VMs. It doesn't provide customer-managed keys for Azure services.
- **Azure Dedicated HSM (retiring)** — the older bare-metal Thales appliance. **No new customers**, and support ends **31 July 2028**. Successor: Azure Cloud HSM. Older questions still offer it.
- **Azure Payment HSM** — a specialized PCI PTS-certified HSM (Thales payShield 10K) for payment card and PIN processing — a narrow compliance niche; know it exists as the named answer for PCI payment-processing HSM scenarios, not a general-purpose key store.

---

## How Many Vaults? (sizing questions)

> [!TIP]
> **One vault per app, per environment, per region.** Don't count teams.

**Microsoft's rule: one Key Vault per application, per region, per environment.**

```
vaults = applications × environments × regions
```

| Scenario | Vaults |
| --- | --- |
| 1 app; dev, test, prod; 1 region | 3 |
| 4 apps; dev and prod; 1 region | 8 |
| 2 apps; prod in 2 regions, dev in 1 | 2 × (2 + 1) = 6 |

- **Why:** the vault is the security boundary. Sharing one across apps or environments means one leak exposes them all (blast radius).
- **Count applications, not teams.** Two teams on one app share its vaults. One team with two apps needs two sets.
- Multitenant SaaS: one vault per **tenant**.
- **Subscriptions are counted separately.** See [[Azure Landing Zones]].
- Check which "vault" is meant. Backup vaults follow other rules: see [[Recovery Services Vault]].

---

## Key Facts

- Managed HSM is a **separate Azure resource**, not a Key Vault tier setting — it's provisioned independently and used when a compliance requirement mandates dedicated (not multi-tenant-shared) HSM hardware and full administrative control over it.
- Purge protection is what actually closes the ransomware/insider gap soft-delete alone doesn't: soft-delete alone still lets a sufficiently privileged identity *purge* (permanently delete) during the retention window; purge protection removes that option entirely until the retention period expires.
- Vault access policies can't scope permission to an individual secret/key/certificate — only to the vault as a whole; Azure RBAC roles can be scoped down to a specific object, which is why RBAC is the current recommendation over access policies for any new design.
- App Service and Azure Functions can reference a Key Vault secret directly in app settings (`@Microsoft.KeyVault(...)`), so the secret value is never stored in the app's own configuration.

- **Defender for Key Vault** ([[Microsoft Defender for Cloud]] plan) alerts on unusual or harmful attempts to access a vault. It detects. It doesn't store secrets, scan code or block a push.

## Exam Notes

- "**Prevent** hard-coded credentials being pushed to a repository" → **GitHub push protection** ([[DevOps Security]]), not Key Vault. Key Vault is where the secret should go instead.
- "**Detect** unusual access to secrets in a vault" → **Defender for Key Vault**.
- "How many key vaults?" → applications × environments × regions, not one per team and not one shared vault.
- "A compliance requirement mandates a dedicated, single-tenant HSM with full administrative control" → Managed HSM, not Premium tier (Premium is still a shared, multi-tenant HSM pool from the customer's perspective).
- "Prevent even a compromised admin account from permanently destroying our keys" → purge protection, not soft-delete alone.
- A scenario needing to scope access to *one specific secret* rather than the whole vault → Azure RBAC, not vault access policies (access policies can't express that scope).
- The CMK-vs-MMK *architecture decision* (when to use a customer-managed key at all) is covered in [[Data Classification and Protection]] — this page is the vault mechanism, not that decision. Which services accept a CMK, and where it's set: [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]].
- "FIPS 140 Level 3, fully managed" → **Managed HSM** in older questions. Today Premium also meets Level 3, so look for **single-tenant** or **sole control of the keys** to justify Managed HSM.
- "Lift and shift an app that needs PKCS#11, JCE or CNG" → **Azure Cloud HSM** (Dedicated HSM in older questions), not Managed HSM.
- "PCI-DSS payment card PIN processing HSM" → Azure Payment HSM specifically, not a general Key Vault tier.

## Comparison

| Compare | Difference |
| --- | --- |
| Standard vs. Premium vs. Managed HSM | Standard: software-protected keys (FIPS 140-2 Level 1). Premium: HSM-protected keys (FIPS 140-3 Level 3) in a shared, multi-tenant pool. Managed HSM: a separate resource type, **single-tenant**, with your own security domain and full administrative control. |
| Managed HSM vs. Azure Cloud HSM | Managed HSM: keys for **Azure services** (customer-managed keys for Storage, SQL, Microsoft 365) through a REST API. Cloud HSM: keys for **your own applications** on VMs through PKCS#11, JCE/JCA or KSP/CNG. Both are single-tenant, Level 3. |
| Azure Cloud HSM vs. Azure Payment HSM | General-purpose HSM cluster vs. an HSM only for payment card and PIN processing (Thales payShield 10K). |
| Azure RBAC vs. vault access policies | RBAC: Azure-native roles (Key Vault Administrator, Secrets User, Crypto Officer/User, Reader), scopable down to an individual object, consistent with the rest of the tenant's [[Identity and Access Management (IAM)\|IAM]] design. Access policies: legacy, all-or-nothing per vault, no per-object scoping — the reason RBAC is now the default recommendation. |
| Soft-delete vs. purge protection | Soft-delete retains a deleted object/vault for a recovery window but still allows an authorized identity to purge it permanently during that window. Purge protection removes that ability entirely until the retention period naturally expires — the control that actually stops intentional or coerced permanent destruction. |
| Key Vault vs. Defender for Key Vault vs. GitHub push protection | The **safe** vs. the **alarm** on the safe vs. the **guard** that stops secrets entering code. |
| Secrets vs. Keys vs. Certificates | Secrets are opaque values an app retrieves and uses directly (connection strings, passwords). Keys are cryptographic material used for operations (encrypt/decrypt/sign/verify) performed *inside* the vault — the key itself never has to leave. Certificates combine a managed key with a TLS/client cert and add Key Vault-managed renewal. |

## Keywords

- FIPS 140-3 Level 3, single tenancy, key sovereignty
- Key Vault Standard vs. Premium vs. Managed HSM
- Security domain (Managed HSM initialization/recovery)
- Azure Cloud HSM (PKCS#11/JCE/CNG), Azure Dedicated HSM (retiring)
- Azure Payment HSM (PCI PTS, Thales payShield 10K)
- Soft-delete, purge protection
- Defender for Key Vault: suspicious vault access
- Azure RBAC data-plane roles vs. vault access policies
- One vault per application, region and environment; blast radius

## Related

- [[Key Vault Secrets, Keys and Certificates]] — what's inside the vault and what each component does
- [[Defender Cheat Sheet]] — Defender for Key Vault alongside the other plans
- [[Service Endpoint vs Private Endpoint vs Private Link]]
- [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] — every service that uses a Key Vault key for CMK
- [[Data Classification and Protection]]
- [[Identity and Access Management (IAM)]]
- [[Private Link]]
- [[Securing IaaS and PaaS Services]]
- [[Ransomware Resiliency and BCDR]]
- [[Zero Trust]]
- [[Azure Landing Zones]] — subscription per application environment
- [[Recovery Services Vault]] — a different kind of vault, sized differently
- [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] — TDE's customer-managed key (BYOK/CMK) architecture, backed by this vault.
- [[Confidential Computing Enclaves]] — Managed HSM listed among Azure confidential services; attestation-gated key release to TEEs.
- [[Microsoft 365 Customer Key]] — Premium vaults / Managed HSM holding M365 root keys (two subscriptions, soft delete + purge protection).
- [[Azure Functions]] — Key Vault references for function app secrets (not automatic).
- [[Exam Objectives]]
- [[Managed Identities]]
- [[DevOps Security]] — keeping secrets out of code in the first place
- [[Network Security Perimeter]]

## References

- [About Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) — Microsoft Learn
- [Azure Key Vault soft-delete overview](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview) — Microsoft Learn
- [Azure Key Vault RBAC guide](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide) — Microsoft Learn
- [What is Azure Key Vault Managed HSM?](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/overview) — Microsoft Learn
- [Overview of Microsoft Defender for Key Vault](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-key-vault-introduction) — Microsoft Learn
- [What is Azure Dedicated HSM?](https://learn.microsoft.com/en-us/azure/dedicated-hsm/overview) — Microsoft Learn
- [What is Azure Payment HSM?](https://learn.microsoft.com/en-us/azure/payment-hsm/overview) — Microsoft Learn
- [Secure your Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/secure-key-vault) — Microsoft Learn
- [How to choose the right Azure key management solution](https://learn.microsoft.com/en-us/azure/security/fundamentals/key-management-choose) — Microsoft Learn
- [What is Azure Cloud HSM?](https://learn.microsoft.com/en-us/azure/cloud-hsm/overview) — Microsoft Learn
- [About keys](https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys) — Microsoft Learn
