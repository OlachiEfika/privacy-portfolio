# System & Data Flow Overview: CreditServ AI

## 1. System Purpose
*CreditServ AI* evaluates loan applications in under 30 seconds by scoring creditworthiness and flagging potential synthetic identity fraud during customer onboarding.

## 2. Data Categories Processed
| Data Category | Specific Fields | Sensitivity Tier | Source |
| :--- | :--- | :--- | :--- |
| **Identity & KYC** | Full name, DOB, address, government ID scan, SIN (optional/tax reporting) | High | Applicant / KYC Vendor |
| **Financial & Credit** | 12-month bank transaction history, account balances, credit bureau score & tradelines | High | Open-Banking API / Credit Bureau |
| **Behavioral / Telemetry** | IP address, device fingerprint, session velocity | Medium | MapleServe Web/Mobile App |
| **Derived Output** | Credit risk score (0–100), fraud flag (Y/N), model confidence score | High | *CreditServ AI* Engine |

## 3. Data Flow Architecture
```mermaid
flowchart LR
    A[Applicant Submits Loan App] --> B[MapleServe API Gateway\nCanada Central]
    B --> C[Core Lending Database\nEncrypted AES-256]
    C --> D[CreditServ AI Engine\nThird-Party SaaS API]
    D -->|Risk Score + Reason Codes| C
    C --> E{Score Threshold?}
    E -->|Auto-Approve / Auto-Deny| F[Applicant Decision Notice]
    E -->|Borderline / Flagged| G[Human Underwriter Queue]
    G --> F
```
## 4. Model Governance & Cross-Border Posture
* **Hosting & Residency:** Core database hosted in Canada (`ca-central-1`); AI scoring engine processes payloads in the US via TLS 1.3 encrypted transit.
* **No Secondary Training:** By contract, MapleServe customer data is processed strictly for inference and **is prohibited** from being used to retrain or fine-tune the vendor’s global models.
* **Retention:** Raw inference payloads sent to the AI vendor are deleted within **24 hours**; MapleServe retains decision logs and loan records for **7 years** to meet AML/FINTRAC obligations.