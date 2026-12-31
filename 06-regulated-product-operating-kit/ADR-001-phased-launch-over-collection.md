# ADR-001: Phased Launch — Defer Optional Behavioral Telemetry

> **Regulatory status:** Last verified December 31, 2026. Composite decision record for Arewa Financial (`feature/ai-onboarding-v1`).

* **Status:** Accepted
* **Decision Date:** 2026-12-31
* **Entity:** Arewa Financial
* **Owners:** Privacy Counsel, VP Product (Retail Credit), Security Engineering
* **Related Module:** `01-intake-and-triage.md`

---

## Context
During pre-launch triage for Arewa Financial's AI-assisted onboarding flow (`feature/ai-onboarding-v1`), Product proposed collecting continuous behavioral telemetry (keystroke cadence, scroll velocity, and device orientation) alongside standard KYC and credit-bureau inputs. Engineering intended to store this telemetry for future fraud-model experimentation, with no v1 underwriting dependency.

## Options Considered
1. **Block launch** until Product completes a full behavioral-profiling necessity assessment and updates FR/EN consent flows. *(Unnecessary schedule delay with zero v1 customer value.)*
2. **Ship with telemetry enabled by default** and rely on a broad privacy policy statement. *(Violates PIPEDA data minimization and Quebec Law 25 s. 8.1 default-off profiling requirements.)*
3. **Phased launch (Selected):** Strip non-essential behavioral telemetry from v1, ship the core underwriting flow on schedule, and gate future telemetry behind a separate Phase 2 PIA and opt-in consent flow.

## Decision
We selected **Option 3 (Phased Launch)**.
* **v1 Scope:** Collect only fields strictly necessary for identity verification, credit underwriting, and statutory AML/KYC compliance.
* **Phase 2 Gate:** Behavioral telemetry remains disabled in production by default. Any future activation requires documented model lift justification, updated FR/EN disclosures, and explicit opt-in consent.

## Accepted Residual Risk & Controls
* **Residual Risk:** Fraud team cannot benchmark experimental behavioral signals during the first 90 days post-launch.
* **Mitigating Controls:** Existing velocity checks, device-fingerprint reputation rules, and manual review queue remain active.
* **Audit Trail:** Data-minimization configuration verified in staging prior to release; retention triggers mapped in `02-data-mapping-and-ropa`.