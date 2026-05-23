*Bhanu's "engineering as marketing" playbook: build dozens of single-purpose free tools, rank each one on Google for a low-difficulty keyword, funnel users into the main product. SiteGPT got ~1M lifetime website visitors, with **~90% of all Google traffic flowing through ~50 free tools** rather than the main product page. Each new tool takes <5 minutes to build with Cursor by reusing existing tool code. Particularly powerful for builders who hate doing sales / content / cold email — distribution that runs on the skill you already have.*

# Free Tools Marketing Playbook

The default founder dilemma: you're a builder who hates marketing, but you need users. Free-tools marketing inverts that — **do the thing you're already good at (building) to drive distribution.** Each tool you ship is a Google-ranked landing page that funnels users into your main product.

## When this works

- **You're a builder, not a marketer.** This playbook is built for engineers who'd rather code for 5 hours than do cold outreach for 5 hours.
- **Your product has a clear category** — the free tools must be relatable to your main offering. A "free PDF-to-markdown" tool funnels into a "chat with your documents" SaaS naturally.
- **Your category has a long tail of low-competition keywords.** If every keyword in your space has KD>50, the playbook doesn't work.
- **You can ship fast.** AI coding tools make this a $0-marginal-cost game. Pre-AI, each tool was a 1-2 day investment.

It does *not* work for:

- Products in saturated categories where every search has high keyword difficulty.
- Founders unwilling to maintain ~50+ landing pages over time.
- Products where the free tool's audience doesn't map to the main product's buyer.

## The thesis

> *"If a user has a problem, they open Google and search for it. So build the things they search for as free tools, rank them, and use the CTA below the tool to drive them into your paid product."*

It's SEO-driven distribution, but instead of writing 50 blog posts that *describe* solutions, you build 50 *tools* that *deliver* solutions. The user trying the tool is the lead.

## The 7-step playbook

### Step 1: Ahrefs Keywords Explorer with a blank seed

Open Ahrefs → Keywords Explorer → click search **with the seed field blank**.

- This is a trick most people miss — it surfaces every keyword in the database.
- Useful when you don't yet know the exact terms your users type into Google.

### Step 2: Add an "include" filter for your niche

Filter to keywords containing your core noun + verb.

- For Bhanu (chatbot SaaS): include "AI" + "generator" → all AI-generator keywords.
- For your product: pick the most natural noun + verb pair.

### Step 3: KD filter ≤10

Filter for keyword difficulty ≤10.

- Skip the obvious high-volume keywords (KD 87 for "AI image generator" means you'll never rank without massive backlinks).
- KD ≤10 keywords are rankable by any decent website with moderate effort.

### Step 4: Volume filter ≥1,000/month

Set the minimum monthly search volume to **≥1,000**.

- Anything below 1K isn't worth building.
- Anything above 1K with low KD is essentially free traffic with effort.

### Step 5: List candidates in Notion (or a spreadsheet)

For each candidate keyword: keyword, monthly global volume, KD, your guess at build effort, your guess at relevance to your product.

### Step 6: Design the CTA *first*, before building

Below every free tool, you'll need a short line that ties it to your main product. Write this *before* you build.

- Bhanu's CTA template for SiteGPT under his free PDF-chat tool: *"You tried chatting with one PDF. What if you could create a chatbot with all of your business content? Try SiteGPT."*

The CTA quality determines the conversion rate. Tools without a clear CTA-to-product bridge produce traffic but no signups.

### Step 7: Build a prioritization table and ship in order

Columns:

| Keyword | Volume | KD | Build effort | Product relevance |
|---|---|---|---|---|

Sort by **high volume × low KD × low effort × high relevance** = highest priority first.

Build one at a time. Track which ones rank + convert. Compound the winners.

## Why AI coding tools change the math

Before AI: each free tool was a 1-2 day investment. Even with templates, you'd write new business logic, design new UI, deploy each one. A portfolio of 50 tools = months of work.

After AI: each tool takes <5 minutes with Cursor. Bhanu's exact workflow:

> *"I tell Cursor: 'Look at these existing free tools. Now in a similar way, create this new free tool. This is the keyword for it.' And it builds it out in less than 5 minutes."*

The marginal cost per tool is now ~$0. The strategy is operationally trivial. The bottleneck is keyword research + CTA design, not engineering.

## The funnel math

SiteGPT's published numbers:

- **50K Google clicks/month** (mostly from the free tools, not the main product page).
- **~300 leads/month** sourced from the free tools' CTAs.
- 60 trials/month → 25-40% trial-to-paid → ~130 paying customers at $100 ARPU = **$13K MRR**.

LTV ~$1,700-1,800 → free-tools-driven customers are highly profitable even before considering the near-zero marginal cost of each tool.

## Anti-patterns

- **Building free tools unrelated to your main product.** A free "color palette generator" doesn't funnel into a "chatbot SaaS" — the audience doesn't match. Always start from your product backward.
- **No CTA below the tool.** A tool without a CTA is a free public good — interesting, but no signups.
- **Going after high-KD keywords.** "AI image generator" feels obvious but you'll never rank. Long-tail low-KD wins.
- **One-and-done.** This is a portfolio strategy. 1 tool = 0 traffic. 50 tools = consistent compounding. Most of the volume comes from a small number of winners.
- **Premature optimization on a single tool.** Build it functional, ship it, move to the next. Optimize the tools that organically rank.

## Cross-source connections

- **[[Open Source SaaS Launch Playbook]]** (Nevo) — similar "use your engineering skill as distribution" philosophy, but the unit is one repo getting trending coverage, not many small tools each ranking separately.
- **[[Tentpole Strategy]]** (Jeremy / Task Magic) — also uses many small SEO-targeted products funneling into one tentpole. The free-tools playbook is the *no-payment* variant: the spokes are free tools instead of paid spoke SaaS.
- **[[YouTube Search Playbook]]** (Ben / Jackie) — same "treat search as the channel" philosophy, but on YouTube. Could be combined: free tools rank on Google, YouTube tutorials rank on YouTube, both funnel into the same product.
- **[[Boring Niche Thesis]]** — counter-position into low-KD, high-volume keywords is mechanically identical to "find unsexy underserved corners" thinking.

## Sources

- [[How I Grew My App to 13K Month Even Though I Hate Marketing]] — Bhanu / SiteGPT: the full 7-step playbook + 50-tool case study.

## Related

- [[Tentpole Strategy]] — multi-product SEO funnel variant (paid spokes vs. free tools)
- [[Open Source SaaS Launch Playbook]] — adjacent "engineering as distribution" play
- [[Boring Niche Thesis]] — keyword-counter-positioning mechanism
- [[YouTube Search Playbook]] — YouTube-side counterpart
- [[Indie App Founders]] — synthesis
