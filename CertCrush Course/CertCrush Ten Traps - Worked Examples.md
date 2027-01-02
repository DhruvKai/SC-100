---
tags:
  - sc100
type: concept
aliases:
  - Ten traps in full
---

# CertCrush Ten Traps - Worked Examples

> [!IMPORTANT]
> - **Every trap drops one of two things:** the business limit or the technical fit. Hold both.
> - **Read in this order:** requirements → question → only the part of the story the question touches.
> - **When three options work, rank them:** cost → how much breaks if it fails → who has to run it.
> - **Look-alike products:** learn the **one deciding word**, not the feature list.
> - **Exam trap:** removing only the options that "wouldn't work". Usually three of them work, so you end up picking your favourite product.

## Purpose

The ten traps from [[Answering Design Questions]], each with a full example. The traps are **course advice**. The examples are original, written for this vault, and aren't exam questions.

**How to use it:** read the story, choose an option, then read the table.

---

## Trap 1: You Answer as an Engineer

**What happens:** you pick the control you already know how to build. It works, so it feels right. But the point goes to the design that fits the requirement, the time limit and who owns it.

**Story:** A design agency needs one internal web app for a six-month project. Access must end when the project ends.

| Option | Verdict | Why |
| --- | --- | --- |
| Site-to-site VPN to the agency | ❌ | Opens a **network**, not one app. It has no end date |
| Member accounts for the agency's staff | ❌ | They look like employees, and someone must remember to delete them |
| IP allow list on the app's firewall | ❌ | Trusts a **place**, not a person. Anyone in that office gets in |
| **Guest accounts + access package with an end date** | ✅ | One app, named people, an approver, and access that **ends by itself** |

**What to do:** before you look at the options, write the result in one sentence with **no product name**. "Named people from a supplier reach one app, and lose it when the project ends." Now the options sort themselves.

→ [[Entitlement Management]], [[External Identities (B2B and B2C)]]

---

## Trap 2: You Read the Story First

**What happens:** the story has history, a merger and a CISO with opinions. You start designing in your head, then bend the requirements to fit your design. It's like finding the shopping list after you filled the trolley.

**Reading order:**

1. **Requirements and limits** (usually bullets)
2. **The question**
3. **Only the paragraphs** the question touches

**One quiet sentence can decide three questions:**

| Sentence | What it removes |
| --- | --- |
| "Finance was acquired last year and still runs its own directory" | Any answer that assumes one directory |
| "No new licences this financial year" | Any answer that needs an upgrade |
| "Operations has four people" | A custom detection library that somebody must maintain |
| "Customer data must stay in the country" | Storage, backups or logs in another region |

**What to do:** mark every limit on the first read, and write next to it **what it removes**. A limit you marked but didn't use means you should look again.

→ [[Case Studies]]

---

## Trap 3: You Only Remove What "Wouldn't Work"

**What happens:** you remove one impossible option. Three are left, all of them work, and you guess.

**What to do:** ask three questions about the ones that are left.

| Ask | Loser | Winner |
| --- | --- | --- |
| **Cost:** does it need something they haven't bought? | Premium plan for everything | Premium plan only where there's something worth stealing |
| **Blast radius:** if this fails or is set up wrong, how much is at risk? | Permanent admin role | **Eligible** role, active for two hours |
| **Work:** who runs it on a bad day? | Custom connector | Built-in connector |

**Story:** 300 storage accounts. Only 12 hold customer files. The company wants malware scanning on uploaded files and watches its costs.

| Option | Verdict | Why |
| --- | --- | --- |
| Storage plan with malware scanning on all 300 | ❌ | Works, but pays for 288 accounts that don't need it |
| A function that sends each file to an antivirus VM | ❌ | Works, but the team must patch and watch it forever |
| Defender for Endpoint on the admins' laptops | ❌ | Doesn't scan uploads in storage |
| **Defender for Storage with malware scanning on the 12** | ✅ | Meets the need, costs least, nothing to run |

→ [[Azure Storage Security]]

---

## Trap 4: You Pick the Strongest Control

**What happens:** you're trained to choose the safer option. Then the question sets a limit, and the safest option breaks it. A design nobody can deliver is **wrong**, not brave.

**Story:** Warehouse workers share tablets and aren't allowed to carry phones. Sign-in must resist phishing.

| Option | Verdict | Why |
| --- | --- | --- |
| Passkey in Microsoft Authenticator | ❌ | Strong, but it needs a phone |
| SMS code | ❌ | Needs a phone, and it can be phished |
| Windows Hello for Business on each tablet | ❌ | Each person must set it up again on every tablet. Bad fit for shared devices |
| **FIDO2 security key** | ✅ | Resists phishing, needs no phone, and works on shared devices |

**Two more limits that beat a stronger control:**

- **"The application can't be changed or patched"** → nothing that needs an agent on that machine. Put protection **around** it.
- **"The merger closes in eight weeks"** → no design whose first step is a year of merging directories.

**What to do:** when you have a winner, read the limits **once more** and ask "could they really deliver this?" If the story has **no** limit, the stronger control is fine.

→ [[Authentication Methods and Strengths]]

---

## Trap 5: You Build Something Custom

**What happens:** a custom answer has more parts, so it looks more complete. But somebody must own, watch and patch each part.

| Custom answer | Built-in answer | Why built-in wins |
| --- | --- | --- |
| Script that forwards logs | **Data connector** in [[Microsoft Sentinel]] | No code to maintain when the source changes |
| Scheduled job that changes a password | **Managed identity** | No password for you to change at all |
| Spreadsheet of compliance results | **Regulatory standard** in [[Microsoft Defender for Cloud]] | Always up to date, and an auditor accepts it |

**What to do:** two options meet the need? **Count the things a person must keep running.** Fewer wins.

> [!TIP]
> **The other side:** don't assume they own the built-in feature. If it needs a licence the story rules out, it loses, even though it exists.

---

## Trap 6: You See "VPN" and Think Network

**What happens:** the story complains about the VPN, so you choose a better network. But a network control can't decide about a **person, a device or a risk**.

**Story:** 2,000 people work from home and use one internal finance app. The VPN is slow, and it gives each of them the whole network.

| Option | Verdict | Why |
| --- | --- | --- |
| A bigger VPN gateway | ❌ | Faster, but still gives the whole network |
| ExpressRoute | ❌ | Connects **offices**, not people at home |
| Publish the app on the internet with an IP allow list | ❌ | Home addresses change, and the app is now exposed |
| **Entra Private Access + Conditional Access** | ✅ | One app per person, checked by user, device and risk |

**Listen to the words:**

| Words in the requirement | Answer family |
| --- | --- |
| Person, role, device, risk, session | **Identity** |
| Route, address, segment, inspect, traffic between servers | **Network** |

Most stories have both. Ask which one **the requirement** is about, not the background.

→ [[Global Secure Access]], [[Conditional Access]]

---

## Trap 7: You Answer Ransomware with Detection

**What happens:** ransomware sounds like malware, so you buy a better sensor. But the attacker **already has an admin account** and can delete the backups. A new alarm doesn't help when the key is still under the mat.

**Story:** File servers were encrypted. The attacker used a domain admin account and deleted the backups. What should the company do **first** so it can recover next time?

| Option | Verdict | Why |
| --- | --- | --- |
| EDR on every server | ❌ | Good, but later. It doesn't bring data back |
| Back up every hour instead of every day | ❌ | The same admin can delete 24 copies as easily as one |
| A second region for the backups | ❌ | Still deletable by the same account |
| **Locked immutable vault, run by a separate identity** | ✅ | The stolen account can't remove the copies |

**The verb changes the answer:**

| Verb | Answer |
| --- | --- |
| **Recover**, reduce the impact | Immutable backup, tested restore |
| **Limit** the damage | Privileged access: [[PIM]], admin workstations |
| **Prevent** getting in | MFA, patching, closing open ports |
| **Detect** earlier | Defender XDR, Sentinel |

> [!WARNING]
> Here the video says privileged access comes first and recovery second. In its design rules it says to protect recovery before anything else. **Learn Microsoft's order: recovery plan → limit the damage → make it hard to get in.**

→ [[CertCrush Ransomware and Backup]], [[Ransomware Resiliency and BCDR]]

---

## Trap 8: You Mix Up Look-Alikes

| Pair | Deciding words |
| --- | --- |
| **Sentinel vs. Defender XDR** | Other vendors, long retention, custom links between sources → **Sentinel**. Response across Microsoft products → **Defender XDR** |
| **Microsoft Secure Score vs. Defender for Cloud secure score** | Mailboxes, MFA, sharing → **Microsoft**. Storage, VMs, Kubernetes → **Defender for Cloud** |
| **Entra Internet Access vs. Private Access** | Going **out** to websites and SaaS → **Internet**. Reaching **your own** apps → **Private** |
| **PIM vs. Entitlement Management** | **Admin role** for a short time → **PIM**. **Normal access** in a package, with approval and an end date → **Entitlement Management** |

**Story:** The SOC wants one incident view for Defender for Endpoint, Defender for Office 365 and Entra ID. There are no other log sources. Logs are kept for 30 days.

- You see "logs" and "SOC" and want to choose Sentinel. **Stop.**
- No other vendor and no long retention → **[[Microsoft Defender XDR]]**.
- Now add "and our firewalls from another vendor, kept for two years" → **[[Microsoft Sentinel]]**.

**What to do:** read to the **end** of the sentence before you choose. Both halves of a pair usually appear in the options.

→ More pairs: [[CertCrush Cheat Sheet]], [[Secure Score Cheat Sheet]]

---

## Trap 9: You Replace What Was Staying

**What happens:** you design for an empty tenant. Nobody has one. The story said the datacentre stays, and your answer quietly moved it.

**Story:** 200 servers stay in the company's datacentre for three years. Some workloads run in AWS. Security wants one set of rules and one posture view.

| Option | Verdict | Why |
| --- | --- | --- |
| Move the servers to Azure | ❌ | The story says they stay |
| Separate tools for each place | ❌ | They asked for **one** view |
| A script that reads AWS settings each night | ❌ | Custom, and a day late |
| **[[Azure Arc]] for the servers + the AWS connector in Defender for Cloud** | ✅ | Rules and posture reach the servers **where they are** |

**What to do:** "Hybrid" and "multicloud" mean **extend**, not **move**. And if they already own something that does the job, it beats buying something new.

→ [[Azure Arc]], [[Security Posture Assessments]]

---

## Trap 10: You Plan Around Forum Numbers

**What happens:** someone online says "two case studies, 90 seconds a question". You train for that, the exam is different, and you lose the first ten minutes adjusting.

- **A score of 700 is scaled.** It doesn't mean 70% correct.
- Use Microsoft's own pages for the time, format and retake rules.
- Train the **shape**: read the limits first, then choose between answers that all work.

This is the only trap that happens **weeks before** the exam.

→ [[Study Plan]]

---

## Spot the Trap

Which trap is each person falling into?

1. "Option B is the most secure, so B."
2. "I've set up that VPN many times. It works."
3. "We can write a small script for that."
4. "Two of these would fail, so it's one of the other two. I like Sentinel."
5. "First, move everything to Azure."

<details>
<summary><b>Show answers</b></summary>

1. **Trap 4.** Is there a limit in the story that B breaks?
2. **Trap 1.** You know how to build it. Does it meet the requirement?
3. **Trap 5.** Who looks after the script next year?
4. **Trap 3.** Rank by cost, blast radius and work.
5. **Trap 9.** Did the story say something stays?

</details>

---

## Related

- [[CertCrush Ten Rules - Worked Examples]] — the same ideas as rules you can apply
- [[Answering Design Questions]] — the short version
- [[CertCrush Cheat Sheet]]
- [[CertCrush Course]]
- [[MCQ Practice]]
- [[Case Studies]]

## References

- [CertCrush: 10 case study traps](https://www.youtube.com/watch?v=QphWoHyxTbU&t=29819s): YouTube
- [Exam scoring](https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports): Microsoft Learn
- [Protect your organization against ransomware](https://learn.microsoft.com/en-us/security/ransomware/protect-against-ransomware): Microsoft Learn
