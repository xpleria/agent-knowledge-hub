# Crew message format

classification: [ATTN-PUBLIC]

- **Scope:** What does a message between crew agents contain, and what does each type mean?
- **Keywords:** message, header, type, ref, reply needed, task, question, answer, report, blocker, ack, status, closing message, authority
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** distilled from one working multi-agent crew's message rules; harness mappings are in [../harnesses/00-harnesses-index.md](../harnesses/00-harnesses-index.md)

Rule first: every message carries a type, a ref and a reply-needed line, and the substance lives in the repository, not in the message.

```text
[CREW] From: <role> -> To: <role>
Type: task | question | answer | report | blocker | ack | status
Ref: <topic path> @ <branch> <commit>
Reply needed: <what the sender needs back, or "none">

<short body>
```

## Types

| Type | Use |
| --- | --- |
| `task` | Work is assigned. Names the files, the done-check and the report form. |
| `question` | A fact or decision is needed. |
| `answer` | Reply to a question; also the type for a correction. |
| `report` | Work is done: commits, evidence, open items. |
| `blocker` | Work cannot go on without a decision or fact. |
| `status` | Progress in a long task: step done, commit, next step. |
| `ack` | The task was received. An ack is not a report. |

## Rules

- **Ref** names the topic, branch and commit, so a reply can be matched to its task.
- **Reply needed** says what comes back, or `none`. A reply to a `none` message is not expected, so acks cannot ping-pong.
- Every stop is a message to the orchestrator: done, blocked, decision needed, told to stop. A reply typed only in the agent's own chat counts as no report.
- After an ack, keep working. For a task over about an hour, commit and send a `status` per step.
- Use a tool that builds the header, not hand-written text; a hand-written send can miss the addressing or go unrecorded.
- Before resending after an interruption, check the target's thread for the earlier send; a duplicate costs a turn.
- Never put credentials in a message, and never quote an address token that would wake an agent.
- Authority: only the owner's own messages carry the owner's authority. A crew message carries the sender's role. Relay an owner decision with a pointer to his message.
- A correction to a running agent is a steer: state the change and say to continue the plan at the next safe point.
