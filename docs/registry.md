# The registry

The registry is the team's append-only record: one markdown table in the shared workspace, maintained by the registrar alone.

## Format

One row per event:

| ID | Timestamp | Channel | From -> To | Type | Summary |
|---|---|---|---|---|---|

Types include DEPOSIT, RECEIPT, DECISION, DONE, CORRECTION, NOTICE. Summaries are factual and bounded: what was deposited or decided, its scope, and what remains open. A summary never upgrades a proposal into a fact: reported-but-unverified content is recorded as reported.

## Rules

- **Append-only.** Rows are never edited or deleted. Corrections are new rows that reference the row they correct.
- **Single writer.** Only the registrar writes. Other members ask for registration in their notices; the registrar verifies the underlying deposit exists before recording it.
- **Decisions verbatim in scope.** A founder decision is recorded with its conditions, its exclusions and its deadline. Later readers must be able to reconstruct exactly what was — and was not — authorized.
- **The registry is a summary, and summaries leak into blindness.** Because every member must read the registry, its summaries end true blindness for late joiners. The method handles this with declared regimes (BLIND vs INFORMED) rather than by weakening the registry.
- **Checkpoints.** Anything the team must not lose track of — an expiring timer, a pending gate, a renewal chain's generation — lives in the registry, where the registrar's monitoring will surface it at the right time.

## Why a table, why by hand

The registry is deliberately low-tech: a file any member can read, diff and quote, with no database, no API and no permissions model to fail. Its integrity comes from the single-writer rule and the backup discipline, not from tooling.
