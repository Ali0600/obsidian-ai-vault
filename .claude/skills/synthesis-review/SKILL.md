---
name: synthesis-review
description: Review and restructure synthesis pages in the LLM Wiki vault at ~/Documents/AI Notes so they stay readable and accurate as more sources get ingested. Use this skill whenever the user says "synthesis review", "review the synthesis on X", "lint the synthesis", mentions a synthesis page feels messy/outdated/cluttered, asks whether a synthesis page needs restructuring, or any time you've helped them ingest 5+ sources on the same topic and the synthesis page hasn't been touched recently. Synthesis pages drift from useful to cluttered as sources accumulate — initial section headings stop reflecting reality, themes go uncategorized, dense sections deserve to spin off into their own pages. This skill catches that drift. Discuss-first posture: proposes specific changes with citations, waits for user approval, then executes. Project-scoped to the AI Notes vault.
---

# Synthesis Review

This skill keeps `wiki/synthesis/` pages healthy in the LLM Wiki vault at `~/Documents/AI Notes`. Synthesis pages are where cross-source analysis lives — they start with a reasonable structure but inevitably drift as more sources get ingested. Initial section headings stop reflecting the real shape of the evidence; some sections balloon while others stay empty; new themes emerge that didn't exist at page creation.

The goal: catch that drift and propose targeted restructuring, while staying conservative. Restructuring pages the user reads day-to-day requires their buy-in, every time.

## Read the schema first

Always read `~/Documents/AI Notes/CLAUDE.md` before doing anything in this vault. It defines the conventions you must respect — wikilink usage, citation format, log/index entry format, the discuss-first autonomy posture. This skill operates on top of that schema, not around it.

## The two structural moves

Almost every synthesis review boils down to one or both of these. They're separate decisions and shouldn't be conflated.

### Move 1: Propose new section headings

When you read the sources cited by a synthesis page, you'll notice recurring themes that the original section headings don't capture. The original sections were guesses made before the evidence existed. After 5–10 sources you have real evidence — use it.

**Example.** A synthesis page on "Indie app founders" started with `## How they got started`, `## Tech stacks`, `## Marketing`. After 10 Starter Story transcripts, you notice nearly every founder describes a *failed product before the one that worked*. The original structure has no place for that. Propose adding `## Failed pivots before traction`.

Heuristic: a theme deserves its own section when it appears in **≥3 sources**, OR it represents a substantive insight even from one source. Don't manufacture sections for things mentioned once in passing — that creates noise, not signal.

### Move 2: Spin sections off into their own concept pages

When a section grows dense — many entries, deep nesting, or covers a topic the synthesis page can't do justice to — it's outgrown its host. Spin it off into its own `wiki/concepts/<Topic>.md` page. The synthesis page then carries a short summary and a wikilink: `See [[Marketing Channels for Indie Apps]] for the full breakdown.`

Heuristic for spin-offs:

- The section has ~15+ entries OR is approaching ~300 lines.
- The topic has a name a reader would think to search for on its own — "Cold outreach strategies" yes; "Things founders said about their first 100 users" no.
- A reader interested only in this topic would benefit from a focused page.

Be conservative. Spinning a section off is disruptive — the user has to learn a new page location and the synthesis page loses local detail. Only propose it when the case is clear.

### Move 3: h3 sub-groupings within a section

The middle option between Move 1 (new section) and Move 2 (spin-off). When a section grows past the ~15-entry threshold but the bullets are still cohesively about the section's topic, **prefer h3 sub-headings inside the existing section over spinning off into a concept page.**

Decision rule:

- **Spin off (Move 2)** when the content has a name a reader would search for on its own ("Cold outreach strategies," "Marketing channels for indie apps") — a focused concept page is the right home.
- **Sub-group (Move 3)** when the content is "more of the same theme" at higher volume — the section's identity is intact; you just need visible structure to scan it.

Heuristic for sub-grouping:

- The section has crossed ~15 entries but the bullets are clearly subcategories of one topic.
- A reader scanning the section would benefit from 3-6 named sub-groups they can navigate.
- The sub-group names should themselves be useful as references — not "Group A, Group B" but "Crisis-driven pivots," "Corporate refugees," etc.

This has been applied successfully in the [[Indie App Founders]] synthesis across five sections:

- **Growth tactics:** "Named frameworks" (wikilinks to concept pages) + "Other tactics" (loose bullets).
- **Marketing channels:** "Named channels / playbooks" (wikilinks) + "Other channel tactics" (loose bullets).
- **Lessons:** 6 themed clusters — ship faster, audience-objection, validation-competition, focus-vs-diversification, routine-sustainability, personal posture.
- **Origin stories:** 6 founder-shape clusters — crisis-driven pivots, corporate-VC refugees, agency-freelancer-to-product, young-builder, domain-expertise, recurring shapes.
- **Failed pivots:** 4 failure-type clusters — previous-startups-shut-down, mid-product-pivots, many-shipped-few-worked, strategic-mistakes-and-distribution-failures.

The pattern: visible structure inside a section preserves the synthesis-as-hub function while making dense content scannable. Sub-groupings are typically the first move when a section crosses ~15 entries; spin-off is the move when content genuinely deserves a standalone reference page.

## Lint dimensions to also check

While you're already reading the synthesis page and its sources, check these too. Most synthesis reviews surface at least one or two of these alongside the structural moves.

- **Missing wikilinks** — entity/concept names that appear in prose but aren't `[[wikilinked]]` despite a target page existing. The wikilink graph is one of the main reasons we use Obsidian.
- **Redundant entries** — two bullets making the same point, possibly from different sources. Merge with combined citations.
- **Contradictions** — claims from different sources that don't agree. Surface inline with the `> **Contradiction (YYYY-MM-DD):**` callout format from CLAUDE.md §3. Never silently pick a winner.
- **Stale claims** — assertions older sources made that newer sources have superseded. Mark and discuss; don't overwrite silently.
- **Index drift** — the domain `index.md` should reflect any spin-offs you propose and updated source counts (`(N sources)`).

## Workflow

1. **Identify scope.** Which synthesis page(s)? If the user wasn't specific (e.g., they just said "lint the synthesis"), ask which domain or topic before reading anything heavy. Don't blindly review every page — wasted work.
2. **Read the target page** plus every source page it cites (`wiki/sources/...`). Skim the original files in `raw/` only if a source page is sparse or you need to verify a specific quote.
3. **Scan for the two moves** above, plus the lint dimensions.
4. **Write up the restructuring plan in chat** — under the headings "New sections to propose", "Spin-offs to propose", "Lint findings". Be specific: name the section, give a one-line justification, cite which sources support it. See the example below for shape.
5. **Wait for the user.** Don't write anything yet. They may accept, reject, or modify the plan. This matches the discuss-first posture from CLAUDE.md §7.
6. **On approval, execute:**
   - Update the synthesis page itself (new sections, merged bullets, contradiction callouts, wikilinks added).
   - Create any new `wiki/concepts/` pages for spin-offs. Use the standard wiki page structure: italicized one-liner at top, body, `## Sources`, `## Related`.
   - Update the domain `index.md` — add new concept pages, update source counts on any pages whose count changed.
   - Append a `## [YYYY-MM-DD] lint | synthesis review: <topic>` entry to the domain's `log.md`, briefly summarizing what changed.
7. **Confirm done** with a short recap.

## Anti-patterns

- **Silent restructuring.** Always propose first. The user reads these pages and surprise reorgs are disorienting and erode trust in the system.
- **Manufacturing sections for thin evidence.** A theme mentioned once isn't a section. Wait for it to recur or fold it into a broader heading.
- **Premature spin-offs.** Sections under ~15 entries usually still belong in the synthesis page. The bar for moving content is higher than the bar for adding it.
- **Losing citations during merges.** When combining redundant bullets, the combined bullet must carry the citations from both originals — never collapse evidence.
- **Touching `raw/`.** It's immutable per the schema. If you find a transcription error in a source, file a correction in `<domain>/raw/notes/` and link it from the source page.
- **Triggering outside the vault.** This skill is scoped to `~/Documents/AI Notes`. If the working directory isn't inside that vault, the skill shouldn't fire.

## Example proposal output

When you write up a restructuring plan for the user, aim for something like this — specific, actionable, citation-anchored, awaiting approval:

```markdown
## Synthesis review: Indie app founders (apps/wiki/synthesis/Indie App Founders.md)

Read: synthesis page + 12 source pages.

### New sections to propose

- **Failed pivots before traction** — 9/12 founders explicitly described a previous failed product. Currently scattered across "How they got started" and "Lessons learned"; deserves its own section.
- **Time-to-first-revenue** — recurring metric (mentioned by 7/12). Worth tracking explicitly so it's easy to scan.

### Spin-offs to propose

- **Marketing channels** section has grown to 22 entries across cold outreach, Twitter, Reddit, SEO, podcasts. Propose spinning into `apps/wiki/concepts/Marketing Channels for Indie Apps.md`. Synthesis page would keep a 3-sentence summary + wikilink.

### Lint findings

- "Pieter Levels" mentioned 4 times in prose without a wikilink; `apps/wiki/entities/Pieter Levels.md` exists.
- Two bullets under "Tech stacks" make the same Rails point (sources A and D); merge with combined citations.
- Source B claims most founders raise funding; Source F claims most bootstrap. Flag as contradiction with a callout, don't try to resolve.

Approve, redirect, or skip any of these.
```

That's the shape. The user can scan it in 30 seconds and decide.
