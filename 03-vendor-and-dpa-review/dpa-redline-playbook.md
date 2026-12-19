# DPA Redline Playbook — CreditServ Vendor Negotiations

**Counterparty Posture:** Vendor-standard SaaS DPA (US-hosted, broad secondary-use rights, delayed breach notice).  
**Counsel Objective:** Enforce PIPEDA Principle 4.1.3 comparable protection and Quebec Law 25 mandate requirements while keeping deal velocity.

---

## Clause 1: Secondary Use & AI Model Training
* **Vendor Draft:** *"Provider may aggregate, de-identify, and use Customer Data, including for product improvement, analytics, and training machine learning models."*
* **CreditServ Redline:** *"Provider shall process Personal Information solely on Documented Instructions from CreditServ to provide the Services. ~~Provider may aggregate, de-identify, and use Customer Data, including for product improvement, analytics, and training machine learning models.~~ **Provider is strictly prohibited from using Personal Information, outputs, or derived financial telemetry to train, fine-tune, or improve foundation or third-party AI/ML models.**"*
* **Fallback Position:** Allow strictly aggregated, non-re-identifiable *operational system metrics* (e.g., API latency, error rates) only if legally irreversible and documented under a written technical standard; hold firm on zero AI training with customer/financial data.
* **Rationale:** Protects against unauthorized secondary purpose under PIPEDA, prevents IP/data leakage across competitors, and aligns with PIA `R-03`.

## Clause 2: Security Incident & Breach Notification
* **Vendor Draft:** *"Provider will notify Customer without undue delay, and in any event within seven (7) business days, after confirming a Security Incident."*
* **CreditServ Redline:** *"Provider will notify CreditServ without undue delay, and in any event within ~~seven (7) business days~~ **forty-eight (48) hours**, after ~~confirming~~ **becoming aware of any actual or reasonably suspected** Security Incident affecting Personal Information, and will provide forensic details needed for regulatory assessments."*
* **Fallback Position:** 48 hours for Tier 1 (hard ceiling for regulatory triage); up to 72 hours only if paired with interim "initial awareness" notice and rolling updates.
* **Rationale:** A 7-day lag can exhaust internal triage time needed to evaluate RROSH/notification duties and coordinate with financial/privacy regulators.

## Clause 3: Sub-Processors & Cross-Border Transfers
* **Vendor Draft:** *"Provider may engage sub-processors at its discretion and transfer data globally."*
* **CreditServ Redline:** *"Provider shall maintain a current sub-processor list, provide at least **thirty (30) days' prior written notice** of additions or hosting-region changes, grant CreditServ a right to object on reasonable data-protection grounds, and execute approved transfer mechanisms prior to any cross-border transfer."*
* **Fallback Position:** If objection cannot be resolved, allow termination for convenience with a pro-rata refund of prepaid unused fees and data-export assistance.
* **Rationale:** Satisfies Law 25 transfer-assessment/transparency expectations and prevents silent shifts into higher-risk jurisdictions.

## Clause 4: Audit Rights & Deletion / Exit
* **Vendor Draft:** *"Customer may audit once per year at Customer's sole expense upon 60 days' notice, subject to Provider approval."*
* **CreditServ Redline:** *"CreditServ may verify compliance annually via independent reports (SOC 2 Type II / ISO 27001) and, where required by a regulator or following a Security Incident, conduct targeted audits. Upon termination, Provider will return or securely delete Personal Information—including sub-processor copies—within **thirty (30) days** (and purge raw inference payloads within **24 hours** per SOW), providing written certification."*
* **Fallback Position:** Routine audits satisfied by current third-party attestations plus written security questionnaires; direct/on-site audit reserved for regulator mandates, material unresolved gaps, or post-incident investigations.
* **Rationale:** Balances PIPEDA/OSFI oversight expectations with realistic SaaS operational limits.