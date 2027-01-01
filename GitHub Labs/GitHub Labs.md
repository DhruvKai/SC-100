---
tags:
  - sc100
  - lab
type: index
aliases:
  - SC-100 GitHub Labs
  - Microsoft Learning labs
  - SC-100 labs
---

# SC-100 GitHub Labs (as exam questions)

> [!IMPORTANT]
> - **These are labs, not case studies.** They are the hands-on exercises from Microsoft's instructor-led SC-100 course ([MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect)). They expect a lab tenant from the training provider, so outside a class you'd need your own tenant.
> - **The exam won't ask you to click through them.** It asks the *decision* each lab hides: *which* tool, *which* setting, *which* role, *why not the other one*. These notes turn each lab into those questions.
> - **For real case-study practice**, use the four **Microsoft Learn interactive case studies** (below) and the vault's own [[Case Studies]].
> - **Exam trap:** portal clicks go out of date. Learn **why** a tool was chosen, not where its button is.

## Purpose

Rewrites the 12 official SC-100 GitHub labs as exam-style questions with worked solutions, so the implementation steps become architecture decisions.

---

## What's on the msfthub SC-100 page

| Tab | What it is | Exam value |
| --- | --- | --- |
| **Case Studies** | 4 **Microsoft Learn interactive case studies** (scenario → requirements → design questions) | **Highest.** Same shape as the exam's case studies |
| **Applied Skills** | 7 Microsoft Learn credentials (Entra, Defender XDR, Defender for Cloud compliance, Purview DLP/IP, Copilot data protection, retention/eDiscovery, AI security) | Medium. Hands-on, but builds product knowledge |
| **Microsoft Learn** | 23 tutorials and exercises (Key Vault, GSA, managed identities, WAF, APIM, Defender plans…) | Low to medium. Implementation level |
| **Microsoft GitHub** | **12 instructor-led labs**, covered on this page | Medium **if you convert them to decisions**, which is what these notes do |

### Microsoft Learn interactive case studies (do these too)

| Case study | Learning path |
| --- | --- |
| [Modernizing identity and data security](https://learn.microsoft.com/training/modules/case-study-identity-data-security/) | Design security operations, identity, and compliance capabilities |
| [Modernizing user access control and threat resilience](https://learn.microsoft.com/training/modules/case-study-access-control-threat-resilience/) | Design security operations, identity, and compliance capabilities |
| [Securing endpoints and infrastructure](https://learn.microsoft.com/training/modules/case-study-endpoints-infrastructure/) | Design security solutions for infrastructure |
| [Securing apps and data](https://learn.microsoft.com/training/modules/case-study-apps-data/) | Design security solutions for applications and data |

---

## The 12 Labs

| # | Lab | SC-100 area | The decision it hides |
| --- | --- | --- | --- |
| 01 | [[Lab 01 - Compliance Assessment]] | Compliance | Compliance Manager vs. Defender for Cloud regulatory compliance. Per-assessment access |
| 02 | [[Lab 02 - Configure Entra ID]] | Identity | User consent + admin consent workflow. Authentication strength vs. methods policy |
| 03 | [[Lab 03 - Conditional Access]] | Identity | Named locations, block-outside-trusted design, safe rollout, CAE strict location |
| 04 | [[Lab 04 - Cross-tenant Synchronization]] | Identity | Cross-tenant sync vs. B2B invite. Inbound vs. outbound settings. Domain allow list |
| 05 | [[Lab 05 - Security Operations Center]] | Security operations | Sentinel roles (Reader, Responder, Contributor). Table- and resource-context RBAC |
| 06 | [[Lab 06 - Shadow IT]] | SaaS / apps | MDE + MDCA discovery and blocking. App discovery policies |
| 07 | [[Lab 07 - Data Classification Framework]] | Data | Custom SIT vs. EDM vs. trainable classifier. Auto-apply retention labels |
| 08 | [[Lab 08 - Retention Policies]] | Data | Retention policy vs. label. Principles of retention. Label settings |
| 09 | [[Lab 09 - Managing External Attack Surface]] | Posture | Defender EASM asset states. Sending EASM data to Sentinel |
| 10 | [[Lab 10 - Secure Infrastructure]] | Infrastructure | Arc + Defender for Servers for on-prem. AMA + DCR. Adding NIST |
| 11 | [[Lab 11 - Security Posture Management]] | Posture | Unified RBAC custom roles. Secure Score action statuses |
| 12 | [[Lab 12 - Endpoint Security]] | Endpoints | Intune security baselines. macOS antivirus and FileVault |

---

## How to use these notes

1. **Read the scenario, then answer every question before scrolling.** Use paper, as in the [[Case Studies]] method.
2. **Mark your confidence** (sure / 50-50 / guess). Check the 50-50s even if you got them right.
3. **Read "How to solve the lab"** only after the questions. It shows where each answer lives in the portal, which helps recall.
4. **Read "Lab gotchas".** Several labs contain small errors or simplifications that the exam would mark wrong (for example Lab 08's 10-year label for an 11-year law, and its deletion-only label setting).

**Writing rule for these pages:** question sections have **no wiki links**, so they give no hints. Solutions link to the concept notes.

---

## Related

- [[Case Studies]]: original exam-style case studies with answer keys
- [[00 Lab Journals Home]]: personal lab experience logs
- [[Study Plan]]
- [[Exam Objectives]]
- [[Architecture Decisions]]
