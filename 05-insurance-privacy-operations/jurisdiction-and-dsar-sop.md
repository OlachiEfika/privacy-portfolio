# Multi-Jurisdictional Privacy Guide, DSAR SOP & Regulator Inquiry Protocol

**Scope:** Canadian Life & Health Insurance Operations (Ontario, Quebec, Alberta, British Columbia, and federally regulated product lines)  
**Owner:** Privacy & Insurance Legal Counsel  

---

## 1. Federal & Provincial Legislative Overlays

| Jurisdiction / Statute | Operational Impact on Insurance Products |
| :--- | :--- |
| **PIPEDA (Federal)** | Baseline accountability (Principle 4.1.3), meaningful consent, 30-calendar-day access response window (extendable by up to 30 days with statutory notice), RROSH breach reporting, and 24-month breach register retention. |
| **Quebec Law 25** | Mandatory privacy impact assessments and written mandates for out-of-province transfers (s. 17), confidentiality-incident register and serious-injury notice, data portability, and automated-decision notice/explanation/human-review rights (s. 12.1). |
| **AB / BC PIPA** | Provincial private-sector alignment for reasonableness standards, employee/personal information rules, and access-request timelines/exemption wording. |
| **Health Information Laws (e.g., ON PHIPA)** | Governs health custodians/providers supplying medical records; requires express, informed patient authorization before obtaining attending physician statements (APS) or lab/medical files for underwriting or claims. |

---

## 2. Access Request (DSAR) & Rectification SOP

1. **Intake & Statutory Clock:** Log receipt date in the privacy tracker, confirm written scope (e.g., policy file, underwriting notes, medical questionnaires, claims correspondence, or disclosure history), and start the **30-calendar-day** response clock.
2. **Identity & Authority Verification:** Authenticate the policyholder (proportionate to data sensitivity). For third-party requests (lawyers, brokers, estate executors, POAs), verify signed authorization or legal authority before pulling records.
3. **Cross-System Retrieval:** Collect responsive records across Policy Administration, Claims, CRM, Broker/Advisor Portals, and third-party vendors mapped in `02-ropa/`.
4. **Exemption & Redaction Review (Targeted, Not Blanket):**
   * **Third-party personal information** (e.g., other claimants, beneficiaries, witnesses, or investigator names) → apply targeted redactions or offer supervised viewing where separation is impractical.
   * **Solicitor-client privilege / litigation contemplation** → segregate and withhold privileged legal communications; log internal basis.
   * **Confidential commercial information** (e.g., proprietary underwriting algorithms, reserve calculations) → redact only the protected formula/scoring logic and release underlying factual inputs.
5. **Response, Extensions & Rectification:**
   * If an extension is necessary under statute, send written notice *before day 30* stating the reason, new deadline, and right to complain to the applicable commissioner.
   * Deliver records in plain language with clear explanations of any redactions.
   * For accuracy disputes, record factual corrections or attach a **statement of disagreement** and notify third parties (e.g., reinsurers or credit bureaus) who received the disputed data where required.

---

## 3. Regulator Inquiry & Complaint Protocol
1. **Single Point of Contact:** Route all OPC, CAI, and provincial commissioner correspondence immediately to Privacy & Insurance Counsel.
2. **Preservation Hold:** Issue an immediate preservation notice to Claims, Underwriting, and IT to suspend routine deletion of relevant records, logs, and emails.
3. **Fact Validation:** Verify system logs, consent timestamps, and policy-admin audit trails directly with Business and IT *before* drafting factual submissions.
4. **Early Resolution Posture:** Where a complaint stems from an incomplete disclosure or misdirected record, prioritize practical remediation (e.g., issuing supplemental redacted notes, correcting consent preferences, and documenting control fixes).

---

## 4. Incident Escalation Interface
For suspected unauthorized access, misdirected claims/underwriting files, or vendor breaches, immediately invoke `04-breach-response-playbook/`—logging the event under privilege framing, assessing **PIPEDA RROSH** / **Law 25 serious injury**, coordinating any third-party/broker notifications, and preserving the entry for at least **24 months**.