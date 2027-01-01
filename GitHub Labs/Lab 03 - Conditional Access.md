---
tags:
  - sc100
  - lab
type: lab
domain:
  - ops-identity-compliance
source: https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/03-LAB_SC_100_Lab2_Ex2_Conditional_Access.md
---

# Lab 03 — Conditional Access

> [!IMPORTANT]
> - **"Block access outside the corporate network"** = Users: All (exclude break-glass) · Resources: All · Network: include **Any**, exclude **All trusted** · Grant: **Block**.
> - **Test first:** **report-only** mode, or a **pilot group**, then all users. Never "all users, on" on day one.
> - **One policy can't require both "MFA" and "authentication strength".** Use separate policies.
> - **Exam trap:** Block "All users" without excluding **emergency accounts**, and you can lock everyone out.

**Lab:** 40 min · Entra admin center · [source](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/03-LAB_SC_100_Lab2_Ex2_Conditional_Access.md)

## Scenario

Regulations require that Contoso staff use Microsoft 365 only from the corporate network. Salesforce holds sensitive customer data and must use strong MFA without SMS. The "Hardened MFA" strength from Lab 02 already exists.

---

## Questions

### Q1 (single answer)
You need to define "the corporate network" so that Conditional Access can use it. Contoso's offices egress through known public IP ranges. What should you create?

- A. A countries/regions named location
- B. An IP ranges named location marked as trusted
- C. MFA trusted IPs in the legacy per-user MFA settings
- D. A Conditional Access filter for devices

### Q2 (hot area)
Complete the policy that blocks access to all cloud apps from outside the corporate network.

| Setting | Options |
| --- | --- |
| Users | All users / All users, excluding emergency access accounts / Directory roles only |
| Target resources | All resources / Office 365 only / Microsoft Admin Portals |
| Network: Include | Any network or location / All trusted networks / Selected networks |
| Network: Exclude | None / All trusted networks and locations / Any network |
| Grant | Block access / Require MFA / Require compliant device |

### Q3 (choose two)
Before you enforce the policy company-wide, you must confirm it won't lock users out. Which two approaches should you use?

- A. Turn the policy on in **report-only** mode and review sign-in logs and Conditional Access insights
- B. Turn the policy on for all users and watch the sign-in logs
- C. Scope the policy to a pilot group, validate, then widen the scope
- D. Disable continuous access evaluation during the test
- E. Enable security defaults during the test

### Q4 (single answer)
If a user's IP address leaves the trusted range **mid-session** (for example a stolen token replayed from home), access to Exchange and SharePoint must stop **immediately**, not when the token expires. What should you configure?

- A. Sign-in frequency of 1 hour
- B. Continuous access evaluation: **strictly enforce location policies**
- C. Persistent browser session: never persistent
- D. Require compliant device

### Q5 (yes/no)
| Statement | Yes | No |
| --- | --- | --- |
| 1. A single CA policy can use both "Require multifactor authentication" and "Require authentication strength". | | |
| 2. If two CA policies apply to a sign-in, each requiring a different authentication strength, the user must satisfy both. | | |
| 3. To target Salesforce in a CA policy, Salesforce must use Microsoft Entra ID for sign-in (an enterprise app with SSO). | | |

---

## Solutions

### Q1 — **B. IP ranges named location, marked trusted**
- Named locations are what CA conditions reference. **Marking it trusted** lets you use "All trusted networks and locations" and lowers sign-in risk in [[Identity Protection]].
- A is too coarse (a whole country). C is the legacy MFA setting, not a CA object. D filters devices, not networks.
- If the scenario uses **Global Secure Access**, the modern answer is the **compliant network** condition. See [[Global Secure Access]].

### Q2 — **All users excluding emergency access · All resources · Include Any · Exclude All trusted · Block**
- The include-Any / exclude-trusted pattern blocks everything **except** the trusted network.
- **Emergency access exclusion** is mandatory in any block-all design. The lab excludes the current admin for the same reason.
- See [[Conditional Access Policy Components]] and [[Conditional Access Design and Deployment]].

### Q3 — **A, C**
- **Report-only** evaluates and logs without enforcing. **Pilot scope** is what the lab does (a single test user, then all users).
- B is how lockouts happen. D and E have nothing to do with testing.

### Q4 — **B. CAE strict location enforcement**
- [[Continuous Access Evaluation]] lets CAE-aware resources (Exchange, SharePoint, Teams, Graph) re-check location **during** the session. Strict mode enforces on the IP the **resource** sees.
- A only shortens the re-auth interval. C is about browser cookies. D is a device control.
- **Watch out:** strict mode blocks users whose resource-seen IP isn't in the named location (split tunnels, proxies). Every egress IP must be listed.

### Q5 — **No / Yes / Yes**
1. The portal rejects that combination. The built-in MFA strength equals the MFA grant, so use **one** of them per policy.
2. All applicable policies must be satisfied, including every required strength.
3. CA protects apps that authenticate through Entra ID. The lab picks **Salesforce** from the enterprise app list.

---

## How to solve the lab

| Task | What you do | Architect's reason |
| --- | --- | --- |
| 1 | **Conditional Access → Named locations → IP ranges location** "Trusted Contoso network", `x.x.x.x/32`, **Mark as trusted** | CIDR notation is required |
| 2 | New policy, **one test user**, All resources, Network include Any / exclude All trusted, **Block**, Session: **CAE strictly enforce location** | Limited blast radius during testing |
| 3 | Sign in as the test user, then check **Sign-in logs → Conditional Access tab** (user matched, resource matched, network **not matched** = allowed) | Prove the policy logic before rollout |
| 4 | Change Users to **All users** and **exclude the current admin** | Break-glass protection |
| 5 | New policy: Salesforce, grant **Require authentication strength → Hardened MFA** | Stronger MFA where the data is sensitive |

## Lab gotchas

- The lab tests with one user instead of **report-only**. On the exam, report-only + What If is the textbook answer for "test without impact".
- Task 5 skips testing. In real life, pilot that policy too.
- CA requires **Entra ID P1**. See [[Microsoft 365 Licensing]].

## Related

- [[GitHub Labs]]
- [[Lab 02 - Configure Entra ID]]
- [[Conditional Access]]
- [[Conditional Access Policy Components]]
- [[Conditional Access Design and Deployment]]
- [[Continuous Access Evaluation]]
- [[Authentication Methods and Strengths]]
