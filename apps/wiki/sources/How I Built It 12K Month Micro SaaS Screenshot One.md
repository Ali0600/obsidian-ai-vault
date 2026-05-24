---
title: "How I Built It: $12K/Month Micro SaaS"
channel: Starter Story
upload_date: 2024-11-22
founder: Dmytro
product: Screenshot.one
url: https://www.youtube.com/watch?v=TCGXT7ySco8
---

# How I Built It 12K Month Micro SaaS Screenshot One

*Dmytro — quit a "high-salary job" 2 years ago → built **Screenshot.one, an API for automated screenshots** to **$12K MRR / 280 customers / $17/mo starting plan**. Backend-developer self-niche-discovery: **"I knew how to build APIs — it was my super skill"** → only considered API-product ideas → built Screenshot.one. Pricing arc: $5 → $7 → $17 (more than tripled with no major conversion impact = pricing was too low). **Used unobvious distribution channels — listed on Zapier + Make.com** ("a lot of people use these tools and find you via integrations"). **The post-churn email-investigation tactic**: after a customer cancels, manually email them 1 yes/no question — got near-100% response rate, built mental model for why people churn. **Customer support as product feature** — phone notifications for support chats, fix bugs / ship features within an hour of complaint. Reduced churn 11% → 7%. Strong [[Simplicity As Moat Thesis]] + [[Build on Growing Platforms Playbook]] (Zapier/Make ecosystems) + the post-churn-interview tactic.*

## Snapshot

- **Founder:** Dmytro. Backend developer with senior-corporate background. Quit job to go indie 2 years ago.
- **Product:** Screenshot.one — automated screenshot API. Companies plug it into their workflows for sales/marketing/automation.
- **Pricing:** Starts at $17/mo with usage-based extras. Up from launch price of $5.
- **Trajectory:** Originally took 5 months to launch (he says: too long, would do 1 month now). **$12K MRR / 280 customers / 40-60% profit margins** ($3-4K servers + ~$500 tools).
- **Churn:** Reduced from 11%/month → 7%/month via post-churn investigation tactic.

## "Reduce the space of ideas to what you can really build"

Dmytro's idea-discovery rule:

> *"I had millions of ideas. But when I was into this journey, I realized I need to reduce my space of ideas to something that I can really build. It should be a quality product. **Since I was a backend developer / server-side developer, I knew how to build APIs — it was my super skill. I reduced my list of ideas only to API products.**"*

The mechanism: **filter ideas by what you can ship at high quality with your existing skill**. Don't chase ideas requiring skills you don't have. Adjacent to Andy Cloak's 6-step Build-on-Growing-Platforms framework + Nico's 4-criteria filter.

## "Competitors = validation, not threat"

The clean articulation:

> *"I went to Google and saw so many competitors — it means there are people paying. That was a good heuristic to evaluate the niche. **Having some niche with competitors is good. You can probably also find numbers, see how many customers they have. Almost every area you want to build is not unique. And even if you invent something unique — who said people need it?**"*

Reinforces [[Validated But Better Thesis]] at now 14+ sources.

## The "5-month MVP was a mistake" lesson

Dmytro's ship-fast learning:

> *"It took me 5 months to build and launch [Screenshot.one]. It was my first time. I wanted everything to be perfect. **It's a mistake. Today I launch much faster — like in 1 month or less.** I quickly build something really small with one feature. I don't build authentication, I don't build payments, anything. Then I share it with my close friends for clicking and testing that it just works. Then I launch it on Twitter."*

The mechanism: **first-launch ship cycle should be 1 month or less**, not 5. The MVP doesn't need auth or payments — those come after validation.

## Zapier + Make.com as the unobvious distribution channels

Novel distribution sub-tactic worth flagging:

> *"For me, Twitter worked, Google worked — these are major channels. Then you have a lot of unobvious channels like **Zapier, Make.com**. A lot of people use these tools for their businesses to automate. **If you can put your product onto these platforms, people will find you.**"*

The mechanism: **list your API/SaaS in popular automation platforms** (Zapier, Make.com, n8n) → users discover you via integration search → conversion. Distinct from direct marketplaces — these are workflow-builder ecosystems that surface integrations to active builders.

Reinforces [[Build on Growing Platforms Playbook]] with workflow-platform variant.

## The "post-churn yes/no email" mechanic (novel)

The single most valuable tactic Dmytro shared:

> *"I'm asking customers when they cancel subscription. They have a popup and they can choose a reason and write their reason. But it didn't help because somebody answers 'we don't need this product anymore.' So I started reaching out through emails. **I was checking their profile, their company, what was their use case. Then I was like trying to guess why they churned — then I was saying 'one yes/no question: did you churn because of, let's say, pricing?' And people started to answer: 'yes, I did it because of that.' I almost got 100% success rate of getting these answers.**"*

The mechanism: **post-churn outreach with one specific guessable hypothesis (yes/no) gets near-universal response rate**. The customer doesn't have to write — just confirm or deny.

The result: **churn went from 11%/month → 7%/month** through systematic correction of marketing copy and product clarification based on the answers.

Worth flagging as a customer-research sub-tactic with broad applicability.

## "Customer support as product feature"

The clean framing:

> *"I have my phone attached to it [crisp chat]. If I see a message I try to answer immediately. If I can solve it, I also try to solve it immediately. **Customer support is part of the product. It's like another product feature.**"*

Reinforces Lots's "be incredibly easy to work with" + Erikas's 24/7 technical support + Ian Meyer's 5-minute email response insight.

## Pricing iteration ($5 → $7 → $17)

Specific price-increase data:

> *"At the beginning it was pretty simple — $5 felt super cheap, $7 OK. But my margins were almost zero. So I decided to reduce the free plan and raise prices for the next plan. **When you raise prices, it really helps. It's much stronger signal to get people who really want to use your product.**"*

The mechanism: **price too low attracts price-sensitive users who churn fast + suppress your margins**. Raising prices ~3× over time (with no conversion drop) signals the original price was too low. Adjacent to multiple "raise prices" data points across the channel.

## "Don't outsource your decisions"

Dmytro's closing principle:

> *"Don't listen to anybody, including me. Like any advice — consume everything you can, try to find the most quality content. But at the end of the day, don't outsource your decision to anybody. **You need to own it. You need to have intuition. If you base your decisions, don't outsource them. Don't ask people 'tell me what to do' or 'I want to quit my job, should I quit it or not?' No — you decide.**"*

Same insight as Blake Anderson's "abstract yourself from social media advice" + Marc Lou's "boring setup" rejection of orchestration tooling.

## Build stack

- **Backend:** TypeScript + Go (rate limiting + API key management) + Puppeteer (headless browser library).
- **Storage:** Cloudflare for screenshot storage + API.
- **Analytics:** PostHog for product analytics + funnel attribution.
- **Search:** Google Search Console + Keyword Planner for SEO.
- **Support:** Crisp chat (phone notifications, immediate response).

## Cross-source connections

- **Reinforces [[Simplicity As Moat Thesis]]** — API-product = single-purpose by definition.
- **Reinforces [[Validated But Better Thesis]]** — "competitors = validation" at now 14+ sources.
- **Reinforces [[Build on Growing Platforms Playbook]]** — Zapier + Make.com workflow-platform variant.
- **Novel "post-churn yes/no email" mechanic** worth flagging in synthesis Growth tactics. Broadly applicable.
- **Reinforces [[Bootstrap Freedom Thesis]]** — quit "best job in the world" for solo work.
- **The "5-month MVP was a mistake" learning** echoes multiple founders' first-time-too-long-build mistake (Adam Liddle's 6-month lawn-mowing app, Nico's first failed apps, etc.).

## Sources

- [How I Built It: $12K/Month Micro SaaS — Dmytro / Screenshot.one](../../raw/transcripts/2024-11-22_how-i-built-it-12k-month-micro-saas_TCGXT7ySco8.md)

## Related

- [[Starter Story]] — channel
- [[Customer Research Flywheel]] — Dmytro's post-churn yes/no email mechanic took churn from 11% → 7%
- [[Validated But Better Thesis]] — adjacent
- [[Build on Growing Platforms Playbook]] — workflow-platform variant
- [[Simplicity As Moat Thesis]] — API product
- [[Indie App Founders]] — synthesis
