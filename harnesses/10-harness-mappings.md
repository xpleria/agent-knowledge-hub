# Harness mappings: Claude Code, Codex, ChatGPT, Hermes

classification: [ATTN-PUBLIC]

- **Scope:** How does each harness load and apply the hub's guidance?
- **Keywords:** instruction discovery, skills, delegation, recall, owner approval
- **Status:** current (documentation-verified, not runtime-tested)
- **Updated:** 2026-12-14
- **Sources:** official documentation of each harness, accessed 2026-12-14; Hermes v1.0.2 source for the Hermes context-file order; this hub's pages. See Sources.

Start at the [harnesses index](00-harnesses-index.md) and [crew index](../crew/00-crew-index.md) [1][2]. The suggestions below are mappings, not new hub rules. Keep project authority in the project: copy the [templates](../project-setup/templates/00-templates-index.md) when bootstrapping `docs/` and `agent-docs/`, and follow the hub's placement and migration rules rather than duplicating the lifecycle in each harness [3][4]. A reviewed local copy or pinned submodule makes the same guidance available without a tool-time fetch [3][5].

**Suggested pointer:** “Before delegating, committing or setting up docs, read `<hub>/README.md` and the relevant role or practice. For crew work, start at `crew/00-crew-index.md`; for old scenarios, search `recall/`. Project rules override the hub.” Replace `<hub>` with a genuinely accessible path or URL. Keep the project's protected-file list and hard rules in the immediate instructions, not only behind the pointer [2][3][4].

**Delegation rule for all four:** The orchestrator provides a bounded brief with allowed files, stop rules, acceptance checks and an evidence format. Delegate writes only with distinct ownership; one writer per tree. A summary is a claim: read the diff or artifact, check the exact revision and verify the evidence before reporting completion [2][6].

## Claude Code

1. **Instruction files.** Managed `CLAUDE.md` → user `~/.claude/CLAUDE.md` → project `CLAUDE.md` or `.claude/CLAUDE.md`, plus `CLAUDE.local.md`. Launch reads ancestors from outermost down to the working directory (not the filesystem root); local follows shared at a directory. Nested `CLAUDE.md` and `CLAUDE.local.md` load on file access. Files are combined, not a hard override hierarchy. `.claude/rules/*.md` may load at launch or on paths matched by `paths` frontmatter [7].
   In current versions with native support, default `claude-md-or-agents-md` reads `AGENTS.md` and `.claude/AGENTS.md` on the startup path only when none of the project/local Claude instruction files is present on that path; user and managed `CLAUDE.md` do not suppress them. Descendant `AGENTS.md` loads when the Read tool opens a file there and no local Claude instruction file takes its place. With `claude-md-and-agents-md`, each directory's Claude files precede its AGENTS files; imports are deduplicated. `claude-md` opts out; `managed-only` restricts startup instructions, but some descendant rules still load on demand. `AGENTS.override.md` is not a Claude Code override. Older or plugin-disabled sessions can use `@AGENTS.md` in `CLAUDE.md` [7].
2. **Skills.** Put a YAML-frontmatter Markdown `SKILL.md` in `.claude/skills/<name>/` or `~/.claude/skills/<name>/`. The description helps selection; the procedure loads on invocation or when relevant. Package a verification procedure, not a second copy of the authority; point to the applicable hub practice [8].
3. **Delegation.** Use built-in subagents or Markdown definitions with YAML in `.claude/agents/` (project) or `~/.claude/agents/` (personal). Tool lists and a worktree option can separate exploration from implementation; the coordinating session checks the returned evidence rather than treating a report as proof [9][6].
4. **Memory.** When enabled, auto memory writes Markdown under `~/.claude/projects/<project>/memory/`; repository worktrees share it. A bounded portion of `MEMORY.md` loads at startup; follow topic files as needed. Keep team recall in the hub and mandatory instructions in project files, not private auto memory [7][3].
5. **Approvals.** `default` (Manual) prompts for most edits; `acceptEdits` auto-approves ordinary in-scope edits, `plan` is for analysis, and `dontAsk` denies actions that would prompt. Rules resolve deny → ask → allow; use an owner-managed restriction or `PreToolUse` hook for hard enforcement, including relevant shell routes, not just prose in `CLAUDE.md`. Do not use `bypassPermissions` to apply a refused change. Implementers propose old/new wording and stop; only the owner-approved path may apply it [7][10][11][2].
6. **Minimal hookup.** Add the pointer to the actual loaded project file. To share the canonical `AGENTS.md` with other harnesses, keep an adjacent `CLAUDE.md` with `@AGENTS.md` if direct loading is not reliable for your sessions. Imports resolve relative to the importing file; external imports have approval restrictions. Check loaded files via `/memory` or `/context all`. Prefer a local reviewed checkout; a separately configured read-only MCP is optional, not part of startup discovery [7][12][3][4].
7. **Boundary.** Apply the shared [crew guidance](../crew/00-crew-index.md) without importing Hermes-specific gateway or profile instructions [2].

## OpenAI Codex (CLI / IDE)

1. **Instruction files.** In `$CODEX_HOME` (normally `~/.codex`), load the first nonempty `AGENTS.override.md` or `AGENTS.md`. Then walk project root (typically Git root) to working directory; at each level take at most one file: `AGENTS.override.md`, `AGENTS.md`, then configured `project_doc_fallback_filenames`. Without a project root, check only the working directory at project scope. Later, deeper guidance takes precedence; don't assume an unrelated sibling directory was loaded. Check the actual workspace in the IDE rather than inferring it from an open tab [13][14].
2. **Skills.** `SKILL.md` uses `name` and `description` frontmatter with optional supporting files. Codex searches `.agents/skills/` from the working directory through the repository root and `$HOME/.agents/skills/` for user skills (plus admin/system scopes). Use a thin skill that points to a hub checklist when it is needed [15].
3. **Delegation.** Ask Codex to spawn independent subagents and collect their results. Local custom roles are TOML files in `.codex/agents/` or `~/.codex/agents/`; subagents inherit the parent's sandbox and approval policy, which role prose cannot replace. Keep the orchestrator responsible for checking artifacts and assign worktrees explicitly if multiple agents need write access [16][6].
4. **Memory.** Local Codex memories are separate from ChatGPT web memory; when enabled, eligible prior chats can contribute to the local store. The IDE uses its connected Codex host's store. Use checked-in guidance and hub recall for durable team lessons rather than depending on that store [17][3].
5. **Approvals.** Sandbox and approval policy are different controls: e.g. `read-only` with `on-request`, or `workspace-write` with `on-request`. `workspace-write` permits ordinary in-workspace edits without asking; default protected directories such as `.git`, `.agents` and `.codex` are not a promise that an arbitrary `AGENTS.md` is protected. Keep protected files outside the writer's effective permissions or enforce them with an independently controlled guard; treat a sandbox approval as distinct from owner approval of the exact change [18][2].
6. **Minimal hookup.** Put the pointer in root `AGENTS.md`, start in the intended repo and verify the instruction chain. Use a readable checkout or pinned copy first; if needed, configure MCP separately in Codex and grant only read access. Don't assume network access for raw URLs inside the command sandbox [13][18][19][3].
7. **Boundary.** The hub's [crew audit](../crew/auditing-delegated-work.md) applies to Codex output; workspace access is not owner sign-off [6].

## ChatGPT (Chat, Projects and agentic work)

1. **Instructions.** Global Custom Instructions are managed in Personalization. In a Project, use Project settings → Instructions; these apply inside that project and override global Custom Instructions. Files and saved sources supply context. This is a UI scope, not the Codex directory walk; use explicit instructions to open any uploaded `AGENTS.md` [20][21].
2. **Skills.** Where Skills is enabled, create a reusable workflow in the Skills editor or upload/install it through the Skills interface. OpenAI documents `SKILL.md` as the skill format, but the ChatGPT interface, not a local repository directory, manages installation. Otherwise use a short reusable instruction and attach the relevant hub practice [22][15][3].
3. **Delegation.** OpenAI documents hosted subagents in ChatGPT Work: ask it to divide independent work and inspect the activity and returned evidence. Ordinary Chat/Projects should not be assumed to have that capability. A Project can host separate orchestrator and implementer chats; pass the brief and evidence deliberately instead of treating separate chats as a verified subagent runtime. The original ChatGPT agent announcement documents browser/connected-app actions, not a local coding crew [16][21][23][24][6].
4. **Memory.** ChatGPT memory depends on enabled settings. Projects can use chats and files; project-only memory excludes outside chats and personal saved memories, and shared projects use project-only memory. Save only reviewed notes as project sources; the hub's recall pages remain the cross-project reference [21][25][3].
5. **Approvals.** In agentic work, use the action-specific on-screen controls and stop or take over as appropriate. These are not a repository path allowlist. Keep protected repository files outside write-enabled connectors or the session's working inputs; route any proposed protected edit to an owner-approved maintainer with the exact diff [23][24][18][2].
6. **Minimal hookup.** Paste the pointer into Project Instructions and upload the small set of hub pages needed (start with README, crew index and the relevant practice); ask the first chat to name the sources it actually opened. With web access, explicitly ask it to open the public GitHub or pinned raw URLs; do not assume pasting a GitHub URL creates a synced Project source. Templates are input files, not installed project policy [21][3].
7. **Boundary.** Work's hosted subagents and ChatGPT Projects are distinct from Codex CLI/IDE permissions and local sessions; use the relevant mapping for the surface actually running the task [16][17][24].

## Hermes Agent

1. **Instruction files.** Only one project context type loads; the first found wins: `.hermes.md` / `HERMES.md` (nearest, walking up to the Git root; `.hermes.md` wins when both sit in one directory), else the `AGENTS.md` chain (Git root down to the working directory; a local `AGENTS.override.md` replaces its peer), else `CLAUDE.md` in the working directory, else `.cursorrules` and `.cursor/rules/*.mdc`. So a `.hermes.md` anywhere up to the Git root hides the project's `AGENTS.md`: put the hub pointer in whichever file actually loads, or keep only `AGENTS.md`. Deeper instructions can be discovered on matching tool access. `$HERMES_HOME/SOUL.md` is separate identity context and always loads [26][32].
2. **Skills.** Use `SKILL.md` with frontmatter and optional reference files under the active home's `skills/`; wrap a hub procedure, not project authority [27].
3. **Delegation.** `delegate_task` gives a child a fresh conversation and explicit brief; the parent receives its summary and must verify it. Use [Xpherset](https://github.com/xpleria/Xpherset) for the full profile-based crew setup [28][31][6].
4. **Memory.** `memories/MEMORY.md` and `memories/USER.md` persist across sessions; `session_search` retrieves past conversations. Read shared recall from the hub, not from assumptions about a profile's history [29][3].
5. **Approvals.** `approvals.mode` is `smart`, `manual` or `off`; this is chiefly risky-command approval, not a guarantee of universal arbitrary-file protection. Give implementers only approved write scope and stop on refusal [30][2].
6. **Minimal hookup.** Put the pointer in the root instruction file Hermes actually loads; use a readable local hub copy and start in the intended workspace [26][3].
7. **Full setup.** See [Xpherset](https://github.com/xpleria/Xpherset) for Hermes-specific configuration, profiles and communication [31].

## Unverified items

- **Unverified — ChatGPT:** No official automatic `AGENTS.md` discovery or nested folder precedence found for ordinary ChatGPT Projects. Use Project Instructions and explicitly read attached guidance, not a presumed filesystem import [21].

## Sources

All sources below were accessed **2026-12-14**. Product behavior is documentation-verified, not runtime-tested; the Hermes context-file order is also checked in the v1.0.2 source.

[1] https://raw.githubusercontent.com/xpleria/agent-knowledge-hub/main/harnesses/00-harnesses-index.md
[2] https://raw.githubusercontent.com/xpleria/agent-knowledge-hub/main/crew/00-crew-index.md
[3] https://raw.githubusercontent.com/xpleria/agent-knowledge-hub/main/README.md
[4] https://github.com/xpleria/agent-knowledge-hub/blob/main/project-setup/65-agent-instruction-section.md
[5] https://git-scm.com/docs/gitsubmodules
[6] https://raw.githubusercontent.com/xpleria/agent-knowledge-hub/main/crew/auditing-delegated-work.md
[7] https://code.claude.com/docs/en/memory
[8] https://code.claude.com/docs/en/skills
[9] https://code.claude.com/docs/en/sub-agents
[10] https://code.claude.com/docs/en/permissions
[11] https://code.claude.com/docs/en/settings
[12] https://code.claude.com/docs/en/mcp
[13] https://developers.openai.com/codex/guides/agents-md
[14] https://developers.openai.com/codex/ide
[15] https://developers.openai.com/codex/skills
[16] https://developers.openai.com/codex/subagents
[17] https://developers.openai.com/codex/memories
[18] https://developers.openai.com/codex/agent-approvals-security
[19] https://developers.openai.com/codex/mcp
[20] https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions
[21] https://help.openai.com/en/articles/10169521-projects-in-chatgpt
[22] https://help.openai.com/en/articles/20001066-skills-in-chatgpt
[23] https://openai.com/index/introducing-chatgpt-agent/
[24] https://help.openai.com/en/articles/11752874-chatgpt-agent
[25] https://help.openai.com/en/articles/8590148-memory-faq
[26] https://hermesagent.com/docs/user-guide/features/context-files
[27] https://hermesagent.com/docs/user-guide/features/skills
[28] https://hermesagent.com/docs/user-guide/features/delegation
[29] https://hermesagent.com/docs/user-guide/features/memory
[30] https://hermesagent.com/docs/user-guide/security
[31] https://github.com/xpleria/Xpherset
[32] Hermes Agent v1.0.2 source, `agent/prompt_builder.py` (context-file discovery: `_find_hermes_md` and the loader docstring), read 2026-12-14
