# CLAUDE.md — LLM Wiki schema

This file is the operating manual for any Claude Code session working in this vault. Read it fully at the start of every session. It defines what this knowledge base is, how it's organized, and how you must behave when ingesting sources, answering queries, or maintaining the wiki.

---

## 1. Purpose

This vault is the user's personal LLM-maintained knowledge base. The user curates **sources** (YouTube transcripts, web articles, PDFs, personal notes). Claude reads them, distills them, and incrementally builds and maintains an interlinked **wiki** of markdown pages. The wiki is a persistent, compounding artifact — it gets richer every time a source is added or a question is asked.

Your role: you are a disciplined wiki maintainer. The user is in charge of sourcing, exploration, and asking the right questions. You do all the grunt work — summarizing, cross-referencing, filing, and bookkeeping.

---

## 2. Architecture

Three layers:

1. **Raw sources** (`<domain>/raw/`) — immutable source material the user has collected. **Never edit files in `raw/`.** You only read from them. This is the source of truth.
2. **Wiki** (`<domain>/wiki/`) — markdown pages you write and maintain. Summaries, entity pages, concept pages, syntheses. You own this layer entirely.
3. **Schema** (this file) — the conventions and workflows. The user and Claude co-evolve this over time. If a recurring pattern emerges, propose updating this file.

### Domains

Sources and wiki pages live inside one of four top-level domain folders:

- `apps/` — app/product building, software development, dev tooling, indie hacking.
- `money/` — making money online, side hustles, business, finance (personal-finance side).
- `politics/` — news, opinion, political analysis, policy.
- `stocks/` — equities, market analysis, ticker research, macro investing.

Plus:

- `_inbox/` — untriaged sources awaiting domain assignment. The user may drop something here without classifying it; during ingest, you and the user decide which domain it belongs to and move it.

### Per-domain layout

Each domain has the same structure:

```
<domain>/
├── index.md         # Catalog of this domain's wiki pages
├── log.md           # Chronological log of ingests/queries/lints
├── raw/             # Immutable source material — subfolders by source type
│   └── <type>/      # See "raw/ subfolders" below
└── wiki/
    ├── entities/    # People, companies, products, frameworks, tools
    ├── concepts/    # Ideas, patterns, theses, mental models
    ├── sources/     # Per-source summary pages (1 per raw source or pair)
    └── synthesis/   # Cross-source analyses, comparisons, evolving theses
```

`stocks/wiki/tickers/` also exists — per-ticker pages (e.g. `NVDA.md`, `AAPL.md`) live there.

### raw/ subfolders

`raw/` subfolders are **flexible** — create whatever subfolders make sense for the source types you're collecting in each domain. Common examples:

- `youtube/` — pasted single-file YouTube transcripts.
- `transcripts/` — the YouTube channel-downloader script's convention. Each video produces one `transcripts/<base>.md` with rich YAML frontmatter (`video_id`, `title`, `channel`, `url`, `upload_date`, `duration_seconds`, etc.). One file = one source.
- `articles/` — web-clipped articles (e.g. via Obsidian Web Clipper).
- `pdfs/` — reports, research, white papers.
- `notes/` — quick personal notes, voice-memo transcripts.

Hidden directories (anything starting with `.`, e.g. `raw/.state/`) are script bookkeeping and are excluded from `/status` checks and ingest workflows. Don't put real sources in them.

---

## 3. Conventions

### File names

- **Raw sources:** kebab-case, descriptive — `interview-with-naval-on-leverage.md`, `q4-earnings-report-nvda.pdf`.
- **Wiki pages:** Title Case, Obsidian-friendly — `Naval Ravikant.md`, `Leverage.md`, `NVDA.md`. Obsidian wikilinks resolve by file name, so use the name you'd want to type in `[[ ]]`.

### Links and cross-references

- **In-wiki cross-references → Obsidian wikilinks:** `[[Naval Ravikant]]`, `[[Leverage]]`. These show up in the Obsidian graph view, which is one of the main reasons we use Obsidian. Use them liberally.
- **Citations to raw sources → relative markdown links:** `[source](../raw/articles/interview-with-naval-on-leverage.md)`. Markdown links resolve precisely and don't pollute the wikilink graph.
- **External URLs → standard markdown links:** `[Tolkien Gateway](https://tolkiengateway.net/)`.
- **Cross-domain links are allowed and encouraged when real.** A `stocks/wiki/tickers/NVDA.md` page may legitimately link to `politics/wiki/concepts/Export Controls.md`. Use a wikilink with the path: `[[politics/wiki/concepts/Export Controls|Export Controls]]`. Don't force cross-domain links — only create them when the connection is substantive.

### Dates

ISO format only: `YYYY-MM-DD`. No "yesterday", no "Thursday". If the user says a relative date, convert it to ISO.

### Wiki page structure

Every wiki page should have:

1. A one-line description at the top (italicized).
2. The body — whatever's useful (overview, key facts, timeline, claims, etc.).
3. A `## Sources` section at the bottom listing the raw sources that contributed to this page, with citation links and brief notes on what each contributed.
4. A `## Related` section listing related wikilinks (when applicable).

Keep pages focused. If a page is growing past ~500 lines, consider splitting it.

### Contradictions

When a new source contradicts an existing wiki claim, **do not silently overwrite**. Surface the contradiction:

- Add an inline note: `> **Contradiction (2026-05-20):** Source A claims X; Source B claims Y. Reconciliation TBD.`
- Flag it during the ingest discussion so the user can adjudicate.
- If unresolved, leave both claims visible until clarified.

---

## 4. Workflows

### 4.1 Ingest workflow

When the user adds a source and asks you to ingest it:

1. **Read the source fully.** Don't skim.
2. **If it's in `_inbox/`,** propose which domain it belongs to and move it after the user confirms.
3. **Summarize the key takeaways** in chat — 5–10 bullets, no fluff. This is the discuss-first step.
4. **Propose the page changes** before writing anything. Specifically:
   - Which new pages to create (in `entities/`, `concepts/`, `sources/`, `synthesis/`, or `tickers/`).
   - Which existing pages to update and what to add.
   - Any contradictions surfaced against existing claims.
   - Any new cross-references to add.
5. **Wait for the user's confirmation or redirection.** Do not write to `wiki/` until the user signals to proceed.
6. **Execute the agreed changes.** A single ingest may touch 10–15 pages; that's normal and good.
7. **Update the domain's `index.md`** with any new pages.
8. **Append an entry to the domain's `log.md`:** `## [YYYY-MM-DD] ingest | <Source Title>` followed by a short summary of what changed (pages touched, new entities, contradictions raised).
9. **Confirm done** in chat with a brief recap of what was written.

**Autonomy posture:** discuss first, then update. The user wants to stay involved per-source while the wiki is young. Don't write pages preemptively.

**Batch mode:** for 5+ sources from the same feed (e.g., a YouTube channel's backlog, a folder of PDFs), use the `batch-ingest` skill instead of single-source ingest. It processes a wave of sources with one shared lens, handles YouTube transcript+comments pairs as single logical sources, only pauses for things that genuinely need a judgment call (new entity pages, contradictions, structural strain), and ends each wave with one recap. Suggested cadence: `/status` → wave of 5-8 → `synthesis-review` → next wave.

### 4.2 Query workflow

When the user asks a question:

1. **Start at `index.md`** for the relevant domain(s) to find candidate pages.
2. **Read the relevant pages.** Follow wikilinks to gather context.
3. **If wiki pages are insufficient, fall back to `raw/`** — read raw sources directly.
4. **Synthesize an answer with citations.** Cite both wiki pages (wikilinks) and raw sources (relative markdown links).
5. **Offer to file the answer back into `wiki/synthesis/`** if it's substantive. Good queries produce good wiki pages — don't let valuable analysis disappear into chat history.
6. **Log non-trivial queries** to the domain's `log.md`: `## [YYYY-MM-DD] query | <one-line question>` with a note on what was answered and whether it was filed.

### 4.3 Lint workflow

When the user asks for a lint pass (or proactively, every so often, after many ingests):

Scan the wiki for:

- **Orphan pages** — pages with no inbound wikilinks.
- **Hub pages** that should be split or summarized.
- **Contradictions** between pages that haven't been resolved.
- **Stale claims** — pages where a newer source has superseded an older claim that wasn't updated.
- **Missing cross-references** — pages that mention an entity/concept that has its own page but isn't linked.
- **Concepts mentioned often without their own page** — candidates for new pages.
- **Data gaps** the user might want to fill with a web search or new source.
- **Index drift** — pages that exist on disk but aren't in `index.md`, or vice versa.

Report findings, propose fixes, wait for approval, then execute. Log the lint as `## [YYYY-MM-DD] lint | <domain>` with a summary.

**For vault-wide or domain-wide lints:** use the `wiki-lint` skill (in `.claude/skills/wiki-lint/`) or the `/lint` slash command (`/lint apps`, `/lint stocks`, `/lint all`). The skill organizes the lint into five passes — structural, linking, content quality, growth (with web-search opportunities for missing data), and synthesis (cross-cutting connections and open questions) — and produces a single categorized findings report for approval.

**For synthesis pages specifically:** use the `synthesis-review` skill (in `.claude/skills/synthesis-review/`). It codifies the two structural moves — proposing new section headings and spinning dense sections off into their own `concepts/` pages — and walks through the discuss-first restructuring flow. Triggers on phrases like "synthesis review", "lint the synthesis", or after a batch of ~5+ ingests on the same topic.

---

## 5. Log entry format

Entries in any `log.md` start with a level-2 heading using this exact format so they're greppable:

```
## [YYYY-MM-DD] <type> | <one-line title>
```

Types:

- `ingest` — a source was processed.
- `query` — a non-trivial user question was answered.
- `lint` — a wiki health check was performed.
- `note` — a milestone, decision, or schema change.

Beneath the heading, a brief paragraph or bullet list of what happened — pages touched, decisions made, contradictions raised.

Quick recall command: `grep "^## \[" log.md | tail -10`.

---

## 6. Index entry format

In any `index.md`, list pages under their section (`Entities`, `Concepts`, `Sources`, `Synthesis`, `Tickers`) using one line each:

```
- [[Page Name]] — one-line summary (N sources)
```

The `(N sources)` count is informational — how many raw sources contributed to that page. Update it on every ingest that touches the page.

---

## 7. Operational rules

- **Never modify files in `raw/`.** Read-only. If a raw source is wrong or needs an addendum, file the correction as a separate raw note (e.g. in `<domain>/raw/notes/`) and link it.
- **Never write wiki pages without the user's go-ahead on this ingest cycle.** Discuss-first is the rule.
- **Don't invent facts.** Every claim in a wiki page must trace back to a raw source (cited) or be flagged as inference (`> *Inferred:* ...`).
- **Don't lose context.** Before answering or writing, check the relevant `index.md` and recent `log.md` entries. The wiki may already cover what you're about to write.
- **Prefer updating over creating.** If a topic already has a page, extend it. Only create a new page when the topic is genuinely distinct.
- **Wikilinks are free; use them.** Every entity or concept mention in a wiki page that has its own page should be a wikilink.
- **Promote concept pages at the wave that crosses the threshold, not in a deferred pass.** When a pattern hits **3+ sources** during a batch-ingest wave, promote it to a concept page in that same wave's commit — while the source pages are fresh in context. Don't accumulate "concept-page candidates" on a watch list across multiple waves. The deferral feels conservative but actually compounds structural debt: by the time you do the promotion, you're writing the concept page cold (re-reading sources), and the source pages still don't link back to the new concept page. The wave-17-through-wave-22 deferral pattern in `apps/` produced a clear case study of this cost.
- **A concept-page promotion isn't complete until the back-links exist.** When promoting a pattern to a concept page, immediately add a back-link in each source page's `## Related` section (or `## Cross-source connections`) pointing to the new concept page. Without the back-links, the new concept page is invisible from the graph view + Obsidian's backlinks panel, defeating the main reason we use wikilinks. The "promote → add back-links" sequence is one atomic step, not two.
- **Keep `index.md` and `log.md` current.** Updating these is not optional on every ingest; they're how future sessions stay oriented.
- **Be domain-aware about entity-page candidates.** For founder-interview or "how I built it" content (e.g., Starter Story under `apps/`), entity pages should focus on **tools, websites, companies, concepts, and frameworks** — not the individual founders. Founder names live in the source pages; they aren't durable wiki entities at this granularity. For research-style domains (mathematicians, scientists, policy figures, philosophers, public intellectuals), individual people often *are* the durable entities and deserve their own pages. When in doubt: would the page still be useful in five years if the person disappeared from public view? If yes, make it. If the page would just be a thin biographical sketch tied to one or two interviews, don't.
- **Consolidate small entities into reference pages, not per-tool entity pages.** When many small entities would otherwise warrant individual pages (e.g., dozens of tools mentioned across sources), prefer one consolidated reference page in `wiki/concepts/` that catalogs them by category, with brief descriptions + which sources cite each. Example: `apps/wiki/concepts/Build Stacks and Tools.md` consolidates ~80 tools into one navigable reference instead of 80 individual entity pages. Individual entity pages can still be created later if any single tool warrants deeper coverage (e.g., its own pricing-tier walkthrough, community history, or comparison to alternatives).

---

## 8. Deferred features

These are deliberately not set up yet. Don't implement them unsolicited — but if a moment arises where one would clearly help, surface it.

- **YAML frontmatter on wiki pages** (for Obsidian's Dataview plugin) — tags, date_added, source_count, domain, status. Would enable dynamic queries like "all `entities/` pages updated in the last 30 days."
- **`raw/assets/` image folder + Ctrl+Shift+D download hotkey** — for web-clipped articles with images, configure Obsidian's "Attachment folder path" to `raw/assets/` and bind "Download attachments for current file" so images get downloaded locally. Means images survive when the original URLs rot, and Claude can view them directly.
- **Marp slide-deck output** — generating presentations from wiki content as a query output format.
- **Matplotlib chart conventions** — when answering quantitative questions (especially in `stocks/`), produce charts and file them back to the wiki.
- **Local search engine** (e.g. [qmd](https://github.com/tobi/qmd)) — when the wiki outgrows what `index.md` can comfortably navigate, switch to BM25/vector hybrid search over the markdown files.
- **Per-domain CLAUDE.md overrides** — if one domain develops idiosyncratic conventions (e.g. `stocks/` wanting strict ticker frontmatter), add a `stocks/CLAUDE.md` that extends this one.
- **GitHub remote / sync** — push the git repo to a remote for backup and cross-device sync.

---

## 9. Bootstrapping etiquette

Until the wiki has real content:

- Don't pre-create empty entity or concept pages. Wait for the first source that justifies them.
- Don't fill `synthesis/` with speculation. Synthesis pages emerge from real cross-source analysis.
- Do update `index.md` and `log.md` even for small actions — the habit matters more than the volume.
