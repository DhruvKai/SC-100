---
tags:
  - sc100
type: concept
domain:
  - apps-data
aliases:
  - DKE
  - Double Key Encryption
---
# Double Key Encryption (DKE)

> [!IMPORTANT]
> - **Two keys to open the file, and you hold one of them.** Microsoft can never read it alone.
> - **"Microsoft must never be able to read it" → DKE. "We manage the key" → Customer Key or BYOK.**
> - **The price:** search, Copilot and co-authoring stop working. Use it for the top few percent only.
> - **Exam trap:** "Still works with **Copilot or co-authoring**" rules DKE **out**.

## Purpose

The Purview Information Protection feature for the roughly 5% of an organization's data — the "crown jewels" — sensitive enough that **Microsoft itself must never be able to decrypt it**, even with full tenant admin/cloud-provider access.

---

## Absolute Scenarios: DKE or Not?

> **The one test:** does the question say **Microsoft (or any cloud provider) must never be able to read it**, and is it a **small** set of content? If yes → DKE. If the requirement is only "**we** control / can revoke the key" → **not** DKE.

### ✅ DKE is the answer

| Scenario wording | Why DKE |
| --- | --- |
| "**Microsoft must never be able to decrypt** the content", "no third party, **including the cloud provider**" | Only DKE keeps a second key **entirely outside** Microsoft |
| "Even if **Microsoft is compelled by law / subpoena**, data must stay unreadable" | Microsoft holds only half the key |
| "Encryption keys must stay **on-premises** / **in our country** under our sole control" (data sovereignty) | You host the DKE service wherever the law requires |
| "**Top secret**" / "**highly confidential**" tier, a **small** group of users, a **small** % of data | DKE is meant for roughly the top ~5% |
| M&A documents, board papers, trade secrets, classified-adjacent government content | Classic crown-jewel content |
| "Protect specific **documents and emails** with a **sensitivity label** so Microsoft can't read them" | DKE is applied **through a sensitivity label** |

### ❌ DKE is NOT the answer

| Scenario wording | Use instead |
| --- | --- |
| "Company must **manage / revoke** the keys M365 uses for **data at rest**" | [[Microsoft 365 Customer Key]] (M365 features keep working) |
| "Control the key behind **sensitivity label** encryption" (but features must still work) | Label encryption with **BYOK** (Azure RMS tenant key in [[Key Vault]]) |
| Content needs **co-authoring, AutoSave, Office for the web, search, eDiscovery, Copilot**, DLP content inspection, mail anti-malware scanning | Standard sensitivity label (Microsoft-managed key or BYOK). DKE **breaks** all of these. |
| "Apply to **all** Confidential documents / the whole tenant" | Standard labels. DKE broadly applied = **over-scoping**. |
| **Teams** chats, meetings, calendar items | Not supported. Use standard label encryption. |
| Customer-managed keys for **Azure** Storage, SQL, disks | Azure **CMK** in [[Key Vault]] |
| Hide a **SQL column** from DBAs / the cloud provider | **Always Encrypted** — [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] |
| Control **Microsoft engineers' access** to your tenant during support | **Customer Lockbox** |
| Org has no capacity to run a **highly available** key service (losing it = losing access to content) | Don't use DKE. Your DKE service is a dependency **you** operate. |
| Licence below **Microsoft 365 E5** / Purview Suite (was E5 Compliance) | Not available |

### Side by side

| | Microsoft-managed key | BYOK (label key) | Customer Key | **DKE** |
| --- | --- | --- | --- | --- |
| What it protects | Labelled items | Labelled items | **All M365 data at rest** (service level) | **Specific** labelled items |
| Who holds the key | Microsoft | You create, Microsoft uses | You (Key Vault), Microsoft uses | **You hold one of two keys** |
| Can Microsoft technically decrypt? | Yes | Yes | Yes (with your key access) | **No** |
| M365 features (search, Copilot, co-authoring) | ✅ | ✅ | ✅ | ❌ |
| Typical exam trigger | Default | "Our key for labels" | "Manage keys for data at rest" | "**Microsoft must never read it**" |

---

## Why Architects Choose It

- It's the architectural answer to a specific, narrow requirement standard sensitivity-label encryption (Azure Rights Management, single key) cannot satisfy: proving that no Microsoft-controlled key, service, or employee can ever read the content — required by some regulatory regimes (data-localization laws, national-security-adjacent contracts) and some contractual "zero third-party access" clauses.
- The trade-off is real and large: DKE-protected content loses co-authoring, AutoSave, eDiscovery, content search/indexing, Office for the web, Delve, mail-flow anti-malware/spam scanning of the attachment, and Copilot — because none of those services can decrypt content DKE is specifically designed to keep them from decrypting. Choosing DKE is choosing to give up those capabilities for that content.
- Applying DKE broadly is a design failure, not extra security — Microsoft's own guidance is to scope it to the smallest possible "highly sensitive" tier and use standard labels (Microsoft-managed key or [[Key Vault|BYOK]]) for the much larger "sensitive" tier that still needs full M365 functionality.

---

## When to Use

- Content subject to regulatory requirements that keys be held within a specific geographic/legal boundary entirely outside a cloud provider's control (data localization laws, certain GDPR/HIPAA/GLBA interpretations, Russia's Federal Law No. 242-FZ, Australia's Privacy Act, New Zealand's Privacy Act).
- An organization's most sensitive "Top Secret"-equivalent classification tier, restricted to a handful of people, where a breach would be reputation- and trust-destroying (M&A documents, source-critical IP, classified government-adjacent content).
- A contractual or regulatory requirement that literally no third party — including the cloud/software provider — can access plaintext content under any circumstance, including legal process against Microsoft.

---

## When NOT to Use

- The bulk of an organization's sensitive-but-not-critical data (Microsoft's own rough split: ~80% non-sensitive, ~15% sensitive, ~5% highly sensitive) — standard sensitivity labels with Microsoft-managed keys or [[Key Vault|customer-managed keys/BYOK]] cover the "sensitive" tier without sacrificing collaboration features.
- Content that needs co-authoring, SharePoint/OneDrive online viewing, eDiscovery, Copilot, or any connected/analyzed-content experience — all are structurally incompatible with DKE, not a configuration gap to work around.
- Teams meetings, chat, or calendar items — DKE labels aren't supported for these; they require Azure Rights Management-based encryption instead.
- As a default posture "to be safe" — it actively degrades productivity tooling for every document it's applied to, and mislabeling ordinary sensitive content as DKE is a common overreach.

---

## Architecture

```mermaid
flowchart TD
    User["User applies a DKE-enabled<br/>sensitivity label in Office"] --> Step1["1. Bootstrap: authenticate via Entra ID,<br/>download RMS policies/certificates"]
    Step1 --> Step2["2. Retrieve + cache Azure RMS public key<br/>(Microsoft-held, cached 30 days default)"]
    Step2 --> Step3["3. Request DKE public key from your<br/>Double Key Encryption service<br/>(hosted by you, on-prem or cloud)"]
    Step3 --> Step4["4. Cache the DKE public key<br/>(customer-controlled cache period)"]
    Step4 --> Step5["5. Encrypt content metadata with<br/>YOUR DKE key first"]
    Step5 --> Step6["6. Encrypt the already-DKE-encrypted<br/>metadata again with Microsoft's RMS key"]
    Step6 --> Protected["Content protected —<br/>decryption requires BOTH keys"]
```

- **Two keys, two custodians**: one public/private key pair lives in Microsoft's Azure Rights Management service (as with any labeled/protected content); the second lives in a **Double Key Encryption service you host and control** — on-premises or in a cloud location of your choice, entirely outside Microsoft's reach.
- **Both keys are required to decrypt** — Microsoft holding its key alone is insufficient, which is the entire point: Microsoft can never unilaterally decrypt DKE-protected content, including under legal compulsion against Microsoft alone.
- Applied through **sensitivity labels** the same way as any other label — end users don't interact with the two-key mechanics directly, only with a label name.

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Content needs co-authoring, Copilot,<br/>eDiscovery, or online viewing?"] -->|Yes| A1["Not DKE — use standard label<br/>(Microsoft-managed key or BYOK)"]
    Q1 -->|No| Q2["Regulation/contract requires Microsoft<br/>itself to be structurally unable to decrypt?"]
    Q2 -->|Yes| A2["DKE — scope narrowly to this content only"]
    Q2 -->|No| Q3["Just need customer key control/revocation,<br/>collaboration features still needed?"]
    Q3 -->|Yes| A3["Standard label with BYOK/CMK<br/>(Key Vault-backed), not DKE"]
    Q3 -->|No| A4["Microsoft-managed key label — default"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| DKE vs. standard sensitivity label with Microsoft-managed key | Standard: single Microsoft-held key, full M365 feature support (co-authoring, Copilot, eDiscovery). DKE: two keys, one entirely outside Microsoft's control — no M365 feature support requiring content analysis, but Microsoft is structurally unable to decrypt. |
| DKE vs. BYOK/CMK sensitivity labels | BYOK/CMK still uses a *single* key architecture — the key is customer-generated/imported but ultimately held and used by Azure Rights Management, so Microsoft *can* still technically decrypt with proper authorization. DKE requires a second, Microsoft-external key with no such path. |
| DKE vs. [[SQL Data Protection (TDE, Ledger, TDS 8.0)\|TDE customer-managed key]] | Same "customer key control" instinct applied to different data types: DKE protects M365 documents/email content via sensitivity labels; TDE-CMK protects SQL database files at rest. Revoking a TDE protector makes a *database* inaccessible; DKE's external key makes *specific labeled documents* undecryptable by Microsoft from the start. |
| DKE vs. Always Encrypted (SQL) | Both keep the platform provider from reading protected content, but for different data types and mechanisms — Always Encrypted is column-level, client-driver-enforced SQL encryption; DKE is document/email-level, two-key label encryption. Conceptually parallel "even the provider can't read this" answers in two different products. |

---

## AZ-500 Review

AZ-500 doesn't cover Purview Information Protection or DKE at all. All of this — the two-key architecture, licensing, and the collaboration-feature trade-offs — is new territory for SC-100.

---

## What's New for SC-100

- Recognize DKE as the named answer to "Microsoft itself must be structurally unable to decrypt this content" — a materially stronger and different guarantee than BYOK/CMK, which still leaves Microsoft technically capable of decryption.
- Treat the lost feature set (co-authoring, eDiscovery, Copilot, online viewing, mail-flow scanning) as an explicit, unavoidable design trade-off to surface to stakeholders before recommending DKE — not a limitation to "work around."
- Know Microsoft's own ~80/15/5 sensitivity-tier framing as the sizing guidance for scoping DKE narrowly, and match it to a licensing reality: DKE requires **Microsoft 365 E5**.
- Recognize that DKE's customer-hosted service (on-prem or cloud, your choice) is itself an architecture decision — geographic/legal placement of that service is often *why* an organization needs DKE in the first place (data-localization requirements).

---

## Exam Tips

- "A regulation requires that no cloud provider, including Microsoft, can ever access our data" → DKE, not CMK/BYOK — CMK/BYOK still leaves Microsoft technically capable of decryption via Azure Rights Management.
- "Highly sensitive documents need Copilot support and co-authoring" → DKE is disqualifying; use a standard (Microsoft-managed key or BYOK) label instead.
- "Keys must be held within a specific national/geographic boundary the cloud provider doesn't operate in" → DKE, hosting the DKE service in that boundary yourself.
- A scenario applying DKE to routine "Confidential" business documents (not top-secret-tier) is over-scoping — flag it as a productivity-vs-security trade-off applied too broadly.
- DKE requires Microsoft 365 E5 — a scenario citing a lower SKU can't use it without an add-on/trial.

---

## Common Exam Confusion

- **DKE vs. BYOK/CMK** — structurally impossible for Microsoft to decrypt vs. customer-controlled key Microsoft can still technically use; the core distinction the exam tests.
- **DKE vs. Always Encrypted** — document/email-level two-key label encryption vs. SQL column-level client-side encryption; same philosophy, different product and data type.
- **DKE scope** — a narrow, ~5%-of-data tool, not a blanket sensitivity-label upgrade.

---

## Keywords

- Double Key Encryption (DKE), two-key architecture
- Azure Rights Management (RMS) key vs. customer-hosted DKE key
- Double Key Encryption service (customer-hosted, on-prem or cloud)
- Sensitivity labels, Microsoft Purview Information Protection
- Bootstrapping, key caching (30-day default RMS cache)
- Lost features: co-authoring, AutoSave, eDiscovery, content search, Office for the web, Delve, Copilot
- Microsoft 365 E5 licensing requirement
- Data localization, GDPR, HIPAA, GLBA, Russia FZ-242

---

## Related Services

- [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] — why Azure "double encryption" is not DKE
- [[Data Classification and Protection]] — where DKE sits among sensitivity-label protection options.
- [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] — the SQL-side "even the provider/DBA can't read this" analogs (Always Encrypted, TDE-CMK).
- [[Key Vault]] — BYOK/CMK contrast, the single-key model DKE goes beyond.
- [[Microsoft 365 Customer Key]] — service-side at-rest key control that keeps M365 features working (the usual alternative to DKE).
- [[Sensitivity Labels]] — DKE is delivered as a label setting.
- [[Microsoft Purview Message Encryption]] — email encryption Microsoft can still process.
- [[Purview]]
- [[Compliance and Privacy]]
- [[Priva]]
- [[Microsoft 365 Licensing]] — E5 requirement.
- [[Identity and Access Management (IAM)]] — Entra ID authentication in the DKE bootstrap flow.

---

## References

- [Double Key Encryption (DKE)](https://learn.microsoft.com/en-us/purview/double-key-encryption) — Microsoft Learn
- [[Exam Objectives]]
