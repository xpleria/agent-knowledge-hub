# Owner decisions: context, options, recommendation

classification: [ATTN-PUBLIC]

- **Scope:** How does the crew put a decision to the owner, and when does a proposal count as decided?
- **Keywords:** owner decision, proposed, decided, options, recommendation, context, delegated decision, provisional ruling, authority, standing list
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** distilled from one working multi-agent crew's decision rules; the hub's [owner words in docs](../practices/owner-words-in-docs.md) and [project-setup/34-proposed-decisions-and-ids.md](../project-setup/34-proposed-decisions-and-ids.md)

Rule first: a decision is put as context, options with their impact, and a recommendation. A proposal is not a decision until the owner says so.

## The form

1. **Decision:** the one thing to decide.
2. **Context:** what the owner needs to know, in a few lines.
3. **Options:** each with its impact; the recommended option first.
4. **Recommendation** and what changes if he differs.

Batch independent questions. Do not ask what the plan already recommends. Flag a stale premise when the code has superseded it.

## Proposed versus decided

- Mark an item `proposed` until the owner or a person he has delegated it to decides. Only the owner's own messages carry his authority; relay a decision with a pointer to his message.
- Never write "the owner accepted" for what an agent concluded. Credit only decisions he made.
- A delegated decision names who delegated, the scope and the date, and is recorded where the next agent will read it.
- Owner approval covers the slice reviewed, not the next one.

## While waiting

- Keep working on everything no open decision touches (see waves in [routing](routing.md)).
- If a decision is unavoidable and he is away, rule provisionally so work continues, label it provisional, and state what changes if he differs.
- When figures behind a decision turn out to miss the worst case, say so plainly after the fact, with options.
- An action he refused stays refused; another tool or script does not make it allowed.
- Keep a standing list: accepted, awaiting owner check, blocked on an answer, queued.
