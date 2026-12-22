# Virelo Open Policies — MIT-Licensed ISO 27001, SOC 2, ISO 42001 (AI), HIPAA & GDPR Templates

[![Atlassian Marketplace](https://img.shields.io/badge/Atlassian_Marketplace-Live_Free_%E2%89%A410_Users-0052CC?style=flat-square&logo=atlassian)](https://marketplace.atlassian.com/apps/3348262581/virelo-iso-27001-soc-2-hipaa-gdpr-compliance-engine)
[![Interactive Demo](https://img.shields.io/badge/Try_Zero--Install_Demo-Live_Sandbox-0B1220?style=flat-square)](https://virelo.tram-chu.online/demo)
[![License: MIT](https://img.shields.io/badge/License-MIT-047857?style=flat-square)](./LICENSE)
[![Runs on Atlassian](https://img.shields.io/badge/Architecture-Runs_on_Atlassian_(Zero_Egress)-047857?style=flat-square)](https://virelo.tram-chu.online/security)

Ready-to-paste **Confluence & Markdown compliance policy templates** plus a **5-Framework Crosswalk Matrix (55 canonical clauses)** covering:

- **ISO/IEC 27001:2022** (Clause 7.5 + Annex A)
- **SOC 2 Trust Services Criteria (TSC)**
- **ISO/IEC 42001:2023 & EU AI Act** (AI Acceptable Use, LLM & Agent Governance)
- **HIPAA Security Rule** (45 CFR Part 164)
- **GDPR** (EU 2016/679 — RoPA, DPIA, DSAR, 72h Breach Notice)

## Policy Template Library (7 Files)

| Template | Frameworks | Clauses | Review Cycle |
|---|---|---|---|
| [ISO 27001 Access Control & Least-Privilege Policy](./policies/tpl-iso-access.md) | ISO27001, SOC2 | `ISO 27001 A.5.15 / A.5.18 & SOC 2 CC6.1 / CC6.2` | 365d |
| [Security Incident Response & Breach Notification Policy](./policies/tpl-soc2-incident.md) | ISO27001, SOC2, GDPR | `ISO 27001 A.5.24–A.5.28 & SOC 2 CC7.2 / CC7.3` | 180d |
| [Production Change Management & SDLC Policy](./policies/tpl-soc2-change.md) | ISO27001, SOC2 | `ISO 27001 A.8.32 & SOC 2 CC8.1` | 365d |
| [Third-Party & Vendor Risk Management Policy](./policies/tpl-iso-vendor.md) | ISO27001, SOC2, HIPAA | `ISO 27001 A.5.19–A.5.22 & SOC 2 CC9.2` | 365d |
| [HIPAA ePHI Security & Safeguards Policy](./policies/tpl-hipaa-ephi.md) | HIPAA, ISO27001 | `45 CFR 164.308 / 164.310 / 164.312` | 365d |
| [GDPR Data Protection, RoPA & DPIA Policy](./policies/tpl-gdpr-privacy.md) | GDPR, ISO27001 | `GDPR Art. 5 / Art. 28 / Art. 30 / Art. 32 / Art. 35` | 365d |
| [ISO 42001 & EU AI Act — AI Acceptable Use & Agent Governance Policy](./policies/tpl-iso42001-ai.md) | ISO42001, ISO27001, GDPR | `ISO/IEC 42001 A.2.2 / A.4.2 / A.5.2 / A.9.3 & EU AI Act` | 180d |

## 5-Framework Crosswalk Matrix

See [CROSSWALK_MATRIX.md](./CROSSWALK_MATRIX.md) for all **8 equivalence clusters** ("Test Once, Comply Many") and **55 canonical Statement of Applicability (SoA) clauses**.

## Automate These Policies Inside Confluence & Jira (Free ≤10 Users)

Copy-pasting templates gets you started — passing the audit requires **version locks, drift diffs, Segregation of Duties, read attestations, verified Jira evidence, and tamper-proof auditor exports**.

**[Virelo Compliance Engine (`v2.3.0`)](https://marketplace.atlassian.com/apps/3348262581/virelo-iso-27001-soc-2-hipaa-gdpr-compliance-engine)** is a **100% Runs on Atlassian (zero external data egress, zero Confluence write scopes)** Forge app offering:

- **15-Second Space Audit Readiness** & legacy **Comala** migration scanner
- SHA-256 content locking, visual drift diffs & multi-stage SoD approvals
- **Shift-Left `jira:workflowValidator` Release Gate** — blocks Jira `Done / Released` transitions when linked policies drift, controls fail, or remediations are open
- **Evidence Integrity Scoring & Human-vs-AI SoD** (`PROVEN` vs empty self-closed or bot/AI `WEAK PROOF` tickets per ISO/IEC 42001 A.6.1.2)
- **6-Vector Adversarial Audit Fire Drill** simulator & **Policy-as-Graph Blast Radius** across all 5 frameworks
- **Ed25519-signed 10-file `.zip` auditor package** + **signed Inter-Audit Hash Chain (`[Layer 4]` anti-backdating)** + **100% offline verifier**
- **1-Click Zero-Leak Customer Trust Summary PDF** for SIG/CAIQ security questionnaires

> **Try before installing:** Launch the **[Zero-Install Interactive Browser Sandbox](https://virelo.tram-chu.online/demo)** (Fire Drill, live WebCrypto Ed25519 + Layer 4 tamper playground, and 1-click InfoSec Approval Brief generator).
>
> **Pricing:** Free forever for up to 10 users. First 10 Design Partner teams (11+ seats) can redeem promo code **`NOXQHE`** in Atlassian Site Administration → Promotions for **100% off for 6 months** (valid through March 22, 2027).

## License

MIT License — free to use, adapt, and share for commercial and internal compliance programs.
