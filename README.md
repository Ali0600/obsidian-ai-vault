# AI Notes — Personal LLM Wiki

This vault is a personal knowledge base maintained by an LLM (Claude Code). You curate sources; Claude reads them, distills them, and builds out an interlinked wiki of markdown pages that grows richer over time.

## How to use it

**Adding a source:**

1. Drop the source into the relevant folder:
   - YouTube transcript → `<domain>/raw/youtube/<title>.md` (paste the transcript inside)
   - Web-clipped article → `<domain>/raw/articles/<title>.md` (use Obsidian Web Clipper)
   - PDF report → `<domain>/raw/pdfs/<title>.pdf`
   - Quick note → `<domain>/raw/notes/<title>.md`
   - Not sure which domain? → `_inbox/<title>.md` and decide during ingest
2. Tell Claude: "Ingest the new source in `apps/raw/youtube/foo.md`" (or similar).
3. Claude reads it, walks through the key takeaways with you, and only writes wiki pages after you align on what should change.

**Asking questions:**

Just ask. Claude will search the wiki, cite sources, and offer to file substantive answers back into `<domain>/wiki/synthesis/` so the analysis sticks.

**Health checks:**

Every so often, ask Claude to "lint the `<domain>` wiki" — it'll scan for orphan pages, contradictions, stale claims, and missing cross-references.

## Domains

- **`apps/`** — app/product building, software, dev tooling.
- **`money/`** — making money online, side hustles, business.
- **`politics/`** — news, opinion, policy.
- **`stocks/`** — equities, market analysis, ticker research.

## Files at the top level

- **`CLAUDE.md`** — the operating manual for the LLM. The single most important file; read it if you want to understand how the system works.
- **`index.md`** — links to each domain's catalog.
- **`log.md`** — chronological log of cross-domain events.
- **`_inbox/`** — staging area for untriaged sources.

## Tools

- **Obsidian** — the front-end. Use the graph view to see the wiki's shape; use Quick Switcher (`Cmd+O`) to jump between pages.
- **Claude Code** — the writer/maintainer. Run it from this directory so it picks up `CLAUDE.md`.
- **Git** — version history. Every change is versioned; nothing is lost.

For the full conventions and workflows, see [CLAUDE.md](CLAUDE.md).
