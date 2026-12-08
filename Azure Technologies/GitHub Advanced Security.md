---
tags:
  - sc100
type: service
domain:
  - devsecops
  - application-security
status: needs-verification
aliases:
  - GHAS
  - GitHub Secret Protection
  - GitHub Code Security
  - GHAzDO
  - GitHub Advanced Security for Azure DevOps
---

# GitHub Advanced Security

> [!IMPORTANT]
> - **GHAS puts security checks inside the developer's normal workflow**: in the repo, in pull requests, at push time.
> - **Three questions it answers:** Did someone commit a **secret**? (Secret Protection) · Is **our code** vulnerable? (code scanning) · Are the **packages we use** vulnerable? (Dependabot and dependency review)
> - **Now sold as two products:** **GitHub Secret Protection** and **GitHub Code Security**. The same features exist for **Azure Repos** as **GHAzDO**.

## Purpose

GitHub's application security suite that finds and fixes vulnerabilities, insecure dependencies and leaked secrets directly in development workflows, with Copilot-powered triage and fixes.

---

## In plain words

- Developers make three common security mistakes: they **paste passwords or keys into code**, they **write code with flaws** (like SQL injection), and they **use open-source packages with known holes**.
- GHAS catches all three **where the developer already works**: it blocks the push, comments on the pull request, or opens a fix PR, instead of waiting for a pen test months later. That's **shift left**.
- MCRA lists it as the Microsoft capability for **secure development and the software supply chain**, mapped to the **Development Security** discipline and the **Application security / DevSecOps** role.

---

## Memory Hooks

| If the question says… | Think |
| --- | --- |
| "**Prevent** secrets being pushed / committed" | **Push protection** (Secret Protection) |
| "Find secrets **already** in the repo or its history" | **Secret scanning** alerts |
| "Find vulnerabilities in **our own code**", "SAST", "CodeQL" | **Code scanning** (Code Security) |
| "Automatically suggest a fix for a code vulnerability" | **Copilot Autofix** |
| "Vulnerable **open-source package**", "known CVE in a dependency" | **Dependabot alerts** (SCA) |
| "Automatically open a PR to upgrade the vulnerable package" | **Dependabot security updates** |
| "Block a PR that **adds** a vulnerable dependency" | **Dependency review** |
| "Org-wide view of security risk across repos" | **Security overview** |
| "Same features for **Azure Repos**" | **GHAzDO** |
| "Show DevOps findings with cloud posture in one place" | [[Microsoft Defender for Cloud\|Defender for Cloud]] DevOps security ([[DevOps Security]]) |

---

## Features

### GitHub Secret Protection

| Feature | What it does |
| --- | --- |
| **Secret scanning** | Detects hard-coded credentials (keys, tokens, passwords) in the repo and its **history**, and raises alerts |
| **Push protection** | **Blocks the push** when it contains a secret, so the secret never lands. A bypass is logged and alerts |
| **Delegated bypass** | Choose who can bypass push protection; others must **request approval** |
| **Delegated alert dismissal** | Choose who may close secret alerts |
| **Custom patterns** | Detect your own organization-specific secret formats |
| **AI-detected secrets** (Copilot secret scanning) | Finds **unstructured secrets** such as passwords that don't follow a provider pattern |
| **Validity checks** | Checks whether a detected secret is still **active**, to prioritize |
| **Security overview** and **security campaigns** | Org-wide risk view; reduce existing security debt at scale |

### GitHub Code Security

| Feature | What it does |
| --- | --- |
| **Code scanning** | **SAST**: finds vulnerabilities and coding errors in new or changed code using **CodeQL** or **third-party tools (SARIF upload)** |
| **CodeQL CLI** | Run CodeQL locally or in other CI systems and upload the results |
| **Copilot Autofix** | Generates a fix for a code-scanning alert |
| **AI Scan** | AI-based scanning for languages CodeQL doesn't cover, during PR review |
| **Dependency review** | Shows what a PR changes in dependencies and **blocks vulnerable additions before merge** |
| **Custom auto-triage rules for Dependabot** | Auto-dismiss or snooze low-value Dependabot alerts |
| **Security overview** and **security campaigns** | Same as above |

### Free on every plan (no GHAS purchase)

| Feature | What it does |
| --- | --- |
| **Dependency graph** | What the repo depends on, and what depends on it |
| **SBOM export** | Export the dependency graph as an **SPDX** software bill of materials |
| **Dependabot alerts** | Alerts on dependencies with **known vulnerabilities** (GitHub Advisory Database) — this is **SCA** |
| **Dependabot security updates** | Opens PRs that upgrade vulnerable dependencies |
| **Dependabot version updates** | Keeps dependencies current even without a vulnerability |
| **Repository security advisories**, security policy | Privately fix and then publish a vulnerability in your project |
| **Rulesets**, **artifact attestations** | Branch and tag protection; signed build provenance (supply chain) |
| **Push protection for users** | Every user is blocked by default from pushing secrets to **public** repos |

- **Public repos** get code scanning, secret scanning, push protection and Copilot Autofix **free by default**.
- **Private repos** need GHAS products, which require a **GitHub Team or Enterprise** plan.

### GitHub Advanced Security for Azure DevOps (GHAzDO)

| Option | Includes |
| --- | --- |
| **Bundled GHAzDO** | Push protection, repository secret scanning, **dependency scanning**, code scanning (CodeQL) |
| **GitHub Secret Protection for Azure DevOps** | Push protection, secret scanning alerts, security overview |
| **GitHub Code Security for Azure DevOps** | Dependency alerts, CodeQL scanning, **third-party tool findings**, security overview |

- **Azure Repos (Git) on Azure DevOps Services only.**
- Billed per **active committer**, per product; enablement estimates the committer count first.
- PR status checks: `AdvancedSecurity/AllHighAndCritical`, `AdvancedSecurity/NewHighAndCritical`.
- Copilot Autofix for Azure DevOps is in **preview**.

---

## Where it sits

| Lifecycle phase ([[Full Lifecycle Application Security Strategy\|DevSecOps]]) | GHAS feature |
| --- | --- |
| Develop / commit | **Push protection**, Copilot secret scanning |
| Pull request | **Code scanning**, **dependency review**, Copilot Autofix |
| Build | CodeQL, SBOM, artifact attestations |
| Operate (existing code) | Secret scanning alerts, Dependabot alerts and security updates, security campaigns |
| Org-wide governance | Security overview, security configurations, rulesets |

MCRA's four things to secure in DevSecOps: **design** (threat model) · **code** (← code scanning, Dependabot) · **CI/CD pipeline** (← rulesets, attestations, secret protection) · **operations**. GHAS covers the code and pipeline parts.

---

## Why Architects Choose It

- **Shift left:** finds issues at commit or PR time, when fixing is cheapest ([[Shift left (WAF)]]).
- **Native to the developer workflow:** low friction means developers actually use it, which fits MCRA's "productivity always wins" law.
- Covers the **software supply chain** (dependencies, SBOM, attestations), a named Zero Trust assumption to remove ("the software we use is secure").
- **Same engine on GitHub and Azure Repos** (GHAzDO), so one standard across both platforms.
- Findings flow into **Defender for Cloud DevOps security**, giving the cloud security team one view of code-to-cloud risk.

---

## When to Use

- Code is hosted on GitHub or Azure Repos and you need SAST, SCA and secret detection.
- Requirement to **block** credentials before they reach a repository.
- Requirement to track vulnerable open-source dependencies or produce an SBOM.
- Organization-wide visibility of code security debt.

---

## When NOT to Use

- **Storing** secrets → [[Key Vault]] (GHAS keeps secrets out of code; it doesn't store them).
- Detecting attacks on a running app → [[Azure Web Application Firewall|WAF]], [[Defender for APIs]], Defender for App Service.
- **DAST** or pen testing of a running app → [[Application Security Testing]].
- Scanning repos on **other platforms** (GitLab) → Defender for Cloud DevOps security connectors, not GHAS.
- Container image runtime protection → [[Container and Kubernetes Security|Defender for Containers]].

---

## Architecture

```mermaid
flowchart LR
    Dev["Developer"] -->|git push| PP{"Push protection"}
    PP -->|secret found| Block["Push blocked"]
    PP -->|clean| Repo["Repository<br/>GitHub or Azure Repos"]
    Repo --> PR["Pull request:<br/>code scanning · dependency review · Copilot Autofix"]
    Repo --> Ongoing["Secret scanning alerts ·<br/>Dependabot alerts and updates"]
    PR --> Merge["Merge"]
    Ongoing --> Overview["Security overview / campaigns"]
    Repo -->|connector| MDC["Defender for Cloud<br/>DevOps security"]
```

---

## Comparison

| Compare | Difference |
| --- | --- |
| Secret scanning vs. push protection | **Detects** secrets already committed vs. **prevents** them being pushed |
| Code scanning vs. Dependabot | Flaws in **your** code (SAST) vs. known flaws in **other people's** packages (SCA) |
| Dependabot alerts vs. dependency review | Vulnerable dependencies already in the repo vs. blocking new ones in a PR |
| GHAS vs. GHAzDO | Same features; GitHub-hosted vs. Azure Repos-hosted |
| GHAS vs. Defender for Cloud DevOps security | Scans and fixes inside the repo vs. aggregates findings across GitHub, Azure DevOps and GitLab with cloud posture and attack paths |
| Push protection vs. [[Key Vault]] | Keeps secrets out of code vs. stores them properly |
| GHAS vs. [[Microsoft Agent 365]] | Secures code and supply chain vs. governs AI agents |

---

## AZ-500 Review

Not covered by AZ-500. AZ-500's [[Key Vault]] knowledge pairs with push protection: Key Vault is where the secret should live, GHAS stops it going into code.

---

## What's New for SC-100

- Recommend the right **DevSecOps control** for a scenario: secret, own code, or dependency.
- Know the **2025 product split** (Secret Protection / Code Security) and GHAzDO for Azure Repos.
- Connect GHAS to **Defender for Cloud** for code-to-cloud visibility; MCRA places it under **Development Security**.

---

## Exam Tips

- Verb test: **prevent/block** a secret → push protection; **find** existing secrets → secret scanning.
- "Vulnerable package version" → Dependabot (SCA), not code scanning.
- "Code in Azure Repos needs CodeQL" → **GHAzDO**, not a custom pipeline task.
- "Fix suggestions for code vulnerabilities" → **Copilot Autofix**.
- "Inventory of components / SBOM" → dependency graph **SBOM export**.

---

## Common Exam Confusion

- **SAST vs. SCA:** code scanning reads your code; Dependabot reads your dependency manifest.
- **Push protection vs. secret scanning:** gate vs. alarm.
- **GHAS vs. Defender for Cloud DevOps security:** GHAS finds and fixes in the repo; Defender for Cloud correlates across repos and clouds.

---

## Keywords

- GitHub Advanced Security, GHAS, GHAzDO
- GitHub Secret Protection, GitHub Code Security
- Secret scanning, push protection, delegated bypass, custom patterns, validity checks
- Code scanning, CodeQL, SARIF, Copilot Autofix
- Dependabot alerts, Dependabot security updates, dependency review, dependency graph, SBOM
- Security overview, security campaigns, active committers
- Secure development and software supply chain (MCRA)

---

## Related Services

- [[DevOps Security]]
- [[Full Lifecycle Application Security Strategy]]
- [[Application Security Testing]]
- [[Shift left (WAF)]]
- [[Microsoft Defender for Cloud]]
- [[Key Vault]]
- [[Threat Modeling]]
- [[MCRA Deck Cheat Sheet]]

---

## References

- [About GitHub Advanced Security](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security) — GitHub Docs
- [GitHub security features](https://docs.github.com/en/code-security/getting-started/github-security-features) — GitHub Docs
- [Configure GitHub Advanced Security for Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/repos/security/configure-github-advanced-security-features) — Microsoft Learn
- MCRA deck, June 2026 (aka.ms/MCRA): product families and capability slides

---

## Verification Flag

- **Dependency review on public repos:** GitHub's feature text says it's available for public repos by default, but the availability table marks it as Code Security-only. Re-check before relying on it.
- **Validity checks** and the exact current home of **non-provider patterns** were not on the pages fetched on 2026-12-08; confirm they're still part of Secret Protection.
- GHAzDO **per-committer pricing** amounts weren't checked.
