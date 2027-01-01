---
tags:
  - sc100
type: concept
domain:
  - best-practices
aliases:
  - CAF
---

# Cloud Adoption Framework (CAF)

> [!IMPORTANT]
> - **CAF is the plan for moving a whole organization to Azure**: what to do, and in what order.
> - **Whole organization → CAF. One workload → WAF.**
> - **Ready** builds the foundation. **Govern** sets and enforces the rules. **Secure** protects against attackers.
> - **Exam trap:** Policy and compliance → **Govern**. Detecting and responding → **Secure**. Both sound like "security", so read the verb.

## Purpose

CAF is Microsoft's structured roadmap (Strategy, Plan, Ready, Adopt, Govern, Secure, Manage) for adopting and operating Azure; architects use it to sequence *when* and *how* security and governance get embedded into that lifecycle.

---

## Memory Hooks

| If the question says… | Think |
| --- | --- |
| "Adopting Azure", "cloud adoption journey", "migration strategy" | **CAF** |
| "Across the organization", "a portfolio of workloads", "centralized controls" | **CAF**, not WAF |
| "Landing zone", "prepare the environment" | **Ready** |
| "Assess cloud risks", "governance team", "enforce policies" | **Govern** |
| "Security posture modernization", "incident preparedness", "CIA triad" | **Secure** |
| "Monitor hybrid and multicloud", "day-to-day operations" | **Manage** |
| "Skills gaps", "migration plan" | **Plan** |
| "Business case", "motivations", "outcomes" | **Strategy** |

**Not this one:** improving one application (WAF), or a list of controls to score (MCSB).

---

## Why Architects Choose It

- Gives a single, ordered methodology (Strategy → Plan → Ready → Adopt, then Govern/Secure/Manage running in parallel) instead of ad-hoc security bolted on after deployment.
- [[Azure Landing Zones|Landing zones]] — the environment workloads land in — are defined in the **Ready** phase, so security requirements get built into the platform before any workload exists.
- Integrates directly with the [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/) for workload-level guidance once CAF has set the org-wide foundation.

---

## When to Use

- Standing up a new Azure environment/tenant and defining a platform landing zone.
- Sequencing security investment against business drivers rather than reacting ad hoc.
- Designing a DevSecOps pipeline that needs to align with an existing adoption roadmap.
- Evaluating (not necessarily rebuilding) an existing governance strategy for gaps.

---

## When NOT to Use

- For a single workload's architecture trade-offs — use the Well-Architected Framework's Security pillar instead.
- As a substitute for [[Zero Trust]] — CAF sequences *when* controls are introduced; Zero Trust dictates *what trust model* those controls enforce.
- For a small proof-of-concept — the Azure landing zone accelerator's lightweight templates are enough; full CAF ceremony is overhead.

---

## Architecture

> [!TIP]
> - The first four are a **journey**: Strategy (why), Plan (who and what), Ready (build the landing zone), Adopt (move in).
> - The last three are **habits** that never stop: Govern, Secure, Manage.

```mermaid
flowchart LR
    subgraph Foundational["Foundational (sequential)"]
        direction LR
        Strategy --> Plan --> Ready --> Adopt
    end
    subgraph Operational["Operational (parallel, ongoing)"]
        direction TB
        Govern
        Secure
        Manage
    end
    Foundational --> Operational
```

| Methodology | Security relevance                                                                                                                                              |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Strategy    | Map business drivers to cloud outcomes, incl. security investment case                                                                                          |
| Plan        | Cloud skills, migration plan, cost — security ownership assigned here                                                                                           |
| Ready       | Platform + application landing zones — security baseline built in from day one                                                                                  |
| Adopt       | Migrate/modernize/build — security requirements carried into each workload                                                                                      |
| Govern      | Risk assessment, policy, compliance ([[Azure Policy]]); tracked via [[Security Scoring Dashboards]]                                                             |
| Secure      | Active protection — SecOps, threat protection ([[Microsoft Defender for Cloud]], [[Microsoft Sentinel]]); posture measured via [[Security Posture Assessments]] |
| Manage      | Ongoing operations and optimization — **Ready, Administer, Monitor, Protect**; covers hybrid/multicloud monitoring (below)                        |

> The SC-100 Learn module lists these seven methodologies. The live CAF overview now shows six **foundation** areas (Strategy, Plan, Ready, Govern, Secure, Manage) plus **adoption scenarios** in place of one Adopt step.

**Secure** and **Govern** are distinct, parallel methodologies — Govern is risk/compliance controls, Secure is active threat protection.

---

## Manage Methodology: Ready, Administer, Monitor, Protect

> [!TIP]
> Don't build a second monitoring setup for AWS or on-premises. **Stretch the Azure one outward with Azure Arc.**

CAF Manage has four steps, which Microsoft abbreviates to **RAMP**. Don't confuse it with the [[Rapid Modernization Plan (RaMP)]], which is a set of security quick wins.

| Step | What it covers |
| --- | --- |
| **Ready** | Split management responsibilities between the platform team and workload teams |
| **Administer** | Run the estate day to day |
| **Monitor** | One monitoring approach across Azure, other clouds, on-premises and edge |
| **Protect** | Reliability (backup, DR, business continuity) and security operations |

**Design monitoring for hybrid and multicloud** (exam objective):

- [[Azure Arc]] collects data from other clouds, on-premises and edge.
- Azure Monitor is the main monitoring platform, on a Log Analytics workspace.
- [[Microsoft Sentinel]] adds SIEM and SOAR on that workspace. [[Microsoft Defender for Cloud]] adds posture and workload protection.
- **Centralized** monitoring suits a small estate. **Shared management** suits enterprises: the platform team monitors health, security, compliance and cost, and workload teams monitor their own workloads.

> **Legacy:** the *Unified Operations* model (Primary Cloud Controls extended by a Hybrid & Multicloud Extension) isn't on the CAF Manage page, and its old page now opens a different article. Its idea still holds: **one control plane extended outward with Azure Arc**, not a separate stack per cloud.

---

## Govern Methodology

> [!TIP]
> **Find the risk, write the rule, enforce the rule, check the rule.** Azure Policy enforces. Defender for Cloud checks.

Turns business risk into enforced, auditable policy. It is a cycle, not a one-time policy document.

```mermaid
flowchart LR
    Team["1. Build a cloud<br/>governance team"] --> Risk["2. Assess<br/>cloud risks"]
    Risk --> Policy["3. Document<br/>governance policies"]
    Policy --> Enforce["4. Enforce<br/>governance policies"]
    Enforce --> Monitor["5. Monitor<br/>cloud compliance"]
    Monitor -->|steps 2-5 repeat| Risk
```

- Order matters: **team, risks, policies, enforcement, monitoring**. Policy comes from risk, never the other way round.
- The governance team reports to a named executive sponsor, such as the CIO or CTO.
- Enforce with [[Azure Policy]] at management group scope. Track compliance in [[Microsoft Defender for Cloud]].
- Example policy categories on Learn: regulatory compliance, security, cost management, operations, data, resource management, AI.

> **Legacy:** the *Five Disciplines of Cloud Governance* (Cost Management, Security Baseline, Resource Consistency, Identity Baseline, Deployment Acceleration) and the *governance MVP* aren't on the current Govern pages. Recognize them in old practice questions only.

---

## Secure Methodology: The Five Security Disciplines (legacy)

> [!TIP]
> Pick the discipline by **what is being changed**, not by **who is asking**. Developers adopting DevOps → Innovation security, even when SecOps asks the question.

> **Learn this first:** the current Secure methodology, on Learn and in the SC-100 module, has four areas: **security posture modernization, incident preparedness and response, the CIA triad, and security posture sustainment**. They apply across every CAF phase.
>
> The **five security disciplines** below come from the older version. The Secure overview and the SC-100 units checked on 2026-12-04 don't name them, but practice questions do.

| Discipline | What it covers | Exam trigger words |
| --- | --- | --- |
| **Access control** | Network **and** identity controls that create **boundaries and segmentation** (Zero Trust access) | "boundaries", "segmentation", "network + identity controls" |
| **Security operations** | **Detect, respond, recover** from attacks. Use data to reduce dwell time and breach risk (SOC). | "monitor", "detect/respond/recover", "incident", "SOC" |
| **Asset protection** | Protect business-critical **data, apps and infrastructure**. Bring existing (brownfield) and new (greenfield) assets up to standard. | "protect assets/data", "brownfield/greenfield", "patching, encryption, configuration" |
| **Security governance** | **Monitor and improve posture** over time. Make **delegated decisions** that let the org accelerate innovation while accepting new risk. | "posture", "compliance", "continuous improvement", "delegated decisions" |
| **Innovation security** | Make security an **integral part of DevSecOps**. Put security expertise into the DevOps cycle and **shift decision-making from central teams to workload teams**. | "DevOps", "DevSecOps", "pace of innovation", "dev team", "new apps/services" |

```
Scenario mentions DevOps / DevSecOps / dev team / pace of innovation?
  → Innovation security
Boundaries, segmentation, identity + network controls?
  → Access control
Detect / respond / recover, SOC, monitoring for breaches?
  → Security operations
Protecting data/apps/infrastructure, brownfield + greenfield?
  → Asset protection
Posture over time, compliance, delegated risk decisions?
  → Security governance
```

### Exam Scenario (got wrong)

> New Azure subscription. The dev team wants to **adopt DevOps models to increase the pace of innovation**. SecOps wants deployments reviewed against CAF security disciplines. Which discipline must the dev team follow **before** adopting DevOps?

| Option | Verdict | Why |
| --- | --- | --- |
| **Innovation Security** | ✅ | Its whole purpose is integrating security into DevOps (DevSecOps). "DevOps" + "innovation" in the stem names it directly. |
| Security Operations | ❌ (my pick) | Detect/respond/recover. It runs *after* deployment and isn't a prerequisite for adopting DevOps. |
| Access Control | ❌ | Network/identity boundaries. Not specific to how dev teams build and ship. |
| Security Governance | ❌ | Posture and delegated decisions across the estate. Not the DevOps integration discipline. |

**Trap:** "SecOps team asks…" pulls you toward **Security Operations**. The *requester* is SecOps, but the *subject* is the dev team adopting DevOps, so it's **Innovation security**. Match the discipline to **what's being changed**, not to who's asking.

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Standing up a new environment?"] -->|Yes| RZ["Ready phase: platform + application landing zones"]
    Q1 -->|No| Q2["Need ongoing compliance/risk control?"]
    Q2 -->|Yes| GV["Govern: Azure Policy, management groups"]
    Q2 -->|No| Q3["Need active threat detection/response?"]
    Q3 -->|Yes| SC["Secure: Defender for Cloud, Sentinel"]
    Q3 -->|No| WAF["Single workload decision → use Well-Architected Framework instead"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| CAF vs. [[Azure Well-Architected Framework (WAF)]] | CAF sequences the org-wide adoption lifecycle; WAF evaluates an individual workload's architecture across five pillars — full comparison in the WAF note. |
| CAF vs. [[Zero Trust]] | CAF is a lifecycle/governance roadmap; Zero Trust is the trust-verification principle applied within controls CAF introduces. |
| Platform landing zone vs. application landing zone | Platform = shared services (identity, connectivity, management); application = hosts a specific workload. Full architecture in [[Azure Landing Zones]]. |
| CAF Manage "RAMP" vs. [[Rapid Modernization Plan (RaMP)]] | Ready, Administer, Monitor, Protect (cloud operations) vs. prioritized security quick wins. |

---

## AZ-500 Review

AZ-500 already covers the individual controls that populate Govern and Secure — [[Azure Policy]], RBAC, NSGs, baseline [[Microsoft Defender for Cloud]] configuration. That implementation knowledge is assumed here.

---

## What's New for SC-100

- Treat CAF as the sequencing framework for *introducing* security across an adoption lifecycle, not a control to configure.
- **Secure** is now its own core methodology (distinct from Govern) — expect it tested separately from compliance/policy questions.
- Landing zone design decisions (platform vs. application) carry security requirements — a frequent exam framing.
- Recommend a DevSecOps process aligned with CAF as an explicit skill, not just a CI/CD implementation detail.
- Evaluate an *existing* CAF/WAF-based strategy for gaps rather than always designing one from scratch.
- Use [[Security Posture Assessments]] and [[Security Scoring Dashboards]] as the recurring measurement layer for the Secure and Govern methodologies — CAF sequences *when* they run, those notes cover *what the numbers mean*.
- Once a landing zone hits baseline security, use a [[Cloud Adoption Security Review (CASR)]] to self-assess (or have Microsoft assess) maturity against the Secure methodology specifically.
- CAF's AI adoption lifecycle adds a dedicated Secure AI track — see [[AI and Copilot Security Architecture]] for the architecture decisions it drives.
- For "design monitoring to support hybrid and multicloud environments", extend one monitoring platform outward with [[Azure Arc]] instead of running one stack per cloud.
- Know the Govern cycle in order: governance team, assess risks, document policies, enforce, monitor compliance.

---

## Exam Tips

- Know which methodology a scenario belongs to: landing zone setup = Ready; ongoing policy/compliance = Govern; active detection/response = Secure.
- Distractors often mislabel Secure-phase controls (Defender for Cloud, Sentinel) as Govern-phase, or vice versa — check whether the scenario is about *risk/compliance* or *active protection*.
- "Recommend a strategy based on CAF and WAF" questions expect you to name the specific methodology or pillar, not just "use CAF."
- "Design monitoring to support hybrid and multicloud environments" → Azure Arc + Azure Monitor/Log Analytics + Sentinel + Defender for Cloud, not a separate tool per environment.
- "Dev team adopting DevOps / increase pace of innovation" → **Innovation security** discipline (see [[DevOps Security]]). Don't pick Security Operations just because SecOps is the one asking.

---

## Common Exam Confusion

- **CAF Govern vs. Secure** — Govern manages risk and compliance controls; Secure operationalizes active threat protection. Easy to conflate since both sound like "security."
- **CAF vs. [[Azure Well-Architected Framework (WAF)]]** — CAF is the org-wide roadmap; WAF is per-workload guidance across five pillars. See the WAF note for the acronym collision with [[Azure Web Application Firewall]].
- **Platform landing zone vs. application landing zone** — shared foundation vs. workload-specific environment built on it.
- **Manage "RAMP" vs. RaMP**: cloud operations steps vs. security quick wins.
- **Two legacy lists of five** — governance disciplines (Cost Management, Security Baseline, …) vs. security disciplines (Access control, Security operations, …). Neither is on the current pages.

---

## Keywords

- Strategy, Plan, Ready, Adopt, Govern, Secure, Manage
- Foundational (sequential) vs. operational (parallel) methodologies
- Landing zone — platform vs. application
- DevSecOps process alignment
- Secure methodology vs. Govern methodology
- Adoption lifecycle sequencing
- Manage: Ready, Administer, Monitor, Protect
- Secure: posture modernization, incident preparedness and response, CIA triad, posture sustainment
- Govern: team → assess risks → document policies → enforce → monitor compliance
- Legacy security disciplines: access control, security operations, asset protection, security governance, innovation security
- Innovation security → DevSecOps, shift decisions to workload teams

---

## Related Services

- [[Order Questions Cheat Sheet]] — CAF and Govern orders next to the other "in sequence" lists
- [[Zero Trust]]
- [[Azure Policy]]
- [[Microsoft Defender for Cloud]]
- [[Microsoft Sentinel]]
- [[Security Posture Assessments]]
- [[Security Scoring Dashboards]]
- [[AI and Copilot Security Architecture]]
- [[Azure Arc]]
- [[Security Operations]]
- [[Azure Security Logging]]
- [[Azure Landing Zones]]
- [[Microsoft Cloud Security Benchmark (MCSB)]]
- [[Entra ID]]
- [[DevOps Security]]: Innovation security discipline in practice
- [[Azure Well-Architected Framework (WAF)]]

---

## References

- [Cloud Adoption Framework overview](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/overview) — Microsoft Learn
- [Cloud Adoption Framework: Govern](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/govern/) — Microsoft Learn
- [Cloud Adoption Framework for Microsoft - Cloud Adoption Framework | Microsoft Learn](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/)
- [Security Teams, Roles, and Functions - Cloud Adoption Framework | Microsoft Learn](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/secure/teams-roles)
- [Secure Overview - Cloud Adoption Framework | Microsoft Learn](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/secure/overview)
- [Cloud Adoption Framework: Monitor](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/monitor) — Microsoft Learn
- [SC-100 module: CAF and WAF](https://learn.microsoft.com/en-us/training/modules/design-solutions-align-cloud-adoption-framework-well-architected-framework/) — Microsoft Learn
- [[Exam Objectives]]
