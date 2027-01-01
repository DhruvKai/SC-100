---
tags:
  - sc100
type: comparison
domain:
  - infrastructure
  - security-operations
aliases:
  - Defender for Endpoint vs Defender for Cloud
  - MDE vs MDC
  - Which Defender protects SQL
---

# Defender for Cloud vs Defender for Endpoint

> [!IMPORTANT]
> - **Ask what is being protected.** A **device** (laptop, phone, a server's operating system) → **Defender for Endpoint**. A **cloud resource** (SQL database, storage, containers, Key Vault) → **Defender for Cloud**.
> - **SQL database → Defender for Cloud**, with the **Defender for Databases** plan, **wherever it runs**. Defender for Endpoint only ever protects the **server under it**.
> - **Filter websites for users → Defender for Endpoint**, with **web protection**.
> - **Servers are where they meet.** Defender for Servers is a Defender for Cloud plan that **includes** Defender for Endpoint.
> - **Exam trap:** SQL Server **on a virtual machine** needs **two** things: **Defender for Databases** for the SQL attacks, and **Defender for Servers** for the machine.

## Purpose

Show what each product can do, where they overlap, and how to pick one from the words in the question.

> [!TIP]
> **Memory hook: the building and the people.** Defender for Cloud guards the **building**: rooms, doors, safes. Defender for Endpoint is the **bodyguard** who goes wherever the person's laptop goes.

---

## Side by Side

| | **[[Microsoft Defender for Cloud\|Defender for Cloud]]** | **[[Microsoft Defender for Endpoint\|Defender for Endpoint]]** |
| --- | --- | --- |
| **Protects** | Cloud resources in Azure, AWS and GCP, and on-premises servers through [[Azure Arc]] | Devices: Windows, macOS, Linux, Android, iOS |
| **Two jobs** | Find weak settings (**CSPM**) and detect attacks on resources (**CWPP**) | Prevent attacks on the device, and detect and respond to them (**EDR**) |
| **Works through** | Azure itself, connectors, agentless scans, and the Endpoint sensor on servers | A sensor on the device |
| **Paid** | Per **resource**, on the Azure bill | Per **user**, with Microsoft 365 **E3** (Plan 1) or **E5** (Plan 2) |
| **Belongs to** | The cloud and platform team | The endpoint team and the SOC |
| **Alerts go to** | [[Microsoft Defender XDR]] | [[Microsoft Defender XDR]] |

---

## What Defender for Cloud Can Do

### Job 1: Find weak settings (posture)

| Free (Foundational CSPM) | Paid (Defender CSPM) adds |
| --- | --- |
| Security recommendations | **Attack path analysis** and risk-based priority |
| **Secure Score** | Agentless scanning for vulnerabilities and secrets |
| Microsoft cloud security benchmark | Finding sensitive data in cloud stores (**DSPM**) |
| List of all your resources | Checks against standards such as PCI and ISO |
| Workflow automation and data export | Too many permissions (CIEM), AI and API posture, governance rules |

Details: [[Security Posture Assessments]].

### Job 2: Detect attacks (one plan per resource type)

| Plan | Protects | Spots, for example |
| --- | --- | --- |
| **Servers** | Windows and Linux servers in Azure, AWS, GCP and on-premises | Malware, attacker behaviour on the server |
| **Databases** | **Azure SQL**, SQL Server on machines, PostgreSQL and MySQL, Cosmos DB | **SQL injection, password guessing, unusual access** |
| **Storage** | Blob, Files, Data Lake | Malware uploaded to a container, misused access tokens |
| **Containers** | Kubernetes and container images | Flawed images, attacks on a running cluster |
| **App Service** | Web apps | Attack tools, DNS names left behind (dangling DNS) |
| **Key Vault** | Secrets, keys, certificates | Unusual access to secrets |
| **Resource Manager** | Azure management actions | Suspicious changes made through the portal or API |
| **[[Defender for APIs\|APIs]]** | APIs in API Management | Attacks from the OWASP API Top 10 |
| **AI Services** | Generative AI apps | Jailbreak and prompt injection |

**No plan switched on = no threat alerts for that resource type.**

### Also

- **DevOps security:** brings findings from GitHub, Azure DevOps and GitLab into one view ([[DevOps Security]]).

### What it can't do

- Protect laptops and phones.
- Filter the websites that users visit.
- Stop phishing email → [[Microsoft Defender for Office 365]].
- Block web attacks in front of an app → [[Azure Web Application Firewall]].

---

## What Defender for Endpoint Can Do

| Capability | In plain words | Plan |
| --- | --- | --- |
| **Next-generation antivirus** | Blocks known and new malware | 1 and 2 |
| **Attack surface reduction rules** | Turns off risky behaviour, such as Office starting other programs | 1 and 2 |
| **Controlled folder access** | Stops unknown apps changing protected folders (ransomware) | 1 and 2 |
| **[[Defender for Endpoint Web Protection\|Web protection]]** | **Filters web traffic on the device** | 1 and 2 |
| **Network protection** | Blocks connections to bad addresses from **any** app, not only the browser | 1 and 2 |
| **Device control** | Allows or blocks USB drives and other hardware | 1 and 2 |
| **Basic response** | Isolate the device, run a scan, block a file | 1 and 2 |
| **EDR** | Records activity and raises alerts on attacker behaviour | **2** |
| **Advanced hunting** | Search the recorded activity with KQL | **2** |
| **Automated investigation** | Checks an alert and cleans up | **2** |
| **Live response** | Open a remote command line on the device | **2** |
| **Vulnerability management** | Finds missing patches and weak settings | **2** |
| **Device risk score** | Tells [[Conditional Access]], through [[Intune]], to block a risky device | 1 and 2 |

### Web filtering: yes, it can

| Part | What it blocks |
| --- | --- |
| **Web threat protection** | Phishing, malware and other dangerous sites |
| **Web content filtering** | Whole **categories**, such as gambling, adult content or social networking |
| **Custom indicators** | The exact sites, addresses or files **you** list |

It runs on the device, so it works at home, in a hotel or in the office, with no proxy.

### What it can't do

- Protect Azure SQL Database, storage accounts or Key Vault. **There is no device to put a sensor on.**
- Give a Secure Score for Azure resources.
- Manage settings or wipe devices → [[Intune]].
- Filter the traffic of a whole Azure network → [[Azure Firewall]].

---

## Where They Meet: Servers

- Plan 1 and Plan 2 of Defender for Endpoint **don't include server licenses**.
- The usual answer for servers is **Defender for Servers**, a Defender for Cloud plan. It installs Defender for Endpoint for you.

| | Defender for Servers Plan 1 | Defender for Servers Plan 2 |
| --- | --- | --- |
| **Defender for Endpoint with EDR** | ✅ | ✅ |
| **JIT VM access** | ❌ | ✅ |
| **File integrity monitoring** | ❌ | ✅ |
| **Agentless scanning** | ❌ | ✅ |
| **Free log data allowance** | ❌ | ✅ |

> [!TIP]
> **Two different "Plan 1"s.** Defender for **Endpoint** Plan 1 has **no** EDR. Defender for **Servers** Plan 1 **has** EDR.

---

## Which Defender Protects SQL

| Where the database runs | SQL attacks | The machine underneath |
| --- | --- | --- |
| **Azure SQL Database** or **Managed Instance** | Defender for Databases | Microsoft runs it. Nothing for you to install |
| **SQL Server on an Azure VM** | Defender for Databases (*SQL servers on machines*) | Defender for Servers |
| **SQL Server on-premises** | The same plan, after connecting the server with **[[Azure Arc]]** | Defender for Servers, through Arc |

### Are they the same for SQL on a server? No

> [!TIP]
> **SQL Server is a safe inside a house.** Defender for Databases watches the **safe**. Defender for Endpoint watches the **house**. A thief who opens the safe with a stolen code breaks no window, so the house alarm stays quiet.

| What happens | Who is built to catch it |
| --- | --- |
| SQL injection through the web app | **Defender for Databases** |
| Someone guesses the `sa` password | **Defender for Databases** |
| A valid login reads data in an unusual way | **Defender for Databases** |
| The database has weak settings | **Defender for Databases** (vulnerability assessment) |
| Ransomware starts on the server | **Defender for Endpoint** |
| An attacker steals passwords from memory | **Defender for Endpoint** |
| You must isolate the server from the network | **Defender for Endpoint** |

**Which answer, by scenario:**

| The question says | Answer |
| --- | --- |
| **Azure SQL Database** or Managed Instance, any threat | **Defender for Cloud: Databases**. Endpoint is always wrong, because there is no server to install it on |
| SQL on a **VM**: "SQL injection", "suspicious queries", "database threats" | **Defender for Cloud: Databases** |
| SQL on a **VM**: "malware", "EDR", "isolate", "the operating system" | **Defender for Servers**, which brings **Defender for Endpoint** |
| SQL on a **VM**: "protect the server **and** the database" | **Both plans**. Both are in **Defender for Cloud** |
| SQL **on-premises** | Connect with **[[Azure Arc]]** first, then the same plans |
| SQL on a server, and the options are only the two product names | **Defender for Cloud**. It covers the SQL **and** brings Defender for Endpoint |
| Server only, and the company **doesn't use Defender for Cloud** | **Defender for Endpoint for servers**, a separate server licence. Still no SQL alerts |

- **Microsoft 365 E5 doesn't help here.** Its Defender for Endpoint covers users' devices, not servers.
- **Having Defender for Servers doesn't switch on SQL alerts.** Databases is a separate plan.

**Detect is not block.** Defender for Databases **alerts** on SQL injection. A **WAF** in front of the web app **blocks** it.

---

## Filtering Web Traffic: Which Tool?

| Whose traffic? | Answer |
| --- | --- |
| A **user's device**, anywhere | Defender for Endpoint **web protection** |
| **Servers in Azure** going out to the internet | [[Azure Firewall]] |
| **Visitors** attacking your website | [[Azure Web Application Firewall]] |
| All **users' internet traffic** through a cloud gateway, with Conditional Access | [[Global Secure Access\|Entra Internet Access]] |
| Which **SaaS apps** people use | [[SaaS Application Discovery and Control\|Defender for Cloud Apps]] |

---

## How to Choose

```mermaid
flowchart TD
    Q1{"What is being protected?"}
    Q1 -->|"Laptop or phone"| MDE["Defender for Endpoint"]
    Q1 -->|"Server, any location"| SRV["Defender for Servers<br/>(Defender for Cloud plan,<br/>includes Defender for Endpoint)"]
    Q1 -->|"SQL, storage, containers,<br/>Key Vault, APIs"| MDC["Defender for Cloud:<br/>the matching plan"]
    Q1 -->|"Settings of cloud resources"| CSPM["Defender for Cloud:<br/>CSPM"]
    SRV --> Q2{"Does it run SQL Server?"}
    Q2 -->|Yes| DB["Add Defender for Databases"]
```

| If the question says… | Answer |
| --- | --- |
| "Alert on SQL injection against Azure SQL" | Defender for Cloud: **Databases** |
| "Block phishing sites on remote laptops in any browser" | Defender for Endpoint: **web protection** |
| "Block social networking sites on company laptops" | Defender for Endpoint: **web content filtering** |
| "Isolate an infected laptop" | Defender for **Endpoint** |
| "Scan files uploaded to blob storage" | Defender for Cloud: **Storage** |
| "EDR on servers in Azure and on-premises" | Defender for Cloud: **Servers**, plus Arc |
| "Open management ports only when needed" | Defender for Cloud: **Servers Plan 2** (JIT) |
| "Score our Azure, AWS and GCP settings" | Defender for Cloud: **CSPM** |
| "Block access from a device under attack" | Defender for **Endpoint** + Intune + Conditional Access |
| "One incident across device, email and identity" | **[[Microsoft Defender XDR]]**, neither of these alone |

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Microsoft 365 E5 vs. Azure SQL** | E5 covers people and devices. It **never** covers Azure SQL, storage or virtual machines. |
| **Defender for Cloud vs. Defender for Cloud Apps** | Cloud **resources** vs. **SaaS apps**. |
| **Web protection vs. Azure Firewall** | On the user's device vs. on the Azure network. |
| **Defender for Databases vs. Defender for Servers** | The SQL vs. the machine under it. Separate plans. |
| **Defender for Databases vs. SQL auditing** | Alerts on what looks like an attack vs. records what happened. |
| **Vulnerability management vs. Secure Score** | Missing patches on devices vs. weak settings on cloud resources. |

---

## Test Yourself

1. An Azure SQL Database needs alerts for password guessing. Which product and plan?
2. Staff laptops must not open gambling sites, even at home. What do you use?
3. SQL Server runs on a VM. Which two plans give full cover?
4. The company owns Microsoft 365 E5. Are its Azure virtual machines protected?
5. Servers need EDR at the lowest cost. Which plan?
6. A SQL server on a VM has Defender for Endpoint. An attacker uses SQL injection. Will the team get a SQL alert?

> [!TIP]
> **Answers**
> 1. Defender for Cloud, **Defender for Databases**.
> 2. Defender for Endpoint **web content filtering**.
> 3. **Defender for Databases** and **Defender for Servers**.
> 4. **No.** They need Defender for Servers.
> 5. **Defender for Servers Plan 1.**
> 6. **Don't count on it.** SQL injection alerts come from **Defender for Databases**.

---

## Keywords

- Defender for Databases, SQL servers on machines, SQL injection alert
- Web protection, web content filtering, custom indicators, network protection
- EDR, device isolation, Defender for Servers, JIT
- CSPM, CWPP, Secure Score, attack path

---

## Related Services

- [[Microsoft Defender for Cloud]]
- [[Microsoft Defender for Endpoint]]
- [[Defender for Endpoint Web Protection]]
- [[Cloud Workload Protection (CWPP)]]
- [[Azure SQL Security]]
- [[Securing Server and Client Endpoints]]
- [[Microsoft Defender]]
- [[Defender Cheat Sheet]]
- [[Licenses and Tiers]]

---

## References

- [What is Microsoft Defender for Cloud?](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction) — Microsoft Learn
- [Defender for Databases overview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-databases-overview) — Microsoft Learn
- [Defender for SQL servers on machines](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-sql-usage) — Microsoft Learn
- [Onboard servers to Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/onboard-windows-server) (server licences) — Microsoft Learn
- [Defender for Servers overview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-servers-overview) — Microsoft Learn
- [What is Microsoft Defender for Endpoint?](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint) — Microsoft Learn
- [Web content filtering](https://learn.microsoft.com/en-us/defender-endpoint/web-content-filtering) — Microsoft Learn
- [[Exam Objectives]]
