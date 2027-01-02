---
tags:
  - sc100
type: cheat-sheet
aliases:
  - CertCrush one-pager
---

# CertCrush Cheat Sheet

> [!IMPORTANT]
> - **Restate → strike → check → compare → confirm.** Five steps for every question.
> - **Less standing access wins**, then managed, then identity before network.
> - **A limit in the story beats every rule.**
> - **Clue → answer** is the table to learn. Cover the right side and test yourself.
> - **Exam trap:** the ransomware order is **recovery plan → limit damage → harden entry**. The video teaches it wrong.

One page from the [CertCrush video](https://www.youtube.com/watch?v=QphWoHyxTbU). The reasons are in [[CertCrush Course]].

---

## 1. Choose Between Two Good Answers

| Ask | Winner |
| --- | --- |
| Which leaves **less permanent access**? | Eligible, time-limited, narrow |
| Who **runs** it? | Microsoft, unless law or a contract says no |
| Is it **built in**? | Built-in over custom |
| Does it **enforce** or only describe? | Enforce |
| Is it about a **person** or a **route**? | Person → identity. Route → network |
| Does it break a **limit** in the story? | Cross it out, even if it's stronger |

→ [[Answering Design Questions]]

---

## 2. The Verb Decides

| Verb | Answer |
| --- | --- |
| Prevent, enforce, fix settings | [[Azure Policy]] |
| Report, show, measure | Defender for Cloud **regulatory compliance** |
| Assess, find weak settings | **Posture** (CSPM) |
| Detect, alert | **Workload plan**, [[Microsoft Defender XDR\|XDR]], [[Microsoft Sentinel\|Sentinel]] |
| Prove who opened it | [[Purview Audit]] |
| Control or revoke the key | **CMK** |

---

## 3. Clue → Answer

| Clue | Answer |
| --- | --- |
| **Identity** | |
| Same local admin password everywhere | [[Windows LAPS]] |
| Cut access **right now** | [[Continuous Access Evaluation\|CAE]], not shorter tokens |
| Supplier access that must **end** | [[Entitlement Management]] |
| Admin rights **only when needed** | [[PIM]] |
| Password in a config file | [[Managed Identities\|Managed identity]] |
| GitHub deploys to Azure, no secret | [[Workload Identity Federation\|Federated credential]] |
| An **AI agent** needs access | Entra Agent ID + Conditional Access |
| Sign-in must work when on-premises is down | **Password hash sync** |
| **Infrastructure** | |
| **Future** subscriptions too | Policy at the **management group** |
| Servers on-premises or in another cloud | [[Azure Arc]] |
| Contractor needs **one** private app | Entra **Private** Access |
| Branches send web traffic through head office | Entra **Internet** Access |
| Internet-facing things nobody knew about | [[External Attack Surface Management (EASM)\|EASM]] + an owner |
| **Which do we fix first?** | Attack path, **choke point** |
| Factory, can't install or stop anything | **Defender for IoT**, passive |
| Personal phones | Intune **app protection** |
| **Applications and data** | |
| Customers upload files | Defender for Storage **malware scanning** |
| Unknown SaaS apps | Defender for Cloud Apps: **discover, then** approve or block |
| Copilot shows too much | **Permissions** first, then labels |
| We hold the key | **CMK** |
| A **second** layer of encryption | **Infrastructure encryption**, at creation |
| Even the DBA can't read it | **Always Encrypted** |
| Known flaw, can't patch yet | WAF in **prevention** mode + a fix date |
| **Operations** | |
| Non-Microsoft logs, years of retention | [[Microsoft Sentinel]] |
| Provider must not read our data | Keys and [[Customer Lockbox]], **not** region policy |

---

## 4. Pairs People Mix Up

| This | That | Deciding word |
| --- | --- | --- |
| **XDR** | **Sentinel** | Microsoft only / everything |
| **PIM** | **Entitlement management** | Admin **role** / **package** of access |
| **Private Access** | **Internet Access** | Your app / the web |
| **Azure Firewall** | **Internet Access** | **Servers** going out / **users** going out |
| **Application Gateway WAF** | **Front Door WAF** | Regional / global |
| **Cross-tenant access settings** | **Universal tenant restrictions** | Who you work with / where your users sign in |
| **Defender for Endpoint** | **Defender for Servers** | The product / the Azure **plan** that includes it |
| **Purview** | **Defender for Cloud Apps** | The data / the app |
| **Sensitivity label** | **Retention label** | How secret / how long |
| **Residency** | **Sovereignty** | Where / whose law and keys |
| **RPO** | **RTO** | Data you lose / time you're down |
| **Rate limit** | **Quota** | Short burst / total |
| **MCSB** | **MCRA** | Measure / build |
| **CAF** | **WAF framework** | Whole organization / one workload |

---

## 5. Orders

| Task | Order | Source |
| --- | --- | --- |
| **Ransomware** | Recovery plan → limit damage → harden entry | Microsoft |
| **Policy rollout** | Audit → fix → deny | Microsoft |
| **Copilot** | Find → fix → fence → label → limit (DLP) → launch | Course, fits Microsoft's plan |
| **Restore after an attack** | Take back admin accounts → restore data | Course |
| **Retire an app** | Keys → data → door → badge → sign (DNS) → tell | Course |
| **Retire an IoT device** | Revoke identity → wipe keys → throw away | Course |
| **Fix data risk** | Public access → standing access → detection → encryption | Course |
| **OT** | List passively → separate → control vendors → watch | Course |

→ [[Order Questions Cheat Sheet]]

---

## 6. Ten Traps

1. Answering as an **engineer**, not an architect
2. Reading the **story first**
3. Asking "does it work?" instead of "does it fit?"
4. **Maximum security** when they asked for little disruption
5. **Custom** when built-in exists
6. **Network** answer to an identity question
7. **Detection** answer to a ransomware question
8. Mixing up **look-alike** products
9. **Replacing** what the story keeps
10. Studying **numbers from forums**

---

## 7. Don't Repeat the Video's Mistakes

| Wrong | Right |
| --- | --- |
| Ransomware starts with privileged access | Starts with the **recovery plan** |
| Entra Permissions Management | **Retired** → Defender CSPM (CIEM) |
| Mail access needs the higher audit tier | In **Audit (Standard)** |
| System-assigned identity is the default | **User-assigned** fits more cases |

---

## Ten-Minute Review

1. Say the **five steps** aloud.
2. Cover section 3 and answer from the clue.
3. Say the **deciding word** for each pair in section 4.
4. Write the ransomware and Copilot orders from memory.

---

## Related

- [[CertCrush Course]]
- [[Answering Design Questions]]
- [[CertCrush Domain 1 - Best Practices]]
- [[CertCrush Domain 2 - Operations, Identity and Compliance]]
- [[CertCrush Domain 3 - Infrastructure]]
- [[CertCrush Domain 4 - Applications and Data]]
- [[YT Cheat Sheet]]
- In full: [[CertCrush Ransomware and Backup]] · [[CertCrush Infrastructure 1 - Posture and Attack Paths]] · [[CertCrush Infrastructure 2 - Servers and Endpoints]] · [[CertCrush Infrastructure 3 - Factories and IoT]] · [[CertCrush Infrastructure 4 - Service Models, Containers and AI]] · [[CertCrush Infrastructure 5 - Network Review]] · [[CertCrush Ten Traps - Worked Examples]] · [[CertCrush Ten Rules - Worked Examples]]

## References

- [SC-100 Full Course](https://www.youtube.com/watch?v=QphWoHyxTbU): CertCrush, YouTube
- Microsoft Learn sources are listed in each linked note
