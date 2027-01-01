---
tags:
  - sc100
type: concept
domain:
  - applications
aliases:
  - App Service
  - Azure Web Apps
  - Web App
---

# Azure App Service

> [!IMPORTANT]
> - **Runs websites and APIs without a server to manage.** Microsoft patches the system.
> - **Website or API → App Service. Small piece of code that runs on an event → [[Azure Functions]]. Containers at scale → AKS or Container Apps.**
> - Secure it with **managed identity**, **private endpoint** (traffic in), **VNet integration** (traffic out) and [[Conditional Access]] on top of built-in sign-in.
> - **Exam trap:** "autoscale" alone doesn't mean VM scale sets. "**Minimal administration**" → App Service. And **VNet integration is outbound only**: it doesn't make the app private.

## Purpose

Fully managed PaaS for hosting **web apps, REST APIs and mobile back ends**, with built-in autoscale, CI/CD integration (Azure DevOps/GitHub) and platform-managed patching.

---

## Why architects choose it

- **Minimal administrative overhead.** Microsoft patches the OS and runtime, which shifts responsibility left in the [[Shared Responsibility Model]].
- **Autoscale** on metrics or schedule without managing VMs.
- Native **Azure DevOps / GitHub Actions** deployment and **deployment slots** for safe swaps.
- Security features built in: Easy Auth ([[Entra ID]]), managed identity → [[Key Vault]], access restrictions, Private Endpoint / VNet integration (details in [[Securing IaaS and PaaS Services]]).
- Protected by Defender for App Service ([[Microsoft Defender for Cloud]]).

---

## When to use

- Hosting websites or REST APIs when the requirement says **"minimize administrative overhead"**, **"scale automatically"** or **"integrate with Azure DevOps"**.
- Migrating IaaS-hosted web workloads to PaaS to reduce the patching and scaling burden.

---

## When NOT to use

- Event-driven, short-lived code (process an image, send a notification, handle a payment event) → **[[Azure Functions]]**.
- Spring Boot microservices platform → **Azure Spring Apps**. All plans entered retirement on 17 March 2025 and end on **31 March 2028**, so don't pick it for a new design. Learn points to [[Container and Kubernetes Security|Azure Container Apps or AKS]].
- Full OS control, custom agents or lift-and-shift VMs → **VM Scale Sets** (autoscale but still IaaS).
- Container orchestration at scale → AKS / Container Apps (see [[Container and Kubernetes Security]]).

---

## Compute Selection Comparison

| Service | Model | Autoscale | Admin overhead | Typical exam trigger |
| --- | --- | --- | --- | --- |
| **App Service** | PaaS web hosting | Yes | **Lowest** for sites/APIs | Websites + REST APIs, DevOps, minimal staff |
| **Azure Functions** | Serverless, event-triggered | Yes (consumption: pay per execution) | Very low | Small pieces of code triggered by events |
| **Azure Spring Apps** | Managed Spring Boot microservices | Yes | Low | Spring Boot, service discovery, config server |
| **VM Scale Sets** | IaaS pool of identical VMs | Yes | **High** (OS, patching, images) | Need VMs, custom OS, autoscale |
| **AKS** | Managed Kubernetes | Yes | Medium–high | Containers, microservices orchestration |

---

## Exam Scenario

Same scenario as [[Azure CDN]]: IaaS-hosted websites and REST APIs, minimal IT staff, a DDoS-driven outage and revenue loss.

- **Scaling + DevOps + minimal overhead → App Service.**
- **DDoS → Azure CDN.**
- Functions, Spring Apps and VMSS each satisfy part of the requirement but lose on workload fit (Functions, Spring Apps) or admin overhead (VMSS).

### Got wrong (again): option-by-option for the compute dropdown

> Requirements: web workloads **scale automatically**, REST APIs + websites **protected from DDoS**, **Azure DevOps integration**, and the org has **minimal IT staff**.

| Option | Autoscale | Azure DevOps | Admin overhead | Fits websites + REST APIs? | Verdict |
| --- | --- | --- | --- | --- | --- |
| **Azure App Service** | ✅ Built-in autoscale rules (scale **out** instances) | ✅ Native deployment center, Pipelines, **deployment slots** | **Lowest**: Microsoft runs OS, patching, runtime, load balancing | ✅ Built for web apps and APIs | ✅ **Answer** |
| Virtual Machine Scale Sets | ✅ | ✅ (via pipelines/agents) | ❌ **High**: you still own OS images, patching, agents, load balancer config. It's still **IaaS**, the thing that overwhelmed the staff. | ✅ | ❌ |
| Azure Functions | ✅ (event-driven, per-execution) | ✅ | Very low | ⚠️ Event-triggered code, not hosting existing websites and REST APIs | ❌ |
| Azure Spring Apps | ✅ | ✅ | Low | ⚠️ Spring Boot–specific (and being retired) | ❌ |
| AKS | ✅ | ✅ | Medium–high (cluster operations) | ✅ | ❌ overhead |

**The traps:**
1. **"Migrated to Azure IaaS"** tempts you to stay IaaS (VMSS). But the *problem* in the stem is that IaaS management is "an overwhelming task" for minimal staff, so the fix is to **move up the stack to PaaS**.
2. **"Scale up automatically"** is loose exam wording. App Service autoscale adds **instances** (scale **out**). Manual "scale up" = a bigger App Service plan tier. Read "scale automatically", not "vertical".
3. **Every option autoscales**, so autoscale isn't the tiebreaker. **"Minimal administrative overhead" + "websites and REST APIs"** is.

```
Host websites/REST APIs, autoscale, DevOps, minimal staff → App Service (PaaS)
Event-triggered snippets, pay per run                    → Functions
Need OS control / custom agents / lift-and-shift VMs     → VM Scale Sets (IaaS, high overhead)
Container orchestration                                  → AKS
+ DDoS for those sites/APIs with low effort              → Azure CDN / Front Door
```

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **App Service vs. VMSS** | Both autoscale. App Service is PaaS (no OS management); VMSS is IaaS (you patch and maintain the VMs). "Minimal overhead" means App Service. |
| **App Service vs. Functions** | Long-running web apps/APIs vs. event-triggered snippets billed per execution. |
| **App Service vs. Spring Apps** | General web hosting vs. a Spring Boot–specific microservices platform. |
| **App Service vs. Container Apps / AKS** | Code or single container web hosting vs. container orchestration. |

---

## Exam Tips

- "Websites + REST APIs" + "minimal staff/overhead" + "autoscale" + "Azure DevOps" → **App Service**.
- An autoscale requirement alone doesn't mean VMSS. Check for **admin overhead** wording.
- Functions = **event-driven** wording ("triggered", "process", "pay only when code runs").

---

## AZ-500 overlap

- Known: App Service authentication, access restrictions, [[Managed Identities|managed identities]], TLS/certificates, Defender for App Service.
- New: choosing App Service over IaaS/serverless as an architecture decision driven by operations and risk.

---

## What's new in SC-100

- Mapping business constraints (staffing, revenue loss, DevOps) to compute models.
- Reducing attack surface and operational risk by moving web workloads from IaaS to PaaS.

---

## Keywords

- PaaS, web apps, REST APIs, mobile back ends
- Autoscale, deployment slots, Azure DevOps, GitHub Actions
- Minimal administrative overhead, minimal IT staff
- Azure Functions, Azure Spring Apps, Virtual Machine Scale Sets
- Easy Auth, managed identity, access restrictions

---

## Related Services

- [[Securing IaaS and PaaS Services]]
- [[Azure CDN]]
- [[Front Door and Application Gateway]]
- [[Azure Web Application Firewall]]
- [[DevOps Security]]
- [[Shared Responsibility Model]]
- [[Microsoft Defender for Cloud]]
- [[Key Vault]]
- [[Key Vault Secrets, Keys and Certificates]] — Key Vault references and TLS certificates for App Service
- [[Container and Kubernetes Security]]

---

## References

- [App Service overview](https://learn.microsoft.com/en-us/azure/app-service/overview) — Microsoft Learn
- [Azure Functions overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview) — Microsoft Learn
- [What is Azure Spring Apps?](https://learn.microsoft.com/en-us/azure/spring-apps/basic-standard/overview) — Microsoft Learn
- [Virtual Machine Scale Sets documentation](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/) — Microsoft Learn
