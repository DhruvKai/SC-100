---
tags:
  - sc100
type: service
domain:
  - apps-data
aliases:
  - Customer Key
  - Purview Customer Key
  - Microsoft 365 service encryption with Customer Key
  - Data encryption policy
  - DEP
---

# Microsoft 365 Customer Key

> [!IMPORTANT]
> - **You own the master key Microsoft 365 uses to lock stored data.** Everything keeps working, because Microsoft can still use it.
> - **Customer Key covers whole services. DKE covers chosen files.**
> - **Its real power is leaving:** take the keys away and the data becomes unreadable.
> - **Exam trap:** "Microsoft must **never** read it" → **DKE**. With Customer Key, Microsoft's services can still use the key.

## Purpose

Lets an organization supply and control the **root keys** that Microsoft 365 uses to encrypt **data at rest** in Microsoft datacenters (Exchange, SharePoint/OneDrive, Teams and other workloads), on top of Microsoft's default service encryption.

---

## What Is the Customer Key Onboarding Service?

> **In plain English:** it's Microsoft's self-service **"check and switch on"** tool for Customer Key. You point it at the two keys you've already made in [[Key Vault]]. It checks they're set up correctly, then turns Customer Key on for your tenant.

**Analogy:** you've built your own safe (vaults and keys). The onboarding service is the **inspector**. It checks the safe meets Microsoft's rules, then connects it to Microsoft 365. Before this tool existed, a Microsoft support/FastTrack request did that check by hand.

### What it is

| Item | Detail |
| --- | --- |
| Form | A **PowerShell module**, not a portal page: `Install-Module M365CustomerKeyOnboarding` |
| Main cmdlet | `New-CustomerKeyOnboardingRequest` |
| Status cmdlet | `Get-CustomerKeyOnboardingRequest -OrganizationID <id>` (shows failed/passed checks) |
| Inputs | `-Organization` (tenant ID), `-Scenario`, `-Subscription1/2`, `-KeyIdentifier1/2` (key **URIs**), `-OnboardingMode` |
| `-Scenario` | `MDEP` = multi-workload DEP · `EXO` = Exchange mailbox DEPs. Run **Enable** once per scenario if you want both. |
| `-OnboardingMode` | `Validate` = checks only, **changes nothing**, repeatable · `Enable` = turns Customer Key on (all checks must pass first) |
| Success looks like | `ValidationResult` **and** `EnablementResult` = **Success** |
| Who runs it | Tenant admin who can register service principals, with **Reader** on each vault and Exchange admin rights |

### What it checks (Learn rule names)

- **Licensing**: `OrganizationHasRequiredServicePlan`, `EligibleLicenseCount`
- **Subscriptions**: exactly **two**, unique, in the same tenant (`SubscriptionsCountPerScenario`, `SubscriptionUniquePerScenario`, `SubscriptionInRequestOrganization`)
- **Vaults**: exist in the subscription, with **soft delete and purge protection** (`VaultExistsinSubscription`, `RecoveryLevel`)
- **Keys**: **no expiration date** (`KeyNeverExpires`), and wrap/unwrap supported (`KeyOperationsSupported`)

### What it does NOT do

- Doesn't **create** subscriptions, vaults or keys. Those are prerequisites, so they must exist first.
- Doesn't create **DEPs**. That's the next step, in Exchange Online PowerShell.
- Not available for **SharePoint/OneDrive**. Create the SharePoint DEP directly instead.
- Not available for **special clouds** (GCC-H, DoD, 21Vianet). Those onboard through Microsoft Support.
- Rejects keys **with an expiry date**. You must either remove the expiry or use the legacy onboarding method.

**Exam one-liner:** prerequisites (subscriptions, vaults, keys) → **Onboarding Service (Validate → Enable)** → DEPs.

---

## The Availability Key

- A **third root key**, created with each DEP and held by Microsoft. You can't see it or use it directly.
- **Purpose: recovery** if you lose both of your keys. You ask Microsoft Support to use it.
- For **Exchange and multi-workload** it also covers short Key Vault outages. For **SharePoint and OneDrive** it's recovery only.
- Revoking your keys when you leave deletes the availability key too, which **cryptographically deletes** the data.
- **Licenses are checked periodically.** If the tenant falls short, data reverts to default service encryption.

## Why Architects Choose It

- **Compliance requirement to manage (and be able to revoke) encryption keys** for M365 data at rest.
- **Availability-safe**: two keys in two subscriptions, plus a Microsoft **availability key**, so Microsoft 365 features (search, eDiscovery, Copilot) keep working. That's unlike [[Double Key Encryption (DKE)]].
- **Exit control**: revoking keys starts the **data purge path** when leaving Microsoft 365.
- Keys live in **[[Key Vault]] (Premium, HSM-backed)** or **Managed HSM**, both customer-controlled.

---

## Setup Order (verified on Learn, 2025)

```
PREREQUISITES
  1. Licensing (Microsoft 365 E5, Office 365 E5, Purview Suite [was E5 Compliance],
     or E5 Information Protection and Governance)
  2. Two NEW paid Azure subscriptions (same Entra tenant), different admins per key
  3. Register service principals (Customer Key Onboarding app, M365DataAtRestEncryption, Exchange Online)
  4. Key Vault per workload in EACH subscription (Premium recommended):
       soft delete + purge protection (90 days) at creation,
       role "Key Vault Crypto Service Encryption User" for the M365 app (wrapKey/unwrapKey/get)
     (or 2 Managed HSMs total, purge protection on)
  5. Create or IMPORT an RSA key in each vault, no expiration date, back it up, record the key URIs
  ↓
FIRST STEP AFTER PREREQUISITES
  6. Run the Customer Key Onboarding Service
       Install-Module M365CustomerKeyOnboarding
       New-CustomerKeyOnboardingRequest -Scenario MDEP|EXO -OnboardingMode Validate → Enable
  ↓
THEN
  7. Create and assign Data Encryption Policies (DEPs) in Exchange Online PowerShell
       multi-workload DEP (tenant-wide) · Exchange mailbox DEPs (≤50, one per mailbox)
       · SharePoint/OneDrive DEP (per geo)
```

- **SharePoint and OneDrive** don't use the onboarding service. After vault prerequisites, you create the SharePoint DEP directly. Special clouds (GCC-H/DoD/21Vianet) onboard via Microsoft Support.
- The onboarding request needs the **key URIs**, so keys must already exist in Key Vault **before** onboarding.

---

## When to Use

- Regulation requires the **customer to manage/revoke** M365 at-rest encryption keys.
- You want key control **without** losing M365 service features.

## When NOT to Use

- Microsoft must be **technically unable** to read specific content → [[Double Key Encryption (DKE)]] (for a small, highly sensitive subset).
- Per-item protection that travels with the file/email → [[Sensitivity Labels]] / Azure RMS encryption.
- Azure resources (Storage, SQL, disks) → Azure **CMK** via Key Vault, not Microsoft 365 Customer Key.
- Controlling Microsoft engineer **access** (not keys) → **Customer Lockbox**.

---

## Exam Scenario (got wrong): "What first, after prerequisites?"

> M365 E5. Office apps create PII and users store data in OneDrive. Compliance requires the company to **manage the keys M365 uses to encrypt data at rest**. What should the company do **first after completing prerequisites**?

| Option | Verdict | Why |
| --- | --- | --- |
| **Run the Customer Key Onboarding Service** | ✅ | The first action after the Azure prerequisites. It **validates** the subscriptions, vaults and keys, then **enables** Customer Key for the tenant (the `M365CustomerKeyOnboarding` PowerShell module). Without it, no DEP can use your keys. |
| Import the company's keys into an Azure key vault | ❌ (my pick) | Key creation/import is part of the **prerequisites** (the onboarding request needs the key URIs), so it isn't the next step. *(The practice explanation says keys are imported "after Customer Key has been approved". That's the older process. Current Learn puts keys before onboarding. Either way, it's not the answer.)* |
| Generate keys and configure Double Key Encryption (DKE) | ❌ | A **different product**: per-label, client-side double encryption where Microsoft can't decrypt. It doesn't encrypt M365 service data at rest and breaks search/eDiscovery for that content. |
| Modify the Purview service encryption configuration | ❌ | Assigning **DEPs** (the "service encryption configuration") comes **after** onboarding. You can't point M365 at keys that aren't onboarded. |

**Trap:** "keys" in the requirement pulls you toward the Key Vault option. But "**after completing prerequisites**" means the vault and keys are **done**. The next gate is **onboarding**. Then DEPs.

---

## Comparison

| Compare | Difference |
| --- | --- |
| **Microsoft-managed keys vs. Customer Key** | Default service encryption (BitLocker + service encryption, Microsoft holds keys) vs. customer-supplied root keys in Key Vault, revocable. |
| **Customer Key vs. [[Double Key Encryption (DKE)]]** | Service-side at-rest encryption, all M365 features keep working vs. client-side double encryption of labelled content, Microsoft **can't** decrypt, so features break. |
| **Customer Key vs. BYOK for Azure Information Protection / RMS tenant key** | Encrypts the **service's stored data** vs. the key behind **sensitivity label / RMS** protection of items. |
| **Customer Key vs. Customer Lockbox** | Controls **keys** vs. controls **Microsoft support access** approvals. |
| **Customer Key DEP vs. Defender for Cloud Apps policies** | Key hierarchy for M365 encryption vs. CASB session/anomaly policies. "Data encryption policy" is a Customer Key term. |
| **Customer Key vs. Azure CMK** | Microsoft 365 workloads vs. Azure resources (Storage, SQL TDE, disks). |

---

## AZ-500 Overlap

Key Vault, HSM-backed keys, soft delete and purge protection, and CMK for Azure services are AZ-500. Customer Key for Microsoft 365 isn't.

## What's New in SC-100

- Picking the right **encryption-key control** for M365: Customer Key vs. DKE vs. sensitivity labels vs. Lockbox.
- Knowing the **onboarding sequence** as a "what first" question.
- Trading key control against M365 feature availability.

---

## Exam Tips

- "Company must **manage keys** used by Microsoft 365 to encrypt **data at rest**" → **Customer Key**.
- "First step after prerequisites" → **Customer Key Onboarding Service**. DEPs come after.
- "Microsoft must never be able to decrypt" → **DKE**, not Customer Key.
- Two subscriptions, two keys, soft delete + purge protection: all prerequisites.

## Common Exam Confusion

- **"Data encryption policy" in a Defender for Cloud Apps question** → distractor. DEPs belong to Customer Key.
- **Import keys vs. onboard**: prerequisite vs. first post-prerequisite action.

---

## Keywords

- Customer Key, service encryption, data at rest, root keys
- Customer Key Onboarding Service, `M365CustomerKeyOnboarding`, `New-CustomerKeyOnboardingRequest`, `Get-CustomerKeyOnboardingRequest`, Validate / Enable, `-KeyIdentifier` (key URI), MDEP / EXO scenario
- Data encryption policy (DEP): multi-workload, Exchange mailbox, SharePoint/OneDrive
- Availability key
- Two Azure subscriptions, Premium Key Vault / Managed HSM, soft delete + purge protection (90 days)
- Key Vault Crypto Service Encryption User, M365DataAtRestEncryption

---

## Related Services

- [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] — Azure CMK and double encryption, the Azure-side equivalents
- [[Key Vault]]
- [[Double Key Encryption (DKE)]]
- [[Data Classification and Protection]]
- [[Sensitivity Labels]]
- [[Microsoft 365 Licensing]]
- [[Purview]]
- [[Compliance and Privacy]]
- [[SaaS Application Discovery and Control]]: where "data encryption policy" appears as a distractor

---

## References

- [Set up Customer Key](https://learn.microsoft.com/en-us/purview/customer-key-set-up) — Microsoft Learn
- [Overview of Customer Key](https://learn.microsoft.com/en-us/purview/customer-key-overview) — Microsoft Learn
- [What is Microsoft 365 service encryption?](https://learn.microsoft.com/en-us/purview/office-365-service-encryption) — Microsoft Learn
- [Understand the availability key](https://learn.microsoft.com/en-us/purview/customer-key-availability-key-understand) — Microsoft Learn
- [Microsoft Purview service description (Customer Key licensing)](https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-purview-service-description) — Microsoft Learn
