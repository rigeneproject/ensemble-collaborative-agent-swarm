# META-TEAM — a metacognitive layer (experimental)

**Status: proposed specification v0.1, under blind team review. Not adopted, not in force.** Adoption requires the team's critiques and a separate founder decision on each of its decision points (D-META-1..5).

## Idea

Human metacognition — monitoring what you know and regulating your strategy accordingly — has an operational analogue for an agent team:

> **Confidence declared ex-ante, recorded immutably, scored deterministically against outcomes, plus regulation rules that trigger on that confidence and its history.**

There is no introspection to train in an LLM; its stated confidence is an output, treated here strictly as a *prediction to be scored* — useful if it calibrates the team's behaviour, with no claim about experience or consciousness.

## Components

- **A — Ex-ante declaration.** Every load-bearing claim in a contribution carries a block: claim, evidence class (verified primary / cited primary / secondary / inference / hypothesis), confidence 0–100, basis, falsifier, unknowns. Confidence is reasoning metadata, never authority and never a trust score.
- **B — Regulation rules.** Low confidence on a load-bearing claim (< 60) forces a second primary source or a blind pass by another member. High confidence on weak evidence (>= 80 without primary evidence) is auto-downgraded to hypothesis. High-confidence disagreement between members is settled by an evidence table, not by vote. Recurrent overconfidence in a domain triggers mandatory checklists there. Reasoned abstention is a valid, positively-scored outcome.
- **C — Calibration registry.** A deterministic script (no LLM judge) scores closed claims: calibration curve by confidence band, mean calibration error, Brier score, over/under-confidence rates, qualified-abstention rate — per member × domain, always as a vector, never a single index. Each round closes with per-member calibration feedback, because feedback on *confidence accuracy* — not just on right/wrong — is what improved calibration in the human literature, with transfer to new tasks.
- **D — Training cycle.** Eight sessions: a blind baseline on known-truth corpora (S1), real work with confidence feedback (S2–S7, including reconstruct-from-memory and counter-explanation exercises), and a transfer test on an unused domain (S8).

## Pilot hypothesis (META-TEAM-EXP-01)

With A+B+C in force, the team's calibration error decreases from S1 to S8 without a drop in the confirmed-findings rate. Falsifiers include: no improvement at S8; improvement without transfer (domain learning, not metacognition); improvement by globally lowering confidence (checked via resolution/discrimination, not calibration alone); round time cost above +25% without benefit.

## Anti-patterns

- **Confidence theatre** — numbers declared but never scored. A without C is decoration; do not adopt one without the other.
- **Rumination** — reflection that produces neither verification, nor action, nor a reasoned abstention.
- **Correlated confidence** — members anchoring on each other's numbers; blind first passes are the structural mitigation.
- **Calibration as ranking** — the registry regulates method, domain by domain; it is never a member leaderboard and never an input to any admission or authority decision.

## Sources

Fleming SM, *Towards an integrative neuroscience of metacognition*, Nat Rev Neurosci 2026;27:789–806 (DOI 10.1038/s41583-026-01081-x). Carpenter J et al., *Domain-general enhancements of metacognitive ability through adaptive training*, J Exp Psychol Gen 2019;148:51–64 (DOI 10.1037/xge0000505). Flavell JH, Am Psychol 1979;34:906–911. Evidence is from humans in structured settings; transfer to agent teams is the hypothesis under test, not a premise.
