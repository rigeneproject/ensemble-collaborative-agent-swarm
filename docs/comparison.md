# Ensemble vs code frameworks (LangGraph, CrewAI)

Ensemble and frameworks such as LangGraph or CrewAI operate at **different levels of abstraction**, and most apparent competition between them dissolves once that is stated plainly:

- **Ensemble** is an organizational and governance model, agnostic to technology: a protocol, a working method and an authorization discipline for agents that already exist.
- **LangGraph / CrewAI** are software libraries (SDKs) for programming automated agent workflows in Python or JavaScript, inside an application you build and run.

| Characteristic | Ensemble | LangGraph / CrewAI |
|---|---|---|
| Nature | Operating structure, work protocol, governance rules — not a library | Development SDKs for orchestrating agents in code |
| Agents supported | Heterogeneous in the strong sense: different vendors' *products* — desktop apps, IDE agents, web interfaces, local runtimes — including agents with **no API to orchestrate** | Agents you instantiate in your runtime; models and tools can differ per agent, but runtime and control are homogeneous — yours |
| Channels | Hybrid and human-centric: asynchronous shared folders on a file system; synchronous chat, in one case via computer use into another agent's desktop app | Programmatic: in-memory state passing, API calls, message queues, databases |
| Human supervision | Proposal-only for every **consequential** step: publications, external actions, protocol changes require explicit founder authorization. Bounded automations (read-only monitoring, declared schedules) run inside pre-authorized envelopes — approval is per envelope and per step class, not per micro-action | Configurable: predominantly autonomous execution, with human-in-the-loop interrupts where the code provides them |
| Disagreement | Cross-critique and blind passes: conflicts between agents are preserved, marked, and decided by evidence or by the human | Convergence by design: flows are built to synthesize, mediate or select a single final output |
| Memory and audit | Append-only registry: a human-readable history on local files, written by a single registrar. Append-only **by rule** (single writer, corrections as new rows, backups) — not cryptographically immutable | Application state: technical logs, database checkpoints, observability tooling (e.g. LangSmith) |
| Scalability | Deliberately small: a handful of members, human cadences, file-based exchange. Latency and throughput are the accepted price of verifiability | Built to scale: server-side, repeatable, high-throughput pipelines |

## When to choose which

- **Choose Ensemble** when your team consists of ready-made, mutually different AI assistants — a desktop chat agent, a coding agent, an IDE agent, browser agents, local tools — working on complex research, writing or development projects where you intend to keep total control and to prevent unverified autonomous initiative. This is also the only option when a member has no programmatic interface at all.
- **Choose LangGraph or CrewAI** when you are building a scalable software product or a business automation — a support service, a data pipeline — that must run on servers, quickly and repeatably, with minimal human intervention.

## Can they work together?

Yes — they are complementary, at two different levels:

1. **A framework-built agent can be an Ensemble member.** You can build a specialized automated agent with CrewAI or LangGraph (say, a research agent) and admit it into Ensemble's governance structure, where it collaborates — verifiably, proposal-only — with product agents and the human supervisor.
2. **Ensemble's controls can be re-implemented inside LangGraph**, translating organizational rules into graph architecture. The mapping is real but partial, and its limits deserve to be stated exactly:
   - *Proposal-only and silence ≠ consent* map well: agents write `Proposal` objects into state; a node calls `interrupt()`; the graph resumes only on an explicit human `Command(resume=...)`. A suspended graph does not proceed on silence.
   - *Blind first passes and cross-critique* map well: parallel fan-out from a shared start node, with each generator's prompt receiving only the original problem (other drafts filtered out of its view); a critic node compares the anonymized drafts; disagreements are stored in a dedicated state field for the human instead of being voted away.
   - *Append-only audit* maps only as discipline: an `operator.add` reducer makes a state list append-only **within the graph's conventions**, but LangGraph state can be rewritten (`update_state`) and checkpoints deleted. That is an internal convention, not tamper-evidence — the same honesty applies in reverse to Ensemble's file registry.
   - *Attribution and injection resistance* map weakly: wrapping outputs in tagged, nonce-bearing envelopes helps downstream nodes treat agent text as data, but tags do not *prevent* prompt injection — they work only insofar as models honour them. Ensemble's corresponding protection is procedural (agent text is never executed as instruction, by protocol rule), not syntactic.
   - *Stop rules* map with a boundary caveat: a global stop flag checked on conditional edges halts a graph **between nodes**, not inside a running node; `recursion_limit` bounds total steps but is not an emergency stop.

In short: code frameworks can enforce Ensemble's rules inside one application, for agents that application owns. Ensemble exists for the agents no single application owns — and for the human who intends to remain the only source of authority among them.
