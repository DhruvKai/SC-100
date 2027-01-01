---
tags:
  - sc100
type: cheat-sheet
domain:
  - governance
  - infrastructure
  - identity
aliases:
  - Free vs Paid
  - Free and Premium
  - What is free
---

# Free vs Premium

> [!IMPORTANT]
> - **Free = see the problem. Paid = stop it, or find out how an attacker would use it.**
> - **Private endpoint, your own key or several regions** usually need the **top version** of a service.
> - **Azure Firewall has no free version.** The free filter is the **NSG**.
> - **P2 in Entra = risk and PIM. Premium firewall = TLS inspection and IDPS. Premium Bastion = session recording.**
> - **Exam trap:** Premium isn't the safe answer. With "lowest cost", choose the **cheapest version that has the feature** in the question.

## Purpose

One line per service: what you get free, what you pay for, and the words that mean "pay". All versions side by side are in [[Licenses and Tiers]]. How each one is billed is in [[Services and Cost]].

---

## 1. Services With a Free Version

| Service | **Free** | **Paid** | Words that mean "pay" |
| --- | --- | --- | --- |
| **[[Microsoft Defender for Cloud\|Defender for Cloud]]** | Foundational CSPM: recommendations, Secure Score, MCSB, asset list, workflow automation | **Defender CSPM**: attack paths, agentless scanning, sensitive data, governance rules. **Workload plans**: threat alerts | "attack path", "agentless", "alert", "ISO or PCI" |
| **[[Entra ID]]** | Users, groups, single sign-on, security defaults (basic MFA) | **P1**: Conditional Access. **P2**: risk policies, PIM, access reviews | "only from compliant devices" → P1. "risk", "just-in-time" → P2 |
| **[[Purview]]** (Azure data catalog) | Finds **Azure** data by itself, search, tags by hand. Up to 1,000 annotated items, no support tickets. In preview | **Enterprise**: automatic classification, scans outside Azure, access control per collection, workflows | "classify automatically", "on-premises data" |
| **[[DDoS Protection]]** | Basic protection on every public IP | **IP Protection**: tuned, per address. **Network Protection**: expert help, cost credits | "expert help", "cost protection" |
| **[[Azure Bastion]]** | **Developer**: one VM at a time, no peering, not for production | **Basic**, **Standard**, **Premium** (session recording, no public IP) | "record the session", "private-only" |
| **[[GitHub Advanced Security\|GitHub]]** | Dependabot alerts. On **public** repositories also secret and code scanning | **Team**: private branch rules, and the right to buy the security add-ons. **Enterprise**: SAML, managed users | "private repository", "SAML" |
| **AKS** ([[Container and Kubernetes Security]]) | Cluster management, best effort. For test clusters | **Standard**: uptime guarantee. **Premium**: also 2 years of support for one version | "production", "SLA", "long-term support" |
| **[[Azure App Service]]** | Small test site. No own domain, no private network | **Basic** and up: own domain, VNet integration, private endpoint. **Standard**: autoscale, slots. **Isolated**: your own network | "custom domain", "private endpoint", "autoscale" |
| **IoT Hub** ([[IoT Device Authentication and Transport Security]]) | All Standard features, very few messages. **Can't be upgraded** | **Basic**: device to cloud only. **Standard**: messages to devices, device twins, IoT Edge | "send commands to the device", "IoT Edge" |
| **[[Threat Intelligence\|Defender threat intelligence in Sentinel]]** | Public indicators, matching rule | Microsoft's own indicators | "premium indicators" |
| **[[Microsoft Entra Agent ID\|Agent ID]]** | An identity for each AI agent | **Agent 365**: Conditional Access and governance for agents | "control", "govern agents" |
| **[[Purview Compliance Manager]]** | Basic assessments | Premium templates. Three are included in E5 | "premium template" |
| **[[Azure Arc]]** | Connect and list servers | Machine configuration, Defender for Servers, updates | "audit settings inside the server" |
| **[[Azure Update Manager]]** | Azure VMs | Servers outside Azure. Included with Defender for Servers **P2** | "on-premises", "AWS" |
| **[[External Identities (B2B and B2C)\|External ID]]** | First 50,000 active users each month | More users, each month | |

---

## 2. No Free Version: Basic vs. Premium

| Service | **Lower version** | **Top version adds** | Words that mean "top version" |
| --- | --- | --- | --- |
| **[[Azure Firewall]]** | **Basic**: threat alerts only. **Standard**: alert and deny, web categories, DNS proxy | **Premium**: TLS inspection, IDPS, full URL filtering | "inspect encrypted traffic", "intrusion" |
| **[[Front Door and Application Gateway\|Front Door]]** | **Standard**: your own WAF rules | **Premium**: managed WAF rules, bot protection, private origin | "OWASP", "bots", "no public IP on the backend" |
| **Application Gateway** | **Standard_v2**: no WAF | **WAF_v2** | "SQL injection" |
| **[[Key Vault]]** | **Standard**: software keys | **Premium**: keys in shared hardware. **Managed HSM**: hardware only for you | "HSM" → Premium. "single-tenant" → Managed HSM |
| **Container Registry** ([[ACR Tasks]]) | **Basic**, **Standard**: no private endpoint | **Premium**: private endpoint | "private registry access" |
| **[[Azure Service Bus]]** | **Basic**, **Standard** | **Premium**: private endpoint, your own key | "private endpoint", "customer-managed key" |
| **[[Azure Event Hubs]]** | **Basic**, **Standard**: keeps data up to 7 days | **Premium**: up to 90 days, your own key | "customer-managed key" |
| **[[API Management and Security\|API Management]]** | **Standard v2**: reaches private backends | **Classic Premium**: several regions, gateway on your site | "multi-region", "self-hosted gateway" |
| **[[Azure Functions]]** | **Consumption**: pay per run | **Premium**: always warm | "no cold start" |
| **[[Azure Virtual WAN]]** | **Basic**: site-to-site VPN only | **Standard**: ExpressRoute, user VPN, firewall in the hub | "secured hub" |
| **[[Cloud Workload Protection (CWPP)\|Defender for Servers]]** | **P1**: EDR | **P2**: JIT, file integrity monitoring, agentless scanning | "JIT", "file changes" |
| **[[Microsoft Sentinel]]** | **Data lake**: cheap, long storage, no live detection | **Analytics**: live detection | "detect", "alert" |

---

## 3. Microsoft 365: E3 vs. E5

Nothing here is free. **E3 is the lower plan, E5 the higher one.**

| Service | **E3** | **E5 adds** |
| --- | --- | --- |
| **Purview labels** ([[Sensitivity Labels]]) | Users label **by hand** | Labels applied **automatically** |
| **[[Purview Data Loss Prevention\|Purview DLP]]** | Email, SharePoint, OneDrive | **Teams chat, USB, print** |
| **[[Purview Audit]]** | **180 days** | **1 year**. 10 years is another add-on |
| **[[eDiscovery]]** | Search, hold, export | Review sets, analytics |
| **[[Insider Risk Management]]** | ❌ | ✅ |
| **[[Microsoft Purview Message Encryption\|Message encryption]]** | Encrypt | **Revoke** and **expiry date** |
| **[[Microsoft 365 Customer Key\|Customer Key]], [[Double Key Encryption (DKE)\|DKE]]** | ❌ | ✅ |
| **[[Microsoft Defender for Endpoint\|Defender for Endpoint]]** | **P1**: prevent | **P2**: EDR, hunting, automatic investigation |
| **[[Microsoft Defender for Office 365\|Defender for Office 365]]** | **P1**: Safe Links, Safe Attachments | **P2**: investigation, phishing practice |
| **[[Microsoft Defender for Identity\|Defender for Identity]], [[SaaS Application Discovery and Control\|Defender for Cloud Apps]]** | ❌ | ✅ |

**Purview is two things.** The **Azure data catalog** has a free version. **Labels, DLP and audit** come with E3 or E5.

---

## 4. Always Free, and the Paid Neighbour

| Free | Paid neighbour | Pay when you need |
| --- | --- | --- |
| **[[Network Security Group\|NSG]]** | [[Azure Firewall]] | Website names, threat intelligence ([[NSG vs Azure Firewall]]) |
| **Service endpoint** | [[Private Link\|Private endpoint]] | A private address, or access from on-premises |
| **Security defaults** | [[Conditional Access]] (P1) | Exceptions and conditions |
| **Automation rule** | Playbook | Action in another system ([[Playbooks and Automation Rules]]) |
| **Microsoft-managed key** | Your own key in Key Vault | Control to rotate or revoke it |
| **[[Managed Identities\|Managed identity]]** | — | |
| **[[Azure Policy]]**, Azure RBAC, [[Azure Resource Graph]] | — | Policy **inside** servers on Arc is paid |
| **Resource lock**, **immutable vault** | — | You still pay for storage ([[Immutable Vault vs Resource Lock]]) |
| **Azure Lighthouse** | — | |

---

## Test Yourself

| Question | Answer |
| --- | --- |
| Free Defender for Cloud: does it raise an alert during an attack? | **No.** Alerts need a paid workload plan |
| Lowest cost: block known-bad addresses at the firewall | **Firewall Standard**. Basic only alerts |
| Lowest cost: managed OWASP rules at a global entrance | **Front Door Premium** |
| MFA for everyone, no licence budget, no exceptions | **Security defaults** |
| MFA only when the sign-in looks risky | **Entra ID P2** |
| Labels must be applied without the user | **E5** |
| Service Bus must be reachable by private endpoint only | **Service Bus Premium** |
| Key in a hardware module, sharing it is fine, lowest cost | **Key Vault Premium** |
| Test IoT Hub is on Free and goes to production. What now? | Create a **new hub**. Free can't be upgraded |

## Related Services

- [[Licenses and Tiers]] · [[Microsoft 365 Licensing]] · [[Services and Cost]]
- [[Defender Cheat Sheet]] · [[Architecture Decisions]] · [[MCQ Practice]] · [[Exam Objectives]]

## References

Checked on 2027-01-01. The other rows come from the linked notes.

- [Microsoft Purview free version](https://learn.microsoft.com/en-us/purview/free-version)
- [Cloud security posture management plans](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management)
- [Azure Firewall features by SKU](https://learn.microsoft.com/en-us/azure/firewall/features-by-sku)
- [AKS pricing tiers](https://learn.microsoft.com/en-us/azure/aks/free-standard-pricing-tiers)
- [App Service plans](https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans) · [App Service limits](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits)
- [Choose the right IoT Hub tier](https://learn.microsoft.com/en-us/azure/iot-hub/iot-hub-scaling)
- [API Management features by tier](https://learn.microsoft.com/en-us/azure/api-management/api-management-features)
