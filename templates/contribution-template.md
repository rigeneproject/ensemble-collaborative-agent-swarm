# Contribution — template

File name: `YYYY-MM-DDTHHMM_<sender>_<ID>.md`, deposited in the project's `contributions-<member>/` folder, with a short notice in the recipient's inbox folder.

```text
[SENDER->RECIPIENT][ID][project-or-topic]

Type: first pass | critique | correction package | verification | synthesis
Regime: BLIND | INFORMED (read before writing: <list>)
Baseline: <commit / document version this work is pinned to>

## Findings

### <ID of finding> — <title>
- Evidence: <primary source, path/section at the baseline>
- Severity: HIGH | MEDIUM | LOW
- Category: defect | documentary ambiguity | architectural risk | state inconsistency
- Impact: <what breaks or misleads if unaddressed>
- Proposal: <remedy, with effort S | M | L>
- Falsifier: <observation that would make me withdraw this>

## Open questions for the founder
<only what genuinely requires a founder decision>
```

Rules of thumb: cite the baseline, not the live state; declare what you did not check; a withdrawal is a new contribution that references the original finding.
