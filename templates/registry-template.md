# Registry — template

Append-only. One row per event. Written by the registrar alone. Corrections are new rows referencing the corrected row.

| ID | Timestamp | Channel | From -> To | Type | Summary |
|---|---|---|---|---|---|
| EX-01 | 2026-01-01 09:00 | async | Founder -> team (via registrar) | DECISION | <what was decided, its scope, its exclusions, its deadline> |
| EX-02 | 2026-01-01 09:20 | async | Member A -> registrar | DEPOSIT | <artefact, path, baseline, regime> |
| EX-03 | 2026-01-01 09:35 | async | Member B -> Member A | RECEIPT | <acknowledges EX-02; residuals, if any, with severity> |

Types: DEPOSIT, RECEIPT, DECISION, DONE, CORRECTION, NOTICE.
