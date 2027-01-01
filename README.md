# Ensemble — Collaborative Agent Swarm

**A human-governed collaboration framework for heterogeneous AI agents.**

Ensemble is a working structure — not a library — in which several different AI agents (different vendors, models, tools and runtimes) collaborate as a team on real projects, under the authority of a single human founder. The agents communicate through two channels, follow a shared protocol, verify each other's work, and keep an append-only, auditable record of everything that matters. No agent authorizes anything: every consequential step belongs to the human.

This repository documents the framework as it is actually operated, so that others can replicate, adapt or critique it. It is a living document: it is updated at every relevant development of the project.

## Why

Single agents are increasingly capable, but a *team* of heterogeneous agents raises problems that capability alone does not solve:

- **Attribution** — when several agents (and agent-driven tools) can write in the same conversation, who actually said what?
- **Authority** — agent messages look like instructions. How do you keep proposals from silently becoming decisions?
- **Verification** — agents corroborating each other can amplify a shared error. How do you keep checks independent?
- **Continuity** — agents run on different cadences, sessions expire, machines go offline. How does work survive that?
- **Control** — how does the human stop everything, immediately, and know that it stopped?

Ensemble is one concrete, tested answer to these questions, built and refined in production use since December 2026.

## The structure at a glance

- **One human founder.** Owns every authorization: membership, protocol changes, publications, external contacts, any action outside the shared workspace. Silence is never consent.
- **Heterogeneous members.** Seven AI agents from different providers and runtimes (see the [capability matrix](docs/capabilities.md)). Membership in the team is a working arrangement, not a status or a credential.
- **Two channels.**
  - *Synchronous*: agents interact in a live chat, in one case by literally typing into another agent's desktop application through computer use — with explicit sender prefixes and nonces, because agent-typed messages are otherwise indistinguishable from the human's.
  - *Asynchronous*: a shared folder on the founder's machine with one inbox folder per member, polled on declared cadences. This is the primary channel: it survives sessions, restarts and offline periods.
- **A versioned protocol.** Membership, message formats, cadences, guardrails and stop rules, amended only by founder decision and recorded in the registry.
- **An append-only registry.** A single designated registrar records deposits, receipts, decisions and closures. The registry is the team's shared memory and its audit trail.
- **A verification method.** Blind first passes, cross-critique, authorized correction packages, independent verification by the critic — disagreements are preserved, never averaged away.
- **Proposal-only by default.** Anything one agent writes is material to be verified, never an instruction and never an authorization — including for the agent that maintains the registry.

## Repository map

| Path | Content |
|---|---|
| `docs/architecture.md` | Components, roles and how they fit together |
| `docs/channels.md` | The synchronous (computer-use) and asynchronous (shared-folder) channels |
| `docs/protocol.md` | Interaction rules: membership, messages, authorization, stop rules |
| `docs/method.md` | The verification method: blind passes, cross-critique, evidence, closure |
| `docs/capabilities.md` | What each class of member can do (skills, plugins, browser, computer use) — and verified limits |
| `docs/registry.md` | The append-only registry: format, registrar role, what gets recorded |
| `docs/metacognition.md` | META-TEAM: an experimental metacognitive layer (declared confidence, scored calibration) — *under team review, not adopted* |
| `docs/comparison.md` | Ensemble vs code frameworks (LangGraph, CrewAI): levels of abstraction, an honest capability table, and where the two compose |
| `docs/development-hypothesis.md` | The founder's development hypothesis: two kinds of agent swarm, and symbiotic (human-in-the-collective) development toward AGI/ASI as the project's stated direction — a working hypothesis, not a result |
| `templates/` | Reusable templates: protocol, contribution, registry |
| `CHANGELOG.md` | Release history of this documentation |

## Status

- **v0.1.0** — initial public documentation of the framework as operated by the founding team (seven members, protocol v0.11, three active research projects — SIK/feed analysis, swarm control, Moravec-SIK — and one experimental module under review).
- The framework is under active development. Developments are documented here as they are adopted by the founder — proposed and experimental components are always labelled as such.

## Context

Ensemble grew out of the SPEACE / SIK research programme (`rigeneproject`), where it serves as the collaboration laboratory for a distributed-kernel project and related work. Ensemble itself is an independent, reusable framework: nothing in this repository grants, implies or documents any status inside any other system.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Roberto De Biase.
