---
tags:
  - sc100
type: concept
domain:
  - infrastructure
---

# CertCrush Infrastructure 1 - Posture and Attack Paths

> [!IMPORTANT]
> - **Read the verb first.** Assess, measure, report → **posture**. Detect, alert, respond → **workload plan**.
> - **Defender for Cloud is three things:** free posture, paid posture (**Defender CSPM**), and paid workload plans.
> - **Connector = the cloud account. Arc = inside the machine.** You often need both.
> - **Fix the choke point**, not the longest list. One fix can close many attack paths.
> - **Exam trap:** "Fix all high findings first". A **medium** on the way to the customer data beats nine **highs** in a test network.

## Purpose

The video's two lessons on posture and workload protection in full: what to buy, what to fix first, and how to cover Azure, AWS and a server room with one view.

---

## Condition or Event?

| | **Posture (CSPM)** | **Workload protection** |
| --- | --- | --- |
| Asks | What is **weak**? | What is happening **now**? |
| Example | Storage is open to the internet | Someone downloads the whole container at 3 a.m. |
| Example | A disk isn't encrypted | A server starts a strange process |
| Like | A building survey | A burglar alarm |
| Cost | Basic part is free | Paid for each resource |

**The verbs:** *assess, evaluate, identify, report, measure, prove* → posture. *Detect, alert, investigate, contain* → workload plan or SOC.

**Free posture can never answer "detect".** It reads settings. It doesn't watch behaviour.

---

## Three Things Under One Name

| Part | Question it answers | Words in the question |
| --- | --- | --- |
| **Foundational CSPM** (free) | Are we set up well? | "Find misconfigurations", "no budget" |
| **Defender CSPM** (paid) | Which weakness leads to something **valuable**? | "Prioritize", "attack path", "critical assets", CIEM |
| **Workload plans** (paid) | Is something **bad** happening? | "Detect", "alert", "at runtime" |

- **Don't buy too much.** "How badly is Azure set up? There's no money." → Turn on Defender for Cloud and read the free recommendations.
- **The free inventory comes first.** You can't protect what you don't know you have.
- **Governance rules** (an owner and a due date for each recommendation) need **Defender CSPM**. The video doesn't say that.

---

## The Benchmark and the Score

**Hook:** MCRA is the architect's **drawing**. MCSB is the **building code**. Defender for Cloud is the **inspector**.

- **[[Microsoft Cloud Security Benchmark (MCSB)|MCSB]]** is the default standard. "Measure us against Microsoft's recommendations" → Defender for Cloud.
- It's built from Azure Policy. So a recommendation that keeps coming back can often become a **Deny** policy.
- Need PCI DSS or ISO 27001? **Add** that standard. It sits next to MCSB and doesn't replace it.
- **A green dashboard isn't a certificate.** It shows technical settings only.

**How the classic score counts**

- Points belong to a **control**, which is a group of recommendations. Close a whole control to get all its points.
- So a good plan says "**close this control**", not "fix some findings".

**Which Secure Score?**

| Words in the question | Score |
| --- | --- |
| Mailboxes, SharePoint sharing, MFA for users, laptops | **Microsoft Secure Score** |
| VMs, storage, SQL, Key Vault, subscriptions, AWS | **Defender for Cloud** secure score |

There's also a newer, **risk-based Cloud Secure Score** in the Defender portal. It uses different maths, so the numbers don't match. → [[Secure Score Cheat Sheet]]

> [!WARNING]
> **A high score isn't low risk.** One VM with an open admin port and a domain admin signed in is worse than 40 small open recommendations.

---

## Example: Stuck at 58%

**Story:** A retailer's secure score has been 58% for a year. The team fixes things every week, and it doesn't move. What should the architect do?

| Option | Verdict | Why |
| --- | --- | --- |
| Give everyone a target of 80% | ❌ | Chases the number, not the cause |
| Fix the easiest recommendations first | ❌ | That's what they already do |
| Exempt the recommendations that fail most | ❌ | Hides the problem |
| **Find the heaviest controls, see where they fail, and fix it there with policy** | ✅ | Goes after the cause |

**What the good answer looks like, step by step:**

1. **Which controls** cost the most points? Here it's MFA and open network access.
2. **Where** do they fail? All in the same 12 old subscriptions, owned by one department.
3. **Move** those subscriptions under a management group with the right policies. New resources are now born correct.
4. **Give an owner** and a due date.
5. **Exempt** the three old systems that really can't change, with a reason and an end date.

The score rises by itself. **Hook: control → place → policy → owner → exemption.**

---

## One View of Azure, AWS and the Server Room

**Story:** You take over a few hundred Azure resources, 20 servers in the office and an AWS account that marketing opened years ago. The board asks, "How secure are we?"

| # | Step | Why |
| --- | --- | --- |
| 1 | Turn on Defender for Cloud for Azure | Free, and it starts the inventory |
| 2 | **AWS connector**, at the **management account** | New AWS accounts join by themselves |
| 3 | **[[Azure Arc]]** on the 20 servers | They have no cloud to connect to |
| 4 | Keep MCSB. Add another standard only if a regulator asks | One measure for everything |
| 5 | Owners for the top controls, policy for what repeats | Otherwise nobody reads it |

(The order is course advice.)

**Connector or Arc?**

| | **Cloud connector** | **Azure Arc** |
| --- | --- | --- |
| Reaches | AWS or Google Cloud **account settings** | **Inside** one server or cluster, anywhere |
| Agent | Not for posture | Yes, on each machine |
| Gives you | Posture, inventory, one list | Azure Policy, Update Manager, Defender plans, roles and tags |
| Doesn't | See your server room | **Move** the server to Azure, or take over your duty to run it |

"**Future** AWS accounts must be covered" → connect at the **management account**, not one by one. It's the AWS version of assigning a policy at the management group.

---

## Which Plans to Buy

**Find the noun, then name the plan:**

| The question mentions | Plan |
| --- | --- |
| VM, server, also on-premises through Arc | **Servers** |
| Files uploaded by customers, storage account | **[[Azure Storage Security\|Storage]]** |
| Azure SQL, SQL Server on a VM | **SQL** |
| PostgreSQL, MySQL | **Open-source databases**, not SQL |
| Cosmos DB | **Cosmos DB** |
| Kubernetes, container images | **Containers** |
| Secrets, certificates read by a new identity | **Key Vault** |
| A hosted web app | **App Service** |
| APIs published in API Management | **[[Defender for APIs\|APIs]]** |
| Strange deployments or role changes | **Resource Manager** |
| Generative AI apps | **AI services** |

The wrong option is usually the **neighbour**. → [[Defender Cheat Sheet]]

**Story:** A logistics company has 60 VMs, one Azure SQL database with contracts, a storage account where truck drivers upload photos, and a small internal Kubernetes cluster. Three security people, and a tight budget.

| Plan | Buy? | Why |
| --- | --- | --- |
| **Servers** | ✅ | 60 machines need EDR |
| **SQL** | ✅ | The contracts are the most valuable thing they have |
| **Storage** | ✅ | Strangers upload files |
| **Resource Manager** | ✅ | Cheap, and it sees attacks on the management layer |
| **Containers** | ⏳ Later | Small, internal, no valuable data |

**"Turn on everything" loses twice:** it costs more, and three people can't read all the alerts. A good answer gives a reason for each **yes** and each **not yet**.

**Alerts need a place to go.** They reach Defender XDR, and Sentinel if you have it. Say who reads them.

---

## Attack Paths and Choke Points

A list says "40 windows are unlocked". A map says "3 of them lead to the safe".

```mermaid
flowchart LR
    A["VM with<br/>public IP,<br/>RDP open"] --> B["Known<br/>flaw"] --> C["VM's managed<br/>identity"] --> D["Contributor on<br/>the subscription"] --> E["Storage with<br/>database exports"]
```

**Which fix is best?**

| Fix | What it closes |
| --- | --- |
| Patch the VM | This flaw, until the next one |
| Close the public port | This way in |
| **Cut the identity's role** to one resource | This path **and every other path** through that identity ✅ |

- **Choke point** = something many paths go through: an identity with too many rights, a shared jump server, a flat network.
- **A choke point on several paths beats a "high" on none.**
- All three fixes are good. The question is which comes **first**.

> [!WARNING]
> The video says this Contributor could also give out roles. **It can't.** Contributor manages resources but **can't assign roles**. That needs Owner, User Access Administrator or Role Based Access Control Administrator. It can still read the storage data, often through the **account keys**.

**First decide what's critical.** Without a list of critical assets, "the path to something valuable" means nothing. The business makes that list, and it's the same list you need for [[CertCrush Ransomware and Backup|ransomware]].

---

## Things You Don't Know You Own

**[[External Attack Surface Management (EASM)|Defender EASM]]** looks from the outside, like a stranger photographing your building. It starts from your domains and names, and finds forgotten sites, expired certificates and open admin pages.

| | **Defender for Cloud** | **Defender EASM** |
| --- | --- | --- |
| Question | Is what we **know** set up well? | What do we own that we **don't know about**? |
| Words | Our subscriptions | Merger, shadow IT, "the attacker's view" |

**Its results are candidates.** Some aren't yours. Say who sorts them and what happens next (course advice):

- **Ours, with a weakness** → the normal fixing process
- **Being attacked now** → the SOC
- **Ours, and nobody wants it** → switch it off. That's a decision for the person who pays for it

**Removing beats guarding.** A guarded thing costs money every year. A removed thing never does again. Close the port, delete the old subscription, block the old sign-in method.

---

## From 1,400 Findings to a Plan

**Story:** 1,400 open recommendations, 90 of them high. The team can fix 15 a month.

"Fix all high ones first" takes six months and ignores where they lead. Instead:

1. **Find** everything, from inside and outside
2. **Connect** it into paths
3. **Rank** by the way to critical assets
4. **Remove** what you can, and protect the rest with plans you can explain
5. **Show four initiatives, not 1,400 findings.** Each has an owner, a number today and a target

**Hook:** *"Find, connect, rank, remove, report."* A list is a complaint. An initiative is a plan somebody can pay for. → [[Microsoft Security Exposure Management]]

---

## Test Yourself

1. "Report which storage accounts allow public access." No budget. Which part?
2. "Alert when a new identity reads many secrets." Which plan?
3. 30 AWS accounts today, more every month. How do you connect them?
4. Nine highs in a test network, one medium on the jump server that admins use for production. Which first?
5. After buying a company, nobody knows its websites. Which product?

<details>
<summary><b>Show answers</b></summary>

1. **Foundational CSPM**, free.
2. **Defender for Key Vault.**
3. The connector at the AWS **management account**.
4. **The jump server.** It's a choke point.
5. **Defender EASM.**

</details>

---

## Related

- [[CertCrush Domain 3 - Infrastructure]] — the short version
- [[CertCrush Infrastructure 2 - Servers and Endpoints]]
- [[CSPM and CWPP]]
- [[Cloud Workload Protection (CWPP)]]
- [[Security Posture Assessments]]
- [[Microsoft Defender for Cloud]]
- [[Secure Score Mechanics]]
- [[CertCrush Course]]

## References

- [CertCrush: posture](https://www.youtube.com/watch?v=QphWoHyxTbU&t=14623s) and [attack paths](https://www.youtube.com/watch?v=QphWoHyxTbU&t=15945s): YouTube
- [Cloud security posture management](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management): Microsoft Learn
- [Governance rules](https://learn.microsoft.com/en-us/azure/defender-for-cloud/governance-rules): Microsoft Learn
- [Secure score](https://learn.microsoft.com/en-us/azure/defender-for-cloud/secure-score-security-controls): Microsoft Learn
- [Connect AWS accounts](https://learn.microsoft.com/en-us/azure/defender-for-cloud/quickstart-onboard-aws): Microsoft Learn
- [Privileged built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged): Microsoft Learn
