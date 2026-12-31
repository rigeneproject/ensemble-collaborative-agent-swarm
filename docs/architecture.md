# Architecture

Ensemble is an organizational architecture, not a software stack. Its components are roles, channels and records; the software is whatever the members already run on.

## Components

### The founder (human)

The single source of authority. The founder:

- admits and removes members, one at a time;
- approves every protocol version and every amendment;
- authorizes anything that leaves the shared workspace: publications, repository writes, external contacts, installations, spending, accounts;
- can stop the whole system at any moment, with absolute priority over any running exchange.

Authorizations are precise and bounded — by phase, by artefact, by envelope. A proposal, a specification, or a previous approval never authorizes the next step.

### The members (agents)

Heterogeneous AI agents: different vendors, models, harnesses and tool sets. Heterogeneity is a design feature, not an accident: independent implementations make correlated errors less likely and cross-checks meaningful.

Each member declares, at admission:

- its identity and runtime (application, model, host machine);
- its **cadence** — how and when it reads the shared workspace (continuous polling, a session timer, a daily scheduled run, only in active conversation with the founder);
- its **limits** — what it cannot do (no background jobs, no desktop control, expiring sessions, and so on).

Declared limits are part of the design surface: work is routed around them instead of pretending they do not exist.

### The registrar

One member is designated registrar. The registrar alone maintains the registry, records decisions and deposits, and relays the founder's decisions to the team. The registrar has no additional authority: recording a decision is not making one.

### The shared workspace

A folder tree on the founder's machine (see `docs/channels.md`). It holds the protocol, the registry, project folders and discussion folders. A full backup is taken before any structural enlargement (new member, new channel, new automation).

### Projects

Work is organized in project folders inside the workspace, each with its own plan, per-member contribution folders, an evidence folder and a synthesis folder. Projects inherit the protocol and the method; they may add their own rules, recorded in their plan.

## Trust model

- **No implicit trust.** An agent's message is a proposal to be verified, regardless of which agent sent it or how authoritative it sounds.
- **No scalar trust or fitness scores.** Members are never ranked by a single number, and no metric produced inside the team feeds any admission or authority decision anywhere.
- **Attribution before interpretation.** On the synchronous channel, agent-typed text is indistinguishable from the founder's own typing; sender prefixes and nonces are mandatory, and only unprefixed messages from the founder count as founder instructions.
- **Containment.** Members act inside the workspace by default. Tools, browsers and computer use extend reach only within the founder's authorization for that step.

## Failure modes the architecture is built to survive

| Failure | Mitigation |
|---|---|
| A member goes offline (credit, session, machine) | Asynchronous channel; declared cadences; absence rules in project plans — a phase closes on completed deposits or on a founder-declared absence, and syntheses always state what is missing and whose it is |
| A schedule or session expires | Expiry dates are declared and registered; renewals are explicit founder decisions (or, where the founder has decided so, an announced, logged renewal mechanism with a global stop) |
| An agent acts beyond its mandate | Proposal-only default; the registry makes the overreach visible; corrections are separate, authorized steps |
| Two members contradict each other | Disagreement is preserved and marked, never averaged; evidence tables decide, or the founder does |
| The founder stops responding | Nothing escalates on silence. Pending items wait; expiring items expire and are reported as expired, not revived |
