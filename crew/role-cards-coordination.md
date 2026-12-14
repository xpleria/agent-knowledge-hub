# Role cards: coordination roles

classification: [ATTN-PUBLIC]

- **Scope:** What do the chief of staff, orchestrator, senior expert and lead engineer each own, refuse and escalate?
- **Keywords:** role card, chief of staff, orchestrator, senior expert, lead engineer, owns, does not do, escalation, model class
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** distilled from one working multi-agent crew's role table; the hub's [orchestrator role](../roles/orchestrator.md)

Model classes are examples only. A crew may merge roles or leave some out. A project's crew page overrides these cards.

## Chief of staff

- **Purpose:** serves the owner across all projects, so no single project's crew has to.
- **Owns:** shared-resource booking (machine slots, memory), cross-project priorities as proposals, the night-shift schedule.
- **Does not do:** project work, writes in project folders, decisions in the owner's place.
- **Escalates:** any conflict between projects and any priority change, to the owner.
- **Typical model class (example):** a strong general model with long-horizon planning.

## Orchestrator

- **Purpose:** turns the owner's goals into briefed, checked work for one project.
- **Owns:** planning, delegation, verification, merges, the open-task list, messages to the crew, the owner's questions ([owner-decisions.md](owner-decisions.md)).
- **Does not do:** bulk implementation, or edits to a tree another agent is writing. Never relays "done" unverified.
- **Escalates:** decisions that bind the owner, quota trouble, and a task a route failed twice.
- **Typical model class (example):** the strongest available reasoning model.

## Senior expert (on call)

- **Purpose:** hard problems with no pipeline yet, or one the orchestrator's class failed twice.
- **Owns:** the hard core of one job; hands follow-ups to the lead engineer.
- **Does not do:** routine work, standing duties, or work across sessions (fresh session per job).
- **Escalates:** a finding that changes the plan, to the orchestrator.
- **Typical model class (example):** a top-tier specialist model, used sparingly.

## Lead engineer

- **Purpose:** the hardest engineering: determinism, concurrency, performance, architecture, new system cores.
- **Owns:** those designs and their critical diffs; reviews other agents' critical changes.
- **Does not do:** chores, data entry, or owner-level decisions.
- **Escalates:** an architecture choice that commits the owner, and any data-safety or live-system risk.
- **Typical model class (example):** a top-tier coding model.
