---
name: batch-ingest
description: Process multiple raw sources in a wave (typically 5-8 at a time) with a pre-loaded lens, instead of the discuss-first single-source flow defined in CLAUDE.md §4.1. Use whenever the user says "batch ingest", "ingest the next N", "process the next batch", "batch the unprocessed sources", "process all the new Starter Story transcripts", "drain the queue", or similar phrases referring to multi-source ingestion. Also use proactively when the user has 5+ unprocessed sources in a single domain's raw/ folder (visible via the /status command). Light-touch within a wave (no per-source approval friction), but discuss-first at the wave boundaries — lens established at start, only blockers raised mid-wave, single recap at end. Pair-aware: handles the YouTube transcripts/+comments/ convention where one video has two paired raw files but is one logical source. Suggests running synthesis-review between waves so the synthesis page adapts to real evidence. Project-scoped to the AI Notes vault.
---

# Batch Ingest

The default ingest workflow in CLAUDE.md §4.1 is discuss-first per source. That's right for 1-3 new sources where each might shift the wiki significantly. It's wrong for batches of 5-30 sources from one channel/feed — you'd burn hours on per-source approvals. This skill is the batch-mode counterpart: process a wave with one shared lens, produce all the artifacts, only pause for things that genuinely need a judgment call.

## Read the schema first

Always read `~/Documents/AI Notes/CLAUDE.md` before doing anything. Batch mode operates within the same conventions (wikilinks, citations, raw/ immutability, log format, page structure) — it just relaxes the per-source approval friction.

## The wave shape

A wave is **5-8 sources**, processed together. Why not 1 (default mode) and why not 30 (drain everything)?

- **Why not 1**: at scale the chat-time exceeds the work-time.
- **Why not 30**: the synthesis page would get rewritten 30 times without checkpoints, context balloons, and the user has no opportunity to redirect if early waves drift.
- **5-8 is the sweet spot**: enough progress per wave to feel meaningful, small enough that a `synthesis-review` between waves is worth running.

If the user explicitly asks for more (e.g., "process the next 15"), do it but warn first.

## YouTube pair handling (transcripts/ + comments/)

The vault's YouTube downloader script produces **paired files**: `<domain>/raw/transcripts/<base>.md` and `<domain>/raw/comments/<base>.md`, linked by a `pair: <base>` field in their YAML frontmatter and sharing the same `video_id`. These are **one logical source**, not two.

Behavior:

- **Detect pairs.** When a `transcripts/<base>.md` exists, look for `comments/<base>.md` with the same `pair:` field. If both exist, they pair up.
- **One `wiki/sources/<Title>.md` page per pair.** Cite both files: the transcript as primary (`[transcript](../raw/transcripts/<base>.md)`) and comments as supplementary (`[comments](../raw/comments/<base>.md)`).
- **Read both files.** The transcript carries the interview content; the comments carry audience signal — what viewers found notable, contested, or contradicted. Comments are often where contradictions surface ("the revenue numbers don't match the screen shown at 4:32") that don't appear in the transcript itself.
- **Status counts both files as one.** When reporting "8 sources processed in this wave," that means 8 pairs (16 raw files), not 16.
- **Lone files are fine.** If a transcript exists without a comments pair (or vice versa), treat it as a single source. The pair convention is opportunistic, not required.

For non-YouTube sources (articles, PDFs, notes) there's no pairing — one raw file = one source.

## Workflow

### 1. Settle the lens (if not already established)

Before processing anything, confirm the lens — the dimensions to emphasize across the wave. If the user pre-loaded a lens in their batch-ingest message ("batch the next 8 Starter Story transcripts using the existing Indie App Founders lens"), use that and move on.

If a relevant synthesis page already exists (e.g., `apps/wiki/synthesis/Indie App Founders.md` for Starter Story content), its section headings ARE the lens — file findings under those sections. Don't reinvent.

If no lens is established and the user didn't pre-load one, ask once before processing.

### 2. Identify the wave

Discover unprocessed sources in the target domain. Use the same logic as `/status`:

```bash
cd ~/Documents/AI\ Notes
find <domain>/raw -mindepth 2 -maxdepth 2 -type f ! -name '.gitkeep' ! -path '*/.*' | while read raw; do
  fn=$(basename "$raw")
  sub=$(basename "$(dirname "$raw")")
  grep -rq "raw/$sub/$fn" <domain>/wiki/sources/ 2>/dev/null || echo "$sub/$fn"
done
```

Then pair up transcripts with comments by matching `pair:` values from frontmatter (or by base filename). Pick the next ~5-8 pairs/sources.

### 3. Read everything in the wave

Read each raw file fully. For YouTube pairs, read both transcript and comments. Don't skim — patterns emerge from details.

Light normalization in your wiki/sources writeup is fine (decode `&gt;&gt;` to `>>`, mark `[sponsor]` or `[intro]` sections) but **never edit the raw files** — they're immutable per CLAUDE.md §7.

### 4. Produce artifacts per source

For each source/pair:

- **Create `<domain>/wiki/sources/<Title Case Source>.md`.** Naming: use the title from frontmatter, converted to Title Case, trimmed to something reasonable. E.g., `My App Makes 20k Per Month.md` (drop quotes, keep words). Use the standard wiki page structure:
  - Italicized one-liner at top.
  - Body covering the lens dimensions (revenue, build stack, marketing channels, etc.). Include key quotes with rough timestamps when useful.
  - Audience-signal section if comments revealed something interesting (skepticism, corrections, alternative claims).
  - `## Citation` with relative links to transcript and comments raw files.
  - `## Related` with wikilinks to entities/concepts mentioned.

- **Incrementally update the synthesis page.** Add bullets under the right sections. Each bullet must cite its source page with a wikilink: `- Charges $19/month for premium tier — [[My App Makes 20k Per Month]]`.

- **Add wikilinks** to entities and concepts that already have pages. Don't create new entity pages yet — those need approval (see next section).

### 5. What to pause for (only these — everything else is autonomous)

Within a wave, don't pause for routine per-source decisions. Only pause when:

- **A new entity or concept page seems warranted.** Don't pre-create unilaterally. Note the candidate and the supporting sources in your mid-wave note or recap; let the user decide.
- **A contradiction surfaces between two sources in the wave** (or against an existing wiki claim). Flag with `> **Contradiction (YYYY-MM-DD):**` per CLAUDE.md §3, surface in the recap, don't try to resolve.
- **A source doesn't fit the lens.** If it seems off-topic for the synthesis you're building, pause and ask before forcing it in.
- **The synthesis structure feels strained.** If 3+ sources in the wave have content that doesn't fit any existing section, suggest invoking `synthesis-review` at the end of the wave.

Everything else — adding bullets, creating sources pages, wikilinking known entities, normalizing transcript markup — happens without per-source confirmation.

### 6. End-of-wave recap

One chat message with this exact shape:

```markdown
## Batch ingest recap: wave of N (<domain>, <topic>)

**Sources processed (N):**
- ✓ [[Source Title 1]] — one-line note on what it contributed
- ✓ [[Source Title 2]] — ...
- ...

**Synthesis page updates:**
- Monetization patterns: +X entries
- Build stacks & tools: +Y entries
- Marketing channels: +Z entries (now total — close to spin-off threshold)
- ...

**New entity/concept pages proposed (await approval):**
- `[[Pieter Levels]]` — mentioned in 4 sources, no page yet.
- `[[Cold Outreach for B2B SaaS]]` — appears in 5 sources as a distinct tactic.

**Contradictions surfaced (M):**
- Source A says paid ads were essential; Source D says paid ads burned cash and content compounded better. Flagged in synthesis with callout.

**Audience signal from comments:**
- 3 sources had skeptical comments about revenue claims (e.g., "Play Store says 1k downloads" on the $20k/month app). Worth noting in the synthesis under a "Skepticism / disputed claims" thread.

**Suggested next:**
- Run `synthesis-review` on <synthesis page> before next wave — <reason>.
- K unprocessed sources remain in <domain>. Next wave?
```

Be specific. Numbers, named pages, concrete next actions. The user should be able to scan this in 60 seconds.

### 7. Update index and log

- `<domain>/index.md`: add each new sources page (`- [[Source Title]] — one-line summary (1 source)`); bump synthesis source count; add approved entity/concept pages if the user OK'd any inline before recap.
- `<domain>/log.md`: append one entry per wave: `## [YYYY-MM-DD] ingest | batch wave: N <topic> sources` with a paragraph mirroring the recap (sources processed, contradictions, proposals pending).

### 8. Commit (if the vault is git-versioned)

One commit per wave, not per source. Message:

```
Batch ingest: N <topic> sources

- Source 1 title
- Source 2 title
- ...
```

This keeps git history readable — one wave = one revertible unit.

## Anti-patterns

- **Don't process more than ~10 pairs per wave.** Context bloat, synthesis-page thrash, no checkpoint.
- **Don't pre-create entity/concept pages unilaterally.** Propose; user decides. This is the one place batch mode stays strictly discuss-first.
- **Don't summarize at the raw layer.** Raw stays untouched. Summaries go in `wiki/sources/`.
- **Don't ignore comments.** They're not noise — they're free audience-validation signal. At minimum, scan them for revenue/claim skepticism.
- **Don't fire `synthesis-review` mid-wave.** Finish the wave, recap, then suggest synthesis-review before the next wave.
- **Don't resolve contradictions silently.** Surface with the standard callout; user adjudicates.
- **Don't lose track on interruption.** `/status` recovers state — any source without a `wiki/sources/` citation is still unprocessed. Resumption is just running the wave again on still-unprocessed items.

## Mid-batch interruption recovery

If you have to stop mid-wave (context running low, user interruption, error):

1. **Finish the current source completely.** Half-written `wiki/sources/` pages are worse than none — they look ingested but aren't.
2. **Update index and log** with whatever was completed.
3. **Commit.** Don't leave a wave in working-tree limbo.
4. **Note in your reply** which sources are done and which remain.

Resumption: just run `/status`, see what's still ✗, and continue the wave.

## Relationship to other skills

- **Default single-source ingest (CLAUDE.md §4.1)** — use for 1-3 sources, especially when each might significantly shift the wiki.
- **`batch-ingest` (this skill)** — use for 5+ sources from one feed with a shared lens.
- **`synthesis-review`** — run between waves to restructure the synthesis page based on emerging evidence.
- **`wiki-lint`** — run after several waves to find orphans, missing wikilinks, contradictions, and data gaps across the domain.

Recommended cadence for a large batch: `/status` → batch-ingest wave 1 → `synthesis-review` → batch-ingest wave 2 → `synthesis-review` → ... → `wiki-lint <domain>` at the end.
