---
title: How I built a $30K/month mobile app
channel: Starter Story
upload_date: 2025-10-23
founder: John Makavoy
product: Mumigo
url: https://www.youtube.com/watch?v=T5zMsTw8GWQ
---

# How I Built a 30K Month Mobile App

*John Makavoy — solo Scottish founder of **Mumigo, a bus + train tracking app for 160+ cities**. **5.2M total downloads, 400K MAU, 75K ratings, $30K MRR**. Built solo since 2017 with no prior developer experience (graphic-design background). **The standout: pure ASO (App Store Optimization) drove all 5M+ downloads at $0 marketing spend.** Three-step ASO playbook + reverse-trial paywall unlock (0.5% → 8% conversion = 16× lift). The most explicit ASO-as-distribution case study on the channel.*

## Snapshot

- **Founder:** John Makavoy. Scotland. Graphic-design background → self-taught development through curiosity (JavaScript → backend → databases).
- **Product:** Mumigo. Live bus + train tracking app covering **160+ cities worldwide**. Real-time map view + departure times + ML-powered trip alerts for delays/missed connections.
- **Trajectory:** Built in 2017 → **5.2M total downloads, 400K MAU, 75K ratings**.
- **Monetization journey:** Banner ads → ~$8K/month → pandemic killed ad revenue → pivoted to subscriptions in Aug 2020 → 0.5% conversion initially → **A/B test paywalls for 2-3 months in 2021 → 8% conversion = 16× lift → $30K MRR**.
- **Costs:** $2.5K/month for 20 dedicated servers + $1K/month for third-party APIs (mapping) + $90/month Cloudflare + ChatGPT $20.

## Origin: graphic designer → self-taught → solo

> *"I started my career in graphic design and as I started my career more and more I was just curious about development — JavaScript, backend systems, databases. It's just this curiosity about being able to make something out of nothing."*

The idea came from John's own pain working at a bus company in Edinburgh:

> *"Uber had just come out. It was such a thrill to be able to see a taxi coming along a map towards you. I wanted to have the same experience waiting for a bus. I wanted something that would allow me to finish having my coffee in the morning without having to stand at a bus stop for 10-20 minutes in the rain."*

**Solve a personal problem you actually have.** The same origin shape as 5+ other founders on this channel (Ethan/wrestling, Steve/post-100lb-weight-loss, Bo/tax-expat, Mat/Christian-faith-pivot, Pri/wellness).

The build journey:

1. **Designs in Illustrator** first.
2. **Xamarin (C#.NET)** for the first few versions (came from John's web background).
3. **Rebuild in native Swift (iOS) + Flutter** when those became viable. Took 2-3 months.

## The ASO playbook (the $0-marketing-spend distribution wedge)

This is John's most extractable contribution. **5M+ downloads, zero marketing spend, pure ASO.**

### Step 1: Location-specific keywords + local terminology

> *"In New York, you've got the MTA subway. In Chicago, you have the CTA L train. Once I started adding these kinds of keywords, downloads increased substantially."*

For each city:

- Add city + transit-type combinations to your app's **title, subtitle, and keyword list**.
- Use **local terminology**, not generic ("MTA Subway" not "subway").
- **Update screenshots to be location-specific** — each localization has its own set so users feel "this app is for where I am right now."

### The localization keyword multiplier

> *"If you were to add keywords to Mexican Spanish, those same keywords would be indexed for the US App Store and have the same weight as the native US English localization."*

By adding **multiple localizations of the same keyword set**, John effectively multiplied his keyword footprint. Mexican Spanish + US English = 2× keyword density for the US App Store.

### Step 2: Find more keywords via Apple Search Ads + autocomplete

Two methods:

- **Apple Search Ads** — start testing a few keywords at a time to see which convert.
- **App Store autocomplete** — type the first few characters of a relevant term. Apple shows you what users actually search for.

> *"Most people, when they start typing, will see the list appear and tap on the first or second entry. By looking at those lists, I was able to determine the most high-impact keywords."*

The crucial nuance: **high-impact niche keywords don't have huge popularity** (they're specific). That makes them rankable — you can break into the top 5 for these keywords much faster than competing for generic terms.

### Step 3: Ratings asks at "golden moments"

> *"If an app wants to get to number one, it needs ratings coming in all the time. You need to have golden moments where you can ask for a rating."*

The golden moment definition:

- A point in the app where the user has just received clear value.
- Example: the user just tapped on a bus stop and sees a live tracking dot moving on the map — the "magic moment" of the app.
- **That's when you ask for a rating** — users are most likely to respond positively.

Ratings flywheel:

- More ratings → higher organic rank for your keywords.
- Higher rank → more downloads.
- More downloads → more golden moments → more rating prompts → more ratings.

## The reverse-trial paywall (the 16× conversion unlock)

John's 2021 pivot from $8K/month to $30K/month came from one specific paywall variant.

### Standard paywall (0.5% conversion)

- 3 pricing options on first launch — 7-day free trial for yearly plan, weekly plan, lifetime plan.
- Most users tapped close and never came back.

### Reverse-trial paywall (8% conversion)

- Same 3 options.
- **If user taps close, the app starts a reverse trial automatically** — *"Enjoy a week of pro on us."*
- All pro features unlock for 7 days **without payment or commitment**.
- After 7 days, the user has experienced the value → much higher conversion at the natural expiry.

**0.5% → 8% = 16× conversion lift.** Same product, same audience, different paywall flow.

> *"Just by optimizing the onboarding and paywall, and suddenly growth skyrocketed, going from around $8K a month to over $30,000."*

## Build stack

- **Backend:** Laravel (PHP) + Cloudflare geographic load balancer ($90/month).
- **Mobile:** Native Swift (iOS) + Flutter for cross-platform (the map/sliding-panel UI specifically suited Flutter).
- **Design:** Adobe Creative Suite (graphic-design background).
- **Animations:** Lottie (via After Effects export).
- **Analytics:** Mixpanel ("event-based analytics was the unlock").
- **ASO research:** AppFigures.
- **Subscriptions:** RevenueCat.
- **AI:** ChatGPT ($20/month).
- **Costs:** 20 dedicated servers (~$2.5K/month) + mapping APIs (~$1K/month) + Cloudflare ($90/month) = ~$3.6K/month operations.

## Closing advice

> *"Two things. Number one: solve a problem that you have. When you're working nights and weekends, you're hitting walls all the time. Solving your own problem is the best way to get past that block each time."*

> *"For the first couple of years, I was relying on vanity metrics — monthly active users. That wasn't moving the needle. It was only when I moved to event-based analytics — being able to set up A/B tests for different paywalls — that growth really happened. Trust the data."*

## Cross-source connections

- **ASO Playbook is novel on this channel** — Max ([[I Make 10K Month From 28 Apps]]) used Astro for ASO keyword research as part of his portfolio velocity playbook, but John's variant is much more developed (localization multiplier + autocomplete-driven keyword discovery + golden-moment ratings). Worth its own concept page.
- **Reverse-trial paywall** is a novel paywall variant. Adjacent to Mat's onboarding-length-as-conversion-lever ([[I Built a 20K Month Mobile App in 6 Months]]) and Connor's "design onboarding before product" thesis ([[I Vibe Coded a 20K Month Mobile App in 14 Days]]) — all three operate on the conversion-flow lever.
- **Solo-self-taught-graphic-designer-to-millions-of-users** origin reinforces the broader "domain-expertise → product" thesis with a twist: John's "domain" was Edinburgh bus passenger workflow, not a tech vertical.
- **Pandemic-as-disruption** origin (banner ads disappeared) → pivot to subscriptions is adjacent to Jackie's "AI-Overviews killed my content sites" pivot ([[I Make 250K a Month From 13 Businesses]]).

## Sources

- [How I built a $30K/month mobile app — John Makavoy, Mumigo](../../raw/transcripts/2025-10-23_how-i-built-a-30k-month-mobile-app_T5zMsTw8GWQ.md)

## Related

- [[Starter Story]] — channel
- [[ASO Playbook]] — primary case study
- [[Indie App Founders]] — synthesis
