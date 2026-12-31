# 01 — Privacy Intake & Jurisdiction Triage

> **Regulatory status:** Last verified December 31, 2026 against PIPEDA, Quebec Law 25 (`c. P-39.1`), and AB/BC PIPA. Educational reference only — not legal advice.

**Entity:** Arewa Financial *(composite fintech case study)*  
**Feature:** `feature/ai-onboarding-v1` (AI-Assisted Credit & Onboarding Flow)  
**Product Owner:** Retail Credit Product Team  
**Privacy Counsel Review:** Pre-launch gate (Sprint 14)

---

## A. Jurisdiction & Trigger Decision Tree

| Trigger Question | Yes / No | Statutory Implication (2026 Baseline) | Required Artifact |
|---|---|---|---|
| Collects personal information of Canadian consumers in commercial activity? | **Yes** | **PIPEDA** applies (federal private-sector baseline; accountability, consent, safeguards, RROSH breach reporting, 24-month breach-record retention). | RoPA update + PIA |
| Includes **Quebec residents** or data transferred outside Quebec? | **Yes** | **Quebec Law 25 (`c. P-39.1`)** applies: mandatory PIA prior to cross-border transfer, French-language parity for privacy notices, confidentiality incident register (5-year retention), and *risk of serious injury* reporting. | Cross-border PIA + FR/EN notices |
| Uses technology to **identify, locate, or profile** users? | **Yes** | Law 25 **s. 8.1**: tracking/profiling features must be deactivated by default, with clear upfront notice and affirmative opt-in. | UI default-off verification |
| Makes an **automated decision** with significant legal/credit effect? | **Yes** | Law 25 automated decision-making transparency: notify user, provide access to principal factors/parameters, and offer opportunity to submit observations / human review. | Notice + human-in-the-loop SOP |
| Collects **sensitive financial / identity data**? | **Yes** | Express, affirmative consent required (no pre-checked boxes or silence). | Consent UX sign-off |

---

## B. Statutory Blocker vs. Commercial Trade-Off Rubric

| Proposed Feature Element | Classification | Rationale & Action |
|---|---|---|
| Missing French-language equivalent of onboarding privacy notice | **Hard Statutory Blocker** | Cannot launch to Quebec residents without equivalent FR/EN notice clarity. Must ship at v1. |
| Vendor contract permits training foundation AI models on customer KYC data | **Hard Statutory Blocker** | Incompatible with purpose limitation and sensitive financial data consent. Disable via DPA redline. |
| Behavioral telemetry (keystroke cadence, scroll depth, device gyro) proposed for "future fraud tuning" | **Operational Trade-Off** | Not strictly necessary for v1 credit underwriting. Defer to Phase 2 pending separate necessity & Law 25/express-consent review (see `ADR-001`). |
| Real-time credit-bureau API latency vs. batch pull | **Non-Privacy / Ops** | Neutral provided encrypted in transit and logged with distinct retention trigger. |