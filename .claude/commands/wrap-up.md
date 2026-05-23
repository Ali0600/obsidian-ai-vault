---
description: Pre-compact orientation for the LLM Wiki vault. Inspects git state + wiki state + emerging conventions, then proposes any MD edits that should land before /compact loses context. Discuss-first — proposes a checklist, waits for approval before executing.
---

The user is about to `/compact` (or otherwise hand off this session). They want session-specific knowledge captured in durable MD files before context is gone, plus a "post-compact orientation note" that a fresh Claude session (or different user) can read to pick up where this session left off.

**Read `~/Documents/AI Notes/CLAUDE.md` first** if you haven't already this session. The vault conventions matter for this checklist.

## Inspection workflow

Run these in order. The output goes into the checklist sections below.

### 1. Git state

```bash
cd ~/Documents/AI\ Notes && git status && echo "---" && git log --oneline | head -20
```

Identify: anything uncommitted? What's changed recently?

### 2. Wiki state per domain

For each domain (`apps/`, `money/`, `politics/`, `stocks/`):

- Read the synthesis page footer(s) in `<domain>/wiki/synthesis/*.md`. The footer typically has `_Last reviewed: ..._` plus a watch list. Surface those watch-list items.
- Count sources / concepts / entities by looking at the file counts (or just at `<domain>/index.md`).
- Run the same find-based status check `/status` does to identify unprocessed raw files (`find <domain>/raw -mindepth 2 -maxdepth 2 -type f ! -name '.gitkeep' ! -path '*/.*'`), then grep wiki/sources/ for citations to know which are ingested.

### 3. Recent log entries

Read the last ~10 entries from each domain's `log.md`:

```bash
grep "^## \[" apps/log.md | tail -10
```

(Repeat for other domains as relevant.)

Look for: in-flight context, deferred items, recurring patterns, "watch list" notes.

### 4. Look for codification opportunities

For any convention / preference / pattern that has surfaced in chat this session:

- Has it been used 2+ times? → strong candidate for codifying.
- Is it currently documented in `CLAUDE.md` or a skill? → if no, propose adding it.
- Is it a user preference (e.g., "for Starter Story, concepts pre-approved")? → CLAUDE.md §7 (operational rules) is usually the right home.
- Is it a tactical move during a workflow (e.g., "use h3 sub-groupings when section passes threshold")? → the relevant skill is usually the right home.

Cross-reference: read `~/Documents/AI Notes/CLAUDE.md`, `~/Documents/AI Notes/.claude/skills/*/SKILL.md`, and the memory file at `~/.claude/projects/-Users-ah-Documents-AI-Notes/memory/personal_llm_wiki.md` to see what's already captured.

## Produce the checklist

Output to chat under these exact headings:

```markdown
## Pre-compact orientation

### Uncommitted work

[If `git status` was clean, say so. Otherwise list files changed and propose what to commit + with what message.]

### Current wiki state

[Per domain: source count, concept count, synthesis page state, % ingested. Brief.]

### Watch-list items from synthesis-page footers

[Surface each domain's synthesis page footer watch list verbatim. These are the "next-time" items that already exist in durable form — they survive compact. Listing them here as a courtesy.]

### Conventions / patterns that may need codifying

[Anything from this session that's been used 2+ times but isn't yet in CLAUDE.md / skills / memory. Cite the chat moments where it appeared. If nothing surfaces here, say "Nothing new to codify."]

### Proposed edits

[Specific edits to specific files. Be concrete: file path + what to add + why. Order by importance.]

### Post-compact orientation note

A self-contained paragraph the user can copy into the next session's first message (or a fresh Claude can read on its own) to pick up where we left off. Format:

> Current state: [N sources ingested across M waves; synthesis page at K bullets across L sections, last reviewed [date]]. Active workflow: [what we just did + what comes next]. Outstanding watch list: [bullet-form, copied from synthesis footer]. Conventions to remember: [if any newly-codified ones, list them; otherwise refer to CLAUDE.md].
```

## Wait for approval before executing

This is discuss-first. After producing the checklist:

- Do NOT auto-edit files.
- Wait for the user to approve specific edits (or all of them).
- Once approved, execute, commit, and confirm done.

## Anti-patterns

- **Auto-updating without permission.** The whole point of this command is the user-review checkpoint before context is gone.
- **Over-codifying.** Not every chat observation deserves codification. Apply the "used 2+ times" filter.
- **Forgetting the durable state.** The synthesis page footer + `/status` + the chronological log already capture most of what matters. Don't duplicate effort.
- **Skipping git status.** Uncommitted work is the single biggest "leaks across compact" risk.
- **Producing a wall of text.** The checklist should be scannable in under a minute. If there's nothing to codify, say so plainly.
