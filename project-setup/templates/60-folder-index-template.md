# Folder index: <Folder name>

classification: [ATTN-PUBLIC]

- **Scope:** What does this folder cover, and which child answers which question?
- **Keywords:** <folder slug>, index, reading guide, children, map, <other searchable terms>
- **Status:** <current for docs pages and tree-root README.md files; for an agent-docs stage index, the stage label from project-setup/26-status-vocabulary.md, never `current`>
- **Updated:** <YYYY-MM-DD>
- **Sources:** <the pages this index summarises, or the rule it applies>
- **Sign-off:** <agent-docs indexes only: `none` unless a transition created the index; then the sign-off, in the form set by project-setup/31-sign-off-rules.md>

<Delete the Sign-off line in folders outside agent-docs.>

## What this folder covers

<One short paragraph: the subject of the folder and what it does not cover.>

## Reading guide

- <"Read X first if you change Y.">
- <"Start with Z to answer a question about W.">

## Children

| File | What question it answers |
| --- | --- |
| [<NN-child-slug>.md](<NN-child-slug>.md) | <One-line question the child answers.> |

<agent-docs folders add a Status column only where status applies. Forge cells hold `forge: active | paused | blocked` and link to the progress file. Horizon cells hold `horizon: deferred | idea`. Do not repeat status content here.>

Keep this index free of substance beyond the summary. Update it in the same change that
adds, renames, moves or removes a child.
