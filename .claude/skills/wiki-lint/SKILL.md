---
name: wiki-lint
description: Run a health check on the LLM Wiki at ~/Documents/AI Notes — surface inconsistencies, missing data, orphan pages, stale claims, missing cross-references, and candidates for new pages or sources. Use this skill whenever the user says "lint the wiki", "wiki health check", "check the wiki for problems", "find what's missing", "find orphan pages", "what should I read next", "suggest new article candidates", "any contradictions in the wiki", or invokes the `/lint` slash command. Also use proactively after large batches of ingests (~15+ in a domain) or when the user has been away from the vault for a while. Operates per-domain or vault-wide. Uses web search to impute missing factual data when relevant. Discuss-first: produces a categorized findings report, waits for user approval before making any edits. Project-scoped to the AI Notes vault.
---

# Wiki Lint

This skill runs a health check across the LLM Wiki and reports findings in a structured, scannable format so the user can decide what to fix. The wiki is a living artifact — as sources accumulate, small problems compound: pages stop being linked from anywhere, entities mentioned in prose miss wikilinks, claims go stale, data gaps quietly emerge. This skill catches that compounding drift.

It is **distinct from `synthesis-review`**:
- `synthesis-review` operates on one synthesis page and its citations — it's about restructuring a focused artifact.
- `wiki-lint` operates at the domain or vault level — it's about surfacing problems anywhere in the wiki and suggesting new directions.

They share the discuss-first posture and some overlapping dimensions (missing wikilinks come up in both), but the scope and intent differ.

## Read the schema first

Read `~/Documents/AI Notes/CLAUDE.md` before doing anything. It defines the conventions you must respect — file naming, wikilink format, citation rules, log/index format, the "never touch raw/" rule, and the discuss-first autonomy posture. This skill enforces those conventions; it doesn't get to ignore them.

## Scope selection (do this first)

Before scanning anything, settle the scope. Don't blindly grep the whole vault — that wastes tokens and produces an unmanageable report.

Ask the user (or use the slash command argument):

- **A single domain** — `apps`, `money`, `politics`, or `stocks`. The most common case.
- **Whole vault** — all domains + cross-domain checks. Useful occasionally but slow; warn the user it'll be a big report.
- **A specific dimension** — sometimes the user wants just orphan pages, or just data gaps. Honor that and skip the rest.

If the user says "lint the wiki" without specifying, default to asking which domain. If they say "lint everything", do the whole vault but in passes (see below).

## The dimensions

A full lint pass covers these. You don't need to run all of them every time — most lints focus on a subset. Order matters: structural checks are fast and cheap, content checks are slower and more interpretive.

### Pass 1 — Structural (fast, mostly grep)

1. **Orphan pages.** Wiki pages with zero inbound wikilinks. Find them by grepping every `wiki/*/<Page>.md` filename against the full wiki text. Report each with: where it lives, what it's nominally about, and a guess at why it's orphaned. Three resolutions: link it from somewhere relevant, merge it into another page, or delete if it shouldn't exist.

2. **Index drift.** Compare pages on disk to entries in `index.md`:
   - Pages on disk but not in the index → propose adding.
   - Entries in the index that reference non-existent pages → propose removing or restoring.
   - Source counts `(N sources)` that look wrong → propose recounts.

3. **Hub pages that need splitting.** Pages over ~500 lines per CLAUDE.md §3. Flag them; suggest a split.

### Pass 2 — Linking (medium effort)

4. **Missing cross-references.** Find every entity/concept page name in the wiki, then grep its title across all other pages. When the title appears in prose without being `[[wikilinked]]`, flag it. Even a half-day of accumulated ingests can leave dozens of these — they're high-value, low-effort fixes.

5. **Bare URLs / inconsistent citation format.** Any raw URLs in wiki pages that should be markdown-linked, or `../raw/` citations that look broken. Verify the citation targets actually exist.

### Pass 3 — Content quality (slower, interpretive)

6. **Contradictions.** Two pages making incompatible claims, or two sources cited on the same page that disagree without a `> **Contradiction (YYYY-MM-DD):**` callout. Surface with citations on both sides. Don't try to resolve — that's a user call.

7. **Stale claims.** For each wiki page, compare the date of its newest cited source vs. the page's most recent meaningful update (use git log if needed: `git log -1 --format=%ci <path>`). If sources are notably newer than the page text, flag for review.

### Pass 4 — Growth (web-search opportunities)

8. **Data gaps.** Entity pages with obvious empty fields — company founded date, person's current role, ticker market cap, etc. These are usually one web search away from being filled. Propose specific lookups; only execute web searches the user approves.

9. **Concepts mentioned often without their own page.** Find proper nouns or specific terms appearing in ≥3 wiki pages but lacking a dedicated page. Strong candidates for new `entities/` or `concepts/` pages.

10. **Suggested new sources.** Gaps where the wiki implicitly raises a question it can't answer from current sources — e.g., "every founder mentions cold outreach but no source goes deep on it." Propose source types to add (specific YouTube channels, articles, PDFs).

### Pass 5 — Synthesis (cross-cutting)

11. **Interesting connections.** Pairs of pages — possibly cross-domain — that should reference each other but don't. E.g., `stocks/wiki/tickers/NVDA.md` should probably link `politics/wiki/concepts/Export Controls.md` if both exist. Cross-domain links are encouraged per CLAUDE.md §3 when they're real.

12. **New synthesis candidates.** Themes that span 3+ source pages and would justify a new `synthesis/` page, or a refresh of an existing one. If a `synthesis-review` would be more appropriate than a full lint here, suggest invoking that skill instead.

13. **Open questions worth investigating.** The wiki often *implies* questions it doesn't answer. Surface 3-5 specific questions that, if researched, would noticeably improve the wiki. The user can decide to chase them.

## Using web search

For Pass 4 (data gaps), web search is the obvious tool. Some rules:

- **Propose before executing.** Don't fire off 10 web searches and burn time/tokens without buy-in. List the gaps you'd fill, the queries you'd run, and let the user pick.
- **Cite results properly.** If the web result is substantive enough to be a real source (an article, a research note), file it under `<domain>/raw/articles/<slug>.md` and cite normally. If it's a quick fact ("Stripe was founded in 2010"), an inline external link is fine: `Founded in 2010 ([Crunchbase](https://...)).`
- **Don't trust a single source for contested claims.** For political or financial facts, cross-check across two sources before filing.

## Output format

The lint report is the deliverable. It must be scannable in under a minute. Use this exact shape:

```markdown
# Wiki lint: <scope> (YYYY-MM-DD)

Scanned: <what you read — N pages across X passes>

## Pass 1 — Structural

### Orphan pages (3)
- `apps/wiki/entities/Pieter Levels.md` — no inbound links. Suggest: link from `apps/wiki/synthesis/Indie App Founders.md` (mentions him 4 times).
- ...

### Index drift (2)
- `apps/index.md` missing entry for `apps/wiki/concepts/Lean Validation.md` (created 2026-05-12).
- ...

### Hub pages (0)
None.

## Pass 2 — Linking

### Missing cross-references (12)
High-value batch — propose adding all unless you object:
- "Naval Ravikant" mentioned 5x without `[[ ]]` in `money/wiki/synthesis/Leverage and Wealth.md`. Target page exists at `money/wiki/entities/Naval Ravikant.md`.
- ...

## Pass 3 — Content quality

### Contradictions (1)
- `stocks/wiki/tickers/NVDA.md` says "no exposure to China revenue" (Source A, 2024-09); `stocks/wiki/sources/Q3-Earnings-Call.md` says "China represents 12% of data center revenue" (2025-11). Flag with callout.

### Stale claims (2)
- ...

## Pass 4 — Growth

### Data gaps (4)
Suggested web searches — pick which to run:
- `apps/wiki/entities/Levels.io.md` missing founded date and current headcount. Search: "Levels.io company founded year revenue".
- ...

### Concepts without pages (3)
- "Cold outreach" appears in 6 sources; no dedicated page. Propose `apps/wiki/concepts/Cold Outreach.md`.
- ...

### Suggested new sources (2)
- ...

## Pass 5 — Synthesis

### Interesting connections (2)
- `stocks/wiki/tickers/NVDA.md` and `politics/wiki/concepts/Export Controls.md` cover overlapping ground and should cross-link.
- ...

### Open questions (4)
- Across `money/`, every successful side-hustle story mentions a "first $1k month" but no source explains the mechanics. Worth finding a source.
- ...

---

Approve all, approve by category, or call out specific items.
```

Be specific. "Several pages have missing wikilinks" is useless. "12 missing wikilinks; here are the 5 highest-value ones" lets the user act in 30 seconds.

## Workflow

1. **Settle scope** — ask which domain/passes, or honor the slash command argument.
2. **Read CLAUDE.md** for conventions.
3. **Run the chosen passes.** Pass 1-2 are mostly grep/find. Pass 3 requires reading pages. Pass 4-5 involve interpretation and possibly web search.
4. **Write up findings** in the format above. One report per lint run.
5. **Wait.** Let the user pick what to act on. Don't execute anything yet.
6. **On approval, execute:**
   - Add wikilinks, fix index drift, merge bullets, add contradiction callouts.
   - For new pages (concepts, entities): use the standard structure (italicized one-liner, body, `## Sources`, `## Related`).
   - For web-search fills: cite the source — either file as `raw/articles/` if substantive, or inline external link for quick facts.
   - Update affected `index.md` files.
7. **Log** an entry per affected domain: `## [YYYY-MM-DD] lint | <domain>` with a short summary (N orphans linked, N gaps filled, contradictions surfaced, etc.).
8. **Confirm done** in chat with a brief recap.

## Anti-patterns

- **Don't dump 50 findings.** Top 5-10 per category. The user can ask for more if interested.
- **Don't silently fix.** Every change goes through the approval step. This is the whole point of discuss-first.
- **Don't fire web searches without permission.** Propose, then run.
- **Don't touch `raw/`.** Immutable. Corrections go in `<domain>/raw/notes/` and link back.
- **Don't try to resolve contradictions.** Surface them with a callout per CLAUDE.md §3; the user adjudicates.
- **Don't generalize across domains carelessly.** A "lint everything" run is genuinely expensive and produces a wall of text; lean toward per-domain scope unless the user explicitly asks.
- **Don't reinvent `synthesis-review`.** If a single synthesis page needs restructuring, suggest the `synthesis-review` skill instead of doing it inside the lint.

## Invocation

This skill triggers naturally on the trigger phrases in the description, and also runs when the user invokes the `/lint` slash command (at `.claude/commands/lint.md`). The slash command takes an optional domain argument: `/lint apps`, `/lint stocks`, `/lint all`. The command file is thin — the real logic lives here in the skill.
