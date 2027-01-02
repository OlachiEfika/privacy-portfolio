# Regulated Product Privacy & GRC Operating Kit

> **Regulatory status:** Last verified December 31, 2026 against statutory text and published regulator guidance (OPC, CAI). Sanitized reference model using fictional systems and data (*Arewa Financial*) — not legal advice.

An end-to-end operational module demonstrating how privacy counsel **translates Canadian and international data protection law into workable product, security, and procurement workflows**—separating hard statutory blockers from commercial trade-offs and leaving an audit-ready paper trail.

## Worked Case Study: AI-Assisted Credit & Onboarding Flow (`feature/ai-onboarding-v1`)

| File | Purpose | Status |
|---|---|---|
| [`01-intake-and-triage.md`](./01-intake-and-triage.md) | Jurisdiction decision tree & statutory-blocker vs. operational-tradeoff rubric | Live |
| [`triage-app/`](./triage-app) | **Interactive Privacy Intake & Triage Web App** — zero-backend, client-side tool mapping product triggers to PIPEDA/Law 25 obligations, blockers vs. trade-offs, and a sprint-ready Markdown ticket | [Live Demo (AWS S3)](http://arewa-privacy-triage-demo.s3-website.ca-central-1.amazonaws.com/) |
| [`ADR-001-phased-launch-over-collection.md`](./ADR-001-phased-launch-over-collection.md) | Privacy Decision Record documenting how legal unblocked launch by phasing optional telemetry | Live |
| `02-pia-and-design-changes.md` | *Before/after* Privacy-by-Design changes & human-in-the-loop escalation | Planned |
| `03-vendor-dpa-fallbacks.md` | Commercial fallback ladder for AI/KYC vendor redlines | Planned |