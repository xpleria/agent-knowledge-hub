# Evaluating models for crew roles

classification: [ATTN-PUBLIC]

- **Scope:** How does a team evaluate candidate models for a crew role so that the choice rests on its own evidence?
- **Keywords:** model evaluation, task set, scoring, blind comparison, paired comparison, cost, latency, repeat runs, per-role decision, published benchmark, quantization, local model
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** generalised from a survey of locally runnable models and from a crew's model-selection practice; method only, no results; see [measurement-and-probes.md](measurement-and-probes.md) and [crew/subagent-tiers.md](../crew/subagent-tiers.md)

Rule first: choose the cheapest model that passes your own task set for the role, not the cheapest or highest-ranked on a public list. Model names in any record are examples, labelled as such.

## 1. Design the task set

- Take 10 to 30 real tasks of the role, each with a known answer or a mechanical done-check (test, diff, score).
- Cover the role's failure points: tool use, long-input retrieval, specified code, visual reading, sourcing a fact, honest "not done" reports.
- Include some tasks with no answer in the input, to see whether the model guesses.
- Freeze the set and its checks before looking at any candidate. Keep a few tasks held back to catch tuning to the set.

## 2. Score

- Score each run by script where possible; otherwise use a written rubric with 3 or 4 levels per criterion.
- Record outcome and failure kind separately (wrong, partial, invented, refused, stopped early).
- Never mix scores taken on different versions of a benchmark or a rubric. They do not convert; compare only within one version.
- A published score describes a hosted, full-precision model. A smaller or quantized local build can score lower by an unknown amount, so measure that build.

## 3. Compare blind or paired

- Give every candidate the same tasks, prompts, tools and effort setting.
- Strip model identity from outputs before a human or judge model scores them. A judge model must not be a candidate.
- In paired comparison, show two outputs per task in random order and record the winner; count wins, not impressions.

## 4. Capture cost and latency

- Record input and output tokens, retries, wall-clock time to first and last token, and the review time a human or reviewer spends.
- For local models also record the memory fit, usable context size and generation speed on the actual machine, at the context you will use. Mark any figure taken from another machine as unverified.
- Cost per passed task, not per token, is the comparison.

## 5. Repeat

- Run each candidate at least three times per task; models vary. Report the pass rate and the spread, not the best run.
- Rerun after a model, quantization, prompt or toolset change.

## 6. Decide per role

- Pick per role, not globally: a model can pass the intern chores and fail the research role.
- Set a pass line before the run, for example "at least 90% on mechanical tasks, zero invented facts on sourcing tasks".
- Record the decision with the task-set version, the date, the figures and what stays unverified. Re-evaluate on a schedule, and when a model is replaced or withdrawn.
- A model that fails a role twice in live use is re-evaluated, not tolerated.
