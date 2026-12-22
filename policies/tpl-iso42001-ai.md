---
title: "ISO 42001 & EU AI Act — AI Acceptable Use & Agent Governance Policy"
frameworks: [ISO42001, ISO27001, GDPR]
clauses: "ISO/IEC 42001 A.2.2 / A.4.2 / A.5.2 / A.9.3 & EU AI Act"
review_cycle_days: 180
license: MIT
---
# AI Acceptable Use & Agent Governance Policy (ISO/IEC 42001)

## 1. Purpose & Scope (A.2.2)
This policy governs all generative AI models, copilots, Atlassian Rovo agents, and third-party AI APIs operated by the organization in alignment with **ISO/IEC 42001:2023** and the **EU AI Act**.

## 2. Mandatory AI Governance Controls
- **AI System & Agent Inventory (A.4.2):** Every production AI model, workflow agent, or external LLM integration must be registered and reviewed quarterly in Jira (label: `ai-inventory`).
- **AI Impact Assessment & Risk Tiering (A.5.2):** High-risk or customer-facing AI systems require a documented AI Impact Assessment (label: `ai-impact-assessment`) before release.
- **Prohibited Data Inputs (A.7.2):** Customer PII, ePHI, source credentials, and confidential contracts MUST NOT be submitted to consumer AI tools lacking a zero-data-retention enterprise agreement.
- **Human-in-the-Loop & Vendor Review (A.6.1.2 / A.9.3):** Autonomous agents performing write or customer-impacting actions require human review gates and an approved AI Vendor Security Review (label: `ai-vendor-review`).

## 3. Workforce Acknowledgment
All staff and contractors must complete semi-annual Read-and-Understood attestation via the Virelo Policy Attestation macro below.

---

> **Automate approvals, drift detection, micro-quizzes & Ed25519 offline-verifiable audit packs natively in Confluence & Jira** with [Virelo Compliance Engine](https://marketplace.atlassian.com/apps/3348262581/virelo-iso-27001-soc-2-hipaa-gdpr-compliance-engine) (*100% Runs on Atlassian · Zero External Egress · Free forever for up to 10 users*).
