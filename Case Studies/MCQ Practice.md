---
tags:
  - sc100
type: practice
aliases:
  - MCQ
  - MCQs
  - Practice Questions
---

# MCQ Practice

> [!IMPORTANT]
> - **45 original questions** at exam level: endpoints, networks and PaaS, containers and AI, ransomware and backup, GitHub.
> - **Click "Show or hide the answer" to open it. Click again to close it.**
> - **Decide first, then click.** Say why each wrong option is wrong.
> - **Exam trap:** most wrong options here are **real, useful tools** that miss **one** requirement. Find the requirement that decides.

These are original practice questions. None of them is a real exam question.

---

## How to Use This Page

1. Do one part at a time, closed-book. Allow about **1 minute 40 seconds** for each question.
2. Write your answers down **before** you open any.
3. Log every miss **and every lucky guess** in the error log of the [[Study Plan]].
4. Repeat the missed ones after 1, 3 and 7 days.

| Part | Questions |
| --- | --- |
| [[#Part 1 - Client and Server Endpoints\|Part 1 - Client and Server Endpoints]] | 1–9 |
| [[#Part 2 - Networks, PaaS and SaaS\|Part 2 - Networks, PaaS and SaaS]] | 10–20 |
| [[#Part 3 - Containers, AI, IoT and OT\|Part 3 - Containers, AI, IoT and OT]] | 21–27 |
| [[#Part 4 - Ransomware and Backup\|Part 4 - Ransomware and Backup]] | 28–38 |
| [[#Part 5 - DevSecOps and GitHub\|Part 5 - DevSecOps and GitHub]] | 39–45 |

**Target:** 80% or better in **every** part. Questions marked *select two* need both answers to count.

> [!TIP]
> In Obsidian, use **Reading view** (`Ctrl` + `E`) so that the answers open and close with one click.

---

## Part 1 - Client and Server Endpoints

### 1. Contractor phones

A Conditional Access policy requires a **compliant device** for Exchange Online and Microsoft Teams. Contractors use their own iOS and Android phones, and the contract forbids enrolling them. Since the policy went live, all contractors are blocked.

Contractors must get access again. Company data must not be copied into personal apps, and it must be removable without touching personal data.

*Select two. Each correct answer is worth one point.*

- **A.** Create an Intune compliance policy for iOS and Android
- **B.** Assign Intune app protection policies to the contractors
- **C.** Exclude the contractors from the Conditional Access policy
- **D.** Enroll the phones with an Android Enterprise work profile
- **E.** For contractors, change the grant control to **Require app protection policy**

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B and E</b></p>
<ul>
<li>❌ <b>A.</b> Compliance is only measured on <b>enrolled</b> devices.</li>
<li>✅ <b>B.</b> Protects the data <b>inside</b> the work apps: no copy and paste out, and selective wipe removes only company data. No enrollment needed.</li>
<li>❌ <b>C.</b> Access comes back, but nothing protects the data.</li>
<li>❌ <b>D.</b> A work profile keeps personal data separate, but it is still an <b>enrollment</b>. It also does nothing for iOS.</li>
<li>✅ <b>E.</b> Checks the app, not the device, so an unenrolled phone can pass.</li>
</ul>
<p>💡 <b>Remember:</b> One control guards the door (Conditional Access), one guards the data (app protection).</p>
</details>

---

### 2. Servers in two places

A company has 300 on-premises servers and 80 servers in AWS. All users have Microsoft 365 E5. The servers need endpoint detection and response **and** file integrity monitoring, managed in the same portal as the Azure virtual machines. Cost must be as low as possible.

What should you recommend?

- **A.** Connect the servers with Azure Arc and enable Defender for Servers Plan 1
- **B.** Onboard the servers to Defender for Endpoint Plan 2 from the E5 licences
- **C.** Add an AWS connector and enable agentless scanning in Defender CSPM
- **D.** Connect the servers with Azure Arc and enable Defender for Servers Plan 2

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Cheaper, and it has EDR, but <b>no file integrity monitoring</b>.</li>
<li>❌ <b>B.</b> User licences <b>don't cover servers</b>, and file integrity monitoring is missing.</li>
<li>❌ <b>C.</b> Agentless scanning is a periodic check, not EDR, and it leaves out the on-premises servers.</li>
<li>✅ <b>D.</b> Arc gives the servers an Azure identity. File integrity monitoring exists only in <b>Plan 2</b>.</li>
</ul>
<p>💡 <b>Remember:</b> "Lowest cost" only matters between options that meet every requirement.</p>
</details>

---

### 3. EDR at the lowest cost

You have 200 Windows Server virtual machines in Azure. Users have Microsoft 365 E5. The security team needs endpoint detection and response on the virtual machines. Management ports are already closed, and no other server features are needed. You must minimize cost.

What should you recommend?

- **A.** Defender for Servers Plan 2
- **B.** Defender for Endpoint Plan 1
- **C.** Defender for Servers Plan 1
- **D.** Defender for Endpoint Plan 2 from Microsoft 365 E5

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Works, but adds JIT, file integrity monitoring and agentless scanning that nobody asked for.</li>
<li>❌ <b>B.</b> Plan 1 of <b>Endpoint</b> has no EDR. Don't mix it up with Plan 1 of <b>Servers</b>, which does.</li>
<li>✅ <b>C.</b> Includes Defender for Endpoint with <b>full EDR</b>. Nothing else is needed, so Plan 2 is wasted money.</li>
<li>❌ <b>D.</b> The tempting one. E5 is licensed per <b>user</b> and doesn't include servers.</li>
</ul>
<p>💡 <b>Remember:</b> Endpoint Plan 1 has no EDR. Servers Plan 1 has it.</p>
</details>

---

### 4. The infected laptop

Laptops are enrolled in Microsoft Intune and onboarded to Microsoft Defender for Endpoint. When malware is active on a laptop, its user must lose access to Microsoft 365. Access must return by itself once the laptop is clean. Users on healthy devices must not be affected.

What should you include in the recommendation?

- **A.** An Intune compliance policy based on device risk, and a Conditional Access policy
- **B.** A Defender for Endpoint automated response that isolates the laptop
- **C.** A Conditional Access policy that blocks high sign-in risk
- **D.** A Conditional Access policy that requires a password change for high user risk

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Defender sets the risk, Intune marks the device not compliant, and Conditional Access blocks it. When the risk drops, access returns.</li>
<li>❌ <b>B.</b> Isolation cuts the whole network connection. It isn't an access decision for Microsoft 365, and releasing it is a separate action.</li>
<li>❌ <b>C.</b> Sign-in risk is about the <b>identity</b>. Malware on a laptop doesn't have to change it.</li>
<li>❌ <b>D.</b> Also about the identity. A new password doesn't clean a laptop.</li>
</ul>
<p>💡 <b>Remember:</b> Defender measures → Intune judges → Conditional Access decides.</p>
</details>

---

### 5. Shared clinic computers

Nurses and lab staff share the same Windows 11 computers. Each group may run **only its own** list of applications. Unapproved **drivers** must be blocked on every computer, for everyone.

What should you recommend?

- **A.** Attack surface reduction rules, plus controlled folder access
- **B.** AppLocker with separate rules for each group of users
- **C.** App Control for Business with one policy for each group of users
- **D.** App Control for Business for the whole device, plus AppLocker rules per group

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> These stop risky behaviour and protect folders. Neither is a list of allowed programs.</li>
<li>❌ <b>B.</b> Solves the per-group part, but AppLocker can't control <b>drivers</b>.</li>
<li>❌ <b>C.</b> App Control policies apply to the <b>whole device</b>. They can't tell two users apart.</li>
<li>✅ <b>D.</b> App Control covers drivers and the device baseline. AppLocker adds the <b>per-user</b> differences.</li>
</ul>
<p>💡 <b>Remember:</b> Per user → AppLocker. Drivers → App Control. Both → both.</p>
</details>

---

### 6. One password everywhere

A company has 4,000 hybrid-joined Windows 11 computers. All of them use the same local administrator password. Support staff must still be able to sign in locally when a computer is broken. Access to the passwords must be controlled by Microsoft Entra roles. No new servers may be deployed.

What should you recommend?

- **A.** Endpoint Privilege Management with support-approved elevation
- **B.** Privileged Identity Management for the local administrator account
- **C.** Windows LAPS with backup to Microsoft Entra ID
- **D.** Windows LAPS with backup to both AD DS and Microsoft Entra ID

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Lets a standard user run one approved task. The shared password stays the same everywhere.</li>
<li>❌ <b>B.</b> PIM controls Entra and Azure <b>roles</b>, not local accounts on a computer.</li>
<li>✅ <b>C.</b> A different, rotating password per computer, readable only by the right Entra roles.</li>
<li>❌ <b>D.</b> Not possible. A device backs up to <b>one or the other</b>.</li>
</ul>
<p>💡 <b>Remember:</b> Same local password on many machines → LAPS. One backup place, never two.</p>
</details>

---

### 7. Websites outside the office

Staff have Microsoft 365 **E3** and work from home without a VPN. They use Edge, Chrome and Firefox. The company wants to block whole **categories** of websites on company laptops, wherever the laptop is. You must minimize cost and add no infrastructure.

What should you recommend?

- **A.** Custom indicators in Defender for Endpoint for each website
- **B.** Web content filtering in Defender for Endpoint, with the current licences
- **C.** Web content filtering in Defender for Endpoint, after an upgrade to E5
- **D.** Web categories in Azure Firewall Premium

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Indicators list <b>single</b> addresses. They don't cover categories.</li>
<li>✅ <b>B.</b> E3 includes Defender for Endpoint Plan 1, and web content filtering is in <b>Plan 1</b>. It runs on the device.</li>
<li>❌ <b>C.</b> Right feature, wrong licence step. The upgrade costs money and isn't needed for this.</li>
<li>❌ <b>D.</b> Filters traffic that passes through an Azure network. Home traffic doesn't.</li>
</ul>
<p>💡 <b>Remember:</b> Filter on the device → Defender for Endpoint. Filter on the network → Azure Firewall.</p>
</details>

---

### 8. Patching everything

A company has Windows 11 laptops enrolled in Intune, Ubuntu servers on-premises and Windows servers in AWS. Missing updates must be **installed** on a schedule. Administrative effort must be minimized.

What should you recommend?

- **A.** Windows Autopatch for the laptops, and Azure Arc with Azure Update Manager for the servers
- **B.** Microsoft Intune for the laptops and for the servers
- **C.** Windows Autopatch for the laptops, and Azure Arc with Defender for Servers Plan 2 for the servers
- **D.** Azure Update Manager for the laptops and for the servers

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Autopatch runs laptop updates for you. Arc makes the servers visible to Azure, and Update Manager patches Windows and Linux.</li>
<li>❌ <b>B.</b> Intune updates <b>client</b> Windows. It doesn't patch servers.</li>
<li>❌ <b>C.</b> Defender <b>reports</b> missing updates. It doesn't install them.</li>
<li>❌ <b>D.</b> Update Manager is for servers, not Intune laptops. Servers outside Azure would also need Arc first.</li>
</ul>
<p>💡 <b>Remember:</b> Defender finds it. Update Manager fixes it. Intune is for clients.</p>
</details>

---

### 9. One task needs admin rights

Engineers are standard users on their laptops. Once a week they must run one signed calibration tool that needs administrator rights. They must not know any administrator password or have admin rights the rest of the time.

What should you recommend?

- **A.** Windows LAPS
- **B.** Endpoint Privilege Management
- **C.** Privileged Identity Management
- **D.** App Control for Business

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Protects the local admin password. To use it, someone would have to <b>know</b> the password.</li>
<li>✅ <b>B.</b> Raises <b>one approved program</b>. The user stays a standard user.</li>
<li>❌ <b>C.</b> Gives time-limited Entra or Azure roles, not rights for one program on a laptop.</li>
<li>❌ <b>D.</b> Decides whether the tool may <b>run</b>, not whether it runs as administrator.</li>
</ul>
<p>💡 <b>Remember:</b> LAPS protects the password. Endpoint Privilege Management removes the need for it.</p>
</details>

---

**Study these after Part 1:** [[Securing Server and Client Endpoints]] · [[Microsoft Defender for Endpoint]] · [[Defender for Cloud vs Defender for Endpoint]] · [[App Control for Business and AppLocker]] · [[Windows LAPS]]

---

## Part 2 - Networks, PaaS and SaaS

### 10. The rule that lets too much in

A virtual network has the subnets Web, Ops and Data. A virtual machine in Data runs PostgreSQL. The network security group on Data has one custom rule: priority 100, allow Web to port 5432. A test shows that virtual machines in **Ops** can also connect.

Only Web may connect. What should you do?

- **A.** Delete the default rule AllowVNetInBound
- **B.** Add a deny rule with the source VirtualNetwork and priority 200
- **C.** Create a private endpoint for the virtual machine
- **D.** Add a deny rule with the source VirtualNetwork and priority 50

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> It is the cause, but default rules <b>can't be deleted</b>, only outranked.</li>
<li>✅ <b>B.</b> Web matches rule 100 first. Everything else in the network now stops at 200, before the default allow rule.</li>
<li>❌ <b>C.</b> The virtual machine already has a private address. Private endpoints are for PaaS services.</li>
<li>❌ <b>D.</b> The lowest number wins, so this also blocks <b>Web</b>.</li>
</ul>
<p>💡 <b>Remember:</b> An allow rule alone never means "only". The default rule lets the whole network in.</p>
</details>

---

### 11. Still open to the internet

You create a private endpoint for an Azure SQL logical server. Applications in the virtual network resolve the server name to 10.4.1.5 and connect. A penetration tester then connects to the same server **from the internet** with a leaked login.

What should you do first to close this path?

- **A.** Enable network policies on the subnet of the private endpoint
- **B.** Add a network security group to the application subnet
- **C.** Link the private DNS zone to more virtual networks
- **D.** Disable public network access on the logical server

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Controls traffic <b>to the private endpoint</b>. The tester came through the public one.</li>
<li>❌ <b>B.</b> The tester's traffic never passes through your virtual network.</li>
<li>❌ <b>C.</b> Name resolution already works. The tester didn't use it.</li>
<li>✅ <b>D.</b> A private endpoint adds a private door. It <b>doesn't close</b> the public one.</li>
</ul>
<p>💡 <b>Remember:</b> Private endpoint = open the private door. Disable public access = shut the public one.</p>
</details>

---

### 12. The rule that does nothing

A storage account is reachable only through a private endpoint in the subnet Endpoints. Only the subnet App may use it. You attach a network security group to Endpoints with an allow rule for App and a deny rule for VirtualNetwork. Other subnets can **still** connect.

What is the most likely reason?

- **A.** The storage account needs a service endpoint on the App subnet
- **B.** The private DNS zone isn't linked to the other subnets
- **C.** Network policies for private endpoints are disabled on the subnet
- **D.** Network security groups can't be attached to a subnet that has private endpoints

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> That would use the public endpoint, which is closed. It wouldn't limit the private one.</li>
<li>❌ <b>B.</b> Zones are linked to <b>networks</b>, and a DNS problem would stop access, not allow it.</li>
<li>✅ <b>C.</b> This is the <b>default</b>. Until you enable them, network security group rules are ignored for private endpoints.</li>
<li>❌ <b>D.</b> They can. The rules just don't apply until network policies are on.</li>
</ul>
<p>💡 <b>Remember:</b> Private endpoint + "only this subnet" → network security group <b>and</b> network policies.</p>
</details>

---

### 13. Customers with the same addresses

Your company runs a billing application on virtual machines behind a Standard Load Balancer. Forty customers, each with their own Entra tenant, must reach it privately from their virtual networks. Several customers use the **same IP ranges** as you. You must approve every connection, and customers must not reach anything else in your network.

What should you deploy in **your** subscription?

- **A.** A Private Link service
- **B.** A VPN gateway with a connection for each customer
- **C.** Virtual network peering with each customer
- **D.** A private endpoint

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> You are the <b>provider</b>. Customers create private endpoints to it, addresses may overlap, and you approve each one.</li>
<li>❌ <b>B.</b> Connects whole networks, and forty tunnels are a lot of work.</li>
<li>❌ <b>C.</b> Fails with overlapping addresses, and opens more of your network than one application.</li>
<li>❌ <b>D.</b> That is what each <b>customer</b> creates on their side. It is the consumer part.</li>
</ul>
<p>💡 <b>Remember:</b> Using a service → private endpoint. Offering a service → Private Link service.</p>
</details>

---

### 14. Traffic in, traffic out

An App Service web app must be reachable **only** from on-premises over ExpressRoute, with no public access. The web app must also call an Azure SQL database that already has a private endpoint in the virtual network VNet1.

Which two should you configure for the web app?

*Select two. Each correct answer is worth one point.*

- **A.** A private endpoint for the web app
- **B.** Virtual network integration with VNet1
- **C.** Access restrictions that allow the public address of the company
- **D.** A service endpoint for Microsoft.Web
- **E.** A second private endpoint for the SQL database

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A and B</b></p>
<ul>
<li>✅ <b>A.</b> Handles traffic <b>in</b>. On-premises users get a private address, and public access can be switched off.</li>
<li>✅ <b>B.</b> Handles traffic <b>out</b>, so the app can reach the private address of the database.</li>
<li>❌ <b>C.</b> The app would still have a public endpoint.</li>
<li>❌ <b>D.</b> Keeps the public address and doesn't work from on-premises.</li>
<li>❌ <b>E.</b> The database already has one. The app is what can't reach the network yet.</li>
</ul>
<p>💡 <b>Remember:</b> Private endpoint = in. VNet integration = out.</p>
</details>

---

### 15. Data sent to the wrong storage

Virtual machines in one subnet use company storage accounts through a **service endpoint**. The public endpoint is acceptable. The security team worries that malware could copy data to a storage account that **belongs to an attacker**. You must minimize cost and make no DNS changes.

What should you recommend?

- **A.** Private endpoints for the company storage accounts
- **B.** A firewall rule on each company storage account that allows the subnet
- **C.** A service endpoint policy that lists the company storage accounts
- **D.** An outbound network security group rule that allows the Storage service tag

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Good design, but it costs money and needs private DNS. On its own it also doesn't remove the existing open path.</li>
<li>❌ <b>B.</b> Controls who reaches <b>your</b> accounts. It doesn't stop traffic to someone else's.</li>
<li>✅ <b>C.</b> Limits <b>which accounts</b> the subnet can reach. Free, and no DNS work.</li>
<li>❌ <b>D.</b> The tag covers <b>all</b> storage accounts in Azure, including the attacker's.</li>
</ul>
<p>💡 <b>Remember:</b> Ask which direction you are limiting: who reaches my account, or which accounts my subnet reaches.</p>
</details>

---

### 16. SQL Server on a virtual machine

A virtual machine in Azure runs SQL Server. The security team needs **alerts** for SQL injection and password guessing against SQL, and endpoint detection and response for the operating system. All users have Microsoft 365 E5. You must minimize cost.

Which two should you recommend?

*Select two. Each correct answer is worth one point.*

- **A.** Azure Web Application Firewall
- **B.** Defender for Endpoint Plan 2 from the E5 licences
- **C.** Defender for Servers Plan 1
- **D.** SQL auditing to a Log Analytics workspace
- **E.** The SQL servers on machines plan in Defender for Databases

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C and E</b></p>
<ul>
<li>❌ <b>A.</b> <b>Blocks</b> web attacks in front of an application. The need is alerts on the database and the server.</li>
<li>❌ <b>B.</b> E5 doesn't include servers.</li>
<li>✅ <b>C.</b> Brings EDR to the operating system at the lowest price.</li>
<li>❌ <b>D.</b> Records what happened. By itself it raises no alert about an attack.</li>
<li>✅ <b>E.</b> Understands <b>SQL</b> attacks. Endpoint protection doesn't read queries.</li>
</ul>
<p>💡 <b>Remember:</b> SQL on a machine = two things to protect: the SQL and the machine.</p>
</details>

---

### 17. Recorded admin sessions

Administrators must connect to Azure virtual machines that have no public IP address. Every session must be **recorded** for auditors. No agent or client network access may be given to the administrators' home computers.

What should you recommend?

- **A.** Azure Bastion, Premium tier
- **B.** A point-to-site VPN and a jump server
- **C.** Azure Bastion, Standard tier
- **D.** Just-in-time VM access

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Session recording is a <b>Premium</b> feature. The virtual machines stay private.</li>
<li>❌ <b>B.</b> Gives home computers network access, and recording would be something you build yourself.</li>
<li>❌ <b>C.</b> Private access works, but there is no session recording.</li>
<li>❌ <b>D.</b> Opens the management port for a short time. It doesn't record, and it doesn't provide the connection.</li>
</ul>
<p>💡 <b>Remember:</b> Bastion = how you connect. JIT = when the port opens. Recording = Premium.</p>
</details>

---

### 18. View but don't download

Users sign in to a SaaS contract application through Microsoft Entra ID. On company devices they may do everything. On **unmanaged** devices they must be able to **view** contracts but not download them.

What should you recommend?

- **A.** An access policy in Defender for Cloud Apps, with Conditional Access App Control
- **B.** A Conditional Access policy that requires a compliant device
- **C.** An app connector and a file policy in Defender for Cloud Apps
- **D.** A session policy in Defender for Cloud Apps, with Conditional Access App Control

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Allows or blocks the <b>whole</b> session. Viewing would be blocked too.</li>
<li>❌ <b>B.</b> Also all or nothing. Unmanaged devices would get no access.</li>
<li>❌ <b>C.</b> Works through the app's API <b>after</b> the fact. It can't stop a download as it happens.</li>
<li>✅ <b>D.</b> Works <b>inside</b> the session, so viewing is allowed and the download is stopped.</li>
</ul>
<p>💡 <b>Remember:</b> Access policy = the door. Session policy = what you do inside.</p>
</details>

---

### 19. Code that runs now and then

After a breach through an unpatched Linux virtual machine, a company wants to rebuild a payment webhook as event-driven code. Requirements: no operating system to patch, **pay only when the code runs**, and a private connection to a database in a virtual network.

Which hosting option should you recommend?

- **A.** Azure Functions on the Premium plan
- **B.** Azure Functions on the Flex Consumption plan
- **C.** A Linux virtual machine scale set that scales to one instance
- **D.** Azure Functions on the legacy Consumption plan

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Has the network feature, but warm instances are billed even when idle.</li>
<li>✅ <b>B.</b> Pay per execution <b>and</b> virtual network integration.</li>
<li>❌ <b>C.</b> Still a system you must patch, which was the cause of the breach.</li>
<li>❌ <b>D.</b> Pay per execution, but <b>no</b> virtual network integration.</li>
</ul>
<p>💡 <b>Remember:</b> Legacy Consumption loses on the network. Premium loses on the cost.</p>
</details>

---

### 20. Risk across two clouds

A company uses Azure and AWS. The security team wants to check the settings of both clouds and see how an attacker could **chain weaknesses** to reach sensitive data. The result must help to decide what to fix first.

What should you recommend?

- **A.** An AWS connector and Defender CSPM
- **B.** Azure Arc on the AWS servers and Defender for Servers Plan 2
- **C.** An AWS connector in Microsoft Sentinel and analytics rules
- **D.** An AWS connector and Foundational CSPM

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> The connector reads the AWS <b>account</b>. Attack path analysis is in the paid Defender CSPM plan.</li>
<li>❌ <b>B.</b> Arc covers single servers, not the settings of the whole AWS account.</li>
<li>❌ <b>C.</b> Collects logs to find attacks. It doesn't score settings.</li>
<li>❌ <b>D.</b> Free, and gives recommendations, but <b>no attack paths</b>.</li>
</ul>
<p>💡 <b>Remember:</b> Cloud account → connector. Single server → Arc. Attack path → Defender CSPM.</p>
</details>

---

**Study these after Part 2:** [[Service Endpoint vs Private Endpoint vs Private Link]] · [[Network Security Group]] · [[NSG vs Azure Firewall]] · [[Securing IaaS and PaaS Services]] · [[Azure Bastion]] · [[SaaS Application Discovery and Control]] · [[Azure Functions]]

---

## Part 3 - Containers, AI, IoT and OT

### 21. Stop it, and spot it

Two requirements apply to an Azure Kubernetes Service cluster. Privileged containers must **never start**. If a running container begins to mine cryptocurrency, the SOC must get an **alert**.

Which two should you recommend?

*Select two. Each correct answer is worth one point.*

- **A.** Azure Policy for Kubernetes
- **B.** Azure RBAC for Kubernetes Authorization
- **C.** Microsoft Defender for Containers
- **D.** Kubernetes network policies
- **E.** A private cluster

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A and C</b></p>
<ul>
<li>✅ <b>A.</b> Checks each request <b>before</b> the container starts, and refuses privileged ones.</li>
<li>❌ <b>B.</b> Decides which people may use the cluster. An allowed developer could still start a privileged container.</li>
<li>✅ <b>C.</b> Watches <b>running</b> containers and raises alerts.</li>
<li>❌ <b>D.</b> Control traffic between pods. They don't look at privileges or behaviour.</li>
<li>❌ <b>E.</b> Hides the API server from the internet. It doesn't inspect containers.</li>
</ul>
<p>💡 <b>Remember:</b> Policy prevents. Defender detects.</p>
</details>

---

### 22. Twelve services, twelve vaults

Twelve microservices run on the same node pool in Azure Kubernetes Service. Each one must read **only its own** Azure Key Vault. No credential may be stored in the cluster.

What should you recommend?

- **A.** The managed identity of the node pool, with access to all twelve vaults
- **B.** A service principal for each service, stored as a Kubernetes secret
- **C.** Microsoft Entra Workload ID with a separate identity for each service
- **D.** Microsoft Entra pod-managed identities for each service

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> No stored secret, but <b>every pod</b> on the nodes could read every vault.</li>
<li>❌ <b>B.</b> Separate access, but a credential is stored in the cluster.</li>
<li>✅ <b>C.</b> Ties an Entra identity to each Kubernetes service account. Nothing is stored, and access is separate.</li>
<li>❌ <b>D.</b> The older answer to this exact need. It is <b>retired</b>.</li>
</ul>
<p>💡 <b>Remember:</b> Pod needs Azure → Workload ID. Node identity = too wide.</p>
</details>

---

### 23. Rebuilding behind closed doors

A container registry has public access disabled and is reachable only through a private endpoint. Application images must be rebuilt **automatically when their base image changes**. Builds must run inside the company's virtual network. The company doesn't want to manage build servers.

What should you recommend?

- **A.** Azure Container Registry Tasks with a dedicated agent pool
- **B.** Azure Container Registry Tasks with the default agents
- **C.** Microsoft Defender for Containers with workflow automation
- **D.** GitHub Actions with a self-hosted runner in the virtual network

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> The base image trigger starts the rebuild, and the agent pool runs it <b>inside your network</b>.</li>
<li>❌ <b>B.</b> Right trigger, but the default agents are shared and run <b>outside</b> your network.</li>
<li>❌ <b>C.</b> Finds the weakness and can send a message. It doesn't rebuild images.</li>
<li>❌ <b>D.</b> Could be made to work, but the runner is a <b>build server you manage</b>.</li>
</ul>
<p>💡 <b>Remember:</b> Defender finds. ACR Tasks rebuilds. Private registry → agent pool.</p>
</details>

---

### 24. The talkative agent

An AI agent in Microsoft Foundry reads customer files. Public network access to the Foundry resource is disabled, and a private endpoint is in place. A review shows that the agent's tools can still **send data** to any website.

What should you recommend?

- **A.** A customer-managed key for the Foundry resource
- **B.** Prompt Shields for user prompts and documents
- **C.** A managed virtual network that allows only approved outbound traffic
- **D.** A second private endpoint in the subnet of the agent's users

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Controls encryption at rest. The agent reads the data normally and can still send it.</li>
<li>❌ <b>B.</b> Helps against manipulation, but the open road to the internet stays open.</li>
<li>✅ <b>C.</b> Controls where the agent can send data <b>out</b>.</li>
<li>❌ <b>D.</b> Private endpoints control who gets <b>in</b>.</li>
</ul>
<p>💡 <b>Remember:</b> In → private endpoint. Out → managed network.</p>
</details>

---

### 25. Instructions hidden in a file

A support assistant summarizes documents that customers upload. Testers hid instructions in a document, and the assistant followed them. Such attempts must be **stopped before the model answers**, and the SOC must see an **alert** for each attempt in Microsoft Defender XDR.

Which two should you recommend?

*Select two. Each correct answer is worth one point.*

- **A.** Microsoft Defender for AI Services
- **B.** Azure Web Application Firewall
- **C.** Microsoft Purview data loss prevention
- **D.** Foundry role-based access control
- **E.** Prompt Shields

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A and E</b></p>
<ul>
<li>✅ <b>A.</b> Sends alerts about such attempts to Defender XDR.</li>
<li>❌ <b>B.</b> Looks for web attacks such as SQL injection. Plain sentences in a file look harmless to it.</li>
<li>❌ <b>C.</b> Looks for sensitive data leaving, not for hidden instructions.</li>
<li>❌ <b>D.</b> Limits who can use and manage the model. The customers are allowed users.</li>
<li>✅ <b>E.</b> Detects attacks in prompts <b>and in documents</b>, and blocks them inline.</li>
</ul>
<p>💡 <b>Remember:</b> Prompt Shields blocks. Defender for AI Services tells the SOC.</p>
</details>

---

### 26. The stolen sensor

Outdoor sensors authenticate to Azure IoT Hub with X.509 certificates from the company's certificate authority. One sensor is stolen. The team **revokes its certificate** and publishes the revocation list, but the sensor still connects. Other sensors must keep working.

What should you do?

- **A.** Publish the revocation list to a location that IoT Hub can reach
- **B.** Remove the certificate authority from IoT Hub and upload a new one
- **C.** Require TLS 1.3 for all device connections
- **D.** Disable the identity of the sensor in the IoT Hub device registry

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> IoT Hub wouldn't read it there either.</li>
<li>❌ <b>B.</b> Blocks the thief, and <b>every other sensor</b> too.</li>
<li>❌ <b>C.</b> Changes the encryption, not who is allowed in. The stolen sensor can still sign in.</li>
<li>✅ <b>D.</b> IoT Hub <b>doesn't check revocation lists</b>. Disabling the identity blocks this one device at once.</li>
</ul>
<p>💡 <b>Remember:</b> One bad device → disable its identity.</p>
</details>

---

### 27. The silent factory

A water plant uses programmable controllers that crashed during a network scan last year. The plant network has **no internet connection**. The security team needs to discover devices and detect threats, and send alerts to the SIEM that runs on-premises.

What should you recommend?

- **A.** Cloud-connected Defender for IoT sensors on a mirror port
- **B.** Locally managed Defender for IoT sensors on a mirror port
- **C.** Defender for IoT, Enterprise IoT edition, through Defender for Endpoint
- **D.** Authenticated vulnerability scans during planned maintenance

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Also passive, but they need a connection to Azure.</li>
<li>✅ <b>B.</b> They only <b>listen</b> to copied traffic, work without internet, and forward alerts to a local SIEM.</li>
<li>❌ <b>C.</b> Made for printers, cameras and similar office devices.</li>
<li>❌ <b>D.</b> Active scanning is what crashed the controllers, and it isn't threat detection.</li>
</ul>
<p>💡 <b>Remember:</b> No agent, no scan → passive sensor. No internet → locally managed.</p>
</details>

---

**Study these after Part 3:** [[Container and Kubernetes Security]] · [[ACR Tasks]] · [[Securing AI Services (Microsoft Foundry)]] · [[IoT Device Authentication and Transport Security]] · [[OT and ICS Security]]

---

## Part 4 - Ransomware and Backup

### 28. One project, one budget

A manufacturer has no ransomware plan. There is money for **one** project this quarter. You must follow Microsoft's order of priorities for human-operated ransomware.

Which project should you recommend?

- **A.** Just-in-time admin roles and privileged access workstations
- **B.** Multifactor authentication for all staff, and email protection
- **C.** Extended detection and response on endpoints, email and identity
- **D.** Backups that attackers can't change, with regular restore tests

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Phase 2, limit the damage. Very valuable, but second.</li>
<li>❌ <b>B.</b> Phase 3, prevent. It feels like the first step, but assume someone gets in.</li>
<li>❌ <b>C.</b> Phase 2. It limits an attack, but doesn't bring data back.</li>
<li>✅ <b>D.</b> Phase 1, <b>recover</b>. If you can restore, nobody can force you to pay.</li>
</ul>
<p>💡 <b>Remember:</b> Recover → limit → prevent.</p>
</details>

---

### 29. What comes back first

A hospital group is rebuilding after ransomware. Put the systems in the restore order that Microsoft recommends.

- **A.** Appointment website
- **B.** Payroll and supplier payments
- **C.** Domain controllers and Microsoft Entra Connect
- **D.** Security log collection
- **E.** Patient monitoring

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C → E → B → A → D</b></p>
<ol>
<li><b>C.</b> <b>Identity</b>. Nobody can sign in to anything without it.</li>
<li><b>E.</b> <b>Human life</b> comes before money.</li>
<li><b>B.</b> <b>Financial</b> systems.</li>
<li><b>A.</b> The <b>product or service</b>.</li>
<li><b>D.</b> <b>Security</b> monitoring is last. It feels wrong, and that is why it is tested.</li>
</ol>
<p>💡 <b>Remember:</b> Identity → Life → Money → Product → Security: "I Love My Pet Snake".</p>
</details>

---

### 30. Two keys for the vault

A backup administrator must not be able to weaken a Recovery Services vault alone. The security team must approve it. Put the steps in order. **One step is wrong and must not be used.**

- **A.** The security administrator makes the backup administrator eligible for Backup MUA Operator, with an approver
- **B.** The security administrator creates a Resource Guard in another subscription, in the region of the vault
- **C.** The backup administrator enables multi-user authorization on the vault
- **D.** The security administrator gives the backup administrator Contributor on the Resource Guard
- **E.** The security administrator gives the backup administrator Reader on the Resource Guard

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B → E → C → A</b></p>
<ol>
<li><b>B.</b> The guard must exist first, and someone else must own it.</li>
<li><b>E.</b> Without Reader, the backup administrator <b>can't see</b> the guard to link it.</li>
<li><b>C.</b> This links the vault to the guard.</li>
<li><b>A.</b> From now on, risky work needs an approved, time-limited role.</li>
</ol>
<p>❌ <b>D</b> isn't used. With Contributor, the backup administrator could <b>delete the guard</b>.</p>
<p>💡 <b>Remember:</b> Build → look → link → approve.</p>
</details>

---

### 31. Six months of false safety

Immutability has been **enabled** on a Recovery Services vault for six months. An attacker steals an account with the Backup Contributor role and turns immutability off.

After recovery, **no role** may be able to do this again. What should you do?

- **A.** Add a ReadOnly lock to the vault
- **B.** Enable immutability again and lock it
- **C.** Make the Backup Contributor role eligible through PIM
- **D.** Add a CanNotDelete lock to the vault

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> An Owner can <b>remove</b> the lock, so a role exists that can undo it.</li>
<li>✅ <b>B.</b> Locking removes the off switch for <b>everyone</b>. Enabled alone can be undone.</li>
<li>❌ <b>C.</b> Good practice, but an approved or stolen activation could still turn it off.</li>
<li>❌ <b>D.</b> Protects the vault <b>resource</b> from deletion. The setting can still be changed.</li>
</ul>
<p>💡 <b>Remember:</b> Enabled is not locked.</p>
</details>

---

### 32. Does the solution meet the goal?

**Goal:** an attacker who steals the account of a subscription **Owner** must not be able to delete recovery points before they expire. Each solution is used alone.

*Answer Yes or No for each solution.*

- **1.** Add a CanNotDelete resource lock to the Recovery Services vault
- **2.** Protect the vault with a Resource Guard in the same subscription
- **3.** Use a geo-redundant vault with Cross Region Restore
- **4.** Enable immutability on the vault and lock it

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: No, No, No, Yes</b></p>
<ul>
<li><b>1. No.</b> An Owner can remove a resource lock.</li>
<li><b>2. No.</b> The same Owner controls the guard. It must belong to <b>other people</b>, in another subscription or tenant.</li>
<li><b>3. No.</b> Helps when a region is down. Deleting recovery points affects both copies.</li>
<li><b>4. Yes.</b> Nobody can undo it, including an Owner.</li>
</ul>
<p>💡 <b>Remember:</b> Ask "who can undo it?" If the answer is "the Owner", it fails.</p>
</details>

---

### 33. After the lock

Immutability on a Recovery Services vault is enabled and **locked**. Which two actions can a backup administrator still perform?

*Select two. Each correct answer is worth one point.*

- **A.** Turn off immutability after approval from the security team
- **B.** Stop protecting a virtual machine and keep its recovery points
- **C.** Reduce the retention of existing recovery points
- **D.** Increase the retention of a backup policy
- **E.** Stop protecting a virtual machine and delete its recovery points

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B and D</b></p>
<ul>
<li>❌ <b>A.</b> Approval is how a Resource Guard works. A <b>locked</b> vault has no off switch.</li>
<li>✅ <b>B.</b> Allowed, because <b>no recovery point is lost</b>.</li>
<li>❌ <b>C.</b> This would delete backups early, which is what immutability blocks.</li>
<li>✅ <b>D.</b> Longer protection is always allowed.</li>
<li>❌ <b>E.</b> Blocked until the recovery points expire.</li>
</ul>
<p>💡 <b>Remember:</b> Longer is fine. Shorter is not.</p>
</details>

---

### 34. Encrypted for weeks

Virtual machines replicate to a second region with Azure Site Recovery and are backed up every night with Azure Backup to a locked immutable vault. Investigators find that an attacker got in and began encrypting files slowly **six weeks ago**. Backups are kept for 90 days.

How should you recover?

- **A.** Restore last night's backup to an isolated network, and scan it
- **B.** Fail over to the second region with Site Recovery
- **C.** Restore a backup from before the break-in over the running machines
- **D.** Restore a backup from before the break-in to an isolated network, and scan it

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> The backup is intact, but its <b>content</b> has been damaged for weeks.</li>
<li>❌ <b>B.</b> Replication copied the encrypted files too.</li>
<li>❌ <b>C.</b> Right date, wrong place. The network may still be controlled by the attacker.</li>
<li>✅ <b>D.</b> The only copy that is old enough to be <b>clean</b>. Isolation stops a return of the attacker.</li>
</ul>
<p>💡 <b>Remember:</b> Immutable means unchanged. It doesn't mean clean.</p>
</details>

---

### 35. The first hour

Ransomware is spreading through your network, and several domain controllers show signs of compromise. Which two actions belong in the **first** response?

*Select two. Each correct answer is worth one point.*

- **A.** Shut down the infected devices
- **B.** Connect the backup systems so that they are ready
- **C.** Isolate the infected devices from the network
- **D.** Start restoring the most important servers
- **E.** Isolate one or two known good domain controllers

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C and E</b></p>
<ul>
<li>❌ <b>A.</b> Destroys the evidence in memory. <b>Isolate, don't switch off.</b></li>
<li>❌ <b>B.</b> The opposite is right: <b>disconnect</b> online backups until the attack is contained.</li>
<li>✅ <b>C.</b> Stops the spread and keeps the <b>evidence</b> in memory.</li>
<li>❌ <b>D.</b> Too early. The attacker is still inside and would encrypt them again.</li>
<li>✅ <b>E.</b> Keeps something clean to rebuild identity from.</li>
</ul>
<p>💡 <b>Remember:</b> Contain first, restore later.</p>
</details>

---

### 36. Backups inside the burning house

A company stores scans in Azure Blob Storage. It uses **operational** backup for the blobs. In an exercise, a stolen Owner account deletes the whole storage account, and the backups disappear with it.

The backups must survive this attack. What should you recommend?

- **A.** Blob versioning and soft delete with 365 days of retention
- **B.** Operational blob backup with a longer retention period
- **C.** Vaulted blob backup to a Backup vault with locked immutability
- **D.** Vaulted backup to a Recovery Services vault with locked immutability

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> Also kept inside the account.</li>
<li>❌ <b>B.</b> Operational backups stay in the <b>same storage account</b>. Longer retention dies with it.</li>
<li>✅ <b>C.</b> The copy is kept in the <b>vault</b>, away from the storage account, and can't be deleted early.</li>
<li>❌ <b>D.</b> Right idea, wrong vault. Blobs use a <b>Backup vault</b>.</li>
</ul>
<p>💡 <b>Remember:</b> Operational = beside the data. Vaulted = somewhere else. Blobs → Backup vault.</p>
</details>

---

### 37. The region is gone

A Recovery Services vault uses locally redundant storage and already protects 60 virtual machines. A new rule says that the company must be able to restore them in the **paired region** when the main region is down.

What should you do?

- **A.** Create a new geo-redundant vault with Cross Region Restore, and protect the machines there
- **B.** Create a vault in the paired region and protect the machines from there
- **C.** Enable Cross Region Restore on the existing vault
- **D.** Change the redundancy of the existing vault to geo-redundant

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Redundancy is fixed once a vault protects items, so a <b>new vault</b> is needed.</li>
<li>❌ <b>B.</b> A vault must be in the <b>same region</b> as the machines it protects.</li>
<li>❌ <b>C.</b> Needs a geo-redundant vault.</li>
<li>❌ <b>D.</b> Not possible after items are protected.</li>
</ul>
<p>💡 <b>Remember:</b> Redundancy is a day-one decision.</p>
</details>

---

### 38. Limit the damage

You are writing the second phase of a ransomware plan, **limit the scope of damage**. Which two items belong in this phase?

*Select two. Each correct answer is worth one point.*

- **A.** A "Recover from Zero" exercise
- **B.** Extended detection and response
- **C.** Just-in-time access for administrators
- **D.** Attack surface reduction rules on laptops
- **E.** Multifactor authentication for all employees

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B and C</b></p>
<ul>
<li>❌ <b>A.</b> Phase 1, recover.</li>
<li>✅ <b>B.</b> The surprise. Detection works after someone is in, so it <b>limits</b> damage.</li>
<li>✅ <b>C.</b> A stolen account is less useful without standing admin rights.</li>
<li>❌ <b>D.</b> Phase 3. They make it harder to get in.</li>
<li>❌ <b>E.</b> Phase 3. For <b>administrators</b> it is phase 2.</li>
</ul>
<p>💡 <b>Remember:</b> Backups → 1. Admins, spreading, detection → 2. The front door → 3.</p>
</details>

---

**Study these after Part 4:** [[Ransomware Resiliency and BCDR]] · [[Immutable Vault vs Resource Lock]] · [[Resource Guard]] · [[Azure Backup]] · [[Azure Site Recovery]] · [[Order Questions Cheat Sheet]]

---

## Part 5 - DevSecOps and GitHub

### 39. Two hundred repositories

An organization on the GitHub **Team** plan has 200 private repositories. Repository administrators sometimes merge to main without a review. Every change to main must be reviewed, **administrators included**, and history must not be rewritten. Administrative effort must be minimized.

What should you recommend?

- **A.** A branch protection rule in each repository that doesn't allow bypassing
- **B.** An upgrade to GitHub Enterprise Cloud with managed users
- **C.** A CODEOWNERS file in each repository
- **D.** An organization ruleset with an empty bypass list

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: D</b></p>
<ul>
<li>❌ <b>A.</b> Gives the right protection, but must be kept up <b>200 times</b>.</li>
<li>❌ <b>B.</b> Solves sign-in and account control, which isn't the problem here.</li>
<li>❌ <b>C.</b> Chooses <b>who</b> reviews. It enforces nothing without a branch rule.</li>
<li>✅ <b>D.</b> One rule for all repositories, and nobody is exempt. Available on Team.</li>
</ul>
<p>💡 <b>Remember:</b> Many repositories → organization ruleset. Admins too → empty bypass list.</p>
</details>

---

### 40. Trust the download

A company publishes device firmware as GitHub releases from **private** repositories on GitHub Enterprise Cloud. Customers need a guarantee that a published file and its tag **never change**, and **proof** that the file was built by the company's own workflow.

Which two should you recommend?

*Select two. Each correct answer is worth one point.*

- **A.** Signed commits
- **B.** Artifact attestations
- **C.** Immutable releases
- **D.** A locked main branch
- **E.** GitHub Code Security

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B and C</b></p>
<ul>
<li>❌ <b>A.</b> Prove who wrote the code, not where the file was built.</li>
<li>✅ <b>B.</b> Signed <b>proof</b> of where and how the file was built.</li>
<li>✅ <b>C.</b> Files and tag are frozen when the release is published.</li>
<li>❌ <b>D.</b> Makes the <b>code</b> read-only. Release files aren't part of the branch.</li>
<li>❌ <b>E.</b> Finds weak code and packages. It doesn't protect a finished file.</li>
</ul>
<p>💡 <b>Remember:</b> Can't change → immutable release. Proof of origin → attestation.</p>
</details>

---

### 41. The cheapest plan that works

A company has 30 developers and **private** repositories. It needs required reviews on main, blocking of secrets at push, and CodeQL scanning. Developers may keep their personal GitHub accounts. Cost must be minimized.

What should you recommend?

- **A.** GitHub Enterprise Cloud
- **B.** GitHub Team with Secret Protection and Code Security
- **C.** GitHub Free with Secret Protection and Code Security
- **D.** GitHub Enterprise Cloud with Secret Protection and Code Security

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Costs more and still <b>doesn't include</b> Secret Protection or Code Security.</li>
<li>✅ <b>B.</b> Team gives private branch rules, and both add-ons can be bought on it.</li>
<li>❌ <b>C.</b> The add-ons need Team or Enterprise, and Free has no branch rules on private repositories.</li>
<li>❌ <b>D.</b> Meets every need, but nothing here requires Enterprise.</li>
</ul>
<p>💡 <b>Remember:</b> Enterprise = company control (SAML, managed users, audit streaming). Not "more scanning".</p>
</details>

---

### 42. The key in the history

Secret scanning finds a **valid** cloud storage key in a private repository. It was committed eight months ago, and the line was deleted a week later. Push protection is now on.

What should you do **first**?

- **A.** Move the key to Azure Key Vault
- **B.** Close the alert, because the line was deleted
- **C.** Revoke the key and issue a new one
- **D.** Rewrite the repository history to remove the key

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: C</b></p>
<ul>
<li>❌ <b>A.</b> A good home for the <b>new</b> key. The old one is already known.</li>
<li>❌ <b>B.</b> Deleted lines stay in the history.</li>
<li>✅ <b>C.</b> The key works and may already be copied. Only revoking it ends the risk.</li>
<li>❌ <b>D.</b> Copies and clones may still exist. Useful later, not first.</li>
</ul>
<p>💡 <b>Remember:</b> Leaked means used. Revoke first, clean up second.</p>
</details>

---

### 43. Approval before production

A company on the GitHub **Team** plan deploys from a private repository. A manager must approve each **deployment to production**, even when the code was already reviewed. Developers must still be able to merge without the manager.

What should you recommend?

- **A.** Upgrade to GitHub Enterprise and use an environment with required reviewers
- **B.** Stay on Team and buy GitHub Code Security
- **C.** Stay on Team and require two approvals in a branch rule
- **D.** Stay on Team and add the manager to the CODEOWNERS file

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Controls what goes <b>into production</b>. On private repositories this needs Enterprise.</li>
<li>❌ <b>B.</b> Adds scanning. It doesn't add a deployment approval.</li>
<li>❌ <b>C.</b> Controls what goes <b>into the code</b>, and could hold up every merge.</li>
<li>❌ <b>D.</b> The manager would have to approve merges, which the requirement excludes.</li>
</ul>
<p>💡 <b>Remember:</b> Branch rule = into the code. Environment rule = into production.</p>
</details>

---

### 44. Stop the bad package

A pull request that **adds** a package with a known serious flaw must fail before it can be merged. Developers must see the reason in the pull request.

What should you recommend?

- **A.** Dependabot alerts on the default branch
- **B.** Dependency review as a required status check
- **C.** CodeQL code scanning as a required status check
- **D.** Dependabot security updates

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: B</b></p>
<ul>
<li>❌ <b>A.</b> Report flawed packages you <b>already have</b>. That is after the merge.</li>
<li>✅ <b>B.</b> Looks at what the pull request <b>would add</b>, and the required check blocks the merge.</li>
<li>❌ <b>C.</b> Checks <b>your own</b> code, not the package list.</li>
<li>❌ <b>D.</b> Open a pull request to upgrade a flawed package. Also after the fact.</li>
</ul>
<p>💡 <b>Remember:</b> Would add → dependency review. Already have → Dependabot alerts. Our code → CodeQL.</p>
</details>

---

### 45. From three tools to one view

Teams keep code in GitHub, Azure DevOps and GitLab. The security team needs **one view** of secrets, code and infrastructure-as-code findings next to the cloud resources they affect, including **attack paths from code to cloud**.

What should you recommend?

- **A.** DevOps security in Defender for Cloud, with Defender CSPM
- **B.** DevOps security in Defender for Cloud, with Foundational CSPM
- **C.** Microsoft Sentinel, with a data connector for each tool
- **D.** GitHub security overview, with GitHub Code Security

<details>
<summary><b>Show or hide the answer</b></summary>
<p><b>Answer: A</b></p>
<ul>
<li>✅ <b>A.</b> Connects all three, and the paid plan adds the code-to-cloud attack paths.</li>
<li>❌ <b>B.</b> Connects the tools, but <b>attack paths</b> need the paid plan.</li>
<li>❌ <b>C.</b> Collects events to detect attacks. It doesn't give posture or attack paths for code.</li>
<li>❌ <b>D.</b> Covers GitHub only, and doesn't know your cloud resources.</li>
</ul>
<p>💡 <b>Remember:</b> Many DevOps tools, one view → Defender for Cloud. "Attack path" → Defender CSPM.</p>
</details>

---

**Study these after Part 5:** [[GitHub Advanced Security]] · [[DevOps Security]] · [[Workload Identity Federation]]

---
## Related

- [[Case Studies]] — long scenarios under time pressure
- [[Exam MCQ Sets]] — three full practice exams: [[MCQ Set 1]] · [[MCQ Set 2]] · [[MCQ Set 3]]
- [[CertCrush Ten Traps - Worked Examples]] and [[CertCrush Ten Rules - Worked Examples]] — how to choose when several options work
- [[Order Questions Cheat Sheet]] — more ordering drills
- [[Architecture Decisions]]
- [[Study Plan]]
- [[Exam Objectives]]
