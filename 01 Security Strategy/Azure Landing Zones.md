---
tags:
  - sc100
type: concept
domain:
  - best-practices
---

# Azure Landing Zones

> [!IMPORTANT]
> - **A landing zone is an Azure environment prepared in advance**: network, identity, logging and rules are ready before any workload moves in.
> - **Platform** landing zone = shared services, **one** per tenant. **Application** landing zone = where a workload runs, **many** per tenant.
> - A new team needs a ready-made subscription → **subscription vending**.
> - **Exam trap:** Dev, test and production get separate **subscriptions**, not separate **management groups**.

## Purpose

An Azure landing zone is the multi-subscription environment — platform plus application — that [[Cloud Adoption Framework (CAF)]]'s Ready phase establishes to govern, secure, and scale workloads consistently.

---

## Memory Hooks

| If the question says… | Think |
| --- | --- |
| "Management group hierarchy", "inherit policy" | **Landing zones** |
| "New teams need subscriptions with guardrails already applied" | **Subscription vending** |
| "Shared identity, connectivity, management and security" | **Platform** landing zone |
| "Host the workload" | **Application** landing zone (Learn also says *workload* landing zone) |
| "Deploy Microsoft's recommended structure quickly" | **Landing zone accelerator** (Bicep or Terraform) |
| "Test and experiment, away from production" | **Sandbox** management group |

**Not this one:** reviewing one workload's design (WAF).

---

## The Problem It Solves

Imagine a company — call them **Contoso** — decides to start using Azure. Day one, there's nothing: no structure, no rules, no shared services. What actually happens in most companies without a plan:

- The marketing team creates an Azure subscription and starts deploying a website.
- The finance team creates a *different* subscription and deploys a database.
- The HR team creates *another* subscription for an internal app.
- Each team names things differently, sets up security differently (or not at all), nobody's centrally watching the logs, nobody agreed on how networks connect to each other, and if someone in IT security asks "which of our 40 subscriptions have a publicly exposed database," nobody can answer quickly.

This is called **sprawl**, and it's the #1 reason organizations end up with security holes in the cloud — not because any single team did something obviously wrong, but because there was no shared foundation everyone built on top of.

**Azure Landing Zones are Microsoft's answer to "how do we let many teams deploy to Azure quickly, without everyone reinventing security, networking, and governance from scratch — and without losing central control."**

### The analogy: a business park

Picture a company that develops a big business/office park. Before any tenant moves in, the developer builds:

- The roads and gates into the park (**networking**)
- A security company that patrols the whole property and monitors cameras (**central security monitoring**)
- A shared ID badge system that works at every building (**identity**)
- Water, power, and utility hookups running to every building lot (**shared platform services**)
- Rules every tenant must follow — fire code, signage rules, etc. (**governance/policy**)

Once that's done, when a new tenant (say, a coffee shop) wants to move in, they don't need to build their own road, their own security force, or negotiate their own power connection. They just move into a **prepared lot** that already has all of that plumbed in, and they only have to worry about their own shop.

**That prepared lot is a landing zone.** The tenant "lands" into an environment that's already secure, already connected, already governed — they didn't have to build any of that themselves.

In Azure terms:
- The **developer's shared infrastructure** (roads, security, utilities) = the **platform landing zone** — built *once*, centrally managed.
- **Each tenant's individual shop** = an **application landing zone** — built *many times*, once per team/workload, and each one automatically inherits everything the platform provides.

Keep this picture in mind — it comes back constantly below.

---

## Prerequisite: How Azure Organizes Things

> [!TIP]
> **Rules flow down the tree.** Assign a policy once at a management group and every subscription below gets it, **including ones created later**.

Azure has a nesting structure, like folders inside folders:

```
Tenant (your whole organization's identity boundary — this is Entra ID)
  └── Management Group (a folder for grouping subscriptions)
        └── Management Group (folders can nest inside folders)
              └── Subscription (a billing + resource boundary)
                    └── Resource Group (a folder inside a subscription)
                          └── Resource (an actual thing — a VM, a database, a storage account)
```

New to VNets, subnets, peering and routing? Read [[Azure Networking Crash Course]] first. Hub-and-spoke below assumes it.

**The same tree as a diagram** (one management group, two subscriptions):

```mermaid
flowchart TD
    MG["🗂️ Management group"]
    MG --> S1["🔑 Subscription 1"]
    MG --> S2["🔑 Subscription 2"]
    S1 --> RG1["📦 Resource group A"]
    S1 --> RG2["📦 Resource group B"]
    S2 --> RG3["📦 Resource group C"]
    RG1 --> R1["🖥️ Virtual machine"]
    RG1 --> R2["↔️ Virtual network"]
    RG1 --> R3["🗄️ Storage account"]
    RG2 --> R4["🛢️ SQL database"]
    RG3 --> R5["⚡ Function app"]
```

> [!TIP]
> **Memory hook: "Many Sensible Rules Rain down."** **M**anagement group → **S**ubscription → **R**esource group → **R**esource.
> - A policy or RBAC role assigned at any box applies to **everything below it**.
> - A resource sits in exactly **one** resource group. A resource group sits in exactly **one** subscription. A subscription sits in exactly **one** management group.

**Concrete example:**
- Contoso has one **tenant**: `contoso.onmicrosoft.com`. This is their whole company's identity — every user, every group, every login happens here.
- Inside that tenant, they create a **management group** called "Contoso" as the top folder.
- Inside that, a **subscription** called "Marketing-Prod" — this is where marketing's production resources live, and it's also a billing boundary (Contoso gets one Azure bill per subscription, broken down by resource).
- Inside that subscription, a **resource group** called "marketing-website-rg" — a logical folder holding everything for one website.
- Inside that resource group, the actual **resources**: a Virtual Machine, a Storage Account, a Web App.

**Why management groups matter so much:** you can assign a rule (an Azure Policy, an RBAC permission) at a management group level, and it automatically applies to *every subscription underneath it* — even subscriptions that don't exist yet when you create the rule. This is the single most important mechanic in the whole landing zone story, so here's a concrete example:

> Contoso's security team assigns a policy at the "Contoso" management group: **"Deny creation of any storage account with public internet access enabled."**
>
> Six months later, someone creates a brand-new subscription for a new project, nested under that same management group. The moment they try to create a storage account with public access turned on, **it gets blocked automatically** — even though nobody manually configured anything in that new subscription. The rule inherited down the tree.

This is exactly like the business park's fire code — it doesn't matter which building you move into, the fire code silently applies to you because you're inside the park's boundary.

---

## What a "Landing Zone" Literally Is

A landing zone is **not a single resource you deploy**. It's a whole *design pattern* — a specific structure of management groups, subscriptions, policies, networking, and identity, arranged in a standard way, that Microsoft recommends every organization use.

It has exactly **two flavors**:

### 1. Platform landing zone (built once)

This is Contoso's "business park infrastructure" — the shared stuff every workload needs, built centrally, by a platform team, **one time** for the whole organization. It's broken into (typically) four subscriptions, each with a specific job:

| Subscription | What actually lives here | Business-park equivalent |
|---|---|---|
| **Identity** | Domain controllers (if Contoso still runs on-prem Active Directory), Entra Connect servers (which sync on-prem users into the cloud), Recovery Services vaults for backing those up | The shared ID badge system |
| **Management** | A Log Analytics workspace (where every log from every subscription gets sent), [[Microsoft Sentinel]] (the SIEM watching all of it), dashboards leadership looks at | The security control room with all the camera feeds |
| **Connectivity** | The **hub VNet** (central virtual network), [[Azure Firewall]], DDoS Protection, DNS, VPN/[[Azure ExpressRoute\|ExpressRoute]] gateways connecting back to Contoso's physical offices | The roads, gates, and the connection back to the highway |
| **Security** | [[Microsoft Defender for Cloud]] configuration — the posture/protection layer watching every resource in every subscription | The security company's contract covering the whole park |

Notice: **none of these subscriptions run Contoso's actual business applications.** They're pure infrastructure — the stuff every application will *depend on*, but no app "lives" here.

### 2. Application landing zone (built many times)

This is one of Contoso's actual "shops" — an environment for **one specific workload or team**. Every time a new project needs an environment, a *new application landing zone* gets created. Concrete examples at Contoso:

- **"Marketing-Website" application landing zone** — hosts the public marketing site. One subscription (or more), with its own resource groups for the web app, its database, its storage.
- **"HR-Portal" application landing zone** — hosts an internal-only HR system.
- **"Finance-Reporting" application landing zone** — hosts finance's Power BI + data pipeline.

Each of these is a *separate subscription*, separately billed, separately owned by that team — but **all of them automatically inherit the guardrails the platform team set up**: they're already connected to the hub network, already sending logs to the central Sentinel workspace, already covered by Defender for Cloud, already subject to the org-wide policies (like "no public storage accounts"). The marketing team never had to configure any of that themselves — same as the coffee shop never had to build its own road.

---

## The Management Group Tree, in Real Detail

> [!TIP]
> - Group subscriptions by **the rules they need**, not by department or by dev/test/prod.
> - Needs the corporate network → **Corp**. Faces the internet → **Online**. Runs on Azure Local clusters → **Local**.

Microsoft's reference design (and what you'll see in every Azure landing zone diagram) looks like this:

```
Tenant Root Group
 │
 ├── Platform                      ← the "business park infrastructure," one per org
 │    ├── Identity
 │    ├── Management
 │    ├── Connectivity
 │    └── Security
 │
 ├── Landing Zones                 ← where actual application landing zones live
 │    ├── Corp                     ← workloads that need the corporate network
 │    │     ├── HR-Portal (an application landing zone / subscription)
 │    │     └── Finance-Reporting (another one)
 │    ├── Online                   ← internet-facing workloads
 │    │     └── Marketing-Website (another one)
 │    └── Local                    ← hybrid workloads on Azure Local clusters
 │          └── Factory-Floor-App (another one)
 │
 ├── Sandbox                       ← throwaway experimentation, isolated from prod
 │
 └── Decommissioned                ← subscriptions being retired, quarantined before deletion
```

Why **Corp vs. Online vs. Local** specifically?

- **Corp** = workloads that need to connect to the corporate network through the hub (an internal HR tool, for example). These get tighter network policies.
- **Online** = workloads that may need direct internet access in or out, or that don't need a virtual network (the marketing website). These get policies suited to internet-facing resources, such as a Web Application Firewall requirement.
- **Local** = workloads running on **[[Azure Stack|Azure Local]]** clusters (Azure services on your own hardware), and the clusters themselves. They need different policies from cloud-only workloads.

> **Local doesn't mean data residency.** For residency or sovereignty rules, Microsoft recommends a management group structure based on location, with policies that restrict regions.

Each of those three is its own management group, so each can carry a **different set of inherited policies** suited to that category — a Corp app doesn't need the same public-facing hardening rules an Online app does, and applying those rules to internal-only apps would just be noise.

**This is exactly why the structure is a *tree* and not a flat list** — every branch can carry different rules, and everything under that branch inherits them automatically, the same way the storage account policy example worked earlier.

---

## Subscription Vending — the "Moving-In" Process

> [!TIP]
> Like a vending machine: a team makes a request, and automation delivers a subscription with **network, policy and access already in place**.

Here's the problem subscription vending solves: without it, when the HR team needs a new subscription, someone in the platform team has to *manually*:

1. Create the subscription
2. Move it under the right management group (Corp, in this case)
3. Manually assign 15+ policies
4. Manually connect it to the hub network
5. Manually set up RBAC so the right people have the right access
6. Manually connect logging to the central Sentinel workspace

That's slow, error-prone, and doesn't scale past a handful of teams.

**Subscription vending is an automated, self-service pipeline that does all six of those steps for you.** Concretely, it usually looks like: someone fills out a short form (or triggers a pipeline) saying "I need a new landing zone for the HR team, category = Corp," and within minutes, automation spins up a subscription that's *already* peered to the hub network, *already* has the right policies attached (inherited automatically from being placed under the Corp management group), *already* has baseline RBAC configured.

Back to the business park analogy: subscription vending is the **leasing office**. The new tenant fills out paperwork, and the property manager's process automatically hooks up their unit to water, power, security, and the road — the tenant doesn't lay a single brick themselves.

---

## "Do We Build This Ourselves?" — Accelerators

Designing this whole tree, all the policies, the network topology, from a blank page would take a platform team months. Microsoft publishes a **Landing Zone Accelerator** — pre-built Infrastructure-as-Code (Bicep or Terraform templates) that deploys this *entire* structure for you: the management group tree, the baseline policies, the hub network, the four platform subscriptions — all wired together, following Microsoft's best practices out of the box.

Using the accelerator is like buying a prefab building kit instead of hiring an architect to design a house from scratch — faster, tested, and you only deviate from the standard design where you have a genuinely unusual requirement.

The accelerator's delivery mechanism has itself changed: earlier reference implementations used **Azure Blueprints** to package and deploy the management group tree and baseline policies. Blueprints is now deprecated (see [[Azure Blueprints]]), and the current accelerator is **Bicep/Terraform-based** instead — a landing zone built from an old Blueprints-based accelerator is itself a migration candidate.

---

## Networking: How the Hub Connects to Everyone

> [!TIP]
> **Hub and spoke: you run the hub. [[Azure Virtual WAN|Virtual WAN]]: Microsoft runs the hub.** Many regions or branch offices → Virtual WAN.

Every application landing zone needs to reach the shared services in the platform's Connectivity subscription (the firewall, DNS, the on-prem connection). Two ways to wire that up:

- **Hub & Spoke** — literally a wheel: one central "hub" VNet (in the Connectivity subscription) with each application landing zone's VNet "peered" (directly connected) to it, like spokes. You manage the hub yourself. Good for a moderate number of regions/spokes.
- **Virtual WAN** — Microsoft runs the "hub" for you as a managed global backbone; your spokes just plug into it. Less manual VNet peering management, scales much better when Contoso has, say, 20 regional offices and dozens of spokes across many regions — Microsoft's backbone handles the routing complexity instead of you.

Business park analogy: Hub & Spoke is the developer building and maintaining their own road network. Virtual WAN is like the business park being built right next to a highway interchange that a highway authority (Microsoft) already maintains — you just build your on-ramp.

---

## Putting It All Together: Contoso's Full Journey

1. Contoso decides to move to Azure seriously. Before any app gets built, the platform team stands up **one platform landing zone**: Identity, Management, Connectivity, and Security subscriptions, using Microsoft's accelerator, with a Hub & Spoke network (Contoso only has 2 regions, so Virtual WAN would be overkill).
2. They set baseline policies at the top of the tree — e.g., "every resource must be tagged with a cost center," "no public storage accounts," "all VMs must report to the central Log Analytics workspace." These apply to *everything* that will ever be created under the tree, automatically.
3. The marketing team needs an environment for a new public website. Someone requests a landing zone via the subscription-vending process, tags it "Online." Minutes later they have a subscription that's peered to the hub, already policy-compliant, already logging to Sentinel — they just start deploying their website.
4. The HR team needs an internal tool. Same process, tagged "Corp" instead — inherits a slightly different, tighter set of network policies suited to internal-only apps.
5. Six months later, security tightens a rule at the top of the tree (say, requiring encryption at rest everywhere). It automatically applies to marketing's subscription, HR's subscription, and every subscription created after that point too — no one has to go update each one by hand.
6. Only *after* this baseline exists does it make sense to run a [[Cloud Adoption Security Review (CASR)]] — you can't meaningfully assess "is this landing zone secure" before the landing zone itself exists.

---

## How Many Subscriptions? (sizing questions)

> [!TIP]
> Count **applications × environments**. Dev, test and prod get separate **subscriptions**, not separate **management groups**.

**CAF's preferred design: each application environment gets its own subscription.**

```
ideal subscriptions = applications × environments
```

**Why not put everything in one?** A subscription is a boundary for several things at once:

| Boundary | What one shared subscription costs you |
| --- | --- |
| **Policy** | Development usually has looser rules than production. Sharing forces one compromise. |
| **Access** | Subscription-level rights reach every environment, so a developer's role can touch production. |
| **Blast radius** | A mistake or a compromised identity can affect every app. |
| **Limits** | Quotas are shared. A test workload can use up production's capacity. |
| **Cost** | Harder to separate spend per application. |

**Sharing one subscription is acceptable** when the environments can't be isolated, the **same teams** hold the same roles in each, or they can all use the **same policies**. Separate them with resource groups, and use RBAC with [[PIM]].

| Question wording | Lean towards |
| --- | --- |
| "Isolate environments", "different policies for production" | One subscription per application environment |
| "Minimize the number of subscriptions", same team and policies | Fewer subscriptions, isolated with resource groups and RBAC |
| "Separate management groups for dev, test and prod" | **Wrong.** CAF advises against it. Group by Corp/Online, not by environment. |

Key vaults are counted separately: one per application, region and environment. See [[Key Vault]].

---

## Why Architects Choose It

- Separates platform (centrally governed, shared) from application (workload-specific) so governance applies consistently without blocking workload teams.
- **Subscription vending** gives a repeatable, automatable process for provisioning new application landing zones that inherit baseline governance and security automatically.
- Supports new and emerging workload types, including AI, without redesigning the architecture — only the platform's governance policies need updating.
- Accelerators (Microsoft-provided infrastructure-as-code) give a fast, best-practice-aligned starting point instead of a bespoke build.

---

## When to Use

- Standing up a new multi-subscription Azure environment for an organization.
- Onboarding a new workload team that needs guardrails applied automatically rather than manual per-subscription policy assignment.
- Choosing a network topology for hybrid/multi-region connectivity.
- Centralizing identity, connectivity, security monitoring, and management for reuse across many workloads.

---

## When NOT to Use

- For a single, standalone proof-of-concept — a lightweight sandbox subscription is enough; the full hierarchy is overhead.
- As a per-workload architecture decision — that's the Well-Architected Framework's job once a workload lands inside its application landing zone.
- To justify a second platform landing zone in the same tenant — most organizations need exactly one; a second is a design smell, not a scaling strategy.

---

## Architecture

```mermaid
flowchart TD
    Root --> Platform
    Root --> LZ["Landing Zones"]
    Root --> Sandbox
    Root --> Decom["Decommissioned"]

    Platform --> Identity
    Platform --> Management
    Platform --> Connectivity
    Platform --> Security

    LZ --> Corp
    LZ --> Online
    LZ --> Local

    Corp --> App1["Application landing zone<br/>(e.g. internal prod workload)"]
    Online --> App2["Application landing zone<br/>(internet-facing workload)"]
```

| Platform subscription | Typical contents |
| --- | --- |
| Identity | Domain services, [[Entra ID]] integration, Recovery Services vaults |
| Management | Log Analytics, [[Microsoft Sentinel]], dashboards |
| Connectivity | [[Azure Firewall]], DDoS Protection, DNS, VPN/ExpressRoute gateways, hub VNets |
| Security | [[Microsoft Defender for Cloud]] |

Application landing zones sit under the Corp, Online, or Local management group and inherit governance/policy from the hierarchy above them.

---

## Architecture Decisions

```mermaid
flowchart TD
    Q1["Standing up the first landing zone in this tenant?"] -->|Yes| P["Build the platform landing zone first — one per Entra tenant"]
    Q1 -->|No| Q2["Onboarding a new workload team?"]
    Q2 -->|Yes| SV["Use subscription vending to provision an application landing zone"]
    Q2 -->|No| Q3["Multi-region or complex hybrid connectivity?"]
    Q3 -->|Yes| VWAN["Virtual WAN topology"]
    Q3 -->|No| HS["Hub & Spoke topology"]
```

Prefer a Microsoft accelerator over a custom build unless requirements genuinely don't fit the reference architecture.

---

## Comparison

| Compare | Difference |
| --- | --- |
| Platform landing zone vs. application landing zone | Platform = centralized governance/shared services, one per tenant; application = workload-hosting environment, many per org, inherits platform policy. |
| Hub & Spoke vs. Virtual WAN | Hub & Spoke = self-managed hub VNet with peered spokes; Virtual WAN = Microsoft-managed hub-and-spoke at global scale, simpler at high region/connectivity complexity. |
| Accelerator vs. custom build | Accelerator = Microsoft IaC templates, fastest path to best-practice alignment; custom build = full control, justified only when requirements don't fit the reference architecture. |

---

## AZ-500 Review

AZ-500 covers the individual controls that live inside these subscriptions — Azure Policy, RBAC, NSG/Firewall rules, Defender for Cloud configuration. It doesn't cover the landing zone structure itself (management group hierarchy, subscription vending, platform/application separation) — that's new territory for SC-100.

---

## What's New for SC-100

- Design the management group hierarchy and platform/application separation as an org-wide architecture decision, not a per-resource configuration task.
- Recommend subscription vending as the mechanism for onboarding workload teams with guardrails already applied, instead of manual policy assignment.
- Choose a network topology (Hub & Spoke vs. Virtual WAN) as part of the platform landing zone's connectivity design.
- Recognize that a landing zone must reach baseline security before a [[Cloud Adoption Security Review (CASR)]] applies — landing zone design precedes that assessment.

---

## Exam Tips

- Dev, test and production: separate **subscriptions**, not separate **management groups**.
- "One platform landing zone per tenant" is a specific, testable fact — a scenario proposing multiple platform landing zones for one tenant is a red flag.
- New-workload-team onboarding scenarios point to subscription vending, not manual subscription creation.
- Network topology choice hinges on scale/complexity: many regions or complex hybrid connectivity → Virtual WAN; simpler footprint → Hub & Spoke.

---

## Common Exam Confusion

- **Platform vs. application landing zone** — shared foundation vs. workload environment; see [[Cloud Adoption Framework (CAF)]] for where this fits in the Ready phase.
- **Hub & Spoke vs. Virtual WAN** — both are valid topologies; the choice is about scale/complexity, not one being universally correct.

---

## Keywords

- Management group hierarchy
- Platform landing zone vs. application landing zone
- Subscription vending
- One platform landing zone per tenant
- Hub & Spoke vs. Virtual WAN topology
- Landing zone accelerator vs. custom build
- Corp / Online / Local management groups

---

## Related Services

- [[Azure Networking Crash Course]]
- [[Azure Stack]]
- [[Cloud Adoption Framework (CAF)]]
- [[Cloud Adoption Security Review (CASR)]]
- [[Azure Firewall]]
- [[Microsoft Defender for Cloud]]
- [[Microsoft Sentinel]]
- [[Entra ID]]
- [[Network Security Architecture]]
- [[Azure Blueprints]]
- [[Azure Policy]]
- [[Azure Policy Scope]] — which management group to assign a policy at
- [[Key Vault]] — one vault per application, region and environment
- [[Azure Bastion]] — one shared Bastion in the hub
- [[Recovery Services Vault]] — scoped to a subscription
- [[Azure Virtual WAN]]
- [[Azure Virtual Network Manager]]

---

## References

- [What is an Azure landing zone?](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/) — Microsoft Learn
- [Manage application development environments](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/management-application-environments) — Microsoft Learn
- [Management groups](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-management-groups) — Microsoft Learn
- [Subscription considerations](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-subscriptions) — Microsoft Learn
- [Azure landing zone accelerator](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/landing-zone-deploy) — Microsoft Learn
- [[Exam Objectives]]
