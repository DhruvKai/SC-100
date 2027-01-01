---
tags:
  - sc100
  - lab
type: lab
domain:
  - infrastructure
  - apps-data
source: https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/06-LAB_SC_100_Lab2_Ex4_Shadow_IT.md
---

# Lab 06 — Shadow IT (Defender for Cloud Apps + Defender for Endpoint)

> [!IMPORTANT]
> - **Discover cloud apps used from managed devices, on or off the corporate network, with no log collector** → **MDE integration with Defender for Cloud Apps**.
> - **Block unsanctioned apps on those devices** → tag **Unsanctioned** + MDCA **Enforce app access** + MDE **network protection in block mode** (custom network indicators on).
> - **Automate it** → an **app discovery policy** with the governance action **Tag app as unsanctioned**.
> - **Exam trap:** Tagging an app **Unsanctioned** blocks nothing until **network protection** is in **block mode**.

**Lab:** 30 min · Defender portal · [source](https://github.com/MicrosoftLearning/SC-100-Microsoft-Cybersecurity-Architect/blob/master/Instructions/Labs/06-LAB_SC_100_Lab2_Ex4_Shadow_IT.md)

## Scenario

Contoso's departments adopted their own SaaS apps over the years, and hybrid work added personal productivity apps. IT can't see what's in use. You must discover the apps, judge their risk, block unsafe ones, and keep blocking new unsafe apps automatically.

---

## Questions

### Q1 (single answer)
You need visibility of cloud app use from **Contoso-managed Windows devices**, including when users work from home, **without deploying log collectors**. What should you do?

- A. Deploy a Docker log collector that ingests firewall logs
- B. Turn on the Microsoft Defender for Cloud Apps integration in Defender for Endpoint advanced features
- C. Connect each SaaS app with an app connector
- D. Route all sessions through Conditional Access app control

### Q2 (yes/no)
To **block** unsanctioned apps on MDE-onboarded devices automatically:

| Statement | Yes | No |
| --- | --- | --- |
| 1. The app must be tagged **Unsanctioned** in Defender for Cloud Apps. | | |
| 2. Defender for Endpoint **network protection** must be in **block** mode on the devices. | | |
| 3. A log collector must be deployed for the block to work. | | |

### Q3 (single answer)
Any **newly discovered** app with a risk score of 0–4 must be unsanctioned automatically, with an alert. What should you create?

- A. A session policy
- B. An access policy
- C. An app discovery policy with the governance action "Tag app as unsanctioned"
- D. A cloud discovery anomaly detection policy

### Q4 (single answer)
For a medium-risk app, users should see a **warning** but be able to continue. Which tag should you apply?

- A. Sanctioned
- B. Unsanctioned
- C. Monitored
- D. Custom tag "Risky"

### Q5 (single answer)
A branch office has **unmanaged** devices that will never get Defender for Endpoint. All their traffic leaves through a firewall. How do you get shadow IT visibility there?

- A. You can't. Discovery needs MDE.
- B. Upload or stream firewall/proxy logs to Cloud Discovery (log collector or a secure web gateway integration)
- C. Use Intune app protection policies
- D. Use Defender for Cloud CSPM

---

## Solutions

### Q1 — **B. MDE integration**
- MDE reports cloud traffic from the endpoint itself, so it works **anywhere** the device goes. Log collectors only see traffic through the corporate firewall.
- C governs **sanctioned** apps via API, not discovery. D is real-time session control, also for sanctioned apps.
- See [[SaaS Application Discovery and Control]].

### Q2 — **Yes / Yes / No**
- Tagging Unsanctioned (with **Enforce app access** on in MDCA) pushes the app's domains to MDE as **custom indicators** set to block. **Network protection in block mode** enforces them. Audit mode only gives visibility.
- No log collector is needed. That's the point of the MDE integration.
- See [[Defender for Endpoint Web Protection]].

### Q3 — **C. App discovery policy**
- App discovery policies match **discovered apps** by filters (risk score, category, user count) and can **tag them automatically**.
- Session and access policies are Conditional Access app control (in-session control). Anomaly detection flags unusual usage, not app risk.

### Q4 — **C. Monitored**
- **Monitored** = warn and allow bypass. **Unsanctioned** = block.

### Q5 — **B. Log-based Cloud Discovery**
- Firewall/proxy logs (snapshot upload or a continuous log collector) or a supported **secure web gateway** integration. [[Global Secure Access|Entra Internet Access]] is another option.

---

## How to solve the lab

| Task | What you do | Architect's reason |
| --- | --- | --- |
| 1 | Defender portal → **Settings → Endpoints → Advanced features → Microsoft Defender for Cloud Apps: On** | Endpoint-based discovery and enforcement |
| 2 | **Cloud apps → Cloud discovery → Discovered apps**: open apps, review **risk score** (0–10, weighted across general, security, compliance and legal factors) | Evidence-based sanctioning instead of gut feeling |
| 3 | Filter risk **0–4** → bulk select → **Tag as unsanctioned** | One-time clean-up |
| 4 | **Cloud app catalog → New policy from search**: risk 0–4, alert (daily limit 5), governance **Tag app as unsanctioned** | Continuous enforcement for new apps |

## Lab gotchas

- The lab's last line says "risk score of 5 or lower", but the filter is **0–4**. Trust the filter.
- The lab implies tagging alone blocks apps. In practice it also needs **Enforce app access** in MDCA and **network protection in block mode** on devices (Q2).
- Licensing: full Defender for Cloud Apps is in **E5** (or as an add-on). See [[Microsoft 365 Licensing]].

## Related

- [[GitHub Labs]]
- [[SaaS Application Discovery and Control]]
- [[Microsoft Defender for Endpoint]]
- [[Defender for Endpoint Web Protection]]
- [[Microsoft Defender XDR]]
- [[Global Secure Access]]
