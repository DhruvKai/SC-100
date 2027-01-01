---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
  - apps-data
aliases:
  - Key Vault components
  - Key Vault objects
  - Key Vault secrets
  - Key Vault keys
  - Key Vault certificates
  - Key rotation policy
---

# Key Vault Secrets, Keys and Certificates

> [!IMPORTANT]
> - **The vault is the safe. Inside are three kinds of item: secrets, keys and certificates.**
> - **Secret = a sealed envelope.** The app takes it out and reads it (password, connection string, API key).
> - **Key = a stamp machine bolted inside the safe.** You pass data in, the vault encrypts or signs it and hands it back. **The private key never leaves.**
> - **Certificate = an ID card plus the office that renews it.** Behind the scenes it is a key + a secret + a policy.
> - **Who can open the safe** (data plane roles) is a separate question from **who can move the safe** (control plane, Contributor).
> - **Exam trap:** **Key Vault doesn't rotate secrets by itself.** Keys can rotate and certificates can renew. Secrets need a Function or similar.

## Purpose

Explains each component of [[Key Vault]]: the three object types, and the versions, attributes, policies, access planes and protections around them, plus which one an exam scenario needs.

> Companion to [[Key Vault]], which covers tiers (Standard / Premium / Managed HSM), the HSM ladder, soft delete and purge protection, and how many vaults to create.

---

## The Big Picture

```mermaid
flowchart TD
    subgraph CP["Control plane — management.azure.com (Azure RBAC)"]
        V["Key Vault resource<br/>create / delete vault, network, tags,<br/>soft delete + purge protection, diagnostics"]
    end
    subgraph DP["Data plane — <vault>.vault.azure.net (RBAC data roles or access policies)"]
        S["Secrets<br/>opaque value ≤ 25 KB<br/>app reads it"]
        K["Keys<br/>RSA / EC / AES (oct-HSM)<br/>vault does the crypto"]
        C["Certificates<br/>X.509 + policy + issuer<br/>auto-renew"]
        C -->|creates same-name| CK["addressable key<br/>(crypto with the cert's key)"]
        C -->|creates same-name| CS["addressable secret<br/>(full cert, PFX / PEM)"]
    end
    V --> DP
    App["App / Azure service<br/>(managed identity)"] -->|"Get secret"| S
    Svc["Storage, SQL TDE, Disk encryption<br/>(customer-managed key)"] -->|"wrap / unwrap"| K
    Web["App Service, App Gateway,<br/>Front Door (TLS)"] -->|"Get certificate"| C
```

---

## 1. The Vault Itself

| Component | What it is | Why it matters |
| --- | --- | --- |
| **Vault** | The Azure resource that holds the objects. It's the **security boundary**. | One vault per app, per environment, per region (see [[Key Vault]]). |
| **Tier (SKU)** | Standard (software keys) or Premium (adds HSM-protected keys) | Premium is needed for `-HSM` key types. Managed HSM is a separate resource. |
| **Network settings** | Public access on/off, firewall, VNet rules, **private endpoint**, trusted Microsoft services bypass | See [[Private Link]], [[Network Security Perimeter]] |
| **Permission model** | **Azure RBAC** (recommended; default for new vaults from API version 2026-02-01) or legacy **access policies** | Switching models **invalidates all access policy permissions** |
| **Soft delete + purge protection** | Recycle bin (7–90 days) + "nobody can empty it early" | Covers both the vault and the objects in it |
| **Diagnostic settings** | `AuditEvent` logs to Log Analytics / Event Hubs / Storage | Who read which secret, when. Feeds [[Microsoft Sentinel]]. |
| **Event Grid** | Publishes events (new version, near expiry, expired) | Drives automated rotation and alerts ([[Azure Event Grid]]) |

---

## 2. Secrets

**What:** any sensitive value up to **25 KB** that the app retrieves and uses itself. Key Vault treats it as **opaque**: it stores it and doesn't care what it is.

| Part | Detail |
| --- | --- |
| Examples | Passwords, connection strings, API keys, storage account keys, tokens |
| **contentType** | Optional free-text hint (e.g. `text/plain`, `application/x-pkcs12`), up to 255 characters |
| **Attributes** | `enabled` (if false, the secret can't be read), `nbf` (not before), `exp` (expiry). For secrets, **`nbf` and `exp` are informational only**: an expired secret can still be read. |
| **Tags** | Up to 15 name/value pairs |
| **Versions** | Every update creates a new version. A request without a version returns the latest. |
| **Rotation** | **Key Vault doesn't rotate secrets itself.** Pattern: Event Grid `SecretNearExpiry` → [[Azure Functions\|Function]] or [[Logic Apps\|Logic App]] creates a new credential at the source and stores a new version. |
| Consumed by | App code via SDK + [[Managed Identities\|managed identity]], or **Key Vault references** in App Service / Functions settings (`@Microsoft.KeyVault(SecretUri=...)`) |

> [!TIP]
> **Secret = the app holds the value.** If the value is a password the app must send somewhere, it's a secret. Better still, remove the password entirely with a managed identity.

---

## 3. Keys

**What:** cryptographic keys that the **vault uses on your behalf**. The app or Azure service sends data to the vault, which encrypts, decrypts, signs or verifies it. **There is no export operation.** Once provisioned, the private key material can't be extracted (the only exception is secure key release, below).

### Key types

| Key type | Protection | Where | Use |
| --- | --- | --- | --- |
| **RSA** (2048 / 3072 / 4096) | Software | Standard, Premium | Encrypt, wrap, sign |
| **EC** (P-256, P-384, P-521, P-256K) | Software | Standard, Premium | Sign / verify |
| **RSA-HSM** | HSM | **Premium**, Managed HSM | CMK for compliance that requires HSM |
| **EC-HSM** | HSM | **Premium**, Managed HSM | HSM-backed signing |
| **oct-HSM** (AES 128 / 192 / 256) | HSM | Premium, Managed HSM | Symmetric encryption, key wrap |

### Key operations

| Operation | What happens | Typical user |
| --- | --- | --- |
| **wrapKey / unwrapKey** | Encrypts / decrypts **another key** (a data encryption key, DEK) | **Customer-managed keys**: Storage, SQL TDE, Disk Encryption, Cosmos DB |
| **encrypt / decrypt** | Encrypts a small piece of data | App-level encryption |
| **sign / verify** | Signs a hash / checks a signature | Code signing, tokens, documents |
| **create / import / rotate / backup / restore / delete** | Lifecycle | Crypto Officer |
| **release** | Releases the key **only** to attested confidential compute (TEE) that meets the key's **release policy** | [[Confidential Computing Enclaves]] (secure key release) |

`key_ops` can limit a key to certain operations (e.g. a BYOK key-exchange key is `import` only).

### Envelope encryption (how CMK works)

```mermaid
sequenceDiagram
    participant S as Azure service (e.g. Storage)
    participant KV as Key Vault (KEK)
    S->>S: Encrypt data with a DEK
    S->>KV: wrapKey(DEK) using its managed identity
    KV-->>S: Wrapped DEK (stored next to data)
    Note over S,KV: To read: unwrapKey(wrapped DEK) → DEK → decrypt data
```

- The **key encryption key (KEK)** stays in the vault. Only the small DEK goes in and out.
- **Rotating the KEK re-wraps the DEKs. It doesn't re-encrypt the data.** Keep old versions enabled until re-wrapping finishes.
- Point the service at the **versionless key URI** so it picks up new versions automatically. See [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]].

### Key attributes

- `enabled`, `nbf`, `exp`. Unlike secrets, **expiry is enforced for keys**: outside the window, crypto operations are blocked **except decrypt, unwrap, verify and release**. Old data stays readable, but nothing new is encrypted with an expired key.

### Key rotation policy

| Setting | Detail |
| --- | --- |
| What it does | **Automatically creates a new key version** with new key material |
| Trigger | A set time **after creation** (default) or **before expiry** |
| Minimum | 7 days after creation, 7 days before expiry |
| Expiry time | Sets the expiry on each **new** version |
| Notification | Event Grid near-expiry event, e.g. 30 days before (`P30D`) |
| Manual | **Rotate Now** in the portal / `az keyvault key rotate` |
| Role needed | **Key Vault Crypto Officer** |
| Govern at scale | Built-in [[Azure Policy]]: *Keys should have a rotation policy…* |
| Guidance | Rotate encryption keys **at least every two years** |

### Bring your own key (BYOK)

- Generate the key in **your on-premises HSM** and import it **without the key ever being in clear text** outside an HSM.
- Steps: create a **key exchange key (KEK)** in the vault (**RSA-HSM**, `import` only) → download its public key → the HSM vendor's BYOK tool wraps your key into a `.byok` file → import.
- Needs HSM protection on the target: **Premium** or **Managed HSM**. Typical driver: "keys must be generated in our own HSM".

---

## 4. Certificates

**What:** X.509 certificates **with lifecycle management**. Creating one gives you **three objects with the same name**:

| Object | Use |
| --- | --- |
| **Certificate** | Public certificate + metadata (`/certificates/name`) |
| **Key** | Crypto operations with the certificate's private key (`/keys/name`) |
| **Secret** | Retrieve the **full certificate with private key** as PFX or PEM (`/secrets/name`). Only works if the policy marks the key **exportable**. |

### Certificate components

| Component | What it controls |
| --- | --- |
| **Certificate policy** | Subject, SANs, key type/size, **exportable or not**, reuse key on renewal, content type (PFX / PEM), validity, issuer, lifetime actions |
| **Issuer** | **Partnered CAs: DigiCert, GlobalSign** (Key Vault orders and **auto-renews** for you). **Self-signed**. **Non-partnered / internal CA**: Key Vault creates a CSR, your CA signs it, you **merge** it back. **No auto-renewal.** |
| **Lifetime action** | At **X% of lifetime** or **N days before expiry**: **AutoRenew** or **EmailContacts** |
| **Contacts** | Who gets expiry emails. Shared by all certificates in the vault. |
| **Import** | Bring an existing cert as **PFX or PEM** |

- **HSM-backed certificate keys are non-exportable.** Exportable keys exist only for RSA and EC (software) keys.
- Common consumers: [[Azure App Service]] TLS bindings, [[Front Door and Application Gateway]] TLS termination, API Management custom domains, VMs (certificate deployment).

> [!TIP]
> - **Partnered CA (DigiCert / GlobalSign) → auto-renew. Any other CA → you renew and merge.**
> - **Want the private key never to leave? Non-exportable** (or HSM). **App needs the PFX file? Exportable**, read via the secret.

---

## 5. Who Can Do What (access control)

### Control plane vs. data plane

| | Control plane | Data plane |
| --- | --- | --- |
| Endpoint | `management.azure.com` | `<vault>.vault.azure.net` |
| Actions | Create/delete vault, network rules, tags, set access policies | Read secrets, use keys, manage certificates |
| Permission | Azure RBAC (Owner, Contributor, **Key Vault Contributor**) | **Key Vault data roles** (RBAC) or access policies |

> [!WARNING]
> **Key Vault Contributor (or Contributor) gives no data access by role, but in the access policy model they can write themselves an access policy and read every secret.** That's a privilege escalation path, and another reason to use the RBAC permission model.

### Built-in data plane roles (Azure RBAC)

| Role | Can do | Give it to |
| --- | --- | --- |
| **Key Vault Administrator** | Everything on keys, secrets, certificates (not role assignments) | Vault admins / break-glass |
| **Key Vault Data Access Administrator** | Assign / remove the Key Vault data roles (with conditions) | Delegated access managers |
| **Key Vault Secrets Officer** | Manage secrets | Secret owners, pipelines that write secrets |
| **Key Vault Secrets User** | **Read secret values** (incl. a certificate's private key via its secret) | **Apps** (managed identity) |
| **Key Vault Crypto Officer** | Manage keys, rotation policy | Key custodians |
| **Key Vault Crypto User** | Crypto operations with keys | Apps doing encrypt / sign |
| **Key Vault Crypto Service Encryption User** | Read key metadata + **wrap / unwrap** | **Azure services using a CMK** (Storage, SQL) |
| **Key Vault Crypto Service Release User** | **Release** keys to confidential compute | Confidential VMs / containers |
| **Key Vault Certificates Officer** | Manage certificates | PKI / app teams |
| **Key Vault Certificate User** | Read full certificate contents | Services installing the cert |
| **Key Vault Reader** | Read **metadata only**, no secret values or key material | Auditors |
| **Key Vault Purge Operator** | Permanently delete soft-deleted vaults | Rare, tightly held |

- Assign at **vault scope**. Per-object assignments are possible but generally not recommended (use separate vaults instead).
- Pair with [[PIM]] for admin roles and [[Managed Identities]] for apps.

### RBAC vs. access policies

| | Azure RBAC | Access policies (legacy) |
| --- | --- | --- |
| Granularity | Vault **or single object** | Whole vault only |
| Managed with | Same RBAC as the rest of Azure, PIM, Entra audit | Per-vault list |
| Escalation risk | Contributor can't grant data access | **Contributor can grant itself data access** |
| Recommendation | **Use it** | Legacy only |

---

## 6. Protection and Recovery Components

| Component | What it protects against | Key fact |
| --- | --- | --- |
| **Versions** | Bad update | Older versions remain until deleted. Use the versionless URI for "latest". |
| **Soft delete** | Accidental delete | Mandatory, 7–90 days |
| **Purge protection** | Malicious / coerced permanent delete | Can't be turned off once on ([[Ransomware Resiliency and BCDR]]) |
| **Backup / restore** | Object-level copy | **Per object** (no whole-vault backup). Restore only into a vault in the **same subscription and same Azure geography**. Encrypted blob, unusable outside Azure. Microsoft: back up only with a **critical business justification**. Built-in redundancy + soft delete is usually enough. |
| **Logging** | Undetected misuse | `AuditEvent` diagnostic logs |
| **[[Microsoft Defender for Cloud\|Defender for Key Vault]]** | Suspicious access (Tor, odd IPs, mass secret reads) | Detects. Doesn't block. See [[Defender Cheat Sheet]]. |

### Event Grid events

| Object | Events |
| --- | --- |
| Secrets | `SecretNewVersionCreated`, `SecretNearExpiry` (30 days before), `SecretExpired` |
| Keys | `KeyNewVersionCreated`, `KeyNearExpiry`, `KeyExpired` |
| Certificates | `CertificateNewVersionCreated`, `CertificateNearExpiry`, `CertificateExpired` |
| Vault | `VaultAccessPolicyChanged` |

All event types are prefixed `Microsoft.KeyVault.`

---

## 7. Managed HSM: What's Different Inside

- Holds **keys only** (no secrets, no certificates). Endpoint `<name>.managedhsm.azure.net`.
- Supports RSA-HSM, EC-HSM and **oct-HSM**. Keys can also be imported via BYOK.
- Own **local RBAC** and a **security domain** you hold. Details in [[Key Vault]].

---

## When to Use Which Object

| Need | Object |
| --- | --- |
| App needs a password / connection string / API key | **Secret** |
| Customer-managed key for Storage, SQL TDE, disks | **Key** (RSA / RSA-HSM, wrap/unwrap) |
| Sign code, documents or tokens without exposing the private key | **Key** (sign/verify) |
| TLS for a website, auto-renewed | **Certificate** (partnered CA) |
| Release a key only to a confidential VM | **Key** with a release policy (secure key release) |
| Plain, non-secret app configuration | Not Key Vault → Azure App Configuration (which can reference Key Vault secrets) |

## When NOT to Use

- **Non-secret configuration** (feature flags, URLs) → Azure App Configuration.
- **Large files** → a secret is capped at 25 KB. Encrypt the file and keep only the key in Key Vault.
- **An app on Azure authenticating to another Azure service** → [[Managed Identities|managed identity]], so there's no secret at all.
- **Keys your own apps use via PKCS#11 / JCE / CNG** → Azure Cloud HSM (see [[Key Vault]]).

---

## Exam Tips

- "Store a database connection string for an app" → **secret**, read by the app's **managed identity** with **Key Vault Secrets User**.
- "Customer-managed key for Storage / SQL" → **key**. The service's identity needs **Key Vault Crypto Service Encryption User** (wrap/unwrap). Purge protection must be on.
- "Rotate a CMK automatically" → **key rotation policy** + **versionless key URI**.
- "Rotate a secret (e.g. SQL password) automatically" → **Event Grid near-expiry → Function**. Key Vault doesn't rotate secrets by itself.
- "TLS certificate must renew automatically" → certificate from **DigiCert or GlobalSign** with an **AutoRenew** lifetime action.
- "Private key must never leave" → **key** (no export) or **non-exportable certificate**. HSM if compliance requires hardware.
- "Generate keys in our on-prem HSM and move them to Azure" → **BYOK** (Premium / Managed HSM).
- "Auditors must list secrets but not read them" → **Key Vault Reader**.
- "A Contributor read production secrets" → access policy model escalation. Fix: **RBAC permission model**.
- "Copy keys to a vault in another region" → backup/restore works only within the **same geography and subscription**.

## AZ-500 Overlap

- Creating secrets, keys and certificates, access policies vs. RBAC, network firewall and private endpoints.
- Soft delete, purge protection, backup/restore, Key Vault references, managed identity access.

## What's New in SC-100

- Picking the **right object and role** in a design: secret vs. key vs. certificate, Crypto Service Encryption User for CMK, Reader for auditors.
- **Lifecycle as architecture**: rotation policies, versionless URIs, Event Grid-driven secret rotation, certificate auto-renewal, Azure Policy to enforce rotation and expiry.
- **Control plane vs. data plane** and the Contributor escalation path, as part of a least-privilege design.
- **Key release to confidential computing** as part of a data-in-use strategy.

---

## Common Exam Confusion

### Secret vs. key vs. certificate

| | Secret | Key | Certificate |
| --- | --- | --- | --- |
| Holds | Any value ≤ 25 KB | Crypto key material | X.509 cert + its key |
| Who uses the value | **The app** (it reads it) | **The vault** (does the crypto) | Both (cert public, key used or exported) |
| Leaves the vault? | Yes, that's the point | **No** (except secure key release) | Only if exportable |
| Expiry | Informational only | **Enforced** for new crypto ops | Lifetime actions (renew / email) |
| Auto-rotation built in | **No** | **Yes** (rotation policy) | **Yes** (auto-renew with a partnered CA) |
| HSM option | No | Yes (`-HSM`) | Yes (key non-exportable) |

### Key Vault Contributor vs. Key Vault Administrator vs. Secrets User

| | Key Vault Contributor | Key Vault Administrator | Key Vault Secrets User |
| --- | --- | --- | --- |
| Plane | Control | Data | Data |
| Read secret values | No (but can grant itself via access policy) | Yes | Yes |
| Manage vault settings | Yes | No | No |

### Soft delete vs. purge protection vs. backup

| | Soft delete | Purge protection | Backup |
| --- | --- | --- | --- |
| Protects against | Accidental deletion | Deliberate permanent deletion | Needing an independent copy |
| Scope | Vault + objects | Vault + objects | One object |
| Limits | 7–90 days | Can't be disabled | Same subscription + geography |

### Key Vault vs. App Configuration

| | Key Vault | Azure App Configuration |
| --- | --- | --- |
| Stores | Secrets, keys, certificates | Settings and feature flags |
| Link | — | Can hold a **Key Vault reference** instead of the secret |

---

## Keywords

- Secret, key, certificate, object identifier, version, versionless URI
- contentType, enabled, nbf, exp, tags
- RSA, EC, RSA-HSM, EC-HSM, oct-HSM, P-256K
- wrapKey / unwrapKey, envelope encryption, DEK, KEK
- Key rotation policy, Rotate Now, near expiry
- Secure key release, release policy, attestation
- BYOK, key exchange key, `.byok`
- Certificate policy, issuer, DigiCert, GlobalSign, CSR merge, AutoRenew, EmailContacts, exportable
- Control plane, data plane, Key Vault Contributor escalation
- Key Vault Secrets User, Crypto Service Encryption User, Reader, Data Access Administrator
- Backup/restore same geography, Event Grid `SecretNearExpiry`

---

## Related Services

- [[Key Vault]]
- [[Managed Identities]]
- [[Identity and Access Management (IAM)]]
- [[PIM]]
- [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]]
- [[Data Classification and Protection]]
- [[SQL Data Protection (TDE, Ledger, TDS 8.0)]]
- [[Azure Storage Security]]
- [[Confidential Computing Enclaves]]
- [[Microsoft 365 Customer Key]]
- [[Azure App Service]]
- [[Azure Functions]]
- [[Front Door and Application Gateway]]
- [[Azure Event Grid]]
- [[Logic Apps]]
- [[Azure Policy]]
- [[Private Link]]
- [[Network Security Perimeter]]
- [[Ransomware Resiliency and BCDR]]
- [[Microsoft Defender for Cloud]]
- [[Defender Cheat Sheet]]
- [[DevOps Security]]
- [[Microsoft Sentinel]]

---

## References

- [Azure Key Vault basic concepts](https://learn.microsoft.com/en-us/azure/key-vault/general/basic-concepts) — Microsoft Learn
- [Keys, secrets and certificates overview](https://learn.microsoft.com/en-us/azure/key-vault/general/about-keys-secrets-certificates) — Microsoft Learn
- [About keys](https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys) and [key types, algorithms and operations](https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys-details) — Microsoft Learn
- [Configure key auto-rotation](https://learn.microsoft.com/en-us/azure/key-vault/keys/how-to-configure-key-rotation) — Microsoft Learn
- [About secrets](https://learn.microsoft.com/en-us/azure/key-vault/secrets/about-secrets) — Microsoft Learn
- [About certificates](https://learn.microsoft.com/en-us/azure/key-vault/certificates/about-certificates) — Microsoft Learn
- [Azure RBAC for Key Vault data plane](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide) — Microsoft Learn
- [Back up and restore](https://learn.microsoft.com/en-us/azure/key-vault/general/backup) — Microsoft Learn
- [Key Vault and Event Grid](https://learn.microsoft.com/en-us/azure/key-vault/general/event-grid-overview) — Microsoft Learn
- [BYOK specification](https://learn.microsoft.com/en-us/azure/key-vault/keys/byok-specification) — Microsoft Learn
