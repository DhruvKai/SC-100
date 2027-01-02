---
tags:
  - sc100
type: index
aliases:
  - Revision Plan
---

# Study Plan

Three weeks, **2 to 23 January 2027**. Exam between **24 and 31 January**, only if every [[#Go / No-Go]] check passes. About 10 hours a week: six days of roughly 1 hour 40 minutes, one day off.

> [!IMPORTANT]
> - **Week 1: infrastructure.** Endpoints, IaaS, PaaS, containers, IoT, AI services. The biggest gap, and the part older plans skipped.
> - **Week 2: ransomware**, by answering scenarios, not by rereading.
> - **Week 3: two full timed mocks** with questions you've never seen.
> - **Reading feels like progress. Answering is progress.** Two thirds of the time goes to questions.

---

## Rules

1. **Answer first, read second.** Try the drill closed-book. Open the note only for what you missed.
2. **Start every note at its top box.** Cover the **Exam trap** line and say it from memory.
3. **Log every miss and every lucky guess** in the [[#Error Log]], with the word in the question that should have decided it.
4. **Say why each wrong option is wrong.** If you can't, it counts as a miss.
5. **Orders are learned by writing them down**, not by looking at them. Write the list, check it, and repeat after 1, 3 and 7 days.

| Each day | Minutes |
| --- | --- |
| Redo yesterday's misses | 15 |
| Drills or scenario questions | 60 |
| Read only what you missed | 25 |

---

## Focus Order

| Priority | Skill area | Exam domain | Week |
| --- | --- | --- | --- |
| 1 | Securing **server and client endpoints** | Infrastructure (25–30%) | 1 |
| 2 | Securing **SaaS, PaaS and IaaS** services | Infrastructure (25–30%) | 1 |
| 3 | **Ransomware resiliency**, backup, BCDR | Best practices (20–25%) | 2 |
| 4 | DevSecOps and **GitHub security** | Best practices, applications | 2 |
| 5 | Network security, SSE, posture | Infrastructure (25–30%) | 1, 3 |
| 6 | Identity, operations, compliance, data: **keep warm** | All other domains | 3 |

---

## Week 1 (2–8 Jan): Infrastructure

| Day | Topic | Notes |
| --- | --- | --- |
| **Sat 2** | Client endpoints | [[Securing Server and Client Endpoints]] · [[Intune]] · [[Android Enterprise]] · [[Microsoft Defender for Endpoint]] · [[Defender for Cloud vs Defender for Endpoint]] |
| **Sun 3** | Device hardening | [[Windows LAPS]] · [[App Control for Business and AppLocker]] · [[Trusted Platform Module (TPM)]] · [[Defender for Endpoint Web Protection]] |
| **Mon 4** | Servers and hybrid | [[Azure Arc]] · [[Azure Update Manager]] · [[Cloud Workload Protection (CWPP)]] · [[Azure Bastion]] |
| **Tue 5** | PaaS and web apps | [[Securing IaaS and PaaS Services]] · [[Azure App Service]] · [[Azure Functions]] · [[Service Endpoint vs Private Endpoint vs Private Link]] · [[NSG vs Azure Firewall]] |
| **Wed 6** | Containers and AI services | [[Container and Kubernetes Security]] · [[ACR Tasks]] · [[Securing AI Services (Microsoft Foundry)]] |
| **Thu 7** | IoT, OT and SaaS | [[IoT Device Authentication and Transport Security]] · [[OT and ICS Security]] · [[SaaS Application Discovery and Control]] |
| **Fri 8** | **Timed case** | [[Case Study 8 - Marlowe Smart Metering]] (30 minutes), then the answer key. Log every miss |

**Tick list:** [[Infrastructure Topics]]. Every topic for this week on one page.

**With worked examples:** [[CertCrush Infrastructure 1 - Posture and Attack Paths]] · [[CertCrush Infrastructure 2 - Servers and Endpoints]] · [[CertCrush Infrastructure 3 - Factories and IoT]] · [[CertCrush Infrastructure 4 - Service Models, Containers and AI]] · [[CertCrush Infrastructure 5 - Network Review]]

**Questions:** [[MCQ Practice]], Parts 1 to 3. Do a part after its topic, before the timed case.

**Drills**

- NSG, Azure Firewall, or both: what decides it? What makes a firewall start inspecting traffic?
- Personal phone, company laptop, shared tablet, factory PLC, office printer: how do you protect each one?
- Compliant device, app protection policy, compliant network: what does each one prove?
- Servers Plan 1 or Plan 2: EDR, JIT, file integrity monitoring, agentless scanning?
- Private endpoint or VNet integration: which one is traffic **into** the app?
- App subnet and database subnet: what changes if the database is a VM, and if it is Azure SQL?
- Azure SQL, SQL on a VM, a laptop: which Defender for each?
- Privileged container: who **prevents** it, and who **detects** it?
- Pod to pod, pod to Key Vault, image with a known flaw: one control for each.
- Stolen IoT device with a certificate: what do you do, and why isn't revoking the certificate enough?
- Who patches the operating system in a VM, in App Service and in Microsoft 365?
- Access policy or session policy: which one stops a download?

**Done when:** you score 74% or better on Case Study 8 and can explain every wrong option in it.

---

## Week 2 (9–15 Jan): Ransomware, Backup, GitHub

| Day | Topic | Notes |
| --- | --- | --- |
| **Sat 9** | **Timed case first**, before reading | [[Case Study 4 - Kestrel Precision Components]] (25 minutes), then its answer key |
| **Sun 10** | The whole story | [[Ransomware Resiliency and BCDR]]: write the three phases, the restore order and the control picker from memory |
| **Mon 11** | Backup protection | [[Immutable Vault vs Resource Lock]] · [[Recovery Services Vault]] · [[Resource Guard]] · [[Azure Backup]] |
| **Tue 12** | During and after an attack | [[Microsoft Incident Response (DART)]] · [[Azure Site Recovery]] · [[Security Updates and Patch Management]] |
| **Wed 13** | Orders | [[Order Questions Cheat Sheet]]: lists 1 to 7, 12 and 13, then drills 1 to 4, 13 and 14 |
| **Thu 14** | GitHub and DevSecOps | [[GitHub Advanced Security]] · [[DevOps Security]] · drill 15 |
| **Fri 15** | **Second timed case** | [[Case Study 1 - Halcyon Freight]] (25 minutes). Then the twelve questions at the end of the ransomware note |

**Questions:** [[MCQ Practice]], Part 4 after Wednesday, Part 5 after Thursday.

**Drills**

- Say the three phases in order. Why is prevention last?
- Put in restore order: finance, identity, product, safety, security monitoring.
- **Immutable vault or resource lock:** who can undo each one? What does each one protect?
- Write the steps to make a vault immutable. Which step is last, and why?
- Who creates the Resource Guard, and which role does the backup admin hold every day?
- Soft delete, immutability, MUA, GRS: what does each one **not** stop?
- Backup or Site Recovery, when the encrypted data has already replicated?
- Branch rule, environment rule, immutable release: what does each one protect?
- GitHub Team or Enterprise: private branch rules, SAML sign-in, managed users, secret scanning on private repositories?

**Done when:** you can write all the orders in the "First Priority" section without looking, twice, three days apart.

---

## Week 3 (16–23 Jan): Mocks and Repair

| Day | What |
| --- | --- |
| **Sat 16** | **Full timed mock 1:** 100 minutes, one sitting, unseen questions |
| **Sun 17** | Mark it. Log every miss and lucky guess with its deciding word. No new reading |
| **Mon 18** | The two weakest areas from mock 1 |
| **Tue 19** | Keep warm: [[Global Secure Access]] · [[Conditional Access Policy Components]] · [[PIM]] · [[Security Posture Assessments]] |
| **Wed 20** | Keep warm: [[Microsoft Sentinel]] · [[Compliance and Privacy]] · [[Data Classification and Protection]] · [[Cloud Adoption Framework (CAF)]] |
| **Thu 21** | One official **Microsoft Learn case study**: [Securing endpoints and infrastructure](https://learn.microsoft.com/training/modules/case-study-endpoints-infrastructure/) |
| **Fri 22** | **Full timed mock 2**, different unseen questions |
| **Sat 23** | Redo the whole error log closed-book, then decide with the table below |

**Unseen questions for the mocks:** [[MCQ Set 1]] for mock 1 and [[MCQ Set 2]] for mock 2 (80 minutes each). Keep [[MCQ Set 3]] for a last check. Don't look at them before. How to use them: [[Exam MCQ Sets]].

**The day before the exam:** only the top boxes of the week 1 and week 2 notes, [[Order Questions Cheat Sheet]] and [[Architecture Decisions]]. Then stop.

---

## Go / No-Go

Personal thresholds, not Microsoft's. Sit the exam when **all five** are true:

- [ ] 80% or better on two timed mocks made of **unseen** questions
- [ ] No domain below 70%, and **infrastructure at 75% or better**
- [ ] Case Studies 4 and 8 both at 74% or better
- [ ] All the first-priority orders written from memory, without a mistake
- [ ] Every error log entry answered correctly at least once since it was logged

**If one fails, move the exam back two weeks** and repeat only the failing areas. A repeated practice question measures memory, so don't count it.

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

Earlier misses are already written up in their notes. Search the vault for `got wrong` and redo the ones that match each week's topic.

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
- [[CertCrush Course]]: video course notes. Read [[Answering Design Questions]] before a timed mock and [[CertCrush Cheat Sheet]] the day before the exam
- [[Exam Objectives]]
