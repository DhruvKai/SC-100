---
tags:
  - sc100
type: concept
domain:
  - ops-identity-compliance
aliases:
  - CTI
  - MDTI
  - ISAC
---
# Threat Intelligence

> [!IMPORTANT]
> - **Threat intelligence = what others already know about attackers, used to spot them in your own logs.**
> - **STIX = the language. TAXII = the delivery van.**
> - **ISAC = a neighborhood watch for one industry.**
> - **You fetch it → TAXII connector. Someone sends it to you → Upload API. It's Microsoft's → Defender Threat Intelligence connector.**
> - **Exam trap:** "Does this campaign affect us?" → **Threat Analytics** (a report), not a threat intelligence connector (data).

## Purpose

Decide where threat intelligence comes from, how it gets into [[Microsoft Sentinel]], and how it's used to catch attackers.

---

## Start here: one simple story

1. Attackers hit another retailer using the domain `bad-invoice.example`.
2. That retailer tells its industry group, the **ISAC**.
3. The ISAC adds the domain to its feed. The feed is written in **STIX** and served over **TAXII**.
4. Your Sentinel fetches the feed with the **TAXII connector**.
5. A Sentinel **analytics rule** compares the feed with your DNS logs.
6. One of your PCs looked up that domain, so Sentinel creates an **incident**.

You caught the attack because someone else was hit first. That's the whole point of threat intelligence.

```mermaid
flowchart LR
    A["1. Sources<br/>ISAC, Microsoft,<br/>your own platform"] --> B["2. Way in<br/>a connector<br/>or the Upload API"]
    B --> C["3. Stored in Sentinel<br/>as STIX objects"]
    C --> D["4. Rule compares it<br/>with your logs"]
    D --> E["5. Match =<br/>incident"]
```

---

## Acronyms

The first nine matter most for the exam.

| Acronym | Stands for | Plain meaning |
| --- | --- | --- |
| **CTI** (or TI) | Cyber Threat Intelligence | What's known about attackers and their methods |
| **IOC** | Indicator of Compromise | A trace of an attack: a bad IP, domain, URL or file hash. Often just called an "indicator". |
| **TTPs** | Tactics, Techniques and Procedures | How the attacker behaves |
| **STIX** | Structured Threat Information Expression | The standard **format** for writing intelligence down |
| **TAXII** | Trusted Automated Exchange of Intelligence Information | The standard **protocol** for delivering it over HTTPS |
| **ISAC** | Information Sharing and Analysis Center | An industry group whose members share threat information |
| **TIP** | Threat Intelligence Platform | A product that collects feeds, cleans them and passes them on |
| **TLP** | Traffic Light Protocol | A label that says who you may share it with |
| **MDTI** | Microsoft Defender Threat Intelligence | Microsoft's own intelligence, now inside Defender XDR and Sentinel |
| **ATT&CK** | Adversarial Tactics, Techniques, and Common Knowledge | MITRE's public list of attacker behavior. See [[Attack Chain Models]]. |
| **APT** | Advanced Persistent Threat | A skilled attacker group that stays hidden for a long time |
| **IOA** | Indicator of Attack | Behavior that shows an attack is happening **now**. An IOC is evidence left behind. |
| **C2** (or C&C) | Command and Control | The server an attacker uses to control infected machines |
| **OSINT** | Open-Source Intelligence | Intelligence from public sources |
| **MISP** | Malware Information Sharing Platform | A free, open-source TIP |
| **MSTIC** | Microsoft Threat Intelligence Center | Microsoft's team that tracks attacker groups |
| **CERT** | Computer Emergency Response Team | A team that responds to incidents, often for a whole country |
| **MISA** | Microsoft Intelligent Security Association | Security vendors that work with Microsoft |
| **SIEM** | Security Information and Event Management | Collects logs and finds attacks in them: [[Microsoft Sentinel]] |
| **XDR** | Extended Detection and Response | Detects attacks on devices, email, identities and apps: [[Microsoft Defender XDR]] |
| **SOC** | Security Operations Center | The team that handles the alerts. See [[Security Operations]]. |

> [!TIP]
> - **STIX vs. TAXII: the X in STIX is for eXpression (how it's written). TAXII is like a taxi (how it travels).**
> - **ISAC = people. TIP = product. TAXII = protocol.**

**What STIX can describe:** indicator, threat actor (who), attack pattern (how, mapped to MITRE ATT&CK), identity (the victim), and the relationships between them.

---

## ISAC explained

**ISAC = Information Sharing and Analysis Center.** Companies in the same industry warn each other about attacks through it.

- It's an **organization you join**. It isn't a Microsoft product, a tool or a protocol.
- Usually **non-profit** and set up by the companies in that industry.
- It collects threat information, analyzes it and sends it out to members.
- The idea dates from a 1998 US directive (PDD-63) asking each critical infrastructure sector to share threat information.

**Why it's useful:** attackers often reuse the same tricks across one industry. What hit another retailer yesterday may hit you today.

| Industry | ISAC |
| --- | --- |
| Banking and finance | **FS-ISAC** |
| Healthcare | **Health-ISAC** (H-ISAC) |
| Retail and hospitality | **RH-ISAC** |
| Electricity | **E-ISAC** |
| US state and local government | **MS-ISAC** |
| IT companies | **IT-ISAC** |

### How you connect an ISAC to Sentinel

1. **Join** the ISAC. Members get the credentials for its feed.
2. Get the **API root URL** and **Collection ID** of its TAXII server.
3. Enter them in the **Threat Intelligence – TAXII** connector.
4. Turn on the **TI map** rule templates, which compare the indicators with your logs.

- FS-ISAC also needs Sentinel's IP addresses on its allowlist. Most TAXII servers don't.
- Check the **TLP** label before you pass anything on.

> [!TIP]
> - **When a question says "ISAC", read it as "an outside feed that isn't Microsoft's".**
> - **ISAC + TAXII server → TAXII connector.**
> - **ISAC indicators matched against logs → TI map rules. Matching analytics only uses Microsoft's indicators.**

**ISAC vs. similar names**

| Name | What it is |
| --- | --- |
| **ISAC** | A group of companies in one industry that **share** threat information |
| **TIP** | A **product** you run to manage feeds, including an ISAC's feed |
| **TAXII server** | The **server** the ISAC publishes from |
| **CERT** | A team that **responds** to incidents, often for a whole country |
| **MISA** | Microsoft Intelligent Security Association: **security vendors** that work with Microsoft |

Practice: Questions 5 and 6 in [[Case Study 5 - Lindqvist Retail Group]].

---

## Which way in?

Ask one question: **where does the intelligence come from?**

| Where it comes from | Use | Direction | What you need |
| --- | --- | --- | --- |
| **Microsoft** | **Defender Threat Intelligence connector** | Built in | Turn it on |
| **A TAXII server** (ISAC, partner, vendor) | **TAXII connector** | Sentinel **pulls** | **API root URL + Collection ID** (username and password only if asked) |
| **Your own TIP or app**, no TAXII server | **Upload API** | It **pushes** to Sentinel | Entra app with **Microsoft Sentinel Contributor** |
| An old TIP setup | TIP connector (**deprecated**, stop date June 2026) | It **pushes** through Microsoft Graph | **App ID + tenant ID + client secret** |

> [!TIP]
> - **TAXII = two values: API root + Collection ID.**
> - **Old TIP connector = three values: app ID + tenant ID + secret. One missing → the answer is No.**
> - **"Industry-accepted formats and protocols" → STIX/TAXII.**

**Full details:** [[STIX and TAXII Connectors]] (including a worked exam scenario) · [[Threat Intelligence Platform (TIP) Connector]] · [[Threat Intelligence Management in Sentinel]]

---

## Which rule matches it?

| Whose indicators? | Rule | Good to know |
| --- | --- | --- |
| **Microsoft's** | **Matching analytics** | One built-in rule. **Free**, no premium license. |
| **Yours** (ISAC, TIP, TAXII) | **TI map** templates | Scheduled rules. You turn on the ones you need. |

More on rules: [[Sentinel Analytics Rule Types]]

---

## Why architects choose it

- **Better alerts.** "Unusual traffic" becomes "traffic to a known bad server".
- **One format for everything.** STIX works across tools and vendors, so you collect once and reuse it in rules, hunting and reports.
- **Little extra to buy.** Microsoft's intelligence is now part of [[Microsoft Defender XDR]] and Sentinel.
- **Safe sharing.** TLP labels make it clear what may leave the company.

---

## When to use

- You want to catch **known** attackers, not only strange behavior.
- You belong to an ISAC or partner group and want its feed in Sentinel.
- You already run a TIP and want Sentinel to use its indicators.
- You want to know whether a current attack campaign affects **you** → **Threat Analytics** in Defender XDR.

---

## When NOT to use

- **Don't build anything new on the TIP connector.** Use the Upload API.
- **Don't trust every indicator equally.** Filter old and low-confidence ones with **ingestion rules**, or analysts drown in noise.
- **Don't plan for a separate MDTI portal or license.** The portal retired on August 1, 2026. One exception: the premium **connector** page still says to buy the *MDTI API Access* SKU.

---

## Common Exam Confusion

| Compare | Easy way to tell them apart |
| --- | --- |
| **Threat Intelligence vs. Threat Analytics** | **Data for rules** (bad IPs, domains) vs. **reports for people** (Microsoft's write-up of a campaign, and whether you're exposed) |
| **TAXII connector vs. Upload API** | Sentinel **pulls** vs. your tool **pushes** |
| **Upload API vs. TIP connector** | **New**, all STIX objects vs. **old**, indicators only |
| **Defender TI connector: standard vs. premium** | **Free**: public and open-source indicators vs. **paid**: adds Microsoft's own indicators |
| **Matching analytics vs. TI map rules** | **Microsoft's** indicators vs. **your imported** ones |
| **Sentinel TI vs. Defender for Cloud reports** | Data that rules read vs. a **PDF** a person reads for one alert. See [[Defender for Cloud Threat Intelligence Reports]]. |

---

## Exam Tips

| If the question says… | Think… |
| --- | --- |
| "Industry-accepted formats and protocols" | STIX/TAXII |
| "ISAC", "consortium", "partner feed" on a TAXII server | TAXII connector |
| "Connect our threat intelligence platform by REST API" | Upload API |
| "Microsoft's own indicators, minimal setup" | Defender Threat Intelligence connector |
| "High-fidelity incidents from Microsoft intelligence, no extra license" | Matching analytics rule |
| "Does this active campaign affect us?" | Threat Analytics |
| "Attacker details for one Defender for Cloud alert" | Activity Group report |
| "Standalone MDTI license or portal" | Outdated, so a wrong answer |

---

## AZ-500 overlap

AZ-500 doesn't cover this. You know Sentinel alerts and connectors in general, but STIX, TAXII, ISACs and TLP are new.

---

## What's new in SC-100

- Choose the **way in** on purpose: Microsoft connector, TAXII or Upload API.
- Plan the **rules for sharing and quality**: TLP labels and ingestion rules. See [[Threat Intelligence Management in Sentinel]].
- Attack patterns map to **MITRE ATT&CK**, so intelligence links to detection coverage. See [[Attack Chain Models]] and [[Security Operations]].
- Intelligence helps Defender XDR's **Attack Disruption** contain attacks automatically.
- [[Microsoft Security Copilot]] can answer questions about threat intelligence. See [[AI and Copilot Security Architecture]].

---

## Keywords

- Cyber threat intelligence (CTI), indicator of compromise (IOC), TTPs
- **ISAC**, Information Sharing and Analysis Center, FS-ISAC, H-ISAC, RH-ISAC, consortium
- STIX objects: indicator, threat actor, attack pattern, identity, relationship
- TAXII 2.x, API root URL, Collection ID
- Upload API, TIP, TIP connector (deprecated), Microsoft Graph `tiIndicators`
- Defender Threat Intelligence (MDTI) connector, standard and premium
- Matching analytics, TI map rules
- Threat Analytics, active campaign
- Traffic Light Protocol (TLP): White, Green, Amber, Red
- APT, OSINT, IOA, C2, MISP, MSTIC
- Ingestion rules, confidence, expiration

---

## Related Services

- [[STIX and TAXII Connectors]] — fetching a feed, and sending one back
- [[Threat Intelligence Platform (TIP) Connector]] — the old push method and the Upload API
- [[Threat Intelligence Management in Sentinel]] — cleaning, tagging and sharing it once it's in
- [[Defender for Cloud Threat Intelligence Reports]] — PDF reports for one alert
- [[Sentinel Analytics Rule Types]] — matching analytics and TI map rules
- [[REST APIs and Security Data Flows]] — Upload API and TAXII next to the other ingestion APIs
- [[Microsoft Sentinel]]
- [[Microsoft Defender]]
- [[Microsoft Defender XDR]]
- [[Security Operations]]
- [[Attack Chain Models]]
- [[AI and Copilot Security Architecture]]
- [[Microsoft Security Copilot]]
- [[Entra ID]]
- [[Zero Trust]]

---

## References

- [Threat intelligence - Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/understand-threat-intelligence) — Microsoft Learn
- [Connect to STIX/TAXII threat intelligence feeds](https://learn.microsoft.com/en-us/azure/sentinel/connect-threat-intelligence-taxii) — Microsoft Learn (FS-ISAC allowlist; read 2026-12-21)
- [Threat intelligence integration in Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/threat-intelligence-integration) — Microsoft Learn (FS-ISAC and H-ISAC feeds; read 2026-12-21)
- [About ISACs](https://www.nationalisacs.org/about-isacs) and [member ISACs](https://www.nationalisacs.org/member-isacs-3) — National Council of ISACs (read 2026-12-21)
- [Connect your threat intelligence platform to Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/connect-threat-intelligence-tip) — Microsoft Learn
- [Use matching analytics to detect threats](https://learn.microsoft.com/en-us/azure/sentinel/use-matching-analytics-to-detect-threats) — Microsoft Learn
- [Threat analytics in Microsoft Defender](https://learn.microsoft.com/en-us/defender-xdr/threat-analytics) — Microsoft Learn
- [Threat intelligence in the Defender portal](https://learn.microsoft.com/en-us/defender-xdr/defender-threat-intelligence) — Microsoft Learn
- [MDTI convergence notice MC1192257](https://mc.merill.net/message/MC1192257) — Message Center mirror
- [Microsoft threat actor names](https://aka.ms/threatactors) · [Microsoft Digital Defense Report](https://aka.ms/mddr)
- [[Exam Objectives]]
