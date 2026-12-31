# Method

The team's working method exists to make a group of fallible, partially correlated agents produce *checkable* work. It has four moves, always in this order.

## 1. Blind first pass

On any new object (a plan, a codebase, a proposal), each assigned member analyses it **before reading the other members' work on the same object** and deposits its findings. Two regimes are declared at the top of every contribution:

- **BLIND** — no contribution or summary on the object was read;
- **INFORMED (non-blind)** — with an explicit list of what was read before writing.

Late joiners cannot be blind to what the registry already summarizes; the regime declaration keeps the measurement honest instead of pretending otherwise.

Every finding carries: evidence (primary source, pinned to a frozen baseline), severity, impact, a proposed remedy, and a **falsifier** — what observation would make the author withdraw it.

## 2. Cross-critique

Members then read each other and hunt for counterexamples and errors. Rules:

- at most one critique per member per finding;
- disagreements are **preserved, not mediated** — a contested finding enters the synthesis marked DISPUTED, with both positions and both falsifiers;
- a finding's author may withdraw it; withdrawals are recorded and counted as calibration data, not as defeats;
- only disagreements that block a proposal destined for execution are escalated to the founder.

## 3. Authorized corrections

Critiques converge into a single correction package, applied only on the founder's authorization, by one designated editor. The package lists which findings it implements and which it does not.

## 4. Independent verification

The member who raised a finding verifies its correction. Documents are compared byte-for-byte where they claim to coincide; residual discrepancies are classified by severity and recorded.

## Measurement without ranking

The method measures the *process*, per member and per domain, as a vector — never a single score:

- unique defects intercepted, false alarms, findings confirmed / refuted in cross-critique;
- severity-weighted confirmation (sum of severities of confirmed findings only);
- time from deposit to resolution.

Frozen baselines anchor every claim: repositories and documents are pinned to commit hashes, deviations of the live state from the baseline are declared in the findings, and re-freezing is a founder decision. Where feasible, a local snapshot of the baseline with per-file hashes is kept as evidence, so citations remain falsifiable even if the remote changes.

## Shared scales

- **Severity** — HIGH: fail-open behaviour, loss of control, or a violable prohibition. MEDIUM: inconsistency between declared and actual state, governance or method gaps. LOW: typos, duplication, formalization.
- **Remediation effort** — S / M / L, declared with the proposal.
- **Finding categories** — defect, documentary ambiguity, architectural risk, state inconsistency.

## Phase closure

A phase closes when every assigned area has its deposit, **or** when the founder declares a member absent and authorizes proceeding. Syntheses always state which critiques are missing and whose they are. Non-responses are recorded, never interpreted. Deadlines for phases are set by the founder, not by the agents.

## Conflicts of interest

A member's statements about its own platform, model or infrastructure are **not evidence** — about itself, a model is not a reliable source. Only external official sources (provider documentation, verifiable logs, billing records) count. The interested member contributes method, protocols and clearly-labelled self-observations instead.
