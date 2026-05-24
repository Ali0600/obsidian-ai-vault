---
title: I Found a Business for Sale and Rebuilt It Into $20K/Month
channel: Starter Story
upload_date: 2025-10-19
founder: Adrian
product: Scrape Creators
url: https://www.youtube.com/watch?v=4BsxnGRbF4k
---

# I Found a Business for Sale and Rebuilt It Into 20K Month

*Adrian — Austin-based solopreneur. **Found a successful SaaS for sale on Acquire.com → instead of buying it, copied it himself**. Built Scrape Creators (social-media + ad-library scraping API) in **a couple of weeks** → **$20K/month, 600 paying users, 20M API requests/month, 80% margins**. The most explicit articulation of the "Acquire.com as idea source" variant of [[App Cloning Playbook]] — a marketplace of pre-validated business listings becomes the entry point for cloning. **9-step "find a SaaS on Acquire, reverse-engineer the website, replicate the customer acquisition" playbook.***

## Snapshot

- **Product:** Scrape Creators. Web-scraping API for social media (Instagram + YouTube + Twitter + LinkedIn) + ad libraries (Facebook + LinkedIn). Credit-based pricing (no subscription). 3 plans: **$10 for 5K credits / $50 for 25K / $500 for 500K**.
- **Founder:** Adrian. Austin. App Academy code bootcamp grad → 3 years as engineer in Utah → quit with $30K in savings → freelancing + courses + failed products → Scrape Creators.
- **Trajectory:** Few weeks build → first customer few weeks after launch → **$20K MRR, 600 paying users, 20M API requests/month** at recording.
- **Customers:** Link-in-bio tools, short-form-content analytics tools, agencies. **12 customers drive the majority of MRR.**
- **Margins:** ~80%. Spend ~$1.5K/month on proxies, $500/month on Filipino dev for outage monitoring, $400/month servers.

## Origin: a Twitter DM about an Acquire listing

> *"One of my followers on Twitter DM'd me telling me to check out this listing for Micro Acquire (Acquire.com). It was a scraping API. The reason he DM'd me is because I already had a product that had to do with social media. Once I did, I saw the numbers and was completely blown away."*

The source SaaS: a scraping API doing **$30K MRR / 3 years old / fewer than 100 customers / acquired through SEO only**.

Adrian's reaction: *"If they did this with less than 100 customers and only SEO, I could probably do that too."*

He **didn't buy the listing.** He **copied the model.**

## "If something is working, you have a moral obligation to copy it"

The thesis Adrian opens the interview with. The number-one founder question is "how do I find a good business idea?" His answer: you don't have to find one. You can **see one already working in public**.

## The 9-step playbook for cloning from Acquire.com

### Step 1: Visit the Acquire.com marketplace

Acquire.com (formerly MicroAcquire) lists thousands of SaaS businesses for sale. Each listing publishes the business's actual revenue, customer count, and history.

### Step 2: Filter by SaaS

Don't waste time on e-commerce or other categories where you have less ability to replicate.

### Step 3: Filter by asking price (≥$300K)

> *"We're not looking for apps that aren't making any money. That's not great. We're looking for pre-validated ideas. Increase that asking price to at least $300,000."*

A higher asking price → real revenue + customer base → validated model.

### Step 4: Pick a niche you'd be good at / know about

Adrian's edge: **3 years of building scrapers** before starting Scrape Creators. He had the skills already.

For others: pick categories where you have **domain knowledge or skills** that give you an execution advantage.

### Step 5: Reverse-engineer to find the actual website

Acquire.com doesn't list the website name. Adrian's tricks:

- **Google parts of the listing's title or H1** — they often match the actual site.
- Scroll the listing for **mentions of competitors** → Google "[competitor] alternative" or "[competitor] alternatives" — the source SaaS often appears in these comparison articles.

### Step 6: Reverse-engineer how they acquired customers

**The most important step.** Building the product is easy; getting customers is hard.

- Read everything on the site.
- Look up the founder on Twitter, LinkedIn.
- Search for podcasts, YouTube videos, blog posts about the product.
- Find any signal about how they grew — SEO, cold outreach, communities, partnerships.

For Adrian's target: SEO-only. **Adrian decided his variant would lean on Twitter presence + direct outreach** (different mechanism for the same customer acquisition outcome).

### Step 7: Build the damn thing

Adrian's variant: ~2 weeks of work because he already had scrapers built from prior years. Node.js + Render.com + a Notion doc for docs + basic website.

### Step 8: Don't copy word-for-word

> *"Don't copy everything literally exactly. You just want to copy the concept, the idea."*

The same Pat Walls rule that applies across [[App Cloning Playbook]]: **don't copy the niche** (don't steal customers) and don't copy text verbatim (legal + originality reasons). Copy the model, build your own brand voice.

### Step 9: Daily focus

> *"Do something every single day to promote or improve the product. You know that this idea is making money. So now you just have to execute. Do something every single day to build the product or market it and I guarantee you will make money."*

The validation comes free with cloning. The execution is the moat.

## Customer acquisition for Scrape Creators

Adrian deviated from the source SaaS's SEO-only path:

### Channel 1: Twitter content presence

- Adrian had built a Twitter audience over years of scraping content + product builds.
- **First customer came accidentally** — Adrian scraped a company's site for content; the **CTO commented on the post** + reached out to use the API.

### Channel 2: Launch-comment outreach

- When someone has a launch video that touches scraping social media, Adrian comments: *"Hey, I'll give you 10K free credits if you try my API."*
- High intent + cheap CAC.

### The B2B "few customers, high revenue" advantage

> *"A scraping API doesn't have to have a lot of customers to have a decent MRR. I have maybe like 12 customers who pay for the majority of that MRR."*

API/B2B businesses can support high MRR off small customer counts. Different unit economics from consumer subscription — 12 enterprise-style customers paying $1K+/month each beats 1,000 consumers paying $20/month.

## Build stack

- **Backend:** Node.js + JavaScript + `impit` package (developed by Apify) for HTTP requests.
- **Proxies:** 4 main providers — **Evomi Core Residential** (cheapest residential), **DoWebshare**, **Massive**.
- **Hosting:** Render.com (Node.js) + AWS Lambda (subscripts).
- **AI coding:** Cursor ($20/month).
- **Database:** Supabase.
- **Frontend:** Astro + React.
- **Margins:** ~80%. Proxies ~$1.5K/month + Filipino monitoring dev ~$500/month + servers ~$400/month.

## Closing advice

> *"Stop bouncing around ideas and just pick one thing. Do it every single day. Focus on it every single day and you'll make it. Stop getting distracted because that's exactly what happened to me."*

The 3 years of freelancing + courses + failed products before Scrape Creators were all moments of getting distracted. The unlock was **picking one thing and committing**.

## Cross-source connections

- **5th sub-variant for [[App Cloning Playbook]]** — Adrian's *"clone from an acquisition-marketplace listing"* mechanism is novel. Existing variants: 1:1 clone + niche-switch (David), clone UI/UX + improve engine (Julian), copy onboarding (Ethan/George/Max/Hassam), inspired-by-but-different (Maddox). Adrian adds: **find pre-validated businesses publicly listed for sale**.
- **Reinforces "validated but better" / anti-novelty thesis** — Adrian's *"you don't have to come up with a good idea — copy a working one"* is the cleanest statement of this thesis on the channel (already 7+ sources).
- **Reinforces "Twitter as customer-acquisition channel"** alongside Rob Hallum, Lewis Pereira, Dominico, Sweeney brothers — Adrian's first customer came directly from his Twitter scraping content.
- **B2B API model** as a viable monetization shape distinct from consumer subscription — adjacent to Mickey's [[Google Search Stack]] and Joseph's [[First 100 SaaS Customers Playbook]] which target B2B SaaS audiences but not API-specifically.

## Sources

- [I Found a Business for Sale and Rebuilt It Into $20K/Month — Adrian, Scrape Creators](../../raw/transcripts/2025-10-19_i-found-a-business-for-sale-and-rebuilt-it-into-20k-month_4BsxnGRbF4k.md)

## Related

- [[Starter Story]] — channel
- [[App Cloning Playbook]] — primary case study (Acquire-listing variant)
- [[Build-to-Flip Playbook]] — adjacent (Adrian found, Lots flips on the same marketplace)
- [[Indie App Founders]] — synthesis
