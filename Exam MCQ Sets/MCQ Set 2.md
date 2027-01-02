---
tags:
  - sc100
type: practice
aliases:
  - Exam Set 2
---

# MCQ Set 2

> [!IMPORTANT]
> - **45 questions, 80 minutes, no notes.** Write down all answers before you open any.
> - **One case study** (a game studio), **one series**, and a mix of single answers, choices per row, matching, ordering and yes/no statements.
> - **The domain isn't shown,** just like in the exam. The table at the end shows it, with the notes to read.
> - **Exam trap:** the strongest option often breaks a **limit** in the story: a tier, a licence, a team that can't run it. Check every requirement again at the end.

All questions are original. None of them is a real exam question.

| Part | Questions |
| --- | --- |
| [[#Single Questions Part 1\|Single Questions Part 1]] | 1–18 |
| [[#Series - Meets the Goal\|Series - Meets the Goal]] | 19–21 |
| [[#Single Questions Part 2\|Single Questions Part 2]] | 22–39 |
| [[#Case Study - Corvane Studios\|Case Study - Corvane Studios]] | 40–45 |

---

## Single Questions Part 1

### Question 1

An insurance company replaced its VPN with Microsoft Entra Private Access. Employees who work from home reach the Windows file servers in the datacentre through Private Access, and Conditional Access requires multifactor authentication. In the office, laptops connect directly to the same file servers with Kerberos.

In a test, an auditor signed in to an office computer with a known password, and opened the files of the claims department without a second factor.

You need to require multifactor authentication for the file servers in the office too. The file servers can't be changed, and the file traffic must stay in the office.

**What should you recommend?**

- **A.** Microsoft Entra Private Access sensors on the domain controllers
- **B.** Windows Hello for Business with cloud Kerberos trust
- **C.** Microsoft Defender for Identity sensors on the domain controllers
- **D.** Microsoft Entra application proxy with Kerberos constrained delegation

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> The sensor checks requests for <b>Kerberos tickets</b>, so Conditional Access also counts inside the office.</li>
<li>❌ <b>B.</b> Gives employees a strong way to sign in. But the <b>password still works</b>, and that's what the auditor used.</li>
<li>❌ <b>C.</b> The near miss. Same place, other job: it <b>detects</b> attacks and doesn't ask for MFA.</li>
<li>❌ <b>D.</b> For <b>web</b> apps, not for file shares.</li>
</ul>
<p>💡 <b>Remember:</b> MFA for Kerberos in the office = Private Access on the domain controllers.</p>
</details>

---

### Question 2

A food producer buys Microsoft 365 licences from a partner that also manages its tenant. Five years ago, the partner received delegated administration privileges. All 90 support engineers of the partner can act as Global Administrator at any time. Last month, the partner was attacked, and two of its other customers were affected.

The partner must still be able to reset passwords, manage Exchange Online and read service health. Access must end after a fixed period unless it is renewed, and the producer must not manage accounts for the engineers.

**What should you recommend?**

- **A.** Guest accounts with eligible roles in PIM
- **B.** Granular delegated admin privileges (GDAP)
- **C.** Azure Lighthouse
- **D.** Delegated administration privileges, with MFA for the engineers

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> The near miss. The roles could be right, but the producer must <b>manage 90 accounts</b>.</li>
<li>✅ <b>B.</b> Gives <b>chosen roles for a limited time</b> to groups in the partner's tenant. This is a supply chain risk, so you cut what the partner can do.</li>
<li>❌ <b>C.</b> Delegates <b>Azure resources</b>, not Microsoft 365 or Entra administration.</li>
<li>❌ <b>D.</b> Makes stolen accounts harder to use. 90 people are still Global Administrators, forever.</li>
</ul>
<p>💡 <b>Remember:</b> Partner + Microsoft 365 tenant = GDAP. Partner + Azure subscriptions = Lighthouse.</p>
</details>

---

### Question 3

A health app stores measurements in Azure Cosmos DB for NoSQL. Eleven services on Azure Container Apps use the account. Each service has its own container with data. All services use the primary key of the account, which is stored in their settings. The account has a private endpoint, and public network access is disabled.

A developer who left the company in March still had a copy of the key in a notebook.

You need to recommend a solution that meets the following requirements:

- Each service can use only its own container.
- Nobody can use account keys anymore.
- No credentials are stored.

**Which two actions should you recommend?**

*Select two. Each correct answer is worth one point.*

- **A.** Disable local authentication on the account
- **B.** Store the primary key in Azure Key Vault with automatic rotation
- **C.** Assign the Azure role Cosmos DB Operator to managed identities
- **D.** Create resource tokens for each service
- **E.** Assign Cosmos DB data plane roles to managed identities

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A and E</b></p>
<ul>
<li>✅ <b>A.</b> The <b>keys stop working</b>, also keys that leaked earlier.</li>
<li>❌ <b>B.</b> All services still share <b>full rights</b>.</li>
<li>❌ <b>C.</b> Manages the <b>account</b>. It can't read data, and it isn't limited to a container.</li>
<li>❌ <b>D.</b> Limits rights, but it still depends on the <b>primary key</b>.</li>
<li>✅ <b>E.</b> Cosmos DB has its <b>own data roles</b>, and they can be limited to one container.</li>
</ul>
<p>💡 <b>Remember:</b> Management role ≠ data role. And switch off the keys at the end.</p>
</details>

---

### Question 4

Employees use Microsoft 365 Copilot. Files with the label Highly Confidential are stored in many SharePoint sites. Copilot must not use the content of these files in its answers. People with rights to the files must still be able to open and edit them.

**What should you configure?**

- **A.** Encryption with co-author rights in the label Highly Confidential
- **B.** Restricted Content Discovery for the SharePoint sites
- **C.** A data loss prevention policy for the Microsoft 365 Copilot location
- **D.** An Insider Risk Management policy for risky AI usage

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Copilot follows the user's rights. With the right to copy, it still uses the files for <b>these users</b>.</li>
<li>❌ <b>B.</b> Works on whole <b>sites</b>, not on labelled files in many sites.</li>
<li>✅ <b>C.</b> A rule for the <b>label</b> keeps the content out of answers. Nothing changes for people.</li>
<li>❌ <b>D.</b> <b>Detects</b> risky behaviour. It doesn't keep content out of answers.</li>
</ul>
<p>💡 <b>Remember:</b> Keep labelled files out of Copilot = DLP. Keep a whole site out = Restricted Content Discovery.</p>
</details>

---

### Question 5

A payment company has nine administrators who work from home three days a week. They manage Azure subscriptions, and Windows servers on Azure virtual machines without public IP addresses. Each administrator has one laptop for mail, websites and administration.

In April, malware on a laptop waited until the administrator had signed in with a security key, and then used the open session.

You need to make sure that a compromised everyday laptop can't lead to an administrative session. The company can buy hardware and cloud services, but doesn't want to maintain new servers.

**What should you recommend for the administrators?**

- **A.** Just-in-time virtual machine access and Azure Bastion
- **B.** Separate administrator accounts in PIM and Azure Bastion
- **C.** Windows 365 Cloud PCs for administration and Azure Bastion
- **D.** Privileged access workstations and Azure Bastion

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> The servers are well protected, but the session still starts on the <b>infected</b> laptop.</li>
<li>❌ <b>B.</b> Two accounts on the <b>same device</b>. The malware waits for the activation.</li>
<li>❌ <b>C.</b> The near miss. The Cloud PC is clean, but it's opened from the everyday laptop, so the <b>laptop</b> controls the keyboard and the screen.</li>
<li>✅ <b>D.</b> The everyday laptop <b>can't start</b> an administrative session at all. Bastion is managed, and the servers need no public address.</li>
</ul>
<p>💡 <b>Remember:</b> A safe session needs a safe start. The device comes first.</p>
</details>

---

### Question 6

A holding company buys about six small companies a year. After each purchase, nobody has a complete list of websites, domains and servers that are visible on the internet. You know only the name of the company and its main domain.

**What should you use to find the assets?**

- **A.** Microsoft Security Exposure Management
- **B.** Microsoft Defender Vulnerability Management
- **C.** Microsoft Defender External Attack Surface Management
- **D.** Microsoft Defender for Cloud with agentless scanning

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Connects what your Microsoft tools <b>already know</b> into attack paths. It doesn't search the internet from one domain name.</li>
<li>❌ <b>B.</b> Checks devices that are already <b>onboarded</b>.</li>
<li>✅ <b>C.</b> Starts with a <b>seed</b>, such as a domain, and finds connected assets from the outside.</li>
<li>❌ <b>D.</b> Needs access to <b>known</b> subscriptions or accounts.</li>
</ul>
<p>💡 <b>Remember:</b> You know only a name and a domain = EASM.</p>
</details>

---

### Question 7

A company follows Microsoft's enterprise access model. You review how four people work:

- The first administrator manages Conditional Access and domain controllers, and uses a dedicated privileged access workstation with a separate account.
- The second administrator manages application servers. From a normal laptop, which is also used for mail, this person opens a jump server that requires multifactor authentication.
- The third person works on the help desk, and can reset the passwords of all users, including the accounts of administrators.
- The fourth person manages the software distribution system that installs programs on all computers, including domain controllers. The account is classified as management plane.

**For each statement, select Yes if it is true. Otherwise, select No.**

*Each correct answer is worth one point.*

| # | Statement | Yes | No |
| --- | --- | --- | --- |
| 1 | The jump server with multifactor authentication protects the application servers if the laptop of the second administrator has malware. | ☐ | ☐ |
| 2 | The help desk employee can obtain control plane access. | ☐ | ☐ |
| 3 | The software distribution system should be classified as control plane. | ☐ | ☐ |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = No, 2 = Yes, 3 = Yes</b></p>
<ul>
<li><b>1. No.</b> The <b>clean source principle</b>: the laptop controls the session. Malware on it can use the jump server too.</li>
<li><b>2. Yes.</b> Who can <b>reset</b> the first administrator's password can become that person. Help desk roles must not reach administrators.</li>
<li><b>3. Yes.</b> It can run code on <b>domain controllers</b>, so it has the same power.</li>
</ul>
<p>💡 <b>Remember:</b> Don't ask for the job title. Ask what they could control.</p>
</details>

---

### Question 8

A company uses an Azure SQL database, a web app that runs a custom container image in Azure App Service, and an AKS cluster with Linux node pools. The cluster auto-upgrade channel and the node OS upgrade channel are both set to None.

**For each statement, select Yes if it is true. Otherwise, select No.**

*Each correct answer is worth one point.*

| # | Statement | Yes | No |
| --- | --- | --- | --- |
| 1 | Microsoft updates the operating system packages inside the container image of the web app. | ☐ | ☐ |
| 2 | The company must start or schedule the upgrade of the AKS cluster to new node images. | ☐ | ☐ |
| 3 | The company must install security updates for the database engine of the Azure SQL database. | ☐ | ☐ |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = No, 2 = Yes, 3 = No</b></p>
<ul>
<li><b>1. No.</b> Microsoft patches the <b>host</b>. What's inside your own image is yours, so you must build a new one.</li>
<li><b>2. Yes.</b> Microsoft provides the images. With both channels set to None, the <b>customer</b> starts the upgrade.</li>
<li><b>3. No.</b> Azure SQL Database is <b>PaaS</b>. Microsoft patches the engine. It would be true for SQL Server on a virtual machine.</li>
</ul>
<p>💡 <b>Remember:</b> Microsoft patches the platform. Your code and your images are always yours.</p>
</details>

---

### Question 9

An online shop runs 40 apps in one AKS cluster with 12 nodes. All pods share the same nodes and the same outbound IP address. The cluster uses Azure CNI powered by Cilium. Each app has its own namespace and its own team. Azure Firewall in the hub allows the domain of a payment provider, because the payment app needs it. In a security test, the pod of a newsletter app could call the payment provider too.

You need to make sure that only the pods of the payment app can connect to the payment provider. The provider changes its IP addresses without notice.

**What should you recommend?**

- **A.** An application rule in Azure Firewall with the node subnet as the source
- **B.** A network policy with FQDN filtering in Advanced Container Networking Services
- **C.** A network security group with an application security group for the payment app
- **D.** A Kubernetes network policy with the IP addresses of the provider

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Understands names, but all pods have the <b>same address</b> there, so it can't tell them apart.</li>
<li>✅ <b>B.</b> Works <b>per pod</b>, and understands domain names.</li>
<li>❌ <b>C.</b> Sees network interfaces of nodes, not pods, and doesn't understand domain names.</li>
<li>❌ <b>D.</b> Per pod, but based on <b>addresses</b>, which can change at any time.</li>
</ul>
<p>💡 <b>Remember:</b> Which pod = network policy. Which name = needs FQDN filtering. Here you need both.</p>
</details>

---

### Question 10

A travel company has 90 repositories in GitHub and 140 in Azure DevOps. Infrastructure is described in Bicep and Terraform. Microsoft Defender for Cloud usually finds misconfigurations after deployment. They are corrected by hand, and the next deployment brings them back.

The company uses Defender CSPM, and has GitHub Code Security for its GitHub repositories. You need to recommend a solution that meets the following requirements:

- Developers must see misconfigurations of templates in the pull request.
- The security team must see the findings for all repositories next to the findings for running resources.

**What should you recommend?**

- **A.** Azure Policy with the Deny effect
- **B.** DevOps security in Defender for Cloud
- **C.** Governance rules in Defender for Cloud
- **D.** GitHub Advanced Security for Azure DevOps

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Stops a bad deployment, but developers see it <b>at the end</b>, not in the pull request.</li>
<li>✅ <b>B.</b> Connects <b>both</b> systems, scans the templates, adds notes to pull requests, and shows everything next to the cloud resources.</li>
<li>❌ <b>C.</b> Give each finding an <b>owner and a due date</b>. The finding still comes after deployment.</li>
<li>❌ <b>D.</b> The near miss. Good for the 140 repositories, but the findings stay in <b>each platform</b>, and its focus is code, secrets and packages.</li>
</ul>
<p>💡 <b>Remember:</b> Fix the template, not the resource.</p>
</details>

---

### Question 11

You can review one of four applications this month. The company ranks applications first by business importance and sensitivity of data, then by exposure, and then by the damage they can do to other systems.

| App | Importance | Data | Exposure | Other facts |
| --- | --- | --- | --- | --- |
| App1 | Low | None | Internet | Known vulnerability with a CVSS score of 9.8, no connection to other systems |
| App2 | High | Contracts and bank details | Internet | Writes to the finance system, last review four years ago |
| App3 | High | Salaries | Internal, 12 users | Reviewed three months ago, all findings closed |
| App4 | Medium | Customer data, anonymized | Internet | Uses an old reporting tool, never reviewed |

**Which application should you review first?**

- **A.** App2
- **B.** App1
- **C.** App4
- **D.** App3

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Important, sensitive, open to the internet, and a <b>way into the finance system</b>.</li>
<li>❌ <b>B.</b> The highest score, but low importance, no data and no connections. <b>Patch it or switch it off</b>, without a full review.</li>
<li>❌ <b>C.</b> Exposed and never reviewed, so it comes <b>second</b>. Its importance and its data rank lower.</li>
<li>❌ <b>D.</b> Very sensitive, but internal and just reviewed.</li>
</ul>
<p>💡 <b>Remember:</b> A high CVSS score is about one bug. Risk is about what the bug leads to.</p>
</details>

---

### Question 12

A warehouse uses 400 company-owned Android scanners. Three shifts share them. They run only one scanning app, and nobody signs in with a personal account.

**Which enrollment should you recommend in Microsoft Intune?**

- **A.** Android Enterprise corporate-owned with a work profile
- **B.** Android Enterprise fully managed
- **C.** Android Enterprise dedicated devices
- **D.** Android Enterprise personally owned with a work profile

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> For a company device of one person, with a <b>private side</b>.</li>
<li>❌ <b>B.</b> For a company device that belongs to <b>one person</b> and is used for work only.</li>
<li>✅ <b>C.</b> For <b>company-owned, shared devices with one purpose</b>, also called kiosk devices.</li>
<li>❌ <b>D.</b> For <b>private</b> phones with a protected work area.</li>
</ul>
<p>💡 <b>Remember:</b> One app, many people = dedicated.</p>
</details>

---

### Question 13

A hotel group signed recovery targets for three systems. You review the current design and the results of the last test.

| System | Agreed RPO | Agreed RTO | Current design | Last test |
| --- | --- | --- | --- | --- |
| Reservations | 15 minutes | 1 hour | Azure Site Recovery to a second region, in a recovery plan | Running after 40 minutes, 5 minutes of data lost |
| Door locks | 24 hours | 2 hours | Daily Azure Backup to a geo-redundant vault | Restored after 7 hours |
| Guest photos | 24 hours | 3 days | Geo-redundant storage account, no backup | Never tested |

**For each statement, select Yes if it is true. Otherwise, select No.**

*Each correct answer is worth one point.*

| # | Statement | Yes | No |
| --- | --- | --- | --- |
| 1 | If the region fails, the reservations system meets both of its targets. | ☐ | ☐ |
| 2 | The door lock system can meet its targets if the backup frequency is increased to every four hours. | ☐ | ☐ |
| 3 | If ransomware encrypts the guest photos, the company can restore them from the second region. | ☐ | ☐ |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = Yes, 2 = No, 3 = No</b></p>
<ul>
<li><b>1. Yes.</b> 5 minutes is less than 15, and 40 minutes is less than one hour.</li>
<li><b>2. No.</b> The RPO is fine already. The <b>RTO</b> fails: 7 hours instead of 2. More backups don't make the restore faster.</li>
<li><b>3. No.</b> Replication copies the encrypted files too. It <b>isn't a backup</b>.</li>
</ul>
<p>💡 <b>Remember:</b> Check both numbers, then check the kind of disaster.</p>
</details>

---

### Question 14

A retailer works with 60 suppliers. Some of them use Microsoft Entra ID, and others have only an email address. Employees of the suppliers need an ordering app, a SharePoint site, and files in Microsoft Teams. They must sign in with the account they already have, or with a one-time passcode. The retailer must not manage passwords for them.

**What should you use?**

- **A.** Microsoft Entra Verified ID
- **B.** Microsoft Entra External ID in an external tenant
- **C.** Azure Active Directory B2C
- **D.** Microsoft Entra External ID in the workforce tenant

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Checks <b>proofs</b>, such as a degree or an employer. It doesn't give access to SharePoint.</li>
<li>❌ <b>B.</b> The near miss. Made for <b>customers</b> of an app that you publish. SharePoint and Teams of the employees aren't there.</li>
<li>❌ <b>C.</b> Was made for customers too, and <b>new customers</b> can no longer buy it.</li>
<li>✅ <b>D.</b> Suppliers become <b>guests</b> next to the employees, so SharePoint and Teams work. They keep their own sign-in.</li>
</ul>
<p>💡 <b>Remember:</b> Partner = guest in the workforce tenant. Customer = external tenant.</p>
</details>

---

### Question 15

A company has Microsoft 365 E5. It uses Microsoft Defender XDR, and Microsoft Sentinel in the Microsoft Defender portal. Firewalls from another vendor and AWS CloudTrail send logs to Microsoft Sentinel.

You need to recommend what the security operations team should use for the following tasks. The solution must use built-in capabilities where possible.

**What should you recommend for each task?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Contain the devices and accounts that a human attacker uses for ransomware, within minutes and without a playbook | **A.** Attack surface reduction rules<br>**B.** Automatic attack disruption<br>**C.** A threat analytics report | |
| 2 | Create an alert as soon as possible after a firewall reports that its configuration was deleted | **A.** Automated investigation and response<br>**B.** A scheduled rule in Microsoft Sentinel<br>**C.** A near-real-time rule in Microsoft Sentinel | |
| 3 | Test the idea that an attacker is already inside, and keep the queries, findings and results together | **A.** A workbook in Microsoft Sentinel<br>**B.** A hunt in Microsoft Sentinel<br>**C.** An attack simulation | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = B, 2 = C, 3 = B</b></p>
<ul>
<li><b>1 → B. Automatic attack disruption.</b> Attack disruption acts on its own when the signals are <b>clear enough</b>. A report only explains an attack. Attack surface reduction works before an attack.</li>
<li><b>2 → C. A near-real-time rule in Microsoft Sentinel.</b> A near-real-time rule runs <b>every minute</b>, and the alert comes after about two minutes. A scheduled rule can't run more often than every five minutes. It's right for connecting many events over a longer time. Automated investigation starts from Defender alerts, not from a firewall log.</li>
<li><b>3 → B. A hunt in Microsoft Sentinel.</b> A hunt starts with a <b>hypothesis</b>, not with an alert.</li>
</ul>
<p>💡 <b>Remember:</b> Microsoft's own signals, act now = Defender XDR. Any log, your own logic = Sentinel. No alert yet = hunting.</p>
</details>

---

### Question 16

A web shop uses Azure Front Door Premium. The WAF policy uses the Microsoft Default Rule Set in prevention mode. Since a new page for product reviews went live, some customers get an error. The logs show that one SQL injection rule is triggered by the request field reviewText. All other pages work well with this rule.

You need to make sure that customers can write reviews. The loss of protection must be as small as possible.

**What should you configure in the WAF policy?**

- **A.** The action Log for this rule
- **B.** A custom rule that allows requests to the review page
- **C.** An exclusion for the field that applies to this rule
- **D.** An exclusion for the field that applies to the whole rule set

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> The rule no longer blocks on <b>any page</b>.</li>
<li>❌ <b>B.</b> An allow rule is checked first, so the page is no longer checked by the <b>whole managed rule set</b>.</li>
<li>✅ <b>C.</b> The smallest hole: <b>one field, one rule</b>.</li>
<li>❌ <b>D.</b> The near miss. The field is no longer checked for <b>other attacks</b>, such as cross-site scripting.</li>
</ul>
<p>💡 <b>Remember:</b> False positive: one field and one rule first, then wider, never the whole WAF.</p>
</details>

---

### Question 17

A bank builds an AI agent that answers customers and can start refunds. You use the AI security controls of the Microsoft cloud security benchmark.

**Which control should you use in each case?**

*Match each item with one option. Each option is used once or not at all. Each correct match is worth one point.*

| # | Item | Your answer |
| --- | --- | --- |
| 1 | The agent starts a large refund because it misunderstood a customer | |
| 2 | The agent can write to all customer tables, but needs only the refunds table | |
| 3 | Hidden instructions in the message of a customer must be detected and blocked before they reach the model | |
| 4 | A team deploys a model from an unknown publisher | |

**Options**

- **A.** Multi-layered content filtering
- **B.** Use of approved models
- **C.** Safety meta-prompts
- **D.** Continuous AI red teaming
- **E.** Human in the loop
- **F.** Least privilege for agent functions

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = E, 2 = F, 3 = A, 4 = B</b></p>
<ul>
<li><b>1 → E. Human in the loop.</b> A person <b>approves</b> what can't easily be undone.</li>
<li><b>2 → F. Least privilege for agent functions.</b> Give the agent only what the <b>task</b> needs.</li>
<li><b>3 → A. Multi-layered content filtering.</b> Checks <b>input and output</b> of the model, including prompt attacks.</li>
<li><b>4 → B. Use of approved models.</b> Only models that were <b>checked</b> may be deployed.</li>
</ul>
<p>💡 <b>Remember:</b> What can go wrong: too much freedom, too many rights, bad input, bad model.</p>
</details>

---

### Question 18

A company uses Salesforce and ServiceNow. You need to check whether the security settings of both services follow best practices, and get recommendations.

**What should you recommend?**

- **A.** App connectors in Microsoft Defender for Cloud Apps
- **B.** Cloud discovery in Microsoft Defender for Cloud Apps
- **C.** Defender CSPM in Microsoft Defender for Cloud
- **D.** Conditional Access app control in Microsoft Defender for Cloud Apps

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> The connector <b>reads the settings</b> of the service, and shows recommendations for its security posture.</li>
<li>❌ <b>B.</b> Shows <b>which</b> apps people use and how risky they are, not how they're set up.</li>
<li>❌ <b>C.</b> For Azure, AWS and Google Cloud, not for SaaS apps.</li>
<li>❌ <b>D.</b> Controls a user's <b>session</b>, for example downloads.</li>
</ul>
<p>💡 <b>Remember:</b> Settings of a SaaS app = app connector. Which apps = discovery. What a user does now = app control.</p>
</details>

---

## Series - Meets the Goal

*All three questions use this scenario. Each one has a different solution. More than one solution can be right, or none. In the real exam you can't go back to these.*

A university synchronizes 20,000 users from Active Directory to Microsoft Entra ID. Users sign in through Active Directory Federation Services (AD FS). Password hash synchronization and password writeback are turned off. All users have Microsoft Entra ID P2, and have registered for multifactor authentication and self-service password reset.

You need to recommend a solution. The solution must meet the following requirements:

- Detect automatically when the password of a synchronized user appears in a list of leaked credentials.
- Force the user to change the password at the next sign-in to a cloud app.
- The new password must also work on-premises.
- AD FS must remain the sign-in method until next year.

---

### Question 19

*Series question. Use the series scenario above.*

**Solution:** You enable password writeback. You create a Conditional Access policy that requires a password change when user risk is high. You do not change any other setting.

**Does this meet the requirements?**

- **A.** Yes
- **B.** No

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> The reaction is right, but there's nothing to react to.</li>
<li>✅ <b>B.</b> Microsoft can compare leaked passwords only when it has the <b>password hashes</b>. Without password hash synchronization, leaked credentials of synchronized users aren't found.</li>
</ul>
<p>💡 <b>Remember:</b> Leaked credentials need password hash synchronization, also when AD FS does the sign-in.</p>
</details>

---

### Question 20

*Series question. Use the series scenario above.*

**Solution:** You enable password hash synchronization, and keep AD FS as the sign-in method. You create a Conditional Access policy that requires a password change when user risk is high. You do not change any other setting.

**Does this meet the requirements?**

- **A.** Yes
- **B.** No

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> The leak is found, and the policy starts. But the change can't be completed.</li>
<li>✅ <b>B.</b> Password writeback is still off. The new password can't be <b>written back</b> to Active Directory.</li>
</ul>
<p>💡 <b>Remember:</b> Detection = hash sync. Way back = writeback.</p>
</details>

---

### Question 21

*Series question. Use the series scenario above.*

**Solution:** You enable password hash synchronization and password writeback, and keep AD FS as the sign-in method. You create a Conditional Access policy that requires multifactor authentication when sign-in risk is high.

**Does this meet the requirements?**

- **A.** Yes
- **B.** No

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Two of the three parts are right, but the policy uses the wrong risk and the wrong control.</li>
<li>✅ <b>B.</b> A leaked password raises <b>user risk</b>, not the risk of one sign-in. And MFA doesn't change the password.</li>
</ul>
<p>💡 <b>Remember:</b> The full answer: hash sync + writeback + user risk → password change. In a series, all three solutions can be wrong.</p>
</details>

---

## Single Questions Part 2

### Question 22

An insurance company has built about 150 AI agents in Microsoft Copilot Studio and Microsoft Foundry. Some of them read customer files at night without a user. Many of the people who built them have left the company.

You need to recommend an identity solution that meets the following requirements:

- Agents must be separate from users and from other applications.
- A person must be responsible for the purpose and the lifetime of each agent.
- Access must be blocked by policy when Microsoft detects risky behaviour of an agent.

**What should you recommend?**

- **A.** Microsoft Entra Agent ID, with sponsors and Conditional Access for agents
- **B.** User accounts, with managers and Conditional Access for high user risk
- **C.** Managed identities, with quarterly access reviews
- **D.** App registrations, with owners and Conditional Access for workload identities

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Agents get their <b>own kind of identity</b>, a sponsor who is responsible, and policies based on <b>agent risk</b>.</li>
<li>❌ <b>B.</b> Agents would look like people. MFA and user risk are made for humans.</li>
<li>❌ <b>C.</b> No secrets, but no sponsor and no risk-based block.</li>
<li>❌ <b>D.</b> The near miss. Risk policies exist here too, but agents are <b>mixed with other applications</b>, and an owner has a technical job.</li>
</ul>
<p>💡 <b>Remember:</b> An agent is not a user and not just an app. It has its own identity type and a human sponsor.</p>
</details>

---

### Question 23

A design company keeps 30 TB of pictures as block blobs in one storage account. A resource lock protects the account from deletion. Last week, a script with an error replaced 12,000 pictures with empty files. Nobody noticed for two days.

You need to make sure that the pictures can be restored to their state at any point in time of the last 30 days. The solution must be managed, and costs must be minimized.

**What should you recommend?**

- **A.** Operational backup for blobs with a retention of 30 days
- **B.** Object replication to a second storage account
- **C.** Vaulted backup for blobs in a vault with locked immutability
- **D.** Read-access geo-redundant storage

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Keeps old versions <b>in the same account</b>, and restores to any point in time. You pay only for the storage of the changes.</li>
<li>❌ <b>B.</b> Copies the <b>empty files</b> too.</li>
<li>❌ <b>C.</b> The near miss. A full copy outside the account costs more, and it goes back only to the <b>time of a backup</b>, not to any point. Right if an attacker could delete the account.</li>
<li>❌ <b>D.</b> Copies the empty files too. Right for reading during a regional outage.</li>
</ul>
<p>💡 <b>Remember:</b> Mistakes inside the account = operational backup. Loss of the account = vaulted backup.</p>
</details>

---

### Question 24

An engineering company wants to control USB drives on its Windows laptops. All laptops are onboarded to Microsoft Defender for Endpoint and Microsoft Purview, and managed with Microsoft Intune. About half of the files have a sensitivity label.

You need to recommend a solution that meets the following requirements:

- Only one approved encrypted model may be used. All other USB drives must be blocked, also for reading.
- The rule must apply to all files, with or without a label.
- Blocked attempts must be recorded.

**What should you recommend?**

- **A.** Device control in Microsoft Intune with an allowed device group
- **B.** An attack surface reduction rule for untrusted processes from USB
- **C.** A sensitivity label with encryption and offline access turned off
- **D.** Endpoint data loss prevention with a removable USB device group

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Decides by the <b>drive</b>, and can block reading, writing and running. The file doesn't matter.</li>
<li>❌ <b>B.</b> Stops untrusted programs that <b>start from</b> a USB drive. Files can still be read and copied.</li>
<li>❌ <b>C.</b> Protects labelled files wherever they go. Any drive can still be <b>connected and read</b>.</li>
<li>❌ <b>D.</b> The near miss. Checks files that are copied <b>to</b> a drive, by their content. Reading from an unknown drive stays possible. Right if only secret files must be stopped.</li>
</ul>
<p>💡 <b>Remember:</b> Content decides = Endpoint DLP. Only the drive decides = device control.</p>
</details>

---

### Question 25

A company developed its own tool that stops automatic forwarding of mail to external addresses. The tool has worked for two years. Microsoft Secure Score shows zero points for the recommended action about automatic forwarding.

You need to make sure that the score shows the real situation.

**Which status should you set for the recommended action?**

- **A.** Resolved through third party
- **B.** Risk accepted
- **C.** Completed
- **D.** Resolved through alternate mitigation

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> The near miss. Gives the points too, but it's for a <b>product from another vendor</b>.</li>
<li>❌ <b>B.</b> Says you live with the risk. You get <b>no points</b>, and it isn't true.</li>
<li>❌ <b>C.</b> Microsoft sets this status itself when it <b>sees</b> the setting in your tenant.</li>
<li>✅ <b>D.</b> For an <b>internal tool</b> or another measure of your own. You get the points, and the report shows how the risk is covered.</li>
</ul>
<p>💡 <b>Remember:</b> Another vendor = third party. Own tool = alternate mitigation. Living with it = risk accepted.</p>
</details>

---

### Question 26

An analytics team uses an Azure key vault, three storage accounts, an Azure AI Search service and an Event Hubs namespace. The services exchange data with each other. There is no virtual network. The team doesn't know all applications that connect from outside.

In a test, a tester with valid rights sent data from the Event Hubs namespace to a storage account in the subscription of another company.

You need to recommend a solution that meets the following requirements:

- One boundary for incoming and outgoing access must include all six resources.
- During the first month, no existing connection may be blocked. Access that would be denied later must be logged.

**What should you configure for the first month?**

- **A.** A network security perimeter in Enforced mode
- **B.** Service endpoint policies for the storage accounts
- **C.** Private endpoints with public network access disabled
- **D.** A network security perimeter in Transition mode

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> The near miss. Right <b>after</b> the first month. Now it would block applications that nobody knows yet.</li>
<li>❌ <b>B.</b> Limit which storage accounts a <b>subnet</b> may reach. There's no subnet here.</li>
<li>❌ <b>C.</b> Needs a virtual network, blocks unknown applications at once, and doesn't control <b>outgoing</b> data of the services.</li>
<li>✅ <b>D.</b> The boundary exists, old rules of each service still work, and the logs show what the perimeter <b>would deny</b>.</li>
</ul>
<p>💡 <b>Remember:</b> PaaS to PaaS, in and out, without a network = network security perimeter. First Transition, then Enforced.</p>
</details>

---

### Question 27

You design the subscriptions of an Azure landing zone.

**Where should you place each resource?**

*Match each item with one option. Each option is used once or not at all. Each correct match is worth one point.*

| # | Item | Your answer |
| --- | --- | --- |
| 1 | Domain controllers on virtual machines that many applications use | |
| 2 | The hub virtual network with Azure Firewall and the ExpressRoute gateway | |
| 3 | An internal claims application with its own database | |
| 4 | The central Log Analytics workspace for platform logs | |

**Options**

- **A.** Management subscription
- **B.** Sandbox subscription
- **C.** Identity subscription
- **D.** Application landing zone subscription under Corp
- **E.** Application landing zone subscription under Online
- **F.** Connectivity subscription

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = C, 2 = F, 3 = D, 4 = A</b></p>
<ul>
<li><b>1 → C. Identity subscription.</b> Shared <b>sign-in</b> services.</li>
<li><b>2 → F. Connectivity subscription.</b> The <b>network</b> that everybody shares.</li>
<li><b>3 → D. Application landing zone subscription under Corp.</b> A workload, not a platform service. Internal applications go to <b>Corp</b>.</li>
<li><b>4 → A. Management subscription.</b> Central <b>logging and operations</b>.</li>
</ul>
<p>💡 <b>Remember:</b> Platform = shared services. Everything a business team owns = application landing zone.</p>
</details>

---

### Question 28

The board of a hospital group wants a Zero Trust plan that is organized by business scenarios, such as secure remote work and meeting regulations. It must name responsible executives for each phase, and include templates to report progress.

**What should you use?**

- **A.** The Microsoft Cybersecurity Reference Architectures
- **B.** The Zero Trust rapid modernization plan (RaMP)
- **C.** The Zero Trust adoption framework
- **D.** The Zero Trust deployment guidance for technology pillars

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Diagrams of <b>technical</b> capabilities for architects.</li>
<li>❌ <b>B.</b> A short list of <b>quick technical wins</b> with the greatest effect, not a plan by business scenario.</li>
<li>✅ <b>C.</b> Organized by <b>business scenario</b>, with leaders, phases and progress trackers.</li>
<li>❌ <b>D.</b> Steps for <b>engineers</b>, by pillar: identities, devices, networks.</li>
</ul>
<p>💡 <b>Remember:</b> Executives and business scenarios = adoption framework.</p>
</details>

---

### Question 29

A bank prepares for an audit against ISO 27001 and the Digital Operational Resilience Act. The head of compliance has a list of 340 tasks. About half of them are technical settings in Microsoft 365, Azure and AWS. The others are training for employees, contracts with suppliers, and emergency drills.

You need to recommend a solution that meets the following requirements:

- Each task can be assigned to a person, and evidence can be uploaded.
- A task that counts for both regulations has to be done only once.
- A score shows the progress.
- Technical settings in Microsoft 365 are checked automatically where possible.

**What should you recommend?**

- **A.** The Microsoft Service Trust Portal
- **B.** Microsoft Purview Compliance Manager
- **C.** Azure Policy with built-in regulatory initiatives
- **D.** The regulatory compliance dashboard in Microsoft Defender for Cloud

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Has the audit reports of <b>Microsoft's</b> services. It doesn't track your own tasks.</li>
<li>✅ <b>B.</b> Has <b>improvement actions for people and technology</b>, with owners, evidence and a compliance score.</li>
<li>❌ <b>C.</b> Checks Azure resources only.</li>
<li>❌ <b>D.</b> The near miss. Strong for cloud <b>resources</b>, but it isn't built to run training and contracts.</li>
</ul>
<p>💡 <b>Remember:</b> Training and contracts in the list? → Compliance Manager.</p>
</details>

---

### Question 30

A team designs a new loan application, and uses Microsoft's threat modeling process. The security requirements are already defined.

**Which four steps should the team perform next, and in which order?**

*Put the steps in order. Not every step is needed.*

- **A.** Identify threats with STRIDE
- **B.** Assign a CVSS score to each component
- **C.** Validate that the mitigations work
- **D.** Create a data flow diagram of the application
- **E.** Run a penetration test against the production system
- **F.** Mitigate the threats

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D → A → F → C</b></p>
<ol>
<li>Create a data flow diagram of the application</li>
<li>Identify threats with STRIDE</li>
<li>Mitigate the threats</li>
<li>Validate that the mitigations work</li>
</ol>
<p>You can't find threats in a system you haven't <b>drawn</b>. You can't fix what you haven't <b>found</b>. At the end, check that the fixes work.</p>
<ul>
<li>❌ <b>B.</b> CVSS describes known <b>vulnerabilities</b>, not parts of a design.</li>
<li>❌ <b>E.</b> Useful later. Threat modeling starts in <b>design</b>, before there is a production system.</li>
</ul>
<p>💡 <b>Remember:</b> Draw, break, fix, check.</p>
</details>

---

### Question 31

A ministry uses Microsoft 365 E5 for 6,000 employees. A new rule says that the ministry must control the root keys for its content in Exchange Online, SharePoint, OneDrive and Teams. If the ministry leaves Microsoft 365, it must be able to make the data that stays behind unreadable.

Search, Microsoft 365 Copilot and editing in a browser must keep working for all content. Employees must not have to do anything.

**What should you recommend?**

- **A.** Double Key Encryption
- **B.** A sensitivity label with a customer-managed key in Azure Rights Management
- **C.** Customer Lockbox
- **D.** Microsoft 365 Customer Key

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> The near miss. Microsoft can never open these files, but search, Copilot and editing in a browser <b>don't work</b> for them. Right for a few extremely secret documents.</li>
<li>❌ <b>B.</b> Your key, but only for files and mails that <b>have the label</b>.</li>
<li>❌ <b>C.</b> You approve when a Microsoft engineer needs <b>access for support</b>. It has nothing to do with keys.</li>
<li>✅ <b>D.</b> The ministry <b>owns the root keys</b> in Azure Key Vault and can withdraw them when it leaves. The service can still decrypt, so search and Copilot work.</li>
</ul>
<p>💡 <b>Remember:</b> All content, and everything works = Customer Key. Few documents, and Microsoft never = Double Key Encryption.</p>
</details>

---

### Question 32

A company has 300 public TLS certificates from DigiCert in Azure Key Vault. Twice, a certificate expired and a website went down. The operations team is already entered as certificate contact.

You need to make sure that certificates are renewed without any action by a person. The operations team must be informed if a renewal fails.

**What should you configure in Key Vault?**

- **A.** An integrated certificate authority, with the lifetime action AutoRenew
- **B.** An Azure Event Grid subscription for certificates near expiry
- **C.** An integrated certificate authority, with the lifetime action EmailContacts
- **D.** A rotation policy with an expiry notification

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Key Vault <b>renews with DigiCert</b> by itself. The certificate contacts are told if the renewal worked or failed.</li>
<li>❌ <b>B.</b> Starts something when expiry is near. You'd have to <b>build</b> the renewal yourself.</li>
<li>❌ <b>C.</b> The near miss. It only <b>sends a mail</b> before expiry. A person must renew.</li>
<li>❌ <b>D.</b> Rotation policies are for <b>keys</b>, not for certificates of a public authority.</li>
</ul>
<p>💡 <b>Remember:</b> Integrated authority + AutoRenew = nobody has to remember.</p>
</details>

---

### Question 33

A wholesale company has used Azure for three years without common rules. One team has already assigned Azure policies, but nobody knows which risks they reduce.

You need to introduce cloud governance with the Govern methodology of the Microsoft Cloud Adoption Framework for Azure.

**Which five steps should you perform, and in which order?**

*Put the steps in order. Not every step is needed.*

- **A.** Assess cloud risks
- **B.** Document cloud governance policies
- **C.** Build the cloud security operations centre
- **D.** Enforce cloud governance policies
- **E.** Define the motivations for the cloud adoption
- **F.** Monitor cloud governance
- **G.** Build a cloud governance team

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: G → A → B → D → F</b></p>
<ol>
<li>Build a cloud governance team</li>
<li>Assess cloud risks</li>
<li>Document cloud governance policies</li>
<li>Enforce cloud governance policies</li>
<li>Monitor cloud governance</li>
</ol>
<p>First somebody must be <b>responsible</b>. The team finds the <b>risks</b>, writes rules that answer them, <b>enforces</b> the rules, and then <b>watches</b> them. Rules written before the risk assessment may answer the wrong question.</p>
<ul>
<li>❌ <b>C.</b> Belongs to security work, not to the five steps of Govern.</li>
<li>❌ <b>E.</b> Belongs to the <b>Strategy</b> methodology, and the company is already in the cloud.</li>
</ul>
<p>💡 <b>Remember:</b> Team, risks, rules, enforce, watch.</p>
</details>

---

### Question 34

A research company uses Global Secure Access on all its devices. You receive four requirements about other organizations.

**Which control meets each requirement?**

*Match each item with one option. Each option is used once or not at all. Each correct match is worth one point.*

| # | Item | Your answer |
| --- | --- | --- |
| 1 | Employees must not become guests in the tenant of a certain competitor | |
| 2 | On company laptops, nobody may sign in to an unknown tenant with an account of that tenant | |
| 3 | A stolen session of an employee must not work from a device outside the company's network service | |
| 4 | Guests from a partner who completed multifactor authentication in their own tenant must not be asked again | |

**Options**

- **A.** B2B direct connect
- **B.** Universal tenant restrictions
- **C.** Compliant network check
- **D.** Source IP restoration
- **E.** Inbound trust settings
- **F.** Outbound cross-tenant access settings

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = F, 2 = B, 3 = C, 4 = E</b></p>
<ul>
<li><b>1 → F. Outbound cross-tenant access settings.</b> <b>Our</b> people going <b>out</b> to another tenant.</li>
<li><b>2 → B. Universal tenant restrictions.</b> A <b>foreign account</b> on <b>our device</b>.</li>
<li><b>3 → C. Compliant network check.</b> Sign-in is accepted only through <b>our</b> Global Secure Access.</li>
<li><b>4 → E. Inbound trust settings.</b> We <b>trust</b> the partner's MFA for people coming in.</li>
</ul>
<p>💡 <b>Remember:</b> Ask: whose account, and going where?</p>
</details>

---

### Question 35

Each new recommendation with high risk in Microsoft Defender for Cloud must get an owner and a due date in 14 days. The name of the owner is stored in a tag on the resource. Owners must be reminded each week. Defender CSPM is enabled. You need to minimize development effort.

**What should you use?**

- **A.** A workflow automation
- **B.** A custom recommendation
- **C.** An initiative in Microsoft Security Exposure Management
- **D.** A governance rule

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Starts a logic app for each recommendation. You'd have to <b>build</b> the owner, date and reminder yourself.</li>
<li>❌ <b>B.</b> Adds a new <b>check</b>. It doesn't give findings to people.</li>
<li>❌ <b>C.</b> Shows <b>progress</b> in an area. It doesn't assign single recommendations.</li>
<li>✅ <b>D.</b> Sets the <b>owner</b> (also from a tag) and the <b>time limit</b>, and sends weekly mails.</li>
</ul>
<p>💡 <b>Remember:</b> Owner + due date for recommendations = governance rule.</p>
</details>

---

### Question 36

A bank publishes 240 APIs through Azure API Management. About 60 of them were created by a partner company that no longer works for the bank. API Management is in a virtual network, behind an application gateway. The documentation is old.

You need to find out which APIs return sensitive data, which don't require authentication, and which are no longer used. The security team must be alerted to unusual use.

**What should you recommend?**

- **A.** Azure Web Application Firewall on Application Gateway
- **B.** Microsoft Defender for APIs
- **C.** Application Insights with API Management
- **D.** Azure API Center

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Blocks known <b>attacks</b>. It doesn't know which API returns card numbers.</li>
<li>✅ <b>B.</b> Lists the APIs in API Management, finds <b>sensitive data, missing authentication and unused APIs</b>, and raises alerts.</li>
<li>❌ <b>C.</b> Shows speed, errors and use, not security.</li>
<li>❌ <b>D.</b> A <b>catalogue</b> of all APIs for developers and governance. No threat detection.</li>
</ul>
<p>💡 <b>Remember:</b> What do we have, and who abuses it? = Defender for APIs.</p>
</details>

---

### Question 37

A company has 180 Windows servers in its datacentre and 90 in AWS. All are connected with Azure Arc. The servers in the datacentre are members of an Active Directory domain. The servers in AWS are not. The company adds about five servers a month.

The security baseline says, for example, that SMBv1 is off and the local firewall is on. Last year, a baseline tool changed a setting back in the middle of a database migration, and the migration failed. Database administrators still change a security setting on purpose during maintenance from time to time.

You need to recommend a configuration solution that meets the following requirements:

- New servers must receive the security baseline automatically.
- If a setting is changed later, the change must be reported, and must stay until an administrator has decided about it.
- One solution is used for all servers.

**What should you recommend?**

- **A.** Azure machine configuration with the assignment type Audit
- **B.** Group Policy objects linked to the organizational units of the servers
- **C.** Azure machine configuration with the assignment type ApplyAndMonitor
- **D.** Azure machine configuration with the assignment type ApplyAndAutoCorrect

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Reports, but never applies the baseline to <b>new</b> servers.</li>
<li>❌ <b>B.</b> The servers in AWS aren't <b>domain members</b>, and Group Policy corrects settings by itself.</li>
<li>✅ <b>C.</b> Applies the baseline <b>once</b>, and then only reports drift. An administrator decides.</li>
<li>❌ <b>D.</b> The near miss. It would <b>undo</b> the change of the database administrators by itself. Right if drift must be corrected without people.</li>
</ul>
<p>💡 <b>Remember:</b> Audit = look. ApplyAndMonitor = set once, then look. ApplyAndAutoCorrect = set again and again.</p>
</details>

---

### Question 38

A company has Microsoft 365 E5 and an Azure subscription. You need to choose where logs are sent or searched.

**What should you use for each requirement?**

*Match each item with one option. Each option is used once or not at all. Each correct match is worth one point.*

| # | Item | Your answer |
| --- | --- | --- |
| 1 | Azure activity logs must be kept unchanged for ten years at the lowest cost, and are almost never read | |
| 2 | Engineers must search 60 days of Azure platform logs with KQL and build workbooks | |
| 3 | A Splunk system of another company must receive Azure platform logs within seconds | |
| 4 | Investigators must find out which messages an attacker opened in a compromised mailbox | |

**Options**

- **A.** Azure Event Hubs
- **B.** Azure Storage
- **C.** Microsoft Purview Audit
- **D.** Azure Monitor metrics
- **E.** Microsoft Purview eDiscovery
- **F.** A Log Analytics workspace

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = B, 2 = F, 3 = A, 4 = C</b></p>
<ul>
<li><b>1 → B. Azure Storage.</b> Cheap, and an immutability policy makes it <b>write once, read many</b>.</li>
<li><b>2 → F. A Log Analytics workspace.</b> Made for <b>queries</b> and workbooks.</li>
<li><b>3 → A. Azure Event Hubs.</b> A <b>stream</b> that outside systems can read.</li>
<li><b>4 → C. Microsoft Purview Audit.</b> Records <b>which mail items were accessed</b>. It's Microsoft 365 activity, not an Azure platform log.</li>
</ul>
<p>💡 <b>Remember:</b> Stream = Event Hubs. Archive = Storage. Search = Log Analytics. What did a user do in Microsoft 365 = Purview Audit.</p>
</details>

---

### Question 39

An online ticket shop runs on virtual machine scale sets behind public load balancers in three Azure regions. Each region can work alone. The web servers accept only requests that carry the ID of the shop's own entry service.

You need to recommend a design that meets the following requirements:

- Customers are sent to the nearest healthy region. A failover must not depend on DNS caches.
- Requests from four countries are blocked, and the number of requests from one address is limited.
- Static pictures are delivered from a location near the customer.
- Minimize costs.

**What should you recommend?**

- **A.** Azure global load balancer with a public load balancer in each region
- **B.** Azure Front Door Standard
- **C.** Azure Traffic Manager with Application Gateway WAF_v2 in each region
- **D.** Azure Front Door Premium

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Quick failover, but on layer 4. It has no web rules and no caching.</li>
<li>✅ <b>B.</b> One global entry with caching and quick failover. Blocking countries and limiting requests are <b>custom WAF rules</b>, and Standard has them.</li>
<li>❌ <b>C.</b> Traffic Manager works with <b>DNS</b>, so caches slow down a failover. There's no caching of pictures.</li>
<li>❌ <b>D.</b> The near miss. Adds managed attack rules, bot rules and Private Link to origins. Nobody asks for these, and it <b>costs more</b>.</li>
</ul>
<p>💡 <b>Remember:</b> Managed WAF rules or private origins = Premium. Only custom rules = Standard.</p>
</details>

---

## Case Study - Corvane Studios

*Not every fact matters. In the real exam, this text is in tabs that you can open again for each question of the case.*

**Overview**

Corvane Studios makes online games. It has 850 employees in three cities, and works with up to 600 freelance artists and translators at a time. In September, it bought a smaller studio called Pellmoor. A new game will be released in spring, and the company expects three times as many players.

**Existing environment: identity**

- Corvane has one Microsoft Entra tenant and no on-premises servers. All employees have Microsoft 365 E5 and the Microsoft Entra Suite.
- Pellmoor has its own tenant with 120 employees and Microsoft 365 E3. A contract with a publisher says that this tenant must exist for at least two more years.
- A project lead sends a mail to the IT department, which creates a guest account for a freelancer and adds it to groups. Each project has a planned end date, but when a project ends, nobody tells IT. There are 1,900 guest accounts, and 1,300 of them have not signed in for six months.
- Employees sign in with passkeys. Freelancers use the Microsoft Authenticator app.

**Existing environment: development**

- All code is in 70 repositories in GitHub Enterprise Cloud. Pull requests to the main branch need one review.
- GitHub Actions deploys to Azure with the client secret of a service principal. The secret is valid for two years and is stored in every repository.
- Each repository has the GitHub environments test and production. The environment production needs an approval by the release manager.
- Artists store large files in an Azure Storage account with geo-redundant storage.

**Existing environment: Azure**

- Game servers run on Azure Kubernetes Service (AKS) in West Europe and East US. Players connect with a custom protocol over UDP to six public IP addresses, three in each region.
- Pods read database passwords and certificates from Azure Key Vault with a client secret that is stored in the cluster.
- A chat moderation service runs in Azure Container Apps, in an environment that is integrated with a virtual network. It sends messages to an Azure AI language service with an API key. The language service accepts connections from all networks.
- The company website runs behind Azure Front Door Standard.
- Microsoft Defender for Cloud is enabled with foundational CSPM only. Microsoft Sentinel is not used.

**Problem statements**

- In October, a flood of traffic stopped the European game servers for three hours. The platform scaled out, and the bill for that day was 11 times higher than normal. Since then, the node pools have a fixed maximum size.
- A former employee still knew the deployment secret four months after leaving.
- Employees of Pellmoor wait days for access to shared apps, because each person must be invited and must accept.
- Players complain about long queues on weekends. The art team wants faster uploads.

**Technical requirements**

- Deployments from GitHub must not use stored credentials. Only workflow jobs that run in the GitHub environment production may deploy to production.
- Each pod must be able to read only the secrets of its own app. No credential may be stored in the cluster.
- The language service must not have a public endpoint. A key that leaks must not be useful to anybody.
- The game servers must stay available during volumetric attacks. A network company is already on call to help during an attack, and an insurance policy covers extra costs.

**Identity requirements**

- Project leads must approve freelancers without the IT department. Access must end when the project ends. Accounts of new freelancers must be deleted automatically when they have no access left.
- Employees of Pellmoor must get access to Corvane's apps and appear in its address book without accepting an invitation. When somebody leaves Pellmoor, access must end automatically.

**Business requirements**

- The release of the new game must not be delayed.
- Minimize costs and administrative effort. The platform team has five people.

---

### Question 40

*Case study question. Use the case study text.*

**Which credential should you recommend for deployments to production?**

- **A.** A federated credential for the entity type Environment
- **B.** A federated credential for the entity type Branch, with the branch main
- **C.** A federated credential for the entity type Pull request
- **D.** A certificate that is stored as a secret of the environment production

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> The subject names the repository <b>and the environment production</b>. GitHub's short-lived token is exchanged, and nothing is stored.</li>
<li>❌ <b>B.</b> The near miss. Nothing is stored, but <b>any</b> job on the main branch gets in, also without the environment and its approval.</li>
<li>❌ <b>C.</b> Lets jobs in that are started by a pull request, before the code is merged.</li>
<li>❌ <b>D.</b> Only jobs in this environment can read it, but a credential is <b>still stored</b>.</li>
</ul>
<p>💡 <b>Remember:</b> In a federated credential, the subject decides who gets in: environment, branch, tag or pull request.</p>
</details>

---

### Question 41

*Case study question. Use the case study text.*

**What should you recommend for the pods?**

- **A.** Microsoft Entra pod-managed identity
- **B.** The Secrets Store CSI driver with a service principal
- **C.** Microsoft Entra Workload ID
- **D.** The managed identity of the node pool

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> The old way to do this. It was <b>deprecated</b> and replaced by Workload ID.</li>
<li>❌ <b>B.</b> The driver is useful, but this way to sign in needs a <b>client secret in the cluster</b>.</li>
<li>✅ <b>C.</b> Each app gets <b>its own</b> Kubernetes service account and managed identity, and no credential is stored.</li>
<li>❌ <b>D.</b> No stored credential, but <b>every pod</b> on the node shares the identity.</li>
</ul>
<p>💡 <b>Remember:</b> Node identity = shared by all pods. Workload ID = one for each app.</p>
</details>

---

### Question 42

*Case study question. Use the case study text.*

**What should you recommend for the freelancers?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Request and approval | **A.** PIM for Groups with the project leads as approvers<br>**B.** Access packages in entitlement management<br>**C.** Self-service group management with the project leads as owners | |
| 2 | End of access | **A.** A quarterly access review<br>**B.** A leaver workflow in Lifecycle Workflows<br>**C.** An expiration date in the access package policy | |
| 3 | Deletion of guest accounts | **A.** The settings for external users in entitlement management<br>**B.** The cross-tenant access settings<br>**C.** An expiration policy for Microsoft 365 groups | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = B, 2 = C, 3 = A</b></p>
<ul>
<li><b>1 → B. Access packages in entitlement management.</b> An access package bundles groups, apps and sites, and sends the request to the <b>project lead</b>. The other two manage a group for people who already have an account.</li>
<li><b>2 → C. An expiration date in the access package policy.</b> The expiration ends access <b>with the project</b>. A review comes up to three months late. A leaver workflow needs an end date from HR data, which nobody records.</li>
<li><b>3 → A. The settings for external users in entitlement management.</b> Entitlement management can block and <b>delete</b> a guest who loses the last access package. The 1,900 old accounts aren't included until you convert them to governed.</li>
</ul>
<p>💡 <b>Remember:</b> Outsider + request + end date = access package. The cleanup is a setting of the same service.</p>
</details>

---

### Question 43

*Case study question. Use the case study text.*

**What should you recommend for the employees of Pellmoor?**

- **A.** Microsoft Entra Connect Sync with a second connector
- **B.** B2B direct connect with inbound trust settings
- **C.** A connected organization in entitlement management with automatic approval
- **D.** Cross-tenant synchronization with automatic redemption

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Synchronizes from <b>on-premises</b> Active Directory. Neither company has one.</li>
<li>❌ <b>B.</b> Works for Teams <b>shared channels</b>. The employees don't get accounts, so no address book and no other apps.</li>
<li>❌ <b>C.</b> Each person must still <b>request</b> access, and isn't in the address book before that.</li>
<li>✅ <b>D.</b> Creates, updates and <b>removes</b> the accounts. Automatic redemption means that nobody must accept an invitation.</li>
</ul>
<p>💡 <b>Remember:</b> Two tenants, one company, no clicks = cross-tenant synchronization.</p>
</details>

---

### Question 44

*Case study question. Use the case study text.*

**What should you recommend for the game servers?**

- **A.** Azure Firewall Premium
- **B.** Azure DDoS IP Protection
- **C.** Azure DDoS Network Protection
- **D.** Azure Front Door Premium

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Filters and inspects traffic. It isn't a defence against huge floods.</li>
<li>✅ <b>B.</b> Works on layers 3 and 4, so <b>UDP</b> is fine. You pay for each address, which is cheaper for <b>six</b> of them.</li>
<li>❌ <b>C.</b> The near miss. Stops the same attacks, and adds Microsoft's rapid response team, cost protection and a WAF discount. Nobody asks for these here. Worth its price from about 15 addresses.</li>
<li>❌ <b>D.</b> For <b>HTTP and HTTPS</b> only. The game uses its own UDP protocol.</li>
</ul>
<p>💡 <b>Remember:</b> Specialists and cost credit = Network Protection. Only a few addresses and no extras = IP Protection.</p>
</details>

---

### Question 45

*Case study question. Use the case study text.*

**What should you include in the recommendation for the language service?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Network access | **A.** A service endpoint and a virtual network rule<br>**B.** A firewall rule for the outbound address of the container environment<br>**C.** A private endpoint, with public network access disabled | |
| 2 | Authentication | **A.** A managed identity, with local authentication disabled<br>**B.** An API key in Azure Key Vault with automatic rotation<br>**C.** A managed identity, with local authentication enabled for emergencies | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = C, 2 = A</b></p>
<ul>
<li><b>1 → C. A private endpoint, with public network access disabled.</b> With the other two, the service keeps its <b>public endpoint</b>.</li>
<li><b>2 → A. A managed identity, with local authentication disabled.</b> As long as local authentication is on, a <b>leaked key works</b>.</li>
</ul>
<p>💡 <b>Remember:</b> Three switches: private endpoint on, public access off, keys off.</p>
</details>

---

## Score Yourself

Count a question only if **every** part is right. Log misses **and lucky guesses** in the error log of the [[Study Plan]].

| Domain | Questions | Your score |
| --- | --- | --- |
| **1. Best practices and priorities** | 2, 8, 10, 13, 17, 23, 27, 28, 33 | ___ / 9 |
| **2. Operations, identity and compliance** | 5, 7, 14, 15, 19, 20, 21, 22, 29, 32, 38, 42, 43 | ___ / 13 |
| **3. Infrastructure** | 1, 6, 9, 12, 18, 26, 34, 35, 37, 39, 41, 44, 45 | ___ / 13 |
| **4. Applications and data** | 3, 4, 11, 16, 24, 25, 30, 31, 36, 40 | ___ / 10 |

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
| 1 | 3 | [[Global Secure Access]] · [[Securing Active Directory Domain Services (AD DS)]] |
| 2 | 1 | [[Security Posture Assessments]] · [[Privileged Account Hardening]] · [[Network Watcher and Lighthouse]] |
| 3 | 4 | [[Azure Cosmos DB Security]] · [[Managed Identities]] |
| 4 | 4 | [[AI and Copilot Security Architecture]] · [[Purview Data Loss Prevention]] · [[Sensitivity Labels]] |
| 5 | 2 | [[Securing Privileged Access]] · [[Azure Bastion]] · [[Privileged Access Tier Models]] |
| 6 | 3 | [[External Attack Surface Management (EASM)]] |
| 7 | 2 | [[Privileged Access Tier Models]] · [[Securing Privileged Access]] |
| 8 | 1 | [[Security Updates and Patch Management]] · [[Shared Responsibility Model]] · [[Container and Kubernetes Security]] |
| 9 | 3 | [[Container and Kubernetes Security]] · [[Azure Firewall]] |
| 10 | 1 | [[DevOps Security]] · [[GitHub Advanced Security]] · [[Microsoft Defender for Cloud]] |
| 11 | 4 | [[Full Lifecycle Application Security Strategy]] · [[Threat Modeling]] |
| 12 | 3 | [[Android Enterprise]] · [[Intune]] |
| 13 | 1 | [[Ransomware Resiliency and BCDR]] · [[Azure Backup]] · [[Azure Site Recovery]] · [[Azure Storage Redundancy]] |
| 14 | 2 | [[External Identities (B2B and B2C)]] |
| 15 | 2 | [[Microsoft Defender XDR]] · [[Microsoft Sentinel]] · [[Security Operations]] |
| 16 | 4 | [[Azure Web Application Firewall]] |
| 17 | 1 | [[AI and Copilot Security Architecture]] · [[Microsoft Cloud Security Benchmark (MCSB)]] · [[Securing AI Services (Microsoft Foundry)]] |
| 18 | 3 | [[SaaS Application Discovery and Control]] · [[Security Posture Assessments]] |
| 19 | 2 | [[Identity Protection]] · [[Entra Connect and Cloud Sync]] |
| 20 | 2 | [[Identity Protection]] · [[Entra Connect and Cloud Sync]] · [[Conditional Access]] |
| 21 | 2 | [[Identity Protection]] · [[Entra Connect and Cloud Sync]] · [[Conditional Access]] |
| 22 | 2 | [[Microsoft Entra Agent ID]] · [[Microsoft Agent 365]] · [[Conditional Access]] |
| 23 | 1 | [[Azure Backup]] · [[Azure Storage Security]] · [[Ransomware Resiliency and BCDR]] |
| 24 | 4 | [[Intune]] · [[Purview Data Loss Prevention]] · [[Securing Server and Client Endpoints]] |
| 25 | 4 | [[Secure Score Mechanics]] · [[Security Scoring Dashboards]] |
| 26 | 3 | [[Network Security Perimeter]] · [[Private Link]] · [[Azure Storage Security]] |
| 27 | 1 | [[Azure Landing Zones]] |
| 28 | 1 | [[Zero Trust]] · [[Frameworks Cheat Sheet]] |
| 29 | 2 | [[Purview Compliance Manager]] · [[Assigning Regulatory Compliance Standards]] |
| 30 | 4 | [[Threat Modeling]] · [[Order Questions Cheat Sheet]] |
| 31 | 4 | [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]] · [[Double Key Encryption (DKE)]] · [[Securing Microsoft 365]] |
| 32 | 2 | [[Key Vault]] · [[Key Vault Secrets, Keys and Certificates]] |
| 33 | 1 | [[Cloud Adoption Framework (CAF)]] · [[Order Questions Cheat Sheet]] |
| 34 | 3 | [[Global Secure Access]] · [[External Identities (B2B and B2C)]] · [[Evaluating Network Security and SSE Solutions]] |
| 35 | 3 | [[Defender for Cloud Recommendations]] · [[CSPM and CWPP]] |
| 36 | 4 | [[Defender for APIs]] · [[API Management and Security]] |
| 37 | 3 | [[Azure Arc]] · [[Azure Policy]] · [[Securing Server and Client Endpoints]] |
| 38 | 2 | [[Azure Security Logging]] · [[Azure Event Hubs]] · [[Purview Audit]] · [[Microsoft Sentinel]] |
| 39 | 3 | [[Front Door and Application Gateway]] · [[Azure Web Application Firewall]] · [[Private Link]] |
| 40 | 4 | [[Workload Identity Federation]] · [[GitHub Advanced Security]] |
| 41 | 3 | [[Container and Kubernetes Security]] · [[Workload Identity Federation]] · [[Key Vault]] |
| 42 | 2 | [[Entitlement Management]] · [[Microsoft Entra ID Governance]] · [[Lifecycle Workflows]] |
| 43 | 2 | [[External Identities (B2B and B2C)]] · [[Lab 04 - Cross-tenant Synchronization]] |
| 44 | 3 | [[DDoS Protection]] · [[Evaluating Network Security and SSE Solutions]] |
| 45 | 3 | [[Securing AI Services (Microsoft Foundry)]] · [[Private Link]] · [[Managed Identities]] |

---

## Related

- [[Exam MCQ Sets]] — how to use the sets
- [[MCQ Set 1]] · [[MCQ Set 3]]
- [[MCQ Practice]] — 45 more questions, sorted by topic
- [[CertCrush Ten Traps - Worked Examples]] · [[Answering Design Questions]]
- [[Exam Objectives]]
