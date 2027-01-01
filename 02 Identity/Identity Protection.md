---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
aliases:
  - Entra ID Protection
  - Leaked credentials
  - Leaked credentials detection
  - Sign-in risk
  - User risk
---
# Identity Protection

> [!IMPORTANT]
> - **User risk = this account may be stolen. Sign-in risk = this login looks wrong.**
> - User risk → **change the password**. Sign-in risk → **ask for MFA** or block.
> - **It only detects.** Conditional Access does the blocking.
> - Risk policies need **Entra ID P2**.
> - **Cloud sign-ins → Entra ID Protection. On-premises AD DS → [[Microsoft Defender for Identity|Defender for Identity]].**
> - **Exam trap:** Detecting risk isn't enough. The full answer also names the **Conditional Access policy** that acts on it.

## Purpose

The risk-detection engine behind Conditional Access's risk-based policies — Identity Protection scores **user risk** and **sign-in risk** from anomalous authentication signals; [[Conditional Access]] is the separate policy layer that actually *consumes* that score to allow, challenge, or block.

---

## Why Architects Choose It

- Detection and enforcement are deliberately separate products — the same prevent/detect split used everywhere else in this vault (CSPM/CWPP, AI-SPM/AI threat protection). Identity Protection detects; [[Conditional Access]] enforces. Neither alone closes the loop.
- ML-based detections catch patterns a static rule never would — leaked credentials surfacing in a breach dump, or a sign-in that's geographically impossible given the user's last known location.
- Two independent risk dimensions let policy be scoped precisely: a reused/leaked password (**user risk** — the identity itself may be compromised) is architecturally a different problem than one suspicious sign-in from an unfamiliar location (**sign-in risk** — this specific attempt looks off) — one policy for each, not a single blended signal.
- Gated behind **Microsoft Entra ID P2** — a real licensing/cost decision an architect has to size, not an assumed-available feature.

---

## Sign-In Risk and User Risk in Plain Words

Both scores come from **Microsoft Entra ID Protection**, the product this note covers (older name: Azure AD Identity Protection). It works out the score. [[Conditional Access]] reads the score and acts on it.

> [!TIP]
> **Think of a bank card.**
> - **Sign-in risk** = "this **payment** looks odd." The bank asks for your PIN.
> - **User risk** = "this **card** is stolen." The bank cancels it and sends a new one.
> - PIN = MFA. New card = new password.

| | **Sign-in risk** | **User risk** |
| --- | --- | --- |
| Question it asks | Is **this login** really the user? | Is **this account** in someone else's hands? |
| Judges | One sign-in | The person's identity, across all sign-ins |
| Typical clue | Anonymous IP, atypical travel, password spray | Leaked credentials |
| Can exist without a login? | No | **Yes.** A leaked password raises it before anyone tries it |
| Fix | **Pass MFA** | **Change the password** (after MFA) |
| Why that fix | A thief who only has the password can't pass MFA | The password itself is known, so it must stop working |
| Microsoft's recommended policy | **Medium or High** → require MFA | **High** → require risk remediation |
| Licence for the policy | Entra ID **P2** | Entra ID **P2** |

### One story, both risks

1. Maya uses her work password on a shopping site. The site is breached, and Microsoft finds her password online. → **User risk: High.** Nobody has tried to sign in yet.
2. An attacker tries the password through an anonymizing network. → **Sign-in risk** on that attempt.
3. The sign-in risk policy asks for MFA. The attacker can't pass it, so the sign-in fails.
4. Maya signs in from her usual laptop. **This login looks normal, but her user risk is still High.** She passes MFA and must set a new password.
5. The leaked password no longer works, and her **user risk is cleared**.

**The lesson:** steps 2 and 4 need different policies. Sign-in risk alone would stop this attacker but leave a stolen password in use.

### How one affects the other

- **Sign-in risk feeds user risk.** A risky sign-in that nobody deals with counts towards the user's risk level.
- **MFA clears sign-in risk, not a leaked password.**
- **All active detections count** towards the user's level, so one user can have several.
- **Stolen tokens are the exception.** Detections such as anomalous token and attacker in the middle aren't cleared because MFA was done. The user needs a secure password change with MFA.

### What Low, Medium and High mean

The level is **how sure Microsoft is**, not how much damage could follow.

| Level | Meaning |
| --- | --- |
| **High** | Microsoft is highly confident the account is compromised. **Leaked credentials** and **verified threat actor IP** are always High |
| **Medium** | Something is clearly unusual, with less certainty |
| **Low** | Slightly unusual. Ages out after six months. Medium and High stay until fixed or dismissed |

### Which detection belongs where?

> [!TIP]
> **Atypical travel = real-time. Impossible travel = offline** (from Defender for Cloud Apps). Leaked credentials are offline too.

| Detection | Risk | When it's found |
| --- | --- | --- |
| Anonymous IP address (Tor, anonymizing VPN) | Sign-in | Real-time |
| Atypical travel | Sign-in | Real-time |
| Unfamiliar sign-in properties | Sign-in | Real-time |
| Verified threat actor IP | Sign-in | Real-time |
| Password spray | Sign-in | Either |
| Impossible travel, new country | Sign-in | Offline |
| Malicious IP address | Sign-in | Offline |
| Suspicious inbox rules or forwarding | Sign-in | Offline |
| Anomalous token | **Either** risk type | Either |
| **Leaked credentials** | **User** | Offline |
| Attacker in the middle | **User** | Offline |
| Possible attempt to access a Primary Refresh Token | **User** | Offline |
| Anomalous user activity | **User** | Offline |
| User reported suspicious activity (reported an MFA prompt they didn't start) | **User** | Offline |

- **Real-time** = scored during the sign-in, so a policy can stop it.
- **Offline** = found afterwards (up to 48 hours). It can't stop that sign-in, only the next one. Never assume every risk is caught before access is given.

### Setting up the policies

| Rule | Why |
| --- | --- |
| **Two separate policies**, one per risk | Conditions in one policy are combined with **and**, so it would only apply when **both** risks are present. Microsoft says not to combine them |
| Build them in **Conditional Access** | The old risk policies inside ID Protection had a retirement date of **1 October 2026** |
| Get users **registered for MFA** first | A user who can't do MFA can't fix their own risk |
| Exclude **emergency access** accounts | A false alarm must not lock out the last admin |
| User risk: prefer **Require risk remediation** | Newer control that also covers **passwordless** users: it ends their sessions and makes them sign in again. **Require password change** is the older control and the classic exam answer |

### Guests and apps

| Who | How risk works |
| --- | --- |
| **B2B guest** | **User risk** is judged in the guest's **home** tenant. **Sign-in risk** is judged in **your** tenant. You can't dismiss or fix a guest's user risk, and Require risk remediation doesn't support guests |
| **App (service principal)** | Has its own **workload identity risk**. An app can't do MFA, so the policy **blocks** it. Needs **Workload Identities Premium** |

### If the question says…

| It says | Think |
| --- | --- |
| "Sign-in from an anonymous IP", "unusual location" | **Sign-in risk** → MFA |
| "Password found on the dark web", "credentials leaked" | **User risk** → password change |
| "Account likely compromised" | **User risk** |
| "Challenge suspicious sign-ins, don't block everyone" | **Sign-in risk** policy, Medium and High |
| "Let users fix it themselves, no help desk" | User risk policy + MFA and password reset registration |
| "Risk-based policy", tenant has **P1** | Under-licensed. Needs **P2** |
| "Pass-the-hash", "domain controller" | Neither. That's [[Microsoft Defender for Identity]] |
| "Employee is stealing files" | Neither. That's [[Insider Risk Management]] |

---

## What Happens Per Risk

```mermaid
flowchart TD
    Signals["Anomalous sign-in/identity signals"] --> Detect["Identity Protection:<br/>ML-based risk detections"]
    Detect --> UR["User risk score<br/>(Low/Medium/High)"]
    Detect --> SR["Sign-in risk score<br/>(Low/Medium/High)"]

    UR --> CA["Conditional Access:<br/>risk-based policy"]
    SR --> CA

    CA -->|User risk ≥ threshold| Remediate["Require risk remediation<br/>(secure password change)"]
    CA -->|Sign-in risk ≥ threshold| Challenge["Require MFA, or block"]
    CA -->|Below threshold| Allow["Allow access"]
```

- **Sign-in risk policy**: Medium or High → require MFA. Stricter organizations block High. It applies to that attempt, not the whole account.
- **User risk policy**: High → secure password change. Completing it clears the risk automatically. A self-service password reset clears it too.
- **Manual remediation** — an admin can confirm a user as compromised (escalating risk) or dismiss a detection as a false positive directly in the Identity Protection portal, independent of any automated policy.
- Detection without a consuming Conditional Access policy does nothing — same "sensor with no enforcement point" trap as an unpaired CSPM finding elsewhere in this vault.

---

## Leaked Credentials Detection

> [!TIP]
> - **Leaked credentials needs password hash sync (PHS), not pass-through authentication (PTA).** Microsoft can only match a leaked password against yours if Entra ID holds a hash of it. PTA and federation check the password on-premises, so Entra ID has nothing to compare.
> - **Using PTA or AD FS? Keep it, and turn on PHS alongside it.** Users still sign in through PTA or federation. The hashes are there for leaked-credential checks, and as a backup sign-in method.
> - **No hash, no match.**
> - **Find it = PHS. Fix it automatically = P2 user risk policy. Stop weak passwords being set at all = Entra Password Protection.**

### How it works

1. Microsoft collects leaked **username and password pairs** from the dark web, paste sites, security researchers, law enforcement and its own security teams.
2. It compares them with the **password hashes in Entra ID**. Cloud-only users are always covered. Synced users are covered **only if PHS is on**.
3. A match raises a **Leaked credentials** detection, which is **user risk**. It's an **offline** detection: it shows up after the fact, not during a sign-in.
4. A **user risk policy** (Conditional Access) makes the user do a secure password change at the next sign-in. Otherwise an admin resets the password or confirms the user as compromised.

- **Not retroactive**: only pairs Microsoft finds **after** PHS is turned on are checked. Older leaks aren't matched.
- Plaintext passwords aren't stored, and the found credential data is deleted shortly after processing.

### Which sign-in method gives leaked-credential detection?

| Identity / sign-in method | Detected? | What to do |
| --- | --- | --- |
| Cloud-only user | ✅ | Nothing extra |
| Hybrid user, **PHS** | ✅ | Nothing extra |
| Hybrid user, **PTA only** | ❌ | **Also enable PHS** (sign-in stays on PTA) |
| Hybrid user, **federation (AD FS) only** | ❌ | **Also enable PHS** (sign-in stays federated) |

### Prerequisites

| Need | Prerequisite |
| --- | --- |
| **Detection** for synced users | **PHS** enabled in [[Entra Connect and Cloud Sync\|Entra Connect Sync or Cloud Sync]] (both support it) |
| **Detection** for cloud-only users | Nothing: Entra ID already holds the hash |
| **See** the detection | The detection itself is **non-premium** (Free or P1), but the reports show limited detail. **P2** shows full detail and history |
| **Fix it automatically** | **Entra ID P2** + a **user risk** Conditional Access policy (require password change) |
| **User can self-remediate** | Users **registered for MFA and SSPR** beforehand: a secure password change asks for MFA first |
| **Hybrid user resets in the cloud** | **SSPR password writeback** (P1), so the new password reaches AD DS. With PHS on, the cloud reset clears the risk for the on-premises password too |
| **User changes the password on-premises** (Ctrl+Alt+Del) | Identity Protection setting **"Allow on-premises password change to reset user risk"**, which needs **PHS** |

### How to set it up

1. **Turn on PHS.** Entra Connect Sync: **Optional features → Password hash synchronization**. If sign-in uses PTA or federation, keep that sign-in method and only tick PHS. Cloud Sync: enable password hash sync in the configuration.
2. **Nothing to enable in Identity Protection.** The detection runs on its own once the hashes are in Entra ID.
3. **Get users registered** for MFA and SSPR (combined registration). For hybrid users, enable **password writeback**.
4. **(P2) Create a Conditional Access policy**: all users (exclude break-glass accounts) → condition **user risk = High** → grant **Require risk remediation** (it adds MFA and sign-in frequency **every time** by itself). Older equivalent: **require MFA + require password change**.
5. **Optional, for on-premises AD**: [[Microsoft Defender for Identity]] has a **password protection** page that shows leaked credentials, exposed passwords and weak password policies across AD DS, Entra ID and Okta. It needs a Defender for Identity licence **and** an Entra ID Protection licence.

### Don't confuse it with

| Feature | What it does | When it acts | Needs |
| --- | --- | --- | --- |
| **Leaked credentials** (this detection) | Finds a password that **has already leaked** online | **After** the leak (offline user risk) | **PHS** for synced users; **P2** to remediate automatically |
| **Entra Password Protection** | Blocks **weak or banned** passwords (global list + custom list of up to 1,000 terms) | **When the password is set or changed** | P1 for synced users; **DC agent + proxy** on-premises. See [[Securing Active Directory Domain Services (AD DS)]] |
| **[[Microsoft Defender for Identity]]** | Detects **attacks** on AD DS (pass-the-hash, Kerberoasting, DCSync) | During the attack | Sensors on domain controllers |

> [!TIP]
> - **Password Protection = the bouncer**: it stops a weak password getting in.
> - **Leaked credentials = the "wanted" poster**: it spots a password that's already out in the world.

---

## When to Use

- Designing risk-based Conditional Access — requiring MFA or blocking access based on sign-in risk, requiring password reset based on user risk.
- Automating remediation for compromised-looking sign-ins instead of manual SOC triage of every anomaly.
- Feeding "verify explicitly" in [[Zero Trust]] with a real risk signal, not just device/location.
- Validating whether an existing Conditional Access design actually consumes risk at all — a policy set with no risk-based rule is a common gap to flag.

---

## When NOT to Use

- As a replacement for MFA — it's a signal layered on top of authentication, not an authentication method itself.
- Assuming detection alone protects anything — without a Conditional Access policy consuming the score, a risk detection just sits in a report.
- Treating every High risk detection as requiring identical action — sign-in risk (this attempt) and user risk (this identity) call for different remediations (challenge vs. password reset), not one blanket response.

---

## License Requirements

- **Risk policies** (sign-in risk, user risk, built in [[Conditional Access]]), automatic remediation, the MFA registration policy, risk notifications, and the risk-export **Graph APIs** all require **[[Entra ID]] P2**.
- **Free and P1 are the same** for Identity Protection purposes: a *limited* **Risky users** report (medium/high risk only, no details drawer or history) and a *limited* **Risky sign-ins** report (no risk detail or level). P1 additionally shows a *limited* **Risk detections** report; Free shows none.
- So P1 lets you *see* some risk but not *act* on it automatically — the exam treats a P1 tenant needing risk-based policy as under-licensed. Full capability-by-tier table lives in [[Microsoft 365 Licensing]].
- Several detections are sourced from Defender products — **Microsoft 365 E5** covers the Defender for Cloud Apps / Office 365 / Endpoint signals (impossible travel, suspicious inbox rules, PRT abuse).

---

## Comparison

| Compare | Difference |
| --- | --- |
| User risk vs. sign-in risk | The **account** may be stolen vs. **this login** looks wrong. Full table in [Sign-In Risk and User Risk in Plain Words](#sign-in-risk-and-user-risk-in-plain-words). |
| Identity Protection vs. Conditional Access | Full breakdown already in [[Conditional Access]] — Identity Protection detects and scores risk; Conditional Access is the policy engine that consumes the score to grant, challenge, or block. Not repeated here. |
| Leaked credentials vs. Entra Password Protection | Leaked credentials **finds** a password already exposed online and raises user risk; needs **PHS** for synced users. Password Protection **blocks** weak or banned passwords when they're set; needs the DC agent and proxy on-premises. |
| Real-time vs. offline risk detection | Real-time detections (anonymous IP, unfamiliar sign-in properties, atypical travel) can be acted on within the sign-in flow. Offline detections (leaked credentials, impossible travel) are computed afterwards and can't prevent the original sign-in, only later ones. |
| **Atypical travel vs. impossible travel** | Atypical: Entra's own detection, **real-time**, P2. Impossible: from **[[Microsoft Defender\|Defender for Cloud Apps]]**, **offline**, needs that license as well (or Microsoft 365 E5). |
| **Entra ID Protection vs. [[Microsoft Defender for Identity]]** | **Cloud** sign-in and user risk, scored by Entra ID and used by Conditional Access, vs. attacks on **on-premises AD DS**, seen by sensors on domain controllers and sent to the SOC. Hybrid organizations need both. Full side-by-side in [[Microsoft Defender for Identity]]. |

---

## AZ-500 Review

AZ-500 already covers enabling Identity Protection, configuring individual risk policies, and reading the risk detections report at a configuration level. SC-100 adds: architecting Identity Protection as the detection half of a detect/enforce pair with Conditional Access (not a standalone control), sizing the P2 licensing decision, and treating risk-based policy design as part of the broader Zero Trust "verify explicitly" architecture rather than an isolated identity feature.

---

## What's New for SC-100

- Treat Identity Protection and Conditional Access as one detect/enforce architecture, explicitly — the same pattern as CSPM/CWPP and AI-SPM/AI threat protection elsewhere in this vault, applied to identity risk.
- Distinguish user risk (identity-level, persistent) from sign-in risk (attempt-level, per-session) as two separate exam-tested policy targets, not one blended "risk" concept.
- Know P1 vs. P2 licensing as an explicit architecture/cost decision — baseline Conditional Access is P1; risk-based policies and Identity Protection itself require P2, the same gate as [[PIM]].
- Tie risk-based Conditional Access design back into [[Zero Trust]]'s "verify explicitly" principle for identity-layer evaluation.

---

## Exam Tips

- A scenario needing Identity Protection/risk-based Conditional Access but only licensing Entra ID P1 is under-licensed — P2 is required.
- "Hybrid users sign in with **pass-through authentication**. Detect leaked credentials" → **also enable password hash sync**. Sign-in stays on PTA. The same applies to AD FS federation.
- "Leaked credentials detection is enabled but old breaches aren't flagged" → expected. Only leaks found **after** PHS was enabled are matched.
- "Stop users choosing weak or company-name passwords" → **Entra Password Protection**, not leaked credentials detection.
- Identity Protection alone ("we detect risk") without a paired Conditional Access policy is an incomplete architecture — the exam expects the enforcement half named too.

---

## Common Exam Confusion

- **Identity Protection vs. Conditional Access** — detection/scoring vs. policy enforcement; see [[Conditional Access]] for the full comparison.
- **Real-time vs. offline detections** — some block the current attempt, others only inform future ones.
- **Leaked credentials vs. Entra Password Protection**: finds a password that has already leaked (needs PHS) vs. blocks a weak password when it's set (DC agent + proxy on-premises). Table in the Leaked Credentials Detection section.
- **PHS vs. PTA for leaked credentials**: only PHS puts a hash in Entra ID to compare. With PTA or federation, add PHS alongside.
- **Entra ID Protection vs. Defender for Identity** — cloud logins vs. on-premises domain controllers. Kerberos, NTLM or "lateral movement" in the question → Defender for Identity.

---

## Keywords

- Microsoft Entra ID Protection
- User risk vs. sign-in risk
- Risk levels: Low, Medium, High
- Leaked credentials, atypical travel, anonymous IP, malicious IP, password spray
- Password hash synchronization (PHS) required for leaked credentials; PTA / federation + PHS alongside
- "Allow on-premises password change to reset user risk", password writeback, secure password change
- Entra Password Protection (banned password list) vs. leaked credentials detection
- Risk-based Conditional Access policy, Require risk remediation, secure password change
- Workload identity risk, B2B guest risk (home tenant vs. resource tenant)
- Self-service password reset (SSPR)
- Entra ID P1 vs. P2 licensing
- Risky users report, risky sign-ins report, risk detections report
- "Limited information" / no risk detail or level (Free & P1)
- Risk policies require P2; P1 reporting only
- Real-time vs. offline risk detection

---

## Related Services

- [[Continuous Access Evaluation]]
- [[Conditional Access Policy Components]]
- [[Conditional Access]]
- [[Entra Connect and Cloud Sync]] — where PHS is turned on (needed for leaked credentials)
- [[Securing Active Directory Domain Services (AD DS)]] — Entra Password Protection on domain controllers
- [[Entra ID]]
- [[Zero Trust]]
- [[PIM]]
- [[Securing Privileged Access]]
- [[Identity and Access Management (IAM)]]
- [[Identity as the Security Perimeter]]
- [[Microsoft 365 Licensing]]
- [[Authentication Methods and Strengths]]
- [[External Identities (B2B and B2C)]] — guests, whose user risk belongs to their home tenant
- [[Insider Risk Management]] — the right person doing wrong things, not a stolen account

---

## References

- [What is Identity Protection?](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection) — Microsoft Learn
- [Risk detections reference](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-risks) — Microsoft Learn
- [Risk detection types and levels](https://learn.microsoft.com/en-us/entra/id-protection/concept-risk-detection-types) — Microsoft Learn (checked 2026-12-28)
- [Risk-based access policies](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-policies) — Microsoft Learn (checked 2026-12-28)
- [Configure and enable risk policies](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies) — Microsoft Learn (checked 2026-12-28)
- [Remediate risks and unblock users](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-remediate-unblock) — Microsoft Learn (checked 2026-12-28)
- [ID Protection and B2B users](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-b2b) — Microsoft Learn (checked 2026-12-28)
- [Securing workload identities](https://learn.microsoft.com/en-us/entra/id-protection/concept-workload-identity-risk) — Microsoft Learn (checked 2026-12-28)
- [Microsoft Entra ID Protection FAQ](https://learn.microsoft.com/en-us/entra/id-protection/id-protection-faq) — Microsoft Learn (leaked credentials, PHS, not retroactive)
- [Authentication for Microsoft Entra hybrid identity solutions](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/choose-ad-authn) — Microsoft Learn (PHS needed for the leaked credentials report whatever the sign-in method)
- [What is password hash synchronization?](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-phs) — Microsoft Learn
- [Password protection in Microsoft Defender](https://learn.microsoft.com/en-us/defender-for-identity/password-protection) — Microsoft Learn
- [Microsoft Entra Password Protection](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-password-ban-bad-on-premises) — Microsoft Learn
- [[Exam Objectives]]
