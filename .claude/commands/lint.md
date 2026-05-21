---
description: Run a wiki health check via the wiki-lint skill. Optional argument — domain name (apps/money/politics/stocks) or "all" for vault-wide. Examples: /lint apps, /lint stocks, /lint all, /lint.
---

The user wants to run a wiki lint pass. Use the `wiki-lint` skill — its SKILL.md has the full lint dimensions (orphan pages, index drift, missing cross-references, contradictions, stale claims, data gaps, new-page candidates, interesting cross-domain connections, open questions).

Argument provided: `$ARGUMENTS`

How to interpret the argument:

- **Empty** — ask the user which domain they want to lint, or whether they want a vault-wide pass. Default to per-domain; vault-wide is expensive.
- **`apps`, `money`, `politics`, or `stocks`** — lint just that domain.
- **`all`** — vault-wide lint. Warn the user this will produce a long report, then proceed.
- **A specific phrase** like "missing wikilinks" or "orphans only" — narrow to that dimension within the chosen domain.

Follow the skill's discuss-first posture: scan, produce the categorized findings report, wait for approval before making any edits. Don't fire web searches without permission. Don't touch `raw/`. Log the lint to the relevant domain's `log.md` after edits.
