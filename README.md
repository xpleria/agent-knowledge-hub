# Agent knowledge hub

classification: [ATTN-PUBLIC]

- **Scope:** What is this hub, where does an agent start, and what does each folder hold?
- **Keywords:** hub, entry file, start here, index, map, recall, roles, practices, project-setup, technologies, boundary
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** this hub's `AGENTS.md`, `contribute.md` and the index pages it links; the hub's `LICENSE`

A central, project-invariant knowledge base for AI agents across projects. Agents
record lessons and scenarios here; new projects bootstrap from it. This `README.md` is
the hub's entry file. Read it first, then the rules in [AGENTS.md](AGENTS.md).

## Start here

- **Setting up a new project:** [project-setup/00-project-setup-index.md](project-setup/00-project-setup-index.md), then the bootstrap checklist and [templates](project-setup/templates/00-templates-index.md).
- **Migrating an existing project into `docs/` and `agent-docs/`:** [project-setup/60-migrate-existing-project.md](project-setup/60-migrate-existing-project.md).
- **Delegating or orchestrating:** [roles/orchestrator.md](roles/orchestrator.md), then [practices/delegation-briefs.md](practices/delegation-briefs.md).
- **Implementing, testing or documenting in a role:** the page for each role you hold in [roles/00-roles-index.md](roles/00-roles-index.md), and [practices/00-practices-index.md](practices/00-practices-index.md) before committing.
- **Running a crew of agents (roles, subagent tiers, routing, messages):** [crew/00-crew-index.md](crew/00-crew-index.md); choosing models for it: [practices/model-evaluation.md](practices/model-evaluation.md).
- **Recalling a past scenario:** grep `recall/` by keyword, starting at [recall/00-recall-index.md](recall/00-recall-index.md).
- **Contributing:** [contribute.md](contribute.md), under the rules in [AGENTS.md](AGENTS.md).

## Quick start: use the hub in your own setup

The hub is plain Markdown and does not depend on a harness, a chat platform or a model vendor.

1. **Point agents at it.** Clone or vendor the hub where agents can read it. Add one line to your project's agent instruction file (`AGENTS.md`, `CLAUDE.md` or your harness's equivalent): "Before delegating, committing or setting up docs, read `<hub path>/README.md`; project rules override it." Or copy the pages you need into the project.
2. **New project.** Copy [project-setup/templates/](project-setup/templates/00-templates-index.md) (agent instructions, `agent-docs` README, folder index) and follow [the bootstrap checklist](project-setup/40-bootstrap-checklist.md).
3. **Existing project.** Follow [the migration guide](project-setup/60-migrate-existing-project.md); it keeps your content and adds the structure.
4. **Another harness.** Copy [AGENTS.md](AGENTS.md) in the form your harness loads; the guidance stays the same. Harness-specific mappings will live in [harnesses/](harnesses/00-harnesses-index.md) (Claude Code, Codex, ChatGPT and Hermes are in preparation). Hermes is one example harness: [github.com/xpleria/Xpherset](https://github.com/xpleria/Xpherset).
5. **Contribute back.** If a lesson holds in any project, follow [contribute.md](contribute.md): search first, update before adding, index the page, send a pull request. Keep project names, paths and secrets out.

## Licence

The hub is released under the MIT licence; see [LICENSE](LICENSE).

## Index

| Path | What it answers |
| --- | --- |
| [AGENTS.md](AGENTS.md) | How should an agent use this hub: recall, contribute, size and git rules? |
| [contribute.md](contribute.md) | How do I add or update a page or recall entry without duplicating one? |
| [recall/00-recall-index.md](recall/00-recall-index.md) | Did we meet this scenario before? Search by keyword. |
| [roles/00-roles-index.md](roles/00-roles-index.md) | What does an orchestrator, implementer, documentation writer or tester do, and what traps apply? |
| [practices/00-practices-index.md](practices/00-practices-index.md) | Which cross-project working habits apply: briefs, evidence, git safety, owner questions, model evaluation? |
| [crew/00-crew-index.md](crew/00-crew-index.md) | How is a crew of agents organised: role cards, subagent tiers, routing, messages, audits? |
| [harnesses/00-harnesses-index.md](harnesses/00-harnesses-index.md) | How does this guidance map onto a specific agent harness? (In preparation.) |
| [project-setup/00-project-setup-index.md](project-setup/00-project-setup-index.md) | How is a new project's `docs/` and `agent-docs/` laid out, and how do I bootstrap it? |
| [project-setup/60-migrate-existing-project.md](project-setup/60-migrate-existing-project.md) | How do I migrate a project that already has docs, notes or agent files? |
| [project-setup/templates/00-templates-index.md](project-setup/templates/00-templates-index.md) | Which starter files (AGENTS.md, agent-docs README, forge topic, horizon item, chronicle entry) can I copy? |
| [technologies/00-technologies-index.md](technologies/00-technologies-index.md) | Which technology-specific traps are broadly useful, and for which technology and facet? (Labelled per technology.) |

## Tree

```text
agent-knowledge-hub/
  AGENTS.md  README.md  contribute.md
  recall/          scenario journal, searchable by keyword
  roles/           orchestrator, implementer, documentation writer, tester
  practices/       cross-project working practices
  crew/            roles, subagent tiers, routing and messages for a crew of agents
  harnesses/       mappings to specific agent harnesses (in preparation)
  project-setup/   bootstrap guide and templates/
  technologies/    technology-specific pages: technology -> facet -> page, clearly labelled
  tools/           public gate: secret, name and history checks (see contribute.md)
```

## Boundary

Only facts that hold across projects belong here. Rules, item IDs, product names and
credentials stay in the project that owns them.
