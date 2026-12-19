# Tabletop Dry Run: Misdirected Loan Decision Email

## 1. Scenario
A *CreditServ* operations analyst accidentally emails a PDF loan-review summary (applicant name, address, income band, partial account reference, and a **conditional approval/decline note**—no SIN) to an external recipient with a similar email address in **Quebec**. The recipient replies within 30 minutes saying they deleted the email, though *CreditServ* cannot independently verify whether it was forwarded or cached.

## 2. Step-by-Step Counsel Response

### Phase 1: Containment & Privilege (0–4 Hours)
* Direct IT/SecOps to log the incident under legal privilege framing.
* Confirm whether DLP/mail-gateway quarantine or recall is possible.
* Instruct the analyst not to forward or paste the PDF into team chat or general operational tickets.

### Phase 2: Harm Assessment (4–24 Hours)
* **PIPEDA RROSH:** Financial/credit context is moderately sensitive, and an external misdelivery carries misuse risk—even if mitigated by a quick reply—because forwarding/caching was not forensically ruled out.
* **Quebec Law 25:** Assess risk of serious injury for the Quebec resident, including whether automated/adverse-decision context creates reputational or financial harm.

### Phase 3: Notification Decision
* Because external disclosure occurred without verified non-retention, lean toward **cautious escalation**:
  * Document the sensitivity and probability-of-misuse rationale.
  * Notify the affected applicant directly with practical credit/account protection steps.
  * Evaluate OPC/CAI reporting based on final verification.
  * Send a written non-disclosure and deletion confirmation request to the unintended recipient.

### Phase 4: Closure & Remediation
* Enforce recipient-domain confirmation and DLP attachment warnings on outbound loan emails.
* Conduct targeted analyst coaching.
* Record the event in `breach-register-template.csv`, enforcing at least a **24-month** PIPEDA retention floor.
