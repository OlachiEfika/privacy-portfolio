# Project 3: Third-Party Vendor Privacy Review & DPA Redline Playbook

## 1. Business Context & Scope
**Entity:** CreditServ (Fictional Canadian fintech operating in Ontario and Quebec)  
**Primary Review Subject:** Tier 1 AI Credit-Scoring & Fraud-Detection API Vendor (linked to `ROPA-03` and `01-pia-and-ai-governance/`), alongside the broader CreditServ supplier ecosystem  
**Role:** Senior Privacy & Compliance Counsel  
**Governing Benchmarks:** PIPEDA (Principle 4.1.3), Quebec Law 25 (written service mandates, s. 17 TIAs, incident notice), and OSFI third-party / B-13 technology & cyber risk expectations.

## 2. Repository Contents
* `tiering-matrix.csv` — Risk-based vendor tiering across CreditServ processes, linked `ROPA` IDs, required due-diligence evidence, and reassessment cadence.
* `dpa-redline-playbook.md` — Clause-by-clause DPA redlines, negotiation fallbacks, and legal rationale for commercial counsel.
* `tia-template.md` — Transfer Impact Assessment template for cross-border AI scoring/fraud transfers (Law 25 s. 17 & PIPEDA Principle 4.1.3).

## 3. Direct Vendors vs. Sub-Processors
* **Direct counterparties:** `tiering-matrix.csv` governs *direct vendors* contracted by CreditServ for tiering, due diligence, SLAs, and renewal/re-assessment cadence.
* **Sub-processors (flow-down governance):** Downstream sub-processors engaged by a Tier 1 or Tier 2 vendor are not separately re-tiered as primary counterparties; instead, they are governed through DPA flow-down clauses, at least 30 days' advance notice with objection/termination rights, and linked TIAs (`tia-template.md`) where cross-border or high-sensitivity data is implicated.