---
tags:
  - sc100
type: index
aliases:
  - Revision Plan
---

# Study Plan

Six weeks, 7 December 2026 to 17 January 2027, then the exam. Built on about 8 hours a week. With less time, stretch the weeks and keep the order.

---

## Rules

1. **Answer first, read second.** Do the drill closed-book, then open the note only for what you missed.
2. **No new notes unless a wrong answer calls for one.** Fix the existing note instead.
3. **Log every miss and every lucky guess** in the [[#Error Log]], with the word in the question that should have decided it.
4. **Explain why each wrong option is wrong.** If you can't, count the question as a miss.

| Weekly block | Hours | What |
| --- | --- | --- |
| Closed-book drills | 2 | The week's drill list, spoken or on paper |
| Targeted reading | 2 | Only the notes behind failed drills |
| Scenario questions | 3 | Timed, mixed topics from week 2 onward |
| Error log review | 1 | Redo every logged miss from earlier weeks |

---

## Focus Order

| Priority | Skill area | Exam domain | Week |
| --- | --- | --- | --- |
| 1 | CAF, WAF, landing zones, DevSecOps, secure AI adoption | Best practices (20–25%) | 1 |
| 2 | Ransomware resiliency, BCDR, security updates | Best practices (20–25%) | 2 |
| 3 | Network security and Security Service Edge | Infrastructure (25–30%) | 3 |
| 4 | Security operations, identity, privileged access, compliance | SecOps, identity, compliance (25–30%) | 2, 4, 5 |
| 5 | MCRA, MCSB, Zero Trust, posture, endpoints | Best practices, infrastructure | 5 |
| 6 | Applications and data | Applications and data (20–25%) | 6 |

---

## Week 1 (7–13 Dec): Frameworks

- [ ] Take one full practice assessment before any reading. Record the score per domain as the baseline.
- [ ] [[Corrected Facts]]: relearn the first table, then do its Test Yourself
- [ ] [[Frameworks Cheat Sheet]]: rebuild the Decision Shortcut table from memory
- [ ] [[Cloud Adoption Framework (CAF)]]
- [ ] [[Azure Well-Architected Framework (WAF)]]
- [ ] [[Azure Landing Zones]]
- [ ] [[DevOps Security]]: the five lifecycle stages
- [ ] [[AI and Copilot Security Architecture]]: secure AI adoption only

**Drills**

- One workload, or the whole organization? Which framework, and which review tool, for each?
- Sort into Ready, Govern or Secure: management group design, an [[Azure Policy]] deny rule, [[Microsoft Sentinel]] rollout.
- Name the five WAF pillars, then a security control that costs you something in each of the other four.
- Two applications, each with dev, test and prod: how many subscriptions and key vaults, and why not one of each?
- A new team needs a subscription with policy, network and RBAC already in place. What do you recommend?
- Corp, Online or Local: where does a public website go, and what does that placement change?
- Place in Plan, Develop, Build, Deploy or Operate: threat modeling, base image rebuild, OIDC credentials, cluster patching.

**Done when:** you can name the framework *and* the phase or pillar for 10 mixed scenarios, with at most 1 miss.

---

## Week 2 (14–20 Dec): Ransomware and Privileged Access

- [ ] [[Ransomware Resiliency and BCDR]]
- [ ] [[Azure Backup]], [[Recovery Services Vault]] and [[Resource Guard]]
- [ ] **Timed case:** [[Case Study 1 - Halcyon Freight]] (25 minutes), then its answer key
- [ ] [[Azure Site Recovery]] and [[Azure Storage Redundancy]]
- [ ] [[Security Updates and Patch Management]]
- [ ] [[Securing Privileged Access]] and [[Privileged Access Tier Models]]
- [ ] [[Microsoft Incident Response (DART)]] and [[Rapid Modernization Plan (RaMP)]]

**Drills**

- State the three ransomware phases in order. Why does prevention come last?
- Put in restore order: finance, identity, product, safety, security monitoring.
- A backup admin account is compromised. Which control stops it from disabling soft delete, and who should own that control?
- Soft delete, immutability, MUA, GRS: what does each protect against, and what does each *not* stop?
- Backup or Site Recovery: which one helps when the encrypted data has already replicated?
- Sort into control, management, or data/workload plane: domain controllers, an Azure subscription owner, a SQL database admin.
- Azure, Arc-enabled and on-premises servers need one patch compliance view. Which tool?

**Done when:** you can draw the backup design for a hybrid estate from memory and justify each control by the attack it stops.

---

## Week 3 (21–27 Dec): Network Security and SSE

- [ ] [[Global Secure Access]]: redraw the "Which One?" tree from memory
- [ ] [[Network Security Architecture]]
- [ ] [[Evaluating Network Security and SSE Solutions]]: do the Test Yourself table with the answers covered
- [ ] [[Azure Firewall]], [[Network Security Group]], [[Azure Web Application Firewall]], [[DDoS Protection]]
- [ ] [[Private Link]], [[Azure Bastion]], [[VPN Gateway]]
- [ ] [[Front Door and Application Gateway]]
- [ ] [[External Identities (B2B and B2C)]]: cross-tenant access settings vs. tenant restrictions
- [ ] **Timed case:** [[Case Study 2 - Meridian Health Partners]] (25 minutes), then its answer key
- [ ] Optional lab: enable the Microsoft traffic profile in a test tenant and require a compliant network in [[Conditional Access]]. Write it up in [[00 Lab Journals Home|Lab Journals]].

**Drills**

Name the service, then the closest wrong answer and why it fails.

- Replace VPN quickly while keeping the same IP ranges
- A separate Conditional Access policy for each internal app
- Block social media sites for one department
- Stop staff signing in to other Microsoft 365 tenants from company devices
- Allow Microsoft 365 only from the corporate network, without maintaining IP lists
- Filter outbound traffic from Azure VMs
- Admin RDP to Azure VMs without public IPs
- A hub with four peered spokes, plus one unpeered VNet: how many Bastions and AzureBastionSubnets?
- A VNet reaching Azure Storage privately
- Consistent firewall policy across many hubs

**Done when:** for any "who is connecting to what" scenario you pick between user-to-app (SSE) and resource-to-resource (network controls) without hesitating.

---

## Week 4 (28 Dec – 3 Jan): Security Operations and Identity

- [ ] [[Order Questions Cheat Sheet]]: learn the first-priority lists, then the twelve drills closed-book
- [ ] [[Security Operations]], [[Microsoft Defender XDR]], [[Microsoft Sentinel]]
- [ ] [[Sentinel Analytics Rule Types]], [[Playbooks and Automation Rules]]
- [ ] [[Azure Security Logging]], including Purview Audit
- [ ] [[Attack Chain Models]]: MITRE ATT&CK Enterprise, Mobile and ICS
- [ ] [[Conditional Access]]: continuous access evaluation, risk, protected actions
- [ ] [[Identity and Access Management (IAM)]], [[Identity Protection]], [[Microsoft Entra Agent ID]]
- [ ] [[Securing Active Directory Domain Services (AD DS)]], [[Microsoft Defender for Identity]]
- [ ] [[PIM]]: PIM vs. entitlement management vs. access reviews
- [ ] **Timed cases:** [[Case Study 5 - Lindqvist Retail Group]] (SecOps) and, on another day, [[Case Study 6 - Pellucid Insurance]] (identity), 25 minutes each, then the answer keys

**Drills**

- Which requirement needs Sentinel, which needs Defender XDR, and which needs both?
- Automation rule, playbook, or Defender XDR automated investigation: one scenario for each.
- Role activation, access package, recertification: which Entra feature for each?
- A user is disabled mid-session. What ends the access, and how quickly?

**Done when:** a timed set on this domain reaches 75% or better.

---

## Week 5 (4–10 Jan): Compliance, Benchmarks, Posture, Endpoints

- [ ] [[Compliance and Privacy]], [[Purview Compliance Manager]], [[Azure Policy]], [[Azure Policy Scope]]
- [ ] [[Assigning Regulatory Compliance Standards]]
- [ ] [[Microsoft Cybersecurity Reference Architectures (MCRA)]], [[Microsoft Cloud Security Benchmark (MCSB)]], [[Zero Trust]]
- [ ] [[Security Posture Assessments]], [[Secure Score Cheat Sheet]], [[CSPM and CWPP]]
- [ ] [[REST API Cheat Sheet]]: answer its ten Test Yourself questions closed-book
- [ ] [[External Attack Surface Management (EASM)]], [[Azure Arc]]
- [ ] [[Securing Server and Client Endpoints]], [[OT and ICS Security]]
- [ ] **Timed case:** [[Case Study 4 - Kestrel Precision Components]] (25 minutes), then its answer key
- [ ] **Full timed mock 1** at the weekend: 100 minutes, one sitting

**Drills**

- Assess, enforce, or evidence a regulation: which tool for each, in Azure and in Microsoft 365?
- MCSB or MCRA: which one is scored, and which one shows the target state?
- Microsoft Secure Score or Defender for Cloud secure score: what does each measure?
- Attack paths, external exposure, missing patches: which product surfaces each?

**Done when:** mock 1 is marked and every miss is in the error log with its deciding word.

---

## Week 6 (11–17 Jan): Applications, Data, Mocks

- [ ] Monday to Tuesday: the two weakest skill areas from mock 1
- [ ] Wednesday: [[Threat Modeling]], [[API Management and Security]], [[Securing Microsoft 365]]
- [ ] Wednesday evening: **timed case** [[Case Study 3 - Varenne Capital]] (25 minutes)
- [ ] Thursday: [[Data Classification and Protection]], [[Data Security Posture Management (DSPM)]], [[SQL Data Protection (TDE, Ledger, TDS 8.0)]]
- [ ] Thursday evening: **timed case** [[Case Study 7 - Orrery Biotherapeutics]] (25 minutes)
- [ ] Friday: **Full timed mock 2**, using questions you haven't seen
- [ ] Saturday: redo the whole error log closed-book
- [ ] Sunday: [[Architecture Decisions]] and [[Frameworks Cheat Sheet]] only, then stop

---

## Go / No-Go

Personal thresholds, not Microsoft's. Sit the exam when all four are true:

- [ ] 80% or better on two timed mocks made of **unseen** questions
- [ ] No domain below 70%
- [ ] Weeks 1–3 "Done when" checks pass on a second attempt
- [ ] Every error log entry answered correctly at least once since it was logged

If any fail, move the exam back two weeks and repeat only the failing areas. A repeated practice question measures memory, so don't count it.

---

## Answering Scenario Questions

For long case studies, use the questions-first method in [[Case Studies]]. For "in sequence" questions, use the five steps in [[Order Questions Cheat Sheet]].

1. Read the last line first: what is being asked for?
2. Underline the constraints: *minimize cost*, *least privilege*, *without an agent*, *existing license*, *hybrid*.
3. Name the scope: organization, landing zone, workload, or single resource.
4. Name the traffic or actor: user, admin, workload, device.
5. Remove options that fail a constraint. Choose the simplest one left.

**Microsoft Learn is available during the exam, but the clock keeps running.** Use it to confirm a detail between two options, not to learn a topic. Practise this in both mocks.

**Breaks:** you can't return to questions you saw before taking a break.

---

## Error Log

Topics and reasoning only, from practice material. Never record real exam questions: the candidate agreement forbids it.

| Date | Topic | I chose | Correct | Deciding word | Note fixed | Redone |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |

Earlier misses are already written up in their notes. Search the vault for `got wrong` and redo those in week 1.

---

## Resources

- [Study guide for Exam SC-100](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-100) (skills measured as of October 21, 2026)
- [SC-100 Practice Assessment](https://aka.ms/SC100-PA): the current version, on AI Skills Navigator
- [Legacy Practice Assessment](https://aka.ms/SC100-LearnPA): no longer updated, useful as a second question pool
- [Exam Readiness Zone: SC-100 part 1](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/preparing-for-sc-100-design-solutions-that-align-with-security-best-practices-and-priorities): four videos, one per domain
- [Exam duration and experience](https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience)
- [Exam retake policy](https://learn.microsoft.com/en-us/credentials/support/retake-policy)
- [[GitHub Labs]]: the official course labs as exam questions (one lab per study session; check the *Lab gotchas*)
- [[Pluralsight SC-100 Course Lessons]]: Learn path numbering trap (path 03 = domain 4) and the topics the free path barely covers
- [[Exam Objectives]]
