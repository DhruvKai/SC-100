---
tags:
  - sc100
type: cheat-sheet
aliases:
  - Order Questions
  - Build List Questions
  - Sequence Questions
---

# Order Questions Cheat Sheet

> [!IMPORTANT]
> - **Name the list first.** Almost every order question is a numbered list from one Microsoft Learn page. Work out which page, and the order follows.
> - **Throw out the extras next.** "Four actions, seven options" means three options are fakes.
> - **Then place the first and the last.** The middle usually has only one way left to fit.
> - **Ransomware has six different lists.** The verb in the question tells you which one.
> - **Exam trap:** anything that **can't be undone** comes **last**. Enable and test an immutable vault first, lock it at the end.

## Purpose

How to answer "which actions should you perform **in sequence**" questions (Microsoft calls the type **Build list**), and the lists worth memorizing.

---

## The Method: Five Steps

| Step | Do this | Example |
| --- | --- | --- |
| **1. Count** | Options minus answers = number of fakes | 7 options, 4 answers → **3 fakes** |
| **2. Name the list** | Find the noun that names the process, then use the [[#Which List Is It?]] table | "systemic identity compromise" → a 4-step list |
| **3. Remove the fakes** | Use [[#How to Spot the Fakes]] | "without third-party support" removes the support ticket |
| **4. Place first and last** | First = prepare, assess or open the page. Last = monitor, improve or switch back on | Secure communications first, regain control last |
| **5. Chain the middle** | For each pair ask: **can B happen if A hasn't?** | You can't require a compliant device before devices are enrolled |

Then read it back as a story. If a step sounds odd, check it against [[#Orders That Feel Wrong]] before you change it.

**Never leave it blank.** Microsoft doesn't deduct points for wrong answers.

---

## How to Spot the Fakes

| Type of fake | Example | Why it's out |
| --- | --- | --- |
| **Breaks a constraint** | "Log a support ticket" when the question says no outside help | One phrase in the question exists to remove it |
| **Old or on-premises tool** | [[Microsoft Configuration Manager]] when the question says cloud-native only | [[Intune]] is the native one |
| **Real tool, wrong place** | [[Azure Policy]] in a Microsoft 365 question | Azure Policy governs **Azure resources** |
| **Too small** | "Scan for malicious files" next to "Investigate your environment" | The real steps are **phases**. A single task sits inside one of them |
| **Good idea, wrong list** | [[PIM]] or RBAC in the Microsoft 365 Zero Trust list | Right for admins, but not a step on that page |
| **Dead-end click** | "Open the Overview page", "Select Take action" | You can't reach the goal from there |

> [!TIP]
> **Two options that look like twins are usually both correct.** "**Configure** identity and device access" and "**Add** identity and device access" are steps 1 and 3. Something has to happen between them.

---

## When You Don't Know the List

Fall back on these rules. They cover most lists on this page.

| Situation | Order |
| --- | --- |
| **Incident** | Talk safely → assess → contain → investigate → clean → restore → learn |
| **Restore** | Check the backup → clean the device → restore → reconnect |
| **Protection program** | Prepare to recover → limit the damage → prevent |
| **Data** | Know → label and protect → prevent loss → govern |
| **Framework** | Strategy → plan → ready → adopt → govern → manage |
| **New policy** | Create → test or report-only → pilot → enforce → monitor |
| **Using your own key** | Vault → key → identity and permission → switch encryption to the key |
| **Something that can't be undone** (lock, purge protection) | Create → enable → test → **lock last** |
| **Turn on a feature** | Licence or plan → connect the resource → configure → assign → verify |
| **Portal clicks** | Open the page → select the item → open its details → act |

---

## Which List Is It?

| If the question says… | Use |
| --- | --- |
| "**Protect against** ransomware", "ransomware strategy", "priorities" | [[#1. Ransomware strategy]] |
| "**Investigate** ransomware", "DART", "Microsoft Incident Response approach" | [[#2. Ransomware investigation (DART)]] |
| "**Contain**", "stop the spread" | [[#3. Ransomware containment]] |
| "**Recover files**", "OneDrive sync", "Exchange ActiveSync" | [[#4. Ransomware clean-up and file recovery]] |
| "**Which systems** first", "restore priority" | [[#5. Restore order]] |
| "**Deploy** ransomware protection for a **Microsoft 365 tenant**" | [[#6. Ransomware protection for a Microsoft 365 tenant]] |
| "Systemic identity compromise", "foothold in Entra ID", "regain control" | [[#7. Systemic identity compromise]] |
| "Deploy **Zero Trust** in **Microsoft 365**" | [[#8. Zero Trust for Microsoft 365]] |
| "Zero Trust **adoption framework**", "business scenarios" | [[#9. Framework phases]] |
| "Cloud **governance**", "governance team" | [[#9. Framework phases]] |
| "Privileged access", "rapid modernization", "admin accounts first" | [[#10. Privileged access RaMP]] |
| "Incident response **lifecycle**", "NIST" | [[#11. Incident response lifecycle]] |
| "Backups **can't be deleted**", "immutable", "lock the vault" | [[#12. Make backups undeletable]] |
| "**Second person** must approve", "Resource Guard", "multi-user authorization" | [[#13. Add a Resource Guard (MUA)]] |
| "Protect the **main branch**", "release can't be changed" | [[#14. GitHub: protect a branch or a release]] |
| "Pilot Defender XDR" | [[#Second Priority]] |
| A portal task ("open", "select") | [[#Third Priority: Portal and Setup Orders]] |

---

## First Priority: Know These Cold

The priority is a judgement, based on which topics have a numbered list on Learn and which turn up in practice questions. Microsoft doesn't publish how often a topic is asked.

### 1. Ransomware strategy

**Hook: recover → limit → prevent.** Prevention is last.

1. **Prepare** your recovery plan (backups)
2. **Limit** the scope of damage (protect privileged roles)
3. **Make it hard to get in** (remote access, email, endpoints, accounts)

→ [[Ransomware Resiliency and BCDR]]

### 2. Ransomware investigation (DART)

**Hook: how bad → which apps → kick them out.**

1. **Assess** the current situation
2. Identify the affected **line-of-business apps**
3. Determine the **compromise recovery** process

→ [[Microsoft Incident Response (DART)]]

### 3. Ransomware containment

**Hook: scope → save → stop.**

1. **Assess the scope** (which accounts, devices, apps)
2. **Preserve existing systems** (disconnect online backups, suspend accounts, isolate devices but don't turn them off)
3. **Prevent the spread** (block indicators, disable ActiveSync and OneDrive sync, patch)

### 4. Ransomware clean-up and file recovery

**Hook: check the backup, stop the sync, kill the malware, get files back, sync again.**

| Order | Microsoft 365 recovery (older page, still in practice questions) | Defender XDR playbook (current) |
| --- | --- | --- |
| 1 | **Verify your backups** | **Verify your backups** |
| 2 | **Disable** Exchange ActiveSync and OneDrive sync | Add indicators (block attacker channels) |
| 3 | **Remove the malware** | Reset compromised users |
| 4 | Recover files on a **cleaned** device | Isolate attacker control points |
| 5 | Recover OneDrive files | **Remove the malware** |
| 6 | Recover deleted email | Recover files on a **cleaned** device |
| 7 | **Re-enable** ActiveSync and OneDrive sync | Recover OneDrive files |
| 8 | — | Recover deleted email |
| 9 | — | **Re-enable** ActiveSync and OneDrive sync |

Both versions agree on what matters: **backup check first, malware out before files come back, sync on last**. In the current playbook, sync is switched off earlier, during containment.

### 5. Restore order

**Hook: "I Love My Pet Snake"** = Identity, Life, Money, Product, Security.

1. **Identity** systems (AD, Entra Connect, domain controllers)
2. **Human life** and safety
3. **Financial** systems
4. **Product or service** delivery
5. **Security**, the minimum needed to monitor

Validate the backup again before you restore. The backup list and the restore list are the same list.

### 6. Ransomware protection for a Microsoft 365 tenant

**Hook: baseline → detect → identities → devices → information.** Detection comes **before** identities.

1. Security **baselines**
2. Attack **detection and response**
3. Protect **identities**
4. Protect **devices**
5. Protect **information**

### 7. Systemic identity compromise

**Hook: talk safely → look → harden → take back.**

1. **Establish secure communications** (assume the attacker reads your mail)
2. **Investigate** your environment (and start continuous monitoring)
3. **Improve security posture**
4. **Regain / retain control**

**How to remember it:** Learn says secure communications "must be your very first step", so the attacker doesn't see you coming. Regaining control is last: it only holds once you know every way back in.

### 8. Zero Trust for Microsoft 365

**Hook: basic rules → enroll → full rules → defend → label.**

1. Identity and device access protection: **starting-point** policies
2. Manage endpoints: **enroll** devices in [[Intune]]
3. **Add** identity and device access protection: **enterprise** policies
4. Evaluate, pilot and deploy [[Microsoft Defender XDR]] (older name: Microsoft 365 Defender)
5. Protect sensitive data with [[Purview]] Information Protection

**Why identity appears twice:** starting-point policies (such as MFA) don't need enrolled devices. Enterprise policies require **compliant** devices, so enrollment sits between them.

> Learn now draws this as swim lanes, not five steps. Steps 1–3 are still an ordered list inside lane 1. Defender is lane 2 and Purview is lane 3, and Learn says you can start Purview at any time. Practice questions still use the five steps.

### 9. Framework phases

| Framework | Order |
| --- | --- |
| **[[Zero Trust]] adoption framework** | Define strategy → Plan → Ready → Adopt → Govern → Manage |
| **[[Cloud Adoption Framework (CAF)\|CAF]]** | Strategy → Plan → Ready → Adopt, with Govern, Secure and Manage alongside |
| **CAF Govern** | **Build the team → assess risks → document policies → enforce → monitor.** Steps 2–5 repeat |

> Learn's CAF overview now lists Strategy, Planning, Ready, Governance, Security and Management. **Adopt** has become separate scenarios, such as migration. Know the older seven for practice questions.

### 10. Privileged access RaMP

**Hook: spare key → no permanent admins → find them → split them → watch them.** Workstations last.

1. **Emergency access** accounts
2. Enable **[[PIM]]**
3. **Identify and categorize** privileged accounts
4. **Separate** accounts for on-premises AD admins
5. [[Microsoft Defender for Identity]]
6. Then credentials: password reset, **MFA or passwordless**, block legacy authentication, app consent, clean up risks
7. Last: **admin workstations**

→ All 11 steps: [[Rapid Modernization Plan (RaMP)]]

### 11. Incident response lifecycle

| Version | Order |
| --- | --- |
| **NIST SP 800-61**, as Learn describes it | Preparation → Detection and analysis → **Containment, eradication, recovery** → Post-incident activity |
| **Learn's SecOps guidance** | Plan → Detect and investigate → Coordinate and contain → Recover → Learn and improve |

### 12. Make backups undeletable

**Hook: vault → back up → enable → test → lock.** Lock is last, because nobody can undo it.

1. Create the **vault** and set its **redundancy**
2. Configure the backup **policy** and start protecting the workloads
3. **Enable** immutability (still reversible)
4. **Test** that backups, retention and restores work as expected
5. **Lock** it (irreversible)

Immutability can also be enabled when the vault is created. **Locking can't.** A **resource lock** isn't a step in this list. → [[Immutable Vault vs Resource Lock]]

### 13. Add a Resource Guard (MUA)

**Hook: guard → pick → Reader → switch on → borrow.** The security team goes first.

1. **Security admin** creates the **Resource Guard** (same region, different subscription or tenant)
2. Security admin **picks the operations** to protect
3. Security admin gives the backup admin **Reader** on the guard
4. **Backup admin** turns on **MUA** on the vault
5. When needed: the backup admin activates **Backup MUA Operator** through [[PIM]], and the security admin **approves**

→ [[Resource Guard]]

### 14. GitHub: protect a branch or a release

| Goal | Order | Hook |
| --- | --- | --- |
| **Protect the main branch** | Create a ruleset and target the branch → add the rules → keep the bypass list empty → set it to **Active** | Aim, rules, no exceptions, on |
| **Publish a release nobody can change** | Turn on release immutability → create a **draft** → attach the files → **publish** | Switch on, draft, attach, publish |

Files go in **before** publishing, because nothing can be added afterwards. → [[GitHub Advanced Security]]

---

## Second Priority

| Process | Order | Hook |
| --- | --- | --- |
| **Pilot [[Microsoft Defender XDR]]** | Defender for **Identity** → **Office 365** → **Endpoint** → **Cloud Apps** → practise incident response | "**I O**ften **E**at **C**ake" |
| **[[Threat Modeling]]** | (Requirements) → diagram → identify threats → mitigate → validate | Draw, break, fix, check |
| **Microsoft SDL** | Requirements → design → implementation → verification → release. Training and response support all of them | Threat modeling is in **design** |
| **DevSecOps stages** ([[DevOps Security]]) | Plan → develop → build → deploy → operate | |
| **Shadow IT** ([[SaaS Application Discovery and Control]]) | Discover → evaluate and analyze → manage apps → advanced reporting → control sanctioned apps | You can't judge an app you haven't found |
| **Information protection** ([[Purview]]) | Know your data → protect your data → prevent data loss | Know, protect, prevent |
| **[[Sensitivity Labels]]** | Create the labels → define what each does → **publish** with a label policy → users apply them | A label nobody published doesn't exist for users |
| **[[Conditional Access Design and Deployment\|Conditional Access]] rollout** | Exclude emergency accounts → **report-only** → pilot group → on for everyone | Never enforce first |
| **[[PIM]] rollout** | Discover and clean up roles → choose roles → configure settings → assign eligible → activate and approve → audit | |
| **Entra admin hardening** ([[Privileged Account Hardening]]) | Critical now → common attacks → control admin activity → keep improving | 48 hours, weeks, months, ongoing |
| **[[Microsoft Sentinel]] deployment** | Plan (workspace, connectors, roles, cost) → enable Sentinel → install content → connect data and rules → tune | No workspace, no Sentinel |
| **Cyber Kill Chain** ([[Attack Chain Models]]) | Reconnaissance → weaponization → delivery → exploitation → installation → command and control → actions on objectives | |
| **Zero Trust for Copilot** ([[AI and Copilot Security Architecture]]) | Data protection → identity and access → app protection → devices → threat protection → Teams → user permissions | **Data** first |
| **After a ransomware attack** | Lessons learned → root cause analysis → fix the original breach → update the backup strategy | |
| **Copilot rollout** ([[CertCrush Domain 4 - Applications and Data]]) | Microsoft's plan: remediate oversharing → set up guardrails → meet regulations. Course version: find oversharing → fix permissions → limit search and site access → label → DLP → pilot | "Find, fix, fence, label, limit, launch" |
| **Retire an app** ([[Full Lifecycle Application Security Strategy]], course advice) | Revoke secrets → handle the data → remove from the internet → delete the identity → clean up DNS → tell the owner | "Keys, data, door, badge, sign, tell" |
| **Retire an IoT device** ([[IoT Device Authentication and Transport Security]], course advice) | Revoke the identity → wipe the keys → throw it away | "Lock it out, wipe it, bin it" |

---

## Third Priority: Portal and Setup Orders

Don't memorize every click. Learn the **dependency** in the last column.

| Task | Order | What decides it |
| --- | --- | --- |
| **Open a threat intelligence report** ([[Defender for Cloud Threat Intelligence Reports]]) | **Security alerts** page → select an alert → select the report link in its details | Reports hang off an **alert**, not the Overview page |
| **Add a compliance standard** ([[Assigning Regulatory Compliance Standards]]) | Regulatory compliance → Manage compliance policies → select the scope → Security policies → switch the standard **On** | Scope before standard |
| **Protect on-premises servers** ([[Azure Arc]]) | Connect with **Azure Arc** → Defender for Cloud sees them → collection rules and agent target them | A server must be an Azure resource before anything can target it. Lab version: [[Lab 10 - Secure Infrastructure]] |
| **Send traffic through [[Azure Firewall]]** ([[NSG vs Azure Firewall]]) | `AzureFirewallSubnet` → deploy the firewall → route table `0.0.0.0/0` to its private IP, on the **workload** subnet → rules → test | The route needs the firewall's IP, so the firewall comes first |
| **Just-in-time VM access** | Defender for Servers **Plan 2** → enable JIT on the VM → set ports and time → user requests access | Plan first, request last |
| **Customer-managed key for Storage** ([[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]]) | Key vault with **purge protection** → key → managed identity with permission → point the storage account at the key | Permission before use |
| **Customer-managed TDE key** ([[SQL Data Protection (TDE, Ledger, TDS 8.0)]]) | Give the SQL server an identity → grant it vault access → add the key as **TDE protector** → turn on TDE | Same idea |
| **[[Microsoft 365 Customer Key]]** | Two subscriptions → vaults → keys → **Onboarding Service** → data encryption policies | Onboarding before policies |
| **[[Microsoft Purview Message Encryption]]** | Check **Azure Rights Management** is active → test the configuration → mail flow rules | No RMS, no encryption |
| **Fix existing resources with [[Azure Policy]]** | Policy with DeployIfNotExists or Modify → managed identity with roles → **remediation task** → track | Policy alone doesn't fix what already exists |
| **Private Access per app** ([[Global Secure Access]]) | Connector group → create the app → assign users → Conditional Access → enable the Private Access profile (and install the client) | The connector reaches the app |
| **[[Microsoft Entra Application Proxy]]** | Install the connector → add the app → grant consent → assign a user and test | Connector first |
| **AD forest recovery** ([[Securing Active Directory Domain Services (AD DS)]]) | Restore **one** writable domain controller per domain, **forest root first** → reconnect them → check replication → add the global catalog → redeploy the rest | Parent before child |

---

## Orders That Feel Wrong

These lose points because the correct order goes against instinct.

| Instinct says | Correct | Why |
| --- | --- | --- |
| Identity breach: throw the attacker out first | **Secure communications** first, regain control **last** | They're reading your email and will see you coming |
| Regain control, then harden | **Harden, then regain** | Otherwise they come back the same way |
| Ransomware: prevention first | Prevention is **step 3** | Assume breach. Being able to recover removes the leverage |
| Enroll devices before any policy | **Starting-point policies first** | MFA doesn't need enrolled devices |
| Restore files at once | Remove the malware **first** | Restored files get encrypted again |
| Restore the revenue system first | **Identity** first | Nobody can sign in to the revenue system without it |
| Defender rollout starts with endpoints | Starts with **Identity**. Endpoint is third | Ordered for quick value with little effort |
| Give admins secure workstations first | **Emergency accounts, then PIM.** Workstations last | Quick wins first |
| Lock the vault straight away, it's safer | Enable, test, **lock last** | A wrong retention period can never be shortened after the lock |
| The backup admin creates the Resource Guard | The **security admin** creates it first | If the backup admin owns it, one stolen account can still remove everything |
| Publish the release, then attach the files | **Attach, then publish** | Publishing is what freezes it |
| Protect identities before detection (Microsoft 365 ransomware) | **Detection is step 2**, identities step 3 | Order of the Learn solution |

---

## Three Worked Examples

Paraphrased from practice questions, to show the method.

### A. Open a threat report in Defender for Cloud (pick 3 of 5)

| Step | Result |
| --- | --- |
| Name the list | Portal clicks: page → item → details |
| Fakes | **Overview page** (doesn't lead to one alert), **Take action** button (response steps, not the report) |
| Answer | **Security alerts page → select an alert → select the report link** |

### B. Recover from a systemic identity compromise, with no third-party help (pick 4 of 7)

| Step | Result |
| --- | --- |
| Name the list | [[#7. Systemic identity compromise]] |
| Fakes | **Support ticket** (breaks the constraint), **scan for malicious files** and **isolate the bad actor** (single tasks, not phases) |
| Answer | **Secure communications → investigate → improve posture → regain / retain control** |

### C. Deploy Zero Trust in Microsoft 365, native services only (pick 5 of 9)

| Step | Result |
| --- | --- |
| Name the list | [[#8. Zero Trust for Microsoft 365]] |
| Fakes | **Configuration Manager** (not cloud-native), **Azure Policy** (Azure resources), **PIM** and **RBAC** (good practice, but not on this list) |
| Answer | **Configure identity and device access → enroll in Intune → add Zero Trust identity and device access → Microsoft 365 Defender → Purview Information Protection** |

---

## Drills

Original questions. Write the letters in order, then check [[#Drill Answers]]. Every drill has at least one fake, unless it says otherwise.

### Drill 1

**Build a ransomware strategy in Microsoft's priority order (pick 3).**

| Option | Action |
| --- | --- |
| **A** | Harden remote access and email |
| **B** | Protect privileged roles |
| **C** | Create protected, tested backups |
| **D** | Set aside money for a ransom |

### Drill 2

**Investigate ransomware using the Microsoft Incident Response approach (pick 3).**

| Option | Action |
| --- | --- |
| **A** | Restore every server from last night's backup |
| **B** | Identify the affected line-of-business apps |
| **C** | Assess the current situation |
| **D** | Determine the compromise recovery process |
| **E** | Report the attack to MSRC |

### Drill 3

**Recover user files in Microsoft 365 after ransomware (pick 5).**

| Option | Action |
| --- | --- |
| **A** | Re-enable OneDrive sync |
| **B** | Remove the malware |
| **C** | Verify the backups |
| **D** | Recover files on a cleaned device |
| **E** | Disable OneDrive sync |
| **F** | Delete the affected mailboxes |

### Drill 4

**Restore these systems in Microsoft's order (use all 5).**

| Option | Action |
| --- | --- |
| **A** | Payment database |
| **B** | Security monitoring |
| **C** | Domain controllers |
| **D** | Ambulance dispatch |
| **E** | Order shipping |

### Drill 5

**Deploy Zero Trust in Microsoft 365 (pick 5).**

| Option | Action |
| --- | --- |
| **A** | Require compliant devices |
| **B** | Enroll devices in Intune |
| **C** | Deploy sensitivity labels and DLP |
| **D** | Require MFA and block legacy authentication |
| **E** | Pilot Defender XDR |
| **F** | Configure network security groups |

### Drill 6

**Reduce risk from admin accounts with the RaMP (pick 4).**

| Option | Action |
| --- | --- |
| **A** | Deploy privileged access workstations |
| **B** | Create emergency access accounts |
| **C** | Require MFA for admins |
| **D** | Enable PIM |
| **E** | Make the SOC team permanent Global Administrators |

### Drill 7

**Set up cloud governance (pick 5).**

| Option | Action |
| --- | --- |
| **A** | Enforce the policies |
| **B** | Assess cloud risks |
| **C** | Monitor compliance |
| **D** | Build the governance team |
| **E** | Document the policies |
| **F** | Run a Well-Architected Review |

### Drill 8

**Roll out a Conditional Access policy safely (pick 4).**

| Option | Action |
| --- | --- |
| **A** | Switch the policy to On |
| **B** | Create emergency access accounts |
| **C** | Create the policy in report-only mode and exclude those accounts |
| **D** | Review the results in the sign-in logs |
| **E** | Enable security defaults |

### Drill 9

**Encrypt a storage account with your own key (pick 4). The managed identity already exists.**

| Option | Action |
| --- | --- |
| **A** | Set the storage account to use the key |
| **B** | Grant the identity access to the vault |
| **C** | Create a key vault with purge protection |
| **D** | Create the key |
| **E** | Turn on Defender for Storage |

### Drill 10

**Deal with shadow IT (pick 4).**

| Option | Action |
| --- | --- |
| **A** | Evaluate each app's risk and compliance |
| **B** | Run cloud discovery |
| **C** | Sanction or block apps |
| **D** | Connect the approved apps and control their sessions |
| **E** | Publish the apps with Application Proxy |

### Drill 11

**Add a compliance standard in Defender for Cloud (pick 4).**

| Option | Action |
| --- | --- |
| **A** | Switch the standard on |
| **B** | Open Security policies |
| **C** | Open Manage compliance policies |
| **D** | Select the subscription or management group |
| **E** | Open Recommendations |

### Drill 12

**Pilot Defender XDR in Microsoft's order (pick 4).**

| Option | Action |
| --- | --- |
| **A** | Defender for Endpoint |
| **B** | Defender for Cloud Apps |
| **C** | Defender for Identity |
| **D** | Defender for Office 365 |
| **E** | Defender for Storage |

### Drill 13

**Make sure nobody, including an Owner, can delete backups early (pick 4).**

| Option | Action |
| --- | --- |
| **A** | Lock the immutability setting |
| **B** | Create the vault and configure backups |
| **C** | Add a CanNotDelete resource lock |
| **D** | Enable immutability |
| **E** | Test retention and a restore |

### Drill 14

**Require the security team's approval for risky backup operations (pick 5).**

| Option | Action |
| --- | --- |
| **A** | Give the backup admin Reader on the Resource Guard |
| **B** | Turn on MUA on the vault |
| **C** | Create the Resource Guard in the security team's subscription |
| **D** | Select the operations to protect |
| **E** | Give the backup admin Contributor on the Resource Guard |
| **F** | Activate Backup MUA Operator through PIM, with approval |

### Drill 15

**Publish a GitHub release whose files can't be replaced (use all 4).**

| Option | Action |
| --- | --- |
| **A** | Attach the files |
| **B** | Publish the release |
| **C** | Turn on release immutability |
| **D** | Create a draft release |

### How to practise

1. **Cover the lists.** Read only the "If the question says…" column and write the list from memory.
2. **Say the first and the last step before the middle.** They decide most questions.
3. Log each miss in the [[Study Plan#Error Log|error log]] with its cause: **wrong list**, **picked a fake**, or **wrong order**. Each cause has a different fix.
4. Repeat the first-priority lists after 1, 3 and 7 days.

---

## Drill Answers

| # | Answer | The point |
| --- | --- | --- |
| 1 | **C → B → A** | Recover, limit, prevent. D is what the strategy exists to avoid |
| 2 | **C → B → D** | A is an action, not an investigation step. MSRC handles flaws in **Microsoft products** |
| 3 | **C → E → B → D → A** | Sync goes off before clean-up and on again last |
| 4 | **C → D → A → E → B** | Identity, life, money, product, security |
| 5 | **D → B → A → E → C** | A needs B. F belongs to Azure networking |
| 6 | **B → D → C → A** | Spare key first, workstations last |
| 7 | **D → B → E → A → C** | The policy comes from the risk. F reviews **one workload** |
| 8 | **B → C → D → A** | Security defaults and Conditional Access aren't used together |
| 9 | **C → D → B → A** | Dependency fixes C first and A last. D before B follows Learn's order |
| 10 | **B → A → C → D** | E publishes **on-premises** apps |
| 11 | **C → D → B → A** | Scope before standard |
| 12 | **C → D → A → B** | "I Often Eat Cake". Defender for Storage belongs to Defender for Cloud |
| 13 | **B → D → E → A** | Lock is last. An Owner can remove a resource lock |
| 14 | **C → D → A → B → F** | The security team goes first. Contributor could delete the guard |
| 15 | **C → D → A → B** | Only releases made **after** the switch are protected. Publishing freezes them |

---

## Keywords

- "in sequence", "in the correct order", "arrange", "which three/four/five actions"
- Build list, drag and drop
- "first", "next", "last", "before you can"
- Phases, stages, steps, lifecycle, roadmap, playbook

---

## Related Services

- [[MCQ Practice]] — ordering questions mixed with other types
- [[Ransomware Resiliency and BCDR]] · [[Immutable Vault vs Resource Lock]] · [[Resource Guard]]
- [[GitHub Advanced Security]] · [[Microsoft Incident Response (DART)]] · [[Security Operations]]
- [[Rapid Modernization Plan (RaMP)]] · [[Zero Trust]] · [[Cloud Adoption Framework (CAF)]]
- [[Frameworks Cheat Sheet]] — which framework a question is about
- [[Architecture Decisions]] — which service a question is about
- [[Answering Design Questions]] — how to choose between two good designs
- [[Case Studies]] · [[GitHub Labs]] · [[Study Plan]]
- [[Exam Objectives]]

---

## References

All read on 2026-12-28. Two lists come from archived copies, because Microsoft has retired or rewritten the page.

- [Protect against ransomware](https://learn.microsoft.com/en-us/security/ransomware/protect-against-ransomware) (list 1)
- [Microsoft Incident Response ransomware approach](https://learn.microsoft.com/en-us/security/ransomware/incident-response-playbook-dart-ransomware-approach) (list 2)
- [Responding to ransomware attacks](https://learn.microsoft.com/en-us/defender-xdr/playbook-responding-ransomware-m365-defender) (lists 3 and 4)
- [Recover from a ransomware attack in Microsoft 365](https://web.archive.org/web/20230420195321/http://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/recover-from-ransomware?view=o365-worldwide) (list 4, archived 2023)
- [Backup and restore plan to protect against ransomware](https://learn.microsoft.com/en-us/azure/security/fundamentals/backup-plan-to-protect-against-ransomware) (list 5)
- [Deploy ransomware protection for your Microsoft 365 tenant](https://learn.microsoft.com/en-us/previous-versions/microsoft-365/solutions/ransomware-protection-microsoft-365) (list 6, now under previous versions)
- [Recovering from systemic identity compromise](https://web.archive.org/web/20241222172141/https://learn.microsoft.com/en-us/azure/security/fundamentals/recover-from-identity-compromise) (list 7, archived 2024)
- [Zero Trust deployment with Microsoft 365](https://learn.microsoft.com/en-us/security/zero-trust/microsoft-365-zero-trust) (list 8, current) and the [five-step version](https://web.archive.org/web/20230203150241/https://learn.microsoft.com/en-us/microsoft-365/security/Microsoft-365-zero-trust?view=o365-worldwide) (archived 2023)
- [Zero Trust adoption framework](https://learn.microsoft.com/en-us/security/zero-trust/adopt/zero-trust-adoption-overview) and [Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/overview) (list 9)
- [Security rapid modernization plan](https://learn.microsoft.com/en-us/security/privileged-access-workstations/security-rapid-modernization-plan) (list 10)
- [Security incident management](https://learn.microsoft.com/en-us/compliance/assurance/assurance-security-incident-management) and [SecOps incident operations](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-security-operations-incidents) (list 11)
- [Pilot and deploy Microsoft Defender XDR](https://learn.microsoft.com/en-us/defender-xdr/pilot-deploy-overview)
- [Threat intelligence reports](https://learn.microsoft.com/en-us/azure/defender-for-cloud/threat-intelligence-reports)
- [Exam scoring](https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports) and [question types](https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience)
