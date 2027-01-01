---
tags:
  - sc100
type: concept
domain:
  - best-practices
aliases:
  - MCRA
---

# Microsoft Cybersecurity Reference Architectures (MCRA)

> [!IMPORTANT]
> - **MCRA is the map**: diagrams of the security capabilities an organization should have, and how they fit together.
> - Hold the map next to what you own today, and the missing pieces are your **gap analysis**.
> - **MCRA gives you a picture. MCSB gives you a score.**
> - **Exam trap:** "Measure" or "score" → **MCSB**. "Map capabilities" or "target architecture" → **MCRA**.

## Purpose

MCRA is Microsoft's downloadable reference-architecture deck mapping Microsoft (and third-party) security capabilities onto [[Zero Trust]] principles across the full hybrid, multicloud, IoT, OT, and AI estate.

---

## In plain words

- MCRA is **one big PowerPoint deck** (aka.ms/MCRA, about 113 slides in the June 2026 release) that Microsoft updates every year or so.
- Think of it as a **map of a city's security**: every "building" (capability) an organization needs, which Microsoft product fills it, and the roads (integrations) between them.
- You compare the map with what you own. **The empty plots are your gaps.** Many customers find they already own capabilities, often in M365 E5, that they never switched on.
- Every slide has **speaker notes** explaining it, and in presentation mode each capability shows a tooltip and a docs link.
- It's for **security architects and technical leads**. The leadership version of the same story is the [[CISO Workshop]]; both live inside [[Security Adoption Framework (SAF)|SAF]].
- Deck-only details (PETE, the 10 Laws, Open Group mappings, AI shared responsibility, OT and data security architectures) are in the **[[MCRA Deck Cheat Sheet]]**.

---

## Memory Hooks

| If the question says… | Think |
| --- | --- |
| "Starting template for a security architecture", "target state" | **MCRA** |
| "Compare what we own with what Microsoft recommends" | **MCRA** |
| "Diagrams", "how capabilities integrate" | **MCRA** |
| "Hybrid of everything": legacy IT, multicloud, IoT, OT, AI | **MCRA** |
| "Antipatterns and best practices" | **MCRA** |
| "Technical architectures that use Zero Trust principles" | **MCRA**, a component of [[Security Adoption Framework (SAF)\|SAF]] |

**Not this one:** which control to switch on and track (MCSB), or the process for modernizing (SAF). **SAF is the roadmap. MCRA is the destination.**

---

## Why Architects Choose It

- Gives a capability-level target-state architecture instead of starting a security architecture from a blank slide.
- Maps concrete products — and how they integrate — directly onto Zero Trust principles and industry standards (e.g., The Open Group's Zero Trust Reference Model), closing the gap between abstract principle and product choice.
- Doubles as a gap-analysis tool: compare what an organization already owns/licenses against the reference diagrams to surface unused capability.
- Actively maintained and revised as products change. The **June 2026** release added [[Microsoft Agent 365]] across the diagrams, a new **Data Security** reference architecture, Microsoft Foundry, an updated AI Shared Responsibility Model, and the "two broken assumptions" framing of Zero Trust. The April 2025 revision added [[Microsoft Security Exposure Management|Security Exposure Management]], [[Microsoft Security Copilot|Security Copilot]], [[Windows LAPS]], passkeys, and Entra Verified ID, and de-emphasized Secure Score) — a living reference, not a static framework.

---

## When to Use

- Defining a target-state cybersecurity capability architecture for an organization.
- Comparing owned/licensed Microsoft security capabilities against what's actually deployed, to find coverage gaps.
- Preparing for or following up a Microsoft CISO or MCRA workshop.
- Learning how specific Microsoft capabilities integrate — each capability in the deck includes a short description and documentation link.

---

## When NOT to Use

- As a governance/adoption sequencing framework — that's [[Cloud Adoption Framework (CAF)]], not MCRA.
- As a scored compliance benchmark — that's MCSB, assessed via [[Security Posture Assessments]].
- As a substitute for reading Zero Trust guidance directly — MCRA maps capabilities onto Zero Trust, it doesn't redefine the principles; see [[Zero Trust]] for those.

---

## Architecture

```mermaid
flowchart TD
    SAF["Security Adoption Framework (SAF)"] --> MCRA["MCRA:<br/>capability-to-Zero-Trust mapping"]
    SAF --> Strategy["Strategy/governance guidance"]
    MCRA --> D1["Zero Trust user access"]
    MCRA --> D2["Security operations (SecOps/SOC)"]
    MCRA --> D3["Multicloud & cross-platform"]
    MCRA --> D4["OT / IoT"]
    MCRA --> D5["Infrastructure & DevSecOps"]
    MCRA --> D6["Attack chain coverage"]
```

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Need a capability-level target-state diagram?"] -->|Yes| MCRA2["Start from MCRA diagrams"]
    Q1 -->|No| Q2["Need to sequence adoption/governance over time?"]
    Q2 -->|Yes| CAF2["Use Cloud Adoption Framework"]
    Q2 -->|No| Q3["Need a scored compliance baseline?"]
    Q3 -->|Yes| MCSB2["Use MCSB via Defender for Cloud"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| MCRA vs. [[Cloud Adoption Framework (CAF)]] | MCRA maps capabilities to Zero Trust (what to deploy and how it fits together); CAF sequences the org-wide adoption lifecycle (when, in what order). |
| MCRA vs. MCSB | MCRA is a capability reference architecture; MCSB is a scored control baseline assessed via [[Security Posture Assessments]]. Easy to conflate since the exam names them together. |
| MCRA vs. [[Zero Trust]] guidance | Zero Trust defines the principles; MCRA maps specific Microsoft (and third-party) products onto those principles. |

---

## AZ-500 Review

Not covered in AZ-500 — AZ-500 teaches individual product configuration; MCRA is a higher-level, cross-product reference architecture that assumes that product knowledge already exists.

---

## What's New for SC-100

- Recognize MCRA as the named artifact behind the "align with MCRA and MCSB" exam objective — a specific, downloadable Microsoft deck, not a generic phrase.
- Use MCRA as the starting template/gap-analysis tool for a target-state architecture, and know its diagram categories (Zero Trust user access, SecOps, multicloud, OT, attack chain coverage, infrastructure/DevSecOps).
- MCRA is a component of Microsoft's broader [[Security Adoption Framework (SAF)|Security Adoption Framework (SAF)]] — know the relationship, not just the acronym.
- MCRA content shifts with product reality (recent revision moved emphasis from Secure Score toward Security Exposure Management) — treat it as a living reference, not a fixed syllabus.

---

## Exam Tips

- "Recommend a capability/target-state architecture using Microsoft's reference architecture" points to MCRA, not CAF or MCSB.
- Don't confuse MCRA (capability mapping) with MCSB (scored benchmark) just because both appear together in the same exam objective line.
- MCRA workshops are Microsoft-led, the same delivery pattern as a [[CISO Workshop]] or a Microsoft-led [[Cloud Adoption Security Review (CASR)]].
- MCRA is a subset of **Security Architecture Design Session (ADS) Module 1** (Zero Trust Architecture). Audience: architects. Leaders → [[CISO Workshop]]. "What do we own?" → SCAP. "How are we doing?" → ESA.

---

## Common Exam Confusion

- **MCRA vs. MCSB** — reference architecture (capability mapping) vs. scored benchmark (compliance baseline); easy to conflate since the exam objective names them together.
- **MCRA vs. CAF** — capability/target-state diagrams vs. adoption lifecycle sequencing.

---

## Keywords

- Microsoft Cybersecurity Reference Architectures
- Security Adoption Framework (SAF)
- Capability-to-Zero-Trust mapping
- Target-state security architecture
- Gap analysis / capability comparison
- Zero Trust user access diagram
- Attack chain coverage
- Security Exposure Management (current MCRA emphasis)

---

## Related Services

- [[Zero Trust]]
- [[Cloud Adoption Framework (CAF)]]
- [[Security Posture Assessments]]
- [[Microsoft Defender for Cloud]]
- [[Microsoft Sentinel]]
- [[Microsoft Security Copilot]]
- [[Security Adoption Framework (SAF)]]
- [[CISO Workshop]]
- [[MCRA Deck Cheat Sheet]]
- [[Microsoft Agent 365]]
- [[GitHub Advanced Security]]

---

## References

- [Microsoft Cybersecurity Reference Architectures (MCRA)](https://learn.microsoft.com/en-us/security/adoption/mcra) — Microsoft Learn
- [[Exam Objectives]]
- aka.ms/MCRA

