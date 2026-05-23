# How This App Makes 35K a Month

*Starter Story interview with Flo — German solo developer of Money AI, an AI-powered expense-tracking app. Spent 1.5 years stuck at $300 MRR; one influencer partnership took him to $35K MRR in a year. The headline insight: the influencer-for-equity model.*

## Overview

Flo built Money AI, a minimalist expense tracker with frictionless AI input (voice — "coffee at Starbucks, 50 bucks" — and Apple Pay shortcut automation). Launched 3 years ago. Solo developer with day job until early this year, when the influencer partnership kicked in enough that he quit to go full-time.

The defining story is the inversion: building was the easy part; **distribution was the bottleneck for 1.5 years**, and a single right partnership flipped the entire trajectory.

## Monetization

- **$35K MRR** at time of interview. Up from **$300 MRR** 12 months earlier — ~10,000% growth in a year.
- **Subscription-only, hard paywall with 7-day free trial.** A/B tested vs. "premium from start" with no free trial — hard paywall + trial converted significantly better.
- **Tiers:** monthly and yearly subscriptions. Quarterly available only on website (not in-app to dodge App Store fees on that tier).

## Build stack & tools

A native iOS solo-dev stack:

- **Xcode** — free; native iOS development.
- **Cloud Code (Claude Code) Max plan** — $100/mo. Heavily used.
- **RevenueCat** — $400/mo. Used for revenue tracking and (critically) **A/B testing the paywall**.
- **Appwrite** — backend + auth + database. ~$25/mo combined with AI request infrastructure.
- **OpenAI + Anthropic** — split by task. OpenAI for "easier tasks," Anthropic for "deeper analysis." Combined ~$200/mo at this MRR scale.
- **Helm** — lifetime $175. Replaces App Store Connect for less hassle.
- **Figma** — free plan, design.

Total monthly tooling spend: ~$750-800. Reasonable for $35K MRR.

## Marketing channels

**One single influencer partnership** — that's the whole channel.

Specifically: a Colombian creator who reached out to Flo first (found his app socials inside the app). After negotiation, they settled on **profit-sharing + fixed monthly retainer** (was originally revenue-sharing, but that didn't scale — profit-based aligns incentives better as costs grew). Three high-quality story-driven videos per month.

**Why this works** (vs. the typical 50-influencer scattershot approach):

- Skin in the game — the creator is invested in the app's success, comes up with video ideas, replies to user comments.
- Quality over quantity — three story-driven videos per month, not 30 brain-rot clips. Lower view counts on average but higher conversion.
- Trust transfer — audience already trusts the creator; product recommendation feels organic.

This is qualitatively different from the typical "influencer marketing" pattern. Worth its own concept page (proposed: `[[Influencer-for-Equity]]`).

## Marketing tools

Sensor Tower mentioned as a research tool (look up revenue in your niche to credibly pitch potential partners on the size of opportunity).

## Growth tactics — Flo's influencer-partnership playbook

If a technical founder wanted to find their own equity influencer partnership, Flo's step-by-step:

1. **Find aligned partners.** Match the influencer's lifestyle, tone, and audience to your product. Flo wanted: charisma, audience engagement (reads comments), and a tech-and-lifestyle hybrid (not pure tech-spec influencer — story-driven matters).
2. **Warm up the relationship.** Follow them genuinely for a while, comment on videos. They notice recurring engagement. (Don't fake months of history if you're moving faster — be upfront.)
3. **Specific outreach.** Reference a specific video, a joke, a moment. Generic "love your content, let's collaborate" gets ignored. Personalized signals you actually watched.
4. **Connect dots to your product.** Show the alignment. Not transactional ("I want to pay you, make this") but mutually fitting ("your audience values aesthetics + nice tech; my product has both").
5. **Acknowledge their value and signal willingness to pay early.** Critical step — most outreach doesn't lead with this. Show you understand their reach is worth real money. Bonus: cite Sensor Tower data on what similar apps make so they see the partnership ceiling.

Bonus tactics:
- **Brief outreach.** Influencers get hundreds of emails/week. Don't write paragraphs.
- **Personalized video DM** — mention the creator's name and a specific piece of their content. Most won't do this, so it stands out.
- **Add your social handles to your app profile** so creators who discover your app can find you directly. Future-proofs inbound.
- **Target non-US markets.** Latin America (Flo's Colombian partner), France, South America have massive untapped App Store audiences. Cheaper creator deals, big audiences, less competition.

## Growth trajectory specifics

First influencer video: 10x'd MRR within a week ($300 → $3K). Then $7.8K within a month. Continued growth across more videos: $13K → ~$25K (after a WWDC-invitation-themed story video that hit 1.7M views) → $35K (latest feature-launch video).

A second growth lever Flo wishes he'd started sooner: **Meta Ads using the influencer's videos as creative.** He just started this and is seeing strong results — the influencer's video work doubles as paid-ad assets.

## Origin story

- Wanted to do something creative; ended up studying computer science.
- Taught himself iOS coding; became a mobile UX lead.
- Built side projects continually — none worked until Money AI.
- Built Money AI for himself first — tired of cumbersome existing expense trackers.
- Combined his frustration with the early-2023 AI moment (voice input + smart parsing finally feasible).
- Shipped in 1-2 months — explicitly to avoid the 2-year-build mistake of a previous attempt.
- Stayed solo for 3 years; quit job early 2026 when MRR justified it.

## Failed pivots before traction

- **A previous 2-year-build app** that he launched and "no one cared about." This shaped his approach to Money AI: ship fast, iterate continuously.
- **1.5 years stuck at $300 MRR** — not a pivot, but a long flat stretch. The lesson: "the only thing wrong with your app was that nobody was seeing it." Distribution gap, not product-market-fit gap.

## Lessons / what they'd do differently

- *"Start with Meta Ads sooner."* Flo was intimidated by paid ads — figured he'd waste money. In retrospect, once he had quality influencer creative, plugging it into Meta Ads was a force-multiplier. "Could have made a lot more money if we got on that train sooner."
- **Distribution is the bottleneck, not the product** — and the right *one* partnership beats the wrong 50.
- **Build aligned incentive structures** (profit share, not flat fee) when you find a partner who matters. Their incentive to optimize the campaign over time is worth more than the marginal margin you give up.

## Citation

- [transcript](../raw/transcripts/2026-04-05_how-this-app-makes-35k-month_rGLXc1GmsaI.md)
- Video: [Starter Story on YouTube](https://www.youtube.com/watch?v=rGLXc1GmsaI) (uploaded 2026-04-05)

## Related

- [[Indie App Founders]] — primary synthesis feed.
- [[Starter Story]] — the channel.
- *Candidate new concept page:* `[[Influencer-for-Equity]]` — the partnership model Flo articulated.
