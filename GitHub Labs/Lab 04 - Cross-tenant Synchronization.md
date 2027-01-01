---
tags:
  - sc100
  - lab
type: lab
status: needs-verification
domain:
  - ops-identity-compliance
source: https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/04-LAB_SC_100_Lab2_Ex3_B2B_collaboration.md
---

# Lab 04 — Cross-tenant Synchronization

> [!IMPORTANT]
> - **Acquired company in its own Entra tenant, users must appear and leave automatically** → **cross-tenant synchronization** (Entra → Entra), not manual B2B invites and not Entra Connect.
> - **The source tenant pushes.** The sync **configuration** and **outbound** settings live in the **source**. **"Allow users sync into this tenant"** and **inbound** auto-redemption live in the **target**.
> - **Who can invite and which domains** → **External collaboration settings**. **Per-tenant trust and sync** → **Cross-tenant access settings**.
> - **Exam trap:** The sync job is created in the **source** tenant. The **target** tenant only allows it.

**Lab:** 60 min · two tenants (paired with a lab partner) · [source](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/04-LAB_SC_100_Lab2_Ex3_B2B_collaboration.md)

## Scenario

Contoso acquired Tailwind Traders. Nobody can tell which guests are customers, partners or acquired employees. Contoso wants acquired staff synced as clearly marked users, collaboration limited to the partner's domain, and invitations limited to members and admins, while following Zero Trust.

---

## Questions

### Q1 (single answer)
Tailwind users must be **created, updated and removed automatically** in the Contoso tenant so they can access Contoso apps and appear in the Contoso address list. What should you use?

- A. Bulk B2B invitations from the Contoso tenant
- B. Microsoft Entra cross-tenant synchronization
- C. Microsoft Entra Connect Sync from Tailwind's AD
- D. B2B direct connect

### Q2 (hot area)
Users flow **from Tailwind (source) to Contoso (target)**. Where do you configure each item?

| Item | Options |
| --- | --- |
| 1. Cross-tenant synchronization configuration (provisioning job, scope, mappings) | Source tenant / Target tenant |
| 2. "Allow users sync into this tenant" | Source tenant / Target tenant |
| 3. Automatically redeem invitations: **outbound** | Source tenant / Target tenant |
| 4. Automatically redeem invitations: **inbound** | Source tenant / Target tenant |

### Q3 (single answer)
Only the **Legal team** should sync in the first phase, and you must validate one user before running the full cycle. What should you do?

- A. Set scope to "Sync all users and groups" and run a full cycle
- B. Set scope to "Sync only assigned users and groups", assign the Legal group, use **Provision on demand** for one user
- C. Create a dynamic group in the target tenant
- D. Use an access review on the Legal group

### Q4 (single answer)
Only **member users and admins** may invite guests, and only addresses in the **partner's domain** may be invited. Where do you configure this?

- A. Cross-tenant access settings → Default settings
- B. External collaboration settings (guest invite settings + collaboration restrictions)
- C. A Conditional Access policy for guests
- D. Entitlement management connected organizations

### Q5 (yes/no)
| Statement | Yes | No |
| --- | --- | --- |
| 1. Each user synchronized by cross-tenant sync needs a Microsoft Entra ID P1 license in the source tenant. | | |
| 2. By default, synchronized users are created in the target as external **members** (userType Member), not guests. | | |
| 3. One configuration syncs users in both directions. | | |

---

## Solutions

### Q1 — **B. Cross-tenant synchronization**
- It automates the B2B user **lifecycle** (create, update, delete) between Entra tenants in the same cloud.
- A has no lifecycle, so leavers stay. C is AD → Entra, which is the wrong direction and product. D is for Teams shared channels and creates no user object.
- See [[Entra Connect and Cloud Sync]] and [[External Identities (B2B and B2C)]].

### Q2 — **1 Source · 2 Target · 3 Source · 4 Target**
- The source **pushes**, so the provisioning job is there. The target must **allow** inbound sync.
- Auto-redemption must be set on **both** sides (outbound in the source, inbound in the target) or users get consent prompts.
- The lab configures both directions in both tenants because each partner syncs to the other.

### Q3 — **B**
- Scope to assigned users and groups, then **Provision on demand** to test one user (Grady Archie in the lab), then widen (All employees). It's the same pilot-then-rollout discipline as [[Lab 03 - Conditional Access]].

### Q4 — **B. External collaboration settings**
- **Guest invite settings** control *who* can invite. **Collaboration restrictions** (allow or deny domains) control *which domains*.
- A controls B2B trust and sync **per Entra tenant**: MFA and device trust, auto-redemption, allowed users and apps. That's a different layer.
- See [[External Identities (B2B and B2C)]].

### Q5 — **Yes / Yes / No**
1. Microsoft Learn: P1 in the **source** tenant for each synced user. *(Target-tenant licensing is described inconsistently. See Verification Flag.)*
2. The default `userType` mapping is **Member**. Change the mapping to Guest if needed.
3. Sync is **one-way**. Two-way needs a configuration in **each** tenant.

---

## How to solve the lab

| Task | What you do | Architect's reason |
| --- | --- | --- |
| 1 | Swap **tenant ID + primary domain** with the partner | Plan topology, scope and mappings before building |
| 2 | **Cross-tenant access settings → Organizational settings → Add organization** → Inbound: **auto-redeem** + **Allow users sync into this tenant** · Outbound: **auto-redeem** | Per-tenant trust, not tenant-wide |
| 3 | **External collaboration settings** → members + admins can invite · **Allow invitations only to specified domains** (partner) | Stops random guest sprawl |
| 4 | **Cross-tenant synchronization → Configurations → New** → Provisioning **Automatic**, partner tenant ID, **Test connection** | Fails if the partner's inbound settings are wrong |
| 5 | Scope **assigned users and groups** → assign **Legal Team** | Pilot scope |
| 6 | Mappings: `showInAddressList` = **true** (constant). `displayName` = `Append([displayName], " (Contoso)")` | Visible in the GAL and **identifiable** as Contoso staff, which solves "who is this guest?" |
| 7 | **Provision on demand** for one user | Validate before full rollout |
| 8 | Assign **All employees** | Full rollout |

## Lab gotchas

- Cross-tenant sync creates the user **object**. App access still comes from groups, [[Entitlement Management|access packages]] and Conditional Access in the target.
- For Teams/Viva-wide multi-tenant collaboration, Microsoft builds on this with a **multitenant organization**, which is a separate feature.

## Related

- [[GitHub Labs]]
- [[External Identities (B2B and B2C)]]
- [[Entra Connect and Cloud Sync]]
- [[Entitlement Management]]
- [[Conditional Access]]
- [[Zero Trust]]

## Verification Flag

- **Target-tenant licensing:** the cross-tenant sync overview mentions the External ID billing model for the target, while the configuration guide lists P1/P2 as a target prerequisite. Re-check the current licensing page.
