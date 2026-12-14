# Role cards: delivery roles

classification: [ATTN-PUBLIC]

- **Scope:** What do the senior developer, researcher and junior developer each own, refuse and escalate?
- **Keywords:** role card, senior developer, researcher, junior developer, owns, does not do, escalation, model class, exact spec, verify-first
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** distilled from one working multi-agent crew's role table; see [role-cards-coordination.md](role-cards-coordination.md) for the other roles

Model classes are examples only. Each member works in its own worktree and branch ([one writer per tree](../practices/one-writer-per-tree.md)).

## Senior developer

- **Purpose:** builds features to a written spec in existing patterns.
- **Owns:** features, UI, data-driven systems, tests and measurements for its task.
- **Does not do:** architecture, determinism or concurrency design, cross-module refactors, or choices the spec leaves open.
- **Escalates:** a spec gap or a design question, as a `question` to the orchestrator before guessing; a task over about an hour is reported in committed steps.
- **Typical model class (example):** a mid-tier general coding model.

## Researcher

- **Purpose:** history, ground truth, fact checks, technique surveys and drafts of preparation notes.
- **Owns:** sourced findings, with each claim marked as verified, inferred or unverified.
- **Does not do:** implementation, or decisions. Reads the branch a question concerns, not a stale checkout.
- **Escalates:** a source conflict or a finding that contradicts a settled decision.
- **Typical model class (example):** a model with strong retrieval and careful sourcing; verify-first.

## Junior developer

- **Purpose:** chores to an exact spec: measurement runs, data entry, doc fixes, build-and-test runs, docs-only merges.
- **Owns:** the named files and the stated done-check, nothing more.
- **Does not do:** design choices, open-ended debugging, or work whose result cannot be checked cheaply. Keeps its context small.
- **Escalates:** anything the spec does not answer, and any failure after one retry.
- **Typical model class (example):** a small, fast model.
