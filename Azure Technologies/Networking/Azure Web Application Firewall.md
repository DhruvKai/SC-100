---
tags:
  - sc100
type: service
domain:
  - infrastructure
  - apps-data
aliases:
  - Azure WAF
  - Web Application Firewall
  - WAF policy
---

# Azure Web Application Firewall

> [!IMPORTANT]
> - **WAF reads the web request and blocks attacks hidden inside it**, such as SQL injection and cross-site scripting.
> - It isn't a separate box. It's a policy attached to **Front Door** (global) or **Application Gateway** (regional).
> - **Detection** = log only. **Prevention** = log and block.
> - **Exam trap:** **Detection mode blocks nothing.** Managed rules on Front Door need the **Premium** tier.

## Purpose

A centralized **Layer 7 (HTTP/S)** filter that protects web apps from common exploits (SQL injection, XSS, OWASP Top 10) and bots. It's deployed as a **policy attached to a reverse proxy**, not as a standalone appliance.

---

## Why Architects Choose It

- **Patch once at the edge**: a WAF rule mitigates a known web vulnerability for every app behind it, instead of fixing each app's code.
- **Managed rule sets** maintained by Microsoft (OWASP-based), plus bot protection and custom rules.
- The architecture choice is **where the policy attaches**. The WAF engine is the same; the placement differs (see [[Front Door and Application Gateway]]).
- Logs go to Log Analytics / [[Microsoft Sentinel]], so it's part of the SOC.
- Not to be confused with the **Well-Architected Framework** ([[Azure Well-Architected Framework (WAF)]]): same acronym, unrelated.

---

## Where It Runs

| Host | Scope | Notes |
| --- | --- | --- |
| **Azure Front Door** (Standard/Premium, classic) | Global edge | **Standard = custom rules only** (incl. geo-filtering, rate limiting). **Premium** adds managed rule sets, bot protection and Private Link to origin |
| **Application Gateway** (v2) | Regional, in VNet | Policy at **global / per-site (listener) / per-URI (path)** scope |
| Application Gateway for Containers | Regional, AKS ingress | Kubernetes-native |
| Azure CDN from Microsoft | Edge | WAF here is **preview** |

---

## Key Concepts

| Concept | Detail |
| --- | --- |
| **Detection vs. Prevention mode** | Log only vs. log **and block**. Start in Detection to tune false positives. |
| Managed rule sets | Default Rule Set (DRS 2.2 recommended) / OWASP Core Rule Set (CRS 3.2, legacy) — see [[#DRS vs. CRS: Which Managed Rule Set\|DRS vs. CRS]] |
| Anomaly scoring | Matches add to a score. Block when it crosses the threshold (DRS 2.x / CRS 3.x) |
| **Custom rules** | IP allow/deny, **geo-filtering**, **rate limiting**, header/URI match. Evaluated **before** DRS / CRS. |
| Bot protection | Bot Manager rule set (good/bad/unknown bots) |
| HTTP DDoS rule set | Managed rules that learn normal traffic and block **L7 floods**. Evaluated **before** custom rules |
| Exclusions | Skip inspection of specific request attributes to fix false positives |
| Actions | Allow, Block, Log, Redirect, JS challenge |

---

## Rule Set Cheat Sheet: Managed vs. Custom vs. Bot Protection

> [!TIP]
> **How** they attack → **managed** rules. **Who, where or how often** → **custom** rules. **Robots** → **bot protection**.

> **In plain English:** there are **three** main kinds of WAF rules.
> - **Managed rule set** (DRS / CRS) = Microsoft's ready-made list of **known attack patterns**. These are the **injection / OWASP** attacks.
> - **Custom rules** = **your own** if-this-then-that rules about **who** is asking (IP, country, how often, which header).
> - **Bot protection rule set** (Bot Manager) = Microsoft's list of **good, bad and unknown bots**.

### The one rule that fixes most mistakes

```
Is the threat a known ATTACK TECHNIQUE inside the request (an injection, a protocol trick, an exploit)?
   → MANAGED rule set. Always. Even if it sounds exotic (request smuggling, Log4j, web shells).

Is it about WHO / WHERE / HOW OFTEN (IP, country, rate, a specific header or URL you choose)?
   → CUSTOM rule.

Is it about BOTS / crawlers / scrapers / known-malicious IPs?
   → BOT PROTECTION (Bot Manager) rule set.
```

You never need a custom rule to get OWASP protection. Microsoft already wrote and maintains those rules. **"Custom" is only for things specific to *your* business.**

### Threat → rule set

| Threat in the question | Rule set | Managed rule group (DRS 2.x) |
| --- | --- | --- |
| **SQL injection** | **Managed** | SQLI (+ MS-ThreatIntel-SQLI) |
| **Cross-site scripting (XSS)** | **Managed** | XSS (+ MS-ThreatIntel-XSS) |
| **HTTP request smuggling**, response splitting, **header injection**, LDAP injection | **Managed** | **PROTOCOL-ATTACK** |
| Malformed requests, bad Content-Length/Host header, encoding abuse | **Managed** | PROTOCOL-ENFORCEMENT |
| **Command injection / remote code execution** (Unix, Windows, PowerShell, Shellshock) | **Managed** | RCE |
| **Local file inclusion / path traversal** | **Managed** | LFI |
| **Remote file inclusion** | **Managed** | RFI |
| **PHP / Node.js / Java** injection, deserialization, **Log4j** | **Managed** | PHP / NodeJS / JAVA |
| **Session fixation** | **Managed** | SESSION-FIXATION |
| **Web shells**, specific **CVE** exploits | **Managed** | MS-ThreatIntel-WebShells / -CVEs |
| "**OWASP Top 10**" / "**common web vulnerabilities**" / "**broad** protection" | **Managed** | All of the above |
| **Bad bots**, scrapers, known-malicious IP reputation | **Bot protection** | Bot Manager: BadBots / GoodBots / UnknownBots |
| Allow search-engine crawlers but block bad bots | **Bot protection** | GoodBots allowed, BadBots blocked |
| Block / allow **specific IP addresses** or ranges | **Custom** | IPMatch on RemoteAddr |
| Block **countries / regions** (geo-filtering) | **Custom** | Geomatch |
| **Rate limiting** / throttle a client / L7 flood from one IP | **Custom** | Rate-limit rule |
| L7 (HTTP) flood, thresholds **learned automatically** | **HTTP DDoS rule set** | Managed, separate from DRS / CRS |
| Block a specific **User-Agent**, header, cookie, URI or query-string value | **Custom** | String match |
| Restrict an admin path (e.g. `/admin`) to the corporate IP | **Custom** | URI + IPMatch |

### How they work together

- **Custom rules run before DRS / CRS.** They're evaluated by priority (1–100, lower first). An Allow or Block match **stops** evaluation, so DRS / CRS is never checked.
- One exception: the **HTTP DDoS rule set**, if enabled, runs **before** custom rules. A custom Allow rule doesn't bypass it.
- Then the **managed rule set** runs with **anomaly scoring**: Critical = 5, Error = 4, Warning = 3, Notice = 2. Block at a score of **5 or more** (Prevention mode). One Critical match is enough.
- **Bot protection** runs alongside one managed OWASP rule set.
- **Detection** mode = log only. **Prevention** mode = block.
- False positive from a managed rule → **exclusion** or **disable that one rule**. Don't switch to a custom rule set.

### Versions and hosts

| | Application Gateway (WAF_v2) | Front Door |
| --- | --- | --- |
| Managed rule set | **DRS 2.2** (recommended), DRS 2.1. CRS 3.2 = **legacy** | DRS 2.2 / 2.1 / 2.0 (DRS 2.x = **Premium only**). **No CRS** |
| Bot protection | Bot Manager 1.0 / 1.1 | Bot Manager 1.0 / 1.1 (Premium) |
| HTTP DDoS rule set | 1.0 | 1.0 (Premium) |
| Custom rules | ✅ up to 100 | ✅ |

### Trap answers

| Wrong instinct | Why it's wrong |
| --- | --- |
| "XSS or request smuggling is specific, so it needs a **custom** rule" | Both are **in the managed set** (XSS group, PROTOCOL-ATTACK group) |
| "Enable **bot protection** for SQL injection" | Bot rules are IP reputation for bots, not payload inspection |
| "Write a **managed** rule to block a country" | You can't write managed rules. Geo = **custom** |
| "Use the managed rule set for rate limiting" | Rate limiting = **custom** |
| "**Azure Firewall** IDPS for SQL injection on a web app" | Web payload attacks = **WAF** managed rules |
| "We need OWASP coverage, so pick **CRS** over DRS" | DRS is **built on** OWASP CRS and adds Microsoft's rules |
| "Use **CRS** on Front Door" | Front Door only offers **DRS** (Premium) |

---

## DRS vs. CRS: Which Managed Rule Set

> [!TIP]
> **DRS = Default = your default choice.** CRS = the older community list. New policy → **DRS 2.2**, on either host.

> **In plain English:** both are ready-made lists of attack patterns, and you pick **one** per policy.
> - **CRS (Core Rule Set)** = the open-source **OWASP** list, as packaged for Azure. **Application Gateway only**, now **legacy**.
> - **DRS (Default Rule Set)** = **Microsoft's** list. It starts from the OWASP CRS and adds rules from **Microsoft Threat Intelligence**. Choosing DRS doesn't lose OWASP coverage.

| | DRS 2.x | CRS 3.x |
| --- | --- | --- |
| Written by | Microsoft, **built on** OWASP CRS (DRS 2.2 = CRS 3.3.4, DRS 2.1 = CRS 3.3.2) | OWASP community |
| Extra rules | **MS-ThreatIntel** groups: WebShells, AppSec, SQLI, CVEs (2.2 adds XSS) | No MS-ThreatIntel groups |
| False positives | **Fewer** (Microsoft tunes the rules) | More tuning needed |
| Application Gateway | ✅ 2.2, 2.1 | ✅ 3.2 (3.1 / 3.0 being retired) |
| Front Door | ✅ **Premium** | ❌ |
| Scoring | Anomaly score, block at 5 | Anomaly score, block at 5 |
| Status | **Current** | **Legacy**, replaced by DRS |

### When to use what

| Situation | Use |
| --- | --- |
| **New** WAF policy, Application Gateway or Front Door Premium | **DRS 2.2** |
| Requirement says "OWASP Top 10" or "OWASP rules" | **DRS 2.2** (it contains them) |
| Requirement says Microsoft **threat intelligence** signatures, or **web shells** | **DRS 2.x** |
| Fewest false positives | **DRS 2.2** |
| **Front Door**, any managed rules | **DRS** (CRS isn't offered). Needs **Premium** |
| Front Door **Standard** | Neither. **Custom rules only** |
| Existing Application Gateway policy on **CRS 3.2**, already tuned | Still supported. **Plan the move to DRS 2.2**, don't start new policies here |
| Existing policy on **CRS 3.1 / 3.0** | **Upgrade now**: support ends **February 26, 2027** |
| Existing policy on **CRS 2.2.9** | Already **unsupported**. Upgrade |

There's no scenario where Microsoft recommends CRS for a new policy. The only reason to be on it is that you already are.

### Version support

Microsoft supports the **latest three** versions per host. When a new one ships, the oldest gets 12 months for existing policies, and new policies can't use it.

| Host | Current (N) | N-1 | N-2 | On the way out |
| --- | --- | --- | --- | --- |
| Application Gateway | DRS 2.2 | DRS 2.1 | **CRS 3.2** | CRS 3.1 / 3.0: no new policies since June 1, 2026, support ends February 26, 2027 |
| Front Door | DRS 2.2 | DRS 2.1 | **DRS 2.0** | DRS 1.x: no new policies since June 1, 2026, support ends March 26, 2027 |

CRS 3.2 and DRS 2.0 have no fixed end date. Support ends one year after the first DRS version newer than 2.2 is released.

### Paranoia level (PL)

How suspicious the rules are. Higher = catches more, but more false positives.

- **DRS 2.2**: **PL1** by default. PL2 rules are there but **disabled**, so turn them on for high-security apps.
- **DRS 2.1 and CRS 3.2**: PL2 rules are **active**.
- PL3 and PL4 aren't supported in Azure WAF.
- So moving to DRS 2.2 reduces noise, but it also **switches off PL2 rules** you may rely on. Review them.

### Moving from CRS to DRS

1. Test on a **copy** of the policy or in a test environment.
2. Assign DRS 2.2. The **portal resets** rule overrides and per-rule exclusions to defaults. Custom rules and policy settings stay.
3. To **keep** overrides and exclusions, use PowerShell, CLI, REST API or a template instead.
4. Watch the new rules in **log** first, tune, then block.

---

## When to Use

- Internet-facing web apps/APIs that need OWASP Top 10 protection.
- Central virtual patching of known web vulnerabilities.
- Geo-blocking, rate limiting and bot mitigation at L7.
- In front of App Service, AKS ingress or VM web tiers.

## When NOT to Use

- L3/L4 volumetric attacks → [[DDoS Protection]].
- Network/egress filtering, FQDN rules, non-HTTP traffic → [[Azure Firewall]].
- API-contract concerns (authN, throttling per subscription key, versioning) → API Management ([[API Management and Security]]). Layer both.
- Subnet micro-segmentation → [[Network Security Group]].

---

## Architecture

```mermaid
flowchart LR
    U["Users"] --> FD["Front Door + WAF policy<br/>(global edge)"]
    FD --> AGW["Application Gateway + WAF policy<br/>(regional VNet)"]
    AGW --> APIM["API Management<br/>(optional, API layer)"]
    APIM --> App["App Service / AKS / VMs"]
    FD -.->|logs| LA["Log Analytics / Sentinel"]
    AGW -.->|logs| LA
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| Azure WAF vs. [[Azure Firewall]] | L7 HTTP payload inspection for inbound web traffic vs. L3–L7 network firewall (east-west, egress, FQDN, threat intel, IDPS in Premium) |
| WAF on Front Door vs. on Application Gateway | Global edge, blocks attacks before they reach a region vs. regional/VNet, private backends, per-URI policy |
| Azure WAF vs. [[DDoS Protection]] | Application-layer exploits vs. network-layer volumetric floods (L7 DDoS can be mitigated by WAF rate limiting) |
| Azure WAF vs. API Management | Exploit payloads vs. API governance. Complementary. |
| Detection vs. Prevention mode | Log vs. block |
| DRS vs. CRS | Microsoft's current rule set (OWASP + threat intelligence, both hosts) vs. legacy OWASP rule set (Application Gateway only) |
| Azure WAF vs. [[Azure Well-Architected Framework (WAF)\|Well-Architected Framework]] | Security service vs. architecture review framework |

---

## AZ-500 Overlap

AZ-500 covers creating WAF policies, modes, managed/custom rules and associating them with App Gateway or Front Door.

## What's New in SC-100

- Choose **placement** (edge vs. regional vs. layered) as a design decision.
- Position WAF within layered network security ([[Network Security Architecture]]) and [[Zero Trust]] application protection.
- Evaluate web workload security requirements: WAF + DDoS + Private Link to origin + APIM.

---

## Exam Tips

- "SQL injection / XSS / OWASP Top 10" → WAF.
- Which **rule set**? Attack technique (SQLi, XSS, **request smuggling**, RCE, LFI) → **managed**. IP / country / rate / header → **custom**. Bots → **bot protection**.
- "Block traffic from specific countries at the edge" → WAF custom rule (geo-match) on Front Door.
- "Global app, stop attacks before they reach Azure regions" → WAF on **Front Door**.
- "Private backend in a VNet, per-path policy" → WAF on **Application Gateway**.
- "Test rules without blocking users" → **Detection mode**.
- "Which managed rule set for a new policy?" → **DRS** (latest). CRS = legacy, Application Gateway only.

## Common Exam Confusion

- **WAF vs. Azure Firewall**: payload vs. network.
- **WAF (firewall) vs. WAF (Well-Architected)**: read the context.
- **Front Door Standard vs. Premium**: managed rule sets and bot protection need **Premium**. Custom rules, geo-filtering and rate limiting work on **both**.

---

## Keywords

- Web Application Firewall, WAF policy
- OWASP Top 10, SQL injection, cross-site scripting
- Default Rule Set (DRS), Core Rule Set (CRS), anomaly scoring, paranoia level
- Microsoft Threat Intelligence rules (MS-ThreatIntel)
- HTTP DDoS rule set
- Detection mode vs. Prevention mode
- Custom rules: geo-filter, rate limit, IP restriction
- Bot Manager rule set
- Front Door Premium, Application Gateway v2, per-site/per-URI policy

---

## Related Services

- [[Front Door and Application Gateway]]
- [[Network Security Architecture]]
- [[Azure Firewall]]
- [[DDoS Protection]]
- [[API Management and Security]]
- [[Securing IaaS and PaaS Services]]
- [[Microsoft Sentinel]]
- [[Zero Trust]]
- [[Threat Modeling]]
- [[Azure Well-Architected Framework (WAF)]]

---

## References

- [Introduction to Azure Web Application Firewall](https://learn.microsoft.com/en-us/azure/web-application-firewall/overview) — Microsoft Learn
- [WAF on Application Gateway](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/ag-overview) — Microsoft Learn
- [WAF on Azure Front Door](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/afds-overview) — Microsoft Learn
- [App Gateway DRS/CRS rule groups and rules](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-crs-rulegroups-rules) — Microsoft Learn
- [Front Door DRS rule groups](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-drs) — Microsoft Learn
- [Managed rule set support policy](https://learn.microsoft.com/en-us/azure/web-application-firewall/ruleset-support-policy) — Microsoft Learn
- [Upgrade CRS or DRS version (Application Gateway)](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/upgrade-ruleset-version) — Microsoft Learn
- [HTTP DDoS rule set (Front Door)](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/http-ddos-ruleset) — Microsoft Learn
- [Custom rules for App Gateway WAF v2](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview) — Microsoft Learn
