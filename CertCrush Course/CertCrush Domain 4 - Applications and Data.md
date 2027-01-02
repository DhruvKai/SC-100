---
tags:
  - sc100
type: concept
domain:
  - applications-data
---

# CertCrush Domain 4 - Applications and Data

> [!IMPORTANT]
> - **Copilot: fix permissions before labels.** Copilot only shows what the user can already open, so open sites are the real leak.
> - **A label says what it is. DLP says what may happen to it.**
> - **Encryption at rest never fixes an access problem.** Whoever has the role still reads the data.
> - **A subscription key is a business deal. An OAuth token is security.**
> - **Exam trap:** the web app is retired and its **DNS record stays**. Someone else can claim the name. That's a **subdomain takeover**.

## Purpose

The useful extras from the video's five lessons on Microsoft 365, applications and data.

---

## Turning On Copilot Safely

```mermaid
flowchart LR
    A["1. Find<br/>oversharing"] --> B["2. Fix<br/>permissions"] --> C["3. Limit search<br/>and site access"] --> D["4. Label"] --> E["5. DLP"] --> F["6. Pilot group"]
```

**Hook:** *"Find, fix, fence, label, limit, launch."*

- The six steps are the video's. Microsoft's own plan has three parts and agrees: **remediate oversharing → set up guardrails → meet regulations**.
- **SharePoint Advanced Management** finds overshared sites and is included with the Copilot licence.
- Copilot chats can be **audited, kept and searched** in Purview.

→ [[AI and Copilot Security Architecture]], [[Securing Microsoft 365]]

---

## Labels That People Use

A label is good if (course advice):

1. People can choose it in **two seconds**.
2. It **changes something**: encryption, marking or sharing.
3. Its name describes the **content**, not the department.

**Nobody uses the labels?** Make **fewer** of them. More training or more labels is the wrong option.

| | Sensitivity label | Retention label | DLP |
| --- | --- | --- | --- |
| Answers | How secret is it? | How long do we keep it? | What may happen to it? |

**Start DLP in simulation mode**, fix the false alarms, then enforce. → [[Sensitivity Labels]], [[Purview Data Loss Prevention]]

---

## Email Threats

| Threat | [[Microsoft Defender for Office 365]] feature |
| --- | --- |
| Bad attachment | **Safe Attachments** |
| Link that turns bad later | **Safe Links** (checks at the click) |
| Fake boss asks for money | **Anti-phishing**, impersonation protection |
| Bad mail already delivered | **ZAP** removes it, **AIR** investigates |

---

## Sixty Apps: Where to Start?

**Ranking (course advice):** how critical × how sensitive the data is, then move it up if it's **on the internet** or **could hurt other systems**.

**Finding them all needs four lists,** because none is complete: finance or CMDB, app registrations in Entra, network and EASM, and asking people.

**Threat model again when:** there's a new integration, one customer becomes many, internal becomes internet-facing, sign-in is redesigned, or **generative AI is added**. The result is a list of **changes with owners and dates**, not a diagram.

**In the pipeline:** fast checks (secrets, dependencies) **block the pull request**. Slow checks (full dynamic scan) run on a schedule.

→ [[Full Lifecycle Application Security Strategy]], [[Threat Modeling]], [[DevOps Security]]

---

## Retiring an App

Order (course advice):

1. **Revoke** its secrets and certificates
2. **Handle the data:** keep, move or delete
3. **Remove it from the internet**
4. **Delete its identity:** app registration, roles
5. **Clean up DNS**
6. **Tell the owner** and close the record

**Hook:** *"Keys, data, door, badge, sign, tell."*

> [!TIP]
> Step 5 is the forgotten one. A CNAME that still points to a deleted Azure resource is a **dangling record**. An attacker creates a resource with that name and gets your subdomain.

---

## APIs: Three Layers

| Layer | Question | Control |
| --- | --- | --- |
| **Front** | Is this traffic an attack? | WAF |
| **Identity** | Who is calling? | **OAuth token** checked in API Management |
| **Back** | Did it come through the gateway? | Backend accepts **only** the gateway |

| Compare | Difference |
| --- | --- |
| **Rate limit vs. quota** | Rate limit stops **short bursts** (429). Quota is the **total** for a longer period (403) |
| **Subscription key vs. token** | The key says which **customer plan**. The token says **who**, and what they may do |

**WAF is a plaster, not a cure.** It's right when you can't patch a known flaw yet: prevention mode **plus** a date for the real fix.

→ [[API Management and Security]], [[Azure Web Application Firewall]]

---

## Identity for Apps

| Where it runs | Use |
| --- | --- |
| In Azure | **[[Managed Identities\|Managed identity]]** |
| GitHub, another cloud | **[[Workload Identity Federation\|Federated credential]]**, limited to **one repository and branch** |
| Neither works | Secret in Key Vault, with rotation |

Conditional Access for workload identities covers **single-tenant service principals only**, not managed identities.

---

## Data: What to Fix First

Order (course advice): **close public access → remove standing access → add detection → then encryption and keys.**

| Requirement | Answer |
| --- | --- |
| "**We** must hold the key" | **CMK**. Needs purge protection. If the vault is down, the data is down |
| "**Two layers** of encryption" | **Infrastructure encryption**. Only when the account is **created** |
| "Even the **DBA** can't read it" | **Always Encrypted** |
| "Each seller sees **their own rows**" | **Row-level security** |
| "Hide part of the **card number**" | **Dynamic data masking**. Not a real barrier against a determined user |

**Storage has five doors:** public access off · Shared Key off · **user delegation SAS** · private network · soft delete, versioning and immutability.

**Data copied into an AI index** can lose its permissions, labels and retention. **Prompts and answers are data too**, so protect and delete them by rule.

→ [[Data Classification and Protection]], [[Encryption at Rest Options (CMK, Double and Infrastructure Encryption)]]

---

## Exam Tips

- "Copilot showed a salary file" → **permissions**, not a Copilot fault.
- "Unknown SaaS apps in use" → **discover first**, then approve or block. Discovery alone blocks nothing.
- "Customers upload files" → **Defender for Storage** malware scanning.

---

## Related

- [[CertCrush Course]]
- [[Answering Design Questions]]
- [[CertCrush Domain 3 - Infrastructure]]
- [[CertCrush Cheat Sheet]]
- [[Data Classification and Protection]]
- [[Securing Microsoft 365]]

## References

- [CertCrush, Domain 4](https://www.youtube.com/watch?v=QphWoHyxTbU&t=22745s): YouTube
- [Secure and govern Copilot](https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance): Microsoft Learn
- [Prevent subdomain takeover](https://learn.microsoft.com/en-us/azure/security/fundamentals/subdomain-takeover): Microsoft Learn
- [Advanced throttling in API Management](https://learn.microsoft.com/en-us/azure/api-management/api-management-sample-flexible-throttling): Microsoft Learn
- [Conditional Access for workload identities](https://learn.microsoft.com/en-us/entra/identity/conditional-access/workload-identity): Microsoft Learn
