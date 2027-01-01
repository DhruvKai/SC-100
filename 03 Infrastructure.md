---
tags:
  - sc100
type: index
---

# 03 Infrastructure

Posture management, workload protection, endpoints, network and IaaS/PaaS security. Covers exam domain **3 — Security solutions for infrastructure (25–30%)**. Back to [[00 Home]]. Tick list for revision: [[Infrastructure Topics]].

## Posture Management (Defender for Cloud)

| Note | One line |
| --- | --- |
| [[Security Posture Assessments]] | CSPM: MCSB, Secure Score, Foundational vs. Defender CSPM, multicloud connectors |
| [[Defender for Cloud Recommendations]] | Finding anatomy: MITRE ATT&CK mapping, Quick fix, exempt, governance |
| [[Secure Score Mechanics]] | How both Secure Scores are calculated |
| [[Security Scoring Dashboards]] | Which score answers which question |
| [[Assigning Regulatory Compliance Standards]] | Where and how to assign a named standard |
| [[Cloud Workload Protection (CWPP)]] | Runtime workload protection plans |
| [[CSPM and CWPP]] | CNAPP: posture + workload + data + permissions, attack paths |
| [[External Attack Surface Management (EASM)]] | Discovering unknown internet-facing assets |
| [[Microsoft Security Exposure Management]] | Attack paths, choke points, critical assets, initiatives |
| [[Defender for Cloud REST API]] | Programmatic posture/compliance automation; R-L-T-M continuous export |
| [[Defender for Cloud Workflow Automation]] | Alert/recommendation/compliance → Logic App; vs. Functions, Event Hubs, webhooks |

## Endpoints

| Note | One line |
| --- | --- |
| [[Securing Server and Client Endpoints]] | Servers vs. clients vs. IoT/OT: which protection for which endpoint |
| [[Defender for Cloud vs Defender for Endpoint]] | Device or cloud resource? SQL, servers, web filtering |
| [[Microsoft Defender for Endpoint]] | Plan 1 vs. Plan 2, EDR, device risk |
| [[Windows LAPS]] | A different local admin password on every device |
| [[App Control for Business and AppLocker]] | Windows application allowlisting options |
| [[Trusted Platform Module (TPM)]] | Hardware root of trust, attestation, compliance |
| [[OT and ICS Security]] | Defender for IoT OT edition |
| [[IoT Device Authentication and Transport Security]] | X.509 + TLS for IoT Hub/DPS; field gateways |
| [[Defender for Endpoint Web Protection]] | Web threat protection, content filtering, network protection |
| [[SCEP Certificate Infrastructure]] | Intune SCEP certificates: Enterprise CA + NDES + Certificate Connector |

## Network, IaaS and PaaS

| Note | One line |
| --- | --- |
| [[Network Security Architecture]] | Layered perimeter: DDoS, WAF, firewall, segmentation |
| [[NSG vs Azure Firewall]] | When to use which, when to use both, and when neither |
| [[Evaluating Network Security and SSE Solutions]] | The exam objective end to end: design review, SSE, cross-tenant, practice questions |
| [[Global Secure Access]] | Private Access, Internet Access and Microsoft traffic: which one? |
| [[Securing IaaS and PaaS Services]] | Exposure and identity controls by deployment model; JIT, Bastion, Private Link |
| [[Container and Kubernetes Security]] | Image, cluster, network and workload identity security for AKS |
| [[VPN Gateway]] | S2S vs. P2S and P2S protocol support |
| [[Azure ExpressRoute]] | Private circuit; not encrypted by default |
| [[Azure Virtual WAN]] | Managed global hubs; secured virtual hub |
| [[Azure Virtual Network Manager]] | Admin rules checked before NSGs |
| [[Azure Firewall Manager]] | One policy for many firewalls |
| [[Network Security Perimeter]] | One boundary around PaaS services |
| [[Virtual Network TAP]] | Passive traffic mirroring for detection (TAP vs. SPAN) |
| [[Shared Responsibility Model]] | Customer vs. Microsoft ownership across IaaS/PaaS/SaaS |

## Service Pages

- [[Microsoft Defender for Cloud]] · [[Azure Arc]] · [[Azure Policy]] · [[Azure Resource Graph]] · [[Azure Blueprints]]
- [[Azure Firewall]] · [[Azure Web Application Firewall]] · [[Front Door and Application Gateway]] · [[DDoS Protection]] · [[Azure CDN]] · [[Azure Traffic Manager]] · [[Azure Load Balancer]] · [[Azure Site Recovery]] · [[Azure IoT Edge]]
- [[Network Security Group]] · [[Private Link]] · [[Azure Bastion]] · [[Network Watcher and Lighthouse]]
- [[Intune]] · [[Azure Update Manager]]

See also: [[Exam Objectives]] · [[Architecture Decisions]]
