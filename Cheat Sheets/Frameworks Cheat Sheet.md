---
tags:
  - sc100
type: cheat-sheet
---
# Frameworks Cheat Sheet

> [!IMPORTANT]
> - **Zero Trust** is the belief. **SAF** is the whole security program. **MCRA** is the map. **MCSB** is the checklist you're scored on.
> - **CAF** plans the move to Azure. **CASR** checks the landing zone. **WAF** checks one workload.
> - **RaMP** is the quick-win list: **data, governance and security modernization** for the whole organization, or admin accounts. **SFI** is Microsoft securing itself.
> - **Find the scope first**: whole organization, landing zone, or one workload? That removes most wrong answers.
> - **Exam trap:** The initials **WAF** mean two things: a review framework and a web firewall. Read the job before you answer.

Microsoft's overlapping strategy/architecture frameworks — one-line definitions + trigger keywords for fast recall. Full detail lives in each framework's own note; this page is the lookup table.

## Memory Hooks: What Is Each One Used For?

| Framework | Used for | It answers | Words that give it away |
| --- | --- | --- | --- |
| [[Rapid Modernization Plan (RaMP)\|RaMP]] | **Data governance, modernization, quick wins** | What do we do **first**? | "rapid", "initiatives", "checklist", "data, compliance and governance", "modernize security operations" |
| [[Zero Trust]] adoption framework | **Rolling out Zero Trust** | How do we plan the change? | "phased", "business-driven", "C-suite", "business scenarios" |
| [[Cloud Adoption Framework (CAF)\|CAF]] | **Moving the organization to Azure** | How do we adopt the cloud securely? | "adoption", "landing zone", "governance team", "migration" |
| [[Azure Well-Architected Framework (WAF)\|WAF]] | **Improving one workload** | How do we build this well? | "a workload", "five pillars", "trade-off" |
| [[Microsoft Cybersecurity Reference Architectures (MCRA)\|MCRA]] | **Designing the target architecture** | What should it look like? | "diagram", "template", "target state", "compare capabilities" |
| [[Microsoft Cloud Security Benchmark (MCSB)\|MCSB]] | **Choosing and tracking controls** | Which controls, and are they on? | "controls", "benchmark", "mapped to NIST / PCI DSS", "compliance dashboard" |
| [[Security Adoption Framework (SAF)\|SAF]] | **Modernizing all of security** | Who does what, across every role? | "end-to-end", "roles", "disciplines", "[[CISO Workshop]]" |
| [[Cloud Adoption Security Review (CASR)\|CASR]] | **Checking a landing zone** | What do we improve next? | "already at baseline", "self-assess the landing zone" |
| [[Secure Future Initiative (SFI)\|SFI]] | **Microsoft's own security** | Why did Microsoft change this? | "by design, by default, operations" |
| [[Privileged Access Tier Models\|Enterprise Access Model]] | **Separating admin access** | Who may control what? | "planes", "Tier 0", "lower can't control higher" |

**Three words that mislead**

| Word | Could be | Decide by |
| --- | --- | --- |
| **Governance** | CAF Govern, Zero Trust RaMP, [[Purview]] | Governing **Azure** → CAF. **Data and compliance inside a modernization plan** → RaMP. **A product** that labels and protects data → Purview |
| **Modernization** | RaMP, Zero Trust adoption framework, SAF, CAF Secure | **Rapid** → RaMP, or the adoption framework's first scenario. **End-to-end, all roles** → SAF. **Security posture modernization while adopting Azure** → CAF Secure |
| **Assessment** | MCSB, CASR, Well-Architected Review | **Controls** → MCSB. **Landing zone** → CASR. **Workload** → Well-Architected Review |

> The exam outline names MCRA, MCSB, CAF, WAF, landing zones and the **Zero Trust adoption framework**. It doesn't name RaMP, SAF, CASR or SFI, but practice questions use RaMP.

---

## Exam Traps: Which Framework? (Drills)

> [!TIP]
> - **Step 1: find the scope.** Whole security program → SAF, Zero Trust, RaMP. Moving to Azure → CAF. The landing zone → CASR. **One app or workload** → WAF. A list of controls → MCSB. A picture of the target → MCRA.
> - **Step 2: find the verb.** *Review / assess* doesn't tell you the framework. **What** is being reviewed does.
> - These follow the pattern of [[Case Study 2 - Answer Key|Case 2, Question 12]]: four frameworks, all with "security" or "review" in them, and only the **scope** separates them.

**The scope ladder**

```
Whole organization's security program   → SAF · Zero Trust adoption framework · RaMP (quick wins)
Adopting Azure across the organization  → CAF (Secure methodology for the security track)
The landing zone (platform foundation)  → CASR
One workload / one application          → WAF (Security pillar, Well-Architected Review)
Controls to measure, mapped to standards → MCSB
Target-state architecture picture       → MCRA
```

Cover the right-hand columns, read the stem, decide, then check.

| # | Stem (shortened) | Tempting wrong answer | Why it's tempting | Correct | Deciding words |
| --- | --- | --- | --- | --- | --- |
| 1 | The team wants an **independent review of the security of the Patient Portal design** before release. | CASR | It's a security **review** | **WAF** Security pillar and the Well-Architected Review | "the Patient Portal": **one workload** |
| 2 | The **landing zone** has met the security baseline for a year. Leadership wants to know **what to improve next**. | WAF review | Also a review | **CASR** | "landing zone", "already at baseline" |
| 3 | The company is **starting to adopt Azure** and wants security built into every phase, from strategy to operations. | WAF Security pillar | Both are about building securely in Azure | **CAF** (Secure methodology) | "adopt", "every phase": the **organization's** journey |
| 4 | You need a set of **controls mapped to NIST and PCI DSS**, measured continuously in Defender for Cloud. | MCRA | Both are Microsoft security "references" | **MCSB** | "controls", "mapped to", "measured" |
| 5 | The CISO needs **diagrams** of Microsoft security capabilities and how they **integrate with existing third-party tools**, to find gaps. | MCSB | Both cover every security area | **MCRA** | "diagrams", "integrate", "gaps": a **picture**, not a checklist |
| 6 | The team wants the **first, fastest steps** to protect admin accounts. | SAF | SAF covers privileged access too | **RaMP** (privileged access) | "first", "fastest", "quick wins" |
| 7 | The board wants a **phased, business-led** plan to roll out Zero Trust, organized by **business scenarios**. | RaMP | RaMP is Zero Trust too | **Zero Trust adoption framework** | "phased", "business scenarios" |
| 8 | Security must be modernized **end to end**, with guidance for **each role** (CISO, architects, engineers) through workshops. | CAF | CAF also has workshops and roles | **SAF** | "end to end", "each role": not only Azure |
| 9 | For one application, the architect must **weigh a security control against its cost and performance impact**. | CAF | CAF talks about cost and security | **WAF** | "trade-off" + "one application" |
| 10 | The cloud team must define **policies for tagging, cost limits and allowed regions** for all subscriptions. | CAF **Secure** | "Policy" sounds like security | **CAF Govern** | Tags, cost, regions = **governance**, not threat protection |
| 11 | After migration, the team must **operate and monitor** the workloads day to day. | CAF Govern | Ongoing activity | **CAF Manage** | "operate", "monitor" |
| 12 | Senior leaders need a **briefing on security strategy, programs and priorities**. | SAF | The CISO Workshop is part of SAF | **CISO Workshop** | "leaders", "briefing", "strategy and priorities" |
| 13 | A question asks why Microsoft **turned on MFA by default** and removed legacy protocols across its own services. | MCSB | MCSB is Microsoft's security baseline | **SFI** | "Microsoft's own", "by default" |
| 14 | Each **resource's configuration** must be scored, with a number that rises as recommendations are fixed. | CASR | CASR gives a score too | **MCSB** (shown as Secure Score) | "each resource", "recommendations": continuous, not a one-time review |
| 15 | The team asks **"how should we do data, compliance and governance quickly?"** as part of Zero Trust. | Purview | Purview is the data governance product | **RaMP** (Zero Trust RaMP initiative) | "quickly", "as part of Zero Trust": a **plan**, not a product |
| 16 | A company with **no Azure yet** asks how to design the **management group hierarchy and subscriptions**. | CASR | CASR checks landing zones | **CAF Ready** (landing zones) | "no Azure yet", "design": CASR only checks what exists |

**Patterns behind the traps**

| Pattern | Example | How to escape |
| --- | --- | --- |
| **Same verb, different scope** | "Review" fits WAF, CASR and CAF | Name the **noun** being reviewed: workload, landing zone, or organization |
| **Same domain, different form** | MCSB and MCRA both cover all of security | **List of controls** → MCSB. **Diagrams** → MCRA |
| **Same goal, different speed** | RaMP and the Zero Trust adoption framework both roll out Zero Trust | **Quick wins** → RaMP. **Phased, business-led** → adoption framework |
| **"Policy" = security** | Region and tag rules look like security | Cost, tags and regions → **Govern**. Threats and access → **Secure** |
| **Product vs. framework** | Purview vs. RaMP, Defender for Cloud vs. MCSB | If the stem asks for a **plan or guidance**, pick the framework. If it asks for a **tool**, pick the product |
| **Exists vs. to build** | CASR vs. CAF Ready | CASR **checks** an existing landing zone. Ready **builds** one |

## Quick Reference Table

| Acronym | Full Name | One-liner | Recognize by (keywords) |
| --- | --- | --- | --- |
| [[Azure Well-Architected Framework (WAF)\|WAF]] | Azure Well-Architected Framework | Five pillars + self-assessment review evaluating **one workload's** architecture (Security is one of five pillars). | "Well-Architected Review", "five pillars", "per-workload", "trade-off analysis" |
| [[Cloud Adoption Framework (CAF)\|CAF]] | Cloud Adoption Framework | Adoption roadmap (Strategy, Plan, Ready, Adopt, Govern, Secure, Manage) sequencing **org-wide** adoption and ongoing governance/security. | "Strategy/Plan/Ready/Adopt/Govern/Secure/Manage", "[[Azure Landing Zones\|landing zone]]", "adoption lifecycle" |
| [[Cloud Adoption Security Review (CASR)\|CASR]] | Cloud Adoption Security Review | Checklist review scoring an **already baseline-secured** landing zone against CAF's Secure methodology. | "self-assessment vs. Microsoft-led", "CSAM", "baseline already met" |
| [[Microsoft Cloud Security Benchmark (MCSB)\|MCSB]] | Microsoft Cloud Security Benchmark | Scored, cross-cloud **control baseline**, pre-mapped to CIS/NIST/PCI-DSS; powers Secure Score. | "Domain / Control / Subcontrol", "pre-mapped to CIS/NIST/PCI-DSS", "Secure Score benchmark" |
| [[Microsoft Cybersecurity Reference Architectures (MCRA)\|MCRA]] | Microsoft Cybersecurity Reference Architectures | Downloadable deck mapping Microsoft (+ 3rd-party) **capabilities onto Zero Trust** — target-state / gap-analysis tool. | "capability reference architecture", "target-state architecture", "gap analysis", "CISO workshop" |
| [[Zero Trust]] | Zero Trust | Trust-verification **principle** (verify explicitly, least privilege, assume breach) used to evaluate any control. | "verify explicitly", "assume breach", "least privilege" |
| [[Rapid Modernization Plan (RaMP)\|RaMP]] | Rapid Modernization Plan | Prioritized **quick wins**. Zero Trust RaMP = user access, **data/compliance/governance**, security operations. Privileged access RaMP = admin accounts. | "rapid", "quick wins", "initiatives", "data, compliance and governance", "what first for admin accounts" |
| [[Security Adoption Framework (SAF)\|SAF]] | Security Adoption Framework (Microsoft security adoption model) | Umbrella, role-aware model — business scenarios, security disciplines, technologies, technical solutions — unifying MCRA, SDL, Zero Trust/CISO workshops, IR playbooks. | "business scenarios / security disciplines / technologies / technical solutions", "SAF workshops", "security adoption model" |
| [[Secure Future Initiative (SFI)\|SFI]] | Secure Future Initiative | Microsoft's own internal engineering commitment — six pillars mapped to Zero Trust + NIST CSF; a source MCSB synthesizes. | "Secure by Design/Default/Operations", "six pillars", "NIST CSF mapping" |

## How the Frameworks Relate

Not eight competing choices — one principle, one umbrella model, and a set of roadmaps/scorecards that plug into each other:

```mermaid
flowchart TD
    ZT["Zero Trust<br/>(principle)"] --> SAF["SAF<br/>(umbrella adoption model:<br/>scenarios, disciplines,<br/>technologies, solutions)"]
    ZT --> RAMP["RaMP<br/>(quick wins —<br/>what to do first)"]
    SAF --> MCRA["MCRA<br/>(capabilities mapped onto Zero Trust)"]
    SAF --> CAF["CAF<br/>(org-wide adoption lifecycle)"]
    MCRA -.gaps feed.-> RAMP

    CAF -->|Secure methodology,<br/>scored by| MCSB["MCSB<br/>(scored control baseline)"]
    CAF -->|Secure methodology,<br/>maturity-checked by| CASR["CASR<br/>(landing zone review)"]
    CAF -->|Ready phase lands a workload,<br/>then evaluated by| WAF["WAF<br/>(per-workload, 5 pillars)"]

    SFI["SFI<br/>(Microsoft's internal commitment)"] -.->|one source MCSB synthesizes| MCSB
```

- **[[Zero Trust]]** is the principle every other framework here is judged against — it has no scorecard of its own; **[[Rapid Modernization Plan (RaMP)|RaMP]]** is the quick-win plan for getting there.
- **[[Security Adoption Framework (SAF)|SAF]]** is the umbrella: it integrates [[Microsoft Cybersecurity Reference Architectures (MCRA)|MCRA]] (capability mapping), [[Cloud Adoption Framework (CAF)|CAF]] (adoption lifecycle), SDL, and CISO workshops into one role-aware model — CAF and MCRA are inputs into SAF, not synonyms for it.
- **[[Cloud Adoption Framework (CAF)|CAF]]** sequences *when* controls appear org-wide; its **Secure** methodology is what gets *scored* by [[Microsoft Cloud Security Benchmark (MCSB)|MCSB]] and *maturity-checked* by [[Cloud Adoption Security Review (CASR)|CASR]] once a landing zone is baseline-secure.
- **[[Azure Well-Architected Framework (WAF)|WAF]]** picks up *after* CAF's Ready phase lands a workload in an application landing zone — it evaluates that one workload's architecture, CAF doesn't reach that depth.
- **[[Secure Future Initiative (SFI)|SFI]]** is Microsoft's own internal engineering commitment, not something you adopt directly — it's one of the sources [[Microsoft Cloud Security Benchmark (MCSB)|MCSB]] synthesizes into customer-facing controls.
- Net effect: **Zero Trust** sets the target, **SAF** sequences the org-wide modernization, **CAF** operationalizes it as an adoption lifecycle, **WAF** checks the resulting workload, and **MCSB/CASR** score how well any of it actually landed.

---

## Confusion Pairs

| Compare | Difference |
| --- | --- |
| WAF vs. CAF | WAF = one workload, five pillars. CAF = org-wide, full adoption lifecycle. |
| CAF vs. CASR | CAF is the roadmap itself; CASR is the point-in-time review that scores a landing zone against CAF's Secure methodology. |
| MCSB vs. MCRA | MCSB = scored control baseline (compliance). MCRA = capability reference architecture (target-state design). Exam objective names them together — easy to conflate. |
| CASR vs. Well-Architected Review | CASR reviews landing zone security only; the Well-Architected Review evaluates one workload across all five WAF pillars. |
| WAF (framework) vs. [[Azure Web Application Firewall]] | Identical acronym, unrelated: one is an architecture-evaluation framework, the other filters HTTP(S) traffic to web apps. |
| MCRA vs. Zero Trust | Zero Trust defines the principles; MCRA maps specific products onto those principles. |
| RaMP vs. MCRA | RaMP is the ordered quick-win plan; MCRA is the target-state picture. Plan vs. destination. |
| RaMP vs. SAF | RaMP is a set of quick wins; SAF is the long-term operating model for all security modernization. |
| Zero Trust RaMP vs. privileged access RaMP | Whole organization (user access, data/compliance/governance, security operations) vs. admin accounts only. |
| Zero Trust adoption framework vs. CAF | Rolling out Zero Trust across the digital estate vs. adopting Azure. Similar phases, different goal. |
| SAF vs. MCRA | SAF is the umbrella adoption model (business scenarios, security disciplines, technologies, technical solutions); MCRA is the blueprint inside it, not a synonym. |
| SAF vs. CAF | SAF is product-/cloud-agnostic, end-to-end security modernization; CAF's Secure methodology is the security track specifically within Azure's adoption lifecycle. |
| SFI vs. MCSB | SFI is Microsoft's own internal engineering commitment (a source); MCSB is the customer-facing scored control baseline that partly synthesizes it. |

## Decision Shortcut

| Question | Answer |
| --- | --- |
| One workload's architecture trade-offs? | [[Azure Well-Architected Framework (WAF)\|WAF]] (Well-Architected Review) |
| Org-wide adoption sequencing / landing zone design? | [[Cloud Adoption Framework (CAF)\|CAF]] |
| Landing zone already baseline-secure, need a maturity checkpoint? | [[Cloud Adoption Security Review (CASR)\|CASR]] |
| Need a scored, regulation-mapped control baseline? | [[Microsoft Cloud Security Benchmark (MCSB)\|MCSB]] |
| Need a capability/target-state diagram or gap analysis? | [[Microsoft Cybersecurity Reference Architectures (MCRA)\|MCRA]] |
| Evaluating whether a design satisfies trust principles? | [[Zero Trust]] |
| "What first for admin accounts?" or "rapid modernization of access, data governance and SecOps?" | [[Rapid Modernization Plan (RaMP)\|RaMP]] |
| Phased, business-driven Zero Trust rollout? | [[Zero Trust]] adoption framework |
| Need a role-aware, end-to-end security modernization roadmap (business → discipline → implementation)? | [[Security Adoption Framework (SAF)\|SAF]] |
| Explaining why Microsoft enforces a secure default or deprecates a legacy protocol? | [[Secure Future Initiative (SFI)\|SFI]] |

## Keywords Index (fast lookup)

- "five pillars", "per-workload" → WAF
- "Strategy/Plan/Ready/Adopt/Govern/Secure/Manage", "landing zone", "adoption lifecycle" → CAF
- "self-assess a landing zone", "already baseline-secure" → CASR
- "pre-mapped to CIS/NIST/PCI-DSS", "Domain/Control/Subcontrol" → MCSB
- "capability mapping", "target-state architecture", "gap analysis" → MCRA
- "verify explicitly", "assume breach", "least privilege" → Zero Trust
- "quick wins", "data, compliance and governance initiative", "modernize security operations", "emergency access accounts, then PIM" → RaMP
- "define strategy, plan, ready, adopt, govern and manage", "rapidly modernize your security posture" → Zero Trust adoption framework
- "business scenarios / security disciplines / technologies / technical solutions", "SAF workshops" → SAF
- "Secure by Design/Default/Operations", "six pillars", "NIST CSF mapping" → SFI

## Related Services

- [[Order Questions Cheat Sheet]] — once you know the framework, the order of its phases
- [[CertCrush Domain 1 - Best Practices]] — framework picker and recovery that really works
- [[Corrected Facts]]
- [[Cloud Adoption Framework (CAF)]]
- [[Azure Well-Architected Framework (WAF)]]
- [[Cloud Adoption Security Review (CASR)]]
- [[Microsoft Cloud Security Benchmark (MCSB)]]
- [[Microsoft Cybersecurity Reference Architectures (MCRA)]]
- [[Zero Trust]]
- [[Security Adoption Framework (SAF)]]
- [[Secure Future Initiative (SFI)]]
- [[Rapid Modernization Plan (RaMP)]]
- [[Security Posture Assessments]]
- [[Azure Landing Zones]]
- [[Study Plan]] — week 1 drills this page
