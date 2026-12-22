---
title: "HIPAA ePHI Security & Safeguards Policy"
frameworks: [HIPAA, ISO27001]
clauses: "45 CFR 164.308 / 164.310 / 164.312"
review_cycle_days: 365
license: MIT
---
# HIPAA ePHI Security & Safeguards Policy

## 1. Scope & Minimum Necessary Rule
This policy governs all systems, repositories, and workforce members handling **electronic Protected Health Information (ePHI)** under the **HIPAA Security Rule (45 CFR Part 164, Subpart C)**.

## 2. Mandatory Safeguards
- **Administrative Safeguards (164.308):** Security Officer conducts an annual documented Risk Analysis in Confluence (label: `hipaa-risk-analysis`) and tracks workforce HIPAA sanctions and training.
- **Business Associate Agreements (164.308(b)(1)):** No vendor may store or transmit ePHI prior to executing a countersigned Business Associate Agreement (BAA).
- **Technical Safeguards (164.312):** Unique user IDs, TLS 1.3 / AES-256 encryption, automatic session timeouts, and quarterly ePHI access reviews tracked in Jira (label: `ephi-access-review`).
- **Breach Notification (164.404–408):** Confirmed unauthorized ePHI disclosures trigger HIPAA Breach Notification evaluation without unreasonable delay (and no later than 60 calendar days).

## 3. Workforce Attestation
All workforce members with potential ePHI access must complete annual Read-and-Understood attestation via the Virelo macro below.

---

> **Automate approvals, drift detection, micro-quizzes & Ed25519 offline-verifiable audit packs natively in Confluence & Jira** with [Virelo Compliance Engine](https://marketplace.atlassian.com/apps/3348262581/virelo-iso-27001-soc-2-hipaa-gdpr-compliance-engine) (*100% Runs on Atlassian · Zero External Egress · Free forever for up to 10 users*).
