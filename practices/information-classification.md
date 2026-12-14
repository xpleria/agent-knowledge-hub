# Information classification

classification: [ATTN-PUBLIC]

- **Scope:** How do classification labels decide what may enter a public repository, and how does an automated gate enforce them?
- **Keywords:** classification, label, ATTN-PUBLIC, ATTN-PROTECTED, ATTN-PRIVATE, ATTN-CRITICAL, public gate, history scan, allowlist, denylist, unlabelled, publication approval
- **Status:** current
- **Updated:** 2026-12-14
- **Sources:** distilled from a multi-agent project's public-repository classification scheme; the gate is `tools/sanitize/check_public.py` in this hub

## Labels

- `ATTN-PUBLIC`: deliberately approved for publication.
- `ATTN-PROTECTED`: non-public work and organisational information, including infrastructure details such as hostnames, chat-platform IDs, local paths and account names.
- `ATTN-PRIVATE`: information about a person.
- `ATTN-CRITICAL`: secret values such as API keys, tokens, passwords, private keys and key-bearing URLs.
- A resource is publishable only if its labels are exactly `ATTN-PUBLIC`. Its labels are those of everything it contains or reveals, including git history and metadata such as author emails.

## Rules for contributors

- Every markdown file carries `classification: [ATTN-PUBLIC]` on its own line directly under its title. Exceptions are only those a project names in its own rules.
- Unlabelled material counts as `ATTN-PROTECTED`. It is not publishable until someone labels it after review.
- Classify a reference by what it reveals, not by its target. "The key is in the environment file as `<PROVIDER>_API_KEY`" is public; the same sentence with a real path or host is not.
- Never write a secret value anywhere: not in files, messages, logs or commits.
- Derived content (summaries, excerpts, copies from a live setup) becomes public only after sanitising and a passing gate.

## Public gate

- In a repository the owner designates as public, a passing gate counts as approval for `ATTN-PUBLIC`. No other repository gets that rule.
- The gate scans every Git-visible text file for secret patterns, emails, local paths and denylist words, and optionally for the label line.
- Denylist values (real names and identifiers no pattern can know) come from a gitignored local map and, in CI, from a repository secret with one value per line. They are never committed.
- A tip finding is fixed, never allowlisted. A path-level allowlist entry needs a justification and an owner decision.

## History

- Run the gate in history mode before the first publication and on every push. It scans every blob on every ref and every author or committer email.
- History mode does not check labels. An old unlabelled blob counts as public only if its content scan is clean.
- Accept a known old finding only in the history allowlist: `<blob-sha>:<line>:<rule>  # justification`, one entry per finding.
- A stale entry fails the scan. Never add tip findings to it.
- If the history holds findings you cannot accept, rewrite it (for example, squash into one fresh commit) before publishing. A force-push needs the owner's go.

## Approval

- Adding the scheme to a repository's agent instruction file needs one owner approval when it is rolled out.
- Treat a failed gate as a stop, not a nuisance: report the finding and wait.
