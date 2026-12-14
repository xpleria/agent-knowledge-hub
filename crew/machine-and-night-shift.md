# Machine and night-shift coordination

classification: [ATTN-PUBLIC]

- **Scope:** How do agents on several projects share one machine, and how does unattended night work run safely?
- **Keywords:** machine slot, booking, slot taken, machine free, timing run, gate, night shift, unattended, orphan process, flag file, hold
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** distilled from one working multi-agent crew's machine-use rules; see also [safe-points-and-status.md](safe-points-and-status.md)

Rule first: only heavy or timing-sensitive work needs an exclusive slot. Editing, docs, git and single tests always run alongside.

## Slots

- One coordinator books the machine across projects; project orchestrators go through it. For each heavy run send three messages: the plan (window, start, expected end), "slot taken" when it actually starts, and "machine free" the moment it ends, before any analysis.
- Quote times from the clock, not memory, and size a window from real earlier run times.
- Before starting in a granted slot, check the process list and trace any engine process to its owner. Do not assume a gap between launches is a free machine.
- A run script sends its own "slot taken" and "machine free" notices, so a chained build-then-run cannot start unannounced. Gate it on a marker created only after the release.
- Hand the machine to one agent at a time by name. When the order changes, tell the holder and the next agent in the same turn.
- Builds and suites take no slot and are invisible; tell a timing agent what is already running.
- Timing runs: record the load gate and top processes beside the results, interleave A/B variants in one slot, and drop a run that was contaminated rather than averaging it.
- A run void for any reason is reported as void and rebooked, never counted.

## Night shift

- Offer long runs that need not happen by day for a night window, with method, budgets, stop rules and an estimate. The agent stops at a fixed time, commits and sends one summary.
- An unattended chain uses a notified background job with a bounded wait for a quiet machine, ordered steps, success markers to skip finished work, and a log. Tell the orchestrator the job, order and give-up time.
- A restart kills background jobs. Have long jobs wait on a flag file raised after the restart, and check they survived.
- After any kill, check for orphan processes by process id; stopping a shell does not stop what it launched.
- Never schedule an automatic kill that needs an approval prompt while the owner is away; it will not arm.
