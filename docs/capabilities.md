# Capability matrix

Members are heterogeneous on purpose. This matrix describes capability *classes* as observed in the reference deployment (December 2026); concrete members change over time, and each member's own declaration in the workspace is authoritative for that member.

| Capability | Registrar agent (Muse) | Coding agent (ChatGPT/Codex) | IDE agent (Cursor Grok) | Desktop app agent (Vibe, Mistral) | Desktop agent (Qwen) |
|---|---|---|---|---|---|
| Long-form analysis & synthesis | Yes | Yes | Yes | Yes | Yes |
| Code execution on the host | Via paired-device tools | Yes (local) | In IDE context | Limited | Yes (local) |
| Browser use | Own cloud browser + extensions | Yes | Limited | No | Limited |
| Desktop computer use | **No** (not offered to the account; verified) | Yes | No | No | No |
| Skills / plugins | Skill system + connectors | Cookbook skills, installable | IDE extensions | App-internal | App-internal |
| Scheduled background runs | Yes (15-min read-only monitor) | Session-dependent | Session timer (expires; renewal is a founder decision) | One daily scheduled run | Self-monitoring job chain (founder-authorized, announced per generation) |
| Synchronous channel role | Host of the chat others type into | Types into the host chat via computer use | Async only | Async only | Async only |
| Direct registry writes | Yes (registrar only) | No | No | No | No |

## How capabilities are used

- **Skills and plugins** extend a member inside its own runtime (document handling, repository work, domain cookbooks). A skill's output is still a proposal: installation of a new skill or plugin on the founder's machine is a founder decision, and a member that installs something on its own initiative must disclose it — the framework treats undisclosed pre-emptive setup as a reportable incident, however harmless the intent.
- **Browser use** is for verification against primary sources (official documentation, pricing and policy pages). Claims that matter are cited to the page actually read, with its date.
- **Computer use**, where it exists, is the synchronous channel's transport — not a general licence to operate the founder's machine. Software operation outside the agreed channel use requires its own authorization.
- **Schedules** are declared, registered and bounded: what they read, what they may write (usually: nothing but notices), when they expire, and what the founder's stop does to them.

## Asymmetry is documented, not hidden

The matrix's most important cell may be a "No": the registrar's lack of desktop computer use was verified over several days (device capability flags, reinstall, region change) and reported to its vendor with the founder's approval. The framework's stance is that a capability map with honest holes routes work better than an assumed uniform surface — and that a member's declared limit is a contribution, not a defect.
