# Auditing delegated work

classification: [ATTN-PUBLIC]

- **Scope:** How does a crew member check a subagent's or colleague's report before anything is committed or relayed?
- **Keywords:** audit, delegated work, report is a claim, verification, audit grain, done-check, recompute, red-first, not run, fallback turn, close-out
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** distilled from one working multi-agent crew's audit rules; the hub's [evidence and verification](../practices/evidence-and-verification.md), [review adjudication](../practices/review-adjudication.md) and [orchestrator role](../roles/orchestrator.md)

Rule first: a report is a claim, not proof. Check it against the repository, the logs and the data before you repeat it.

## What an audit is

- Read the diff and `git log`, not only the summary.
- Run the done-check yourself: build, tests, script. Read the log itself and confirm it ends with its success line; an exit code alone is not enough.
- Check every figure and claim against code or data; recompute summary numbers by script from the logged values.
- Fix or redo what is wrong, or send the defect back to the same agent on the same branch with the evidence and a failing test to extend.
- Re-run every check a member reports on its final commit; a check run before the last edit can pass on a broken tree.

## Choose the grain

- One subtask at a time for risky or core code.
- A group of related subtasks for one feature.
- The whole set at the end for mechanical work such as data entry or drafts.

## Read the gaps

- A "not run" line is a lead. If the change touches code that folder's tests guard, run those cheap checks before booking a full suite.
- A turn that ran on a fallback model, or was cut by a restart, gets a full review of its commits before the next step.
- A drafting subagent cannot see private configuration; its first draft is thin. Supply the facts and name the sources instead of accepting "to verify" notes.
- Reuse of a build needs proof that it postdates the commit and that the diff to the target is empty.

## Record

- Note in the task's progress file which subtasks went to a subagent, the audit grain and result, and what was fixed, one line each.
- Escalate a subtask a route failed twice, or do it yourself.
