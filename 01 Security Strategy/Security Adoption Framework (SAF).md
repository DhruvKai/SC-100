---
tags:
  - sc100
type: concept
domain:
  - best-practices
aliases:
  - SAF
  - Security Adoption Framework
  - Microsoft security adoption model
---

# Security Adoption Framework (SAF)

> [!IMPORTANT]
> - **SAF is the operating model for modernizing all of security.** It gets business, technology and security teams working from one plan.
> - Four parts: **business scenarios** (what we want), **security disciplines** (the work), **technologies** (what to protect), **technical solutions** (how we do it).
> - **SAF is the roadmap. MCRA is the destination.** All of security, any cloud → SAF. Adopting Azure → CAF.
> - **Exam trap:** "Azure landing zone" or "move to Azure" → **CAF**, even though SAF also says "adoption".

## Purpose

SAF (Microsoft Learn also called it the "Microsoft security adoption model") is Microsoft's umbrella, role-aware model for end-to-end security modernization — it unifies previously scattered guidance ([[Microsoft Cybersecurity Reference Architectures (MCRA)|MCRA]], SDL, Zero Trust/CISO workshops, incident response playbooks, privileged access guidance) into one structure spanning business strategy through implementation.

---

## Memory Hooks

| If the question says… | Think |
| --- | --- |
| "End-to-end security modernization" across strategy, governance, architecture and operations | **SAF** |
| "Connect business, technology and security roles" | **SAF** |
| "Business scenarios, security disciplines, technologies, technical solutions" | **SAF** |
| "[[CISO Workshop]]", "MCRA" as parts of something bigger | **SAF** is the something bigger |
| "Hybrid, multicloud, multiplatform" plus "modernization strategy" | **SAF**, not CAF |

**Not this one:** a quick-win list (RaMP), Azure landing zones (CAF), or the diagrams themselves (MCRA).

---

## Why Architects Choose It

- Consolidates guidance that used to live in separate decks/pages (MCRA, Security Development Lifecycle, Zero Trust and [[CISO Workshop|CISO workshops]] (program strategy for CISO/CIO leaders), the Immutable Laws of Security, privileged access/workstation guidance, IR playbooks) into one navigable model instead of five.
- Built on four connected components: **business scenarios** (business leaders and risk owners), **security disciplines** (security teams), **technologies** and **technical solutions** (technology and product teams). Each group gets guidance for its own role. There's no fixed starting point.
- Delivered hands-on via **SAF workshops** through Microsoft Unified — same delivery pattern as [[CISO Workshop|CISO workshops]] and a Microsoft-led [[Cloud Adoption Security Review (CASR)|CASR]].
- Explicitly aligns with [[Zero Trust]] principles, [[Secure Future Initiative (SFI)|SFI]] patterns, and external open standards — a cross-framework anchor rather than a Microsoft-only silo.

---

## When to Use

- Planning multi-year, org-wide security modernization that spans strategy, architecture, and operations — not just a single Azure adoption project.
- Needing role-specific guidance: a business-outcome narrative for leadership, a discipline-level plan for architects, and an implementation checklist for engineers, all traceable to the same model.
- Consolidating fragmented internal use of MCRA, Zero Trust workshops, IR playbooks, and privileged access guidance into one coherent roadmap.
- Preparing for or following up a Microsoft Unified-delivered SAF workshop.

---

## When NOT to Use

- For Azure-specific subscription/landing zone sequencing — that's [[Cloud Adoption Framework (CAF)|CAF]]'s Ready/Govern/Secure methodologies, not SAF (SAF is product- and cloud-agnostic).
- As a synonym for MCRA — MCRA is one integrated input into SAF's technology-pillar guidance, not the whole model.
- As a scored compliance baseline — that's [[Microsoft Cloud Security Benchmark (MCSB)|MCSB]].
- For a single workload's architecture trade-offs — that's the [[Azure Well-Architected Framework (WAF)|WAF]] Security pillar.

---

## Architecture

```mermaid
flowchart TD
    BS["Business scenarios<br/>(business leaders)"] --> SD["Security disciplines<br/>(security/IT leaders, architects)"]
    SD --> TP["Technologies<br/>(what to protect)<br/>identity, endpoints, apps, data,<br/>infrastructure, networks, AI"]
    TP --> TS["Technical solutions<br/>(implement and operate)"]

    subgraph Integrates["Existing guidance it integrates"]
        MCRA2["MCRA"]
        SDL["Security Development Lifecycle"]
        ZTW["Zero Trust / CISO workshops"]
        IL["Immutable Laws of Security"]
        PAW2["Privileged access/workstation guidance"]
        IR["Incident response playbooks"]
    end

    Integrates --> SD
    ZT2["Zero Trust principles"] -.aligns.-> BS
    SFI2["SFI patterns"] -.aligns.-> BS
```

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Need an end-to-end, role-aware security modernization roadmap<br/>(business → discipline → implementation)?"] -->|Yes| SAF2["Use the SAF adoption model"]
    Q1 -->|No, Azure-specific adoption sequencing| CAF2["Use Cloud Adoption Framework"]
    Q1 -->|No, just a capability/target-state deck| MCRA3["Use MCRA directly"]
    Q1 -->|No, need a scored baseline| MCSB2["Use MCSB"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| SAF vs. [[Microsoft Cybersecurity Reference Architectures (MCRA)\|MCRA]] | SAF is the umbrella adoption model (business scenarios, security disciplines, technologies, technical solutions); MCRA is the technical blueprint inside it, not the whole model. |
| SAF vs. [[Cloud Adoption Framework (CAF)]] | SAF is a product-/cloud-agnostic, end-to-end security modernization model; CAF's Secure methodology is specifically the security track within Azure's adoption lifecycle. They overlap in intent but live under different Microsoft Learn content trees. |
| SAF workshops vs. Microsoft-led [[Cloud Adoption Security Review (CASR)\|CASR]] | Both are Microsoft Unified-delivered engagements; SAF workshops cover the full adoption model, CASR specifically scores landing zone security against CAF's Secure methodology. |

---

## AZ-500 Review

Not covered in AZ-500 at all — this is program-structure/roadmap knowledge, not a configurable control, so it's entirely new territory for SC-100.

---

## What's New for SC-100

- Know SAF's four components (business scenarios, security disciplines, technologies, technical solutions) and which role group uses each. Older material lists three, with "technology pillars" last.
- Recognize that MCRA, SDL, Zero Trust/[[CISO Workshop|CISO workshops]], the Immutable Laws of Security, privileged access guidance, and IR playbooks are *ingredients* SAF integrates, not competing frameworks — don't treat MCRA as interchangeable with SAF.
- SAF workshops are a named, Microsoft Unified-delivered engagement, parallel to CISO workshops and Microsoft-led CASR — recognize the delivery pattern.

---

## Exam Tips

- "Consolidate scattered Microsoft security guidance into one structured, role-based adoption plan" → SAF, not CAF or MCRA alone.
- Don't equate SAF with MCRA on the exam — MCRA is a named component, not the umbrella.
- A scenario about Azure subscription/landing zone sequencing specifically still points to CAF, even though SAF also covers "security adoption."

---

## Common Exam Confusion

- **SAF vs. MCRA** — SAF is the umbrella adoption model integrating MCRA as one input; MCRA alone is just the capability-to-Zero-Trust mapping deck.
- **SAF vs. CAF** — SAF spans all of security modernization (any product, any cloud) structured by business scenario, discipline, technology and technical solution; CAF's Secure methodology is the security track specifically within Azure's adoption lifecycle.

---

## Keywords

- Security Adoption Framework, security adoption model
- Business scenarios / security disciplines / technologies / technical solutions (older: technology pillars)
- SAF workshops, Microsoft Unified
- End-to-end security modernization
- Role-aware, repeatable guidance
- Integrates MCRA, SDL, Zero Trust/[[CISO Workshop|CISO workshops]], Immutable Laws of Security, privileged access guidance, IR playbooks

---

## Related Services

- [[Microsoft Cybersecurity Reference Architectures (MCRA)]]
- [[Zero Trust]]
- [[Cloud Adoption Framework (CAF)]]
- [[Cloud Adoption Security Review (CASR)]]
- [[Secure Future Initiative (SFI)]]
- [[Security Operations]]
- [[Securing Privileged Access]]
- [[Rapid Modernization Plan (RaMP)]] — the quick-win plans.
- [[Microsoft Incident Response (DART)]] — the source of the IR playbooks SAF integrates.

---

## References

- [Microsoft Security Adoption Framework (SAF)](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-model) — Microsoft Learn
- [Microsoft security adoption overview](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-journey) — Microsoft Learn
- [[Exam Objectives]]
