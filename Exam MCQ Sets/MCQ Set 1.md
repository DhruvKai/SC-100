---
tags:
  - sc100
type: practice
aliases:
  - Exam Set 1
---

# MCQ Set 1

> [!IMPORTANT]
> - **45 questions, 80 minutes, no notes.** Write down all answers before you open any.
> - **One case study** (a ferry company), **one series**, and a mix of single answers, choices per row, matching, ordering and yes/no statements.
> - **The domain isn't shown,** just like in the exam. The table at the end shows it, with the notes to read.
> - **Exam trap:** the famous **best practice** isn't always the answer. One requirement, such as 90 days or "existing", can rule it out.

All questions are original. None of them is a real exam question.

| Part | Questions |
| --- | --- |
| [[#Case Study - Tarrow Line Ferries\|Case Study - Tarrow Line Ferries]] | 1–6 |
| [[#Single Questions Part 1\|Single Questions Part 1]] | 7–24 |
| [[#Series - Meets the Goal\|Series - Meets the Goal]] | 25–27 |
| [[#Single Questions Part 2\|Single Questions Part 2]] | 28–45 |

---

## Case Study - Tarrow Line Ferries

*Not every fact matters. In the real exam, this text is in tabs that you can open again for each question of the case.*

**Overview**

Tarrow Line is a ferry and cargo company with 3,200 employees, 21 ships and nine port terminals. The head office and the only datacentre are in the same building. Two years ago, Tarrow Line bought Brackwell, a cargo company that runs everything in Amazon Web Services (AWS). Last month, the board approved a three-year IT programme.

**Existing environment: identity**

- One Active Directory forest with two domains is synchronized to one Microsoft Entra tenant by Microsoft Entra Connect Sync. A second Connect server runs in staging mode in the same datacentre.
- Users sign in with pass-through authentication (PTA). Three PTA agents run on servers in the datacentre. All domain controllers are in the datacentre.
- Sign-in hour limits in Active Directory were used for terminal staff until last year. They have been removed.
- All employees have Microsoft 365 E5. The 400 seasonal workers have Microsoft 365 F3. Everybody has registered Microsoft Authenticator.

**Existing environment: Azure and AWS**

- There are four Azure subscriptions. Five infrastructure administrators have the Owner role on all of them.
- The booking website runs on Azure App Service, in a plan that supports virtual network integration. It uses an Azure SQL database. The connection string with a password is stored in the app settings. The database firewall has the setting "Allow Azure services and resources to access this server" turned on.
- Pictures for the website are delivered by Azure Front Door.
- Brackwell has one AWS organization with 14 accounts. The cargo team creates a new account almost every month. Most workloads use EC2 and S3.

**Existing environment: datacentre, terminals and ships**

- The datacentre has 140 servers with Windows Server and Linux on VMware.
- Cranes are operated by programmable logic controllers (PLCs). The switches in the terminals are managed and support port mirroring.
- Engineers of the crane supplier use an always-on VPN that reaches the whole terminal network. They only need Remote Desktop to one maintenance workstation in each terminal. Each engineer has an account in Tarrow Line's tenant and a laptop that Tarrow Line manages.
- Each ship has a small file server that copies its files to the datacentre by satellite every night.
- The 2,700 Windows 11 laptops are managed with Microsoft Intune.

**Existing environment: backup**

- Azure Backup stores all backups in one geo-redundant Recovery Services vault. Soft delete is set to 14 days. Immutability is enabled but not locked.

**Problem statements**

- In June, a power failure took the head office offline for five hours. Nobody could sign in to Microsoft 365, including staff on ships and in the terminals.
- An auditor wrote that "one stolen administrator account could destroy every backup the company has".
- A penetration tester found the connection string of the booking website in an old deployment file.
- Terminal managers complain about slow Wi-Fi, and marketing wants a loyalty app before summer.

**Technical requirements**

- Users must be able to sign in to Microsoft 365 when the head office is offline, without any action by an administrator.
- It must be impossible to delete recovery points before they expire. Changes that weaken backup protection must be approved by the security team.
- Posture for Azure, AWS and the datacentre servers must be visible in one place, including attack paths in Azure and AWS. New AWS accounts must be included automatically.
- Supplier engineers must reach only the maintenance workstations, only after multifactor authentication, and must not receive an address on a company network.
- Attacks on the PLCs must be detected. Nothing may be installed on a PLC, and no security tool may send traffic to one.
- The booking website must not use stored credentials. Its database must accept connections only from the subnet of the website. A public endpoint is allowed if it refuses all other networks.

**Business requirements**

- Minimize costs and administrative effort. The security team has four people.
- Use existing licences where possible. New licences may be bought for the engineers of the crane supplier.
- Prepare for an ISO 27001 audit next year.

---

### Question 1

*Case study question. Use the case study text.*

**Which sign-in design should you recommend to meet the technical requirements?**

- **A.** Password hash synchronization as the sign-in method
- **B.** Pass-through authentication, with password hash synchronization enabled as a backup
- **C.** Federation with AD FS, with the web application proxies in Azure
- **D.** Pass-through authentication, with additional agents in two port terminals

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Entra ID checks the password <b>in the cloud</b>. The head office isn't needed, and nobody has to switch anything.</li>
<li>❌ <b>B.</b> The near miss. The switch from PTA to the backup is <b>not automatic</b>. Somebody must do it during the outage.</li>
<li>❌ <b>C.</b> The federation servers and the domain controllers are still in the building that loses power. Right if the company needed smart cards or on-premises sign-in rules that Entra ID can't copy.</li>
<li>❌ <b>D.</b> The agents still need a <b>domain controller</b>, and all of them are in the head office.</li>
</ul>
<p>💡 <b>Remember:</b> "Without any action" rules out every backup that a person must switch on.</p>
</details>

---

### Question 2

*Case study question. Use the case study text.*

**Which two actions should you recommend to meet the backup requirements?**

*Select two. Each correct answer is worth one point.*

- **A.** Increase the soft delete retention of the vault from 14 days to 180 days
- **B.** Configure multi-user authorization with a Resource Guard in the subscription that contains the vault
- **C.** Lock the immutability setting of the Recovery Services vault
- **D.** Assign a CanNotDelete resource lock to the Recovery Services vault
- **E.** Configure multi-user authorization with a Resource Guard in a new subscription that the security team owns

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C and E</b></p>
<ul>
<li>❌ <b>A.</b> Gives more time to recover after a deletion. It doesn't make deletion impossible, and nobody has to approve anything.</li>
<li>❌ <b>B.</b> The near miss. The five Owners also own this subscription, so they could <b>approve themselves</b>.</li>
<li>✅ <b>C.</b> Once locked, <b>nobody</b> can turn it off or shorten it.</li>
<li>❌ <b>D.</b> Protects the <b>vault resource</b>, not the recovery points. An Owner can remove the lock.</li>
<li>✅ <b>E.</b> The security team must agree to each critical change. The five Owners have no rights there.</li>
</ul>
<p>💡 <b>Remember:</b> Immutable = can't be deleted. Resource Guard = a second team must agree, so it must live with that team.</p>
</details>

---

### Question 3

*Case study question. Use the case study text.*

**What should you include in the recommendation for the posture requirement?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Plan in Microsoft Defender for Cloud | **A.** Defender CSPM<br>**B.** Defender for Servers Plan 2<br>**C.** Foundational CSPM | |
| 2 | Connection for AWS | **A.** Azure Arc on all EC2 instances<br>**B.** One connector for each of the 14 accounts<br>**C.** One connector for the management account | |
| 3 | Connection for the datacentre servers | **A.** Azure Arc<br>**B.** Azure Migrate appliance<br>**C.** Azure Monitor Agent with a data collection rule | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = A, 2 = C, 3 = A</b></p>
<ul>
<li><b>1 → A. Defender CSPM.</b> <b>Attack paths</b> are only in the paid Defender CSPM plan. Defender for Servers protects machines, but isn't the posture plan.</li>
<li><b>2 → C. One connector for the management account.</b> The management account brings in <b>future accounts</b> too. Arc sees machines, not the settings of S3 or the account.</li>
<li><b>3 → A. Azure Arc.</b> Arc turns each server into an Azure resource, so Defender for Cloud can assess it. The Azure Monitor Agent collects logs, and needs Arc outside Azure anyway.</li>
</ul>
<p>💡 <b>Remember:</b> Connector = the cloud account. Arc = one machine. Attack paths = Defender CSPM.</p>
</details>

---

### Question 4

*Case study question. Use the case study text.*

**What should you recommend for the supplier engineers?**

- **A.** Microsoft Entra application proxy with a connector in each terminal
- **B.** Microsoft Entra Private Access with an enterprise application for each workstation
- **C.** Microsoft Entra Private Access with Quick Access for the terminal networks
- **D.** Azure VPN Gateway with point-to-site connections and Microsoft Entra authentication

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Publishes <b>web</b> apps. It doesn't publish a Remote Desktop connection to one workstation.</li>
<li>✅ <b>B.</b> One address and one port for each app, with Conditional Access in front. No network address is given out.</li>
<li>❌ <b>C.</b> The near miss. MFA works, but the <b>whole terminal range</b> is open again. Right for a fast replacement of a VPN as a first step.</li>
<li>❌ <b>D.</b> MFA works, but the engineers receive an <b>address on a network</b>, which is forbidden.</li>
</ul>
<p>💡 <b>Remember:</b> Quick Access is fast to set up, but can be as wide as the old VPN.</p>
</details>

---

### Question 5

*Case study question. Use the case study text.*

**What should you recommend for the PLCs?**

- **A.** OT network sensors in Microsoft Defender for IoT with active monitoring
- **B.** OT network sensors in Microsoft Defender for IoT that receive mirrored traffic
- **C.** Microsoft Defender for Endpoint device discovery in standard mode
- **D.** Microsoft Defender for Endpoint device discovery in basic mode

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> The near miss. Active monitoring gives more details, but it <b>sends</b> queries into the network.</li>
<li>✅ <b>B.</b> The sensor reads a <b>copy</b> of the traffic from the switch. Nothing is installed and nothing is sent.</li>
<li>❌ <b>C.</b> Standard discovery <b>probes</b> devices, and it doesn't understand industrial protocols.</li>
<li>❌ <b>D.</b> Passive, but it only builds an inventory of what laptops happen to see. It doesn't <b>detect attacks</b> on PLCs.</li>
</ul>
<p>💡 <b>Remember:</b> OT + "nothing installed, nothing sent" = sensor on a mirror port, without active monitoring.</p>
</details>

---

### Question 6

*Case study question. Use the case study text.*

**What should you include in the recommendation for the booking website?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Authentication to the database | **A.** A Key Vault reference to the connection string<br>**B.** A SQL login that is rotated every 30 days<br>**C.** A managed identity | |
| 2 | Network access to the database | **A.** A service endpoint and a virtual network rule<br>**B.** A firewall rule for the outbound addresses of the website<br>**C.** A private endpoint, with public network access disabled | |
| 3 | Connection from the website to the network | **A.** Virtual network integration<br>**B.** A private endpoint for the website<br>**C.** An access restriction on the website | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = C, 2 = A, 3 = A</b></p>
<ul>
<li><b>1 → C. A managed identity.</b> A Key Vault reference only <b>moves</b> the password. With a managed identity, there is none.</li>
<li><b>2 → A. A service endpoint and a virtual network rule.</b> The rule lets in <b>one subnet</b>, and a service endpoint costs nothing extra. A private endpoint is the near miss: safe too, but it costs money, and a public endpoint is allowed here. Other customers can share the outbound addresses of App Service.</li>
<li><b>3 → A. Virtual network integration.</b> Traffic that goes <b>out</b> must come from the subnet. A private endpoint or access restriction on the website is for traffic coming <b>in</b>.</li>
</ul>
<p>💡 <b>Remember:</b> "No public endpoint" = private endpoint. "Only this subnet" and "minimize costs" = service endpoint.</p>
</details>

---

## Single Questions Part 1

### Question 7

A software company builds its products in Azure Pipelines. Its projects use about 400 public npm packages and 60 private packages. The private packages are published to an Azure Artifacts feed. The build configuration lists both the public npm registry and the private feed as sources.

Last week, a researcher published a package to the public npm registry. It had the same name as one of the company's private packages and a higher version number. The next build downloaded the public package. The source code had not changed, no credentials were stolen, and the package had no known vulnerability.

You need to prevent this kind of attack. Developers must still be able to use public packages, and administrative effort must be minimized.

**What should you recommend?**

- **A.** Sign the private packages, and store the signing key in Azure Key Vault
- **B.** Use the Azure Artifacts feed as the only source, with the public npm registry as an upstream source
- **C.** Generate a software bill of materials in each build, and compare it with the previous release
- **D.** Enable dependency scanning in all repositories, and fail builds that have findings with high severity

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Proves who made your packages, but nothing tells the build to refuse the unsigned one.</li>
<li>✅ <b>B.</b> This is <b>dependency confusion</b>. With one feed, a private name isn't looked up in the public registry, and public packages still arrive through upstream.</li>
<li>❌ <b>C.</b> Shows the swap <b>after</b> it happened. Right for finding out which products contain a bad package.</li>
<li>❌ <b>D.</b> Finds <b>known</b> vulnerabilities. This package was new and had none.</li>
</ul>
<p>💡 <b>Remember:</b> Two sources for the same name = dependency confusion. Fix: one front door for all packages.</p>
</details>

---

### Question 8

A company develops in GitHub Enterprise Cloud, and has GitHub Secret Protection and GitHub Code Security. You design the checks for its repositories.

**What should you use for each requirement?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Credentials must be stopped before they reach the remote repository | **A.** Secret scanning alerts<br>**B.** Code scanning with CodeQL<br>**C.** Push protection | |
| 2 | When a vulnerability becomes known in a package that was added last year, the team must be told | **A.** Code scanning with CodeQL<br>**B.** Dependabot alerts<br>**C.** Dependency review in pull requests | |
| 3 | Changes to the payment folder can be merged only after the payment team agrees | **A.** Required review from code owners<br>**B.** Required reviewers on the production environment<br>**C.** Two required approvals in a ruleset | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = C, 2 = B, 3 = A</b></p>
<ul>
<li><b>1 → C. Push protection.</b> Push protection <b>blocks the push</b>. Alerts come when the secret is already in the history.</li>
<li><b>2 → B. Dependabot alerts.</b> Dependabot watches packages you <b>already use</b>. Dependency review is the near miss: it only looks at packages that a pull request adds or changes. CodeQL reads your own code.</li>
<li><b>3 → A. Required review from code owners.</b> Code owners belong to <b>a folder</b>. The environment stops the deployment, after the merge. Two approvals can come from any two people.</li>
</ul>
<p>💡 <b>Remember:</b> Own code = CodeQL. Packages in use = Dependabot. Merge of a folder = code owners. Deployment = environment.</p>
</details>

---

### Question 9

An airline offers a flight data API to 30 travel partners through Azure API Management. Each partner uses a subscription key. The partners run their applications in several clouds, without fixed IP addresses, and can change the way they sign in.

Last month, the key of one partner appeared in a mobile app, and strangers used it for a week. Another partner sent so many requests in a few seconds that the API stopped for everybody. The contract allows each partner 500,000 calls a month.

You need to recommend policies for API Management that meet the following requirements:

- A leaked subscription key must be worthless on its own.
- Short bursts must be stopped before they reach the backend.
- The monthly limit in the contract must be enforced.

**What should you use for each requirement?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Leaked keys | **A.** Validate a Microsoft Entra ID token<br>**B.** Restrict callers by IP address<br>**C.** Issue a primary and a secondary key for each partner | |
| 2 | Short bursts | **A.** A rate limit for each partner<br>**B.** Response caching<br>**C.** A quota for each partner | |
| 3 | The monthly limit | **A.** Autoscale rules<br>**B.** A rate limit for each partner<br>**C.** A quota for each partner | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = A, 2 = A, 3 = C</b></p>
<ul>
<li><b>1 → A. Validate a Microsoft Entra ID token.</b> A token proves <b>which app</b> is calling and expires soon. A second key helps with rotation, and the leaked one works until then.</li>
<li><b>2 → A. A rate limit for each partner.</b> A rate limit counts calls in <b>seconds or minutes</b>.</li>
<li><b>3 → C. A quota for each partner.</b> A quota counts over a <b>long period</b>. A burst in the first minute doesn't touch it.</li>
</ul>
<p>💡 <b>Remember:</b> Token = who. Rate limit = burst. Quota = contract.</p>
</details>

---

### Question 10

A retailer has 220 Azure virtual machines, 310 on-premises servers and 70 servers in AWS. They run Windows Server and Linux. All servers outside Azure are connected with Azure Arc. Every server has a tag named Ring with the value Pilot or Production.

You need to recommend a patching solution that meets the following requirements:

- Pilot servers are updated one week before production servers.
- Servers that are added later join the right schedule without extra steps.
- One solution is used for all servers, and no new infrastructure is needed.

**What should you recommend?**

- **A.** Azure Automation Update Management with two schedules and saved searches
- **B.** Microsoft Intune with two update rings for the pilot and production groups
- **C.** Azure Update Manager with maintenance configurations and dynamic scopes
- **D.** Azure Update Manager with maintenance configurations and static assignments

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Did this job earlier, but was <b>retired</b> in 2024.</li>
<li>❌ <b>B.</b> Update rings are for Windows <b>clients</b>. They don't patch servers or Linux.</li>
<li>✅ <b>C.</b> A <b>dynamic scope</b> selects servers by tag, so new ones join by themselves. It works for Azure and Arc, Windows and Linux.</li>
<li>❌ <b>D.</b> The near miss. Somebody must add each <b>new</b> server to the schedule.</li>
</ul>
<p>💡 <b>Remember:</b> "Joins by itself" = dynamic scope.</p>
</details>

---

### Question 11

A chain of clinics moves its patient system to Azure SQL Database. The application is 15 years old, and its supplier doesn't change it anymore. Doctors search for patients who were born between two dates, and by the first digits of the national ID number.

You need to recommend encryption for the data. The solution must meet the following requirements:

- The clinics own the encryption key, and can withdraw it at any time.
- When the key is withdrawn, nobody can read the database or its backups.
- All searches must keep working, and the application must not be changed.

**What should you recommend?**

- **A.** Always Encrypted with secure enclaves
- **B.** Always Encrypted with deterministic encryption
- **C.** Dynamic data masking
- **D.** Transparent data encryption with a customer-managed key

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> The near miss. Range and pattern searches work, and even administrators see nothing. But the <b>application</b> needs a new driver and new settings. Right if administrators must not see the data.</li>
<li>❌ <b>B.</b> Needs changes in the application too, and only <b>exact matches</b> work.</li>
<li>❌ <b>C.</b> Hides values in results. It <b>doesn't encrypt</b> anything.</li>
<li>✅ <b>D.</b> Encrypts the whole database and its backups, and the application <b>doesn't notice</b>. Without the key, the database can't be opened.</li>
</ul>
<p>💡 <b>Remember:</b> Administrators must not see it = Always Encrypted. Own the key, change nothing = TDE with your key.</p>
</details>

---

### Question 12

A manufacturer was attacked with ransomware last year and paid the ransom. Backups existed, but the attacker had deleted them with a stolen administrator account.

You are asked to plan a programme that follows Microsoft's published guidance for ransomware protection. The same small team does all the work, so the projects must run one after the other. The chief information security officer accepts that later projects may be delayed, but the first project must make sure that the company never has to pay again.

**Which three projects should you include, and in which order?**

*Put the steps in order. Not every step is needed.*

- **A.** Introduce privileged access workstations, just-in-time roles, and extended detection and response
- **B.** Move all logs to Microsoft Sentinel and keep them for 12 years
- **C.** Require multifactor authentication for remote access, and remove management ports from the internet
- **D.** Create immutable and offline backups of critical systems, and test a full restore
- **E.** Classify and label all documents in Microsoft 365

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D → A → C</b></p>
<ol>
<li>Create immutable and offline backups of critical systems, and test a full restore</li>
<li>Introduce privileged access workstations, just-in-time roles, and extended detection and response</li>
<li>Require multifactor authentication for remote access, and remove management ports from the internet</li>
</ol>
<p>Microsoft's phases: <b>prepare a recovery plan → limit the damage → make it hard to get in</b>. Recovery is first because it removes the reason to pay. Privileged access <b>and</b> detection belong to phase two.</p>
<ul>
<li>❌ <b>B.</b> Helps an investigation later. It doesn't help you recover or limit the damage.</li>
<li>❌ <b>E.</b> Good data protection, but it isn't one of the three phases. It doesn't stop encryption or deletion.</li>
</ul>
<p>💡 <b>Remember:</b> Recover, restrict, resist.</p>
</details>

---

### Question 13

A company uses Microsoft Entra Internet Access on all laptops. You need to recommend a web filtering design that meets the following requirements:

- Websites in the categories gambling and weapons are blocked for everybody, also when a user has no matching Conditional Access policy.
- Social networks are blocked, except for the marketing department.

**What should you use for each requirement?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Block gambling, weapons and social networks for everybody | **A.** The baseline profile<br>**B.** A traffic forwarding profile<br>**C.** A security profile linked to a Conditional Access policy for all users | |
| 2 | Allow social networks for the marketing department | **A.** A second baseline profile for marketing<br>**B.** A security profile linked to a Conditional Access policy for marketing<br>**C.** An exclusion of marketing from the forwarding profile | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = A, 2 = B</b></p>
<ul>
<li><b>1 → A. The baseline profile.</b> The <b>baseline profile</b> applies to all traffic, without a Conditional Access policy. A forwarding profile only decides which traffic enters the service.</li>
<li><b>2 → B. A security profile linked to a Conditional Access policy for marketing.</b> A linked security profile is checked <b>before</b> the baseline profile. There's only one baseline profile. An exclusion would remove <b>all</b> protection.</li>
</ul>
<p>💡 <b>Remember:</b> Everybody = baseline profile. Exception for a group = security profile + Conditional Access.</p>
</details>

---

### Question 14

During an investigation, you find a third-party calendar app. 64 employees gave it permission to read all their mail, without asking an administrator. The app was harmless for a year, and then began to download thousands of messages each night. No password was stolen.

You need to recommend a solution that meets the following requirements:

- Employees must not be able to give unknown apps such permissions by themselves.
- Apps that suddenly use their permissions in an unusual way must be detected and disabled automatically.

**Which two actions should you recommend?**

*Select two. Each correct answer is worth one point.*

- **A.** Change the user consent settings in Microsoft Entra ID, and enable the admin consent workflow
- **B.** Enable app governance in Microsoft Defender for Cloud Apps, and create app policies
- **C.** Create a Conditional Access policy that requires phishing-resistant MFA for all users
- **D.** Create a session policy in Microsoft Defender for Cloud Apps that blocks downloads
- **E.** Create a user risk policy in Microsoft Entra ID Protection that requires a password change

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A and B</b></p>
<ul>
<li>✅ <b>A.</b> Employees <b>ask</b>, and an administrator decides.</li>
<li>✅ <b>B.</b> Watches apps that use Microsoft Graph, finds <b>unusual data use</b>, and can disable the app.</li>
<li>❌ <b>C.</b> The app has its own token. It doesn't sign in as the user again.</li>
<li>❌ <b>D.</b> Session policies control <b>people in a browser</b>, not an app that calls an API at night.</li>
<li>❌ <b>E.</b> No password was stolen. The <b>consent</b> stays valid after a password change.</li>
</ul>
<p>💡 <b>Remember:</b> An app with consent is a guest with its own key. Take back the consent, not the password.</p>
</details>

---

### Question 15

The finance team receives a mail that asks for payment to a new bank account. It has no links and no attachments. The sender address is the real address of a supplier, and not a look-alike. But the mail was sent from a server that the supplier doesn't use. SPF and DKIM fail, and the supplier has no DMARC policy.

**Which feature of Microsoft 365 should recognize this mail?**

- **A.** Zero-hour auto purge
- **B.** Impersonation protection
- **C.** Safe Links
- **D.** Spoof intelligence

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Removes mail that Microsoft <b>later</b> finds harmful. It doesn't check whether the sender is real.</li>
<li>❌ <b>B.</b> The near miss. Looks for addresses that are <b>similar</b> to protected people and domains. This address is the real one.</li>
<li>❌ <b>C.</b> There are no links.</li>
<li>✅ <b>D.</b> Finds mail that <b>forges</b> a real domain, also when the owner of the domain has no DMARC policy.</li>
</ul>
<p>💡 <b>Remember:</b> Forged = spoofing. Looks similar = impersonation.</p>
</details>

---

### Question 16

A company has 3,000 Windows 11 laptops in five countries. They are joined to Microsoft Entra ID and managed with Microsoft Intune. Windows LAPS stores the local administrator passwords in Microsoft Entra ID.

You need to make sure that support technicians in Madrid can read the passwords of laptops in Madrid only. The solution must follow the principle of least privilege.

**What should you recommend for the technicians?**

- **A.** A Microsoft Entra role at tenant scope that is eligible in PIM
- **B.** A custom Microsoft Entra role with only the permission to read LAPS passwords, at tenant scope
- **C.** A Microsoft Entra role with an administrative unit as its scope
- **D.** An Intune role with a scope tag for the laptops in Madrid

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Limits the <b>time</b>, not the laptops.</li>
<li>❌ <b>B.</b> The near miss. The <b>right</b> is small, but it works for every laptop in the company.</li>
<li>✅ <b>C.</b> An administrative unit can contain <b>devices</b>, and limits where the role works.</li>
<li>❌ <b>D.</b> Scope tags limit what people see in Intune. These passwords are protected by permissions in <b>Entra ID</b>.</li>
</ul>
<p>💡 <b>Remember:</b> Which right, where, how long: role, administrative unit, PIM. Here "where" decides.</p>
</details>

---

### Question 17

A consultancy has about 900 guest users in more than 200 Microsoft Teams teams. Many projects ended long ago. Central IT does not know which guests are still needed. Only the team owners know.

You plan an access review that repeats every quarter. The solution must meet the following requirements:

- If an owner doesn't answer, guests who signed in during the last 30 days must keep their access. All other guests must lose it.
- Central IT must not have to decide or click in single cases.

**Which settings should you recommend?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Reviewers | **A.** Group owners<br>**B.** Managers of users<br>**C.** Users review their own access | |
| 2 | If reviewers don't respond | **A.** Take recommendations<br>**B.** Remove access<br>**C.** No change | |
| 3 | Apply the results | **A.** Apply the results manually after the review<br>**B.** Send the results to the group owners<br>**C.** Auto apply results to the resource | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = A, 2 = A, 3 = C</b></p>
<ul>
<li><b>1 → A. Group owners.</b> The owners know the projects. Guests would say yes, and guests often have <b>no manager</b> in your tenant.</li>
<li><b>2 → A. Take recommendations.</b> The recommendation looks at the <b>sign-ins of the last 30 days</b>. "Remove access" is the near miss: it would also hit active guests of a busy owner.</li>
<li><b>3 → C. Auto apply results to the resource.</b> Without auto apply, somebody in IT must click.</li>
</ul>
<p>💡 <b>Remember:</b> In access reviews, always check three things: who reviews, what silence means, and auto-apply.</p>
</details>

---

### Question 18

The chief financial officer wants one number that shows how well mailboxes, file sharing and user sign-in are protected. It must come with a list of improvements and a comparison with similar organizations.

**What should you use?**

- **A.** The secure score in Microsoft Defender for Cloud
- **B.** The compliance score in Microsoft Purview Compliance Manager
- **C.** Microsoft Secure Score
- **D.** The Identity Secure Score in Microsoft Entra

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Covers <b>Azure, AWS and Google Cloud</b> resources, not mailboxes.</li>
<li>❌ <b>B.</b> Measures progress towards <b>regulations</b>, not security posture.</li>
<li>✅ <b>C.</b> Covers Microsoft 365 and identity, gives <b>improvement actions</b>, and compares you with similar organizations.</li>
<li>❌ <b>D.</b> Only the identity part. Mailboxes and file sharing are missing.</li>
</ul>
<p>💡 <b>Remember:</b> Mailboxes and sharing = Microsoft Secure Score. Virtual machines and storage = Defender for Cloud.</p>
</details>

---

### Question 19

A company uses Azure landing zones. Under the Landing zones management group there are two child groups: Corp for internal applications, and Online for internet-facing applications. An automated process creates new subscriptions every week, and places them in one of the two groups. Platform subscriptions are under a separate Platform management group.

You need to recommend policy assignments that meet the following requirements:

- All application subscriptions must send their activity log to a central Log Analytics workspace.
- Internal applications must not have public IP addresses. Internet-facing applications may have them.
- Platform subscriptions are managed by another team and must not be affected.
- Minimize the number of assignments and exemptions.

**Where should you assign each policy?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | DeployIfNotExists policy for the activity log | **A.** The tenant root group<br>**B.** Corp and Online<br>**C.** Landing zones | |
| 2 | Deny policy for public IP addresses | **A.** Corp<br>**B.** Each subscription in Corp<br>**C.** Landing zones, with exemptions for the subscriptions in Online | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = C, 2 = A</b></p>
<ul>
<li><b>1 → C. Landing zones.</b> Landing zones covers both child groups with <b>one</b> assignment. The root group would also hit the platform team.</li>
<li><b>2 → A. Corp.</b> Corp is the lowest group that contains everything the rule applies to. Exemptions would grow every week.</li>
</ul>
<p>💡 <b>Remember:</b> As high as needed, no higher.</p>
</details>

---

### Question 20

An energy company has 40 Azure subscriptions under one management group. A new regulation says that storage accounts must accept only encrypted connections. About 1,100 storage accounts exist, and 300 of them still accept plain HTTP.

Development teams create storage accounts every day with their own templates. Many templates set the property "secure transfer required" to false.

You need to recommend an Azure Policy assignment that meets the following requirements:

- Deployments by the development teams must not fail.
- New and existing storage accounts must follow the rule within a month.
- Compliance must be reported.

**Which effect should you use, and what should you do about the existing accounts?**

- **A.** Audit, with an alert for the subscription owners
- **B.** Append, with a remediation task
- **C.** Deny, with exemptions for the existing accounts
- **D.** Modify, with a remediation task

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Nothing fails and nothing is corrected. People must do the work.</li>
<li>❌ <b>B.</b> The near miss. If the template already sets <b>another value</b>, Append acts like a Deny, and the deployment fails. It also can't correct existing resources.</li>
<li>❌ <b>C.</b> Deployments would fail, and the old accounts would stay wrong.</li>
<li>✅ <b>D.</b> Modify <b>changes the value</b> during deployment, so nothing fails. The remediation task corrects the 300 existing accounts.</li>
</ul>
<p>💡 <b>Remember:</b> Deny stops. Audit tells. Modify repairs, and old resources need a remediation task.</p>
</details>

---

### Question 21

A research institute has an Azure Synapse workspace that was created two years ago without special network settings. It uses dedicated SQL pools and Apache Spark pools. An audit found that a data scientist could copy patient data from a Spark notebook to a storage account of another organization.

You need to make sure that the workspace can send data only to approved targets. Administrative effort must be minimized.

**What should you do first?**

- **A.** Configure IP firewall rules on the existing workspace
- **B.** Add managed private endpoints to the existing workspace
- **C.** Create a new workspace with a managed virtual network and data exfiltration protection
- **D.** Enable data exfiltration protection in the settings of the existing workspace

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Control who can connect <b>to</b> the workspace, not where data goes.</li>
<li>❌ <b>B.</b> They need a managed virtual network, which this workspace <b>doesn't have</b>.</li>
<li>✅ <b>C.</b> Both settings can only be chosen <b>when a workspace is created</b>. Then data leaves only through approved managed private endpoints.</li>
<li>❌ <b>D.</b> The near miss. The feature is right, but it <b>can't be turned on later</b>.</li>
</ul>
<p>💡 <b>Remember:</b> Some protections are only for new resources. "Already exists" in the question is a warning sign.</p>
</details>

---

### Question 22

A news publisher runs its website on Azure App Service in two regions. Azure Front Door Standard with a web application firewall (WAF) policy is in front of it. An access restriction in App Service allows only the service tag AzureFrontDoor.Backend.

During a test, a consultant created an Azure Front Door profile in another subscription, pointed it at the publisher's App Service, and reached the website without passing the publisher's WAF.

You need to prevent this. The tier of Azure Front Door must not change.

**What should you recommend?**

- **A.** Allow only the published IP addresses of Azure Front Door
- **B.** Use Private Link between Azure Front Door and App Service
- **C.** Enable the Microsoft-managed rule set in the WAF policy
- **D.** Check the X-Azure-FDID header in the access restriction

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> The same addresses serve <b>all</b> Front Door customers.</li>
<li>❌ <b>B.</b> Technically the strongest, but Private Link to the origin needs Front Door <b>Premium</b>.</li>
<li>❌ <b>C.</b> Needs Premium too, and the attack goes <b>around</b> the WAF.</li>
<li>✅ <b>D.</b> The service tag means "some Front Door". The <b>header</b> means "<b>our</b> Front Door".</li>
</ul>
<p>💡 <b>Remember:</b> Service tag = any customer's Front Door. Front Door ID = yours.</p>
</details>

---

### Question 23

A law firm finds out that employees paste client text into public generative AI websites. All 600 laptops run Windows 11 and are onboarded to Microsoft Defender for Endpoint and Microsoft Purview. All users have Microsoft 365 E5.

You need to recommend a solution for secure AI adoption. The solution must meet the following requirements:

- Identify which AI apps are used, and show a risk score for each of them.
- Prevent text with client identifiers from being pasted into an AI website.
- Employees must still be able to use AI websites for other work.

**Which two solutions should you include?**

*Select two. Each correct answer is worth one point.*

- **A.** A data loss prevention policy for the Microsoft 365 Copilot location
- **B.** Endpoint data loss prevention in Microsoft Purview
- **C.** Prompt Shields in Azure AI Content Safety
- **D.** Cloud discovery in Microsoft Defender for Cloud Apps
- **E.** Web content filtering in Microsoft Entra Internet Access

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B and D</b></p>
<ul>
<li>❌ <b>A.</b> Controls Microsoft 365 Copilot, not public websites.</li>
<li>✅ <b>B.</b> Checks what is <b>pasted or uploaded</b> in the browser on the device, and can block only that.</li>
<li>❌ <b>C.</b> Protects AI apps that <b>you build</b> from harmful prompts.</li>
<li>✅ <b>D.</b> Finds the apps in use from Defender for Endpoint data, and gives each app a <b>risk score</b>.</li>
<li>❌ <b>E.</b> Blocks a whole <b>category</b> of websites. Employees must still be able to use them.</li>
</ul>
<p>💡 <b>Remember:</b> First see it (discovery), then stop the data (Endpoint DLP). You don't have to block AI.</p>
</details>

---

### Question 24

Three Azure virtual machines each run a different job. Each job must read one blob container, and must not be able to read the containers of the other jobs. When a virtual machine is deleted, its access must end without any action by an administrator. No credentials may be stored.

**What should you use?**

- **A.** A system-assigned managed identity for each virtual machine
- **B.** A user-assigned managed identity for each virtual machine
- **C.** An app registration with a certificate for each virtual machine
- **D.** One user-assigned managed identity for all three virtual machines

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Its life is tied to the machine. Delete the machine, and the <b>identity is gone</b> too.</li>
<li>❌ <b>B.</b> The near miss. Separate rights, but the identity and its access <b>stay</b> after the machine is deleted.</li>
<li>❌ <b>C.</b> The certificate is a stored credential.</li>
<li>❌ <b>D.</b> Each job could read <b>all</b> containers. Right for many machines that do the same job.</li>
</ul>
<p>💡 <b>Remember:</b> Dies with the machine = system-assigned. Shared or must survive = user-assigned.</p>
</details>

---

## Series - Meets the Goal

*All three questions use this scenario. Each one has a different solution. More than one solution can be right, or none. In the real exam you can't go back to these.*

A company has 200 Azure administrators. Some of them have permanent Owner assignments on production subscriptions. All users have Microsoft 365 E5. Every administrator has a FIDO2 security key, but many also use text messages for multifactor authentication.

You need to design access to the Owner role. The solution must meet the following requirements:

- Administrators must not hold the role when they are not using it.
- Each use must be approved by another person, and must end after four hours at most.
- To get the role, an administrator must use phishing-resistant authentication.

---

### Question 25

*Series question. Use the series scenario above.*

**Solution:** You replace the permanent assignments with eligible assignments in Microsoft Entra Privileged Identity Management (PIM). In the role settings, you set a maximum activation duration of four hours, require approval, and require Azure MFA on activation.

**Does this meet the requirements?**

- **A.** Yes
- **B.** No

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> The role is time-limited and approved. But "require Azure MFA" accepts <b>any</b> MFA method, including text messages.</li>
<li>✅ <b>B.</b> A text message passes this check, and it can be phished. The third requirement fails.</li>
</ul>
<p>💡 <b>Remember:</b> "MFA" and "phishing-resistant MFA" are different requirements.</p>
</details>

---

### Question 26

*Series question. Use the series scenario above.*

**Solution:** You replace the permanent assignments with eligible assignments in PIM. In the role settings, you set a maximum activation duration of four hours, require approval, and require a Conditional Access authentication context. You create a Conditional Access policy for that context that requires the phishing-resistant authentication strength.

**Does this meet the requirements?**

- **A.** Yes
- **B.** No

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Eligible removes standing access. Approval and four hours are set in the role. The authentication context forces the <b>security key</b> at activation.</li>
<li>❌ <b>B.</b> Nothing is missing: no standing access, approval, time limit and phishing-resistant sign-in are all enforced.</li>
</ul>
<p>💡 <b>Remember:</b> Authentication context is the bridge between PIM and an authentication strength.</p>
</details>

---

### Question 27

*Series question. Use the series scenario above.*

**Solution:** You keep the current role assignments. You create a Conditional Access policy that targets the administrators and the Windows Azure Service Management API, requires the phishing-resistant authentication strength, and sets the sign-in frequency to four hours.

**Does this meet the requirements?**

- **A.** Yes
- **B.** No

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> The sign-in is strong, and it's repeated after four hours. But the role never goes away.</li>
<li>✅ <b>B.</b> The administrators are still <b>permanent</b> Owners, and nobody approves anything. Sign-in frequency limits the <b>session</b>, not the role.</li>
</ul>
<p>💡 <b>Remember:</b> Conditional Access decides how you sign in. PIM decides whether you hold the role.</p>
</details>

---

## Single Questions Part 2

### Question 28

Firewalls send 2 TB of network logs to Microsoft Sentinel each day. Six analytics rules search the logs of the last 14 days every hour, and threat hunters use the last three months. Older logs are queried with KQL only a few times a year. All logs must be kept for seven years.

You need to minimize costs.

**Where should you store the logs?**

- **A.** In an Azure Storage account, with a lifecycle management policy
- **B.** In the analytics tier for two years, and then in the data lake tier
- **C.** In the analytics tier for 90 days, and then in the data lake tier
- **D.** In the data lake tier only

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Cheap, but neither rules nor KQL queries in Sentinel can simply use it.</li>
<li>❌ <b>B.</b> Works, but you pay the high price for <b>21 months</b> that nobody needs.</li>
<li>✅ <b>C.</b> Analytics rules and daily hunting need the <b>analytics tier</b>. After that, the data lake is the cheap place, for up to 12 years.</li>
<li>❌ <b>D.</b> The near miss. The cheapest place, but these logs feed <b>detection rules</b> every hour. Right if no rule used them.</li>
</ul>
<p>💡 <b>Remember:</b> Rule needs it = analytics tier. Investigation only = data lake. Most designs combine both.</p>
</details>

---

### Question 29

You need to choose Microsoft Defender for Cloud plans for four workloads. You must buy only what each workload needs.

**Which plan should you choose for each workload?**

*Match each item with one option. Each option is used once or not at all. Each correct match is worth one point.*

| # | Item | Your answer |
| --- | --- | --- |
| 1 | A storage account where customers upload files that may contain malware | |
| 2 | Detection of suspicious role assignments and mass deletions through the Azure management API | |
| 3 | SQL Server on virtual machines in AWS, connected with Azure Arc | |
| 4 | Azure Database for PostgreSQL | |

**Options**

- **A.** Defender for Storage
- **B.** Defender for SQL servers on machines
- **C.** Defender for Azure SQL databases
- **D.** Defender for Servers
- **E.** Defender for open-source relational databases
- **F.** Defender for Key Vault
- **G.** Defender for Resource Manager

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = A, 2 = G, 3 = B, 4 = E</b></p>
<ul>
<li><b>1 → A. Defender for Storage.</b> Has <b>malware scanning</b> on upload.</li>
<li><b>2 → G. Defender for Resource Manager.</b> Watches the <b>management layer</b>, whatever the resource is.</li>
<li><b>3 → B. Defender for SQL servers on machines.</b> Follows SQL Server to <b>any machine</b>, with Arc as the bridge.</li>
<li><b>4 → E. Defender for open-source relational databases.</b> PostgreSQL and MySQL have their <b>own</b> plan.</li>
</ul>
<p>💡 <b>Remember:</b> Find the noun in the sentence, then name the plan.</p>
</details>

---

### Question 30

A chemical company with sites in four countries lost the recipe for a new coating. An engineer had resigned, and downloaded 4,000 files during the notice period. Each single action was allowed. Resignation dates are stored in a cloud HR system. All users have Microsoft 365 E5.

You need to recommend a solution that meets the following requirements:

- Detect unusual copying by employees who have resigned.
- Make data loss prevention stricter for a person when their risk is elevated, and relax it again when the risk goes down. No administrator may have to change a policy.
- An analyst may see only cases of employees in the analyst's own country.

**What should you include in the recommendation?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Detection | **A.** Insider Risk Management with an HR connector<br>**B.** User risk detections in Microsoft Entra ID Protection<br>**C.** Communication Compliance with a policy for departing users | |
| 2 | Stricter data loss prevention | **A.** A DLP policy for a dynamic group of departing employees<br>**B.** Adaptive Protection<br>**C.** A Conditional Access policy with the insider risk condition | |
| 3 | Limit for the analysts | **A.** Anonymized user names<br>**B.** A separate policy for each country<br>**C.** Administrative units | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = A, 2 = B, 3 = C</b></p>
<ul>
<li><b>1 → A. Insider Risk Management with an HR connector.</b> The HR connector delivers the <b>resignation date</b>. Communication Compliance reads messages. User risk means that the <b>account</b> may be stolen, and this person is the real owner.</li>
<li><b>2 → B. Adaptive Protection.</b> Adaptive Protection passes the <b>risk level</b> to DLP and takes it back. A group knows who resigned, not who is risky. Conditional Access blocks sign-in, and doesn't change DLP.</li>
<li><b>3 → C. Administrative units.</b> Administrative units limit <b>whose cases</b> an analyst sees. Anonymized names only hide who it is. A policy for each country decides who is watched, not who may look.</li>
</ul>
<p>💡 <b>Remember:</b> Stolen account = ID Protection. Dishonest owner = Insider Risk Management.</p>
</details>

---

### Question 31

Microsoft Defender for Cloud shows 2,300 open recommendations. The team can complete about 20 a month. You find the following items:

- 61 virtual machines in an isolated test network have a critical vulnerability.
- A managed identity with the Contributor role on the production subscription is used by nine virtual machines. Five attack paths to the customer database go through it.
- One internet-facing web server has a vulnerability with medium severity. It has no identity and is in an empty subnet.
- 140 storage accounts do not have diagnostic logging.

**What should the team do first?**

- **A.** Reduce the rights of the managed identity
- **B.** Update the internet-facing web server
- **C.** Update the 61 virtual machines in the test network
- **D.** Enable diagnostic logging on the storage accounts

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> It's a <b>choke point</b>. One change closes five paths to the most valuable data.</li>
<li>❌ <b>B.</b> Exposed, so it's tempting. But an attacker has nowhere to go from there.</li>
<li>❌ <b>C.</b> Critical severity, but isolated. They lead <b>nowhere</b>.</li>
<li>❌ <b>D.</b> Helps an investigation. It closes no path.</li>
</ul>
<p>💡 <b>Remember:</b> Count the paths that go through it, not the findings.</p>
</details>

---

### Question 32

During a penetration test, a tester with a normal domain account requested Kerberos service tickets for 35 service accounts. The tester cracked the passwords of nine accounts offline in one night. One of them has administrator rights on all file servers.

The accounts run Windows services on domain-joined servers. Their passwords were set by hand when the servers were installed, and have never been changed.

You need to remove this weakness with the least administrative effort.

**What should you recommend?**

- **A.** Microsoft Entra Password Protection for Active Directory
- **B.** Windows Local Administrator Password Solution (Windows LAPS)
- **C.** Group managed service accounts
- **D.** The Protected Users group

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Blocks <b>weak new</b> passwords. The old ones stay, and people still choose them.</li>
<li>❌ <b>B.</b> Manages the <b>local administrator</b> password of each computer, not domain service accounts.</li>
<li>✅ <b>C.</b> This is <b>Kerberoasting</b>. The passwords become long and random, and change automatically, so cracking them isn't practical.</li>
<li>❌ <b>D.</b> Made for <b>people</b> with high rights. Service accounts in it can stop working.</li>
</ul>
<p>💡 <b>Remember:</b> Service ticket cracked offline = Kerberoasting → managed service accounts.</p>
</details>

---

### Question 33

A payroll company runs its main application on 14 Azure virtual machines. The application uses SQL Server on two of them. On the last two days of each month, 900 customers use the application to pay their employees.

You need to recommend a business continuity design. The solution must meet the following requirements:

- If the Azure region fails, the application must run in another region within one hour. At most 15 minutes of data may be lost.
- If ransomware is found that has been active for weeks, it must be possible to restore any day of the past 60 days, even when an administrator account was stolen.
- The application must not be changed.
- Minimize costs.

**What should you use for each event?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Loss of the region | **A.** Virtual machines in three availability zones<br>**B.** Azure Backup with Cross Region Restore<br>**C.** Azure Site Recovery | |
| 2 | Ransomware that was active for weeks | **A.** Incremental snapshots in the resource group of the application<br>**B.** App-consistent recovery points in Azure Site Recovery<br>**C.** Azure Backup with locked immutability | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = C, 2 = C</b></p>
<ul>
<li><b>1 → C. Azure Site Recovery.</b> Site Recovery replicates all the time and starts the machines in order. A restore from backup is too slow and too old. Zones don't survive the loss of a <b>region</b>.</li>
<li><b>2 → C. Azure Backup with locked immutability.</b> Site Recovery keeps points for <b>days</b>, and copies the encrypted disks too. Snapshots can be deleted with the stolen account.</li>
</ul>
<p>💡 <b>Remember:</b> Keep running somewhere else = Site Recovery. Go back in time = Backup. Most real designs need both.</p>
</details>

---

### Question 34

An external printing company must upload files to one blob container for the next 90 days. It has no account in your tenant. Shared key access is allowed on the storage account.

You need to be able to end the access of this company at any time, without affecting other applications that use the storage account. The access must be given once, for the whole period.

**What should you use?**

- **A.** An account shared access signature
- **B.** A service shared access signature with a stored access policy
- **C.** A service shared access signature without a stored access policy
- **D.** A user delegation shared access signature

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Opens more than one container, and can't use a stored access policy.</li>
<li>✅ <b>B.</b> The policy on the container can be <b>changed or deleted</b> at any time, which ends this access only.</li>
<li>❌ <b>C.</b> The near miss. Can run for 90 days, but ending it early means a <b>new account key</b>, which hits all other applications.</li>
<li>❌ <b>D.</b> Normally the best choice, but it's valid for <b>seven days</b> at most and doesn't work with a stored access policy.</li>
</ul>
<p>💡 <b>Remember:</b> Short access = user delegation. Long access that you can take back = stored access policy.</p>
</details>

---

### Question 35

You are the security architect of an insurance group. Four people ask for help in the same week.

**Which Microsoft resource should you give to each person?**

*Match each item with one option. Each option is used once or not at all. Each correct match is worth one point.*

| # | Item | Your answer |
| --- | --- | --- |
| 1 | The security director needs diagrams of security capabilities, including how Microsoft products work with products from other vendors | |
| 2 | The owner of one claims application must balance security against cost and reliability | |
| 3 | A cloud engineer needs prescriptive controls that can be measured with Azure Policy | |
| 4 | The IT director must organize subscriptions, teams and governance before 300 applications move to Azure | |

**Options**

- **A.** Cloud Adoption Framework for Azure (CAF)
- **B.** Microsoft Security Development Lifecycle (SDL)
- **C.** Microsoft Cybersecurity Reference Architectures (MCRA)
- **D.** Azure Well-Architected Framework (WAF)
- **E.** Microsoft cloud security benchmark (MCSB)
- **F.** Zero Trust adoption framework

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = C, 2 = D, 3 = E, 4 = A</b></p>
<ul>
<li><b>1 → C. Microsoft Cybersecurity Reference Architectures (MCRA).</b> Diagrams of capabilities and how they connect, including third parties.</li>
<li><b>2 → D. Azure Well-Architected Framework (WAF).</b> <b>One workload</b> and the trade-offs between its pillars.</li>
<li><b>3 → E. Microsoft cloud security benchmark (MCSB).</b> Controls you can <b>measure</b> in Defender for Cloud.</li>
<li><b>4 → A. Cloud Adoption Framework for Azure (CAF).</b> The <b>whole organization</b> moving to the cloud, including landing zones.</li>
</ul>
<p>💡 <b>Remember:</b> Diagrams, controls, company, workload.</p>
</details>

---

### Question 36

A logistics group has subsidiaries in Germany and Canada. All employees are in one Microsoft Entra tenant, and each country has its own Azure subscriptions. The group has one security operations centre (SOC) in Lisbon. It uses Microsoft Sentinel for the first time.

You need to design the workspaces. The solution must meet the following requirements:

- Logs of German systems must be stored in Germany, and logs of Canadian systems in Canada.
- Analysts in Lisbon must work on incidents from both countries together.
- Detection rules must be able to find the same attacker in both countries.
- Local IT teams must read only the logs of their own country.
- Minimize costs and administrative effort.

**What should you recommend?**

- **A.** One workspace in each country, in the existing tenant
- **B.** One workspace in Germany, with table-level access for the local teams
- **C.** One workspace in each country, each in a separate tenant, with Azure Lighthouse
- **D.** One workspace in West Europe, with resource-context access for the local teams

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> A workspace stores its data in <b>its own region</b>, so residency needs two. Cross-workspace rules and a common incident view bring the work together.</li>
<li>❌ <b>B.</b> The near miss. German data is right, Canadian data is not.</li>
<li>❌ <b>C.</b> Lighthouse connects <b>different tenants</b>. This company has one, and splitting it creates work. Right for a service provider with many customers.</li>
<li>❌ <b>D.</b> Separates who may <b>read</b>. The data is still stored in the wrong place.</li>
</ul>
<p>💡 <b>Remember:</b> One workspace is the default. Residency is a good reason to have more.</p>
</details>

---

### Question 37

Microsoft Defender for Containers scans the images in Azure Container Registry. Last month, a team deployed an image with a critical vulnerability to Azure Kubernetes Service (AKS). The scan had already found the vulnerability. All images come from an approved registry, and no container runs as privileged.

You need to refuse the deployment of such images.

**What should you recommend?**

- **A.** Gated deployment in Defender for Containers
- **B.** The Azure Policy definition that allows only trusted registries
- **C.** Runtime threat detection in Defender for Containers
- **D.** The Azure Policy initiative for restricted pod security standards

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Uses the <b>scan results</b> at the cluster's door, and can audit or deny.</li>
<li>❌ <b>B.</b> Already true here. The bad image <b>came from</b> the trusted registry.</li>
<li>❌ <b>C.</b> Raises an alert when a running container behaves badly. Too late.</li>
<li>❌ <b>D.</b> Checks <b>settings</b>, such as privileged mode, not vulnerabilities in the image.</li>
</ul>
<p>💡 <b>Remember:</b> Bad setting = Azure Policy. Bad scan result = gated deployment.</p>
</details>

---

### Question 38

An engineering company uses Microsoft 365 Copilot for 2,000 people. Three old HR sites in SharePoint are shared with "Everyone except external users". Employees now find salary data with Copilot.

Cleaning up the permissions will take six weeks, because hundreds of people outside HR need some of the files. The company has SharePoint Advanced Management. Until the cleanup is complete, the solution must meet the following requirements:

- Copilot and organization-wide search must not show content from the three sites.
- People who have access today must still be able to open the files directly.
- Copilot must keep working with the other 4,000 sites.

**What should you recommend for the next six weeks?**

- **A.** A data loss prevention policy for the Microsoft 365 Copilot location
- **B.** Restricted Content Discovery for the three sites
- **C.** Restricted SharePoint Search for the tenant
- **D.** Restricted access control for the three sites

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Works with <b>sensitivity labels</b> on files. Nothing says that these old files are labelled.</li>
<li>✅ <b>B.</b> Works <b>per site</b>. The content disappears from Copilot and organization-wide search, and permissions don't change.</li>
<li>❌ <b>C.</b> Turns the logic around: only an <b>allowed list</b> of up to 100 sites is searchable. That breaks Copilot for the others.</li>
<li>❌ <b>D.</b> Hides the content, but also <b>locks out</b> people outside the chosen group.</li>
</ul>
<p>💡 <b>Remember:</b> Three bad sites = Restricted Content Discovery. Only 100 good sites = Restricted SharePoint Search.</p>
</details>

---

### Question 39

Security administrators work in the Microsoft Entra admin center all day. You need to make sure that they sign in again with a phishing-resistant method whenever they change or delete a Conditional Access policy, even if they did so earlier that day. Their other tasks must not be affected.

**What should you include in the recommendation?**

- **A.** A Conditional Access policy for the Security Administrator role with an authentication strength
- **B.** A Conditional Access policy for Microsoft Admin Portals with sign-in frequency set to every time
- **C.** Role activation in PIM with an authentication context
- **D.** Protected actions with an authentication context

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Decides <b>how</b> they sign in, not when they must do it again.</li>
<li>❌ <b>B.</b> Hits <b>all</b> tasks in the portals.</li>
<li>❌ <b>C.</b> Checks when the role is <b>activated</b>. After that, each task is possible without another check.</li>
<li>✅ <b>D.</b> Adds the check to <b>single permissions</b>, such as deleting a policy. The context's Conditional Access policy asks for the strong method every time.</li>
</ul>
<p>💡 <b>Remember:</b> Role = PIM. One dangerous button = protected actions.</p>
</details>

---

### Question 40

A bank has a hub-and-spoke network in Azure. The hub contains Azure Firewall Standard. There are 12 spokes, and each is peered with the hub. Every subnet has a network security group.

An internal review lists the following findings:

- Traffic between two spokes does not appear in the firewall logs. The teams created a direct peering between the spokes to make things faster.
- Outbound web traffic is allowed by domain name, but nobody can see whether the encrypted traffic contains known attacks.
- The regulator asks for signature-based intrusion detection and prevention for traffic between spokes and to the internet.

The bank wants to use managed services only.

**Which two actions should you recommend?**

*Select two. Each correct answer is worth one point.*

- **A.** Remove the direct peering, and route spoke traffic through the hub
- **B.** Deploy Azure Web Application Firewall on an application gateway in the hub
- **C.** Set threat intelligence in Azure Firewall Standard to alert and deny
- **D.** Enable virtual network flow logs and traffic analytics
- **E.** Upgrade to Azure Firewall Premium

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A and E</b></p>
<ul>
<li>✅ <b>A.</b> The firewall can only inspect what <b>passes through it</b>.</li>
<li>❌ <b>B.</b> Protects <b>web apps</b> from incoming requests, not traffic between spokes or to the internet.</li>
<li>❌ <b>C.</b> Blocks known bad <b>addresses and domains</b>. It isn't signature-based, and can't look into encrypted traffic.</li>
<li>❌ <b>D.</b> Shows who talked to whom. It prevents nothing.</li>
<li>✅ <b>E.</b> <b>Premium</b> has TLS inspection and signature-based intrusion prevention. Standard has neither.</li>
</ul>
<p>💡 <b>Remember:</b> No route, no inspection. Intrusion prevention and TLS inspection = Premium.</p>
</details>

---

### Question 41

A SOC uses Microsoft Sentinel. When an incident shows that a user account is compromised, the account must be disabled at once. For 40 accounts on a list kept by the executive office, the on-call manager must approve first. The list changes often. The executive office must be able to update it without changing any automation.

**What should you use for each part of the solution?**

*Choose one option in each row. Each correct choice is worth one point.*

| # | For | Options | Your answer |
| --- | --- | --- | --- |
| 1 | Start the response when an incident is created | **A.** An automation rule<br>**B.** A data collection rule<br>**C.** A scheduled analytics rule | |
| 2 | Store the list of 40 accounts | **A.** A watchlist<br>**B.** Exclusions for automatic attack disruption<br>**C.** Conditions in the automation rule | |
| 3 | Ask the manager and disable the account | **A.** A playbook<br>**B.** A Conditional Access policy for high user risk<br>**C.** A task in the incident | |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = A, 2 = A, 3 = A</b></p>
<ul>
<li><b>1 → A. An automation rule.</b> An automation rule reacts to <b>incidents</b> and can run a playbook. An analytics rule creates incidents.</li>
<li><b>2 → A. A watchlist.</b> A watchlist is <b>data outside the logic</b>. The other two are settings that security staff must change.</li>
<li><b>3 → A. A playbook.</b> A playbook can <b>wait for an answer</b> and then act. A task is only a note for an analyst.</li>
</ul>
<p>💡 <b>Remember:</b> Trigger = automation rule. Changing list = watchlist. Waiting for a person = playbook.</p>
</details>

---

### Question 42

You review the Conditional Access design of a construction company. All users have Microsoft Entra ID P2. The following policies are enabled. Security defaults are turned off.

| Policy | Users | Apps | Conditions | Control |
| --- | --- | --- | --- | --- |
| CA01 | All users, except two emergency accounts | All | Excludes trusted locations | Require MFA |
| CA02 | All users | All | Legacy authentication clients | Block |
| CA03 | Administrators | All | None | Require phishing-resistant MFA |
| CA04 | All users, except two emergency accounts | All | High sign-in risk | Require MFA |

The trusted locations are the public addresses of 14 offices. Visitors use the same internet connection as employees.

**For each statement, select Yes if it is true. Otherwise, select No.**

*Each correct answer is worth one point.*

| # | Statement | Yes | No |
| --- | --- | --- | --- |
| 1 | A visitor in an office knows the password of an employee who has no administrator role. When the sign-in risk is low, the visitor must complete MFA to open the employee's mailbox. | ☐ | ☐ |
| 2 | An administrator in an office can sign in with a push notification from Microsoft Authenticator. | ☐ | ☐ |
| 3 | A mail client that uses basic authentication is blocked, also in an office. | ☐ | ☐ |

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: 1 = No, 2 = No, 3 = Yes</b></p>
<ul>
<li><b>1. No.</b> CA01 leaves out the office, and CA04 acts only on <b>high</b> risk. A password is enough.</li>
<li><b>2. No.</b> CA03 has <b>no</b> exclusion for locations, and a push notification isn't phishing-resistant.</li>
<li><b>3. Yes.</b> CA02 has no exclusion for locations.</li>
</ul>
<p>💡 <b>Remember:</b> Read each policy as a filter: who, which app, from where, which client. Zero Trust doesn't trust a location.</p>
</details>

---

### Question 43

Users on unmanaged devices must be able to open files in SharePoint and OneDrive in the browser only, without a download. This must apply to all sites, including sites that are created next year. Site owners must not have to choose anything.

**What should you configure?**

- **A.** A sensitivity label with the scope Files, and encryption
- **B.** A Conditional Access policy that requires a compliant device
- **C.** A sensitivity label with the scope Groups & sites
- **D.** A Conditional Access policy that uses app-enforced restrictions

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Protects each <b>file</b>. It doesn't change what a site allows on unmanaged devices.</li>
<li>❌ <b>B.</b> Blocks unmanaged devices <b>completely</b>. Users must still be able to open files in the browser.</li>
<li>❌ <b>C.</b> The near miss. Can set the same limit, but only for sites where somebody <b>selects the label</b>. Right if only some teams need it.</li>
<li>✅ <b>D.</b> SharePoint limits the session for <b>all sites</b> at once, now and later. The access setting for unmanaged devices in SharePoint must be "limited, web-only" too.</li>
</ul>
<p>💡 <b>Remember:</b> All sites = app-enforced restrictions. Chosen sites = container label.</p>
</details>

---

### Question 44

A refinery has 300 old temperature controllers. They speak only Modbus, have no identity, and cannot reach the internet. Their data must arrive in Azure IoT Hub.

**What should you use?**

- **A.** An Azure IoT Edge device as a protocol translation gateway
- **B.** An Azure IoT Edge device as a transparent gateway
- **C.** An OT network sensor in Microsoft Defender for IoT
- **D.** Azure IoT Hub Device Provisioning Service with an enrollment group

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> It <b>speaks Modbus</b> on one side and IoT Hub's language on the other, and uses its own identity.</li>
<li>❌ <b>B.</b> Passes traffic on for devices that have <b>their own identity</b> and already speak an IoT Hub protocol.</li>
<li>❌ <b>C.</b> <b>Watches</b> the traffic. It doesn't send process data to IoT Hub.</li>
<li>❌ <b>D.</b> Registers devices that can connect and prove who they are. These can't.</li>
</ul>
<p>💡 <b>Remember:</b> Can't speak the language = translation. Can speak it but can't get out = transparent.</p>
</details>

---

### Question 45

Developers in 22 subscriptions use Azure OpenAI models in Microsoft Foundry. All apps run in virtual networks, and connect to the models through private endpoints. Three of the apps are products of a supplier. They support API keys only. Twice this year, an API key was found in a public code repository.

You need to make sure that a leaked key can't be used from the internet, now or in the future. All apps must keep working.

**What should you recommend for the management group or the subscriptions?**

- **A.** An Azure Policy assignment that disables local authentication
- **B.** An Azure Policy assignment that disables public network access
- **C.** Push protection for secrets in all code repositories
- **D.** An Azure Key Vault in each subscription with a rotation period of 30 days

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> The near miss. The strongest answer, because keys stop working everywhere. But the three products of the supplier would <b>stop</b> too. Right if all apps support Entra ID.</li>
<li>✅ <b>B.</b> The key still exists, but it only works from <b>inside</b> your network. All apps already use private endpoints.</li>
<li>❌ <b>C.</b> Stops one way of leaking. The key itself stays valid.</li>
<li>❌ <b>D.</b> A leaked key still works for up to 30 days.</li>
</ul>
<p>💡 <b>Remember:</b> Can every app use Entra ID? Switch off the keys. If not, close the public door.</p>
</details>

---

## Score Yourself

Count a question only if **every** part is right. Log misses **and lucky guesses** in the error log of the [[Study Plan]].

| Domain | Questions | Your score |
| --- | --- | --- |
| **1. Best practices and priorities** | 2, 7, 8, 10, 12, 19, 23, 30, 33, 35 | ___ / 10 |
| **2. Operations, identity and compliance** | 1, 17, 20, 25, 26, 27, 28, 32, 36, 39, 41, 42 | ___ / 12 |
| **3. Infrastructure** | 3, 4, 5, 13, 16, 18, 22, 29, 31, 37, 40, 44, 45 | ___ / 13 |
| **4. Applications and data** | 6, 9, 11, 14, 15, 21, 24, 34, 38, 43 | ___ / 10 |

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
| 1 | 2 | [[Entra Connect and Cloud Sync]] · [[Identity as the Security Perimeter]] |
| 2 | 1 | [[Immutable Vault vs Resource Lock]] · [[Resource Guard]] · [[Ransomware Resiliency and BCDR]] |
| 3 | 3 | [[Security Posture Assessments]] · [[Azure Arc]] · [[CSPM and CWPP]] |
| 4 | 3 | [[Global Secure Access]] · [[Evaluating Network Security and SSE Solutions]] · [[Microsoft Entra Application Proxy]] |
| 5 | 3 | [[OT and ICS Security]] |
| 6 | 4 | [[Managed Identities]] · [[Service Endpoint vs Private Endpoint vs Private Link]] · [[Azure App Service]] |
| 7 | 1 | [[DevOps Security]] · [[GitHub Advanced Security]] |
| 8 | 1 | [[DevOps Security]] · [[GitHub Advanced Security]] · [[Shift left (WAF)]] |
| 9 | 4 | [[API Management and Security]] · [[OAuth 2.0 and OpenID Connect]] |
| 10 | 1 | [[Azure Update Manager]] · [[Security Updates and Patch Management]] · [[Azure Arc]] |
| 11 | 4 | [[Azure SQL Security]] · [[SQL Data Protection (TDE, Ledger, TDS 8.0)]] · [[Key Vault]] |
| 12 | 1 | [[Ransomware Resiliency and BCDR]] · [[Order Questions Cheat Sheet]] · [[Rapid Modernization Plan (RaMP)]] |
| 13 | 3 | [[Global Secure Access]] · [[Evaluating Network Security and SSE Solutions]] |
| 14 | 4 | [[SaaS Application Discovery and Control]] · [[OAuth 2.0 and OpenID Connect]] |
| 15 | 4 | [[Microsoft Defender for Office 365]] |
| 16 | 3 | [[Windows LAPS]] · [[Administrative Units]] · [[Microsoft Entra Built-in Roles]] |
| 17 | 2 | [[Microsoft Entra ID Governance]] · [[External Identities (B2B and B2C)]] |
| 18 | 3 | [[Secure Score Mechanics]] · [[Secure Score Cheat Sheet]] |
| 19 | 1 | [[Azure Landing Zones]] · [[Azure Policy Scope]] · [[Azure Policy]] |
| 20 | 2 | [[Azure Policy]] · [[Azure Policy Scope]] · [[Compliance and Privacy]] |
| 21 | 4 | [[Azure Synapse Analytics]] · [[Private Link]] |
| 22 | 3 | [[Front Door and Application Gateway]] · [[Azure App Service]] · [[Azure Web Application Firewall]] |
| 23 | 1 | [[AI and Copilot Security Architecture]] · [[SaaS Application Discovery and Control]] · [[Purview Data Loss Prevention]] |
| 24 | 4 | [[Managed Identities]] · [[Workload Identity Federation]] |
| 25 | 2 | [[PIM]] · [[Authentication Context]] · [[Authentication Methods and Strengths]] |
| 26 | 2 | [[PIM]] · [[Authentication Context]] · [[Conditional Access]] |
| 27 | 2 | [[PIM]] · [[Conditional Access]] · [[Authentication Methods and Strengths]] |
| 28 | 2 | [[Microsoft Sentinel]] · [[Azure Security Logging]] · [[Services and Cost]] |
| 29 | 3 | [[Cloud Workload Protection (CWPP)]] · [[Defender Cheat Sheet]] |
| 30 | 1 | [[Insider Risk Management]] · [[Purview Data Loss Prevention]] |
| 31 | 3 | [[Microsoft Security Exposure Management]] · [[CSPM and CWPP]] |
| 32 | 2 | [[Securing Active Directory Domain Services (AD DS)]] · [[Microsoft Defender for Identity]] |
| 33 | 1 | [[Azure Site Recovery]] · [[Azure Backup]] · [[Ransomware Resiliency and BCDR]] |
| 34 | 4 | [[Azure Storage Security]] |
| 35 | 1 | [[Frameworks Cheat Sheet]] · [[Microsoft Cybersecurity Reference Architectures (MCRA)]] · [[Microsoft Cloud Security Benchmark (MCSB)]] |
| 36 | 2 | [[Sentinel Workspaces]] · [[Microsoft Sentinel]] · [[Compliance and Privacy]] |
| 37 | 3 | [[Container and Kubernetes Security]] |
| 38 | 4 | [[AI and Copilot Security Architecture]] · [[Securing Microsoft 365]] |
| 39 | 2 | [[Authentication Context]] · [[Conditional Access]] · [[Microsoft Entra Built-in Roles]] |
| 40 | 3 | [[Azure Firewall]] · [[Network Security Architecture]] · [[NSG vs Azure Firewall]] |
| 41 | 2 | [[Playbooks and Automation Rules]] · [[Sentinel Watchlists]] · [[Logic Apps]] |
| 42 | 2 | [[Conditional Access Design and Deployment]] · [[Conditional Access]] · [[Zero Trust]] |
| 43 | 4 | [[Securing Microsoft 365]] · [[Conditional Access]] · [[Sensitivity Labels]] |
| 44 | 3 | [[Azure IoT Edge]] · [[IoT Device Authentication and Transport Security]] |
| 45 | 3 | [[Securing AI Services (Microsoft Foundry)]] · [[Azure Policy]] · [[Private Link]] |

---

## Related

- [[Exam MCQ Sets]] — how to use the sets
- [[MCQ Set 2]] · [[MCQ Set 3]]
- [[MCQ Practice]] — 45 more questions, sorted by topic
- [[CertCrush Ten Traps - Worked Examples]] · [[Answering Design Questions]]
- [[Exam Objectives]]
