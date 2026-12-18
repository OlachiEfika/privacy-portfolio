# Project 2: Data Inventory & Record of Processing Activities (RoPA)

## 1. Business Context & Scope
**Company:** MapleServe Inc. (Fictional Canadian fintech operating in Ontario and Quebec)  
**Scope:** End-to-end personal information inventory covering customer onboarding, KYC verification, *CreditServ* automated credit scoring, loan servicing, marketing/analytics, and AML/FINTRAC archival.  
**Governing Frameworks:** PIPEDA (Principles 4.4, 4.5, 4.7), Quebec Law 25 (Inventory & Governance), FINTRAC / PCMLTFA (Mandatory Recordkeeping), and OSFI Guideline B-13.

## 2. Repository Contents
* `ropa-register.csv` — Structured Record of Processing Activities (RoPA) mapping 6 core fintech processing activities.
* `data-minimization-audit.md` — Audit findings identifying over-collected fields and recommending concrete remediation.

## 3. End-to-End Data Lifecycle Diagram

```mermaid
flowchart TD
    A[Customer Onboarding\nWeb / Mobile App] --> B[KYC & Identity Vendor\nCanada / US]
    A --> C[Core Lending Database\nAES-256 · ca-central-1]
    B -->|Verification Status| C
    C --> D[CreditServ AI Engine\nUS API · 24h Purge]
    D -->|Risk Score + Reason Codes| C
    C --> E[Loan Servicing & CRM\nSupport / Payments]
    C --> F[Marketing & Analytics\nConsent-Gated]
    C --> G[Locked AML/FINTRAC Archive\n7-Year Statutory Retention]
    E -->|Active Account End| G
    G -->|Post-7 Years| H[Cryptographic Deletion / Anonymization]
```