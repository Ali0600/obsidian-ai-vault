---
title: "How We Built It: $30K/month Mobile App"
channel: Starter Story
upload_date: 2025-11-18
founders: Eyal and Yali
product: Prop GPT
url: https://www.youtube.com/watch?v=rCV-TVCnF6Q
---

# How We Built It 30K Month Mobile App

*Eyal + Yali — Prop GPT, an AI sports-betting analytics platform using machine-learning models. Two college students. **Stuck at $1-2K MRR for months despite great distribution + high download volume**. The diagnosis: **the product itself was bad** — high trial conversion but no one stayed after trial. **Took 4 months to completely rebuild from scratch, zero marketing during that time, then re-launched and hit $30K MRR in 10 weeks**. 40K+ downloads, 3K+ paying, 48% trial-to-paid (post-rebuild). The inverse of the channel's usual "distribution is the bottleneck" thesis — when distribution works but conversion doesn't, the product is the problem.*

## Snapshot

- **Product:** Prop GPT. AI sports-betting analytics that uses an ML algorithm to identify the highest-hit-rate picks. Daily pre-analyzed bets + user-can-input-own-picks.
- **Founders:** Eyal + Yali. College students.
- **Pricing:** Mobile subscription. $3.30 ARPU per download (post-rebuild).
- **Trajectory:** Launched mid-2024. Stuck at $1-2K MRR. **4-month silent rebuild → April 15, 2025 launch at $1.7K MRR → +10 weeks = $30K MRR ($40K peak)**. 40K+ downloads, 3K+ paying.
- **Conversion (post-rebuild):** 48% download-to-trial. 50%+ trial-to-paid. Massive improvement from pre-rebuild's ~13% trial-to-paid.
- **Margins:** ~50% (after $10K/mo on marketing).

## The "great distribution, bad product" inversion

Most founders on this channel describe the opposite problem: they built a great product but couldn't reach customers. Eyal + Yali's story is the inverse:

- Eyal had prior experience working with successful app founders + caught the **early influencer-marketing wave**.
- $1-3K/mo in influencer-marketing spend → **20 downloads/day** consistently.
- High **download-to-free-trial** conversion (~45%).
- BUT only ~13% trial-to-paid → **stuck at $1-2K MRR**.

Their diagnosis (Yali's words):

> *"Everybody wanted what we were selling, but the product was [shit]."*

> *"What our customers actually wanted was just to be given the right answers to the test, and not necessarily go through the sports books and input their bets and check for themselves if it was a good bet or not."*

The trial-to-paid gap was the signal: people understood the value, but the actual experience didn't deliver it.

## The 4-month silent rebuild

- **Shut down ALL marketing** for 4 months.
- **Just engineering + design work** based on what users actually wanted (give them the picks directly, don't make them input their own bets).
- Relaunched April 15, 2025 at $1.7K MRR / $15/day.
- Month after relaunch: went all-in on marketing again for NBA playoffs. **Trial-to-paid jumped to over 50%.**
- 2.5 months later: peak of **$40K MRR + 2,000 downloads in a single day**.

## The diagnostic playbook (how to spot if it's your product)

Yali + Eyal's framework for diagnosing whether you have a product problem vs. distribution problem:

### Step 1: Be humble about your product

> *"If your product is [shit], it's not going to work. Like nobody will buy it."*

Most founders default to assuming distribution is the issue. Start by assuming the product might be the issue first.

### Step 2: Listen to the data

Two specific numbers to watch:

- **Download-to-trial conversion** — if high, the marketing message is working.
- **Trial-to-paid conversion** — if *low* while download-to-trial is high, the product fails to deliver on the marketing promise.

Eyal + Yali's pre-rebuild numbers: 45% to trial, 13% trial-to-paid. Classic product-experience-gap signal.

### Step 3: Obsess over analytics

- Track every screen the user hits during onboarding.
- Identify drop-offs.
- Track feature clicks to find your app's actual most-compelling value proposition.
- Use that data to inform marketing copy.

> *"Any way that you can see what your customer is actually doing is a massive advantage."*

### Step 4: Once the product is right, scale via influencer marketing

> *"The smartest way to grow today is through influencer marketing. Their followers engage deeply and convert faster when they see someone they admire using your product."*

The 70th video they ever made hit 600K views, raising their ARR from $8K to $38K in 3 days.

## Build stack

- **Mobile:** React Native.
- **Languages:** TypeScript (app) + Python (ML algorithms + data fetching automation).
- **Database:** Neon (~$10/mo).
- **Paywall:** Superwall (~20¢/conversion).
- **Subscriptions:** RevenueCat (1%).
- **Data APIs:** ~$100/mo for real-time sports data.
- **LLM compute:** ~$20/mo.
- **Marketing:** ~$10K/mo.
- **Margins:** ~50%.

## Closing advice

> *"Have a co-founder who you will be able to lean on, and that will be able to lean on you when things get hard."*

> *"Be honest with yourself and scientific about whether what you're working on has enough demand. If you prove it to yourself that it's worth the time investment of struggling, it will be an order of magnitude easier to prove it to others — to both investors and future team members."*

## Cross-source connections

- **Inverse of Flo's "Distribution is the bottleneck, not the product"** thesis ([[How This App Makes 35K a Month]]). Both can be true at different times — the diagnostic is the trial-to-paid gap.
- **Adjacent to Mat's onboarding-length-as-conversion-lever** ([[I Built a 20K Month Mobile App in 6 Months]]) — both Mat and Eyal+Yali show that **conversion lifts come from product/onboarding work, not from spending more on ads**.
- **Adjacent to Mike's "build something humble before scaling"** ([[I Built 3 SaaS Apps to 200K MRR Here's My Exact Playbook]]).
- **Co-founder-as-leverage** thesis (Anton, Loic, Hassam, Sweeney brothers, now Eyal+Yali): partnership multiplies through hard pivots.

## Sources

- [How We Built It: $30K/month Mobile App — Eyal + Yali, Prop GPT](../../raw/transcripts/2025-11-18_how-we-built-it-30k-month-mobile-app_rCV-TVCnF6Q.md)

## Related

- [[Starter Story]] — channel
- [[Indie App Founders]] — synthesis
