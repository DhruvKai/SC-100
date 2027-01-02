---
tags:
  - sc100
type: practice
aliases:
  - Exam Set 3
---

# MCQ Set 3

> [!IMPORTANT]
> - **45 questions, 80 minutes, no notes.** Write down all answers before you open any.
> - **One case study** (a pension fund), **one series**, and a mix of single answers, choices per row, matching, ordering and yes/no statements.
> - **The domain isn't shown,** just like in the exam. The table at the end shows it, with the notes to read.
> - **Exam trap:** the right product with the **wrong scope or setting** is a wrong answer. Check where it applies and when it ends.

All questions are original. None of them is a real exam question.

| Part | Questions |
| --- | --- |
| [[#Case Study - Solvane Pensions\|Case Study - Solvane Pensions]] | 1–6 |
| [[#Single Questions Part 1\|Single Questions Part 1]] | 7–24 |
| [[#Series - Meets the Goal\|Series - Meets the Goal]] | 25–27 |
| [[#Single Questions Part 2\|Single Questions Part 2]] | 28–45 |

---

## Case Study - Solvane Pensions

*Not every fact matters. In the real exam, this text is in tabs that you can open again for each question of the case.*

**Overview**

Solvane Pensions manages retirement savings for 1.2 million people. It has 1,400 employees in one country, and is supervised by a national financial regulator. The company will open a second office in the capital next year, and plans to replace its telephone system.

**Existing environment: Azure**

- One management group called Solvane contains all 22 subscriptions. Each subscription is owned by a department. Teams can create resources in any region.
- Three Azure regions are in the country. Two of them are a region pair. A project called Horizon tests a service that is available only in a region outside the country. Horizon has its own resource group in the subscription of the innovation department, next to 14 other resource groups.
- The pension calculation system runs on 24 Azure virtual machines in one region. It uses no platform services. Azure Backup makes a backup every night, and stores it in a geo-redundant vault.
- The customer portal runs on Azure App Service, and uses Azure SQL Database. Transparent data encryption uses service-managed keys.
- Microsoft Defender for Cloud is enabled. Defender for Servers Plan 2 is the only paid plan.

**Existing environment: datacentre**

- 60 SQL Server instances run on Windows servers in the company's datacentre. The servers are not connected to Azure. They are updated with Microsoft Configuration Manager.
- The datacentre is connected to Azure with ExpressRoute.

**Existing environment: Microsoft 365**

- All employees have Microsoft 365 E5. 300 of them also use Microsoft 365 Copilot. The company has SharePoint Advanced Management.
- About 20 percent of the documents have a sensitivity label. There are 2,300 SharePoint sites.

**Existing environment: security operations**

- Microsoft Sentinel uses one workspace in the subscription of the IT department. The workspace has its own resource group.
- Solvane has signed a contract with an external security operations centre (SOC). The SOC has its own Microsoft Entra tenant and 70 analysts, who change often. The contract covers Microsoft Sentinel only, and not Microsoft Defender XDR.

**Problem statements**

- The regulator found two storage accounts with customer data in a region outside the country.
- In the last disaster test, the pension calculation system was restored in the second region after nine hours.
- Two customer databases had no vulnerability assessment for a year, and nobody noticed.
- Employees say that Microsoft 365 Copilot shows them documents of other departments.
- Employees would like a newer telephone app, and the printers in the old office often fail.

**Technical requirements**

- New resources must be created only in the three regions in the country. For six months, this rule doesn't apply to Horizon, and the regulator has accepted this exception. The rule applies to all other projects.
- Keys for the encryption of customer data must be stored in a hardware security module that no other customer uses. Solvane must control the security domain. The keys must work as customer-managed keys for Azure SQL Database and Azure Storage.
- If a region fails, the pension calculation system must run again within two hours, with at most 30 minutes of lost data. The data must stay in the country.
- The SOC must be able to work on incidents, and to create and change analytics rules. It must not be able to do anything else in Azure. Solvane does not want to manage accounts for analysts.
- All SQL databases, in the datacentre and in Azure, must have vulnerability assessment and threat detection. New databases must be included automatically.

**Business requirements**

- Before any control for Microsoft 365 Copilot is changed, management wants to know which sites are shared with too many people.
- Minimize costs and administrative effort.

---

### Question 1

*Case study question. Use the case study text.*

**What should you include in the recommendation for the allowed regions?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Scope of the Allowed locations policy | **A.** Each of the 22 subscriptions<br>**B.** Each subscription that contains customer data<br>**C.** The management group Solvane | |
| 2 | Exception for Horizon | **A.** A second assignment for the resource group that also allows the other region<br>**B.** An exemption for the resource group, with an expiration date<br>**C.** An exclusion of the resource group in the assignment | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = C, 2 = B</b></p>
<ul>
<li><b>1 → C. The management group Solvane.</b> One assignment covers all subscriptions, also <b>future</b> ones. The rule is for all new resources, not only for customer data.</li>
<li><b>2 → B. An exemption for the resource group, with an expiration date.</b> An exclusion has <b>no end date</b>. A second assignment can't loosen the first: all assignments apply together, and the <b>strictest</b> result counts.</li>
</ul>
<p>💡 <b>Remember:</b> Exclusion = part of the assignment, no end. Exemption = its own object, with a reason and an end date. More assignments only make it stricter.</p>
</details>

---

### Question 2

*Case study question. Use the case study text.*

**What should you recommend for the encryption keys?**

- **A.** Azure Key Vault Managed HSM
- **B.** Azure Key Vault Premium
- **C.** Azure Cloud HSM
- **D.** Azure Key Vault Standard

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> <b>Single-tenant</b>, run by Microsoft, and the customer controls the <b>security domain</b>. Works with Azure SQL Database and Azure Storage.</li>
<li>❌ <b>B.</b> The near miss. Keys are protected by HSMs, but the service is <b>shared with other customers</b>, and there's no security domain.</li>
<li>❌ <b>C.</b> Single-tenant too, but made for applications on <b>virtual machines</b>. It doesn't work with Azure platform services as a key store.</li>
<li>❌ <b>D.</b> Keys are protected by software.</li>
</ul>
<p>💡 <b>Remember:</b> "Ours alone" + platform services = Managed HSM. "Ours alone" + own software on virtual machines = Cloud HSM.</p>
</details>

---

### Question 3

*Case study question. Use the case study text.*

**What should you do first for Microsoft 365 Copilot?**

- **A.** Run the data access governance reports in SharePoint
- **B.** Turn on Restricted SharePoint Search
- **C.** Create an auto-labeling policy for all SharePoint sites
- **D.** Create a data loss prevention policy for the Microsoft 365 Copilot location

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> They show <b>which sites are shared too widely</b>. That's what management wants to know before anything changes.</li>
<li>❌ <b>B.</b> Limits search to an allowed list, which <b>changes</b> Copilot for everybody. Right as a short-term brake while you clean up.</li>
<li>❌ <b>C.</b> Good later. Labels show what's sensitive, not <b>who has too much access</b>.</li>
<li>❌ <b>D.</b> Works with labels, and <b>80 percent</b> of the documents have none. Also a change of a control.</li>
</ul>
<p>💡 <b>Remember:</b> Copilot doesn't break permissions. It shows which ones were wrong. First look, then act.</p>
</details>

---

### Question 4

*Case study question. Use the case study text.*

**What should you include in the recommendation for the SOC?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Access for the analysts | **A.** Cross-tenant synchronization<br>**B.** Guest accounts in an access package<br>**C.** Azure Lighthouse | |
| 2 | Role | **A.** Microsoft Sentinel Responder<br>**B.** Contributor<br>**C.** Microsoft Sentinel Contributor | |
| 3 | Scope | **A.** The subscription of the IT department<br>**B.** The management group<br>**C.** The resource group of the workspace | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = C, 2 = C, 3 = C</b></p>
<ul>
<li><b>1 → C. Azure Lighthouse.</b> With Lighthouse, the SOC manages <b>its own people</b> in its own tenant. The other two create accounts in Solvane's tenant.</li>
<li><b>2 → C. Microsoft Sentinel Contributor.</b> A Responder is the near miss: can manage incidents, but can't change <b>analytics rules</b>. The general Contributor role could change or delete every resource in its scope.</li>
<li><b>3 → C. The resource group of the workspace.</b> The smallest scope that works. The subscription contains other resources.</li>
</ul>
<p>💡 <b>Remember:</b> Another company, its own tenant, your workspace = Lighthouse. Then check role and scope.</p>
</details>

---

### Question 5

*Case study question. Use the case study text.*

**What should you recommend for the pension calculation system?**

- **A.** Azure Site Recovery to another region in the country
- **B.** Azure Backup every four hours, with Cross Region Restore
- **C.** Zone-redundant storage for the disks of the virtual machines
- **D.** Virtual machines spread over three availability zones

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Replicates all the time, and a recovery plan starts the 24 machines <b>in the right order</b>. Meets 30 minutes and two hours.</li>
<li>❌ <b>B.</b> The data loss can be <b>four hours</b>, and the last restore took nine.</li>
<li>❌ <b>C.</b> Protects disks inside <b>one region</b>.</li>
<li>❌ <b>D.</b> Good if one <b>datacentre</b> fails. Not if the region fails.</li>
</ul>
<p>💡 <b>Remember:</b> First check RPO and RTO, then the location.</p>
</details>

---

### Question 6

*Case study question. Use the case study text.*

**What should you include in the recommendation for the databases?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | SQL Server in the datacentre | **A.** Azure Arc and Defender for SQL servers on machines<br>**B.** Microsoft Defender for Endpoint on the servers<br>**C.** Azure Arc and the existing Defender for Servers Plan 2 | |
| 2 | Azure SQL databases | **A.** Defender for Azure SQL Databases, enabled for the subscriptions<br>**B.** SQL auditing with a Log Analytics workspace<br>**C.** Defender for Azure SQL Databases, enabled for each existing server | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = A, 2 = A</b></p>
<ul>
<li><b>1 → A. Azure Arc and Defender for SQL servers on machines.</b> Defender for Servers and Defender for Endpoint protect the <b>operating system</b>. The checks and alerts for SQL are in the database plan.</li>
<li><b>2 → A. Defender for Azure SQL Databases, enabled for the subscriptions.</b> Enabled for the subscription, <b>new databases</b> are included. Per server, the next one is forgotten again. Auditing only records.</li>
</ul>
<p>💡 <b>Remember:</b> SQL outside Azure = Arc first, then the database plan. "Automatically included" = enable it high up.</p>
</details>

---

## Single Questions Part 1

### Question 7

A company wants to store as few credentials as possible. Four workloads need access to Azure resources.

**What should each workload use?**

*Match each item with one option. Each option is used once or not at all. Each correct match is worth one point.*

| # | Item | Your answer |
| --- | --- | --- |
| 1 | A job in Google Cloud that runs under a Google service account | |
| 2 | An old product of a supplier that supports only a client ID and a client secret | |
| 3 | A web app in Azure App Service that shares its rights with two other web apps | |
| 4 | A program on a Linux server in the datacentre, which is connected with Azure Arc | |

**Options**

- **A.** A user-assigned managed identity
- **B.** A shared access signature
- **C.** A service principal with a secret in Azure Key Vault
- **D.** The system-assigned managed identity of the connected machine
- **E.** A service principal with a certificate
- **F.** Workload identity federation

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = F, 2 = C, 3 = A, 4 = D</b></p>
<ul>
<li><b>1 → F. Workload identity federation.</b> Entra ID <b>trusts Google's token</b>. No Azure secret is stored in Google Cloud.</li>
<li><b>2 → C. A service principal with a secret in Azure Key Vault.</b> The last choice, if nothing else is supported. Keep it short-lived, and rotate it.</li>
<li><b>3 → A. A user-assigned managed identity.</b> One identity that <b>several resources</b> use, without a credential.</li>
<li><b>4 → D. The system-assigned managed identity of the connected machine.</b> Arc gives a server outside Azure a <b>managed identity</b> too.</li>
</ul>
<p>💡 <b>Remember:</b> Managed identity → federation → certificate → secret. Go down only if you must.</p>
</details>

---

### Question 8

A company that runs online marketplaces uses Kubernetes clusters in Google Cloud, in its own datacentre, and in Azure. Each place has its own team and its own tools. The clusters in the datacentre use an open-source distribution. In the last audit, 14 containers ran as privileged, and nobody could say who had allowed it.

The company already uses Azure Policy for its Azure subscriptions, and stores all code in GitHub. A monitoring server in each place collects performance data, and is not part of this project. The clusters must stay where they are.

You need to recommend a solution that meets the following requirements:

- Rules such as "no privileged containers" are checked on all clusters, with one report.
- The configuration of each cluster comes from a Git repository, and manual changes are corrected automatically.
- Threat detection for all clusters is in one place.

**What should you use to bring the clusters outside Azure under the same management?**

- **A.** Azure Arc-enabled Kubernetes
- **B.** A Google Cloud connector in Microsoft Defender for Cloud
- **C.** Azure Arc-enabled servers on all nodes
- **D.** Azure Kubernetes Fleet Manager

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Makes each cluster <b>visible in Azure</b>. Azure Policy, GitOps with Flux and Defender for Containers then work the same way everywhere.</li>
<li>❌ <b>B.</b> Helps with Google Cloud. The datacentre is missing, and there's no <b>GitOps</b>.</li>
<li>❌ <b>C.</b> Sees <b>nodes as servers</b>. It doesn't know pods or cluster configuration.</li>
<li>❌ <b>D.</b> Coordinates <b>updates and placement</b> of workloads across clusters. It doesn't bring policy and threat detection.</li>
</ul>
<p>💡 <b>Remember:</b> Arc for servers ≠ Arc for Kubernetes.</p>
</details>

---

### Question 9

60 container images in Azure Container Registry are based on the same Linux base image. When the base image gets a security update, all 60 images must be built again automatically. There must be no build server to maintain.

**What should you use?**

- **A.** Defender for Containers registry scanning
- **B.** Automatic node image upgrades in AKS
- **C.** Azure Container Registry tasks
- **D.** The artifact cache in Azure Container Registry

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> <b>Finds</b> the old package. It doesn't build your image.</li>
<li>❌ <b>B.</b> Updates the <b>nodes</b>, not your images.</li>
<li>✅ <b>C.</b> Notice the <b>new base image</b>, and build the images that depend on it.</li>
<li>❌ <b>D.</b> Keeps a <b>copy</b> of public images nearby. Doesn't rebuild yours.</li>
</ul>
<p>💡 <b>Remember:</b> New base image → new build = ACR tasks.</p>
</details>

---

### Question 10

A start-up has two security employees and a small budget for Microsoft Defender for Cloud plans. You receive this list:

| Workload | Facts |
| --- | --- |
| 35 virtual machines | Run the customer platform. No endpoint detection today |
| Storage account intake | Customers upload documents, and employees open them |
| Storage account archive | Old build results, no public access, no sensitive data |
| AKS test cluster | Used two days a month, no customer data, no internet access |
| Azure Key Vault, 6 vaults | Secrets and signing keys of the customer platform |

**For each statement, select Yes if it is true. Otherwise, select No.**

*Each correct answer is worth one point.*

| # | Statement | Yes | No |
| --- | --- | --- | --- |
| 1 | Defender for Storage can be enabled for the subscription without paying for the storage account archive. | ☐ | ☐ |
| 2 | The 35 virtual machines are covered by Microsoft Defender for Endpoint if all employees have Microsoft 365 E5. | ☐ | ☐ |
| 3 | If the budget allows only one of the two plans, Defender for Containers should be chosen before Defender for Key Vault. | ☐ | ☐ |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = Yes, 2 = No, 3 = No</b></p>
<ul>
<li><b>1. Yes.</b> The plan can <b>leave out</b> single accounts, which saves money.</li>
<li><b>2. No.</b> User licences don't cover <b>servers</b>. They need Defender for Servers.</li>
<li><b>3. No.</b> The test cluster has no data and no exposure. The vaults hold the <b>keys of the customer platform</b>.</li>
</ul>
<p>💡 <b>Remember:</b> For each plan: what does it protect, and what would we lose?</p>
</details>

---

### Question 11

You need to find users and workload identities in Azure, AWS and Google Cloud that have far more permissions than they use. You plan to buy a product this month.

**What should you recommend?**

- **A.** Microsoft Defender for Cloud Apps
- **B.** Defender CSPM in Microsoft Defender for Cloud
- **C.** Microsoft Entra Permissions Management
- **D.** Microsoft Entra ID Governance

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Watches apps and sessions. It doesn't calculate unused permissions.</li>
<li>✅ <b>B.</b> Contains cloud infrastructure entitlement management (CIEM). It compares <b>given</b> with <b>used</b> permissions in all three clouds.</li>
<li>❌ <b>C.</b> Used to be the answer, but was <b>retired</b> in 2025.</li>
<li>❌ <b>D.</b> People confirm access in reviews. It doesn't measure use in AWS or Google Cloud.</li>
</ul>
<p>💡 <b>Remember:</b> Too many permissions in several clouds = CIEM, today in Defender CSPM.</p>
</details>

---

### Question 12

A company has two locations. The office has 400 printers, cameras and conference systems in the company network. All employees have Microsoft 365 E5, and all laptops are onboarded to Microsoft Defender for Endpoint. The plant has PLCs and operator stations from four manufacturers. No software may be installed on the machines.

**What should you use for each need?**

*Match each item with one option. Each option is used once or not at all. Each correct match is worth one point.*

| # | Item | Your answer |
| --- | --- | --- |
| 1 | Understand industrial protocols in the plant, and detect unusual commands | |
| 2 | See incidents from both places together with email and identity incidents | |
| 3 | Find the printers and cameras in the office, and see their vulnerabilities in the Microsoft Defender portal | |

**Options**

- **A.** Microsoft Defender External Attack Surface Management
- **B.** Azure IoT Hub Device Provisioning Service
- **C.** OT network sensors
- **D.** Defender for Servers with Azure Arc
- **E.** Microsoft Defender XDR with Microsoft Sentinel
- **F.** Enterprise IoT monitoring

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = C, 2 = E, 3 = F</b></p>
<ul>
<li><b>1 → C. OT network sensors.</b> <b>Passive</b> sensors that know industrial protocols.</li>
<li><b>2 → E. Microsoft Defender XDR with Microsoft Sentinel.</b> One <b>queue</b> for the SOC.</li>
<li><b>3 → F. Enterprise IoT monitoring.</b> Uses laptops that are <b>already onboarded</b> to find nearby devices. Part of E5 for a number of devices per user.</li>
</ul>
<p>💡 <b>Remember:</b> Printers and cameras = Enterprise IoT. PLCs = OT.</p>
</details>

---

### Question 13

Applicants must prove to an employer that they have a university degree. The employer must be able to check the proof cryptographically, without calling the university and without storing copies. Applicants decide for themselves to whom they show it.

**What should you use?**

- **A.** Microsoft Entra Verified ID
- **B.** Microsoft Entra entitlement management with a connected organization
- **C.** Microsoft Entra External ID with federation to the university
- **D.** Microsoft Entra certificate-based authentication

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> The university <b>issues</b> a credential, the applicant keeps it in a wallet, and the employer checks the signature.</li>
<li>❌ <b>B.</b> Gives people of the university access to <b>your</b> resources.</li>
<li>❌ <b>C.</b> Lets the applicant <b>sign in</b>. Doesn't prove a degree, and ties you to the university's system.</li>
<li>❌ <b>D.</b> Proves <b>who signs in</b> with a certificate from an authority you trust. It says nothing about a degree.</li>
</ul>
<p>💡 <b>Remember:</b> Issuer, holder, verifier = Verified ID.</p>
</details>

---

### Question 14

A chain of garden centres has 12 stores. In each store, one Windows server keeps price lists and scanned delivery notes in shared folders. Everything else on the servers can be installed again in an hour.

You need to recommend a backup solution that meets the following requirements:

- The shared folders are backed up every day, and single files can be restored.
- No additional server is installed in the stores or in Azure.
- The copies are kept in Azure for one year. An attacker with administrator rights on the servers can't delete them.

**What should you recommend?**

- **A.** Azure Site Recovery and a Recovery Services vault with locked immutability
- **B.** Azure File Sync and a storage account with geo-redundant storage
- **C.** Microsoft Azure Backup Server and a Recovery Services vault with locked immutability
- **D.** The Microsoft Azure Recovery Services (MARS) agent and a Recovery Services vault with locked immutability

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Replicates whole machines for a failover, and needs an appliance on site. It keeps no history of one year.</li>
<li>❌ <b>B.</b> Synchronizes the folders. An encrypted file is <b>synchronized too</b>, so it isn't a backup.</li>
<li>❌ <b>C.</b> The near miss. The vault is right, but Backup Server <b>is an additional server</b>. Right for whole virtual machines on VMware, with a fast copy on site.</li>
<li>✅ <b>D.</b> MARS saves <b>files and folders</b> directly to the vault. No server is needed, and the locked vault keeps the copies.</li>
</ul>
<p>💡 <b>Remember:</b> Folders, no server = MARS agent. Whole machines and a local copy = Backup Server.</p>
</details>

---

### Question 15

You write a security baseline for the Premium SSD disks of Azure virtual machines. The machines have no temporary disks, and host caching is turned off. The baseline must meet the following requirements:

- Stored data stays protected, even if one encryption key or one encryption algorithm is broken.
- The company controls one of the keys.
- Encryption must not use the processor of the virtual machine.

**What should you specify?**

- **A.** Server-side encryption with a customer-managed key
- **B.** Server-side encryption with double encryption at rest
- **C.** Encryption at host
- **D.** Azure Disk Encryption

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Your key, but only <b>one layer</b>.</li>
<li>✅ <b>B.</b> <b>Two layers</b> with different algorithms: one key is yours, and the other is Microsoft's.</li>
<li>❌ <b>C.</b> The near miss. Protects temporary disks, caches and the way to the storage. It isn't a second layer for <b>stored data</b>.</li>
<li>❌ <b>D.</b> Works <b>inside</b> the machine and uses its processor. It's also being retired.</li>
</ul>
<p>💡 <b>Remember:</b> Temporary disk + cache = encryption at host. "Even if one key is broken" = double encryption.</p>
</details>

---

### Question 16

A hospital has 60 servers with Windows Server 2025 in its own datacentre. All are connected with Azure Arc. They must receive security updates each month, but may be restarted only once every three months.

**What should you recommend?**

- **A.** Azure Update Manager with the reboot setting Never
- **B.** Extended Security Updates
- **C.** Hotpatching
- **D.** Azure Update Manager with a maintenance window every three months

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> The near miss. Updates are installed each month, but normal updates <b>don't work until the restart</b>.</li>
<li>❌ <b>B.</b> For <b>old</b> versions without support.</li>
<li>✅ <b>C.</b> Installs security updates in memory. A restart is needed only for the quarterly <b>baseline</b> update.</li>
<li>❌ <b>D.</b> Few restarts, but also <b>few updates</b>. Two months of security updates would be missing.</li>
</ul>
<p>💡 <b>Remember:</b> Security updates without a restart = hotpatching. Outside Azure it needs Arc.</p>
</details>

---

### Question 17

A university has 70 virtual networks in 31 Azure subscriptions. All subscriptions are in one management group. Each faculty manages its own virtual networks and network security groups. A hub virtual network with Azure Firewall exists, and 22 of the virtual networks are connected to it.

Every few months, somebody opens Remote Desktop or SSH to the internet for a short test, and forgets it. Last time, attackers found the virtual machine after 40 minutes. The security team has three people, and the faculties don't want to lose control of their networks.

You need to recommend a solution that meets the following requirements:

- Incoming Remote Desktop and SSH from the internet are blocked in all virtual networks, including new ones.
- A faculty can't allow them again with its own network security groups.
- The faculties keep control of all other rules.

**What should you recommend?**

- **A.** Network rules in Azure Firewall in a hub virtual network
- **B.** Security admin rules in Azure Virtual Network Manager
- **C.** Just-in-time virtual machine access in Defender for Servers
- **D.** Deny rules in all network security groups, deployed with Azure Policy

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Work only for traffic that is <b>sent through</b> the firewall. A public address on a machine goes around it.</li>
<li>✅ <b>B.</b> Checked <b>before</b> network security groups, and teams can't override a Deny.</li>
<li>❌ <b>C.</b> Opens ports on request. It uses rules in the same groups that teams can change.</li>
<li>❌ <b>D.</b> The near miss. Teams own their groups, and can add a rule with a <b>higher priority</b>.</li>
</ul>
<p>💡 <b>Remember:</b> A rule that teams can't undo = security admin rule.</p>
</details>

---

### Question 18

A casino stores the result of each game in an Azure SQL table. Supervisors can correct a wrong result. For each correction, auditors must see the old and the new value. They also want cryptographic proof that nobody has changed data secretly, not even a database administrator.

**What should you use?**

- **A.** An append-only ledger table
- **B.** SQL auditing with immutable storage
- **C.** An updatable ledger table
- **D.** A temporal table

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> The near miss. Gives the same proof, but <b>refuses</b> every correction. Right if rows are never changed.</li>
<li>❌ <b>B.</b> Protects the <b>record of actions</b>, not the data in the table.</li>
<li>✅ <b>C.</b> Rows can be <b>changed</b>. The old values go to a history table, and every change is part of a chain of hashes.</li>
<li>❌ <b>D.</b> Keeps old versions of rows, but there's no <b>proof</b> against an administrator.</li>
</ul>
<p>💡 <b>Remember:</b> Proof against administrators = ledger. Changes needed = updatable. Only new rows = append-only.</p>
</details>

---

### Question 19

You map planned measures to the control domains of the Microsoft cloud security benchmark.

**To which control domain does each measure belong?**

*Match each item with one option. Each option is used once or not at all. Each correct match is worth one point.*

| # | Item | Your answer |
| --- | --- | --- |
| 1 | Just-in-time elevation and dedicated administration workstations | |
| 2 | Regular scans for vulnerabilities, and quick repair | |
| 3 | One central identity system with single sign-on for all applications | |
| 4 | An inventory of all cloud services, and a list of approved services | |

**Options**

- **A.** Asset management
- **B.** Privileged access
- **C.** Posture and vulnerability management
- **D.** Data protection
- **E.** Identity management
- **F.** Governance and strategy
- **G.** Endpoint security

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = B, 2 = C, 3 = E, 4 = A</b></p>
<ul>
<li><b>1 → B. Privileged access.</b> Everything about <b>administrators</b>.</li>
<li><b>2 → C. Posture and vulnerability management.</b> Finding and fixing <b>weak points</b>.</li>
<li><b>3 → E. Identity management.</b> Sign-in for <b>everybody</b>.</li>
<li><b>4 → A. Asset management.</b> Know <b>what you have</b> and what may be used.</li>
</ul>
<p>💡 <b>Remember:</b> Administrators have their own domain. Don't put PIM into identity management.</p>
</details>

---

### Question 20

A hotel group stores data in 260 Azure storage accounts and 90 Amazon S3 buckets, in 18 Azure subscriptions and four AWS accounts. Many of them were created by project teams that no longer exist. The company uses the free plan of Microsoft Defender for Cloud with connectors for AWS, and uses Microsoft Purview for Microsoft 365 only.

Last month, a public bucket with copies of passports was found by a journalist. The security team had a list of 41 public storage locations, but did not know which of them contained sensitive data.

You need to recommend a solution that shows which public storage contains sensitive data, and which attack paths lead to it. It must cover Azure and AWS, and work without agents.

**What should you recommend?**

- **A.** Defender CSPM
- **B.** Defender for Storage
- **C.** Microsoft Purview Data Map
- **D.** Foundational CSPM

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Brings <b>exposure and sensitivity</b> together with sensitive data discovery, for Azure and AWS.</li>
<li>❌ <b>B.</b> Finds <b>malware</b> and suspicious access. In Azure storage accounts, not in S3.</li>
<li>❌ <b>C.</b> The near miss. Knows what is <b>sensitive</b>, but not what's public or which attack path leads to it.</li>
<li>❌ <b>D.</b> Finds public storage. Doesn't know what's <b>inside</b>.</li>
</ul>
<p>💡 <b>Remember:</b> Open + sensitive + attack path = Defender CSPM.</p>
</details>

---

### Question 21

A company starts to use the Microsoft traffic forwarding profile of Global Secure Access. Since then, the sign-in logs show addresses of Microsoft's network instead of the users' own addresses. Conditional Access policies with named locations no longer work correctly.

**What should you enable?**

- **A.** Strict location enforcement in continuous access evaluation
- **B.** Universal tenant restrictions
- **C.** The compliant network check in Conditional Access
- **D.** Global Secure Access signaling for Conditional Access

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Makes the check stricter, with the <b>wrong</b> address.</li>
<li>❌ <b>B.</b> Control <b>which tenants</b> may be used on company devices.</li>
<li>❌ <b>C.</b> Checks <b>that</b> a user comes through the service, not from which address.</li>
<li>✅ <b>D.</b> Restores the <b>source IP address</b> of the user, in logs and policies.</li>
</ul>
<p>💡 <b>Remember:</b> Wrong address after the gate = source IP restoration, part of signaling.</p>
</details>

---

### Question 22

An engineering company builds an internal assistant for 4,000 employees. Employees sign in to a web app with Microsoft Entra ID. The app searches an index in Azure AI Search with 200,000 project documents, and sends the best results to a language model in Microsoft Foundry, which writes the answer. Content filters are turned on.

Each document has its own list of Microsoft Entra groups that may read it. The members of these groups change every week, and some projects are confidential. In a test, an employee received an answer with facts from a document that the employee can't open.

You need to make sure that answers use only documents that the user is allowed to read.

**What should you recommend?**

- **A.** A system message that tells the model to respect permissions
- **B.** A managed identity for the assistant with read access to the index
- **C.** A private endpoint for the search service and the model
- **D.** Document-level access control in the queries to the search index

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> The model already <b>has the text</b>. A clever prompt can get it out.</li>
<li>❌ <b>B.</b> Good for the <b>app's</b> sign-in, but the app can read everything, for every user.</li>
<li>❌ <b>C.</b> Protects the <b>network path</b>. All employees still get the same answers.</li>
<li>✅ <b>D.</b> The search returns only documents that <b>this user</b> may read, so the model never sees the others.</li>
</ul>
<p>💡 <b>Remember:</b> Filter before the model, with the identity of the user. What the model doesn't get, it can't tell.</p>
</details>

---

### Question 23

A company had four security incidents in one year. You need to propose the control that would have had the greatest effect on each of them.

**Which control should you propose for each incident?**

*Match each item with one option. Each option is used once or not at all. Each correct match is worth one point.*

| # | Item | Your answer |
| --- | --- | --- |
| 1 | A sales employee sent a customer list to a private mailbox in the last week before leaving | |
| 2 | The account of a maintenance company was used to sign in to the management network | |
| 3 | A popular open-source package received a harmful update, and a build used it on the same day | |
| 4 | Somebody tried common passwords against thousands of accounts, and got in through an old mail protocol | |

**Options**

- **A.** Attack simulation training
- **B.** Dependency review and pinned package versions
- **C.** Just-in-time access to single systems
- **D.** Block legacy authentication
- **E.** Azure DDoS Protection
- **F.** Insider Risk Management

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = F, 2 = C, 3 = B, 4 = D</b></p>
<ul>
<li><b>1 → F. Insider Risk Management.</b> An <b>insider</b> with valid rights.</li>
<li><b>2 → C. Just-in-time access to single systems.</b> Again the <b>supply chain</b>, this time through a partner's access.</li>
<li><b>3 → B. Dependency review and pinned package versions.</b> The <b>supply chain</b>. Look at new versions before they're used.</li>
<li><b>4 → D. Block legacy authentication.</b> An <b>external</b> attacker with password spray. Old protocols can't do MFA.</li>
</ul>
<p>💡 <b>Remember:</b> First name the attacker: inside, outside, or through somebody you trust.</p>
</details>

---

### Question 24

A trading company has 70 shared Windows 11 computers in its warehouses. They are managed with Microsoft Intune. Office clerks, drivers and temporary workers sign in to the same computers, each with an own account. Nobody is a local administrator.

In May, a temporary worker opened the customs program by mistake, and sent a declaration with wrong data. The program has no user management of its own. It is signed by its vendor, and is updated about every second week.

You need to recommend a solution that meets the following requirements:

- Only members of the group Customs can start the customs program on the shared computers.
- All users can start all other installed programs.
- An update of the program doesn't need a new rule.
- The effect can be tested for a month before anything is blocked.

**What should you recommend?**

- **A.** App Control for Business with publisher rules
- **B.** Endpoint Privilege Management with automatic elevation
- **C.** AppLocker with file hash rules
- **D.** AppLocker with publisher rules

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> The near miss. Stronger, and also for drivers and administrators. But it applies to the <b>whole computer</b> and all its users. Right for allowing only approved programs everywhere.</li>
<li>❌ <b>B.</b> Decides which programs get <b>administrator rights</b>, not who may start them.</li>
<li>❌ <b>C.</b> Each <b>update</b> has a new hash, so somebody must write a new rule.</li>
<li>✅ <b>D.</b> Rules can apply to a <b>group of users</b> on the same computer. A publisher rule still works after an update, and there's an audit mode.</li>
</ul>
<p>💡 <b>Remember:</b> Same rule for the whole computer = App Control. Different users on one computer = AppLocker.</p>
</details>

---

## Series - Meets the Goal

*All three questions use this scenario. Each one has a different solution. More than one solution can be right, or none. In the real exam you can't go back to these.*

A company uses Microsoft Sentinel. It has 400 Windows servers in Amazon EC2. The servers can open outbound HTTPS connections. Inbound connections are not allowed.

You need to recommend a solution for log collection. The solution must meet the following requirements:

- Windows security events of all 400 servers must be stored in the Microsoft Sentinel workspace.
- Only the event IDs that the detection team selects may be stored.
- The solution must use products that are currently supported by Microsoft.

---

### Question 25

*Series question. Use the series scenario above.*

**Solution:** You connect the servers with Azure Arc, and install the Azure Monitor Agent. You create a data collection rule that uses XPath queries for the selected event IDs.

**Does this meet the requirements?**

- **A.** Yes
- **B.** No

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Arc gives the servers an Azure identity, so the <b>Azure Monitor Agent</b> can run there. The rule <b>filters at the source</b>. Only outbound HTTPS is used.</li>
<li>❌ <b>B.</b> Every requirement is met: events from the servers, filtered, with the current agent.</li>
</ul>
<p>💡 <b>Remember:</b> Not in Azure? Arc first, then the agent, then a data collection rule.</p>
</details>

---

### Question 26

*Series question. Use the series scenario above.*

**Solution:** You configure the Amazon Web Services S3 connector in Microsoft Sentinel for AWS CloudTrail, VPC Flow Logs and Amazon GuardDuty. In the analytics rules, you filter for the selected event IDs.

**Does this meet the requirements?**

- **A.** Yes
- **B.** No

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> These logs describe the <b>AWS account and network</b>. The security events of Windows are not among them.</li>
<li>✅ <b>B.</b> Nothing is collected from <b>inside</b> the servers. A filter in a rule also comes after the data is stored.</li>
</ul>
<p>💡 <b>Remember:</b> Cloud account logs = S3 connector. Windows events = an agent on the machine.</p>
</details>

---

### Question 27

*Series question. Use the series scenario above.*

**Solution:** You connect the servers with Azure Arc. You use Azure Policy to install the Azure Monitor Agent, and to associate the servers with a data collection rule. The rule collects all security events, and has a transformation that discards every event ID that the detection team has not selected.

**Does this meet the requirements?**

- **A.** Yes
- **B.** No

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> A transformation works <b>before the data is stored</b> in the workspace. It sends more data over the network than XPath, but the requirement is about what's stored.</li>
<li>❌ <b>B.</b> It looks less elegant than XPath, but elegance isn't a requirement. In a series, more than one solution can be right.</li>
</ul>
<p>💡 <b>Remember:</b> XPath filters on the server. A transformation filters on the way in. Both keep unwanted events out of the workspace.</p>
</details>

---

## Single Questions Part 2

### Question 28

A travel agency builds a chatbot in Microsoft Foundry. Prompt Shields and content filters are turned on. After the last release, customers could persuade the chatbot to promise free upgrades. The testers had tried 20 questions by hand, and had not found the problem.

Before each release, the team wants to attack the chatbot automatically with many kinds of harmful prompts, measure how many attacks succeed, and compare the result with the last release.

**What should you recommend?**

- **A.** Groundedness detection in Azure AI Content Safety
- **B.** The AI red teaming agent in Microsoft Foundry
- **C.** Threat protection for AI services in Microsoft Defender for Cloud
- **D.** Dynamic application security testing in the release pipeline

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Checks whether an answer fits the <b>sources</b>. It doesn't attack the chatbot.</li>
<li>✅ <b>B.</b> Runs automated attacks and reports an <b>attack success rate</b> for each release.</li>
<li>❌ <b>C.</b> Raises alerts for <b>real</b> attacks in production.</li>
<li>❌ <b>D.</b> Finds web bugs such as cross-site scripting, not weak prompts.</li>
</ul>
<p>💡 <b>Remember:</b> Attack yourself before release = red teaming. Detect others after release = Defender.</p>
</details>

---

### Question 29

A media group has 35 teams with their own subscriptions under one management group. All teams can create Microsoft Foundry resources. Some deploy with GitHub Actions, others with Azure DevOps or in the portal. New subscriptions are created about twice a month.

An AI board checks models for licence terms, safety and data handling. It has approved six models, and will add more. Some teams use other models in projects that end in March, and these projects must be completed.

You need to recommend a solution for the time until March. The solution must meet the following requirements:

- No deployment fails because of its model.
- The board sees each deployment of a model that isn't approved, in existing and future subscriptions.
- The list of approved models is maintained in one place.

**What should you recommend?**

- **A.** A built-in policy for approved models with the effect Audit, assigned to the management group
- **B.** A built-in policy for approved models with the effect Deny, assigned to the management group
- **C.** A built-in policy for approved models with the effect Audit, assigned to each subscription
- **D.** A custom role without the right to deploy models, assigned at the management group

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Nothing is blocked, and every other model appears as <b>non-compliant</b>. The list is a parameter in one place.</li>
<li>❌ <b>B.</b> The near miss. Right <b>after March</b>. Now it would stop projects that must be completed.</li>
<li>❌ <b>C.</b> 35 lists to maintain, and <b>future</b> subscriptions have none.</li>
<li>❌ <b>D.</b> Teams could deploy <b>nothing</b> by themselves, not even approved models.</li>
</ul>
<p>💡 <b>Remember:</b> "Sees" = Audit. "Can't" = Deny. "One place" and "future" = management group.</p>
</details>

---

### Question 30

A company has sensitive data in four places. You need to choose the tool that finds the data, and labels or classifies it.

**Which tool should you use for each place?**

*Match each item with one option. Each option is used once or not at all. Each correct match is worth one point.*

| # | Item | Your answer |
| --- | --- | --- |
| 1 | File shares on Windows servers in the datacentre | |
| 2 | Tables in Azure SQL Database and files in Amazon S3 | |
| 3 | New Word documents, while an employee is typing a customer number | |
| 4 | Four million existing documents in SharePoint and OneDrive | |

**Options**

- **A.** Microsoft Purview Information Protection scanner
- **B.** Microsoft Purview Data Map
- **C.** Default label in a label policy
- **D.** Automatic labeling in the settings of the label
- **E.** Microsoft Purview eDiscovery
- **F.** Auto-labeling policy

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = A, 2 = B, 3 = D, 4 = F</b></p>
<ul>
<li><b>1 → A. Microsoft Purview Information Protection scanner.</b> Installed <b>on-premises</b>, and scans shares.</li>
<li><b>2 → B. Microsoft Purview Data Map.</b> Scans <b>data sources</b> in several clouds and classifies them.</li>
<li><b>3 → D. Automatic labeling in the settings of the label.</b> Works in the <b>app</b>, and can also just recommend a label.</li>
<li><b>4 → F. Auto-labeling policy.</b> Runs in the <b>service</b>, over stored files, without users.</li>
</ul>
<p>💡 <b>Remember:</b> Stored in the cloud, stored on-premises, being typed, or in a database: four places, four tools.</p>
</details>

---

### Question 31

A broker must keep records of trades in Azure Blob Storage. You need to recommend a design that meets the following requirements:

- Each record is kept for seven years. Nobody can change or delete it earlier, including administrators.
- Records that are part of a lawsuit are kept until the lawsuit ends, even after seven years.
- Files that partners upload are checked for malware.

**Which three should you include in the design?**

*Select three. Each correct answer is worth one point.*

- **A.** A legal hold
- **B.** A time-based retention policy in the locked state
- **C.** Microsoft Defender for Storage
- **D.** Blob soft delete and versioning
- **E.** A time-based retention policy in the unlocked state
- **F.** A CanNotDelete lock on the storage account

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A, B and C</b></p>
<ul>
<li>✅ <b>A.</b> Has <b>no end date</b>. It stays until somebody removes it.</li>
<li>✅ <b>B.</b> Locked can't be removed or shortened.</li>
<li>✅ <b>C.</b> Checks <b>each file</b> when it arrives.</li>
<li>❌ <b>D.</b> Bring deleted files back for a while. They don't <b>stop</b> an administrator.</li>
<li>❌ <b>E.</b> For testing. An administrator can still remove it.</li>
<li>❌ <b>F.</b> Protects the <b>account</b>, not the files in it.</li>
</ul>
<p>💡 <b>Remember:</b> Known time = locked retention. Unknown time = legal hold.</p>
</details>

---

### Question 32

You plan to assign a built-in policy with the Deny effect to a management group with 60 subscriptions. Before it blocks anybody, you need to know which existing resources in all 60 subscriptions violate it. The policy definition must not be changed or copied.

**What should you do?**

- **A.** Assign the policy to one test subscription
- **B.** Assign the policy with the enforcement mode Disabled
- **C.** Assign the policy and exclude the 60 subscriptions
- **D.** Assign the policy with an exemption for each subscription

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Shows what happens in the test, not in the <b>60 subscriptions</b>.</li>
<li>✅ <b>B.</b> Also called "do not enforce". Resources are checked and reported, but the Deny effect <b>doesn't act</b>. Later you change one setting.</li>
<li>❌ <b>C.</b> Excluded scopes aren't evaluated at all.</li>
<li>❌ <b>D.</b> Exempt resources aren't evaluated as non-compliant, so you learn nothing.</li>
</ul>
<p>💡 <b>Remember:</b> Test a Deny = enforcement mode. Exemptions and exclusions make you blind.</p>
</details>

---

### Question 33

A construction company moves its planning tool to the multi-tenant Azure App Service. 600 employees open it in a browser from the company network, which is connected to Azure with ExpressRoute. The tool reads data from a SQL Server that stays in the datacentre.

You need to recommend a network design that meets the following requirements:

- The tool must not be reachable from the internet, not even with a sign-in page.
- The connection to SQL Server must not use a public endpoint of an Azure service.
- Minimize costs. An App Service Environment is too expensive.

**What should you use for each direction?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | From the employees to the tool | **A.** Access restrictions for the public addresses of the company<br>**B.** Virtual network integration<br>**C.** A private endpoint, with public network access disabled | |
| 2 | From the tool to SQL Server | **A.** A private endpoint for the tool<br>**B.** Hybrid Connections<br>**C.** Virtual network integration | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = C, 2 = C</b></p>
<ul>
<li><b>1 → C. A private endpoint, with public network access disabled.</b> A private endpoint is for traffic <b>in</b>. With access restrictions, the public endpoint still exists.</li>
<li><b>2 → C. Virtual network integration.</b> Integration is for traffic <b>out</b>, and reaches the datacentre through ExpressRoute. Hybrid Connections use Azure Relay, which is a <b>public</b> endpoint.</li>
</ul>
<p>💡 <b>Remember:</b> In = private endpoint. Out = virtual network integration.</p>
</details>

---

### Question 34

A payment company checks its Azure resources against PCI DSS in the regulatory compliance dashboard of Microsoft Defender for Cloud. It also has 25 internal rules. Recommendations in Defender for Cloud already exist for 20 of them. Management wants to see the internal rules in the same dashboard, as a separate standard. Defender CSPM is enabled.

**What should you recommend?**

- **A.** A governance rule for each internal rule
- **B.** A custom security standard with custom recommendations
- **C.** An additional built-in regulatory standard
- **D.** A custom assessment in Microsoft Purview Compliance Manager

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Gives findings an <b>owner and a date</b>. It isn't a standard.</li>
<li>✅ <b>B.</b> Appears <b>next to PCI DSS</b>, and can mix built-in and custom recommendations.</li>
<li>❌ <b>C.</b> Adds another <b>public</b> standard. It can't contain internal rules.</li>
<li>❌ <b>D.</b> Tasks and evidence in a <b>different</b> tool.</li>
</ul>
<p>💡 <b>Remember:</b> Your own rules next to PCI DSS = custom standard.</p>
</details>

---

### Question 35

You review the protection of backups of a city administration:

- All virtual machines are backed up daily to a Recovery Services vault. Recovery points are kept for 90 days.
- Immutability is enabled on the vault. It is not locked.
- A Resource Guard protects the vault. It is in the same subscription as the vault, and the backup administrators are Owners of this subscription.
- Once a month, a copy of the most important databases is written to an encrypted disk. The disk and its printed recovery key are stored in a bank safe.

**For each statement, select Yes if it is true. Otherwise, select No.**

*Each correct answer is worth one point.*

| # | Statement | Yes | No |
| --- | --- | --- | --- |
| 1 | An attacker with the account of a backup administrator can't shorten the time for which recovery points are kept. | ☐ | ☐ |
| 2 | A backup administrator needs the approval of a second team to turn off immutability. | ☐ | ☐ |
| 3 | The most important databases can be restored after an attack with stolen administrator accounts, but up to one month of data can be lost. | ☐ | ☐ |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = No, 2 = No, 3 = Yes</b></p>
<ul>
<li><b>1. No.</b> While immutability isn't <b>locked</b>, it can be turned off. After that, the time can be shortened.</li>
<li><b>2. No.</b> The Resource Guard asks for approval, but the same people own the vault <b>and</b> the guard. Nobody else has to agree.</li>
<li><b>3. Yes.</b> The disk is <b>offline</b>. No account can reach it, but the copy can be a month old.</li>
</ul>
<p>💡 <b>Remember:</b> Enabled isn't locked. And a second key in the same pocket isn't a second key.</p>
</details>

---

### Question 36

You plan two emergency access accounts for a Microsoft Entra tenant that is synchronized with Active Directory. Administrators normally use Microsoft Authenticator and PIM. Microsoft requires multifactor authentication for its admin portals.

**Which two recommendations should you follow?**

*Select two. Each correct answer is worth one point.*

- **A.** Create cloud-only accounts with a permanent Global Administrator assignment
- **B.** Register Microsoft Authenticator on the phones of two administrators
- **C.** Register FIDO2 security keys, and store them in separate safe places
- **D.** Exclude the accounts from multifactor authentication with a very long password
- **E.** Create synchronized accounts with an eligible Global Administrator assignment

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A and C</b></p>
<ul>
<li>✅ <b>A.</b> They work if <b>AD, federation or PIM approval</b> isn't available.</li>
<li>❌ <b>B.</b> Depends on <b>one person and one phone</b>, and on the same method as all other accounts.</li>
<li>✅ <b>C.</b> Meets the MFA requirement <b>without a phone</b>, and uses another method than the normal accounts.</li>
<li>❌ <b>D.</b> Was common earlier. Now the portals <b>demand</b> MFA from these accounts too.</li>
<li>❌ <b>E.</b> Depends on <b>AD</b> and on PIM, which may be part of the emergency.</li>
</ul>
<p>💡 <b>Remember:</b> Cloud-only, permanent, MFA without a phone, and an alert for each sign-in.</p>
</details>

---

### Question 37

The owner of one ordering application wants to answer questions about its design, and get a ranked list of improvements for security, reliability, cost, operations and performance.

**What should you use?**

- **A.** Azure landing zone review
- **B.** Cloud Adoption Security Review
- **C.** Azure Well-Architected Review
- **D.** Azure Advisor score

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Checks the <b>platform</b> on which applications run.</li>
<li>❌ <b>B.</b> Looks at the security of the <b>whole cloud adoption</b>, not one application.</li>
<li>✅ <b>C.</b> An assessment for <b>one workload</b> with questions on all five pillars.</li>
<li>❌ <b>D.</b> Looks at <b>deployed resources</b> without asking anything about the design.</li>
</ul>
<p>💡 <b>Remember:</b> One workload, five pillars, questions = Well-Architected Review.</p>
</details>

---

### Question 38

An employee of a building company created a fake supplier, and later approved payments to it. The employee had worked in purchasing first, and had moved to accounting. The old rights were never removed.

Access to the finance system is given with two access packages in Microsoft Entra entitlement management: Create supplier, and Approve payment. Each has an approver.

You need to recommend a solution that meets the following requirements:

- The system must refuse a request when the person already has the other package, even if an approver would agree.
- Old rights must be removed if nobody confirms them.

**Which two settings should you recommend for the access packages?**

*Select two. Each correct answer is worth one point.*

- **A.** Separation of duties with incompatible access packages
- **B.** Verified ID checks during the request
- **C.** Requestor justification
- **D.** A second approval stage
- **E.** Access reviews of the assignments

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A and E</b></p>
<ul>
<li>✅ <b>A.</b> The second request is <b>refused by the system</b>, whatever the approver thinks.</li>
<li>❌ <b>B.</b> Prove who the person is. The employee <b>was</b> the right person.</li>
<li>❌ <b>C.</b> Writes down a reason. Nothing is refused.</li>
<li>❌ <b>D.</b> Another person could miss the same thing. It must be <b>refused</b>, not checked twice.</li>
<li>✅ <b>E.</b> Old rights <b>disappear</b> if nobody confirms them.</li>
</ul>
<p>💡 <b>Remember:</b> Two rights that must never meet = separation of duties.</p>
</details>

---

### Question 39

20,000 devices connect to Azure IoT Hub through the Device Provisioning Service. They use X.509 certificates and one enrollment group. One device was stolen while it was connected. You need to lock it out now and in the future. The other devices must not be affected.

**Which two actions should you take?**

*Select two. Each correct answer is worth one point.*

- **A.** Create a disabled individual enrollment for the certificate of the device
- **B.** Delete the intermediate certificate from the Device Provisioning Service
- **C.** Disable the enrollment group
- **D.** Regenerate the shared access keys of the IoT hub
- **E.** Disable the device in the identity registry of the IoT hub

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A and E</b></p>
<ul>
<li>✅ <b>A.</b> An individual entry counts <b>before</b> the group, so this one device can't register again.</li>
<li>❌ <b>B.</b> Breaks the chain for the whole group.</li>
<li>❌ <b>C.</b> Locks out <b>all</b> devices that register.</li>
<li>❌ <b>D.</b> The device uses a <b>certificate</b>, not these keys.</li>
<li>✅ <b>E.</b> Stops the connection it has <b>now</b>. Without this, it stays connected.</li>
</ul>
<p>💡 <b>Remember:</b> Two doors: provisioning (coming back) and IoT Hub (connected now). Close both.</p>
</details>

---

### Question 40

A consulting company has 1,100 employees with Microsoft 365 E5. 800 of them have a company laptop that is enrolled in Microsoft Intune. The others use personal Windows 11 computers to work with files in SharePoint Online. An agreement with the works council says that personal computers must not be enrolled in device management.

Last year, an employee's private computer was infected, and client files were copied from its download folder.

You need to recommend a solution that meets the following requirements for personal computers:

- Work files can be opened in the browser only, in a protected work profile.
- Downloads, and copying text into private programs, are blocked.
- Access stops if the computer has a serious security threat.

**What should you recommend together with Conditional Access?**

- **A.** Session policies in Microsoft Defender for Cloud Apps
- **B.** App-enforced restrictions in SharePoint Online
- **C.** Compliance policies for Windows
- **D.** App protection policies for Microsoft Edge

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Can block downloads and copying in a session, but don't check the computer for <b>threats</b> or need a work profile.</li>
<li>❌ <b>B.</b> Can limit to the browser without download. They don't protect copied text or check for threats.</li>
<li>❌ <b>C.</b> The near miss. They check the threat level, but need <b>enrollment</b>.</li>
<li>✅ <b>D.</b> Protect the <b>work profile in Edge</b>: no download, no copying out, and a check of the computer's health. No enrollment.</li>
</ul>
<p>💡 <b>Remember:</b> Personal phone = app protection. Personal Windows PC = app protection <b>for Edge</b>.</p>
</details>

---

### Question 41

Every month, the board wants to see how well the company is protected against ransomware: one score, the trend, the target, and the measures with the greatest effect. The view must include identities, devices and cloud resources.

**What should you use?**

- **A.** A threat analytics report in Microsoft Defender XDR
- **B.** The secure score in Microsoft Defender for Cloud
- **C.** An attack path in Microsoft Security Exposure Management
- **D.** An initiative in Microsoft Security Exposure Management

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Explains <b>an attacker</b> and whether you're affected.</li>
<li>❌ <b>B.</b> Covers cloud resources only, and isn't about ransomware.</li>
<li>❌ <b>C.</b> Shows <b>one way</b> to one important asset. It has no score for the board.</li>
<li>✅ <b>D.</b> Collects metrics for <b>one topic</b>, with score, target and history.</li>
</ul>
<p>💡 <b>Remember:</b> One topic, one score, one target = initiative.</p>
</details>

---

### Question 42

A power company has offices, 900 company phones, and a control network with PLCs. You want to measure the detection coverage in Microsoft Sentinel with MITRE ATT&CK.

**For each statement, select Yes if it is true. Otherwise, select No.**

*Each correct answer is worth one point.*

| # | Statement | Yes | No |
| --- | --- | --- | --- |
| 1 | The Enterprise matrix covers techniques that change the logic of a PLC. | ☐ | ☐ |
| 2 | The MITRE ATT&CK page in Microsoft Sentinel can show techniques for which no analytics rule is active. | ☐ | ☐ |
| 3 | When one analytics rule is active for a technique, all ways to use this technique are detected. | ☐ | ☐ |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = No, 2 = Yes, 3 = No</b></p>
<ul>
<li><b>1. No.</b> Attacks on control processes are in the <b>ICS</b> matrix.</li>
<li><b>2. Yes.</b> It shows the coverage of your active rules, so you see the <b>gaps</b>.</li>
<li><b>3. No.</b> One rule finds <b>one way</b> of using a technique. Coverage on the map isn't proof of quality.</li>
</ul>
<p>💡 <b>Remember:</b> Three matrices: Enterprise, Mobile, ICS. A coloured box means "something", not "everything".</p>
</details>

---

### Question 43

A recommendation in Microsoft Defender for Cloud says that 40 virtual machines need a solution for vulnerability assessment. A product from another vendor scans these machines every day, but Defender for Cloud doesn't recognize it. The machines must not lower the secure score. The decision must be checked again after one year.

**What should you create?**

- **A.** An exemption with the category Waiver and an expiration date
- **B.** A governance rule with a grace period of one year
- **C.** An exemption with the category Mitigated and an expiration date
- **D.** A disable rule for the findings of the recommendation

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> The near miss. Means that you <b>accept the risk</b>. Here there's no open risk to accept.</li>
<li>❌ <b>B.</b> Sets an owner and a date. It says that the work still has to be <b>done</b>.</li>
<li>✅ <b>C.</b> The problem is <b>solved with another tool</b>. After a year, the recommendation comes back.</li>
<li>❌ <b>D.</b> Hides single <b>findings</b> of a scan. It doesn't take the machines out of the recommendation.</li>
</ul>
<p>💡 <b>Remember:</b> Waiver = we live with it. Mitigated = we solved it differently.</p>
</details>

---

### Question 44

A company allows access to Exchange Online only from the public IP addresses of its offices. A Conditional Access policy blocks all other locations. Continuous access evaluation is active with its default settings.

Employees at home use a VPN. Only the traffic to Microsoft Entra ID goes through the VPN and leaves from an office address. The traffic to Exchange Online goes directly from the home network. An auditor finds that employees at home can read mail without an interruption.

You need to make sure that Exchange Online refuses requests from addresses that are not allowed. Users in the office must not have to sign in more often.

**What should you recommend?**

- **A.** A sign-in risk policy that blocks access
- **B.** Strict location enforcement in continuous access evaluation
- **C.** Token protection for sign-in sessions
- **D.** A sign-in frequency of one hour

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Looks for unusual <b>sign-ins</b>. These sign-ins come from an office address.</li>
<li>✅ <b>B.</b> Exchange Online compares the address of <b>each request</b> with the policy. By default, it's tolerant when Entra ID sees an allowed address and Exchange Online sees another one. Microsoft Learn still marks this option as preview.</li>
<li>❌ <b>C.</b> Ties the token to a <b>device</b>. These are the right devices, in the wrong place.</li>
<li>❌ <b>D.</b> Each new sign-in goes through the VPN again and is <b>allowed</b>. And users in the office would sign in more often.</li>
</ul>
<p>💡 <b>Remember:</b> Entra ID sees one address, the app sees another = strict location enforcement.</p>
</details>

---

### Question 45

An email with a clean link reached 300 mailboxes in the morning. At noon, the website behind the link was changed, and now steals passwords. The emails must be removed from the mailboxes automatically.

**Which feature does this?**

- **A.** Safe Links
- **B.** Threat Explorer
- **C.** Zero-hour auto purge
- **D.** Dynamic Delivery in Safe Attachments

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Blocks the <b>click</b>. The email stays in the mailbox.</li>
<li>❌ <b>B.</b> An <b>analyst</b> searches and removes mail by hand.</li>
<li>✅ <b>C.</b> Acts <b>after delivery</b>, when Microsoft learns that an email is harmful.</li>
<li>❌ <b>D.</b> Delivers a mail while its <b>attachment</b> is still checked. There's no attachment here.</li>
</ul>
<p>💡 <b>Remember:</b> Before delivery = filter. At the click = Safe Links. Already in the mailbox = ZAP.</p>
</details>

---

## Score Yourself

Count a question only if **every** part is right. Log misses **and lucky guesses** in the error log of the [[Study Plan]].

| Domain | Questions | Your score |
| --- | --- | --- |
| **1. Best practices and priorities** | 5, 14, 16, 19, 23, 28, 29, 32, 35, 37 | ___ / 10 |
| **2. Operations, identity and compliance** | 1, 4, 11, 13, 25, 26, 27, 34, 36, 38, 42, 44 | ___ / 12 |
| **3. Infrastructure** | 6, 8, 9, 10, 12, 15, 17, 21, 24, 33, 39, 41, 43 | ___ / 13 |
| **4. Applications and data** | 2, 3, 7, 18, 20, 22, 30, 31, 40, 45 | ___ / 10 |

| Total | What it means |
| --- | --- |
| **36 or more** | Ready at this level. Repeat only the misses |
| **30–35** | Close. Read the notes for your weakest domain |
| **Under 30** | Go back to the notes first, then try the next set |

This is a study guide, not a forecast of your exam score.

---

## What to Read for Each Question

| Question | Domain | Notes |
| --- | --- | --- |
| 1 | 2 | [[Azure Policy]] · [[Azure Policy Scope]] · [[Compliance and Privacy]] |
| 2 | 4 | [[Key Vault]] · [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] |
| 3 | 4 | [[AI and Copilot Security Architecture]] · [[Data Security Posture Management (DSPM)]] · [[Securing Microsoft 365]] |
| 4 | 2 | [[Network Watcher and Lighthouse]] · [[Microsoft Sentinel]] · [[Sentinel Workspaces]] |
| 5 | 1 | [[Azure Site Recovery]] · [[Ransomware Resiliency and BCDR]] · [[Azure Storage Redundancy]] |
| 6 | 3 | [[Azure SQL Security]] · [[Cloud Workload Protection (CWPP)]] · [[Azure Arc]] |
| 7 | 4 | [[Managed Identities]] · [[Workload Identity Federation]] · [[Azure Arc]] · [[Key Vault]] |
| 8 | 3 | [[Azure Arc]] · [[Container and Kubernetes Security]] |
| 9 | 3 | [[ACR Tasks]] · [[Container and Kubernetes Security]] |
| 10 | 3 | [[Cloud Workload Protection (CWPP)]] · [[Azure Storage Security]] · [[Container and Kubernetes Security]] |
| 11 | 2 | [[CSPM and CWPP]] · [[Securing Privileged Access]] |
| 12 | 3 | [[OT and ICS Security]] · [[Securing Server and Client Endpoints]] |
| 13 | 2 | [[External Identities (B2B and B2C)]] · [[Identity as the Security Perimeter]] |
| 14 | 1 | [[Microsoft Azure Backup Server (MABS)]] · [[Azure Backup]] · [[Ransomware Resiliency and BCDR]] |
| 15 | 3 | [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] · [[Securing IaaS and PaaS Services]] |
| 16 | 1 | [[Azure Update Manager]] · [[Azure Arc]] · [[Security Updates and Patch Management]] |
| 17 | 3 | [[Azure Virtual Network Manager]] · [[Network Security Group]] |
| 18 | 4 | [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] · [[Azure SQL Security]] |
| 19 | 1 | [[Microsoft Cloud Security Benchmark (MCSB)]] |
| 20 | 4 | [[Data Security Posture Management (DSPM)]] · [[CSPM and CWPP]] |
| 21 | 3 | [[Global Secure Access]] · [[Evaluating Network Security and SSE Solutions]] · [[Conditional Access]] |
| 22 | 4 | [[Securing AI Services (Microsoft Foundry)]] · [[AI and Copilot Security Architecture]] · [[Data Classification and Protection]] |
| 23 | 1 | [[Attack Chain Models]] · [[Insider Risk Management]] · [[DevOps Security]] |
| 24 | 3 | [[App Control for Business and AppLocker]] · [[Intune]] · [[Securing Server and Client Endpoints]] |
| 25 | 2 | [[Azure Security Logging]] · [[Azure Arc]] · [[Microsoft Sentinel]] |
| 26 | 2 | [[Azure Security Logging]] · [[Azure Arc]] · [[Microsoft Sentinel]] |
| 27 | 2 | [[Azure Security Logging]] · [[Azure Arc]] · [[Microsoft Sentinel]] |
| 28 | 1 | [[Securing AI Services (Microsoft Foundry)]] · [[AI and Copilot Security Architecture]] |
| 29 | 1 | [[AI and Copilot Security Architecture]] · [[Azure Policy]] · [[Securing AI Services (Microsoft Foundry)]] |
| 30 | 4 | [[Data Classification and Protection]] · [[Sensitivity Labels]] · [[Purview]] |
| 31 | 4 | [[Azure Storage Security]] · [[Cloud Workload Protection (CWPP)]] |
| 32 | 1 | [[Azure Policy]] · [[Azure Landing Zones]] |
| 33 | 3 | [[Azure App Service]] · [[Private Link]] · [[Securing IaaS and PaaS Services]] |
| 34 | 2 | [[Assigning Regulatory Compliance Standards]] · [[Microsoft Defender for Cloud]] · [[Azure Policy]] |
| 35 | 1 | [[Immutable Vault vs Resource Lock]] · [[Azure Backup]] · [[Ransomware Resiliency and BCDR]] |
| 36 | 2 | [[Privileged Account Hardening]] · [[Conditional Access Design and Deployment]] · [[Authentication Methods and Strengths]] |
| 37 | 1 | [[Azure Well-Architected Framework (WAF)]] · [[Cloud Adoption Security Review (CASR)]] · [[Frameworks Cheat Sheet]] |
| 38 | 2 | [[Entitlement Management]] · [[Microsoft Entra ID Governance]] |
| 39 | 3 | [[IoT Device Authentication and Transport Security]] |
| 40 | 4 | [[Intune]] · [[Conditional Access]] · [[Securing Server and Client Endpoints]] |
| 41 | 3 | [[Microsoft Security Exposure Management]] |
| 42 | 2 | [[Attack Chain Models]] · [[Security Operations]] · [[OT and ICS Security]] |
| 43 | 3 | [[Defender for Cloud Recommendations]] · [[Security Posture Assessments]] |
| 44 | 2 | [[Continuous Access Evaluation]] · [[Conditional Access]] |
| 45 | 4 | [[Microsoft Defender for Office 365]] |

---

## Related

- [[Exam MCQ Sets]] — how to use the sets
- [[MCQ Set 1]] · [[MCQ Set 2]]
- [[MCQ Practice]] — 45 more questions, sorted by topic
- [[CertCrush Ten Traps - Worked Examples]] · [[Answering Design Questions]]
- [[Exam Objectives]]
