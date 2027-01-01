---
tags:
  - sc100
type: service
domain:
  - devsecops
  - application-security
aliases:
  - GHAS
  - GitHub security
  - GitHub plans
  - GitHub Secret Protection
  - GitHub Code Security
  - Branch protection
  - Branch immutability
  - Immutable releases
  - GHAzDO
  - Dependabot
  - Dependabot alerts
  - GitHub Advanced Security for Azure DevOps
---

# GitHub Security (Branch Protection, Advanced Security and Plans)

> [!IMPORTANT]
> - **Three leaks to stop:** a **secret** in the code → **push protection**. A flaw in **our** code → **code scanning**. A flaw in **someone else's** package (NuGet, pip, npm) → **Dependabot alerts**.
> - **Protect the branch** → **branch protection rule or ruleset**: pull request, review, passing checks, no force push, no deletion.
> - **Protect the finished release** → **immutable release**: the files and the tag can't change after publishing.
> - **Plans:** security add-ons need **Team or Enterprise**. SAML sign-in, managed users and audit log streaming need **Enterprise**.
> - **Exam trap:** branch rules **skip admins by default**. "Nobody can bypass, including admins" needs the **no bypass** setting too.

## Purpose

Everything GitHub offers to keep code, secrets, packages, pipelines and releases safe, and which plan you need for it.

---

## The Whole Picture

Follow the code from left to right. Each step has its own guard.

```mermaid
flowchart LR
    A["Developer<br/>signs in"] --> B["Pushes code"]
    B --> C["Pull request"]
    C --> D["Main branch"]
    D --> E["Build and deploy"]
    E --> F["Release"]
```

| Step | What can go wrong | Guard |
| --- | --- | --- |
| **Sign in** | Stolen or personal account | SAML single sign-on, **Enterprise Managed Users**, 2FA |
| **Push** | A password goes into the code | **Push protection** |
| **Pull request** | Bad code or a bad package gets in | **Code scanning**, **dependency review**, **code owner** review |
| **Main branch** | Someone skips review or rewrites history | **Branch protection / ruleset** |
| **Build and deploy** | Stolen cloud secret, unsafe action, no approval | **OIDC**, pinned actions, **environments** with reviewers |
| **Release** | Files swapped after publishing | **Immutable releases**, **artifact attestations** |
| **Everything after** | New flaws in old code | **Dependabot alerts**, **secret scanning** alerts |

---

## Protect the Branch

> [!TIP]
> Think of `main` as the **master copy**. A branch rule means: nobody writes on it directly, a second person checks, and nobody can tear out old pages.

"**Branch immutability**" isn't a GitHub product name. Match the words to one of these:

| The question wants… | Use |
| --- | --- |
| "Nobody can **rewrite or delete history** on main" | Branch protection or ruleset: **block force pushes** and **restrict deletions** |
| "Changes only after **review**" | **Require a pull request** with approvals |
| "The **right team** must approve this folder" | **CODEOWNERS** file + **Require review from code owners** |
| "Only merge when **tests and scans pass**" | **Require status checks** |
| "Prove **who** wrote each commit" | **Require signed commits** |
| "Branch must be **read-only**" | **Lock branch** |
| "**Admins** must follow the rules too" | **Do not allow bypassing the above settings** |
| "**Released files and tags** can never change" | **Immutable releases**. Not a branch setting |
| "Same rules on **many repositories**" | **Organization ruleset** |
| "Code is in **Azure Repos**" | **Branch policies** in Azure DevOps |

### Branch protection rule or ruleset?

| | **Branch protection rule** (older) | **Ruleset** (newer) |
| --- | --- | --- |
| **Covers** | Branches | Branches, **tags** and **pushes** |
| **How many apply** | **One** per branch | **Many**. They add up, and the **strictest** wins |
| **Scope** | One repository | One repository, or **many across the organization** (Team and Enterprise) |
| **Pause it** | Delete or edit it | Set to **Disabled** |
| **Who can see it** | Admins | Anyone who can read the repository |
| **Extra** | — | Commit message rules. **Push rulesets** block file paths, types and sizes in private and internal repositories |

They work **together**. If both exist, every rule applies.

**On by default in a branch protection rule:** no force pushes, no deletion. **Not** on by default: rules for admins.

### Order: protect the main branch

**Hook: aim → rules → no exceptions → switch on.**

1. Create a **ruleset** and target the **main** branch
2. Add the rules: pull request with approvals, code owner review, status checks, block force pushes, restrict deletions
3. Keep the **bypass list** empty, or very short
4. Set it to **Active**

### Order: publish an immutable release

**Hook: switch on → draft → attach → publish.**

1. Turn on **release immutability** (repository or organization). It covers **future** releases only
2. Create the release as a **draft**
3. **Attach** every file
4. **Publish**. Now the files and the tag are locked, and GitHub creates a signed **release attestation**

You can still edit the title and the notes. You can't swap a file or move the tag.

---

## Find and Fix Problems

### Which tool?

| If the question says… | Answer |
| --- | --- |
| "**Prevent** secrets being pushed" | **Push protection** |
| "Find secrets **already** in the repo or its history" | **Secret scanning** |
| "Find flaws in **our own code**", "SAST", "CodeQL" | **Code scanning** |
| "**Suggest a fix** for the code flaw" | **Copilot Autofix** |
| "Vulnerable **open-source package**", "SCA" | **Dependabot alerts** |
| "**Open a pull request** to upgrade the package" | **Dependabot security updates** |
| "Stop a pull request that **adds** a bad package" | **Dependency review** |
| "List of everything we use", "SBOM" | **Dependency graph**, export as SPDX |
| "Fix a large backlog of alerts" | **Security campaigns** |
| "One view of risk across all repos" | **Security overview** |
| "See code risk next to cloud risk" | [[Microsoft Defender for Cloud\|Defender for Cloud]] DevOps security ([[DevOps Security]]) |

### Dependabot and Third-Party Packages

> [!TIP]
> **Dependabot = the recall notice for your packages.** You didn't write the faulty part, but it's in your product. Dependabot tells you, and can send the replacement.

- Apps are built with packages other people wrote: **NuGet** for C#, **pip** for Python, **npm** for JavaScript.
- GitHub reads the files that list them and builds the **dependency graph**.
- It compares that list with the **GitHub Advisory Database** of known flaws. A match raises a **Dependabot alert**.
- The alert shows the file, how serious the flaw is, and the fixed version if there is one.

| Language | Package manager | File it reads |
| --- | --- | --- |
| **C# / .NET** | NuGet | `.csproj`, `packages.config` |
| **Python** | pip, Poetry | `requirements.txt`, `poetry.lock` |
| **JavaScript** | npm | `package.json`, `package-lock.json` |
| **Java** | Maven | `pom.xml` |
| **Go, Rust, PHP** | Go modules, Cargo, Composer | `go.mod`, `Cargo.lock`, `composer.lock` |

**Five names that sound alike:**

| Feature | What it does | Hook |
| --- | --- | --- |
| **Dependabot alerts** | Tells you a package you **already use** has a known flaw | **Tells** |
| **Dependabot security updates** | Opens a pull request to the lowest version that **fixes the flaw** | **Fixes** |
| **Dependabot version updates** | Opens pull requests to stay **up to date**, even with no flaw. Set up in `dependabot.yml` | **Refreshes** |
| **Dependency review** | Checks what a pull request **would add**. As a **required check**, it blocks the merge | **Blocks** |
| **Dependabot malware alerts** | Tells you a package is **malicious**, not only flawed | **Warns of poison** |

- **Alerts only tell you.** They don't fix anything and don't block a merge.
- It checks the **default branch** only, and skips archived repositories.
- It finds **known** flaws only. A flaw in **your own** C# or Python code → **code scanning (CodeQL)**.
- Alerts are on **every plan**. Dependency review on **private** repositories needs **GitHub Code Security**.
- Flaws in a **container image** → [[Container and Kubernetes Security|Defender for Containers]], not Dependabot.

### The two paid products

GitHub Advanced Security (GHAS) is now sold as two products.

| **GitHub Secret Protection** = no leaked passwords | **GitHub Code Security** = no weak code or packages |
| --- | --- |
| Secret scanning, including the full **history** | Code scanning with **CodeQL** or other tools (SARIF) |
| Push protection | Copilot Autofix |
| **Delegated bypass**: ask for approval to skip a block | AI Scan for languages CodeQL doesn't cover |
| Custom patterns for your own secret formats | Dependency review |
| AI-detected secrets, such as plain passwords | Custom auto-triage rules for Dependabot |
| Validity checks: is the secret still active? | Security campaigns, security overview |
| Security campaigns, security overview | |

**Push protection can be skipped.** Anyone with write access can give a reason and continue. It raises an alert. **Delegated bypass** closes that gap.

**A secret already leaked?** **Revoke it first** and make a new one. Deleting the line doesn't help, because it stays in the history.

---

## Protect the Pipeline (GitHub Actions)

| Risk | Control |
| --- | --- |
| Azure password stored in GitHub | **OIDC** with [[Workload Identity Federation]]: a short-lived token, no stored secret |
| A third-party action is changed by an attacker | **Pin it to a full commit SHA**, or use a **dependency lockfile** |
| The workflow can do too much | **Least privilege** for `GITHUB_TOKEN` |
| Code goes to production with no approval | **Environment** with **required reviewers** and **prevent self-review** |
| Someone edits the workflow file | **CODEOWNERS** on `.github/workflows` |
| Public code runs on your own build server | **Don't use self-hosted runners for public repositories** |
| "Was this file really built by our pipeline?" | **Artifact attestations** (signed proof of where it was built) |

**Branch rule or environment rule?** A branch rule controls what gets **into the code**. An environment rule controls what gets **into production**.

---

## GitHub Plans

> [!TIP]
> **Free = learn and share. Pro = one person. Team = a company team. Enterprise = company control.**

| | **Free** | **Pro** | **Team** | **Enterprise** |
| --- | --- | --- | --- | --- |
| **For** | People and organizations | One person | An organization | Large or regulated companies |
| **Private repos: branch protection, required reviewers, code owners** | ❌ (public only) | ✅ | ✅ | ✅ |
| **Rulesets across many repositories** | ❌ | ❌ | ✅ | ✅ |
| **Can buy Secret Protection and Code Security** | ❌ | ❌ | ✅ | ✅ |
| **Dependabot alerts, dependency graph, SBOM** | ✅ | ✅ | ✅ | ✅ |
| **Private repos: required reviewers before deployment** | ❌ | ❌ | ❌ | ✅ |
| **Private repos: artifact attestations** | ❌ | ❌ | ❌ | ✅ (Cloud) |
| **SAML single sign-on, SCIM** | ❌ | ❌ | ❌ | ✅ |
| **Internal repositories** | ❌ | ❌ | ❌ | ✅ |
| **Managed users, audit log streaming, IP allow list, data residency** | ❌ | ❌ | ❌ | ✅ (Cloud) |
| **Support** | Community | Email | Email | Enterprise |

**Public repositories** get code scanning, secret scanning and push protection **free on every plan**.

### Team or Enterprise?

| The question says… | Plan |
| --- | --- |
| "Branch protection on private repositories, lowest cost" | **Team** |
| "Secret scanning and CodeQL on private repositories, lowest cost" | **Team** + **Secret Protection** and **Code Security** |
| "Sign in with **Entra ID**", "SAML" | **Enterprise** |
| "Accounts created and removed from **our** directory", "no personal accounts" | **Enterprise Cloud** + **Enterprise Managed Users** |
| "**Conditional Access** must apply to GitHub" | **Enterprise Cloud** + managed users with **Entra ID OIDC** |
| "**Stream audit logs** to a SIEM" | **Enterprise Cloud** |
| "Only from our **IP addresses**" | **Enterprise Cloud** IP allow list |
| "Code must stay **in our own datacenter**" | **Enterprise Server** |
| "Store the data in a **chosen region**" | **Enterprise Cloud with data residency** (managed users required) |

> [!WARNING]
> **Enterprise doesn't include Advanced Security.** You still buy Secret Protection and Code Security on top.

### Enterprise choices

| Choice | Difference |
| --- | --- |
| **Enterprise Cloud vs. Enterprise Server** | GitHub hosts it vs. **you** host and patch it |
| **Personal accounts + SAML vs. Managed Users** | People link **their own** account vs. **the company** creates, controls and removes it. Managed users can't create public content |

---

## Code in Azure Repos

**GitHub Advanced Security for Azure DevOps (GHAzDO)** brings the same scanners to **Azure Repos**.

| Option | Includes |
| --- | --- |
| **Secret Protection for Azure DevOps** | Push protection, secret scanning, security overview |
| **Code Security for Azure DevOps** | Dependency alerts, CodeQL, third-party findings, security overview |
| **Bundle** | Both |

- **Azure Repos (Git) on Azure DevOps Services only.** Billed per active committer.
- Branch rules there are called **branch policies**.

---

## Why Architects Choose It

- Problems are fixed **before** they go live, when it's cheapest ([[Shift left (WAF)]]).
- Developers stay in the tool they already use.
- It covers the whole **software supply chain**: code, packages, builds and releases.
- Findings also show up in **Defender for Cloud**, so security has one view.

## When to Use

- Code is in GitHub or Azure Repos.
- Secrets must be blocked before they reach the repository.
- Nobody should change production code alone.
- You must prove a release wasn't changed.

## When NOT to Use

- **Storing** secrets → [[Key Vault]], or no secret at all with [[Managed Identities]].
- **Attacks on a running app** → [[Azure Web Application Firewall|WAF]], [[Defender for APIs]].
- **Testing a running app** (DAST) → [[Application Security Testing]].
- **GitLab** repositories → Defender for Cloud DevOps security connector.
- **Running containers** → [[Container and Kubernetes Security|Defender for Containers]].

---

## Exam Tips

- **Prevent** a secret → push protection. **Find** a secret → secret scanning.
- **Our** code → code scanning. **Their** package → Dependabot. The **language** (C#, Python) doesn't decide it. **Who wrote the code** does.
- **Force push** rewrites history. Blocking it is what keeps a branch's history safe.
- **Approvals alone aren't enough** if admins can bypass.
- **Immutable** in GitHub means **releases**: files and tag.
- **Team** is the cheapest plan for private branch protection in an organization. **Enterprise** is for identity and compliance control.
- **No stored Azure secret in the workflow** → OIDC federation.

---

## Test Yourself

| Question | Answer |
| --- | --- |
| An admin merged to main without review. The rule requires one approval. What was missing? | **Do not allow bypassing** (rules skip admins by default) |
| Attackers replaced a file in a published release. What prevents it next time? | **Immutable releases** |
| An API key was pushed last year. Which feature finds it? | **Secret scanning** |
| The same key is found. First action? | **Revoke it** |
| The payments team must approve changes to `/payments`. How? | **CODEOWNERS** + require code owner review |
| A Python app uses a package with a known flaw. What tells the team? | **Dependabot alerts** |
| The fix should arrive by itself, as a pull request | **Dependabot security updates** |
| Every package must stay on the newest version, flaw or not | **Dependabot version updates** |
| A C# developer wrote a query open to SQL injection. What finds it? | **Code scanning (CodeQL)**, not Dependabot |
| A private repository needs CodeQL. Cheapest plan? | **Team** + **Code Security** |
| Leavers must lose GitHub access when Entra ID disables them | **Enterprise Managed Users** |
| A production deployment from a private repository needs a manager's approval | **Enterprise**: environment with required reviewers |
| Workflows deploy to Azure with a client secret. Improve it | **OIDC** with workload identity federation |

---

## AZ-500 Overlap

Not covered by AZ-500, apart from [[Key Vault]] as the right home for secrets.

## What's New in SC-100

- Choosing the control by **where in the pipeline** the risk is.
- Knowing what each **plan** allows.
- Connecting GitHub to **Defender for Cloud** for one view from code to cloud.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Push protection vs. secret scanning** | Stops it at the door vs. finds it inside |
| **Code scanning vs. Dependabot** | Your code (SAST) vs. other people's packages (SCA) |
| **Dependabot alerts vs. dependency review** | Bad packages you **already have** vs. ones a pull request **would add** |
| **Security updates vs. version updates** | Fix a **known flaw** vs. stay **up to date** |
| **Branch protection vs. ruleset** | One rule per branch vs. many that add up, also for tags and pushes |
| **Branch protection vs. immutable release** | Guards **code while you work** vs. freezes the **finished product** |
| **Lock branch vs. block force push** | No changes at all vs. changes allowed, history kept |
| **Immutable release vs. artifact attestation** | **Can't** be changed vs. **proof** of where it was built |
| **Branch rule vs. environment rule** | Into the code vs. into production |
| **GitHub Team vs. Enterprise** | Teamwork and protected branches vs. identity, compliance and central control |
| **GitHub Enterprise vs. Advanced Security** | A **plan** vs. an **add-on** you buy on top |
| **GHAS vs. GHAzDO** | GitHub repos vs. Azure Repos |
| **GHAS vs. Defender for Cloud DevOps security** | Scans and fixes in the repo vs. shows findings across GitHub, Azure DevOps and GitLab |

## Keywords

- Branch protection, ruleset, force push, signed commits, CODEOWNERS, status checks, lock branch
- Immutable release, release attestation, artifact attestation, provenance, SBOM
- Secret scanning, push protection, delegated bypass, CodeQL, SARIF, Copilot Autofix
- Dependabot alerts, security updates, version updates, dependency review, dependency graph, GitHub Advisory Database
- GitHub Free, Pro, Team, Enterprise Cloud, Enterprise Server, Enterprise Managed Users
- OIDC, environments, required reviewers, GitHub Actions

---

## Related Services

- [[DevOps Security]] · [[Full Lifecycle Application Security Strategy]] · [[Application Security Testing]]
- [[Shift left (WAF)]] · [[Threat Modeling]] · [[Workload Identity Federation]]
- [[Microsoft Defender for Cloud]] · [[Key Vault]] · [[Managed Identities]]
- [[Licenses and Tiers]] · [[Order Questions Cheat Sheet]] · [[MCRA Deck Cheat Sheet]]

## References

Read on 2027-01-01.

- [GitHub's plans](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) · [GitHub security features](https://docs.github.com/en/code-security/getting-started/github-security-features) · [About GitHub Advanced Security](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security) — GitHub Docs
- [Protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) · [Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) — GitHub Docs
- [Immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) · [Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) · [Secure use of Actions](https://docs.github.com/en/actions/reference/security/secure-use) — GitHub Docs
- [Dependabot alerts](https://docs.github.com/en/code-security/dependabot/dependabot-alerts/about-dependabot-alerts) · [Security updates](https://docs.github.com/en/code-security/dependabot/dependabot-security-updates/about-dependabot-security-updates) · [Version updates](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/about-dependabot-version-updates) · [Dependency review](https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/about-dependency-review) · [Malware alerts](https://docs.github.com/en/code-security/concepts/supply-chain-security/malware-alerts) · [Supported languages](https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/dependency-graph-supported-package-ecosystems) — GitHub Docs
- [Enterprise Managed Users](https://docs.github.com/en/enterprise-cloud@latest/admin/concepts/identity-and-access-management/enterprise-managed-users) — GitHub Docs
- [Secure the developer environment for Zero Trust](https://learn.microsoft.com/en-us/security/zero-trust/develop/secure-dev-environment-zero-trust) — Microsoft Learn
- [Configure GitHub Advanced Security for Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/repos/security/configure-github-advanced-security-features) — Microsoft Learn
