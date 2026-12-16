---
tags:
  - sc100
type: index
---

# 02 Identity

Identity, access and privileged access. Covers the identity and privileged-access parts of exam domain **2 — Security operations, identity and compliance (25–30%)**. Back to [[00 Home]].

## Access and Authentication

| Note | One line |
| --- | --- |
| [[Identity as the Security Perimeter]] | Identity replaces the network perimeter; Global Secure Access, B2B, decentralized ID |
| [[Conditional Access]] | Entra policy engine: grant/block/limit at sign-in |
| [[Authentication Methods and Strengths]] | Phishing-resistant, passwordless, and how to require them |
| [[Identity Protection]] | User and sign-in risk scoring behind risk-based CA (P2) |
| [[Identity and Access Management (IAM)]] | Authorization across Azure RBAC, Entra roles and workload identities |
| [[OAuth 2.0 and OpenID Connect]] | OAuth roles and flows vs. OIDC authentication |
| [[Workload Identity Federation]] | Secretless auth for non-Azure workloads |
| [[Managed Identities]] | System-assigned vs. user-assigned; no stored secrets on Azure |
| [[Microsoft Entra Agent ID]] | Governed identities for AI agents (blueprints, CA for agents) |

## Privileged Access

| Note | One line |
| --- | --- |
| [[Securing Privileged Access]] | Enterprise access model, PIM, [[Entitlement Management\|entitlement management]], access reviews, CIEM |
| [[Privileged Account Hardening]] | Layer-by-layer admin account checklist: cloud-only account, phishing-resistant MFA, eligible roles, activation gates (auth context, approval, duration), PAW, alerts, reviews, break-glass |
| [[Microsoft Entra ID Governance]] | Request, recertify, leave: entitlement management, access reviews, lifecycle workflows |
| [[Entitlement Management]] | Access packages, catalogs, policies, connected organizations, external user lifecycle, separation of duties |
| [[Lifecycle Workflows]] | Joiner-mover-leaver: HR provisioning, triggers, templates, tasks, ID Governance licensing |
| [[Privileged Access Tier Models]] | AD tier model vs. enterprise access model planes |
| [[Microsoft Entra Built-in Roles]] | Least-privilege role selection for look-alike roles |
| [[Administrative Units]] | Scoped delegated admin; restricted management AUs; can't be a CA target |

## On-Prem Active Directory

| Note | One line |
| --- | --- |
| [[Securing Active Directory Domain Services (AD DS)]] | AD DS security requirements and attack-surface reduction |
| [[AdminSDHolder and SDProp]] | Why protected accounts' ACLs reset; persistence risk |
| [[Microsoft Defender for Identity]] | Sensor-based on-prem AD attack detection |
| [[Windows LAPS]] | A different local admin password on every device |
| [[Microsoft Entra Domain Services]] | Managed domain in Azure for LDAP and Kerberos apps |

## Service Pages

- [[Entra ID]] · [[PIM]] · [[Conditional Access]]

See also: [[Exam Objectives]] · [[Architecture Decisions]]
