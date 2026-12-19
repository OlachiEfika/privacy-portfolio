# Transfer Impact Assessment (TIA) — CreditServ US AI Scoring API

**TIA ID:** TIA-2026-03  
**Linked Activity / PIA:** `ROPA-03` / `01-pia-and-ai-governance/`  
**Origin:** Quebec & Ontario (Canada)  
**Destination:** United States (SaaS AI Inference API)  
**Governing Benchmarks:** Quebec Law 25 s. 17 (cross-border assessment + written agreement) & PIPEDA Principle 4.1.3 (accountability / comparable protection)

---

## 1. Transfer Overview
* **Purpose:** Real-time credit risk scoring and fraud-detection inference (not secondary model training).
* **Data Categories:** Pseudonymized applicant attributes, credit bureau summary signals, transaction velocity indicators, IP/device telemetry (no SINs on general loan intake).
* **Transfer Mechanism:** API payload over TLS 1.3; raw inference payloads purged within 24 hours (ZDR posture).

## 2. Statutory Factors (Law 25 s. 17 & Equivalence Check)
* **Sensitivity & Volume:** High-sensitivity financial/lending context; requires strict minimization and access controls.
* **Legal Framework & Access Exposure:** US federal/state privacy rules are not uniform equivalents to Quebec Law 25, and US-hosted providers may face compelled-access obligations.
* **Compensatory Safeguards:**
  * *Contractual:* Executed DPA prohibiting secondary AI training, mandating sub-processor notice/objection rights, requiring <=48h breach notice (72h fallback only with interim awareness notice), and incorporating TIA mitigations.
  * *Technical:* TLS 1.3 in transit, AES-256 at rest, mTLS/API key rotation, field-level minimization/tokenization before dispatch.
  * *Organizational:* Role-based access, government-request challenge/transparency commitments where lawful, annual SOC 2 Type II review.

## 3. Determination & Sign-Off
* **Outcome:** **Conditional Approve** (contingent on signed DPA rider, verified ZDR purge config, and Law 25 notice disclosures).
* **Re-Assessment Triggers:** Hosting-region change, new sub-processor, material model/feature expansion, or security incident.
* **Approved By:** Privacy & Compliance Counsel | **Review Date:** YYYY-MM-DD