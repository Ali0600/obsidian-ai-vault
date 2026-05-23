---
title: I vibe coded a $12K/month mobile app (Stoppr Breakdown)
channel: Starter Story
upload_date: 2025-10-30
founder: David Adias
product: Stoppr
url: https://www.youtube.com/watch?v=orYTlk_BhW8
---

# I Vibe Coded a 12K Month Mobile App Stoppr Breakdown

*David Adias — Stoppr, a mobile app for women to stop sugar cravings. France-based, ex-quant-trader (8 years). **Vibe-coded a near-1:1 clone of the US app "Quitter"** ($200K/month, Gen-Z-founder team) → switched the niche (alcohol/general → sugar) + the geography (US → France) + the audience (mixed → Gen Z women specifically). 5 months: $0 → $12K MRR. 60K downloads, 900 paying. 35% margins. **Built MVP in 2.5 weeks via Cursor + screenshot-import-via-Figma**; first month of revenue was $5K. Founder inspiration: Pieter Levels, Tibo (Outrank), Jack (PostBridge). The most explicit "clone-with-niche-switch" playbook on the channel.*

## Snapshot

- **Product:** Stoppr. Mobile app for women (mostly Gen Z, 13-25) to stop sugar cravings.
- **Founder:** David Adias. France-based. Ex-quant trader (8 years helping traders pick stocks). No prior developer background — fully vibe-coded.
- **Origin inspiration:** A YouTube podcast with **3 teenage founders of "Quitter"** — apparently making $200K/month after 3 months. *"I was envious, I was jealous, and that's what got me started."*
- **Pricing:** Monthly + weekly + yearly (with trial) subscription.
- **Trajectory:** 5 months in. **60K downloads, 900 paying customers, $12K MRR, 35% margins**. First month of revenue: $5K.
- **Distribution:** French influencers (no competition in France for sugar-cravings apps).

## The "clone, switch niche + geography" thesis

David's strategy in the simplest possible terms:

> *"Fastest way to make some money right now is to do one-to-one copy of a very successful app. When I say one-to-one copy, I mean copy each screen, copy each word. I changed black to pink, I replaced [their content] with sugar, and then done."*

**The trick:** don't copy in the same niche (you'd be competing for the same customers). **Switch:**

- Niche (alcohol/general → sugar).
- Geography (US → France).
- Demographic (mixed → specifically Gen Z women).

This isn't "copy and improve" (like Mat/Prayer Lock or Julian/Gravl). It's **"copy, then translate to a different market."**

## The validation playbook (before cloning)

David doesn't clone blindly. His validation sequence:

### Step 1: Confirm the source app's revenue

- Use **Sensor Tower** to verify the source app is actually making the revenue it claims publicly. ($200K/month for Quitter in this case.)

### Step 2: Confirm the niche works in the target market

- **Google Trends:** keyword "stop sugar" → 5-year trend of consistent growth.
- **TikTok + Instagram research:** tons of women influencers posting about quitting sugar in France.
- Both signals = strong demand in target market.

### Step 3: Confirm specific niche differentiation

- Sugar > alcohol because: less existing supply in France + younger audience demographic that influencers can target directly.

Only after all three signals does David start the clone.

## The 4-step clone-with-niche-switch playbook

### Step 1: Find a successful app + verify revenue

- App Store top categories + adjacent app stores.
- Sensor Tower confirms revenue.
- Note specific niche + region the source app targets.

### Step 2: Validate the niche-switch on TikTok + Google Trends

- Keyword research → is the niche growing?
- TikTok content research → are creators talking about this?
- If both signal yes, proceed.

### Step 3: Screenshot every screen + import to Figma

- **Mobbin.com** or **screen.design.com** — download all screenshots of a target app in one click.
- Import to Figma via Figma plugin.
- ~80% of screens are near-perfect; minor edits where discrepancies exist.

### Step 4: Build via Cursor + Figma MCP

- Prompt Cursor: *"Please make the same screen with the same visual elements, same color, same image."*
- With Figma MCP (Cursor → Figma direct integration), build time dropped from 1 month to ~2 weeks for the MVP.
- Backend: Firebase if needed (auth + Google/Apple sign-in handled).

David's exact build: **2.5 weeks for full Quitter clone → 1 week for Apple approval → live**.

## Why "near 1:1" works

David's framing on copying:

> *"I did one exact copy of [Quitter's] onboarding because it was so good."*

This is the most-aggressive version of the **"standing on shoulders of giants UI copying"** pattern already documented across multiple founders. David takes it past inspiration into near-replication.

Pat Walls's caveat (and David agrees): **don't copy the niche.** Copy onboarding, copy flows, copy UI patterns. But shift niche/region/demographic so you're not stealing the source app's customers.

## Build stack

- **AI coding:** Cursor (Ultra plan, $20/mo).
- **Subscriptions:** RevenueCat.
- **Backend + auth:** Firebase.
- **Analytics:** Mixpanel (~$100/mo).
- **Influencer discovery:** **topyappers.com** (scrapes TikTok + Instagram + YouTube to find creators who worked with similar apps before).
- **Influencer outreach automation:** LinkedIn.ai (with emails from topyappers).
- **Paid ads (more recently):** Meta + TikTok Spark Ads (~$100/mo on Spark Ads to boost organic real-video performance).

## Founder influences

David explicitly cited:

- **Pieter Levels** (the OG of build-many-things-fast)
- **Tibo from Outrank** (same Tibo mentioned by Loic — SuperX co-founder, OS-products + Tweet Hunter background)
- **Jack from PostBridge** (referenced in earlier waves; new mention here)

These three are the canonical references in the indie-hacker ecosystem.

## Closing advice

> *"Fastest way to make some money right now is to do one-to-one copy of a very successful app. Change the colors, change the niche, change the demographic. Don't copy the niche — that would mean competing for the same customers."*

## Cross-source connections

- **Most explicit case of [[App Cloning Playbook]]** — David's variant (1:1 clone + niche/geography/demographic switch) is the cleanest articulation. Other variants: Julian/Gravl (clone UI + improve engine), Mat/Prayer Lock (copy mechanic + change category), Ethan + Max + George (copy onboarding + adjust).
- **Reinforces "validated but better" / anti-novelty thesis** — David doesn't innovate, he relocates. The validation comes from the source app's existing revenue.
- **Reinforces "target non-US markets"** — France (instead of US) gives David less competition. Now 4 sources for this pattern (Flo, Steve, Julian, David).
- **Adjacent to [[Mobile UGC Spark Ads Playbook]]** — David layers Spark Ads on his French influencer organic content, same mechanic as Mat.

## Sources

- [I vibe coded a $12K/month mobile app (Stoppr Breakdown) — David Adias](../../raw/transcripts/2025-10-30_i-vibe-coded-a-12k-month-mobile-app-stoppr-breakdown_orYTlk_BhW8.md)

## Related

- [[Starter Story]] — channel
- [[App Cloning Playbook]] — primary case study (1:1 clone + niche-switch variant)
- [[Mobile UGC Spark Ads Playbook]] — adjacent paid-amplification approach
- [[Indie App Founders]] — synthesis
