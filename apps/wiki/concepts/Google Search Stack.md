# Google Search Stack

*A unified organic + paid Google Search playbook: research one keyword set, write one piece of content per keyword, rank organically where possible, run ads where you can't. Same keyword research, same content, same optimization loop — just one channel that contains both halves. Articulated by Mickey in his Late interview. Distinct from [[Google Play Ads Playbook]] (which is mobile-app campaigns), and from [[YouTube Search Playbook]] (which is YouTube-search-engine-as-channel).*

## The thesis

Most founders run organic SEO and Google Ads as separate workstreams. They have different teams (or solo time-allocation), different metrics, different content, different optimization loops.

That's wasteful. The Google Search Stack treats both as halves of one channel:

- **Same keyword research.** Find high-intent commercial keywords once; use them for both.
- **Same content.** Write articles for organic SEO that double as landing pages for paid ads.
- **Same optimization loop.** Keywords converting well on paid → invest more in organic for them. Keywords ranking well organically → reduce paid spend on them.

Result: $0 → $40K MRR in 7 months on one channel.

The contrarian framing: **B2B developer tools (and any SaaS targeting purchase-intent searches) live or die on Google search.** Audience-building, social media, and viral content don't move the needle for "social media scheduling API." Google search is where the money is for these products.

## The 5-step playbook

### Step 1: Find core high-intent keywords close to your value proposition

Use **Ahrefs / Semrush** (or similar). Target keywords with:

- **300-800 monthly searches** — enough volume to matter, low enough that competition is approachable.
- **Low difficulty score.**
- **Bottom-of-funnel commercial intent** — "social media API", "scheduling API for Twitter" — not informational ("how to schedule Instagram posts").

Build a spreadsheet: keyword + monthly volume + difficulty.

Don't search broadly — start with keywords that are obvious-to-you. For Late: "social media API." You already know it's relevant.

Work toward ranking for these within 3-6 months.

### Step 2: Create high-quality content for each keyword

- **Format depends on intent.** Blog post, landing page, or free tool — whatever best serves the search.
- **Big CTA to signup** on every page.
- **Internal linking** between related content pieces — boosts crawl depth + supports organic ranking.
- **Target 10-15 high-quality articles in the first week** to build momentum.
- **Don't over-create.** Google penalizes thin content; 100 mediocre articles hurt more than they help. Quality > quantity.

### Step 3: Launch paid ads on the same keywords

Now you're at the organic-and-paid handoff. Don't write new ad copy from scratch — leverage the content you've already written.

- **Same keyword spreadsheet** drives Google Ads ad groups.
- **3-5 ad-copy variations** per ad group for testing.
- **Each ad group gets its own custom landing page** tailored to the keyword. "Instagram API" search → Instagram-API-specific landing page. Generic homepage destroys conversion.
- **Ad copy emphasizes value propositions** ("Scale 30 days of social media in 1 hour" or "Reach 100K followers fast with our API") — not features.
- **Automated bidding with target CPA.** Mickey's target CPA: $120. Google's algorithm optimizes bids to hit this.

### Step 4: Optimize and scale based on data

- **Pause low-performers, double down on high-ROI keywords.** Easy to say; hard to discipline yourself to actually pause keywords that you "feel" should work.
- **AB test continuously** — headlines, descriptions, landing pages. Use PostHog or equivalent.
- **Take big swings, not tiny tweaks** (echoing [[Google Play Ads Playbook]]). Color changes are noise; whole-message-frame changes are signal.
- **Increase budget month-over-month** as long as ROAS holds. Don't sit on a working campaign — scale it.

### Step 5: Track CAC vs. LTV

- **Good CAC is 20-40% of lifetime value.**
- **Goal: keep CAC under 30% of first-year revenue.**
- Set up dashboards (Google Sheets, Data Studio, similar) tracking:
  - Cost per acquisition.
  - Return on ad spend.
  - Revenue per channel.
  - Customer cohort retention.
- Benchmark monthly. Test new variations based on what's working.

## Concrete economics

Late's actual numbers:

- **Total MRR: $40K** at month 7.
- **Organic SEO contribution: ~$8K MRR.** Free, compounds over time.
- **Paid Google Ads contribution: ~$15K MRR** on $8K monthly spend → ~$2.50 in revenue per $1 spent.
- **CAC target: ~$120.**
- **Churn: <10%** — high enough LTV that paid acquisition is genuinely profitable.

Critical observation: organic and paid each contribute meaningfully, but the **interaction effect is the win**. Organic insulates against ad-spend volatility; paid covers keywords where organic hasn't ranked yet.

## Why this beats running organic and paid as separate streams

- **Less work.** One keyword research process, not two. One content investment, not two.
- **Faster learning.** Paid gives immediate data on which keywords convert; that data tells you which organic content to prioritize.
- **Smoother CAC curve.** Where organic ranks, save on paid. Where organic doesn't rank yet, paid covers. No keyword goes uncovered.
- **Lower overall CAC.** As organic catches up, paid spend can be redirected from those keywords to new ones.

## When it applies

- **B2B SaaS targeting purchase-intent searches.** APIs, developer tools, business software, vertical SaaS.
- **Solo or small founder teams** that can't afford 5 marketing channels in parallel.
- **Markets with established Google Ads inventory** — your ICP is searching the keywords; ads will deliver impressions.
- **Founders comfortable with spreadsheets and data-driven optimization.** This is media-buying math, not creator-relationship work.

## When it doesn't apply

- **Pure informational queries.** AI Overviews have killed informational-intent SEO. Don't compete with "how to do X" — compete with "best X for Y."
- **Consumer impulse-buy products** where Google search isn't the buying pattern.
- **Markets with no commercial-intent Google search volume** — niche B2B where the ICP doesn't Google-search the problem.

## Comparison with adjacent frameworks

- **[[Google Play Ads Playbook]]** — the mobile-app analog. Same Google ecosystem, but Play Store ads + ASO instead of web search SEO. Both share the "data-driven, single-channel obsession" approach.
- **[[YouTube Search Playbook]]** — also a search-engine-as-channel approach, but on YouTube. Same intent-capture thesis; different content format (video vs. text).
- **[[First 100 SaaS Customers Playbook]]** — Joseph's framework uses Google Search SEO as Step 1, with hand-to-hand combat (Step 2) and distribution density (Step 3) layered on top. Google Search Stack can be a sub-component of that broader playbook.

## Anti-patterns

- **Running organic and paid as separate workstreams.** Wasteful. Unify them on the same keyword set.
- **Targeting broad / generic keywords first.** "Marketing automation" is impossible to rank for. Start with narrower "automation API for Twitter scheduling" — 300-800 monthly searches with low competition is the sweet spot.
- **Sending paid ads to a generic homepage.** Custom landing page per keyword is non-negotiable for B2B paid search.
- **Spending paid budget without tracking CAC vs. LTV.** You'll scale the wrong campaigns.
- **Ignoring AI Overviews.** Informational queries are dead. Focus on commercial-intent keywords where the searcher wants to buy.

## Sources

- [[Zero to 40K With One Marketing Channel]] — Mickey / Late's interview, where the framework was walked through with Late's specific numbers.

## Related

- [[Indie App Founders]] — synthesis page; this concept appears under Marketing channels.
- [[Google Play Ads Playbook]] — mobile-app analog.
- [[YouTube Search Playbook]] — YouTube-search analog.
- [[First 100 SaaS Customers Playbook]] — broader framework where Google Search Stack can be Step 1.
- [[apps/index|Apps domain index]]
