---
tags:
  - sc100
  - case-study
type: answer-key
domain:
  - best-practices
  - applications-data
  - infrastructure
  - ops-identity-compliance
aliases:
  - CS3 Answers
---

# Case Study 3: Answer Key (Varenne Capital)

Back to the case: [[Case Study 3 - Varenne Capital]] · Method and score log: [[Case Studies]]

---

## Quick Answers

| Q | Answer | Points | Topic |
| --- | --- | --- | --- |
| 1 | **B** | 1 | Multicloud CSPM |
| 2 | Defender for Containers (AWS connector) · Defender for Servers (Google Cloud connector) | 2 | Multicloud CWPP |
| 3 | **A, B** | 2 | DevSecOps |
| 4 | **B** | 1 | Workload identity federation |
| 5 | validate-jwt / validate-azure-ad-token · Defender for APIs | 2 | API security |
| 6 | **B** | 1 | Indirect prompt injection |
| 7 | **B** | 1 | Copilot oversharing |
| 8 | **B** | 1 | Insider risk |
| 9 | No · No · Yes | 3 | Licensing |
| 10 | **C** | 1 | Zero Trust strategy |
| 11 | **B** | 1 | Shadow AI |
| 12 | **B** | 1 | Tenant restrictions |
| | **Total** | **17** | Pass mark for practice: **12/17 (70%)** |

---

## Question 1: One posture view across three clouds

**Answer: B.** Defender CSPM, plus the AWS and Google Cloud connectors.

**Decided by:** *"single view … across Azure, AWS and Google Cloud, including attack path analysis"* and *"minimize the number of agents"*.

| Option | Why |
| --- | --- |
| A | Foundational CSPM gives recommendations and secure score across clouds, but **no attack path analysis**. That's in **Defender CSPM**. |
| **B ✅** | Connectors are **agentless** (API-based). Defender CSPM adds attack paths, the cloud security explorer and agentless scanning. |
| C | Agents on every resource. Fails *minimize agents*, and Azure Policy alone has no attack paths. |
| D | Sentinel is a SIEM for **events**, not a **posture** view. |

**Reading lesson:** The existing environment said *"foundational CSPM only"*. When the current state is named, the answer is usually the upgrade from it.

**Revise:** [[CSPM and CWPP]] · [[Microsoft Defender for Cloud]] · [[Security Posture Assessments]]

---

## Question 2: Threat detection in AWS and Google Cloud

**Answer:** **Defender for Containers on the AWS connector** · **Defender for Servers on the Google Cloud connector**.

| Distractor | Why it's wrong |
| --- | --- |
| Defender for Servers for EKS | Servers protects VMs. Kubernetes runtime and control-plane threats are **Defender for Containers**. |
| Defender for Cloud Apps for EKS | SaaS and CASB, not workloads. |
| Defender CSPM only | Posture, not **runtime** threat detection. The requirement says *runtime threats*. |
| Defender for Endpoint installed manually | Works, but no Defender for Cloud integration and more admin work. The connector can auto-provision Azure Arc and the Defender for Endpoint extension. |
| Defender for Containers for Google Cloud VMs | These are plain Compute Engine VMs, not GKE. |
| Sentinel with the Google Cloud connector only | Logs only, no workload protection. |

**Revise:** [[Cloud Workload Protection (CWPP)]] · [[Container and Kubernetes Security]] · [[Defender Cheat Sheet]] · [[Azure Arc]]

---

## Question 3: Secrets and DevOps findings

**Answer: A and B.**

**Decided by:** *"Secrets must be blocked **before** they are added"* and *"visible … in a single Microsoft security solution"*.

| Option | Why |
| --- | --- |
| **A ✅** | **Push protection** blocks the push that contains a secret. Scanning after the commit would be too late. |
| **B ✅** | DevOps security connectors bring GitHub and Azure DevOps findings (code, secrets, IaC, dependencies) into Defender for Cloud: one solution for both platforms. |
| C | Good practice, but it doesn't **block** a developer committing a secret. |
| D | Detects after the fact, and audit logs don't contain secret values. |
| E | Weekly is after the fact. |

**Note:** for the Azure DevOps repos, the equivalent of push protection is **GitHub Advanced Security for Azure DevOps**. The question's first requirement mentions only GitHub.

**Revise:** [[GitHub Advanced Security]] · [[DevOps Security]] · [[Full Lifecycle Application Security Strategy]]

---

## Question 4: Pipelines without stored secrets

**Answer: B.** Workload identity federation (OIDC).

| Option | Why |
| --- | --- |
| A | A certificate is still a credential that you store and rotate. |
| **B ✅** | The pipeline exchanges a short-lived OIDC token from GitHub or Azure DevOps for an Entra token. Nothing is stored. Both platforms support it. |
| C | A pipeline isn't an Azure resource, so you can't assign it a managed identity. Hosted runners and agents aren't your Azure resources either. |
| D | Rotation reduces risk, but a secret is still stored. Fails *without any stored secret*. |

**Revise:** [[Workload Identity Federation]] · [[Managed Identities]] · [[DevOps Security]]

---

## Question 5: Client Data API

**Answer:** **validate-jwt (or validate-azure-ad-token) policy in API Management** · **Microsoft Defender for APIs**.

| Distractor | Why it's wrong |
| --- | --- |
| rate-limit-by-key | Throttling, not authentication. It's useful, but it doesn't check the token. |
| IP filter | Network location, not identity. Partner IPs change, and the requirement is about **tokens**. |
| WAF on Front Door | OWASP attack filtering, not token validation for specific callers. |
| Defender for Cloud Apps | SaaS apps, not your own APIs in API Management. |
| Azure Monitor metric alerts | Volume thresholds, without exfiltration or sensitive-data context. |
| Purview DLP | Covers M365, endpoints and some data sources, not API responses in API Management. |

**Revise:** [[API Management and Security]] · [[Defender for APIs]] · [[OAuth 2.0 and OpenID Connect]]

---

## Question 6: Hidden instructions in documents

**Answer: B.** Prompt Shields, including **document attack** detection.

**Decided by:** *"instructions that are hidden in retrieved documents"*. That is **indirect** prompt injection.

| Option | Why |
| --- | --- |
| A | A WAF inspects HTTP traffic patterns. It doesn't understand prompts. The attack also comes from the **index**, not the request. |
| **B ✅** | Prompt Shields detects user prompt attacks (jailbreaks) **and document attacks** (instructions hidden in grounding data). |
| C | DLP controls sensitive data leaving. It doesn't detect injected instructions. |
| D | Controls who can sign in, not what the documents say. |

**Related:** to alert the SOC on AI threats, use **Defender for Cloud AI threat protection**. It uses Prompt Shields signals and sends alerts to Defender XDR.

**Revise:** [[Securing AI Services (Microsoft Foundry)]] · [[AI and Copilot Security Architecture]] · [[Threat Modeling]]

---

## Question 7: Copilot oversharing

**Answer: B.** DSPM for AI oversharing assessments, plus sensitivity labels with encryption.

**Decided by:** *"must not receive content from files that they should not be able to access"* and *"identify oversharing risks **before** Copilot is rolled out"*. The root cause was in the problem statement: the site is shared with *"Everyone except external users"*.

| Option | Why |
| --- | --- |
| A | Doesn't fix the permissions problem. Copilot only shows content that users can already open. |
| **B ✅** | DSPM for AI finds overshared sites and content before rollout. Labels with encryption limit **who can open** the content, and Copilot respects that. |
| C | Device compliance doesn't change which files a user can read. |
| D | Session policies control browser downloads, not Copilot grounding. |

**Key idea:** Copilot **doesn't create new access**. It shows existing over-permissioning. Fix permissions and labels, not Copilot.

**Revise:** [[Data Security Posture Management (DSPM)]] · [[Sensitivity Labels]] · [[AI and Copilot Security Architecture]]

---

## Question 8: Departing employees

**Answer: B.** Insider Risk Management, **data theft by departing users** template, with an **HR connector**.

**Decided by:** *"must use resignation dates from the HR system"*.

| Option | Why |
| --- | --- |
| A | Communication Compliance looks at **messages** (harassment, regulatory conduct), not file exfiltration. |
| **B ✅** | This template is triggered by the resignation date from the HR connector and scores downloads, USB copies and uploads. |
| C | UEBA flags anomalies, but it has no built-in HR resignation trigger or Purview data activity scoring. |
| D | Blocks everyone's downloads, and it doesn't **detect** departing users specifically. |

**Licensing:** included in E5. See Q9.

**Revise:** [[Insider Risk Management]] · [[Purview]]

---

## Question 9: Licensing statements

| Statement | Answer | Why |
| --- | --- | --- |
| Must buy E5 Compliance for Insider Risk Management | **No** | Full **Microsoft 365 E5** already includes it. E5 Compliance is the add-on for **E3** tenants. |
| Defender CSPM for AWS/Google Cloud is in M365 E5 | **No** | Defender for Cloud plans are **Azure-billed** per resource. No M365 SKU includes them. |
| Security Copilot without provisioning, up to the E5 allowance | **Yes** | E5 includes 400 SCUs a month per 1,000 users (capped at 10,000). Only usage above that needs provisioned SCUs. |

**Revise:** [[Microsoft 365 Licensing]] (Traps 1 and 2) · [[Microsoft Security Copilot]]

---

## Question 10: Prioritized Zero Trust plan

**Answer: C.** The Zero Trust Rapid Modernization Plan (RaMP).

**Decided by:** *"prioritized … groups initiatives into business outcomes and assigns accountable owners"*.

| Option | Why |
| --- | --- |
| A | MCSB is a **control catalogue** scored against your resources. It isn't a deployment plan. |
| B | MCRA shows the **target architecture** (what good looks like), not the order to get there. |
| **C ✅** | The Zero Trust RaMP is a prioritized set of initiatives grouped by outcome (user access, data, SecOps…), with owners and deliverables. |
| D | CAF Strategy defines business justification for **cloud adoption**, not a Zero Trust security plan. |

**Revise:** [[Rapid Modernization Plan (RaMP)]] · [[Zero Trust]] · [[Microsoft Cybersecurity Reference Architectures (MCRA)]] · [[Frameworks Cheat Sheet]]

---

## Question 11: Shadow generative AI

**Answer: B.** Defender for Cloud Apps discovery, unsanctioned apps, enforcement through Defender for Endpoint.

**Decided by:** *"discovered and blocked on managed devices"* and *"Use existing licences wherever possible"*.

| Option | Why |
| --- | --- |
| A | Entra Internet Access **would work technically**, but it isn't in E5. It needs Internet Access standalone or Entra Suite. Fails *use existing licences*. |
| **B ✅** | MDCA's catalogue includes a **generative AI** category. Discovery comes from MDE telemetry. Marking an app *unsanctioned* makes MDE block it. All included in E5, and every device has MDE. |
| C | Conditional Access controls sign-ins to apps in **your** tenant. Consumer websites don't sign in through Entra. |
| D | Azure Firewall protects Azure VNets, not laptops on the internet. |

**Reading lesson:** When two options both work, the **business requirement** decides. Expect a licence or effort tiebreaker in most SC-100 cases.

**Revise:** [[SaaS Application Discovery and Control]] · [[Global Secure Access]] · [[Microsoft Defender for Endpoint]]

---

## Question 12: Foreign tenant sign-ins

**Answer: B.** Tenant restrictions v2.

**Decided by:** *"signing in to other organizations' Microsoft 365 tenants … by using accounts that those organizations issued"* and *"collaboration … by using varennecapital.com accounts must continue"*.

| Option | Why |
| --- | --- |
| A | Outbound settings control **varennecapital.com accounts** going to other tenants. Blocking everything would also **break** the Teams collaboration with partner banks. It doesn't touch **foreign accounts** at all. |
| **B ✅** | TRv2 blocks **foreign-issued accounts** on Varenne devices and networks, while Varenne's own B2B collaboration keeps working. Enforce it through Global Secure Access (Universal Tenant Restrictions) or a proxy. |
| C | Inbound controls external users coming **into** Varenne. Wrong direction. |
| D | Same wrong direction, and it breaks partner access. |

**Revise:** [[External Identities (B2B and B2C)]] · [[Global Secure Access]] · [[Evaluating Network Security and SSE Solutions]]

---

## Signal vs. Noise

**Sentences that decided answers**

| Section | Sentence (shortened) | Question |
| --- | --- | --- |
| Identity | All users have **E5**, no other Microsoft licences | 9, 11 |
| Identity | All devices onboarded to **Defender for Endpoint** | 11 |
| Cloud | Defender for Cloud **foundational CSPM only** | 1, 9 |
| Cloud | EKS on AWS · **Linux VMs** on Google Cloud | 2 |
| Applications | Partner banks use **client credentials**, apps registered in Varenne's tenant | 5 |
| Development | Service principal **client secret** as a pipeline variable | 4 |
| AI | Atlas indexes **third-party broker** reports | 6 |
| Problems | Site shared with *Everyone except external users* | 7 |
| Problems | Accounts *that those organizations issued* | 12 |
| Requirements | *before they are added* · *single Microsoft security solution* | 3 |
| Requirements | *resignation dates from the HR system* | 8 |
| Requirements | *Use existing licences* | 11 |

**Noise**

- Office cities, regulators and employee numbers
- S3 and BigQuery (data stores that no question used)
- The AKS-hosted Client Portal (a real exam might ask about Defender for Containers on AKS)
- The 46 leaked secrets (motivates Q3, but *before they are added* decides it)
- Sentinel as SIEM (a distractor in Q1, Q2 and Q8)

---

## Related

- [[Case Studies]] · [[Case Study 1 - Halcyon Freight]] · [[Case Study 2 - Meridian Health Partners]] · [[Case Study 7 - Orrery Biotherapeutics]] (data protection)
- [[Study Plan]] · [[Architecture Decisions]] · [[Microsoft 365 Licensing]]
