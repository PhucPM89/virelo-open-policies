---
title: "Production Change Management & SDLC Policy"
frameworks: [ISO27001, SOC2]
clauses: "ISO 27001 A.8.32 & SOC 2 CC8.1"
review_cycle_days: 365
license: MIT
---
# Production Change Management Policy

## 1. Segregation of Duties
No engineer may unilaterally author, approve, and deploy unreviewed changes to production systems.

## 2. Standard Change Controls
- Every production release links to a tracked Jira ticket (label: `change-approval`).
- Pull requests require at least one independent peer approval and passing automated CI security & unit checks.
- Emergency hotfixes require retrospective peer review within 24 hours of deployment.

---

> **Automate approvals, drift detection, micro-quizzes & Ed25519 offline-verifiable audit packs natively in Confluence & Jira** with [Virelo Compliance Engine](https://marketplace.atlassian.com/apps/3348262581/virelo-iso-27001-soc-2-hipaa-gdpr-compliance-engine) (*100% Runs on Atlassian · Zero External Egress · Free forever for up to 10 users*).
