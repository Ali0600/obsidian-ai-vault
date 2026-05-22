# Apps — Log

Quick recall: `grep "^## \[" log.md | tail -10`

---

## [2026-05-20] note | Apps domain initialized

Stub created. Awaiting first source.

## [2026-05-21] note | Synthesis scaffold: Indie App Founders

Created `apps/wiki/synthesis/Indie App Founders.md` as a scaffold for the upcoming batch of Starter Story interviews. Eight sections: monetization patterns, build stacks & tools, marketing channels, marketing tools, growth tactics (user-specified) plus origin stories, failed pivots before traction, and lessons / what they'd do differently (added based on common interview structure). No sources yet — run `synthesis-review` after the first ~5 ingests to validate the scaffold against real evidence.

## [2026-05-21] ingest | batch wave 1: 5 Starter Story pairs (Indie App Founders)

Processed first wave: 5 transcript+comments pairs from `apps/raw/{transcripts,comments}/`, the newest single-founder Starter Story interviews. Each pair filed as one wiki/sources page citing both raw files.

Sources processed:
- [[I Make 1.7M a Year in a Boring Niche]] — Bo / Savvy Nomad (US-expat-tax SaaS)
- [[My Two Apps Make 150K a Month Each]] — Nicole (consumer apps + UGC system)
- [[I Built a 20K App in 83 Days]] — Brian / Once (event camera app)
- [[How I Work 77K Month Solopreneur]] — Marc Lou (35-startup portfolio)
- [[I Made 1.5M from an App Youve Never Heard Of]] — Jordan / Parakeet Chat (prison-inmate AI)

Synthesis page `Indie App Founders.md` updated incrementally — every section now has bulleted entries citing their source pages.

**New entity/concept pages proposed (awaiting approval):**
- `Marc Lou` (entity) — known indie hacker; products to track include Trust the Moat marketplace, a new macOS posture app. Strong recurrence candidate.
- `Commitment Metric` (concept) — Brian Shin's pre-build validation framework. Novel enough to deserve its own page.

**New synthesis-page section proposed (for synthesis-review):**
- `Skepticism / disputed claims` — comments across the wave repeatedly challenge revenue numbers (Sensor Tower data contradicting Glam Up's $150K MRR claim; TruthScore bot scoring 59%; "paid actors" / "ChatGPT wrapper" / "fake info" recurring). Worth a dedicated thread tracking what's claimed vs. verifiable.

**Cross-source tensions surfaced (not full contradictions):**
- "Double down on the winner" (Bo, Nicole) vs. "roll the dice more often" (Marc Lou) — likely stage-dependent, not a contradiction.
- "AI for design: yes" (Jordan) vs. "AI for design: no" (Brian) — vertical-dependent, both held in the synthesis as a tension.

15 unprocessed Starter Story pairs remain in `apps/raw/transcripts/`. Recommended next: run `synthesis-review` on `Indie App Founders.md` before wave 2.
