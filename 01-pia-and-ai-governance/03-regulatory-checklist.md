# Regulatory Compliance & Sign-Off Checklist: CreditServ

**System:** CreditServ (Automated Credit-Scoring & Fraud-Detection Engine)  
**Entity:** MapleServe Inc. (Fictional Canadian Fintech — Ontario & Quebec)  
**Review Stage:** Pre-Production Privacy-by-Design Gate  

---

## 1. Quebec Law 25 (Private-Sector Act, CQLR c P-39.1)

| Requirement | Statutory Reference | CreditServ Control / Evidence | Owner | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Mandatory PIA Completed** | s. 3.3 | Completed `01-system-and-data-flow.md` and `02-risk-register.csv` documenting necessity, proportionality, and mitigations. | Privacy Counsel | Complete |
| **Automated Decision Notice** | s. 12.1 | Loan UI and adverse action notice explicitly state the decision was based exclusively on automated processing, delivered at or before the decision. | Product & Legal | Pending Pre-Launch |
| **Explanation & Human Review** | s. 12.1 | Response workflow provides the personal information used, principal scoring factors/reason codes, right to correct data, and escalation to the Human Underwriter Queue. | Underwriting & Legal | Pending Pre-Launch |
| **Cross-Border Transfer Assessment (TIA)** | s. 17 | Completed TIA for US-hosted AI inference API; executed written DPA requiring TLS 1.3 transit encryption and 24-hour payload deletion. | Privacy & InfoSec | Complete |
| **Privacy Policy Transparency** | s. 12 | Updated public Privacy Notice discloses automated credit scoring, profiling, and cross-border processing prior to data collection. | Legal | Pending Pre-Launch |

---

## 2. Federal Privacy (PIPEDA — Fair Information Principles)

| Requirement | Principle | CreditServ Control / Evidence | Owner | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Accountability & Vendor Oversight** | Principle 4.1 | Executed DPA prohibiting secondary AI model training; SOC 2 Type II report verified prior to onboarding. | Legal & TPRM | Complete |
| **Identifying Purposes & Consent** | Principles 4.2 & 4.3 | Explicit onboarding consent obtained for credit bureau pull, open-banking ingestion, and automated risk scoring. | Product & Legal | Complete |
| **Limiting Collection & Retention** | Principles 4.4 & 4.5 | SIN marked optional unless required for tax reporting; automated 24-hour vendor purge vs. 7-year locked internal archive for AML/FINTRAC. | Engineering & Compliance | Pending Pre-Launch |
| **Safeguards & Breach Readiness** | Principle 4.7 | AES-256 encryption at rest, mTLS/API key rotation, and contractual 48-hour vendor breach notification SLA. | InfoSec | Complete |

---

## 3. OSFI Guideline B-13 (Technology & Cyber Risk Management) & AI Governance

| Requirement | Framework Domain | CreditServ Control / Evidence | Owner | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Governance & Risk Ownership** | B-13 Domain 1 | Formal risk owners assigned in `02-risk-register.csv`; semi-annual model fairness/bias audit scheduled. | Risk & Data Science | Complete |
| **Secure-by-Design Architecture** | B-13 Domain 3 | Data minimization, TLS 1.3 encryption, and segregated production/non-production API environments verified. | InfoSec & Engineering | Complete |
| **Incident Reporting Readiness** | B-13 / PIPEDA | Vendor API breach scenario integrated into MapleServe’s incident response runbook (Project 4). | InfoSec & Privacy | Ongoing |

---

## 4. Pre-Launch Sign-Off Gate

> **Conditional Approval:** *CreditServ* is cleared to advance to final staging **conditional upon completion** of the three `Pending Pre-Launch` items above (automated decision notice UI, Human Underwriter escalation test, and automated 24-hour vendor purge verification).

| Role | Name / Title | Decision | Date |
| :--- | :--- | :--- | :--- |
| **Privacy & Compliance Counsel** | Olachi Efika | Conditional Approval | YYYY-MM-DD |
| **VP Engineering / InfoSec** | [Pending] | Pending Staging Test | YYYY-MM-DD |
| **Head of Credit & Risk** | [Pending] | Pending Staging Test | YYYY-MM-DD |