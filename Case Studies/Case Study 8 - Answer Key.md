---
tags:
  - sc100
  - case-study
type: answer-key
domain:
  - infrastructure
  - applications-data
aliases:
  - CS8 Answers
---

# Case Study 8: Answer Key (Marlowe Smart Metering)

Back to the case: [[Case Study 8 - Marlowe Smart Metering]] · Method and score log: [[Case Studies]]

> [!TIP]
> - Every question shows **why the right answer is right** and, for each wrong option, **why it looks right** and **why it still fails**.
> - Infrastructure questions turn on two words: the **verb** (prevent, detect, rebuild, record) and the **owner** of the device (personal, company, shared).

---

## Quick Answers

| Q | Answer | Points | Topic |
| --- | --- | --- | --- |
| 1 | Front Door Premium + WAF + Private Link origin · VNet integration + private endpoint for SQL | 2 | Private web app |
| 2 | **B** | 1 | Managed identity |
| 3 | Azure Policy for Kubernetes · Workload ID · Network policy | 3 | AKS controls |
| 4 | ACR Tasks · Defender for Containers | 2 | Container images |
| 5 | DPS with X.509 · Disable the identity and block the enrollment | 2 | IoT devices |
| 6 | App protection + Conditional Access · Dedicated devices · Risk in compliance policy + Conditional Access | 3 | Client endpoints |
| 7 | **B** | 1 | Hybrid servers |
| 8 | **C** | 1 | Admin access |
| 9 | Disable local auth + managed identity · Prompt Shields | 2 | AI services |
| 10 | **A, C** | 2 | GitHub plans |
| 11 | Yes · No · Yes | 3 | GitHub rules |
| 12 | Enable → test → lock | 1 | Immutable vault order |
| | **Total** | **23** | Pass mark for practice: **17/23 (74%)** |

---

## Question 1: Private web app behind a global address

**Answer:** **Azure Front Door Premium with WAF and a Private Link origin** · **Virtual network integration and a private endpoint for sql-billing**.

**Decided by:** *"one global address"*, *"protected against SQL injection"* and *"must not be reachable from the internet directly"*.

- **In:** Front Door gives the global address and carries the WAF. Only **Premium** reaches the app through **Private Link**, so the app needs no public endpoint.
- **Out:** VNet integration lets the app send traffic **into** the network. The private endpoint gives the database a private address there.

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Front Door **Standard** | Same product, cheaper | No Private Link origin and no managed WAF rule sets for SQL injection |
| Traffic Manager + NSG | Global | DNS only, with no WAF. An NSG can't filter a multitenant App Service |
| Azure Firewall DNAT | Publishes private servers | Not a web application firewall, and one region |
| Private endpoint for **app-portal** only | It's a private endpoint | It covers traffic **into** the app, not from the app to SQL |
| Allow all Azure services | Quick | sql-billing keeps its public endpoint, open to every Azure customer's resources |
| Site-to-site VPN | Private traffic | Connects a **site**, not an app to a database in Azure |

**Reading lesson:** private endpoint = **in**. VNet integration = **out**. Most private app designs need both.

**Revise:** [[Front Door and Application Gateway]] · [[Azure App Service]] · [[Service Endpoint vs Private Endpoint vs Private Link]]

---

## Question 2: Web app to database

**Answer:** **B. Managed identity**.

**Decided by:** *"without a stored credential"*.

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Key Vault reference | Much safer than app settings | The password **still exists** and is still stored |
| C. Service principal with a secret | An identity for apps | A client secret is a stored credential |
| D. Built-in authentication | Removes login code | It signs **users in to the app**. It doesn't sign the app in to SQL |

**Revise:** [[Managed Identities]] · [[Azure SQL Security]]

---

## Question 3: AKS controls

**Answer:** **Azure Policy for Kubernetes** · **Microsoft Entra Workload ID** · **Kubernetes network policy**.

- **Prevent** → Azure Policy refuses the container before it starts.
- **Its own identity** → Workload ID is linked to one service account.
- **Namespace to namespace** → only a network policy sees traffic inside the cluster.

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Defender for Containers | The container security product | It **detects**. The requirement says *prevented* |
| Managed identity on the nodes | No secret | **Every pod** on the node shares it |
| Kubernetes secret | Built in | It's a stored secret |
| NSG on the subnet, Azure Firewall | Network control | They can't tell one pod or namespace from another inside the cluster |
| Azure RBAC for Kubernetes | Access control for AKS | Controls **people and API calls to the cluster**, not pod traffic |

**Revise:** [[Container and Kubernetes Security]]

---

## Question 4: Container images

**Answer:** **Azure Container Registry Tasks** · **Microsoft Defender for Containers**.

One **rebuilds**, the other **finds**.

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Update Manager | Patches things | Patches **servers**, not images |
| Dependabot alerts | Watches dependencies | Alerts on packages in the **repository**. It doesn't rebuild an image |
| Azure Policy for Kubernetes | Container control | Checks what may **run**. It isn't a scanner |
| Defender EASM | Finds weaknesses | Looks at **internet-facing** assets |

**Revise:** [[ACR Tasks]] · [[Microsoft Defender for Cloud]]

---

## Question 5: Smart meters

**Answer:** **Device Provisioning Service with X.509 certificates** · **Disable the meter's identity in IoT Hub and block its enrollment**.

**Decided by:** *"register automatically"*, *"its own identity"* and *"one stolen meter"*.

- **DPS** registers devices the first time they start, with no manual step.
- **IoT Hub doesn't check certificate revocation lists.** You have to disable the device itself. Blocking the enrollment stops it from registering again.

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Shared key per country | Simple | The old problem again: one stolen meter exposes a whole country |
| IoT Edge gateway per household | Secure connection | For old devices that **can't** do modern security. These meters are new |
| Entra device registration | Device identity | For phones and PCs, not IoT Hub devices |
| Revoke at the CA only | The normal certificate answer | IoT Hub doesn't see the revocation |
| Regenerate IoT Hub keys | Cuts access | Changes shared hub keys that other systems use, not one meter |
| Defender for Endpoint isolation | "Isolate the device" | For PCs, servers and phones |

**Revise:** [[IoT Device Authentication and Transport Security]] · [[OT and ICS Security]]

---

## Question 6: Three kinds of client device

**Answer:** **App protection policies + Conditional Access** · **Android Enterprise dedicated devices** · **Compliance policy with the Defender risk level + Conditional Access**.

**Ask who owns the device and whether it's enrolled.**

| Device | Owner | Enrolled? | So |
| --- | --- | --- | --- |
| Technician phone | Personal | **No** | Protect the **app** |
| Tablet | Company, shared, one app | Yes | **Dedicated** (kiosk) |
| Laptop | Company | Yes | **Risk → compliance → Conditional Access** |

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Work profile (phones) | Made for personal phones | It **enrolls** the phone, and it's Android only |
| Require a compliant device (phones) | Strong control | Needs enrollment |
| Device administrator (tablets) | Android management | Old and deprecated |
| App protection only (tablets) | Protects the app | Doesn't limit the tablet to one app |
| Sign-in risk policy (laptops) | "Risk" | That's the risk of the **sign-in**, not of the **device** |
| LAPS, ASR rules (laptops) | Harden laptops | They don't remove access |

**Revise:** [[Securing Server and Client Endpoints]] · [[Android Enterprise]] · [[Intune]] · [[Microsoft Defender for Endpoint]]

---

## Question 7: The Cork servers

**Answer:** **B. Azure Arc and Defender for Servers Plan 2**.

**Decided by:** *"file integrity monitoring"*.

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. Plan 1 | It has EDR | No **file integrity monitoring** |
| C. Intune | Manages endpoints | Doesn't manage Windows Server and Linux servers this way |
| D. Azure Migrate | Everything in one place | Nobody asked to **move** the servers |

**Revise:** [[Azure Arc]] · [[Cloud Workload Protection (CWPP)]]

---

## Question 8: Admin access to the VMs

**Answer:** **C. Azure Bastion Premium**.

**Decided by:** *"without public IP addresses"* and *"sessions must be recorded"*.

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| A. JIT | Protects management ports | Only limits **when** the port is open. No recording |
| B. Bastion Standard | No public IP on the VM | Session recording needs **Premium** |
| D. NSG rule | Limits the source | Still a public IP, and no recording |

**Revise:** [[Azure Bastion]]

---

## Question 9: The chatbot

**Answer:** **Disable local authentication and use a managed identity** · **Prompt Shields**.

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| Key in Key Vault, rotate the key | Better key handling | There's still a key |
| Private endpoint | Limits access | Controls **where** calls come from, not **how** they sign in |
| Defender for Cloud for AI | AI threat protection | Raises an alert **afterwards**. The requirement says *blocked before* |
| Customer-managed key | Strong protection | Protects stored data, not prompts |
| Purview Audit | Records activity | Records, never blocks |

**Revise:** [[Securing AI Services (Microsoft Foundry)]]

---

## Question 10: GitHub accounts and secrets

**Answer:** **A and C**.

**Decided by:** *"created and disabled by Microsoft Entra ID"*, *"personal GitHub accounts must not be used"* and *"blocked before they reach a repository"*.

- **Enterprise Managed Users** exists only in **Enterprise Cloud**. The company's directory creates and removes the accounts.
- **Push protection** for private repositories needs **Secret Protection**. It isn't included in the Enterprise plan.

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| B. Team with B2B guests | Entra ID for outsiders | B2B is for Entra apps. GitHub Team has no SAML sign-in and no managed users |
| D. Code Security | The other security product | Finds weak **code** and packages, not secrets |
| E. Key Vault | The right home for secrets | Doesn't stop a developer typing one into code |

**Revise:** [[GitHub Advanced Security]]

---

## Question 11: Branch rules and releases

**Answer:** **Yes** · **No** · **Yes**.

| Statement | Answer | Why |
| --- | --- | --- |
| An admin can merge without approval | **Yes** | Branch protection **skips admins by default**. That's how the untested code got in. Fix: turn on **Do not allow bypassing the above settings** |
| Last year's releases become immutable | **No** | Only releases published **after** you turn it on |
| A ruleset and a branch protection rule can work together | **Yes** | All rules apply, and the strictest wins |

**Revise:** [[GitHub Advanced Security]]

---

## Question 12: Make the backups undeletable

**Answer:** **Enable immutability → test → lock**.

**Decided by:** *"including an Owner"* (so it must be **locked**) and *"confirm that the retention settings are correct before the protection becomes permanent"* (so the test comes **before** the lock).

| Option | Why it looks right | Why it's wrong |
| --- | --- | --- |
| CanNotDelete resource lock | It's called a lock | An **Owner can remove it** |
| Sentinel rule | Notices deletion | Tells you **afterwards** |

**Reading lesson:** the step you can't undo is always last.

**Revise:** [[Immutable Vault vs Resource Lock]] · [[Recovery Services Vault]] · [[Order Questions Cheat Sheet]]

---

## Signal vs. Noise

**Sentences that decided answers**

| Section | Sentence (shortened) | Question |
| --- | --- | --- |
| Identity and devices | Phones are **personal** and **not enrolled** | 6 |
| Identity and devices | Tablets are **shared** and run **one app** | 6 |
| Development | GitHub **Team**, personal accounts | 10 |
| Development | All other settings use the **default values** | 11 |
| Requirements | *Without a stored credential* | 2 |
| Requirements | *Prevented* · *own identity* · *only the billing namespace* | 3 |
| Requirements | *File integrity monitoring* · *sessions must be recorded* | 7, 8 |
| Requirements | *Before the protection becomes permanent* | 12 |

**Noise**

- The two countries' energy rules, number of employees, number of repositories and microservices
- Microsoft 365 E5 (it covers Intune and Defender for Endpoint, but no question asks about licences)

---

## Related

- [[Case Studies]] · [[Case Study 3 - Varenne Capital]] (DevSecOps, AI) · [[Case Study 4 - Kestrel Precision Components]] (endpoints, ransomware)
- [[Study Plan]] · [[Architecture Decisions]] · [[GitHub Advanced Security]]
