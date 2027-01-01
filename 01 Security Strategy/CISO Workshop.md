---
tags:
  - sc100
type: concept
domain:
  - best-practices
aliases:
  - Chief Information Security Officer Workshop
  - CISO Briefing
---

# CISO Workshop

> [!IMPORTANT]
> - **The CISO Workshop teaches leaders how to run security as a program**: strategy, business alignment, risk, governance, metrics.
> - **It's for the people who decide**: CISOs, CIOs, security and IT directors, and senior architects.
> - **MCRA = how the technology fits together. CISO Workshop = how the people, priorities and money are organized.** Both are parts of [[Security Adoption Framework (SAF)|SAF]].
> - **Exam trap:** Leaders and strategy → **CISO Workshop**. Architects and diagrams → **MCRA**. The **audience** decides.

## Purpose

A Microsoft [[Security Adoption Framework (SAF)|Security Adoption Framework]] workshop that helps security leaders modernize their security program with [[Zero Trust]] principles and align it to business goals and risk.

---

## In plain words

- Picture a new CISO who has to answer "**where do I even start?**" The CISO Workshop is Microsoft's answer, built from lessons learned at Microsoft and its customers.
- It doesn't teach products. It teaches **how to organize security**: which risks matter to the business, how to talk to executives, who is accountable for what, how to measure progress, and how to prioritize.
- Then it walks through each **security discipline** (access control, security operations, asset protection, governance, innovation security) at a strategy level.
- After it, technical teams go deeper with [[Microsoft Cybersecurity Reference Architectures (MCRA)|MCRA]] and the architecture design sessions.

---

## Memory Hooks

| If the question says… | Think |
| --- | --- |
| "Security strategy and program", "leadership", "CISO and CIO audience" | **CISO Workshop** |
| "Align security to business priorities", "engage executives", "risk insights" | **CISO Workshop** (Part B) |
| "Capability diagrams", "how products integrate", "security architects" | **MCRA**, not the CISO Workshop |
| "What do we own? Are we using it?" | **SCAP**, not the CISO Workshop |
| "Umbrella that contains the CISO Workshop and MCRA" | **SAF** |

---

## Structure

| Part | Covers |
| --- | --- |
| **Part A: Key context and fundamentals** | Threat trends, how security roles and responsibilities are changing, recommended strategy |
| **Part B: Business alignment** | Engaging business leaders on security, risk insights, integrating security into business risk |
| **Part C: Security disciplines** | Access control, security operations, asset protection, security governance, innovation security |

### Delivery options

| Option | What it is |
| --- | --- |
| **Self-service** | Videos and slides on Learn (aka.ms/CISOworkshop), about 4 hours |
| **CISO Briefing** | Expert-led discussion, under 4 hours |
| **Full CISO Workshop** | Expert-led, two days: includes a Microsoft case study, maturity model discussions and reference modernization plans |

The expert-led versions are run through **Microsoft Unified**; ask your Customer Success Account Manager.

---

## Why Architects Choose It

- Gives the **strategy layer** that architecture decisions hang from: without agreed business priorities and accountability, an architecture has nothing to optimize for.
- Moves security from "the security team's job" to an **organization-wide accountability model**, the first broken assumption that [[Zero Trust]] corrects.
- Supplies the **business-risk language** needed to justify architecture investments to executives.
- One of the sources Microsoft synthesizes into [[Microsoft Cloud Security Benchmark (MCSB)|MCSB]].

---

## When to Use

- Building or resetting a security program and strategy.
- Aligning security priorities with business leaders and risk appetite.
- Defining roles, accountability, governance and metrics.
- Before the technical deep dives (MCRA, ADS modules), so architecture serves agreed business goals.

---

## When NOT to Use

- Choosing or integrating specific products → [[Microsoft Cybersecurity Reference Architectures (MCRA)|MCRA]] and the ADS modules.
- Finding out which licensed features you aren't using → **Security Capability Adoption Planning (SCAP)**.
- Assessing current configuration against best practice → **Enterprise Security Assessment (ESA)** or [[Security Posture Assessments]].
- Governing cloud adoption over time → [[Cloud Adoption Framework (CAF)]].

---

## Architecture

```mermaid
flowchart TD
    SAF["Security Adoption Framework (SAF)"] --> CISO["CISO Workshop<br/>Strategy and Program<br/>(CISO, CIO)"]
    SAF --> MCRA["MCRA<br/>End-to-end architecture<br/>(architects)"]
    SAF --> ADS["ADS Modules 2-6<br/>Technical plans per initiative"]
    SAF --> SCAP["SCAP<br/>What do we own?"]
    SAF --> ESA["ESA<br/>How are we doing?"]
    CISO --> MCRA --> ADS
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| CISO Workshop vs. [[Microsoft Cybersecurity Reference Architectures (MCRA)\|MCRA]] | Program, strategy and governance for leaders vs. technical architecture and product mapping for architects |
| CISO Workshop vs. [[Security Adoption Framework (SAF)\|SAF]] | One component (strategy and program) vs. the umbrella that contains it |
| CISO Workshop vs. SCAP | How to run security vs. which owned products to adopt first |
| CISO Workshop vs. [[Cloud Adoption Framework (CAF)\|CAF]] | Security program strategy vs. the cloud adoption lifecycle |
| CISO Workshop vs. [[Cloud Adoption Security Review (CASR)\|CASR]] | Strategy workshop vs. a review of cloud security posture |

---

## AZ-500 Review

Not in AZ-500. AZ-500 is about configuring controls; the CISO Workshop sits above all of them at the program level.

---

## What's New for SC-100

- Know it as the **"Strategy and Program"** part of SAF, aimed at CISO/CIO audiences.
- Its business-alignment content underpins the SC-100 objective to design a security strategy aligned with business goals.
- Expect it in "which Microsoft resource should leadership use" questions, alongside MCRA, SAF and CAF.

---

## Exam Tips

- Audience words (**CISO, CIO, leadership, program, strategy, business alignment**) point to the CISO Workshop.
- Architecture or capability words point to MCRA.
- Both sit inside SAF; neither replaces the other.

---

## Common Exam Confusion

- **CISO Workshop vs. MCRA:** both are SAF decks with workshops. The audience decides: leaders → CISO Workshop; architects → MCRA.
- **CISO Workshop vs. Zero Trust workshop:** the Zero Trust workshop guides deployment across pillars; the CISO Workshop is program strategy.

---

## Keywords

- CISO Workshop, CISO Briefing
- Security strategy and program
- Business alignment, engaging business leaders, risk insights
- Microsoft Unified, expert-led workshop
- aka.ms/CISOworkshop

---

## Related Services

- [[Security Adoption Framework (SAF)]]
- [[Microsoft Cybersecurity Reference Architectures (MCRA)]]
- [[MCRA Deck Cheat Sheet]]
- [[Zero Trust]]
- [[Microsoft Cloud Security Benchmark (MCSB)]]
- [[Frameworks Cheat Sheet]]

---

## References

- [CISO Workshop: Accelerate Security Program Maturity](https://learn.microsoft.com/en-us/security/adoption/the-ciso-workshop) — Microsoft Learn
- [CISO Workshop videos](https://learn.microsoft.com/en-us/security/adoption/the-ciso-workshop-videos) — Microsoft Learn
- [Engage business leaders on security strategy](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-strategy-engage) — Microsoft Learn
- MCRA deck, June 2026 (aka.ms/MCRA): SAF workshops slide
