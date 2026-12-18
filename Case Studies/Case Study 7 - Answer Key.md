---
tags:
  - sc100
  - case-study
type: answer-key
domain:
  - applications-data
  - ops-identity-compliance
aliases:
  - CS7 Answers
---

# Case Study 7: Answer Key (Orrery Biotherapeutics)

Back to the case: [[Case Study 7 - Orrery Biotherapeutics]] · Method and score log: [[Case Studies]]

> [!TIP]
> - Every question shows **why the right answer is right** and, for each wrong option, **why it looks right** and **why it still fails**.
> - Data questions turn on one word: **who** must not see the data (Microsoft, DBAs, attackers, leavers) and **when** (at rest, in use, in transit, after leaving).

---

## Quick Answers

| Q | Answer | Points | Topic |
| --- | --- | --- | --- |
| 1 | DKE label · Customer Key | 2 | M365 encryption choices |
| 2 | No · No · Yes | 3 | DKE trade-offs |
| 3 | **A** | 1 | Endpoint DLP |
| 4 | **B** | 1 | Retention and Preservation Lock |
| 5 | Always Encrypted with secure enclaves · Ledger | 2 | Azure SQL protection |
| 6 | **C** | 1 | Key storage |
| 7 | **A** | 1 | Malware scanning |
| 8 | Data Map / Unified Catalog · Defender CSPM · Information Protection scanner | 3 | Data discovery |
| 9 | Yes · Yes · No | 3 | Licensing |
| 10 | **A** | 1 | Confidential computing |
| | **Total** | **18** | Pass mark for practice: **13/18 (72%)** |

---

## Question 1: Lumen documents and all Microsoft 365 data

**Answer:** **A sensitivity label that uses Double Key Encryption (DKE)** · **Microsoft 365 Customer Key with data encryption policies**.

**Decided by:** *"Microsoft must not be able to decrypt the content. Orrery must hold one of the keys in its own environment"* and *"root keys that Orrery controls … make its data unreadable"*.

**Why this is correct**

- **DKE** encrypts content with **two** keys. Microsoft holds one, Orrery holds the other in its own key service. Microsoft alone can never decrypt. That is the only Microsoft 365 option where Microsoft **cannot** read the content.
- **Customer Key** encrypts Microsoft 365 data at rest (Exchange, SharePoint, Teams) with **root keys Orrery holds in Azure Key Vault**. Revoking the keys starts the **data purge path**, which makes the data unreadable when Orrery leaves.
- They solve different problems: DKE protects **a few documents** from **Microsoft**. Customer Key protects **all data at rest** under **Orrery's** keys, while Microsoft services can still process it.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Label with a Microsoft-managed key | It's encryption, and Orrery already uses it | Microsoft holds the key, so Microsoft **can** decrypt. |
| BYOK for the tenant key (Lumen row) | "Your own key" sounds like "Microsoft can't read it" | With BYOK, Orrery owns the key, but Microsoft's service **uses** it to decrypt content. Microsoft can still read the data. |
| Purview Message Encryption | Encryption from Purview | Protects **email**, not documents in SharePoint. Microsoft-managed keys. |
| DKE for every document (all data row) | Strongest protection everywhere | Breaks search, eDiscovery, co-authoring, Copilot and DLP for **everything**. Microsoft says use DKE for a very small share of data. Also not "data at rest in Exchange and Teams". |
| BYOK tenant key (all data row) | Customer-controlled key | Covers only **label encryption** (Rights Management), not all Microsoft 365 data at rest. |
| Microsoft-managed service encryption | Data is already encrypted at rest | Orrery doesn't control the keys and can't make the data unreadable. |

**Reading lesson:** *"Microsoft must never be able to read"* → DKE. *"Our root keys for all data at rest"* → Customer Key. *"Our key for labels"* → BYOK. The verb decides.

**Revise:** [[Double Key Encryption (DKE)]] · [[Microsoft 365 Customer Key]] · [[Sensitivity Labels]] · [[Microsoft Purview Message Encryption]]

---

## Question 2: What DKE costs you

**Answer:** **No** · **No** · **Yes**.

| Statement | Answer | Why |
| --- | --- | --- |
| Co-author in Office for the web | **No** | DKE content opens only in **desktop** Office apps. No Office for the web and no co-authoring. |
| eDiscovery and Copilot can read it | **No** | Microsoft can't decrypt the content, so no Microsoft service can index or read it: not search, eDiscovery, DLP content inspection or Copilot. |
| Orrery runs the DKE key service | **Yes** | Orrery deploys the **DKE service** that holds its key (on-premises or in a cloud Orrery controls). If it's down, nobody can open the documents. |

**Why each answer is a trap**

- Statement 1 looks true because normal encrypted labels **do** support co-authoring now. DKE doesn't.
- Statement 2 looks true because eDiscovery "sees everything". With DKE, that's the point: nothing Microsoft runs can see inside.

**Reading lesson:** DKE is chosen **despite** these limits. That's why the case said *"fewer than 200 documents"* and *"desktop apps"*. Those lines were there to make DKE acceptable.

**Revise:** [[Double Key Encryption (DKE)]] · [[eDiscovery]] · [[AI and Copilot Security Architecture]]

---

## Question 3: USB drives and personal cloud storage

**Answer: A.** An endpoint DLP policy that blocks copying Confidential and Highly Confidential files to USB and uploading them to unallowed cloud service domains.

**Decided by:** *"files labelled Confidential or Highly Confidential"*, *"cloud services that Orrery has not approved"* and *"Laboratory instrument PCs must still be able to copy unlabelled instrument results to USB drives"*.

**Why A is correct**

- **Endpoint DLP** works on Windows devices onboarded to Defender for Endpoint (all of Orrery's are). It acts on **what the file is** (its label or content), not just where it goes.
- It can block **copy to removable USB** and **upload to unallowed service domains** for matching files only. Unlabelled instrument files still copy to USB.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| B. Intune block all removable storage | Stops USB copying completely | Blocks **all** files, including the instrument results that must still copy. It doesn't look at labels, and does nothing about cloud uploads. |
| C. Defender for Cloud Apps session policy | Blocks downloads of sensitive files | Works on **browser sessions** to cloud apps routed through its proxy. It doesn't control USB copying or uploads from a desktop app. |
| D. Insider Risk Management | The story is a classic departing-user case | IRM **detects and scores** risky behaviour. It doesn't **block** the copy. It pairs well with DLP but doesn't replace it. |

**Reading lesson:** *"Prevent"* + *"labelled files"* + *"on devices"* = endpoint DLP. If the requirement had said *"identify users who might leak data"*, the answer would be IRM.

**Revise:** [[Purview Data Loss Prevention]] · [[Insider Risk Management]] · [[Microsoft Defender for Endpoint]] · [[SaaS Application Discovery and Control]]

---

## Question 4: 15-year retention that nobody can weaken

**Answer: B.** A retention policy for the Trials site with Preservation Lock.

**Decided by:** *"Nobody, including Global Administrators, must be able to turn off the retention or shorten its period"* and *"Trial staff must still be able to edit documents during a trial"*.

**Why B is correct**

- A **retention policy** scoped to the Trials site covers every document there automatically.
- **Preservation Lock** makes the policy permanent: nobody, including a Global Administrator, can turn it off, delete it or shorten it. It can only be **extended**. This is the feature regulators expect for "can't be tampered with by admins".
- Retention keeps a copy of every version in the Preservation Hold library, so staff can still **edit** documents.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Label applied manually | Retention labels retain content | Users forget to apply it, and an admin can still change or remove the label policy. |
| C. eDiscovery hold | Holds preserve content | A hold is for **legal cases**, has no 15-year schedule, and an admin can release it. |
| D. Regulatory record | Even stricter: can't be removed by anyone | A regulatory record **locks the content**. It can't be edited, and the lock can't be undone. Breaks *"must still be able to edit"*. |

**Reading lesson:** The strongest-sounding option (regulatory record) was wrong because of **one line** about editing. When an option seems to go beyond the requirement, look for the requirement it breaks.

**Revise:** [[Compliance and Privacy]] · [[Lab 08 - Retention Policies]] · [[Purview]]

---

## Question 5: sqltrials

**Answer:** **Always Encrypted with secure enclaves** · **Ledger tables with automatic digest storage**.

**Decided by:** *"DBAs must not be able to view … in plaintext"*, *"search … by national identification number"*, *"filter … by date-of-birth ranges"* and *"prove cryptographically … including by DBAs"*.

**Why this is correct**

- **Always Encrypted** encrypts columns in the **client driver**. The keys never reach the database, so DBAs see only ciphertext.
- Plain Always Encrypted supports **equality** searches (deterministic encryption) but **not range** comparisons. **Secure enclaves** let the database run range filters on encrypted data inside a protected enclave.
- **Ledger tables** chain every change with cryptographic hashes. **Digests** stored automatically in immutable storage (or Azure Confidential Ledger) let you prove later that nobody, DBAs included, changed the history.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Deterministic, no enclaves | Hides data from DBAs and supports equality search | **No range queries.** The date-of-birth filter fails. |
| Dynamic data masking | Hides values in query results | Masking is not encryption. Admins and anyone with `UNMASK` see the real data. DBAs have full rights. |
| TDE with a customer-managed key | Encryption with Orrery's key | TDE protects data **at rest on disk**. Anyone querying the database, DBAs included, sees plaintext. |
| Temporal tables | Keep the history of every row | A DBA can **change the history table**. No cryptographic proof. |
| SQL auditing | Records who changed what | Records events, but doesn't **prove** the data itself is unchanged, and a privileged admin could interfere with it. |
| Purview Audit (Premium) | Purview is the compliance suite | Audits **Microsoft 365** activity, not rows in Azure SQL. |

**Reading lesson:** *"Range"* is the word that decides enclaves. *"Prove"* + *"including DBAs"* is the phrase that decides ledger.

**Revise:** [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] · [[Azure SQL Security]] · [[Confidential Computing Enclaves]]

---

## Question 6: Key storage

**Answer: C.** Azure Key Vault Managed HSM.

**Decided by:** *"single-tenant"*, *"FIPS-validated HSM"*, *"Orrery must control the security domain"* and *"must work as customer-managed keys for Azure Storage and Azure SQL Database"*.

**Why C is correct**

- **Managed HSM** is a **single-tenant** pool of FIPS 140-3 Level 3 validated HSMs. The customer downloads and controls the **security domain**; Microsoft can't access the keys.
- It integrates with Azure services as a **customer-managed key** store, including Azure Storage and Azure SQL TDE.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Key Vault Standard | Supports customer-managed keys for Storage and SQL | Keys are **software-protected**. Not an HSM. |
| B. Key Vault Premium | HSM-protected keys, and it works as a customer-managed key store | The HSMs are **multitenant**, and Microsoft manages the security domain. Breaks *single-tenant* and *Orrery controls the security domain*. |
| D. Azure Cloud HSM | Single-tenant HSM that the customer fully controls | Built for **your own applications** (PKCS#11, CNG, JCE). It isn't a customer-managed key store for Azure PaaS services like Storage and SQL. |

**Reading lesson:** Two options were single-tenant. The tiebreaker was *"must work as customer-managed keys for Azure Storage and Azure SQL"*. Always read to the end of the requirement.

**Revise:** [[Key Vault]] · [[Key Vault Secrets, Keys and Certificates]] · [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]]

---

## Question 7: Malware in CRO uploads

**Answer: A.** Defender for Storage with on-upload malware scanning, with scan result events moving infected files to quarantine.

**Decided by:** *"scanned for malware close to the time of upload"*, *"moved to a quarantine location automatically"* and *"must not require Orrery to deploy virtual machines"*.

**Why A is correct**

- **On-upload malware scanning** in Defender for Storage scans each new blob shortly after upload, using Microsoft Defender Antivirus run by Microsoft. Nothing to deploy.
- Each result is published as an **event** (through Event Grid). A Function or Logic App moves infected blobs to a quarantine container.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| B. VM with Defender Antivirus | It scans files | Breaks *"must not … deploy virtual machines"*. It's also not on upload. |
| C. Defender for Cloud Apps file policy | Scans files for malware in cloud apps | It covers **SaaS apps** like SharePoint and Box, not Azure Storage accounts. |
| D. Azure Firewall Premium IDPS | Inspects traffic for threats | It inspects **network traffic**, not files at rest, and the CROs upload directly to the storage account. |

**Reading lesson:** *Malware in a blob* → Defender for Storage. *Malware on a server* → Defender for Servers. *Malware in SaaS files* → Defender for Cloud Apps.

**Revise:** [[Azure Storage Security]] · [[Cloud Workload Protection (CWPP)]] · [[Azure Event Grid]]

---

## Question 8: Discovery

**Answer:** **Purview Data Map and Unified Catalog** · **Sensitive data discovery in Defender CSPM** · **Purview Information Protection scanner**.

**Decided by:** *"catalog … with classifications and data lineage"*, *"prioritize security recommendations and attack paths … that contain sensitive data"* and *"discovered and labelled automatically"* on *"Windows file servers"*.

**Why this is correct**

| Requirement | Answer | Why |
| --- | --- | --- |
| Catalog with lineage | **Purview Data Map / Unified Catalog** | Scans Azure data sources (Data Lake, SQL, Databricks), classifies them, and records **lineage**. Built for **data stewards**. |
| Prioritize recommendations and attack paths | **Defender CSPM sensitive data discovery** | Adds "contains sensitive data" to resources so Defender for Cloud can **prioritize** recommendations and **attack paths**. Built for the **security team**. Orrery already has Defender CSPM. |
| File servers | **Information Protection scanner** | Runs on-premises, scans SMB file shares, and **applies labels** automatically. |

**Why the tempting wrong answers fail**

| Wrong pairing | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Defender CSPM for the catalog | It discovers sensitive data in Azure | It uses **sampling** for security prioritization. No catalog and no lineage. |
| Purview Data Map for attack paths | It knows where sensitive data is | It doesn't produce security recommendations or attack paths. That's Defender for Cloud. |
| Data Map for the file servers | Data Map can scan on-premises sources | Data Map **classifies** for the catalog. It doesn't **apply sensitivity labels** to the documents. |
| Azure Resource Graph | Queries all Azure resources | Lists resources and their configuration. Knows nothing about the data inside. |

**Reading lesson:** Look at **who** uses the result. *Data stewards* → Purview catalog. *Security team* → Defender for Cloud. *Label the files* → Information Protection.

**Revise:** [[Data Security Posture Management (DSPM)]] · [[Data Classification and Protection]] · [[Purview]] · [[Microsoft Defender for Cloud]]

---

## Question 9: Licensing

**Answer:** **Yes** · **Yes** · **No**.

| Statement | Answer | Why |
| --- | --- | --- |
| DKE with E5 | **Yes** | DKE is included in Microsoft 365 **E5** (and E5 Information Protection & Governance). |
| Customer Key with E5 | **Yes** | Customer Key is included in **E5** (and E5 Compliance). Orrery still pays Azure for the Key Vault that holds the keys. |
| Defender for Storage in E5 | **No** | Defender for Storage is an **Azure** plan, billed per storage account, plus a charge **per GB scanned** for malware scanning. Microsoft 365 licences never cover Azure workloads. |

**Why each answer is a trap**

- Statements 1 and 2 look like "premium add-ons you must buy". With E5 they're already included. Students who learned "you always need to buy something" get these wrong.
- Statement 3 looks true because it says "Defender". Defender for **Cloud** plans (Storage, Servers, SQL) are always Azure-billed.

**Reading lesson:** E5 **does** include the high-end Purview encryption features. E5 **never** includes Defender for Cloud plans. Knowing both directions is what the exam tests.

**Revise:** [[Microsoft 365 Licensing]] · [[Double Key Encryption (DKE)]] · [[Microsoft 365 Customer Key]] · [[Azure Storage Security]]

---

## Question 10: Processing genomic data with a partner

**Answer: A.** Confidential virtual machines or confidential containers, with Microsoft Azure Attestation and secure key release from Managed HSM.

**Decided by:** *"must stay encrypted while it is processed in memory"* and *"verify the processing environment before it releases the decryption key"*.

**Why A is correct**

- **Confidential computing** runs workloads in hardware-based trusted execution environments. Memory is encrypted, so the host, the cloud operator and other tenants can't read it.
- **Attestation** proves the environment is a genuine, unmodified confidential VM or container.
- **Secure key release** in Managed HSM (or Key Vault Premium) releases the decryption key **only** to an environment that passed attestation.

**Why the other options are wrong**

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| B. Encryption at host | Encrypts VM data | Protects disks and caches **at rest**. Data in memory is plaintext. |
| C. Infrastructure (double) encryption | Twice the encryption | Two layers **at rest** in the storage account. Nothing about data in use. |
| D. Private endpoint and NSG | Restricts who can reach the data | A **network** control. Data is still plaintext in memory, and no attestation. |

**Reading lesson:** Encryption has three states. *At rest* → CMK, TDE, double encryption. *In transit* → TLS. *In use* → **confidential computing**. "In memory" always means in use.

**Revise:** [[Confidential Computing Enclaves]] · [[Key Vault]] · [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]]

---

## Signal vs. Noise

**Sentences that decided answers**

| Section | Sentence (shortened) | Question |
| --- | --- | --- |
| M365 | All users **E5** | 9 |
| M365 | Devices onboarded to Defender for Endpoint | 3 |
| M365 | **Instrument PCs** export **unlabelled** files to USB | 3 |
| Partners | CROs upload to **stcroingest** | 7 |
| Azure | External **DBAs with full rights** | 5 |
| Azure | **Defender CSPM** enabled, Defender for Storage not | 7, 8 |
| On-prem | Basel **file servers** | 8 |
| Problems | Board: **Microsoft must never read** Lumen | 1 |
| Requirements | *Fewer than 200 documents* · *desktop apps* | 1, 2 |
| Requirements | *Including Global Administrators* · *still edit* | 4 |
| Requirements | *Date-of-birth ranges* | 5 |
| Requirements | *Single-tenant* · *security domain* · *customer-managed keys for Storage and SQL* | 6 |
| Requirements | *No virtual machines* | 7 |
| Requirements | *In memory* · *verify before releasing the key* | 10 |

**Noise**

- Gene therapy, research site locations, 2,600 employees
- 21 CFR Part 11 and GDPR by name (the requirements stated what they needed)
- SAS tokens for uploads (a real exam might ask you to replace them with Entra ID authorization)
- The four label names (only Confidential and Highly Confidential mattered)

---

## Related

- [[Case Studies]] · [[Case Study 3 - Varenne Capital]] (Copilot oversharing, insider risk) · [[Case Study 6 - Pellucid Insurance]]
- [[Study Plan]] · [[Architecture Decisions]] · [[Microsoft 365 Licensing]]
