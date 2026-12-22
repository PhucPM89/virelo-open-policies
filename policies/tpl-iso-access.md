---
title: "ISO 27001 Access Control & Least-Privilege Policy"
frameworks: [ISO27001, SOC2]
clauses: "ISO 27001 A.5.15 / A.5.18 & SOC 2 CC6.1 / CC6.2"
review_cycle_days: 365
license: MIT
---
# Access Control & Least-Privilege Policy

## 1. Purpose & Scope
This policy establishes access control requirements across all production infrastructure, SaaS tools, and Atlassian Cloud workspaces in compliance with **ISO/IEC 27001:2022 (A.5.15, A.5.18)** and **SOC 2 (CC6.1, CC6.2)**.

## 2. Mandatory Controls
- **Multi-Factor Authentication (MFA):** Enforced for 100% of workforce SSO and administrative accounts.
- **Least Privilege:** Access is granted via role-based groups and requires manager + system owner approval.
- **Quarterly Access Reviews:** Security Engineering conducts documented Jira-tracked access reviews every 90 days (label: `access-review`).
- **Offboarding SLA:** All SSO, VPN, and repository tokens are revoked within 24 hours of termination.

## 3. Compliance & Attestation
All personnel must complete annual Read-and-Understood sign-off via the Virelo Policy Attestation macro below.

---

> **Automate approvals, drift detection, micro-quizzes & Ed25519 offline-verifiable audit packs natively in Confluence & Jira** with [Virelo Compliance Engine](https://marketplace.atlassian.com/apps/3348262581/virelo-iso-27001-soc-2-hipaa-gdpr-compliance-engine) (*100% Runs on Atlassian · Zero External Egress · Free forever for up to 10 users*).
