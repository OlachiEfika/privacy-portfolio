# Project 4: Privacy Incident & Breach Response Playbook

## 1. Business Context & Scope
**Entity:** CreditServ (Fictional Canadian fintech operating in Ontario and Quebec)  
**Role:** Senior Privacy & Compliance Counsel  
**Governing Benchmarks:** PIPEDA (RROSH reporting & 24-month breach register), Quebec Law 25 (confidentiality incident notice & register), financial-sector/OSFI escalation expectations, and Project 3 DPA vendor SLAs (48h preferred / 72h fallback with interim notice).

## 2. Repository Contents
* `incident-response-playbook.md` — Phased response runbook, RACI matrix, harm-assessment rubric, and notification decision gates.
* `breach-register-template.csv` — Standardized, audit-ready incident log capturing both reportable and non-reportable safeguard breaches (no raw PII).

## 3. Core Governance Principles
* **Privilege & Evidence Hygiene:** Legal directs harm thresholds and external notices; technical teams preserve sanitized forensic artifacts in restricted evidence stores rather than copying raw PII into tickets or logs.
* **No Silent Drops:** Every confirmed or reasonably suspected safeguard breach—including vendor incidents and no-RROSH events—gets a register entry.