# Safe points and status checks

classification: [ATTN-PUBLIC]

- **Scope:** How does an orchestrator find out whether agents are at a safe point, and message only those affected?
- **Keywords:** safe point, status check, restart, stalled, watchdog, open-task list, targeted sending, information versus action, notices, wake
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** distilled from one working multi-agent crew's orchestration rules; see also [message-format.md](message-format.md)

Rule first: check state from the repository and logs, then message only the agents the message affects. A message wakes an agent and costs a turn.

## Check without waking

- A safe point means: work pushed, tree clean (tracked changes), no running job. Read it from `git log origin/<branch>`, `git status --short` in the agent's worktree, and the process list. If clean and idle, the answer is yes without asking.
- Prefer a status script that reports one line per agent (safe, busy, job, unsaved, stalled, unknown). A finished turn with a background job still counts as not idle.
- Silence is not idleness: an unfinished build, a running process or a recent working marker means busy.

## Classify, then send

- **Action** changes what a specific agent does now: a task, a hold, a safe-point request, a correction. Send it only to the agents it affects.
- **Information** is context with nothing to do now. Do not push it; append a dated line to a notices section of the project's crew page, which agents read at the start of their next task.
- A safe-point request asks for a yes or no and goes only to agents that are not safe. Save the state before asking and diff it after the replies; an agent that left safe meanwhile gets the request too.
- Time-bound notices go only to agents that are active; an idle agent starts no run and needs none.

## Stalled work

- Keep an open-task list: each task sent, its ack, and a check time. At the check time with no report, read the agent's thread and logs, then re-task or escalate in that turn.
- An agent cannot wake you after a silent death. Set a timer-based check at dispatch, not a promise to look later.
- A held agent pushes its work in progress, marked "WIP, untested", so a cut-off loses one step.
- After a restart, message only agents that were mid-task ("check your tree, continue step N"); idle agents get nothing.
- A report that did not wake you is still in the thread; poll it when due.
