# Crew index

classification: [ATTN-PUBLIC]

- **Scope:** Which pages describe how a crew of agents is organised, routed, coordinated and audited, whatever harness runs it?
- **Keywords:** crew, role card, subagent tier, routing, message format, safe point, night shift, quota, owner decision, audit, harness-agnostic
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** distilled from one working multi-agent crew's skill and docs, generalised; one example harness is [Hermes](https://github.com/xpleria/Xpherset), which maps these pages onto its own commands (see [../harnesses/00-harnesses-index.md](../harnesses/00-harnesses-index.md))

A crew is several agents, each with one role, working in one project under one orchestrator. Nothing here depends on a harness, a chat platform or a model vendor. Model classes appear as examples only. Project rules override these pages.

## Reading guide

- Choosing who does a piece of work: read [routing.md](routing.md), then the cards.
- Writing or sending a message between agents: read [message-format.md](message-format.md).
- Restarting, pausing or scheduling: read [safe-points-and-status.md](safe-points-and-status.md).
- Accepting a report: read [auditing-delegated-work.md](auditing-delegated-work.md).
- Several agents in one repository: read [../practices/one-writer-per-tree.md](../practices/one-writer-per-tree.md). It is not repeated here.

## Children

| File | What question it answers |
| --- | --- |
| [role-cards-coordination.md](role-cards-coordination.md) | What do the chief of staff, orchestrator, senior expert and lead engineer own, and when do they escalate? |
| [role-cards-delivery.md](role-cards-delivery.md) | What do the senior developer, researcher and junior developer own, and when do they escalate? |
| [subagent-tiers.md](subagent-tiers.md) | What is each subagent tier for, what must it never get, and how is its output checked? |
| [routing.md](routing.md) | Which work goes to which role or tier? |
| [message-format.md](message-format.md) | What does a crew message contain, and what do its types mean? |
| [safe-points-and-status.md](safe-points-and-status.md) | How do I learn whether an agent is at a safe point without waking it? |
| [machine-and-night-shift.md](machine-and-night-shift.md) | How do projects share one machine, and what runs unattended at night? |
| [quota-without-fallback.md](quota-without-fallback.md) | What do agents do when a usage limit is hit and no fallback provider is allowed? |
| [owner-decisions.md](owner-decisions.md) | How is a decision put to the owner, and when does proposed become decided? |
| [auditing-delegated-work.md](auditing-delegated-work.md) | Why is a report a claim, and how is it checked before commit? |
| [../practices/one-writer-per-tree.md](../practices/one-writer-per-tree.md) | How do parallel agents share a tree without collisions? |
