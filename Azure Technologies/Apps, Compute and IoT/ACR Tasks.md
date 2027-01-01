---
tags:
  - sc100
type: service
status: needs-verification
domain:
  - apps-data
  - infrastructure
aliases:
  - Azure Container Registry Tasks
  - Container Registry Tasks
  - ACR Task
  - az acr build
  - Base image update trigger
  - ACR continuous patching
---

# ACR Tasks (Azure Container Registry Tasks)

> [!IMPORTANT]
> - **ACR Tasks build, patch and test container images inside Azure Container Registry**, with no build server or local Docker engine of your own.
> - **The exam trigger:** "automatically rebuild application images **when the base image is updated**" (OS or framework patch) → **ACR Tasks base image update trigger**. This is a **Build** stage control in [[DevOps Security|DevSecOps]].
> - **ACR Tasks rebuild. They don't scan.** Vulnerability findings come from Defender for Containers ([[Microsoft Defender for Cloud]]). Rebuilding fixes what the scan finds.
> - **Exam trap:** "Find the vulnerability" → **Defender for Containers**. "Rebuild the image" → **ACR Tasks**.

## Purpose

A build engine built into Azure Container Registry that builds images on demand and automatically when source code changes, when a base image changes or on a schedule.

---

## Plain Language

Your app image sits on top of a base image, such as `node:20-alpine` or a .NET runtime. When Microsoft or the maintainer patches that base image, your app image still carries the old, vulnerable layers until someone rebuilds it. ACR Tasks watches the base image. When it changes, the task rebuilds your image and pushes the patched version to the registry. Nobody has to remember.

**Memory hook:** *The base changes, the task rebuilds. Defender finds the CVE, the task fixes it.*

---

## Task Types

| Type | How it starts | Typical use |
| --- | --- | --- |
| **Quick task** | `az acr build`, run on demand | Build and push in Azure with no local Docker. "docker build, but in the cloud" |
| **Source code update trigger** | Commit or pull request in GitHub or Azure DevOps (webhook) | Simple CI for images |
| **Base image update trigger** | Base image changes in the same ACR, another ACR, or a public registry (Docker Hub, MCR) | **OS and framework patching**. Enabled by default on `az acr task create` |
| **Timer (schedule) trigger** | Cron expression | Nightly rebuilds, scheduled maintenance, purging old images, running tests |
| **Multi-step task** | Any of the triggers above | A YAML file of `build`, `push` and `cmd` steps: build, test, then push only if tests pass |

**Base image tracking rules:**
- The base image needs a **stable tag** (for example `node:9-alpine`).
- The task must **run once** to learn its dependencies.
- Only **runtime** base images are tracked. Intermediate build-stage images in multi-stage Dockerfiles are not.

---

## Why architects choose it

- **Fixes inherited vulnerabilities automatically.** Many image CVEs come from the base layer. A rebuild trigger closes them without a ticket.
- **No build infrastructure to secure.** There are no self-hosted build agents with Docker socket access, and no build VMs to patch.
- **Supply chain hygiene.** Microsoft's "consume public content" guidance is to **import** public base images into your own ACR (`az acr import`) and point ACR Tasks at that copy. You aren't exposed to Docker Hub outages or tampering, and you control when updates flow in.
- **Identity without secrets.** A task can use a **system-assigned or user-assigned [[Managed Identities|managed identity]]** to pull from other registries or read secrets from [[Key Vault]]. No registry admin passwords are stored in the task.
- **Works with private registries.** **Dedicated agent pools** (Premium tier) run tasks **inside your virtual network**, so a registry locked behind a [[Private Link|private endpoint]] can still build.

---

## When to use

- The requirement is to **rebuild images automatically when the base image is patched**.
- You need **scheduled image maintenance** (nightly rebuilds, cleanup, smoke tests).
- A team wants to build images **without running Docker locally or on build agents**.
- You want **OS-level CVE patching** of existing images (continuous patching, below).
- The registry is network-restricted and builds must stay private → **dedicated agent pool**.

## When NOT to use

- **Full CI/CD** with approvals, environments, deployment gates and code scanning → use **GitHub Actions** or **Azure Pipelines**. ACR Tasks only does the image part.
- **Vulnerability scanning** → Defender for Containers ([[Container and Kubernetes Security]]). ACR Tasks doesn't assess images.
- **Blocking unscanned or unsigned images at deployment** → admission control with [[Azure Policy]] for Kubernetes and image signing. That's the Deploy stage, not Build.
- **Patching the AKS nodes or cluster** → AKS node image upgrades. That's Operate, not ACR Tasks.
- **ACR Basic/Standard with a private endpoint only.** Private registries need Premium (private endpoints and agent pools are Premium features).

---

## Continuous Patching (ACR feature on top of Tasks)

| Item | Detail |
| --- | --- |
| What | Automatically detects and patches **OS-level CVEs** in images already in the registry |
| How | ACR Tasks workflow using **Trivy** (scan) + **Copacetic / Copa** (patch the OS layer **without a full rebuild**) |
| Output | A patched image with a new tag |
| Limits | Linux images only. End-of-support (EOSL) base OS images are skipped |
| Status | Public preview (announced May 2025). See Verification Flag |

**Rebuild vs. patch:** a base image trigger rebuilds from the Dockerfile, which needs source and a Dockerfile. Continuous patching patches the existing image in place, which helps with images where you don't own the source.

---

## Networking and Identity

| Scenario | Design |
| --- | --- |
| Registry has a private endpoint or firewall rules | **Dedicated agent pool** in your VNet (Premium), or the task **network bypass** setting |
| Task pulls base image from another private ACR | Task **managed identity** + `AcrPull` on the source registry |
| Task needs a secret (for example a Git token or npm token) | Task managed identity + [[Key Vault]] secret reference |
| Build must never leave the corporate network | Dedicated agent pool + private endpoints. Not the default shared multi-tenant agents |

> [!WARNING]
> **ACR Tasks are no longer a "trusted Microsoft service" by default.** Network bypass for tasks that use a system-assigned managed identity is now controlled by the registry setting `networkRuleBypassAllowedForTasks` (opt-in, denied when unset). On a locked-down registry, the expected design is an **agent pool in the VNet**, not "allow trusted services".

---

## Exam Tips

- "Rebuild images **automatically** when base image / OS / framework updates" → **ACR Tasks** (base image update trigger).
- "Build images **without Docker installed**" → **ACR Tasks quick task** (`az acr build`).
- "Run a build **on a schedule**" → ACR Tasks **timer trigger**.
- "Build, **test, then push only if tests pass**" → ACR Tasks **multi-step task** (YAML).
- "Dependency on **public registries** such as Docker Hub" → `az acr import` into a private ACR, then ACR Tasks on top.
- DevSecOps stage mapping: **base image rebuild = Build**, choosing a trusted base image = Develop, cluster patching = Operate.
- ACR Tasks + Defender for Containers is the find-and-fix pair: Defender **finds** the CVE, ACR Tasks **fixes** the image.

---

## AZ-500 overlap

- **Already known from AZ-500:** ACR tiers (Basic, Standard, Premium), ACR RBAC roles (`AcrPull`, `AcrPush`), private endpoints, content trust and image signing, Defender for Containers image scanning, managed identities.
- **AZ-500 also tested** ACR Tasks quick tasks (`az acr build`) and the base image trigger at the hands-on level.

## What's new in SC-100

- **Placing ACR Tasks in the DevSecOps lifecycle** (Build stage), next to SAST, SCA and IaC scanning in [[DevOps Security]].
- **Supply chain design:** import, then rebuild, then scan, then sign, then admit. Each control sits in a different service.
- **Choosing between pipeline tools:** ACR Tasks for image hygiene, GitHub Actions or Azure Pipelines for full CI/CD.
- **Private build design:** agent pools in a VNet rather than relying on public multi-tenant build agents.

---

## Related Services

- [[Container and Kubernetes Security]]: Defender for Containers, AKS hardening, admission control
- [[DevOps Security]]: DevSecOps lifecycle stages, Defender for DevOps
- [[GitHub Advanced Security]]: code-level scanning (CodeQL, secret scanning, dependency review)
- [[Microsoft Defender for Cloud]]: container vulnerability assessment, attack paths
- [[Managed Identities]]: task identity for cross-registry pulls and Key Vault
- [[Key Vault]]: secrets used by tasks
- [[Private Link]]: private endpoint on a Premium registry
- [[Azure Policy]]: allowed registries and admission control on AKS
- [[Workload Identity Federation]]: secretless pipeline sign-in to push to ACR from GitHub
- [[Azure Container Registry]]

---

## Common Exam Confusion

### ACR Tasks vs. GitHub Actions / Azure Pipelines

| | ACR Tasks | GitHub Actions / Azure Pipelines |
| --- | --- | --- |
| Scope | Container images only | Full CI/CD: code, tests, infrastructure, deployment |
| Unique trigger | **Base image update** | Code events, manual, schedule |
| Agents | Azure-managed, or a dedicated pool in your VNet | Hosted or self-hosted runners and agents |
| Deployment gates and approvals | No | Yes |
| Pick when | "Keep images patched automatically" | "Secure the release pipeline end to end" |

### ACR Tasks vs. Defender for Containers

| | ACR Tasks | Defender for Containers |
| --- | --- | --- |
| Verb | **Builds and patches** | **Scans and alerts** |
| Output | A new, patched image | Vulnerability findings, runtime alerts, recommendations |
| DevSecOps stage | Build | Build (registry scan), Deploy (gating), Operate (runtime) |

### Base image update trigger vs. continuous patching

| | Base image trigger | Continuous patching |
| --- | --- | --- |
| Method | Full rebuild from the Dockerfile | Patches the OS layer of an existing image (Copa) |
| Needs source and Dockerfile | Yes | No |
| Fixes app or framework dependencies | Yes, if the base image or Dockerfile brings them | No, OS packages only |

### ACR Tasks vs. ACR webhooks

| | ACR Tasks | ACR webhooks |
| --- | --- | --- |
| What happens | ACR **runs** a build or job | ACR **notifies** an external endpoint (push or delete event) |
| Use | Automate the build inside ACR | Tell an external system to deploy or run something |

### ACR Tasks vs. az acr import

| | ACR Tasks | `az acr import` |
| --- | --- | --- |
| Purpose | Build or patch images | **Copy** an existing image into your registry (no Docker needed) |
| Supply chain role | Rebuild on top of the trusted copy | Remove the live dependency on Docker Hub or other public registries |

---

## Keywords

- Automatically rebuild images when base image is updated
- OS and framework patching, base image update trigger
- Quick task, `az acr build`, build without local Docker
- Source code commit trigger, timer trigger, cron
- Multi-step task, YAML, build-test-push
- Dedicated agent pool, VNet, Premium
- `networkRuleBypassAllowedForTasks`, trusted services
- Continuous patching, Copacetic (Copa), Trivy
- Consume public content, `az acr import`, Docker Hub dependency
- DevSecOps Build stage

---

## References

- [ACR Tasks overview](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-overview)
- [About base image updates for ACR Tasks](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-base-images)
- [Multi-step tasks](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-multi-step)
- [Run a task on a schedule](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-scheduled)
- [Dedicated agent pools](https://learn.microsoft.com/en-us/azure/container-registry/tasks-agent-pools)
- [Network bypass policy for tasks](https://learn.microsoft.com/en-us/azure/container-registry/manage-network-bypass-policy-for-tasks)
- [Continuous patching concepts](https://learn.microsoft.com/en-us/azure/container-registry/key-concept-continuous-patching)

---

## Verification Flag

- **Continuous patching status:** in public preview as of May 2025. Check whether it is GA and whether it now supports Windows images.
- **Dedicated agent pools status:** long documented as a Premium feature. Confirm whether it is still preview and which regions support it.
- **Network bypass change:** the `networkRuleBypassAllowedForTasks` opt-in replaces the old trusted-service behaviour for tasks. Confirm the default for registries created before the change.
