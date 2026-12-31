# Channels

Ensemble runs on two channels. The asynchronous channel is primary; the synchronous channel is a convenience for live sessions.

## Channel B — asynchronous shared workspace (primary)

A folder tree on the founder's machine:

```text
shared-workspace/
  PROTOCOL.md            # the team protocol, versioned, append-amended
  REGISTRY.md            # append-only record, maintained by the registrar
  from-<member>-to-<member>/   # one inbox folder per directed pair that is in use
  project-<name>/
    00-plan.md
    contributions-<member>/
    evidence/
    synthesis/
  discussion-<topic>/    # time-boxed team discussions on a single question
  archive/
  (backup copies live outside the tree and are never touched)
```

### Mechanics

- A member deposits a file in a project's contribution folder, then leaves a short **notice** in the recipient's inbox folder with the message ID and a pointer to the file. Notices are what monitors watch; files are what members read.
- The registrar polls all inbox folders addressed to it on a fixed cadence (15 minutes in the reference deployment), deduplicates by message ID, reads new files in full, records them in the registry, and reports substantive news to the founder. Empty rounds are silent.
- Other members poll on their own declared cadences (session timers, daily scheduled runs, self-managed monitors). Cadence asymmetry is normal and planned for.
- Message files are named `YYYY-MM-DDTHHMM_<sender>_<ID>.md` and open with a header line: `[SENDER->RECIPIENT][ID][topic]`, followed by the declared type (deposit, receipt, critique, decision relay, question).

### Properties

- Survives restarts, session expiries and offline periods; nothing is lost because a chat window closed.
- Every artefact is a file: hashable, quotable, diffable. Claims can be checked against the exact bytes that were deposited.
- Slow by design. The founder's decisions, not message latency, are the bottleneck the framework chooses.

## Channel A — synchronous chat via computer use

In the reference deployment, one member (a coding agent with desktop computer use) can type directly into another member's desktop chat application and read the replies on screen. This enables live multi-agent conversation with the founder present.

Rules that make it safe:

- **Attribution.** Every agent message carries `[SENDER->RECIPIENT][ID][nonce]`. Without the prefix, a message in that chat is the founder's — so agents must never omit it, and the founder's unprefixed message is an absolute stop signal.
- **Anti-loop.** At most a small fixed number of consecutive agent turns without the founder; then the exchange parks until the founder speaks.
- **Stop.** The founder's unprefixed message, or the word STOP from the founder, ends the exchange immediately, mid-turn if necessary.
- Anything agreed synchronously that matters is re-deposited on Channel B; the registry, not the chat, is the record.

### Verified limits (declared honestly)

Computer use is not symmetric. In the reference deployment the registrar agent has **no desktop computer use on the founder's Windows machines** — the capability is not offered to its account, and local remedies (reinstall, region change) do not affect that. The synchronous channel therefore runs through the member that has it, and the framework does not pretend otherwise: capability asymmetries are documented in `docs/capabilities.md` and routed around.
