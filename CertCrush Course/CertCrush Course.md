---
tags:
  - sc100
type: index
aliases:
  - CertCrush
  - CertCrush video course
---

# CertCrush Course

Notes from the 9.5-hour YouTube course [SC-100 Full Course: Microsoft Cybersecurity Architect](https://www.youtube.com/watch?v=QphWoHyxTbU) by CertCrush (December 2026). The short notes keep only what is **new or explained better** than in the rest of this vault. Infrastructure, ransomware, and the traps and rules are also covered **in full**. All in our own words.

**How to read them:** product facts were checked on Microsoft Learn or come from a note that was. Lines marked **(course advice)** are the teacher's method, not Microsoft guidance.

## The Notes

| Read | File | Why |
| --- | --- | --- |
| **1** | [[Answering Design Questions]] | **The best part of the video.** What to do when two answers both work |
| 2 | [[CertCrush Domain 1 - Best Practices]] | Framework picker, recovery that works, three kinds of attacker |
| 3 | [[CertCrush Domain 2 - Operations, Identity and Compliance]] | Logs, automation, hybrid sign-in, evidence, sovereignty |
| 4 | [[CertCrush Domain 3 - Infrastructure]] | Which controls are even possible, network review, factories |
| 5 | [[CertCrush Domain 4 - Applications and Data]] | Copilot order, app ranking, retiring an app, what to fix first |
| **Last** | [[CertCrush Cheat Sheet]] | Everything on one page, for the day before the exam |

**In full, with worked examples and self-tests.** The notes above are short on purpose. These cover the topics worth more time:

| Topic | File |
| --- | --- |
| **Ransomware and backup**, in Microsoft's order | [[CertCrush Ransomware and Backup]] |
| **Infrastructure 1:** posture, Defender plans, attack paths | [[CertCrush Infrastructure 1 - Posture and Attack Paths]] |
| **Infrastructure 2:** servers, laptops, phones, LAPS | [[CertCrush Infrastructure 2 - Servers and Endpoints]] |
| **Infrastructure 3:** factories and IoT | [[CertCrush Infrastructure 3 - Factories and IoT]] |
| **Infrastructure 4:** SaaS, PaaS, IaaS, containers, AI services | [[CertCrush Infrastructure 4 - Service Models, Containers and AI]] |
| **Infrastructure 5:** network review and SSE | [[CertCrush Infrastructure 5 - Network Review]] |
| **Ten traps**, each with an example | [[CertCrush Ten Traps - Worked Examples]] |
| **Ten rules**, each with an example | [[CertCrush Ten Rules - Worked Examples]] |

---

## Where the Video Is Wrong or Out of Date

> [!WARNING]
> **Learn the right-hand column.** The first row would cost you a ransomware order question.

| The video says | Correct | Note |
| --- | --- | --- |
| Ransomware: **privileged access first**, then backups, then entry, then detection | **Recovery plan first → limit the damage (privileged access) → make it hard to get in** | [[Ransomware Resiliency and BCDR]] |
| Unused permissions across clouds → **Entra Permissions Management** | **Retired** on 1 November 2025. Use **CIEM in Defender CSPM** | [[Securing Privileged Access]] |
| Seeing which mail was accessed needs the **higher** audit tier | `MailItemsAccessed` is in **Audit (Standard)**, on by default for E3 and E5 users | [[Purview Audit]] |
| System-assigned identity is the **default** for one resource | Microsoft finds **user-assigned** better in more cases. Choose system-assigned when the identity must be **deleted with the resource** | [[Managed Identities]] |
| Federated credentials go on an **app registration** | They also work on a **user-assigned managed identity** | [[Workload Identity Federation]] |
| The open-source database plan covers **MariaDB** | Learn lists **PostgreSQL and MySQL** | [[Microsoft Defender for Cloud]] |
| Domain weights are exactly **23, 27, 27, 23%** | Microsoft publishes **ranges**: 20–25, 25–30, 25–30, 20–25% | [[Exam Objectives]] |
| Defender for Cloud has one secure score, counted per control | That is the **classic** score. The Defender portal has a **risk-based** Cloud Secure Score | [[Secure Score Mechanics]] |
| WAF managed rules = the OWASP core rule set | **CRS** is Application Gateway only. Microsoft's own set is **DRS** | [[Azure Web Application Firewall]] |
| Defender for Cloud Apps finds and quarantines files at rest | File policies retire on **6 January 2027**. Use **Purview DLP** | [[SaaS Application Discovery and Control]] |
| A **Contributor** can also give out roles | It **can't**. That needs Owner, User Access Administrator or Role Based Access Control Administrator | [[CertCrush Infrastructure 1 - Posture and Attack Paths]] |
| **Intune** manages Windows Server like a laptop | Servers don't enroll. Intune only sends them **Defender security settings** | [[CertCrush Infrastructure 2 - Servers and Endpoints]] |
| A firewall rule in the hub is enough to stop traffic between spokes | Only if **routes** send the traffic through the firewall | [[CertCrush Infrastructure 5 - Network Review]] |
| "We need an HSM" makes self-hosting right | Key Vault **Premium** and **Managed HSM** are managed and use HSMs | [[CertCrush Ten Rules - Worked Examples]] |

---

## Chapters

Use this to rewatch one weak topic. **Bold** = worth watching, because the explanation is good.

| Start | Chapter | Vault note |
| --- | --- | --- |
| [0:04](https://www.youtube.com/watch?v=QphWoHyxTbU&t=267s) | Zero Trust as an elimination tool | [[Zero Trust]] |
| [0:26](https://www.youtube.com/watch?v=QphWoHyxTbU&t=1578s) | **Choosing the right framework** | [[Frameworks Cheat Sheet]] |
| [0:47](https://www.youtube.com/watch?v=QphWoHyxTbU&t=2850s) | Ransomware and backup (**wrong order**, see above) | [[Ransomware Resiliency and BCDR]] |
| [1:08](https://www.youtube.com/watch?v=QphWoHyxTbU&t=4109s) | CAF and landing zones | [[Azure Landing Zones]] |
| [1:29](https://www.youtube.com/watch?v=QphWoHyxTbU&t=5366s) | Insiders, supply chain, DevSecOps, AI | [[DevOps Security]], [[Insider Risk Management]] |
| [1:52](https://www.youtube.com/watch?v=QphWoHyxTbU&t=6722s) | Defender XDR vs. Sentinel | [[Microsoft Defender XDR]], [[Microsoft Sentinel]] |
| [2:12](https://www.youtube.com/watch?v=QphWoHyxTbU&t=7966s) | Logging and incident workflow | [[Security Operations]] |
| [2:33](https://www.youtube.com/watch?v=QphWoHyxTbU&t=9238s) | **Identity as the control plane** | [[Identity as the Security Perimeter]] |
| [2:57](https://www.youtube.com/watch?v=QphWoHyxTbU&t=10647s) | Conditional Access, CAE, agents | [[Conditional Access]] |
| [3:19](https://www.youtube.com/watch?v=QphWoHyxTbU&t=11977s) | Privileged access | [[Securing Privileged Access]] |
| [3:43](https://www.youtube.com/watch?v=QphWoHyxTbU&t=13389s) | **Compliance: control to evidence** | [[Compliance and Privacy]] |
| [4:03](https://www.youtube.com/watch?v=QphWoHyxTbU&t=14623s) | Posture across clouds | [[Security Posture Assessments]] |
| [4:25](https://www.youtube.com/watch?v=QphWoHyxTbU&t=15945s) | **Workload plans and attack paths** | [[Cloud Workload Protection (CWPP)]] |
| [4:47](https://www.youtube.com/watch?v=QphWoHyxTbU&t=17260s) | Servers, endpoints, LAPS | [[Securing Server and Client Endpoints]] |
| [5:11](https://www.youtube.com/watch?v=QphWoHyxTbU&t=18676s) | **Factories (OT)** | [[OT and ICS Security]] |
| [5:34](https://www.youtube.com/watch?v=QphWoHyxTbU&t=20072s) | **SaaS, PaaS, IaaS, containers, AI** | [[Shared Responsibility Model]] |
| [5:56](https://www.youtube.com/watch?v=QphWoHyxTbU&t=21391s) | **Network review to SSE** | [[Evaluating Network Security and SSE Solutions]] |
| [6:19](https://www.youtube.com/watch?v=QphWoHyxTbU&t=22745s) | Securing Microsoft 365 | [[Securing Microsoft 365]] |
| [6:42](https://www.youtube.com/watch?v=QphWoHyxTbU&t=24166s) | **Labels, DLP, Copilot** | [[Sensitivity Labels]], [[Purview Data Loss Prevention]] |
| [7:05](https://www.youtube.com/watch?v=QphWoHyxTbU&t=25533s) | **Application portfolio** | [[Full Lifecycle Application Security Strategy]] |
| [7:29](https://www.youtube.com/watch?v=QphWoHyxTbU&t=26972s) | Workload identity, APIs, WAF | [[API Management and Security]] |
| [7:53](https://www.youtube.com/watch?v=QphWoHyxTbU&t=28392s) | Data and encryption | [[Data Classification and Protection]] |
| [8:16](https://www.youtube.com/watch?v=QphWoHyxTbU&t=29819s) | **10 case study traps** | [[Answering Design Questions]] |
| [8:35](https://www.youtube.com/watch?v=QphWoHyxTbU&t=30952s) | **10 design rules** | [[Answering Design Questions]] |
| [8:55](https://www.youtube.com/watch?v=QphWoHyxTbU&t=32123s) | Last-week plan | [[Study Plan]] |
| [9:14](https://www.youtube.com/watch?v=QphWoHyxTbU&t=33283s) | **Quick review (22 minutes)** | [[CertCrush Cheat Sheet]] |

**Short on time?** Watch the last four chapters only, about 75 minutes.

---

## Related

- [[YT Cheat Sheet]]
- [[Pluralsight SC-100 Course Lessons]]
- [[Case Studies]]
- [[Corrected Facts]]

## References

- [SC-100 Full Course](https://www.youtube.com/watch?v=QphWoHyxTbU): CertCrush, YouTube (read from its captions)
- [Protect your organization against ransomware](https://learn.microsoft.com/en-us/security/ransomware/protect-against-ransomware): Microsoft Learn
- [Use MailItemsAccessed to investigate compromised accounts](https://learn.microsoft.com/en-us/purview/audit-log-investigate-accounts): Microsoft Learn
- [Managed identity best practices](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identity-best-practice-recommendations): Microsoft Learn
- [Workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation): Microsoft Learn
- [Permissions Management retirement](https://learn.microsoft.com/en-us/previous-versions/entra/permissions-management/overview): Microsoft Learn
- [Defender for open-source databases](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-databases-introduction): Microsoft Learn
