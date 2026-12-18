# Data Minimization Audit Note — MapleServe Inc.

**Audit Trigger:** Annual RoPA Review & *CreditServ* Pre-Launch Alignment  
**Standard:** PIPEDA Principle 4.4 (Limiting Collection) & Quebec Law 25 (Necessity & Proportionality)

---

## Finding 1: Optional Social Insurance Number (SIN) on General Loan Applications
* **Current State (`ROPA-03`):** The onboarding UI displays a SIN input field during initial credit-scoring intake, labeled as *"Optional (may speed up verification)."* Roughly 62% of applicants enter it despite it not being required for credit bureau matching or *CreditServ* scoring.
* **Risk:** Unnecessary collection of a high-risk government identifier expands breach blast radius and creates perceived coercion during onboarding.
* **Recommendation:** **Remove the SIN field** from the initial loan application form. Only prompt for SIN conditionally if a tax-reporting obligation (e.g., T5 issuance) or a specific statutory mandate applies.

## Finding 2: Raw Device Gyroscope & Full Contact-List Metadata in Fraud Telemetry
* **Current State (`ROPA-03` & `ROPA-05`):** The mobile app SDK captures full device gyroscope telemetry and background Wi-Fi SSID names during onboarding, originally enabled as a default vendor setting for bot detection.
* **Risk:** Excessive behavioral tracking beyond what is reasonably necessary to prevent synthetic identity fraud; potential non-compliance with mobile OS privacy disclosures and Law 25 transparency requirements.
* **Recommendation:** **Reconfigure SDK permissions** to collect only minimal, non-invasive fraud signals (IP address, session velocity, and basic device OS/browser fingerprint) and disable Wi-Fi SSID/gyroscope collection immediately.

---

## Action Tracker
| Finding | Owner | Target Completion | Status |
| :--- | :--- | :--- | :--- |
| Remove SIN from general loan intake UI | Product & Legal | Pre-Launch | Approved |
| Disable excessive mobile SDK telemetry | Mobile Engineering & InfoSec | Sprint +1 | Open |