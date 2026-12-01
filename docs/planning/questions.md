# Questions and decisions

The log of what the Product Owner decided while this plan was written. It records answers given, not questions left open — a question with no answer would have blocked the plan instead of appearing here.

| # | Question | Answer | Answered by | At (UTC) | FRDs affected |
|---|---|---|---|---|---|
| Q1 | Which documents should the plan be written from — is the BRD the whole set, or are there further documents (SRS, TDD)? | This BRD is the whole set. No SRS or TDD was registered, so architecture signals are unknown and are recorded as such in every FRD's estimate evidence. | Product Owner | 2026-12-01T05:37:04Z | All — **superseded by Q3 and Q4**; the TDD was registered later and every FRD was rewritten from both sources |
| Q2 | Requirement BRD-001-R016 says every reservation, release and layout change is recorded "so the facilities manager can report on usage", and §2 expects reliable daily usage figures. Does the plan build a report or export, or the record only? | Record only, no report surface. The activity record is built with who and when; no report screen and no export are in scope. | Product Owner | 2026-12-01T05:37:52Z | F-008 (one FRD, no UI); F-005 (keeps any cross-person view out of scope) |
| Q3 | The PO asked that project setup be recorded as a feature. Setup can only be planned from a source that states the stack, data store, environments and deployment. How should it get into the plan? | Give a file path to a setup document. | Product Owner | 2026-12-01T06:08:05Z | All — led to Q4 and the five setup FRDs (F-009 to F-013) |
| Q4 | Is `C:\Users\Arunima\Desktop\IRIS_codebase\demo-projects\TDD-desk-booking.md` the setup document to plan from? | Use TDD-desk-booking.md. Registered as TDD-001, version 1.0; 40 sections and 38 requirements recorded. | Product Owner | 2026-12-01T06:08:15Z | F-009 to F-013 and all features whose estimates, dependencies and requirement citations were rewritten |
| Q5 | Facilities usage reporting: the TDD §6.3 and §8 specify a `GET /admin/usage` endpoint returning daily counts with CSV download and an `/admin/usage` screen; the PO's earlier answer was record-only. Which one stands? | Keep record only, note the deviation. The TDD's usage endpoint and screen are deliberately not planned, and plan.md records that the TDD says otherwise. | Product Owner | 2026-12-01T06:08:20Z | F-008 (builds the audit record only, no report or export); F-002 (the usage endpoint and screen stay out of scope) |
| Q6 | Does the company SSO already expose an `office-admin` group claim, or must one be created? TDD-001 §12 lists this as an open question and it changes the size of the sign-in work. | It exists — read the claim. Nothing extra is built to create or maintain the group. | Product Owner | 2026-12-01T06:08:34Z | F-010 (sign-in only reads the claim; its estimate keeps High risk because no SSO sandbox is named) |

## Notes on recording

- `BRD-001` §5 is a numbered list of eleven business requirements. Each item is recorded as its own section (`5.1` … `5.11`), and §3 and §6 are split the same way, so that a requirement is cited, planned and verified one at a time.
- Q1 was answered before the TDD existed; Q3 and Q4 supersede its "whole set" answer. The plan is now written from both `BRD-001` and `TDD-001`, and the architecture-signal disclaimer no longer applies.
- Q5 confirms Q2 after the TDD conflict was found. Both answers stand: record only, no report surface.
- No question was waived and none blocked the plan.
