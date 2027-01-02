---
tags:
  - sc100
type: concept
aliases:
  - Design rules
  - Case study traps
  - Tie-breaker rules
---

# Answering Design Questions

> [!IMPORTANT]
> - **Three of the four options often work.** "Would it work?" is the wrong question. Ask **"does it fit?"**
> - **Five steps: restate → strike → check → compare → confirm.**
> - **First tie-breaker: less standing access wins.** Then managed over self-hosted, then built-in over bolt-on.
> - **The story always beats the rule.** A limit on cost, staff, time or law overrides everything else.
> - **Exam trap:** the **strongest** control loses if it breaks a limit in the story. Pick the strongest one **that fits**.

## Purpose

A method for choosing between two answers that both work, even for a product you've never used. All of it is **course advice**, not a Microsoft list. It fits with [[Case Studies]] (how to read a case) and [[Order Questions Cheat Sheet]] (how to put steps in order).

---

## The Five Steps

```mermaid
flowchart LR
    A["1. Restate<br/>one sentence,<br/>no product name"] --> B["2. Strike<br/>options that break<br/>a limit"]
    B --> C["3. Check<br/>identity, data, network,<br/>endpoint or operations?"]
    C --> D["4. Compare<br/>standing access, managed,<br/>built-in"]
    D --> E["5. Confirm<br/>enforced, right scope,<br/>has proof and owner"]
```

**Example.** A supplier needs one internal web app for a six-month project. The company has a small IT team.

| Step | Result |
| --- | --- |
| **Restate** | "A named supplier reaches **one app**, and loses access **when the project ends**" |
| **Strike** | Anything that needs a new team to run it |
| **Check** | The sentence is about a **person and one app** → identity, not network |
| **Compare** | A site-to-site VPN opens a **network** and never expires. A guest account with an **access package** gives one app and **expires** |
| **Confirm** | The package has an owner, an approval and a review → **[[Entitlement Management]]**, with [[Global Secure Access\|Private Access]] as the path to the app |

---

## The Ten Rules

Rules **1, 2, 5 and 10** decide most questions.

| # | Rule | In practice | It stops when… |
| --- | --- | --- | --- |
| **1** | **Less standing access wins** | Eligible beats permanent. Resource group beats subscription. Managed identity beats stored password | The story gives a reason for permanent access |
| **2** | **Managed beats self-hosted** | [[Key Vault]] beats keys on a server you patch | Law, a contract or a hardware rule forbids it |
| 3 | **Built-in beats bolt-on** | A [[Microsoft Sentinel]] connector beats a custom script | No built-in option exists for that source |
| 4 | **Enforcing beats documenting** | [[Azure Policy]] beats a written standard | The question only asks to **report** |
| **5** | **Identity before network** | [[Conditional Access]] beats an IP allow list | The requirement is about routes, segments or inspection |
| 6 | **Prevent before detect** | Block legacy sign-in, don't just alert on it | The question says "detect". A full design has both |
| 7 | **Scope as high as needed, no higher** | "All future subscriptions" → management group | One app's rule at the top breaks everyone else |
| 8 | **Automate what repeats** | Enrichment, tickets, access removal | The action can stop the business → add an **approval** |
| 9 | **Proof and an owner** | Control + owner + evidence | — |
| **10** | **The story beats rules 1–9** | "No new licences this year" kills the Premium answer | Never |

---

## Read the Verb

The same story has a different answer for each verb. People lose points with a good design for the **wrong verb**.

| Verb | Points to |
| --- | --- |
| **Prevent, block, ensure** | Policy with Deny, Conditional Access, removing the access |
| **Detect, alert, investigate** | Defender plans, [[Microsoft Defender XDR]], Sentinel |
| **Assess, measure, report, show** | [[Microsoft Defender for Cloud]] posture and compliance |
| **Prove who did it** | Audit logs ([[Purview Audit]], [[Azure Security Logging]]) |
| **Recover, minimize impact** | Protected, tested backups ([[Azure Backup]]) |
| **Design, integrate, show coverage** | [[Microsoft Cybersecurity Reference Architectures (MCRA)]] |

**Condition or event?** "Storage **is** open to the internet" is a condition → posture. "Someone **is downloading** everything at 3 a.m." is an event → detection.

---

## The Ten Traps

| # | Trap | Fix |
| --- | --- | --- |
| 1 | You pick the control you know how to build | Write the business result first |
| 2 | You read the story before the requirements | Requirements → question → story |
| 3 | You only remove options that "wouldn't work" | Rank by **cost, damage if it fails, work to run it** |
| 4 | You pick maximum security when they asked for little disruption | Strongest control **inside the limits** |
| 5 | You build something custom | Count the parts a person must keep running. Fewer wins |
| 6 | You see "VPN" and answer with networking | People, devices, risk → **identity**. Routes, subnets → **network** |
| 7 | You answer ransomware with a detection tool | **Recovery plan and privileged access** come first |
| 8 | You mix up look-alike products | Learn the **one deciding word** per pair: [[CertCrush Cheat Sheet]] |
| 9 | You move or replace what the story says stays | **Extend** to it: [[Azure Arc]], multicloud connectors |
| 10 | You plan around exam numbers from a forum | Use only the official study guide |

---

## Small Sentences That Decide

| Hidden in the story | It removes |
| --- | --- |
| "The team has four people" | Anything custom, or that raises many alerts |
| "No new licences this year" | Every Premium or E5 upgrade |
| "The merger closes in eight weeks" | Merging directories first |
| "The line can't stop" | Agents, scans, reboots |
| "The old directory stays for two years" | Any migration |
| "Workers can't carry phones" | Authenticator app → use a **FIDO2 security key** |

---

## How to Practise

1. Cover the options. **Write your own one-sentence answer**, then look.
2. Write **one line of reason** for every answer, including the right ones. "It felt like Microsoft" means you were lucky.
3. Note the **rule number** that decided it.

Use [[MCQ Practice]] and the cases, and log misses in the [[Study Plan]].

---

## Exam Tips

- Two options use the same product → look for the one word that differs: **permanent** or **eligible**, **subscription** or **management group**.
- An option that only writes a standard or trains people is almost never the answer to "ensure".
- An option can be **impossible**, not just worse: you can't install an agent on a PaaS host. See [[CertCrush Domain 3 - Infrastructure]].

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Strongest vs. best** | Best = strongest that fits cost, staff, time and law |
| **Guidance vs. tool** | "Which **guidance**" → a framework ([[Microsoft Cloud Security Benchmark (MCSB)\|MCSB]]). "Which **service** measures it" → Defender for Cloud |
| **Report vs. enforce** | Defender for Cloud shows it. Azure Policy stops it |

---

## Related

- [[CertCrush Course]]
- [[CertCrush Ten Rules - Worked Examples]] — each rule with an example, and a full walk-through
- [[CertCrush Ten Traps - Worked Examples]] — each trap with four options explained
- [[CertCrush Cheat Sheet]]
- [[Case Studies]]
- [[Order Questions Cheat Sheet]]
- [[Architecture Decisions]]
- [[Zero Trust]]

## References

- [CertCrush: 10 case study traps](https://www.youtube.com/watch?v=QphWoHyxTbU&t=29819s) and [10 design rules](https://www.youtube.com/watch?v=QphWoHyxTbU&t=30952s): YouTube
- [SC-100 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-100): Microsoft Learn
