---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
---
# Compliance and Privacy

> [!IMPORTANT]
> - **Are we following the law, and can we prove it?** → **Compliance Manager** for the organization, **Defender for Cloud** for cloud resources.
> - **Stop it happening** → **Azure Policy**. It's the only one of the three that blocks.
> - **Personal data handled badly** → **Priva**. **Keep evidence for a court case** → **eDiscovery** hold.
> - **Exam trap:** Compliance Manager and Defender for Cloud only **measure**. "Prevent non-compliant resources" → **Azure Policy**.

## Purpose

Translating external regulatory and legal requirements into technical controls, choosing among [[Purview]]'s compliance solutions, [[Priva|Microsoft Priva]]'s privacy-specific tools, [[Azure Policy]], and Defender for Cloud's regulatory dashboard.

---

## Why Architects Choose It

- Regulatory requirements (GDPR, HIPAA, PCI-DSS, etc.) are legal obligations, not optional configuration — architecture must translate them into enforceable controls, not just documentation.
- Compliance (organizational obligations) and privacy (individual data-subject rights) are related but distinct problems requiring different tools — conflating them leaves gaps, since meeting an org-wide compliance standard doesn't automatically satisfy an individual's privacy rights.
- Purview centralizes organizational compliance solutions (audit, eDiscovery, records management); Priva specifically detects risky handling of personal data — picking the right tool for the right obligation matters.
- Azure Policy and the Defender for Cloud regulatory compliance dashboard operationalize the infrastructure side — already covered in [[Security Posture Assessments]]; this note covers the data/legal side those don't reach.

---

## When to Use

- Translating a named regulation into specific technical and organizational controls.
- Responding to legal holds, litigation, or regulatory investigations ([[eDiscovery]]).
- Answering an individual's access or erasure request → **[[eDiscovery]]** search, export and delete. Priva Subject Rights Requests **retired on 9 May 2026**.
- Detecting privacy risk in how personal data is stored or shared before it becomes an incident (Priva Privacy Risk Management).
- Meeting record-keeping and retention/disposal obligations (Data Lifecycle Management, Records Management).

---

## When NOT to Use

- As a substitute for legal counsel — these tools operationalize requirements a legal/compliance team defines; architects don't originate regulatory interpretation.
- Treating Priva and Purview compliance as interchangeable — a compliance audit isn't a privacy risk assessment.
- Relying on Compliance Manager's score alone as proof of compliance — scoring mechanics and that caveat are already covered in [[Security Scoring Dashboards]].

---

## Architecture

```mermaid
flowchart TD
    Purview2["Microsoft Purview"] --> Sec["Security solutions<br/>(DLP, Information Protection, Insider Risk)"]
    Purview2 --> Comp["Compliance solutions"]
    Purview2 --> Gov["Governance solutions<br/>(data catalog/map)"]

    Comp --> Audit["Audit"]
    Comp --> CC["Communication Compliance"]
    Comp --> CM["Compliance Manager<br/>(see Purview Compliance Manager)"]
    Comp --> DLM["Data Lifecycle Management"]
    Comp --> ED["eDiscovery"]
    Comp --> RM["Records Management"]

    Priva["Microsoft Priva<br/>(privacy-specific)"] --> PRM["Privacy Risk Management"]
    ED --> DSR["Individual access / erasure requests"]
```

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Responding to an individual's data access/erasure request?"] -->|Yes| SRR2["Purview eDiscovery<br/>(older questions: Priva Subject Rights Requests)"]
    Q1 -->|No| Q2["Detecting risky personal-data handling patterns?"]
    Q2 -->|Yes| PRM2["Priva Privacy Risk Management"]
    Q2 -->|No| Q3["Responding to litigation/regulatory investigation?"]
    Q3 -->|Yes| ED2["Purview eDiscovery (see its own note)"]
    Q3 -->|No| Q4["Need retention/disposal or immutable records?"]
    Q4 -->|Yes| DLM2["Data Lifecycle Management / Records Management"]
    Q4 -->|No| Q5["Need a scored, tracked compliance posture across standards?"]
    Q5 -->|Yes| CM2["Purview Compliance Manager"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| Purview compliance solutions vs. Microsoft Priva | Purview compliance addresses organizational obligations (audit, legal hold, retention, records); Priva detects privacy risk in how personal data is shared, moved and kept. |
| [[eDiscovery]] vs. Subject Rights Requests | Subject Rights Requests handled one person's access or erasure request until it retired on 9 May 2026. eDiscovery now covers both that and legal cases. Full model in its own note. |
| Compliance Manager vs. Defender for Cloud Regulatory Compliance dashboard | Compliance Manager scores organizational/process controls (often attestation-based, spans Microsoft 365 + multicloud); the Defender for Cloud dashboard scores technical resource configuration — full detail in [[Security Posture Assessments]]. Compliance Manager's own control/assessment/group/template object model is detailed in [[Purview Compliance Manager]]. |

---

## AZ-500 Review

AZ-500 doesn't cover Purview compliance solutions or Priva at all — it's scoped to Azure infrastructure security. Data governance and privacy tooling is new territory for SC-100.

---

## What's New for SC-100

- Recognize compliance and privacy as related but distinct architecture problems requiring different Purview/Priva tools, not a single "compliance" bucket.
- Know Priva as **Privacy Risk Management**. Recognize **Subject Rights Requests** as its retired second product, which older questions may still name.
- Translate a named regulation into the specific Purview/Priva/Azure Policy combination that satisfies it, rather than citing the regulation alone as an answer.
- Compliance Manager now explicitly spans multicloud with 360+ prebuilt regulatory assessments — treat it as the cross-cloud compliance posture tool, not an Azure-only one.

---

## Residency vs. Sovereignty

| | **Residency** | **Sovereignty** |
| --- | --- | --- |
| Question | Where are the bytes? | Whose law applies, and who could open them? |
| Main control | **Allowed locations** policy | **Your own keys**, limits on operator access |
| Services | [[Azure Policy]] | [[Key Vault]] Managed HSM, external keys, [[Customer Lockbox]], [[Confidential Computing Enclaves]] |
| Often forgotten | Backups, logs, support data | Support staff in another country |

- "Data must **stay in the country**" → region policy.
- "The provider **must not be able to read it**" → keys and operator access. A region policy alone fails this.

**From a law to a proof:** law → result it wants → control → setting → proof → owner. Without proof and an owner, it's only an intention.

---

## Exam Tips

- "An individual is requesting their data be deleted" → **eDiscovery** today. If the options include **Priva Subject Rights Requests**, the question predates the retirement and that's the expected answer (study judgment).
- "Detect employees oversharing personal data externally" points to Priva Privacy Risk Management, not DLP alone, though the two can complement each other.
- "Preserve content for litigation" points to eDiscovery legal hold, not Records Management, which handles planned retention/disposal rather than litigation preservation.

---

## Common Exam Confusion

- **Priva vs. Purview compliance solutions** — personal data risk vs. organizational compliance obligations.
- **eDiscovery vs. Records Management** — reactive legal collection vs. proactive retention/disposal policy.
- **Compliance Manager vs. Defender for Cloud Regulatory Compliance** — process/attestation scoring vs. technical resource configuration scoring.

---

## Keywords

- Purview compliance solutions: Audit, Communication Compliance, Compliance Manager, Data Lifecycle Management, eDiscovery, Records Management
- Microsoft Priva: Privacy Risk Management; Subject Rights Requests (SRR, retired 9 May 2026)
- Data subject access request (DSAR)
- Legal hold vs. retention label
- Translating regulatory requirements into technical controls

---

## Related Services

- [[Lab 08 - Retention Policies]] — practice questions from the official SC-100 GitHub lab
- [[Purview]] — Purview's own product orientation map lives there; this note covers the Risk & Compliance area in depth.
- [[Purview Compliance Manager]] — control/assessment/group/regulatory-template object model behind the Compliance Manager score referenced here.
- [[eDiscovery]] — case/hold/review-set model behind the eDiscovery mentions here.
- [[Priva]] — full product depth (Privacy Risk Management, and what replaced Subject Rights Requests) lives there; this note covers the comparison against Purview.
- [[Security Posture Assessments]]
- [[Security Scoring Dashboards]]
- [[Azure Policy]]
- [[Microsoft Cloud Security Benchmark (MCSB)]]
- [[AI and Copilot Security Architecture]]
- [[Data Security Posture Management (DSPM)]]
- [[Purview Audit]]
- [[Insider Risk Management]]
- [[CertCrush Domain 2 - Operations, Identity and Compliance]] — a worked example from law to proof

---

## References

- [Microsoft Purview data compliance solutions](https://learn.microsoft.com/en-us/purview/purview-compliance) — Microsoft Learn
- [Microsoft Priva](https://learn.microsoft.com/en-us/privacy/priva/priva-overview) — Microsoft Learn
- [[Exam Objectives]]
- https://aka.ms/compliance
- https://aka.ms/servicetrust
- [Office 365 data subject requests for GDPR and CCPA](https://learn.microsoft.com/en-us/compliance/regulatory/gdpr-dsr-office365) — Microsoft Learn
