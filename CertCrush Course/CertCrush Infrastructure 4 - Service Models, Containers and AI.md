---
tags:
  - sc100
type: concept
domain:
  - infrastructure
---

# CertCrush Infrastructure 4 - Service Models, Containers and AI

> [!IMPORTANT]
> - **Read the service model first.** Some options aren't weak, they're **impossible**: no agent on a PaaS host.
> - **At every level you still own two things:** who gets in, and your data.
> - **Containers:** did the danger arrive **in the image**, or does it happen **while it runs**? Different controls.
> - **AI services:** if you can pick only one, **identity beats network**. A private endpoint doesn't stop a leaked key.
> - **Exam trap:** "Patch the operating system" for a managed service. That's **Microsoft's** job.

## Purpose

The video's lesson on SaaS, PaaS, IaaS, containers and AI services in full: which controls are even possible, and which one fits the danger.

---

## Who Owns Which Layer?

| | **IaaS** | **PaaS** | **SaaS** |
| --- | --- | --- | --- |
| Like | An empty house you rent | An office with reception and alarm | A desk for a day |
| **You** | OS and everything above | Code, data, identities, who can reach it, settings | Identities, access rules, data sharing, settings |
| **Microsoft** | Building and hardware | + OS and platform | + the app |
| Your baseline is about | The **host**: patches, EDR, drift | The **service settings** | **Identity and sharing** |

**How to use it on a question (two steps):**

1. Which model is it?
2. Who owns the layer with the problem?

| Problem | Model | Right answer | Impossible answer |
| --- | --- | --- | --- |
| Flaw in the operating system | PaaS | Microsoft patches it | "Patch the host" |
| Files shared with everyone | SaaS | Sharing settings, labels, access | "Add a firewall rule" |
| Malware on the server | IaaS | EDR on the VM | — |
| App has a password in its code | PaaS | Managed identity | "Install an agent" |

→ [[Shared Responsibility Model]], [[Securing IaaS and PaaS Services]]

---

## A Web App: Four Requirements

1. **No passwords in the app.** A connection string ends up in the code, the build, the backup and three laptops. → **[[Managed Identities|Managed identity]]**. If a secret can't be avoided → [[Key Vault]].
2. **Not on the public internet**, unless it has to be. → Private endpoint, and **public access off**.
3. **TLS.** Force it, set a minimum version, renew certificates automatically. An expired certificate is an outage you could have avoided.
4. **Close the side doors.** No remote debugging in production, test can't reach production data, and logs go to the SOC.

---

## Containers: a Supply Chain

Think of a sea container: **sealed** at the factory, **checked** at the crane, **watched** on the ship.

```mermaid
flowchart LR
    A["Build"] --> B["Registry"] --> C["Admission"] --> D["Running"]
    E["Nodes"] -.-> D
```

| Place | Danger | Control |
| --- | --- | --- |
| **Build** | Old packages, a secret in the image | Small trusted base image, scan, **fail the build** |
| **Registry** | Someone swaps an image, or a clean image **becomes** vulnerable | Entra ID and roles (no shared admin account), **scan again and again**, signed images |
| **Admission** | Someone starts a public image at 2 a.m. | **[[Azure Policy]]**: only our registry, no privileged containers, resource limits |
| **Running** | A strange shell, or a call to an unknown address | **Defender for Containers** |
| **Nodes** | An old host | Patch and harden. Managed node pools help, but don't do it all |

**Three things people miss**

- **Deleting a secret in a later layer doesn't remove it.** The earlier layer still has it. Never put it in.
- **A clean scan gets old.** A flaw found next month is already in your image.
- **You need both halves.** Only scanning → you miss the live attack. Only runtime → you find problems you shipped yourself.

> [!TIP]
> **Two things can say no at the door.** **Azure Policy** checks the **settings** (privileged, which registry). Defender for Containers' **gated deployment** checks the **vulnerabilities** in the image, and can audit or deny. "Prevent **privileged** containers" is still **Azure Policy**.

---

## AKS: Four Questions

| # | Question | Answer | What goes wrong without it |
| --- | --- | --- | --- |
| 1 | **Who can manage the cluster?** | Entra ID + roles, **local accounts off** | A cluster certificate ignores MFA and still works after someone leaves |
| 2 | **What can a pod reach in Azure?** | **Microsoft Entra Workload ID** | A secret sits in the cluster |
| 3 | **Which pods may talk?** | **Network policy** | By default, **every pod can talk to every pod** |
| 4 | **Is the cluster hardened?** | Supported version, private or limited API server, control outgoing traffic | Attackers send data out, or use the node's identity |

**Story:** A shop runs its website and payment service in one AKS cluster. If the website is hacked, it must not reach the payment service.

| Option | Verdict | Why |
| --- | --- | --- |
| NSG on the subnet | ❌ | It can't see traffic between pods |
| WAF in front of the website | ❌ | Good, but it doesn't stop movement **inside** |
| Defender for Containers | ❌ | Detects it. They said "must not" |
| **Network policy** that lets only the checkout pods reach payment | ✅ | Blocks pod-to-pod traffic |

→ [[Container and Kubernetes Security]]

---

## AI Services

They behave like other PaaS services. (Azure AI services are now called **Foundry Tools**. Questions may use the old name.)

**Key or identity?**

| | **API key** | **Entra ID + managed identity** |
| --- | --- | --- |
| Who called? | Nobody knows | A named identity |
| Ends by itself? | No | The token does |
| Limited rights? | No | Yes, with roles |
| Typical accident | Pasted into a notebook | — |

→ **Disable local authentication** (the keys). Azure Policy can do it for every resource.

**Identity or network?**

Locking the room with the photocopier doesn't tell you who sent the job. A private endpoint with a **shared key** still has a shared key. Anyone **inside** the network can use it.

- Only one allowed? → **Identity.**
- In real life → **both**: no keys, private endpoint, public access off.

**What the architect decides about content filters:** how strict, who may allow an exception, and what happens when good content is blocked.

**Five questions before any AI project** (course advice):

1. Which business process is it for?
2. Which data does it use, and how sensitive is it?
3. Who's responsible for a wrong answer?
4. How would we notice misuse?
5. What is logged, and does the SOC get it?

**Company data used by the AI keeps its label.** A confidential file is still confidential when a model reads it.

→ [[Securing AI Services (Microsoft Foundry)]], [[AI and Copilot Security Architecture]]

---

## Built-In or Extra Tool?

Built-in usually wins: no agent, Microsoft runs it, and it still works in 18 months. **An extra tool wins in three cases:**

1. The need covers **several clouds**, and the built-in tool doesn't
2. A regulator or contract **names** something the platform lacks
3. They **already run it well**, and a second tool costs more than it gives

---

## Test Yourself

1. A scanner reports an OS flaw on the host of an Azure SQL Database. Who fixes it?
2. An image was clean in March. In May a flaw in it becomes public. What finds it?
3. A developer deleted a password from the Dockerfile's last step. Is it gone?
4. An AI service has a private endpoint. A key was posted in a chat, and an intern in the office uses it. Did the private endpoint help?
5. Who can still enter an AKS cluster after leaving the company?

<details>
<summary><b>Show answers</b></summary>

1. **Microsoft.** It's PaaS.
2. **Continuous scanning** of the registry, with Defender for Containers.
3. **No.** It's still in the earlier layer. Change the password.
4. **No.** The intern is inside the network. Turn off keys.
5. Anyone with a **local account certificate**. Turn local accounts off and use Entra ID.

</details>

---

## Related

- [[CertCrush Domain 3 - Infrastructure]] — the short version
- [[CertCrush Infrastructure 1 - Posture and Attack Paths]]
- [[CertCrush Infrastructure 5 - Network Review]]
- [[Container and Kubernetes Security]]
- [[Securing AI Services (Microsoft Foundry)]]
- [[Shared Responsibility Model]]
- [[CertCrush Course]]

## References

- [CertCrush: SaaS, PaaS, IaaS, containers, AI](https://www.youtube.com/watch?v=QphWoHyxTbU&t=20072s): YouTube
- [Access and identity for AKS](https://learn.microsoft.com/en-us/azure/aks/concepts-identity): Microsoft Learn
- [Network policies in AKS](https://learn.microsoft.com/en-us/azure/aks/use-network-policies): Microsoft Learn
- [Gated deployment](https://learn.microsoft.com/en-us/azure/defender-for-cloud/runtime-gated-overview): Microsoft Learn
- [Disable local authentication in Foundry Tools](https://learn.microsoft.com/en-us/azure/ai-services/disable-local-auth): Microsoft Learn
