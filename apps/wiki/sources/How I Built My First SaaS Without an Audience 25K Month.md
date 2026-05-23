---
title: How I built my first SaaS without an audience ($25K/month)
channel: Starter Story
upload_date: 2026-01-04
founder: Hassam
product: Launch Fast
url: https://www.youtube.com/watch?v=FCGpgPZqmkY
---

# How I Built My First SaaS Without an Audience 25K Month

*Hassam — Launch Fast, an AI-powered Amazon product research tool for private-label sellers. Built in 48 hours with Cursor. Day 0 → $10K MRR @ 30 days → $17-18K @ 60 days → $21.8K @ 90 days. Distribution wedge: traded 50% equity to Legacy X (an Amazon coaching company with thousands of active sellers) in exchange for instant access to their customer base. **"50% of 20K MR is better than 100% of zero MR."***

## Snapshot

- **Product:** Launch Fast. AI Amazon product research — find, validate, source products in minutes instead of weeks of manual spreadsheet work.
- **Founder:** Hassam. Non-technical background. Corporate job + two Amazon private-label brands on the side. Discovered Cursor/AI tools via Twitter; built ~10-12 failed projects before Launch Fast.
- **Pricing:** $50/mo for Legacy X coaching customers; $1.99/mo (yearly normalized) for the general public. Plus Chrome extension with 330 active users.
- **Trajectory:** Day 0 = launched with Legacy X partnership. Day 30 = $10K MRR. Day 60 = $17-18K. Day 90 = $21.8K.
- **Equity terms:** Implied ~50/50 with Legacy X (Hassam didn't disclose exactly but framed it as "even at 50%, 50% of 20K is better than 50% of zero").

## Origin

Hassam had been running two Amazon private-label brands while working corporate. He needed product research tools and spent 20-30 hours per product idea manually copy-pasting data into Google Sheets. All existing tools "solved important problems on paper but didn't tackle the real bottlenecks."

The realization: he had **niche domain knowledge** (Amazon seller workflow) that most developers don't. Combined with Cursor making the build trivial, the unlock became "build a tool for *yourself* and monetize the knowledge."

## The distribution thesis

The standard founder dilemma: even with a great tool, no audience = no distribution = doesn't matter.

Hassam's pivot: **don't try to build an audience from scratch — find someone who already has the audience and partner with them.**

He remembered buying a coaching program 2 years prior — **Legacy X**, which had thousands of active Amazon sellers in its community. He reached out:

> *"Guys, I can build you a better product research tool than anything on the market. Give me 48 hours. If you like what you see, we can partner. No strings attached. You have nothing to lose."*

## The 48-hour build sprint

Hour-by-hour breakdown of how the MVP got built:

- **Hours 1-4:** Map Legacy X's existing systems + SOPs + workflows. Combine with Hassam's own private-label process to define the MVP feature set.
- **Hours 5-12:** Use Cursor to build core features. "Didn't have to be perfect — functional was enough."
- **Hours 13-20:** Testing, bug fixes, iteration.
- **Hours 21-30:** Polish UI for professionalism. *"Branding is everything"* — lesson from his Amazon background.
- **Hours 31-40:** Edge-case testing, fluent integration.
- **Hours 41-48:** Final polish + record demo video.

Hassam sent the demo video. Next day Legacy X called: *"Quit your job. We're doing this full-time."*

## Equity-for-distribution math

> *"Even though I traded equity for this instant distribution, I knew I was going to get instant validation, and I literally had a built-in customer base. Instead of sacrificing other resources that can be more valuable than equity — such as my time — I would trade that any day to get access to someone else's distribution."*

> *"50% of 20K MR is better than 100% of zero MR."*

The unspoken trade: Hassam gave up half his equity but skipped 1-2 years of audience-building grind and got immediate revenue + product-market validation.

## The 6-step distribution-partnership playbook

If starting over today, Hassam would:

### Step 1: Identify your domain knowledge

Write down **3-5 industries or domains** where you have deep knowledge and have personally solved problems.

### Step 2: Find validated markets

For each domain, look for niches where **successful SaaS already exists**. Tools: Sensor Tower, Ahrefs, Google Console.

*"You don't need a unique idea. You're just going to execute better in a proven market."*

### Step 3: Deep dive on user pain points

Where users hang out — Reddit, Facebook groups, Twitter, review sites. Identify: who is the user, what's their ultimate goal, what are the current defects in tools they're using.

### Step 4: Build the MVP

One feature with **highest ROI × easiest implementation**. Functional > perfect. Get it into users' hands fast.

### Step 5: Find a distribution partner (don't build an audience from scratch)

- Who already has access to your target customers? Coaching companies, communities, influencer groups.
- Send them the demo. Offer a partnership.
- *"50% of something is a lot better than 100% of nothing."*
- List **5 potential distribution partners**, reach out to 3 by week's end.

### Step 6: Ship daily on real feedback

After launch, commit to shipping at least one improvement every day for 30 days. Pattern-mine feature requests and bugs.

## Tech stack (the "anyone can use this" stack)

- **Code:** Cursor ($200 Max plan).
- **Hosting:** Vercel (deploys directly from Cursor via CLI — "no friction or configuration").
- **Database / auth / storage:** Supabase (with the Supabase MCP, integrates frictionlessly with Cursor).
- **Email:** Resend (transactional + onboarding).
- **Data scraping:** Apify (for niches that depend on data aggregation, like Amazon).
- **Language/framework:** TypeScript + Next.js (most modern, AI-friendly stack — Cursor works best here).

Total cost pre-revenue: ~$200/mo (just Cursor).

## Closing advice

*"Stop waiting, stop planning, just start building. Ship something this weekend, get it in front of at least 10 people, listen to their feedback, iterate, and ship again. If it doesn't work, repeat. The tools exist, the knowledge exists, the only thing stopping you from shipping is yourself."*

## Sources

- [How I built my first SaaS without an audience ($25K/month) — Hassam, Launch Fast](../../raw/transcripts/2026-01-04_how-i-built-my-first-saas-without-an-audience-25k-month_FCGpgPZqmkY.md)

## Related

- [[Starter Story]] — channel
- [[Distribution Partnership Playbook]] — primary case study
- [[Connector Strategy]] — adjacent (Ivan/Thomas use one-layer-above-ICP affiliates; Hassam trades equity instead)
- [[Indie App Founders]] — synthesis
