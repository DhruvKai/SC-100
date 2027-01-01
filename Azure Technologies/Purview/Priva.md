---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
aliases:
  - Priva
  - Microsoft Priva
  - Privacy Risk Management
---
# Microsoft Priva

> [!IMPORTANT]
> - **Priva looks for personal data being handled badly**: shared too widely, sent across borders, or kept too long.
> - **Priva = people's privacy. Purview = the company's data duties.**
> - **It finds and advises. It doesn't block.** Blocking a share → DLP or a sensitivity label.
> - "Give me or delete **my** data" → **[[eDiscovery]]** now. Priva Subject Rights Requests retired in May 2026.
> - **Exam trap:** "Keep it for a court case" → **eDiscovery hold**, never Priva.

## Purpose

Microsoft's privacy product: finds **risky handling of personal data** (overshared, moved across boundaries, or kept too long) and helps data owners fix it.

> **Subject Rights Requests retired on 9 May 2026.** Priva is now **Privacy Risk Management** only. Individual access and erasure requests go through [[Purview]] **[[eDiscovery]]**.

---

## Why Architects Choose It

- GDPR, CCPA and similar laws care about **how personal data is handled**, not only whether it leaks.
- It spots problems **before** a breach or complaint, and sends the fix to the person who owns the file.
- It looks at personal data risk only, so it sits next to [[Data Security Posture Management (DSPM)|DSPM]], not in place of it.

---

## When to Use

| Policy type | Detects |
| --- | --- |
| **Data overexposure** | Personal data shared too broadly (open links, large groups) |
| **Data transfer** | Personal data moving between departments, regions or outside the organization |
| **Data minimization** | Personal data that's old or unused |

- Giving users tips and remediation prompts inside Microsoft 365.

## When NOT to Use

- **One person asks for a copy or deletion of their data** → [[eDiscovery]].
- Legal hold, litigation → [[eDiscovery]]. Retention and disposal → Records Management ([[Compliance and Privacy]]).
- **Blocking** a share → DLP and sensitivity labels ([[Data Classification and Protection]]).
- Wider sensitive-data exposure, not specific to privacy → [[Data Security Posture Management (DSPM)|Purview DSPM]].

**Scope:** Exchange Online, SharePoint, OneDrive and Teams. Priva also evaluates data sources **registered through Purview**.

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["One person wants access to,<br/>or erasure of, their own data?"] -->|Yes| A1["Purview eDiscovery<br/>(older questions: Priva Subject Rights Requests)"]
    Q1 -->|No| Q2["Personal data overshared,<br/>transferred or kept too long?"]
    Q2 -->|Yes| A2["Priva Privacy Risk Management"]
    Q2 -->|No| Q3["Legal hold or retention schedule?"]
    Q3 -->|Yes| A3["Purview eDiscovery / Records Management"]
    Q3 -->|No| A4["General sensitive-data exposure:<br/>Purview DSPM"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| Priva vs. [[Purview]] compliance solutions | Personal data risk vs. organizational obligations (audit, hold, retention). See [[Compliance and Privacy]]. |
| Priva vs. [[Data Security Posture Management (DSPM)\|Purview DSPM]] | Is the driver a **privacy law**, or general **data security**? Both flag oversharing. |
| Priva vs. [[Data Classification and Protection\|DLP]] | Detects and recommends vs. blocks. |
| Priva Subject Rights Requests (retired) vs. [[eDiscovery]] | SRR was a dedicated request workflow with due dates and redaction. eDiscovery now does the search, review, export and delete. |

---

## AZ-500 Overlap

None. AZ-500 doesn't cover Priva.

## What's New in SC-100

- Separate privacy risk from compliance and from data security, and pick the matching tool.
- The current SC-100 outline doesn't name Priva ([[Exam Objectives]]), so treat it as background.
- Licensing: **Privacy Risk Management is an add-on**, even with Microsoft 365 E5.

---

## Exam Tips

- "Detect personal data overshared or crossing a regional boundary" → **Priva Privacy Risk Management**.
- "An individual requests a copy or deletion of their data" → **eDiscovery** today. If **Priva Subject Rights Requests** is offered as an option, the question predates the retirement and that's the expected answer (study judgment, not Microsoft guidance).
- "Preserve content for litigation" → eDiscovery hold, never Priva.

## Common Exam Confusion

- **Priva vs. eDiscovery**: risk detection vs. finding and exporting specific content.
- **Priva vs. DSPM**: privacy law vs. general data security.

---

## Keywords

- Microsoft Priva, Privacy Risk Management
- Data overexposure, data transfer, data minimization
- Personal data, GDPR, CCPA
- Data subject access request (DSAR), right to erasure
- Subject Rights Requests (SRR, retired 9 May 2026)

---

## Related Services

- [[Compliance and Privacy]]
- [[Purview]]
- [[eDiscovery]]
- [[Data Security Posture Management (DSPM)]]
- [[Data Classification and Protection]]
- [[Microsoft 365 Licensing]]
- [[Security Scoring Dashboards]]

---

## References

- [Microsoft Priva overview](https://learn.microsoft.com/en-us/privacy/priva/priva-overview) — Microsoft Learn
- [Priva Privacy Risk Management](https://learn.microsoft.com/en-us/privacy/priva/risk-management) — Microsoft Learn
- [Microsoft Priva service description](https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-priva-service-description) — Microsoft Learn
- [Office 365 data subject requests for GDPR and CCPA](https://learn.microsoft.com/en-us/compliance/regulatory/gdpr-dsr-office365) — Microsoft Learn
- [[Exam Objectives]]
