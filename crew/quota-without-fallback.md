# Quota without fallback providers

classification: [ATTN-PUBLIC]

- **Scope:** What does a crew do when a usage limit is reached and no fallback provider is allowed?
- **Keywords:** quota, usage limit, rate limit, 429, reset window, fallback, pacing, prompt cache, context cap, wait for reset
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** distilled from one working multi-agent crew's cost and limit rules

Rule first: when a limit is hit, agents wait for the reset. They do not switch to another provider on their own, because a silent fallback writes plausible work the code does not back.

## Before dispatch

- Check the real account's usage windows. Short-window and weekly limits reset separately, and different providers may draw on different quotas.
- Plan heavy work for the start of a window and have agents finish a step and pause before it ends.
- A reading may not mean what it seems (several accounts, a shared pool). Do not hold agents on one ambiguous reading; ask the owner or dispatch.
- A bonus that restores a weekly limit does not help a short-window wait.

## When a limit hits

- An agent that stopped silently: look for the limit error in its log and see when it resets before assuming a stall.
- Wake agents after a reset with a timer job that sends the prepared messages, with no model turn spent on the wait.
- Any process a timer job starts needs its input explicitly closed; a job with no console can fail on an inherited handle.

## If a turn did run on a fallback anyway

- Review that turn's work before going on: each commit's diff, each figure, each status line. Recompute summary numbers from the data.
- Fix stale "running" lines and say in one line what was wrong.

## Keeping cost down

- Cap each agent's context and keep prompts and toolsets stable inside a session so the cache holds.
- One session per task, with a handoff note at the end; change skills and instructions only between sessions.
- Cost includes retries and review, not just the price per token ([routing](routing.md)).
