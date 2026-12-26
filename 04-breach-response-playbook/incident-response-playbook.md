\# CreditServ Privacy Incident \& Breach Response Playbook



\## 1. Core Team \& RACI

\* \*\*Incident Commander (SecOps / Infra Lead):\*\* Containment, forensics, technical eradication (Accountable for technical mitigation).

\* \*\*Privacy \& Compliance Counsel:\*\* Legal privilege framing, RROSH / Law 25 serious-injury determination, regulator filings, register oversight (Accountable for legal determinations).

\* \*\*Executive Sponsor / CISO:\*\* Severity escalation, resource authority, executive/board briefings.

\* \*\*Comms \& Customer Support:\*\* Approved customer notices, FAQ/call-center scripts, third-party/credit-bureau coordination.

\* \*\*Procurement / Vendor Manager:\*\* Enforcing DPA notice SLAs, sub-processor disclosures, and forensic cooperation.



\## 2. Phase-by-Phase Runbook



\### Phase 1: Detection, Containment \& Privilege (Target: 0–4 Hours)

1\. Open an incident record immediately (including upon Tier 1 vendor initial awareness notice).

2\. Contain exposure (revoke tokens, rotate keys, block egress, isolate affected nodes) without destroying volatile evidence.

3\. Route legal-sensitive assessments under counsel direction where privilege applies; keep raw customer records out of chat channels.



\### Phase 2: Triage \& Harm Assessment (Target: 4–24 Hours)

1\. Confirm scope: data categories (`ROPA` IDs), volume, province(s) of residency, encryption/tokenization state, and whether data was exfiltrated or recovered.

2\. Evaluate \*\*PIPEDA RROSH\*\* (sensitivity + probability of misuse) and \*\*Quebec Law 25 risk of serious injury\*\*.

3\. Check sector/contractual overlays (e.g., AML/FINTRAC hold requirements, payment-network rules, and lender/sponsor notice duties).



\### Phase 3: Notification \& Escalation (As Soon As Feasible / Promptly)

\* \*\*If Threshold Met:\*\* Prepare regulator submissions (OPC / CAI), third-party mitigation notices (where applicable), and clear individual notices (what happened, data types, mitigation steps for customers, contact channel).

\* \*\*If Threshold Not Met:\*\* Document the written sensitivity and misuse rationale; still log the event in `breach-register-template.csv`.



\### Phase 4: Closure, Register \& Remediation (Post-Containment)

1\. Verify root-cause fix and re-test controls (update PIA Risk Register / `03-vendor-and-dpa-review/tiering-matrix.csv` if scope changed).

2\. Record determination date and enforce at least a \*\*24-month\*\* retention floor in the breach register (longer if litigation hold or provincial/sector rules require).

3\. Run a blameless post-mortem within 10 business days.

