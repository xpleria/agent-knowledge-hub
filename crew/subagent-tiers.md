# Subagent tiers

classification: [ATTN-PUBLIC]

- **Scope:** What is each subagent tier for, what must it never get, and how is its output checked?
- **Keywords:** subagent, tier, engineer, reviewer, analyst, librarian, intern, bulk reader, cheapest capable, audit, pointers
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** distilled from one working multi-agent crew's subagent routes; the hub's [delegation briefs](../practices/delegation-briefs.md)

A subagent is a delegated route a crew member spawns for one subtask. Tiers are listed cheapest first. Model classes are examples; evaluate your own with [model evaluation](../practices/model-evaluation.md). Every subagent output is a draft until checked ([auditing](auditing-delegated-work.md)).

## Intern

- **For:** mechanical, fully specified, checkable chores: counts, renames, inventories, running a script.
- **Never gets:** facts to find, research, or judgement.
- **Checked by:** rerunning the count or script, or diffing the result.

## Bulk reader

- **For:** very large inputs (logs, long pages, history search), turned into pointers.
- **Never gets:** routine lookups a direct read answers, or tasks where a miss is costly and unseen.
- **Checked by:** the caller opens each pointer and reads the passage. Advertised context size does not guarantee recall.

## Engineer (default for code)

- **For:** code to a spec, tests, scripts, judging screenshots, drafts.
- **Never gets:** system-boundary, determinism or concurrency decisions, or unknown facts to source.
- **Checked by:** running the done-check, reading the diff, recomputing each figure.

## Reviewer

- **For:** independent review of diffs and plans, preferably from another model family.
- **Never gets:** write access, or the implementer's own conclusions as input.
- **Checked by:** each finding verified against the code. Independence is not correctness.

## Analyst

- **For:** design-fit questions, repo-wide investigations, close-out audits with named files.
- **Never gets:** open-ended briefs, or the shared checkout for merges (name its own worktree).
- **Checked by:** the claims its design rests on, checked against code before commit.

## Librarian

- **For:** finding and summarising existing records: where a rule or decision is written.
- **Never gets:** the job of deciding which record is authoritative.
- **Checked by:** opening the cited file and reading the cited lines.

If a tier fails a subtask twice, move it to a stronger route or do it yourself.
