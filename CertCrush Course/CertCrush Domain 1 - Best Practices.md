---
tags:
  - sc100
type: concept
domain:
  - best-practices
---

# CertCrush Domain 1 - Best Practices

> [!IMPORTANT]
> - **MCRA = what to build with. MCSB = what good looks like, with a score.** CAF = the whole organization. WAF = one workload.
> - **RPO and RTO are two promises.** A backup every 15 minutes that takes three days to restore fails a 4-hour RTO.
> - **Name the attacker first: outsider, insider or supply chain.** That picks the product family.
> - **AI adoption: find what's in use → fix the data permissions → decide the identity.**
> - **Exam trap:** the video puts privileged access first for ransomware. Microsoft's step 1 is the **recovery plan**.

## Purpose

The useful extras from the video's first five lessons.

---

## Framework Picker

The question often describes a situation and names no framework. Look at **what is being asked**.

| The question is about… | Framework |
| --- | --- |
| How products fit together, gaps and overlaps, third-party tools | **[[Microsoft Cybersecurity Reference Architectures (MCRA)\|MCRA]]** |
| Measure, assess or prove a deployment is secure, **including AI** | **[[Microsoft Cloud Security Benchmark (MCSB)\|MCSB]]** |
| Many subscriptions, who owns what, landing zones | **[[Cloud Adoption Framework (CAF)\|CAF]]** |
| One application and its trade-offs | **[[Azure Well-Architected Framework (WAF)\|WAF]]** security pillar |
| Where to start, sponsors, phases, business scenarios | **[[Zero Trust]] adoption framework** |

**Same company, three questions:**

- "Every new subscription must get the same rules" → **CAF**
- "Show the new CISO we meet security recommendations" → **MCSB**
- "Where does our other vendor's endpoint tool fit?" → **MCRA**

> [!TIP]
> A question with **no product in it** ("who should sponsor this?", "what comes first?") is usually the Zero Trust adoption framework. People lose the point by looking for a technical answer.

---

## Recovery That Really Works

Having backups and being able to restore are different things. The video's example: backups ran every hour, the target was 4 hours, and the first real restore took **11 hours**.

| Lost time | Why | Fix |
| --- | --- | --- |
| 2 h | Waiting for an approval | Agree it in advance |
| 3 h | A domain controller nobody listed | Write down dependencies. **Identity comes back first** |
| 4 h | The database itself | The only real restore work |
| 2 h | Settings only one person knew | Put them in the runbook |

**None of it was a backup problem.**

- **Ask the business better questions.** Not "how long can it be down?" (the answer is always zero). Ask what happens at **hour 1, hour 4, day 1 and day 3**.
- **Time a full restore** and compare it with the RTO. If it's too slow, change the design or change the target.
- **Critical isn't the same as sensitive.** An old customer archive is sensitive but can be offline for a week. A public timetable isn't secret, but the trains stop without it. Make **two lists**.
- **More copies don't help** if the attacker can delete them. **Immutability plus a separate identity** does ([[Immutable Vault vs Resource Lock]], [[Resource Guard]]).
- **Take back the admin accounts before you restore data**, or the attacker walks back in.

→ Microsoft's order and the full story: [[Ransomware Resiliency and BCDR]]

---

## Three Kinds of Attacker

| | **Outsider** | **Insider** | **Supply chain** |
| --- | --- | --- | --- |
| What goes wrong | They steal access | They **already have** access | It arrives through something you trust |
| Clue | Phishing, exposed service | Resignation, big download, wrong recipient | Bad package, vendor update, build server |
| Look at | Defender products, [[Microsoft Sentinel]] | [[Insider Risk Management]], audit, DLP | [[DevOps Security]], signing, vendor access |

- **Most insider incidents are accidents.** A design that only looks for bad intent misses most of them (course advice).
- **Insider policies: narrow, approved, private.** Names are **pseudonymized by default**, and privacy and legal teams should review the setup first. "Monitor everyone" is the wrong option.
- **Better than watching: remove the access.** A leaver without access can't take anything.
- **The build server is production.** It holds secrets and can deploy, so it needs its own identity, logs and change control.
- **SBOM** (a list of every component in a build) pays off the day a library is found vulnerable: you know in minutes which apps use it.
- **A leaked secret needs two fixes:** remove it **and rotate it**. Deleting the text isn't enough.

---

## Where a Control Belongs

Ask: **would this be the same for every workload?**

| Answer | Put it in | Example |
| --- | --- | --- |
| Yes | **Platform**, at the management group | Allowed regions, central logging |
| No, it depends on the app | **Application** landing zone | The app's Key Vault, roles, private endpoint |

- An app's own rule at the top breaks other teams, and they all ask for exemptions.
- A general rule left to each team gives you as many versions as teams.
- A security team that approves every deployment by hand is the **problem** in the story. Turn the check into **policy**.

→ [[Azure Landing Zones]], [[Azure Policy Scope]]

---

## Five Questions for Any AI Workload

1. What **data** can it reach?
2. Whose **identity** does it use?
3. Are its **actions logged**?
4. What happens when a document contains **hidden instructions** (prompt injection)?
5. How could **data leave**?

> [!TIP]
> Replace the word "AI model" with "application" and answer normally. Then add prompt injection, leaks through answers, and agents with too many rights.

**Shadow AI** (AI tools nobody approved): discover → sort into approve or block → **offer a good approved tool** → protect the data itself. A ban alone moves the use out of sight.

→ [[AI and Copilot Security Architecture]], [[SaaS Application Discovery and Control]]

---

## Exam Tips

- RPO **and** RTO in the question → check both. The wrong option meets one perfectly.
- "Any subscription created in future" → **management group**.
- "Review this one app's weaknesses" → **WAF**. "Sixty apps" → **CAF**.
- "Employees are worried about monitoring" → scoped policies, pseudonyms, limited access to evidence.

---

## Related

- [[CertCrush Course]]
- [[CertCrush Ransomware and Backup]] — this topic in full
- [[Answering Design Questions]]
- [[CertCrush Domain 2 - Operations, Identity and Compliance]]
- [[Frameworks Cheat Sheet]]
- [[Ransomware Resiliency and BCDR]]
- [[Full Lifecycle Application Security Strategy]]

## References

- [CertCrush, Domain 1](https://www.youtube.com/watch?v=QphWoHyxTbU&t=267s): YouTube
- [Protect your organization against ransomware](https://learn.microsoft.com/en-us/security/ransomware/protect-against-ransomware): Microsoft Learn
- [Zero Trust adoption framework](https://learn.microsoft.com/en-us/security/zero-trust/adopt/zero-trust-adoption-overview): Microsoft Learn
- [Plan for insider risk management](https://learn.microsoft.com/en-us/purview/insider-risk-management-plan): Microsoft Learn
