# Notice & Escalation Checklist — CreditServ Privacy Incidents

Use this checklist as a pre-send gate before filing regulator notices or issuing individual notifications.

## 1. Threshold & Scope Verification
* [ ] Confirm whether the event is a **PIPEDA RROSH** breach (sensitivity + probability of misuse).
* [ ] Confirm whether the event is a **Quebec Law 25** confidentiality incident posing a **risk of serious injury**.
* [ ] Map affected records to `ROPA` IDs, provinces of residency, encryption/recovery status, and estimated record counts.

## 2. Regulator Filings (As Soon As Feasible / Promptly)
* [ ] **OPC (PIPEDA):** Include circumstances/cause, date or period, categories of personal information, estimated affected individuals, mitigation steps, notice plan, and a contact person.
* [ ] **CAI (Quebec Law 25):** Prepare required notice for Quebec residents where serious-injury risk is met; file rolling updates if forensic facts evolve.

## 3. Individual Notice Content
* [ ] Plain-language summary of what happened and approximate timing.
* [ ] Specific categories of personal information involved (avoid unnecessarily exposing raw identifiers).
* [ ] Actions *CreditServ* took to contain/remediate, concrete steps the individual can take (e.g., password reset, fraud alerts, credit monitoring), and a dedicated support/privacy contact.
* [ ] Check indirect-notification exceptions (further harm, undue hardship, or missing contact info) before using substitute notice.

## 4. Third Parties & Regulatory Overlays
* [ ] Notify organizations/authorities that can mitigate harm (e.g., payment networks, credit bureaus, law enforcement, or lending partners).
* [ ] Verify any AML/FINTRAC or litigation holds so containment/deletion does not destroy legally required records.

## 5. Register & Privilege Hygiene
* [ ] Log the incident (even if no-RROSH / no serious injury) in `breach-register-template.csv` with determination date and at least a **24-month** PIPEDA retention floor.
* [ ] Keep counsel-directed harm analysis and draft notices separate from general operational tickets.