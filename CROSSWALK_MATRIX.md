# Cross-Framework Control Crosswalk Matrix (Test Once, Comply Many)

Map **one** operational control (a peer-reviewed Jira ticket or Confluence page label) to equivalent requirements across **ISO 27001:2022, SOC 2 TSC, ISO/IEC 42001 (AI / EU AI Act), HIPAA Security Rule, and GDPR**.

| Cluster | Equivalent Clauses |
|---|---|
| 1 | **ISO27001** `A.5.18` · **SOC2** `CC6.2` · **ISO42001** `A.7.2` · **HIPAA** `164.312(a)(1)` · **GDPR** `Art. 32` |
| 2 | **ISO27001** `A.5.15` · **ISO27001** `A.8.5` · **SOC2** `CC6.1` · **HIPAA** `164.308(a)(3)` |
| 3 | **ISO27001** `A.8.8` · **SOC2** `CC7.1` · **GDPR** `Art. 32` |
| 4 | **ISO27001** `A.8.13` · **SOC2** `A1.2` · **HIPAA** `164.308(a)(7)` · **GDPR** `Art. 32` |
| 5 | **ISO27001** `A.5.24` · **SOC2** `CC7.2` · **HIPAA** `164.308(a)(6)` · **GDPR** `Art. 33` |
| 6 | **ISO27001** `A.8.32` · **SOC2** `CC8.1` · **ISO42001** `A.6.1.2` · **GDPR** `Art. 25` |
| 7 | **ISO27001** `A.5.19` · **SOC2** `CC9.2` · **ISO42001** `A.9.3` · **HIPAA** `164.308(a)(1)` · **GDPR** `Art. 28` |
| 8 | **ISO27001** `A.8.16` · **SOC2** `CC7.1` · **ISO42001** `A.6.2.6` · **HIPAA** `164.312(b)` |

## Canonical Statement of Applicability Catalog (55 Clauses)

| Framework | Clause | Domain | Requirement |
|---|---|---|---|
| ISO27001 | `7.5` | Clause 7 (ISMS) | Documented information control & version lock |
| ISO27001 | `A.5.1` | Organizational | Policies for information security |
| ISO27001 | `A.5.7` | Organizational | Threat intelligence & security advisories |
| ISO27001 | `A.5.15` | Organizational | Access control policy & RBAC |
| ISO27001 | `A.5.18` | Organizational | Access rights provisioning & quarterly reviews |
| ISO27001 | `A.5.19` | Organizational | Information security in supplier relationships |
| ISO27001 | `A.5.23` | Organizational | Information security for use of cloud services |
| ISO27001 | `A.5.24` | Organizational | Information security incident management planning |
| ISO27001 | `A.6.1` | People | Pre-employment screening & background checks |
| ISO27001 | `A.6.3` | People | Information security awareness, education & attestation |
| ISO27001 | `A.7.1` | Physical | Physical security perimeters & facility access |
| ISO27001 | `A.7.5` | Physical | Protecting against physical and environmental threats |
| ISO27001 | `A.8.5` | Technological | Secure authentication & mandatory MFA |
| ISO27001 | `A.8.8` | Technological | Management of technical vulnerabilities & patching |
| ISO27001 | `A.8.13` | Technological | Information backup & restore verification |
| ISO27001 | `A.8.16` | Technological | Monitoring activities & anomaly alerting |
| ISO27001 | `A.8.24` | Technological | Use of cryptography & key rotation |
| ISO27001 | `A.8.28` | Technological | Secure coding & peer code review |
| ISO27001 | `A.8.32` | Technological | Change management & segregation of duties |
| SOC2 | `CC1.4` | Control Environment | Workforce security competency & onboarding |
| SOC2 | `CC2.2` | Communication | Internal policy communication & read attestation |
| SOC2 | `CC3.2` | Risk Assessment | Risk identification, waivers & exception tracking |
| SOC2 | `CC5.3` | Control Activities | Deployment of security policies & procedures |
| SOC2 | `CC6.1` | Logical Access | Logical access security & authentication controls |
| SOC2 | `CC6.2` | Logical Access | User provisioning, access reviews & offboarding |
| SOC2 | `CC6.6` | Logical Access | Boundary protection & external access encryption |
| SOC2 | `CC7.1` | System Operations | Configuration & vulnerability detection monitoring |
| SOC2 | `CC7.2` | System Operations | Incident monitoring, response & drill evidence |
| SOC2 | `CC8.1` | Change Management | Authorized production change approvals & peer review |
| SOC2 | `CC9.2` | Risk Mitigation | Vendor & business partner risk management |
| SOC2 | `A1.2` | Availability | Backup, recovery & business continuity testing |
| ISO42001 | `A.2.2` | AI Policy | AI acceptable use, Rovo/LLM governance & policy approval |
| ISO42001 | `A.4.2` | AI Resources | AI system, model & autonomous agent inventory register |
| ISO42001 | `A.5.2` | AI Impact | AI system impact assessment & EU AI Act risk tiering |
| ISO42001 | `A.6.1.2` | AI Lifecycle | Responsible AI development, human-in-the-loop & red-teaming |
| ISO42001 | `A.6.2.6` | AI Operations | AI output monitoring, prompt/event logging & auditability |
| ISO42001 | `A.7.2` | AI Data | Training & inference data quality, privacy & access control |
| ISO42001 | `A.8.2` | AI Transparency | External AI disclosure, explainability & user notices |
| ISO42001 | `A.9.3` | AI Third-Party | Third-party AI/LLM vendor review & zero-retention checks |
| HIPAA | `164.308(a)(1)` | Administrative | Security management process & annual risk analysis |
| HIPAA | `164.308(a)(3)` | Administrative | Workforce security & ePHI access clearance |
| HIPAA | `164.308(a)(5)` | Administrative | Security awareness, training & policy attestation |
| HIPAA | `164.308(a)(6)` | Administrative | Security incident procedures & breach response |
| HIPAA | `164.308(a)(7)` | Administrative | Contingency plan, ePHI backups & DR drills |
| HIPAA | `164.310(a)(1)` | Physical | Facility access controls & workstation security |
| HIPAA | `164.312(a)(1)` | Technical | Technical access control, unique user IDs & encryption |
| HIPAA | `164.312(b)` | Technical | Audit controls & immutable ePHI activity logging |
| GDPR | `Art. 5` | Principles | Lawfulness, transparency & data minimization governance |
| GDPR | `Art. 25` | Engineering | Data protection by design and by default |
| GDPR | `Art. 28` | Processors | Subprocessor DPAs & third-party vendor audits |
| GDPR | `Art. 30` | Governance | Records of Processing Activities (RoPA) control |
| GDPR | `Art. 32` | Security | Security of processing, encryption & resilience testing |
| GDPR | `Art. 33` | Breach | 72-hour supervisory authority breach notification readiness |
| GDPR | `Art. 35` | Risk | Data Protection Impact Assessments (DPIA) |
| GDPR | `Art. 37` | Accountability | DPO designation, privacy reviews & staff training |

---
Automate live Jira JQL + Confluence CQL proof, detect empty rubber-stamped tickets, run 6-vector adversarial audit fire drills, and export Ed25519-signed Big-4 auditor packages natively inside Atlassian Cloud with **[Virelo Compliance Engine](https://marketplace.atlassian.com/apps/3348262581/virelo-iso-27001-soc-2-hipaa-gdpr-compliance-engine)** (Free forever ≤10 users).
