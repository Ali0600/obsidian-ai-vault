*Andy Cloak's 6-step framework for finding $10-25K MRR micro-SaaS opportunities by building extensions/add-ons on **growing platforms** (Airtable, Notion, Figma, etc.) before they get crowded. The mechanic: validated user base + platform-provided distribution + sweet-spot opportunity size (too small for VCs, too lucrative for hobbyists). Anchored on Data Fetcher ($23K MRR on Airtable, 600 customers, 85% margins) and cross-referenced with Pontus/Cursor Directory (built on Cursor's marketplace momentum), Eyal+Yali/Prop GPT (Zillow data layer), and Steve/Joinable (Google Play platform).*

# Build on Growing Platforms Playbook

A specific micro-SaaS variant of the "ride a rising tide" thesis. You're not competing on raw distribution against established platforms — you're **using the platform's distribution as your launchpad** by being a marketplace-approved extension or integration. The opportunity window is the gap between (a) platform marketplace launch + (b) the platform building the feature into core.

## When this works

- **The host platform is in early-growth phase.** User base still expanding, marketplace still under-served.
- **The platform has just launched (or is about to launch) an extension/marketplace SDK.** Being early to the marketplace = inheriting the platform's launch energy.
- **The pain point is real and recurring** (visible in platform forums, Reddit, Twitter).
- **There's a proven analog on an older platform** you can borrow the UX from.
- **The opportunity sits in a "sweet spot"** — big enough to change your life financially, small enough that VCs don't pile in.

It does *not* work for:

- Platforms in late maturity (the gaps are gone or absorbed).
- Platforms that build all useful extensions into core (high crush risk).
- Cases where you can't actually integrate (no public API, no marketplace, no SDK).
- Net-new platforms with no validated user base yet.

## The 6-step framework (Andy Cloak's full method)

### Step 1: Find a growing platform

Use **[Exploding Topics](https://explodingtopics.com/)** or similar trend trackers. You're looking for platforms in the growth phase, not the maturity phase.

Andy's mid-2025 picks:

- **Notion** — "not the newest tool, but still growing like crazy, and the API is relatively new."
- **Figma** — "loads of little opportunities with things like exporting Figma to Webflow / Framer / whatever CMS or web design tool."

His explicit anti-pick: **ChatGPT / Claude** — *"everyone and their dog is building for ChatGPT and Claude. So much competition. You're better off trying to use those tools to superpower your business and your tool."*

### Step 2: Find a pain point on that platform

Three sources:
- Platform forums (highest signal).
- Reddit.
- Twitter.

You want the use case people are openly complaining about — not the speculative one.

### Step 3: Borrow a proven add-on/pattern from an established platform

For Andy: Google Sheets had "API Connector" (100K users) → Airtable needed the equivalent. He borrowed the proven UX wholesale and made it native to Airtable.

This is **[[App Cloning Playbook]] applied to platform extensions**. Don't invent the pattern; clone it.

### Step 4: Check integration paths

- Is there a public API?
- Is there a marketplace?
- Is there an extension SDK?
- Are there OAuth / auth flows you can use?

Without integration paths, the opportunity is dead even if everything else lines up.

### Step 5: Napkin math the opportunity

Quick math to scope the opportunity:

- How many users does the platform have?
- How common is this problem? (Forum thread count is a proxy.)
- How much are people willing to pay? Anchor on the established-platform analog's price points.

Andy's heuristic: aim for $20K+/mo as the target. Below that = lifestyle/hobby. Above that = VC interest.

### Step 6: Assess platform-crush risk

The hardest step. You're predicting whether the platform itself will absorb your feature into core:

- Read the platform's public roadmap.
- Read support forums for hints about upcoming features.
- Ask: **how "native" does my tool feel?** (More native = higher crush risk.)
- Look for the **sweet spot between two existing native features** — e.g., Data Fetcher sits between Airtable's scripting (technical) and Airtable's no-code imports (limited).

If the gap your tool fills is structurally awkward for the platform itself to address, you're safer.

## The economics

Andy's case (Data Fetcher, 5 years in):

- **$23K MRR / 600 paying customers**.
- **85% margins.**
- $2,500/mo hosting + $1,000/mo SaaS tools + $150/mo coworking = $3,650/mo costs.
- Solo founder.

The trajectory:

- First customers: **first few days** (marketplace distribution).
- $1K MRR: months.
- $3K MRR: year 1.
- $10K MRR: year 2.
- $20K MRR: year 3.
- $23K MRR: year 5.

Slow compounding growth, low burn rate, high margin. Classic micro-SaaS economics.

## Growth mechanics

After the marketplace gives you the first customers, the engine is **content marketing on the repeat use cases**:

1. Watch which APIs / integrations come up again and again.
2. Write blog posts and YouTube videos for the most popular integrations (e.g. "How to connect Facebook Ads to Airtable").
3. SEO compounds over time → organic traffic for each popular integration.

Then optionally: **build no-code wrappers** around the most common integrations to widen the market to less-technical users. Andy did this between $3K and $10K MRR — was the unlock for the next tier.

## Platform risk mitigation

The single most important rule: **build in the sweet spot between two adjacent native features**. The platform is *least* likely to build into that gap because:

- The gap is structurally awkward (combines two of their primitives).
- Building it would commit them to maintaining a feature that doesn't fit their product roadmap cleanly.
- You're providing the integration layer; they're providing the platform.

If your tool is **a generic extension that the platform could trivially absorb**, you're in danger.

## Cross-source connections

- **Distinct from [[App Cloning Playbook]]** — both clone proven patterns, but Build-on-Growing-Platforms specifically targets the platform-extension wedge, not the standalone-product clone.
- **Reinforced by Pontus (Cursor Directory)** — built on Cursor's marketplace momentum the moment Cursor was breaking out. Same mechanic: ride the host platform's growth curve.
- **Reinforced by Eyal+Yali (Prop GPT)** — built on Zillow's data layer in the real-estate vertical. Different host but same approach.
- **Reinforced by Steve/Joinable** — built specifically on Google Play (rather than iOS), riding Android's growing US market share.
- **Reinforced by Leandro/Cinto Sheets** (wave 14) — built on **Google Workspace Marketplace** at the moment Notion's API launched. Two-platform straddle: established marketplace distribution (Workspace) + new API opportunity (Notion). $9K MRR / 70K users / 90% margins over 4 years on the same plugin.
- **Reinforced by Erikas/Kaching Shopify apps** (wave 15) — 5 Shopify apps in 2 years to **$4.5M ARR / 90% margin / $0 marketing**. The cleanest "marketplace reviews flywheel" execution on the channel. Shopify-specific opportunity discovery via the Shopify partners page's published earnings tiers ("top 25% Shopify app developers make ~$300K/year").
- **Distinct from [[Distribution Partnership Playbook]] (Hassam)** — Hassam trades equity for one partner's distribution. Platform-extension builders inherit distribution structurally from being on the marketplace.
- **Adjacent to [[Validated But Better Thesis]]** — borrowing the proven pattern from an established platform = "validated."

## Sources

- [[How I Built It 23K Month Micro-SaaS]] — Andy Cloak / Data Fetcher / Airtable. Primary case study. 6-step framework articulated in full.
- [[How I Built a 30K Month Mobile App]] — Pontus / Cursor Directory. Built on Cursor's marketplace.
- [[How We Built It 30K Month Mobile App]] — Eyal + Yali / Prop GPT. Built on Zillow data.
- [[I Built a 100K Month Android App]] — Steve / Joinable. Built specifically on Google Play.
- [[How I Built It 9K Month Micro-SaaS]] — Leandro / Cinto Sheets. Google Workspace Marketplace + Notion-API launch timing. 4 years, 70K users, 90% margins.
- [[My Apps Make 4-5M Year With 0 Marketing]] — Erikas / Kaching Shopify apps. Shopify Marketplace. **$4.5M ARR / 90% margin / $0 marketing** via the [[Marketplace Reviews Flywheel Playbook]] mechanic.

## Related

- [[App Cloning Playbook]] — adjacent (clone the pattern, swap the platform)
- [[Validated But Better Thesis]] — adjacent (proven pattern + better fit)
- [[Distribution Partnership Playbook]] — contrast (equity for distribution vs. marketplace for distribution)
- [[Build Stacks and Tools]] — reference
- [[Indie App Founders]] — synthesis
