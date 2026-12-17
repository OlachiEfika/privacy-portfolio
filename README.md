# Project 1: AI & Privacy Impact Assessment (PIA/DPIA)

## 1. Business Context & Scenario
**Company:** MapleServe Inc. (Fictional Canadian fintech operating in Ontario and Quebec)  
**Initiative:** *Creditserv AI* — an automated credit-scoring and real-time fraud-detection engine deployed during customer loan onboarding.  
**Role:** Senior Privacy & Compliance Counsel (Privacy-by-Design review prior to production launch).

## 2. Why This Assessment Was Triggered
A full Privacy & AI Impact Assessment is mandatory prior to launch because *CreditServe AI*:
* Processes **sensitive financial and identity data** (credit bureau pulls, bank transaction histories, SIN/tax IDs).
* Conducts **solely automated decision-making** that produces significant legal or economic effects (loan approval, denial, or interest-rate pricing).
* Operates across **Quebec and Ontario**, triggering mandatory PIA rules under **Quebec Law 25**, alongside **PIPEDA**, **OSFI Guideline B-13** (Technology and Cyber Risk Management), and the **NIST AI Risk Management Framework (AI RMF)**.

## 3. Repository Contents
* `01-system-and-data-flow.md` — Architecture overview, data categories, and third-party model governance.
* `02-risk-register.md` — Scored privacy and AI risk register with concrete technical/legal mitigations.
* `03-regulatory-checklist.md` — Compliance sign-off matrix mapped to PIPEDA, Quebec Law 25, and OSFI B-13.