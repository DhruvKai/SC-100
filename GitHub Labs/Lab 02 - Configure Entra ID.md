---
tags:
  - sc100
  - lab
type: lab
status: needs-verification
domain:
  - ops-identity-compliance
source: https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/02-LAB_SC_100_Lab2_Ex1_Entra_ID_policies.md
---

# Lab 02 — Configure Entra ID (App Consent and Authentication Strength)

> [!IMPORTANT]
> - **Limit app consent:** user consent **only for verified publishers + low-impact permissions**, plus the **admin consent workflow** for everything else.
> - **No SMS/voice for one app** → **custom authentication strength** in a Conditional Access policy. **No SMS for anyone** → turn SMS off in the **Authentication methods policy**.
> - The built-in **MFA** strength still allows SMS. **Passwordless** and **phishing-resistant** strengths don't.
> - **Exam trap:** The built-in **MFA strength still allows SMS**. To exclude SMS for one app, build a **custom** strength.

**Lab:** 20 min · Entra admin center · [source](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/02-LAB_SC_100_Lab2_Ex1_Entra_ID_policies.md)

## Scenario

After acquiring Tailwind Traders, Contoso wants to harden Entra ID. Users currently consent to any third-party app. The security team also wants to stop SMS- and voice-based MFA for sensitive access because of SIM-swap and interception attacks.

---

## Questions

### Q1 (choose three)
Users must be able to consent only to **low-risk permissions** for apps from **verified publishers**. For anything else, they must be able to **ask an administrator**. Which three actions should you perform? Each correct answer is part of the solution.

- A. Classify selected permissions as low impact (permission classifications)
- B. Set user consent to "Allow user consent for apps from verified publishers, for selected permissions"
- C. Set user consent to "Do not allow user consent"
- D. Enable admin consent requests and select reviewers
- E. Enable app instance property lock
- F. Create a Conditional Access policy that targets "User actions: Register security information"

### Q2 (hot area)
| Requirement | Options |
| --- | --- |
| 1. Users must not use SMS or voice **when signing in to the HR app**. Other apps may still allow SMS | Authentication methods policy / Custom authentication strength in CA / Security defaults / Per-user MFA |
| 2. SMS must not be usable as an authentication method **anywhere in the tenant** | Authentication methods policy / Custom authentication strength in CA / Security defaults / Per-user MFA |

### Q3 (single answer)
Which **built-in** authentication strength still allows **password + SMS**?

- A. Phishing-resistant MFA
- B. Passwordless MFA
- C. Multifactor authentication
- D. None of them

### Q4 (yes/no)
| Statement | Yes | No |
| --- | --- | --- |
| 1. "Verified publisher" means Microsoft has security-tested the application. | | |
| 2. A reviewer in the admin consent workflow can approve any request, whatever admin roles they hold. | | |
| 3. With "verified publishers, selected permissions", a user can't consent to an unverified app even for low-impact permissions. | | |

---

## Solutions

### Q1 — **A, B, D**
- **A** defines what "low risk" means (only low-impact classification is available). **B** lets users consent within that boundary. **D** gives users a path to request everything else.
- C blocks all user consent, which is safer but breaks the "low-risk self-service" requirement. E protects an app's credentials from being changed in other tenants, so it's unrelated. F is about MFA registration.
- See [[Entra ID]] and [[OAuth 2.0 and OpenID Connect]] (consent and permissions).

### Q2 — **1 Custom authentication strength in CA · 2 Authentication methods policy**
- **Authentication strength** is scoped by Conditional Access: per app, per user group, per condition.
- **Authentication methods policy** decides which methods exist in the tenant at all.
- Security defaults and per-user MFA can't exclude specific methods.
- **Decided by:** "when signing in to X" (CA scope) vs. "anywhere in the tenant" (methods policy).
- See [[Authentication Methods and Strengths]].

### Q3 — **C. Multifactor authentication**
- The built-in **MFA** strength accepts any MFA combination, including password + SMS and password + voice. That's why the lab builds a custom **"Hardened MFA"** strength that removes SMS, voice and multi-use Temporary Access Pass.
- **Passwordless MFA** and **Phishing-resistant MFA** exclude SMS by design.

### Q4 — **No / No / Yes**
1. A verified publisher has a verified **Microsoft partner identity** (Microsoft Cloud Partner Program). It's not a security review of the app.
2. Reviewers can see requests, but to **approve** they need an admin role that can grant that consent (for example Cloud Application Administrator for delegated permissions). Without one, they can only deny or block. *(See Verification Flag.)*
3. Both conditions must be true: verified publisher **and** a low-impact permission. Otherwise the user sees the request-approval path.

---

## How to solve the lab

| Task | Where | What you do | Architect's reason |
| --- | --- | --- | --- |
| 1a | **Enterprise apps → Consent and permissions → Permission classifications** | Add the suggested permissions as **low** | Defines the self-service boundary |
| 1b | **User consent settings** | "Allow user consent for apps from verified publishers, for selected permissions" | Microsoft's recommended setting: blocks illicit consent grants from unknown apps |
| 1c | **Admin consent settings** | Admin consent requests **Yes**, add reviewers | Users get a request path instead of shadow workarounds |
| 2 | **Authentication methods → Authentication strengths → New** | "Hardened MFA": phishing-resistant + passwordless + MFA, **minus** Password+SMS, Password+Voice, Federated single factor+SMS/Voice, TAP (multi-use) | A reusable strength for CA (used in [[Lab 03 - Conditional Access]]) |

## Lab gotchas

- The authentication strength does nothing on its own. It applies only when a **Conditional Access** policy requires it (Lab 03, Task 5).
- Removing **multi-use TAP** matters: a long-lived TAP is effectively a password plus nothing.

## Related

- [[GitHub Labs]]
- [[Lab 03 - Conditional Access]]
- [[Authentication Methods and Strengths]]
- [[Conditional Access]]
- [[Entra ID]]
- [[Identity Protection]]

## Verification Flag

- **Admin consent reviewer approval rights:** check the current Learn page for which roles can approve delegated vs. application permission requests.
