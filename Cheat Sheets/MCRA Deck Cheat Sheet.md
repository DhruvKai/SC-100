---
tags:
  - sc100
type: cheat-sheet
status: needs-verification
source: MCRA June 2026 release (aka.ms/MCRA), slides + speaker notes
aliases:
  - MCRA June 2026
  - MCRA Gaps
---

# MCRA Deck Cheat Sheet (June 2026 release)

> [!IMPORTANT]
> - **This page lists only what the MCRA deck says that the rest of the vault didn't have yet.** Basics are in [[Microsoft Cybersecurity Reference Architectures (MCRA)|MCRA]], [[Zero Trust]] and [[Security Adoption Framework (SAF)|SAF]].
> - **MCRA = the map of the technology.** **CISO Workshop = the plan for how the security program is run.** Both are parts of SAF.
> - **New in June 2026:** [[Microsoft Agent 365|Agent 365]] appears throughout the deck, there's a new **Data Security** reference architecture, Microsoft Foundry is added, and the AI Shared Responsibility Model is updated.
> - **Exam trap:** MCRA shows **capabilities**. It gives no score and no compliance result.

---

## In plain words: what is MCRA?

- **MCRA (Microsoft Cybersecurity Reference Architectures)** is one big, free PowerPoint deck from Microsoft (aka.ms/MCRA, ~113 slides).
- Think of it as a **map of a whole city's security**. It shows every security "building" (capability) an organization should have, which Microsoft product fills each one, and how the products connect.
- You hold the map next to what you already own, and the **empty plots are your gaps**.
- Every diagram is built on [[Zero Trust]]. Every slide has **speaker notes** that explain it; most of this cheat sheet comes from those notes.
- Audience: **security architects, technical managers and senior technical leads**, the people who work across all security areas.
- It is also a short version of a longer Microsoft-led workshop: MCRA is "a subset of the full **Security Architecture Design Session (ADS) module 1**" (Zero Trust Architecture).

## In plain words: what is the CISO Workshop?

- The **CISO Workshop** is Microsoft's guidance (deck + videos at aka.ms/CISOworkshop, also run as a Microsoft-led session) on **how to run a security program**: strategy, governance, processes, metrics and culture.
- **Audience:** security and technology **leaders** (CISO, CIO and the directors reporting to them), not engineers.
- If MCRA answers "**what technology do we need and how does it fit together?**", the CISO Workshop answers "**how do we organize people, budget, risk and priorities to run security?**"
- Full note: [[CISO Workshop]].

| | **CISO Workshop** | **MCRA** |
| --- | --- | --- |
| Question it answers | How do we run security as a program? | What does the technical architecture look like? |
| Audience | CISO, CIO, security directors | Security architects, technical managers, senior technical leads |
| Content | Strategy, governance, risk, processes, metrics, culture | Capability diagrams, product mappings, Zero Trust architecture |
| SAF layer | Strategy and Program | Architecture |
| Link | aka.ms/CISOworkshop | aka.ms/MCRA |

---

## SAF workshops: who goes to which

The deck maps each **Microsoft Unified engagement** to its audience.

| Layer | Engagement | Audience | What it does |
| --- | --- | --- | --- |
| Business | Engaging Business Leaders on Security | CEO, business leaders | Security as part of business transformation |
| Strategy and Program | **[[CISO Workshop]]** | CISO, CIO | End-to-end security program and strategy |
| Strategy and Program | **AI Security: Strategy and Governance Planning** | CISO, CIO | Update strategy, policy and governance for GenAI and agents |
| Architecture | **[[Microsoft Cybersecurity Reference Architectures (MCRA)\|MCRA]]** | Architects, technical managers | End-to-end security architecture |
| Technical planning | **Security Architecture Design Sessions (ADS), Modules 2–6** | Architects | Deep dive per initiative: end state, technical plans, metrics |
| Implementation | **Security Capability Adoption Planning (SCAP)** | Technical teams | "What do we own? Are we using it?" Often finds unused [[Microsoft 365 Licensing\|M365 E5]] features |
| Assessment | **Enterprise Security Assessment (ESA)** | Technical teams | "How are we doing today?" Finds quick improvements |

**ADS module numbers:** 1 = Zero Trust Architecture (MCRA is a subset) · 2 = Access and Identity · 3 = Security Operations · 4 = Infrastructure & Development Security · 5 = Data Security · 6 = OT and IoT Security.

- Each initiative comes as a **topic summary** (1–2 hour conversation) or a **full ADS workshop**.
- SAF's three design goals: **Realistic** (real-world lessons), **Comprehensive** (people, process and technology), **Modular** (start anywhere, no rework later).
- **SAF disciplines (June 2026 menu):** *Planning and Oversight:* Strategy, Integration and Governance · End to End Security Architecture. *Technical Strategy:* Access and Identity · Infrastructure Security · Development Security · Data Security · OT and IoT Security · AI. *Operational:* Security Operations (SecOps/SOC) · Security Posture Management.
- **SAF business scenarios:** rapidly and securely adopt AI · people work securely from anywhere · minimize business damage from incidents · identify and protect critical assets · continuously improve posture and compliance.

---

## Zero Trust: the deck's framing

### Two broken assumptions (new in June 2026)

| Classic (broken) assumption | Zero Trust correction |
| --- | --- |
| Security is the security team's job | **Security is part of everyone's job** |
| Assets behind the security perimeter are safe | **Assets must be protected wherever they are** |

How non-security roles create risk: unauthorized sharing, skipping app security reviews, skipping patching, and **setting unsafe business targets or budgets** (for example, near-100% uptime that leaves no maintenance window).

### Four principles, not three

MCRA lists **two mindset principles** before the familiar three:

| Principle | Meaning | Open Group term |
| --- | --- | --- |
| **Business enablement** | Align security to the organization's mission, priorities, risks and processes | Assume Success |
| **Assume compromise** (formerly "assume breach") | Attackers can and will attack anything; plan to remediate | Assume Failure |
| **Verify explicitly** | Reduces each asset's **attack surface** | |
| **Use least privilege access** | Reduces the **blast radius** of a compromise (JIT/JEA, risk-based adaptive access) | |

- **Hook:** verify explicitly = **attack surface**; least privilege = **blast radius**.
- **JEA** removes privileges permanently. **JIT** grants them only when needed, and also gives you usage data for spotting anomalies.
- Analogy from the notes: watertight compartments in a ship.

### "Zero assumed trust": false assumptions and their fixes

| False assumption | Zero Trust mitigation |
| --- | --- |
| Security is the opposite of productivity | Business enablement |
| All attacks can be prevented | Assume compromise |
| The network perimeter keeps attackers out | Shift to asset-centric security |
| Passwords are strong enough | Explicitly validate account security (MFA, behaviour analytics) |
| IT admins are safe | Privileged access strategy ([[Securing Privileged Access\|aka.ms/SPA]]) |
| IT infrastructure is safe | Validate infrastructure integrity |
| Developers always write secure code | Integrate security into development |
| The software we use is secure | Supply chain security |

Notes: organizations carry **"trust debt"** (like technical debt), a **30+ year backlog** of assumed trust.

### Left of bang / right of bang

| | Left of bang | Right of bang |
| --- | --- | --- |
| When | Before an attack | During and after an attack |
| Goal | Prevent it or lessen its impact | Manage the attack rapidly and effectively |
| Focus | Remove the **cheapest, easiest attack techniques first** (an endless, prioritized list) | Reduce **dwell time**, measured as **mean time to remediate (MTTR)** |
| Discipline | [[Microsoft Security Exposure Management\|Security posture management]] | [[Security Operations]] |

- **Security success = attacker failure**, either complete, or more cost and friction for the attacker.
- June 2026 adds a **feedback arrow** between the two sides: a continuous loop.
- Mapped to **NIST CSF 2.0**: Identify, Protect, Detect, Respond, Recover, **Govern**.
- "Antifragility": defenses should get stronger after every incident, like an immune system. Security is like **cleaning a house**: never done, never perfect.

### Look end to end → ruthlessly prioritize → get started

| Step | OODA stage | Meaning |
| --- | --- | --- |
| 1. Look end to end | Observe, Orient | Consider the whole problem; avoid "we didn't think of that" after an incident |
| 2. Ruthlessly prioritize | Decide | Top gaps and quick wins; use data; disrupt attacker ROI |
| 3. Get started | Act | Start somewhere, improve continuously, use reference plans |

**Prioritize investments by:** important/valuable assets (including the IT admins with access to them) · easiest/cheapest defenses · most effective defenses (biggest hit to attacker ROI).

---

## Three rulesets for architecture decisions

| Ruleset | Source | Use it for |
| --- | --- | --- |
| **Zero Trust Commandments** | The Open Group standard | General planning, and testing whether something "is Zero Trust" |
| **10 Laws of Cybersecurity Risk** | Microsoft (aka.ms/SecurityLaws) | Keeping strategy and risk realistic (busts risk myths) |
| **Immutable Laws of Security** | Microsoft (MSRC, early days) | Checking that a control's design is technically sound |

### 10 Laws of Cybersecurity Risk

1. Security success is ruining the attacker's ROI
2. Not keeping up is falling behind
3. Security is a business enabler (productivity always wins)
4. Attackers don't care (they use any path: printer, fish-tank thermometer, insider…)
5. Ruthless prioritization is a survival skill
6. Cybersecurity is a team sport
7. Your network isn't as trustworthy as you think it is
8. Isolated networks aren't automatically secure (USB media, bridges, vendor laptops, insiders)
9. Encryption alone isn't a data protection solution (data is only as safe as the key)
10. Technology doesn't solve people and process problems

### Immutable Laws of Security

1. If a bad actor can persuade you to run their program on your computer, it's not solely your computer anymore
2. If a bad actor can alter the OS on your computer, it's not your computer anymore
3. If a bad actor has unrestricted physical access, it's not your computer anymore
4. If you allow a bad actor to run active content in your website, it's not your website anymore
5. Weak passwords trump strong security
6. A computer is only as secure as the administrator is trustworthy
7. Encrypted data is only as secure as its decryption key
8. An out-of-date antimalware scanner is only marginally better than none
9. Absolute anonymity isn't practically achievable
10. Technology isn't a panacea

### Zero Trust Commandments (The Open Group, C247)

| Group | Commandments |
| --- | --- |
| **Support Business Objectives** | Enable the Organization's Mission · Implement Asset-Centric Controls · Enable Sustainable Security |
| **Practice Deliberate Security** | Secure Assets by Organizational Risk · Validate Trust Explicitly |
| **Deploy Agile and Adaptive Security** | Make Informed Decisions · Improve and Evolve Security Controls · Utilize Defense in Depth · Enable Resiliency |
| **Develop a Security-Centric Culture** | Practice Accountability · Enable Pervasive Security · Utilize Least Privilege · Deploy Simple (User-Friendly) Security |

---

## Antipatterns (technical architecture)

| Antipattern | What it looks like | Fix |
| --- | --- | --- |
| **Disconnected security approach** | Separate teams and tools for network, identity, devices | End-to-end strategy; security is a team sport (e.g. WHfB needs the identity and endpoint teams together) |
| **Off-balance security** | Trying to block everything, *or* only doing SecOps | Invest in both: **block what you respond to most, detect what you can't block** |
| **Lack of commitment to lifecycle** | Buying tools with no integration plan, never testing controls, granting permissions once, DLP only at the network edge | Assume failure; take a full lifecycle view |
| **Skipping basic maintenance** | No backups, DR exercises or patching | Make hygiene non-negotiable |
| **Securing cloud like on-premises** | Forcing on-prem controls onto cloud | Same principles, applied the cloud way (shared responsibility) |
| **Wasting resources on legacy** | Pouring money into indefensible systems | Decide intentionally: secure at high cost, or modernize |
| **Artisan security** (notes only) | Building custom tools out of habit | **"Configure before customize"**; prefer off-the-shelf tools plus automation |

More antipatterns per discipline: aka.ms/antipatterns.

**"Security is hard":** hybrid of everything (new IoT/cloud, 5–25-year-old IT, 30+-year-old OT), a "data swamp" of dark data, **nothing gets retired**, regulatory sprawl (**200+ daily updates from 750 regulatory bodies**), plus AI for attackers, AI attack surface and AI vulnerability discovery. Security teams get blamed, but **business and technology teams own most risk decisions** (misplaced accountability).

---

## Threats and prioritization

### Attacker economy (dark-market prices)

| Item | Price |
| --- | --- |
| Stolen passwords | $0.97 per 1,000 (bulk: $150 for 400M) |
| Compromised PC / mobile | $0.13–$0.89 / $0.82–$2.78 |
| Spearphishing for hire | $100–$1,000 per account takeover |
| Ransomware kit | $66 up front, or 30% of profit (affiliate model) |
| DDoS | ~$767 per month |
| Attacker for hire | $250 per job and up |

Hook: **"Why break in when you can log in?"** Identity attacks are the cheapest.

### Threat evolution

- **Leading edge** (sophisticated groups and researchers): AI, supply chain, OT/IoT, insider risk, stealth (evading IOCs), better versions of old techniques.
- **Commoditization:** criminal gangs copy or buy those techniques and package them into kits. Advanced attackers sometimes use commodity kits to hide who they are.

### Attack chain models

| Model | Audience | Notes |
| --- | --- | --- |
| **PETE**: Prepare, Enter, Traverse, Execute objectives | **Business leaders**, non-technical people | Simple and accurate |
| **MITRE ATT&CK** | Technical teams | Assessing **detection coverage** |
| **Lockheed Martin Kill Chain** | Legacy | **Missing lateral traversal**, never updated |

Extends [[Attack Chain Models]] (which has Kill Chain vs. ATT&CK but not PETE).

### Prevalent → Proven → Potential

| Tier | Meaning | Priority |
| --- | --- | --- |
| **1. Prevalent** | Used against you or similar organizations; common for everyone (phishing, pass-the-hash/ticket, password spray, password reuse) | First |
| **2. Proven** | Works in the wild against dissimilar organizations | Next |
| **3. Potential** | Possible but not seen recently | Last (unless the asset is critical) |

- **99% of identity attack volume is password-based; under 1% abuses MFA.** So remove passwords before worrying about MFA attacks.
- Things change: EternalBlue (2017) revived worms overnight (WannaCry, NotPetya).
- Business-critical assets justify going deeper into the proven and potential tiers.
- From a draft **Security Matrix** standard (The Open Group).

### Human-operated ransomware: what to do first

| Order | Action | Why |
| --- | --- | --- |
| 1 | **Prepare a recovery plan:** recover without paying | Every ransomware actor depends on blocking your recovery |
| 2 | **Limit the scope of damage:** protect privileged roles | Extortion needs admin-level control |
| 3 | **Make it harder to get in:** remove risks step by step | Takes longest (30+ years of technical debt) |

HumOR = **enterprise control via credential theft** (from targeted data theft) + **denying access to data** (from commodity ransomware). Microsoft discourages paying. See [[Ransomware Resiliency and BCDR]] and aka.ms/humanoperated.

### SecOps terminology (precise words matter legally)

| Term | Definition | Consequence |
| --- | --- | --- |
| **Security incident** | Event(s) requiring the organization to respond to prevent, limit or recover from adverse CIA impact | Someone must investigate |
| **Compromise** | A security measure is **known** to have been bypassed, giving unauthorized access | A security assurance was violated |
| **Breach** | An incident with **known loss** of confidentiality, integrity or availability | May need to be **reported** |

- Severity escalates: incident → compromise → breach. A **major incident** triggers leaders, legal and PR.
- Terminology contributed by Microsoft (DART) to The Open Group.

---

## Standards mapping: The Open Group Zero Trust Reference Model

### Zero Trust capabilities (Open Group, S232 draft)

| Capability | Plain meaning |
| --- | --- |
| **Security Strategy, Integration & Governance (SIG)** | Modern Zero Trust GRC: strategy, integration with operating models, governance |
| **Secure Asset Management** | Identify, classify, secure and maintain assets |
| **Identity and Adaptive Access Management (IAAM)** | Central policy control, distributed enforcement, every asset has an identity |
| **Asset-Centric Protection** | Data-centric and system-centric controls, regardless of network location |
| **Software and DevSecOps** | Security built into new software |
| **Security Zones** | Group assets with similar value or requirements |
| **Privileged Access & High Value Assets (PAHVA)** | Extra assurance for critical assets and the people who administer them |
| **Asset-Centric Security Operations (ACSO)** | Rapid, complete detection, response and recovery |
| **Posture Management** | Continuous improvement of prevention |

**Zero Trust components (Open Group diagram):** Governance · Access Control · Asset Protection · **Innovation Security** (securing new asset development) · Asset-Centric Security Operations.

### Microsoft products per SecOps building block (ACSOP-1.3)

| Architecture building block | Microsoft technology |
| --- | --- |
| Case management | [[Microsoft Defender XDR]], [[Microsoft Sentinel]] |
| SecOps BI | Power BI |
| **XDR** | Defender XDR (**and Agent 365**), [[Microsoft Defender for Cloud]] |
| **SIEM** | Sentinel |
| **Security data lake** | **Azure Data Explorer (ADX)** |
| **SOAR** | Defender XDR (**AutoIR**), Sentinel |
| Technical anomaly (ML) | Defender XDR, Defender for Cloud, Sentinel |
| Threat intelligence platform | **Defender Threat Intelligence**, [[Microsoft Security Copilot\|Security Copilot]] |
| SecOps GenAI platform | Security Copilot |

### Microsoft products per identity building block (IAAMP)

| Building block | Microsoft technology |
| --- | --- |
| Adaptive access control platform | Microsoft Entra |
| Policy Information Point (PIP), Policy Manager | [[Conditional Access]] |
| **Policy Enforcement Point (PEP)** | Conditional Access, [[Global Secure Access\|Entra Private/Internet Access]], [[Intune]], Purview Information Protection and DLP |
| **Policy signal source** | Entra ID / [[Identity Protection]], Intune, Defender XDR, **Microsoft Agent 365** |
| Identity provider | Entra ID, Active Directory |
| Identity lifecycle | [[Microsoft Entra ID Governance\|Entra ID Governance]] |
| Personal data consent | **[[Priva]] Consent Management** |
| Certificate and key management | [[Key Vault]], AD CS, MIM Certificate Manager |
| Authenticated network access | Entra Private/Internet Access, Azure VPN |

Open Group draft text may change. **ACSO capability IDs** (for recognition only): 1.1 Rapid incident response · 1.2 Continuous improvement · 1.3 Undetected attack discovery (hunting, custom detections) · 1.4 Attack simulation · 1.5 Data analysis and automation.

### NIST mapping

- **NIST SP 1800-35** (NCCoE "Implementing a Zero Trust Architecture", Microsoft participated; MCRA cites the guide as published August 2024). Its pieces: ICAM, PE/PA (policy engine / administrator), PEP, endpoint security, security analytics, data security.
- Microsoft mapping: PE/PA = Conditional Access · ICAM = Entra ID + ID Governance · security analytics = Sentinel + Defender XDR · SDP = **Entra Private Access** · on-prem PEP = Private Access connector · data = Purview + **Information Protection scanner**.
- **NIST** focuses on **architecture with today's technology**. **The Open Group** focuses on **integration with business and enterprise architecture**. Other contributors: **CISA** (Zero Trust Maturity Model), **CSA**, **CIS** (benchmarks), and the **US DoD** (Zero Trust Strategy and Reference Architecture).

### Regulatory compliance: audit on demand

- [[Microsoft Defender for Cloud]] regulatory compliance dashboard → feeds **[[Purview Compliance Manager]]**, which adds Microsoft 365 data.
- Compliance Manager control types: **Microsoft-managed**, **your (customer-managed)**, and **shared** controls.

---

## People and roles

- Roles mapping: aka.ms/SecurityRoles. Plan (governance) → Build → Run (operations).
- **Posture management** is an emerging function, often **hosted in the PMO**, expected to merge with compliance monitoring over time. Its parts: Zero Trust policy enforcement (Conditional Access), real-time risk scoring (Exposure Management, compliance score, MDCA sharing risks), and real-time context enrichment (TVM in incidents).
- **Threat intelligence** acts as the organization's **"nervous system"**, like ITIL problem management.

### Role duties (Open Group draft roles standard)

| Role | Security duty |
| --- | --- |
| **Board** | Oversee security risk management |
| **CEO** | **Final decision on high-consequence security risks**; set security culture and the accountability structure; include security in acquisition policy |
| **CFO / COO / CLO / business line leaders** | Appoint a representative to the security risk council; build security into their existing processes |
| All leaders | Prepare for cyber disruption, join attack simulations, support Zero Trust and the **quantum-safe initiative** |

Risk of neglect for the CEO: decisions get made by someone without full context, leading to avoidable damage and breaches of fiduciary duty.

### Role → product map (selected)

| Role | Main tools |
| --- | --- |
| Security operations analyst | Defender XDR, all Defender plans, Sentinel, Security Copilot, **Microsoft Security Experts**, **Microsoft Incident Response (DART)** |
| Posture / policy / compliance | Exposure Management, **Agent 365**, Defender for Cloud, Azure Policy, **[[External Attack Surface Management (EASM)\|MD-EASM]]**, Purview Compliance Manager, Microsoft 365 Lighthouse / Azure Lighthouse (multi-tenant) |
| Application security and DevSecOps | **[[GitHub Advanced Security]]**, Azure DevOps security |
| Threat intelligence analyst | Defender Threat Intelligence, Sentinel |
| Privacy manager | [[Priva]] |
| People security | [[Attack Simulation Training\|Attack Simulator]], [[Insider Risk Management]] |
| OT and IoT | Defender for IoT, [[Azure Sphere]] |

---

## Capabilities diagram (slide 56): facts from the build notes

- **Single agent / control point:** one agent per resource doing many jobs (MDE for endpoints, MDCA for SaaS). Too many agents can cost up to **a full CPU core and 1 GB of RAM** per endpoint.
- **Consistent experience:** one label used for security, retention and more across platforms.
- **Entra Application Proxy** = VPN replacement for private apps over **HTTPS with modern auth**. **Entra Private Access** = VPN replacement via **FQDNs and IP addresses**.
- **Private Link** extends private networks to PaaS, but "private networks may not be enough"; still apply Zero Trust.
- **Azure Firewall Premium** = TLS inspection, IDPS, URL filtering, web categories. **Firewall Manager** = central policy and routes.
- **Defender for IoT** protects OT **agentless**, and IoT devices with a **lightweight micro agent** (Linux, RTOS).
- **Microsoft Security Experts** = Defender Experts (managed XDR, managed hunting) + **DART** (incident response). Older name: Microsoft Threat Experts.
- **Microsoft SDL** (building software) + **Operational Security Assurance (OSA)** (operating cloud services).
- **Windows LAPS** mitigates lateral traversal with random local admin passwords.
- **People security:** Attack Simulator (micro-training by **Terranova Security**), Insider Risk Management, **Communication Compliance**.
- **Security Copilot** tasks: investigate and summarize incidents, explore risk and posture, troubleshoot policy, build scripts and **reverse-engineer attack scripts**.
- **Defender for Cloud Apps** covers **400+ generative AI apps**.
- **Defender XDR deception:** fake accounts and endpoints that catch attackers with high-quality alerts.
- **Threat intelligence volume:** **100+ trillion signals per day** (June 2026; it was 78+ trillion in April 2025).
- **Removed in April 2025:** Entra Permissions Management (deprecated).

### Integrated attack-chain example (slide 64)

1. User opens a malicious webmail attachment on a corporate device.
2. **MDE** detects and auto-investigates, then asks an analyst to approve the cleanup (or auto-approves).
3. MDE shares the indicator with Microsoft threat intelligence, and MDO, MDCA and MDI hunt for it everywhere.
4. **Conditional Access blocks the device** until MDE reports it clean (device risk signal).
5. A **Sentinel playbook** updates a third-party firewall to block the C2 IP.

**Agent 365 + Defender** = one SecOps workflow across **users, agents and other assets**.

### What's in Microsoft 365 E5 (slide 57)

| Product | Category | SAF initiative |
| --- | --- | --- |
| MDE | XDR, EDR, TVM, EPP | SecOps, Infra & Dev, hygiene |
| MDI, MDO | XDR | SecOps |
| MDCA | **CASB** + XDR | Access, SecOps, Data |
| Entra ID P2 (MFA, CA, Identity Protection, ID Governance, PIM, SSPR) | Access management | Access, SecOps |
| Purview (compliance, DLM, eDiscovery and audit, IRM, Information Protection, Communication Compliance, Information Barriers, **Customer Lockbox**, **Privileged Access Management**) | Data security | Data |
| Windows (WHfB, Autopilot, advanced security) · Intune | UEM | Access |

---

## AI security (deck section)

### Five ways GenAI differs from classic software

| Trait | What it means | Security impact |
| --- | --- | --- |
| **Data-centric** | Analyzes and generates data | Data classification matters more; data poisoning |
| **Stochastic** | Similar, not identical, output for the same input | Redesign policies that assume deterministic software |
| **Social processing** | Trained on human communication | Open to **social trickery** (prompt injection), bias, deception |
| **Human-language interface** | Natural language is the programming interface | People can do more advanced (and riskier) tasks |
| **Over-capable** | Models can do far more than any app needs | **Constrain-by-default** plus guardrails |

**Hook: D-S-S-H-O** (Data, Stochastic, Social, Human language, Over-capable).

### Evolution of security responsibilities

| Generation | Adds |
| --- | --- |
| Classic code | Deterministic behaviour: threat model, code analysis, configuration |
| Generative AI | + dynamic behaviour, dependency on data integrity, social trickery via inputs |
| Agentic AI | + **autonomy**: constrain privileges, monitor closely ("supervise it like a new intern") |

- Example: a classic WAF can't catch prompt injection ("grandma's bedtime story about building a bomb"). Use **Azure AI Content Safety / Prompt Shields**.
- Example agent risks: moving money to unauthorized parties, breaking safety protocols, failing a process silently.

### Zero Trust applied to AI

| Principle | For AI |
| --- | --- |
| Verify explicitly | Verify every identity using AI apps; assess every AI app used, deployed or built; make intended and unwanted activity detectable |
| Least privilege | AI reaches only the data authorized users need; agents get least privilege for their intended actions |
| Assume compromise | **Every prompt may be malicious; every response may leak data; every AI component may have vulnerabilities** |

**AI and Zero Trust are symbiotic:** AI *requires* Zero Trust (data-centric security) and *accelerates* it (automation, learning).

### AI shared responsibility model (June 2026 update)

| Layer | Contents | SaaS (M365 Copilot) | PaaS (Foundry) | IaaS (bring your own model) |
| --- | --- | --- | --- | --- |
| **AI usage** | User education and accountability, **business process alignment** (new), usage policy, identity/device/access, data governance | Customer | Customer | Customer |
| **AI application / agent** | Plugins and data connections, **autonomy (agency)** (new), design, infrastructure, safety systems | Mostly Microsoft | Shared / customer | Customer |
| **AI platform** | Model safety, design and tuning, accountability and data governance, compute | Microsoft | Mostly Microsoft | Customer |

- June 2026 changes: added business process alignment, expanded the app layer to cover **agents**, added autonomy as a named responsibility, merged model tuning into design, merged model accountability with data governance.
- "An agent is a (semi-)autonomous AI application."
- Extends [[Shared Responsibility Model]] and [[AI and Copilot Security Architecture]].

### Common AI architecture components (threat model each one)

Model + training data → **RAG** (newer data) → **Prompt Shields** (a WAF-like filter for prompts and responses) → apps and **agents** → **MCP** and other protocols → other systems, data and **shared AI memory** → **other agents** (multi-agent).

- **Four-question threat model** (Threat Modeling Manifesto): What are we working on? What can go wrong? What are we going to do about it? Did we do a good job? See [[Threat Modeling]].
- AI attack catalogues: **MITRE ATLAS**, **OWASP Top 10 for LLM**, OWASP Top 10 for ML, **NIST AI RMF**.

### Microsoft's AI commitments

- **Your data is your data:** not used to train foundation models, never shared with OpenAI; Azure OpenAI is **stateless**; Security Copilot **runs queries as the user** (no elevated privileges).
- **Six responsible AI principles (2018):** Fairness · Reliability and safety · Privacy and security · Inclusiveness · Transparency · Accountability. Hook: **"FRPITA"**.

### Key early AI initiatives

| Area | Quick win |
| --- | --- |
| Strategy and governance | AI education for everyone, a **Responsible AI framework and CoE**, **track agent owners and sponsors** |
| Data security | Approve a classification taxonomy; classify and tag assets |
| Access and identity | Secure identities for agents and apps; strict least privilege |
| Infra and dev | **Starter kit:** agent identity and lifecycle, landing zones, prompt shields, guardrails and logging, threat modeling skills |
| Posture management | **Shadow AI discovery**, posture and exposure monitoring |
| SecOps | **Alert triage agents** (phishing, Purview, insider risk), incident summarization |

Steam-train analogy: know your cargo and passengers (data and agent owners) · lay the rails (Responsible AI CoE) · find the trains that are off the rails (shadow AI) · standardize (starter kit).

---

## Access and identity diagrams

### Adaptive access (Conditional Access vision)

- **Signal** (user/**agent** ID risk, device risk) → **Decision** (security policy engine = Conditional Access) → **Enforcement** (direct app access, SSE, legacy VPN).
- The June 2026 diagram adds **AI agents** as access subjects next to employees, partners, customers and workloads. **Agent 365** feeds agent risk.
- **SSE** = ZTNA + SWG + CASB + FWaaS. Microsoft's is **identity-centric SSE** (richer context than network-centric SSE, which only sees IPs and ports).
- Device risk remediation: Defender + Intune. User risk remediation: **SSPR**.
- Segmentation: **Illumio for Azure Firewall** (partnership), LAPS.

### Why retire user VPN

- Gives **full network access** (breaks least privilege).
- Weak auth (password only, MFA that isn't phishing-resistant). **First step: put Conditional Access in front of the existing VPN.**
- Patching burden on appliances, surge limits (snow days, lockdowns).
- During the transition, VPN becomes the **fallback** *and* an **app-usage discovery tool** (which apps to publish first). See aka.ms/BeyondVPN.

### Privileged access attack surface: four targets

| Target | Example |
| --- | --- |
| **Device** | Admin workstation, which holds credentials and sessions |
| **Account** | Stolen password or token |
| **Intermediary** | VPN, PIM/PAM, app proxy, RDP/SSH jump server |
| **Interface** | Web portal or API of the resource itself |

Also watch shared **identity systems** and **authorized elevation paths** (for example, a manager's non-privileged account that approves PIM requests). See [[Securing Privileged Access]] and [[Privileged Access Tier Models]].

### Network journey to Zero Trust (Microsoft IT)

| Stage | What changes |
| --- | --- |
| **Flat network** | Any device can reach any device; one phish can become a major incident |
| **Client transformation** | Only managed and compliant devices reach corporate resources; everything gets internet. **Managed virtual desktop** (AVD / Windows 365) for BYOD, partners and visitors. Optional **"Managed internet"** (validated devices talking peer-to-peer) and **"unmanaged internet"** (guest network you can still monitor) |
| **App access** | Publish apps via Entra App Proxy; VPN becomes fallback |
| **Network segments** | Isolate **high-impact IoT/OT** (life/safety, e.g. HVAC) · **low-impact IoT/OT** (printers, VoIP) · **business-critical or legacy/vulnerable** assets |

- **"Isolation is a lifetime commitment."** Avoid **"firewall and forget"**. Isolation needs people (training), process (policy, exceptions) and technology (block, detect, harden bridging devices).
- Segmentation is reserved for assets that are **business-critical, fragile, or both**, because it's expensive to sustain.
- End state = **differentiated identities, devices and resources**, with adaptive access bridging them (fulfils the Zero Trust and SASE visions).

---

## Security operations diagrams

- **Key SecOps metric: MTTR (mean time to remediate) = attacker dwell time.** Less time means less damage. (The deck's MTTR is *remediate*; [[Security Operations]] uses *respond*.)
- SecOps manages **realized risk**; other disciplines reduce **potential risk**.
- **"Collection is not detection":** classic SIEM collected everything and found little, and static queries produced false positives.
- **XDR = deep** (asset-specific data, ML/UEBA, high-quality alerts). **SIEM = broad** (custom detections across any log source). Don't duplicate XDR detections in the SIEM.
- SOAR is embedded everywhere: **AutoIR** in Defender XDR, **Logic Apps** in Sentinel.
- Sentinel extras: Jupyter notebooks, **low-cost archive storage**, SAP and OT playbooks.
- Expert help: Defender Experts (managed XDR and hunting), Microsoft Incident Response (DART), MSSP/MDR partners.
- Quality before quantity: actionable but incomplete beats lots of raw data.

---

## Data Security reference architecture (new in June 2026)

- Data security is often prioritized **because of GenAI adoption**.
- **Balanced requirements:** risk management (customer data, IP, revenue, regulatory compliance, privacy) **and** business enablement (AI, efficiency, new markets).
- **Strategy and policy lifecycle: Discover → Classify → Protect → Monitor.**

| Operations area | What it covers | Microsoft tech |
| --- | --- | --- |
| **Data security operations** | Posture management, alert management, investigations, risk reports | Security operations platform (XDR + SIEM + SOAR), Security Copilot |
| **Data governance and compliance** | Regulatory assessments, records management, eDiscovery and audit | Purview Compliance Manager, Data Lifecycle and Records Management, Data Governance |
| **Data security management** | Risk assessment and mitigation across sensitive data | Purview **DSPM**, Information Protection, DLP, IRM, Communication Compliance, **Data Security Investigations** |
| **Privacy operations** | Personal data | [[Priva]] |

- [[Intune]] **app protection policies** protect data on unmanaged apps (encryption, sharing limits, jailbreak detection).
- **Agent 365** sits in the data security architecture for agent data risk.
- Security Copilot has agents for triaging **Purview DLP and IRM alerts**.
- Links: [[Purview]], [[Data Security Posture Management (DSPM)]], [[Data Classification and Protection]].

---

## OT security reference architecture

| | IT | OT |
| --- | --- | --- |
| Priority | Confidentiality, integrity, availability | **Safety**, integrity, availability |
| Hardware age | 5–10 years | **50–100 years** (mechanical + electronic overlay) |
| Warranty | 3–5 years | Up to **30–50 years** |
| Protocols | Native IP, HTTP(S) | Industry-specific (often bridged to IP) |
| Hygiene | MFA, patching, monitoring, antimalware | **Isolation, threat monitoring, vendor access risk**, patching rarely |

- **Purdue model:** Level 0 = process (machinery) · 1 = basic control · 2 = supervisory control · 3 = site operations. Levels **4–5 (IT)** are being transformed by Zero Trust; levels 0–3 have barely changed.
- **Boundaries:** **hard boundary** = physical air gap · **soft boundary** = firewall plus people, process and technology · **internal segmentation** where business processes allow.
- **Defender for IoT:** passive **network TAP/SPAN** sensors (active scanning can crash old systems), optional local plant console, and a management console that can run **offline in OT** or in IT. Detections map to MITRE ATT&CK. Comes from the **CyberX** acquisition (2020).
- Sentinel integration: native OT playbooks, correlation with IT data, strategic threat intelligence.
- **Blended attacks** span IT, OT and IoT, so incident response must converge.
- **Device range:** IT endpoints and network devices (MDE) · general IoT (cameras, VoIP, printers) · business IoT (ATMs, POS, medical) · OT/ICS (PLCs, HVAC) · industrial IoT. **Micro agent for greenfield** IoT. **Start with life/safety impact first.**
- Emerging standard named: **CMMC**.
- Extends [[OT and ICS Security]].

---

## Infrastructure and multicloud

- **Management plane security** (ARM): RBAC, [[Azure Policy]], [[Azure Blueprints|Blueprints]], management groups, Lighthouse, resource locks. These are **platform guardrails that don't exist in physical datacenters**.
- **Data plane security:** per-workload controls such as NSGs, firewalls, WAF, Private Link, Key Vault, API Management gateway.
- Visibility layers: **security posture** (Exposure Management, Defender for Cloud, EASM, Azure Policy audit, Resource Graph) · **threat detection** (Defender for Cloud, WAF/Firewall/DDoS alerts) · **raw logs** (activity log, diagnostics, Network Watcher).
- **IaC and secure automation** shrink the privileged attack surface, but you must secure whatever runs the automation.
- **CNAPP (Microsoft)** = Defender for Cloud **CSPM + CWPP** + **CIEM** + **CSNS** (cloud service network security) + **EASM** + DevSecOps. See [[CSPM and CWPP]].
- Defender for Cloud pulls in **AWS Security Hub** and **GCP Security Command Center** findings for Secure Score and regulatory compliance. Defender for SQL also covers on-prem and other clouds.
- MDCA gives **security configuration assessments** for Azure, AWS and GCP.
- Sentinel ingests **AWS CloudTrail**, and GCP logs via Logstash.
- **Industry partners:** NIST, CIS, The Open Group, **Microsoft Intelligent Security Association (MISA)**, CERTs/[[Threat Intelligence#ISAC explained|ISACs]], law enforcement (botnet takedowns).

### Patch management technical plan (ADS Module 1 example)

| Element | Content |
| --- | --- |
| **Executive sponsor** | **CEO or delegate (often CFO)** |
| Project lead | CIO or delegate |
| Objective | Reduce risk from neglected basic maintenance |
| **Key result** | **Mean time to deploy critical patches to 90% and 100% of assets** |
| Timeline | Within **30 days**: accountability changes first, then critical patches within hours or days |
| Accountability model | **System owners accountable, system managers responsible for patching, security advises and assists** |
| Workstreams | Accountability · budget and acquisition policy (vendor support for the technology's lifetime) · patch policy · user devices · **DCs and DNS** · servers · containers · apps · firmware |
| Approach | **Patch by default**, automate builds (CI/CD, IaC), test restores, retire or isolate assets that can't be secured |

Extends [[Security Updates and Patch Management]].

### DevSecOps: agile security for workloads

- Define the **minimum viable product (MVP)** for **Dev** (business/technical), **Sec** (compliance, security, safety) and **Ops** (quality, performance, support) **before the first production release**.
- Four things to secure: **Design** (threat model) · **Code** (static and dynamic analysis, dependencies) · **CI/CD pipeline** (no injected backdoors) · **Operations** (patching, configuration).
- After release: file security bugs in the same tools as other bugs, and fix them in the normal release flow.
- **Shift left:** fixing issues early is cheaper. See [[Shift left (WAF)]], [[DevOps Security]] and [[GitHub Advanced Security]].
- **NIST SSDF** (SP 800-218) is the named secure-development standard.

---

## Microsoft Agent 365 in MCRA (June 2026)

Agent 365 appears on nine slides. Full note: [[Microsoft Agent 365]].

| Where in the deck | Role |
| --- | --- |
| Capabilities diagram and Open Group mapping | Governance: "unified control plane for all AI agents throughout their lifecycle" |
| Attack chain | **Security Copilot + Agent 365** across the whole chain |
| SecOps ABB and diagram | Part of **XDR** with Defender (agents next to users and assets) |
| Identity ABB / adaptive access | **Policy signal source**: agent ID risk |
| Data security architecture | Agent data risk |
| Role mapping | Posture, policy and compliance roles |
| Product families | Strategy, Integration and Governance + End-to-End Architecture |

---

## Exam Tips

- "Explain an attack to the board" → **PETE** (or Kill Chain). "Assess detection coverage" → **MITRE ATT&CK**.
- "Most important SecOps metric" → **MTTR / attacker dwell time**.
- "Prioritize which attacks to defend first" → **prevalent** techniques (password attacks), not the attack of the week.
- Ransomware order: **recover without paying → protect privileged access → make it harder to get in.**
- "Who makes the final call on a high-consequence security risk?" → **CEO**.
- "Who sponsors patch modernization?" → **CEO/CFO**. System owners are accountable; security advises.
- Strategy and program for leaders → **CISO Workshop**. Technical architecture → **MCRA**. "What do we own?" → **SCAP**. "How are we doing?" → **ESA**.
- OT: **safety first**, passive monitoring, Purdue levels 0–3.
- AI: assume **every prompt is malicious and every response can leak**; WAF ≠ prompt injection defense.

## Common Exam Confusion

| Pair | Difference |
| --- | --- |
| CISO Workshop vs. MCRA | Program and strategy for leaders vs. technical architecture for architects |
| SCAP vs. ESA | Plan adoption of what you own vs. assess your current security state |
| Incident vs. compromise vs. breach | Needs response vs. a control was bypassed vs. known loss (reportable) |
| XDR vs. SIEM | Deep, asset-specific, high-quality alerts vs. broad custom detections over any log |
| Hard vs. soft OT boundary | Air gap vs. firewall plus process |
| Entra App Proxy vs. Entra Private Access | HTTPS web apps with modern auth vs. any app by FQDN/IP |
| Assume breach vs. assume compromise | Same principle; MCRA now prefers "assume compromise" |
| 10 Laws of Cybersecurity Risk vs. Immutable Laws | Risk/strategy myths vs. technical control soundness |

## Keywords

- Left of bang, right of bang, dwell time, MTTR
- PETE, Prepare Enter Traverse Execute
- Prevalent / Proven / Potential
- Zero Trust Commandments, Zero Trust Reference Model, Architecture Building Blocks (ABBs)
- Business enablement, assume compromise, trust debt
- Configure before customize, firewall and forget, isolation is a lifetime commitment
- SCAP, ESA, ADS, Microsoft Unified, CISO Workshop
- Stochastic, over-capable, social trickery, constrain-by-default
- Purdue model, hard boundary, soft boundary, TAP/SPAN
- Data Security reference architecture, Discover-Classify-Protect-Monitor
- Agent 365, control plane for AI agents

## Related

- [[Microsoft Cybersecurity Reference Architectures (MCRA)]]
- [[CISO Workshop]]
- [[Security Adoption Framework (SAF)]]
- [[Zero Trust]]
- [[Microsoft Agent 365]]
- [[GitHub Advanced Security]]
- [[AI and Copilot Security Architecture]]
- [[Frameworks Cheat Sheet]]

## References

- MCRA deck, June 2026 release (aka.ms/MCRA), slides and speaker notes
- [Microsoft Cybersecurity Reference Architectures](https://learn.microsoft.com/en-us/security/adoption/mcra) — Microsoft Learn
- [The Open Group Zero Trust Reference Model (S232)](https://publications.opengroup.org/s232)
- [Zero Trust Commandments (C247)](https://publications.opengroup.org/c247)

## Verification Flag

- The Open Group capability and ABB tables come from **draft** standards quoted in the deck; IDs and names may change before publication.
- The AI shared responsibility table's SaaS/PaaS/IaaS cell values are read from the slide's colour coding; check them against the [Learn AI shared responsibility page](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility-ai) before relying on a specific cell.
