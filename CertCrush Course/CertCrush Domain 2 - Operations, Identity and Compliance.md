---
tags:
  - sc100
type: concept
domain:
  - operations-identity-compliance
---

# CertCrush Domain 2 - Operations, Identity and Compliance

> [!IMPORTANT]
> - **Only Microsoft products and fast containment → Defender XDR.** Other vendors, long retention or custom orchestration → **Sentinel**.
> - **Automate by damage, not by confidence.** Looking things up: always. Stopping a business system: ask a person first.
> - **On-premises is down: password hash sync still signs people in.** Pass-through authentication and federation don't.
> - **Residency = where the data sits. Sovereignty = whose law applies and who holds the keys.**
> - **Exam trap:** password hash sync as a **backup** for the other two isn't automatic. You set it up in advance and **switch by hand**.

## Purpose

The useful extras from the video's six lessons on operations, identity and compliance.

---

## Defender XDR or Sentinel?

| The story has… | Answer |
| --- | --- |
| Microsoft products only, "stop it fast" | **[[Microsoft Defender XDR]]** |
| A firewall, SaaS app or server from another vendor | **[[Microsoft Sentinel]]** |
| A regulator who sets a log retention period | **Sentinel** |
| One pattern across many systems | **Sentinel** |
| Steps that touch ticketing, HR or a firewall | **Sentinel** playbook |

Most real designs use **both**, connected. Sentinel doesn't replace Defender XDR.

---

## Which Log Goes Where?

Ask three questions for each source: **What question does it answer? Who says how long to keep it? Who will read it?**

| Use | Store it in |
| --- | --- |
| You run **detections** on it | Analytics tier |
| You only **search** it during a hunt | Cheaper data lake tier |
| Only an **auditor** wants it | Long-term, cheap storage |

- **"Send everything to Sentinel"** is the wrong option when the story mentions cost or a small team.
- **Keep logs outside the reach of the app's own admins.** Otherwise the person under investigation can delete the proof.

→ [[Azure Security Logging]], [[Security Operations]]

---

## How Much to Automate

| Action | Rule (course advice) |
| --- | --- |
| Look up an IP, open a ticket, add details | **Always automatic** |
| Block one email, isolate one laptop | Automatic, **with conditions** |
| Disable an executive, isolate a production server | **Approval first** |
| Anything you can't undo quickly | **Never automatic** |

> [!TIP]
> The detection can be 99% right and the action can still be wrong. Judge by **what breaks** if it's a mistake.

**Hunting always produces something:** a new detection rule, a fix, or a note that says "we looked and found nothing". A hunt with no output is just browsing.

**Contain isn't remove.** Isolating a device stops the spread. The attacker's other accounts, apps and mail rules are still there.

---

## Hybrid Sign-in: On-premises Is Down

| Method | Can people still sign in to Microsoft 365? | Leaked-credential reports? |
| --- | --- | --- |
| **Password hash sync (PHS)** | ✅ Yes | ✅ Yes |
| **Pass-through authentication (PTA)** | ❌ No, needs on-premises agents and a domain controller | Only if PHS is **also** on |
| **Federation (AD FS)** | ❌ No, needs the on-premises servers | Only if PHS is **also** on |

- Microsoft recommends turning on PHS **whichever method you use**.
- It's then a **backup you switch to by hand** in Entra Connect.
- **Don't sync admin accounts.** An attacker in on-premises AD must not get a cloud admin for free.

→ [[Entra Connect and Cloud Sync]], [[Privileged Account Hardening]]

---

## Designing Conditional Access

**Draw a grid first:** kinds of people across the top (staff, admins, guests, workloads), kinds of app down the side (normal, sensitive, admin). Each box gets one rule. An **empty box is a gap** (course advice).

- **Review exclusions first.** Old exceptions are where attackers get in.
- **Sign-in risk** ("is this really you now?") → MFA.
- **User risk** ("is this account already stolen?") → risk remediation or password change.
- **"Cut access right now"** → [[Continuous Access Evaluation|CAE]], not shorter token lifetimes.
- **Nobody answers an access review?** Set it to **remove** access.

→ [[Conditional Access Design and Deployment]], [[Identity Protection]]

**Secrets, best to worst:** no secret at all (managed identity) → secret in [[Key Vault]], read at run time → a certificate that renews by itself → a password in a config file.

---

## From a Law to a Proof

```mermaid
flowchart LR
    A["Law or standard"] --> B["Result it wants"] --> C["Control"] --> D["Setting"] --> E["Proof"] --> F["Owner"]
```

| Step | Example |
| --- | --- |
| Law | "Protect customer records from unauthorized access" |
| Result | Only approved staff can open them |
| Control | Strong sign-in and time-limited access |
| Setting | Conditional Access, PIM |
| Proof | Sign-in logs, access review results |
| Owner | A named person, not "IT" |

- **Without proof and an owner it's only an intention.**
- **Policy rollout: audit → fix what's wrong → deny.** Starting with Deny breaks deployments.
- **Exemption:** choose **Waiver** (risk accepted) or **Mitigated** (solved another way), and add an **expiry date**.

→ [[Azure Policy]], [[Purview Compliance Manager]]

---

## Residency vs. Sovereignty

| | **Residency** | **Sovereignty** |
| --- | --- | --- |
| Question | Where are the bytes? | Whose law applies, and who could open them? |
| Main control | **Allowed locations** policy | **Your own keys**, limits on operator access |
| Services | [[Azure Policy]] | [[Key Vault]] Managed HSM, external keys, [[Customer Lockbox]], [[Confidential Computing Enclaves]] |
| Often forgotten | **Backups, logs, support data** | Support staff in another country |

**"Data must stay in the country"** → region policy. **"The provider must not be able to read it"** → keys and operator access. A region policy alone fails the second one.

**Retention has two edges.** Too short breaks a law. Too long breaks privacy law and gives an attacker more to steal.

---

## Exam Tips

- "Four analysts" in the story → fewer log sources and more automation, not another tool.
- "Prove we meet the standard" → evidence and compliance reports, not a new control.
- "Factory controllers" → ATT&CK **ICS** matrix. Office and cloud → **Enterprise**. Phones → **Mobile**. See [[Attack Chain Models]].

---

## Related

- [[CertCrush Course]]
- [[Answering Design Questions]]
- [[CertCrush Domain 1 - Best Practices]]
- [[CertCrush Domain 3 - Infrastructure]]
- [[Compliance and Privacy]]
- [[Identity as the Security Perimeter]]

## References

- [CertCrush, Domain 2](https://www.youtube.com/watch?v=QphWoHyxTbU&t=6722s): YouTube
- [Choose the right authentication method](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/choose-ad-authn): Microsoft Learn
- [Azure Policy exemption structure](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure): Microsoft Learn
- [Continuous access evaluation](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation): Microsoft Learn
