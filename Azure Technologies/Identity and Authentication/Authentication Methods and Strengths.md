---
tags:
  - sc100
type: service
domain:
  - ops-identity-compliance
aliases:
  - Authentication strength
  - Authentication strengths
  - Phishing-resistant MFA
  - Passwordless authentication
  - Passkeys
---

# Authentication Methods and Strengths

> [!IMPORTANT]
> - **Not all MFA is equal.** A text message can be phished. A passkey can't.
> - **Phishing-resistant = passkey (FIDO2), Windows Hello for Business, or certificate.** Authenticator push is **not**.
> - **Authentication strength = a Conditional Access setting that says which methods are good enough.**
> - **Exam trap:** **Passwordless isn't always phishing-resistant.** Authenticator phone sign-in is passwordless, but it can still be tricked.

## Purpose

Which sign-in methods Entra ID supports, and how to require the strong ones where it matters.

---

## The Three Built-in Strengths

| Method | MFA | Passwordless MFA | Phishing-resistant MFA |
| --- | --- | --- | --- |
| Passkey / FIDO2 security key | ✅ | ✅ | ✅ |
| Windows Hello for Business, platform credential | ✅ | ✅ | ✅ |
| Certificate-based authentication (multifactor) | ✅ | ✅ | ✅ |
| Microsoft Authenticator **phone sign-in** | ✅ | ✅ | ❌ |
| Temporary Access Pass | ✅ | ❌ | ❌ |
| Password + push, code or text message | ✅ | ❌ | ❌ |

- You can also build a **custom** strength. Built-in ones can't be changed.
- Don't combine **Require MFA** and **Require authentication strength** in one policy. It isn't supported.
- Conditional Access runs **after** the first sign-in step, so a user may still type a password before being asked for the stronger method.

## How a User Gets the First Strong Method

**Temporary Access Pass**: a time-limited code an admin issues, so the user can sign in and register a passkey without using a password.

---

## Why Architects Choose It

- Phishing-resistant methods remove the two easy wins for attackers: stolen passwords and tricked approvals.
- Strength is set **per scenario**: strict for admins, lighter for low-risk apps.
- It works for guests too, together with cross-tenant access settings.

## When to Use

- Administrators: phishing-resistant.
- Sensitive apps, or sensitive actions inside an app (authentication context).
- Rolling out passwordless sign-in.

## When NOT to Use

- Legacy apps that only speak LDAP or Kerberos → [[Microsoft Entra Domain Services]].
- Apps signing in without a person → [[Managed Identities]] or [[Workload Identity Federation]].
- Deciding whether a sign-in is risky → [[Identity Protection]].

---

## Exam Tips

- "Phishing-resistant" → **passkey (FIDO2), Windows Hello for Business, or certificate**. Reject Authenticator push, SMS and voice.
- "Admins must use a specific method" → Conditional Access with **authentication strength**.
- "New user has no password and must register a passkey" → **Temporary Access Pass**.
- "Smart cards are already in use" → **certificate-based authentication**.
- Authentication strength needs **Entra ID P1**, because it's part of Conditional Access.

## AZ-500 Overlap

You know MFA and Conditional Access. SC-100 asks which method fits which user and why.

## What's New in SC-100

- Design by strength, not by "MFA on or off".
- Link it to [[Zero Trust]]: verify explicitly, with a method as strong as the risk deserves.

---

## Common Exam Confusion

| Compare | Difference |
| --- | --- |
| **Require MFA vs. authentication strength** | Any MFA method vs. only the methods you name. |
| **Passwordless vs. phishing-resistant** | No password typed vs. can't be tricked by a fake site. Authenticator phone sign-in is the first but not the second. |
| **Authentication methods policy vs. authentication strength** | Which methods people **may use** in the tenant vs. which ones **this access** accepts. |
| **Windows Hello for Business vs. FIDO2 key** | Tied to one device vs. a key you carry between devices. |

---

## Keywords

- Passkey, FIDO2, Windows Hello for Business, certificate-based authentication
- Phishing-resistant, passwordless, Temporary Access Pass
- Authentication strength, authentication context

---

## Related Services

- [[Lab 02 - Configure Entra ID]] — practice questions from the official SC-100 GitHub lab
- [[Privileged Account Hardening]] — phishing-resistant strength for admins and at PIM activation
- [[Authentication Context]]
- [[Conditional Access Policy Components]]
- [[Conditional Access]]
- [[Identity Protection]]
- [[Securing Privileged Access]]
- [[Entra ID]]
- [[PIM]]
- [[Zero Trust]]
- [[Trusted Platform Module (TPM)]]
- [[External Identities (B2B and B2C)]]

---

## References

- [Authentication strengths](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths) — Microsoft Learn
- [Authentication methods overview](https://learn.microsoft.com/en-us/entra/identity/authentication/overview-authentication) — Microsoft Learn
- [[Exam Objectives]]
