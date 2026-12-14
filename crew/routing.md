# Routing: which work goes where

classification: [ATTN-PUBLIC]

- **Scope:** Given a piece of work, which crew role or subagent tier takes it?
- **Keywords:** routing, which work goes where, cheapest capable, decomposition, wave, handoff, escalation, done-check
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** distilled from one working multi-agent crew's decomposition and choosing rules; the hub's [delegation briefs](../practices/delegation-briefs.md)

Rule first: split the task, give each subtask to the cheapest route that can pass it, and keep what cannot be cheaply checked.

## Split

- A subtask is fit for a subagent when it has a written spec, a clear done-check (test, script output, diff, score) and touches few files.
- It stays with the crew member when it needs judgement across the system: architecture, module boundaries, determinism, concurrency, cross-module refactors, owner decisions, or a result that cannot be checked cheaply.
- Run independent subtasks in parallel only on different files ([one writer per tree](../practices/one-writer-per-tree.md)).

## Table

| Work | Goes to |
| --- | --- |
| Hard engineering, architecture, performance, critical-diff review | Lead engineer |
| A new kind of problem with no pipeline, or one that failed twice | Senior expert (on call) |
| Feature to a written spec, UI, data-driven systems, tests | Senior developer |
| History, fact checks, technique surveys, preparation drafts | Researcher |
| Chores to an exact spec, runs, data entry, doc fixes | Junior developer |
| Code, tests, scripts to a spec inside a role's task | Engineer tier |
| Counts, renames, inventories | Intern tier |
| Huge inputs reduced to pointers | Bulk reader tier |
| Independent second opinion | Reviewer tier |
| Cross-repo investigation, close-out audit | Analyst tier |
| Shared-resource booking, cross-project priority | Chief of staff |

## Order and handoff

- Plan in waves by dependency: dispatch at once what no open owner decision touches, and name which wave waits for which decision.
- Prepare the next step from what the current step produced, never all steps at once; plans go stale against code that does not exist yet.
- When a task changes hands, the old agent leaves a handoff note (state, next action, what is not written down) and stops.
- Record the route chosen and why in the task's progress file.
