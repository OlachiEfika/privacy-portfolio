# Legal Advisory Memo: Wellness-Linked Term Life & Health Product

**TO:** VP, Product Development; Chief Underwriter; Head of Policy Administration  
**FROM:** Legal Counsel, Privacy & Insurance  
**RE:** Privacy Governance, Consent Architecture & Automated Underwriting Review  

---

## 1. Executive Summary
This memo sets out the privacy requirements and practical conditions for launching the **Wellness-Linked Term Life & Health Product**, which pairs a digital underwriting application with optional wearable/wellness telemetry and third-party paramedical/reinsurance feeds. **Recommendation: Conditional Approval** subject to implementing the consent, minimization, and vendor controls below prior to go-live.

## 2. Consent Architecture (Unbundled & Plain Language)
* **Core Underwriting & Policy Administration (Express Consent):** Obtain separate, clear express consent before collecting medical history, lifestyle disclosures, lab results, or physician statements. Explicitly name categories of recipients (reinsurers, paramedical vendors, labs, medical information bureaus, and independent advisors/MGAs).
* **Optional Wellness / Wearable Program (Opt-In Only):** Participation in wearable-linked premium discounts must be strictly optional and unbundled from baseline policy eligibility. Disclose clearly what metrics are pulled, retention limits, and that declining will not impact standard underwriting.
* **Marketing & Cross-Sell (Separate Opt-In):** Keep promotional/analytics consents independent of policy issuance. Withdrawal of marketing consent must suppress outreach immediately without affecting coverage.
* **Withdrawal Consequences:** Provide a plain-language notice explaining that revoking consent for core underwriting or claims verification may prevent the insurer from assessing risk or paying a claim.

## 3. Data Minimization & SIN Discipline
* **Social Insurance Number (SIN):** Suppress SIN collection from the general application form. Prompt for SIN *only* when a statutory tax-reporting trigger applies (e.g., specific registered or income-generating products).
* **Health Telemetry Scope:** Ingest only derived wellness-tier indicators (e.g., monthly activity band) into Policy Administration rather than raw minute-by-minute biometric or GPS location streams.

## 4. Data-Driven / Automated Underwriting Guardrails
* For automated triage or accelerated underwriting models, complete the release-gate checklist and risk register (`01-pia-and-ai-governance/`) before production rollout.
* **Quebec Law 25 Readiness:** Display upfront notice when an underwriting decision relies exclusively on automated processing, maintain plain-language disclosures of the principal parameters/factors used, and establish a documented **human-review and contestation workflow** for declined or rated-up applicants.
* **Retention & Policy Admin Alignment:** Separate operational analytics data from policy-record retention schedules (aligning statutory limitation periods, tax/AML holds, and defensible deletion timelines).

## 5. Action Items Before Launch
1. **Product / UX:** Split core underwriting, optional wearable, and marketing checkboxes on the digital application.
2. **Underwriting:** Document human-review SLA for contested automated decisions.
3. **Legal / Procurement:** Execute `data-sharing-rider-template.md` with brokers/MGAs, paramedical providers, and reinsurers prior to live data transmission.