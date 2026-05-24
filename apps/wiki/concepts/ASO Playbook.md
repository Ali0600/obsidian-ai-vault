*John Makavoy's 3-step App Store Optimization playbook — the $0-marketing-spend distribution wedge that drove **5.2M+ downloads, 400K MAU, and $30K MRR** for Mumigo (a solo-built bus/train tracking app for 160+ cities). Three mechanics: **location-specific keywords + local terminology multipliers** (NYC MTA, Chicago CTA-L), **localization-as-keyword-multiplier** (Mexican Spanish keywords index for the US App Store), and **golden-moment ratings asks** (request reviews at the user's clearest value moment). Plus John's **reverse-trial paywall variant** that lifted conversion 0.5% → 8% (16× lift). The most explicit ASO-as-primary-distribution case study on the channel.*

# ASO Playbook

ASO (App Store Optimization) is often dismissed as "obvious" — add keywords, get downloads. John Makavoy's Mumigo proves the opposite: **executed deeply, ASO is a $0-CPI moat that scales to millions of downloads**. Most founders skip the depth. This playbook documents the depth.

## When this works

- **Apps in categories with high search volume + low search competition for specific niche queries.** Mumigo's "Chicago bus tracker" type queries had moderate volume + low competition.
- **Apps where users actively search for solutions** rather than discovering via virality. Utility apps (transit, calculator, productivity, niche tools) — yes. Social/entertainment apps — less so.
- **Apps that can produce real value within seconds of first launch.** ASO drives organic discovery from people with active intent — they expect immediate value.
- **Solo or small-team founders without paid-ad budgets.** ASO is the cheapest customer acquisition path that exists.

It does *not* work for:

- Apps in highly competitive consumer categories (fitness, dating, social) where top keywords are dominated by paid acquisition.
- Apps with poor retention or low ratings — ASO compounds review-driven ranking; you need a sticky product.
- Apps that fundamentally need to be "discovered" via virality rather than searched for.

## The 3-step ASO playbook

### Step 1: Location-specific keywords + local terminology

The first move — and the one most founders execute superficially.

#### Naive ASO (most apps)

Add generic keywords: "subway tracker," "bus app," "transit map." Compete with everyone for the obvious terms. Get nowhere.

#### Deep ASO (John's variant)

> *"In New York, you've got the MTA subway. In Chicago, you have the CTA L train. Once I started adding these kinds of keywords, downloads increased substantially."*

For each city / market / use-case:

- Add **location-specific keyword combinations** to title + subtitle + keyword list.
- Use **local terminology, not generic** ("MTA Subway" not "subway," "CTA L" not "Chicago train").
- **Update screenshots to be location-specific** — each localization has its own set so users see "this app works for where I am right now."

The mechanism: **users searching for "MTA subway tracker" have higher intent than users searching for "subway app"** — they're committed to a specific solution. Lower competition + higher intent = faster conversion + higher rank.

### Step 1.5: The localization keyword multiplier

A specific Apple App Store mechanic most founders don't know:

> *"If you were to add keywords to Mexican Spanish, those same keywords would be indexed for the US App Store and have the same weight as the native US English localization."*

This is **free keyword density**. By adding the **same keywords in multiple localizations**, you effectively **multiply your keyword footprint** for each store.

For each market:

- Add the local-language version of the app + keywords.
- Even if your app isn't translated, **the metadata localization works**.
- Mexican Spanish + US English = 2× US App Store keyword density.

This is a **stackable multiplier** — most founders add one localization (their native language) and stop. John adds multiple to multiply.

### Step 2: Find more keywords via Apple Search Ads + autocomplete

Once you have your initial keyword set, scale via two specific methods:

#### Method A: Apple Search Ads

- Start with a few keywords.
- Spend a small budget to test which ones convert.
- The data tells you which keywords have actual buying intent (vs. just search volume).

#### Method B: App Store autocomplete

- Type the first few characters of a relevant term.
- Apple shows you what users actually search for.
- **Users tap on the first or second autocomplete suggestion** — those are the high-impact terms.

> *"By looking at those lists, I was able to determine what are the most high-impact keywords people are searching for. And the best thing about this is because they are very specific, they don't have a huge popularity. So by targeting those keywords specifically in the right place at the right time, you can quite easily get into the top five for a keyword."*

The crucial nuance: **high-impact niche keywords don't have huge popularity volume.** That's a feature, not a bug — it means you can break into the top 5 for those keywords much faster than competing for generic terms with millions of searches.

### Step 3: Golden-moment ratings asks

> *"If an app wants to get to number one, it needs ratings coming in all the time. You need to have golden moments where you can ask for a rating."*

**The golden moment defined:** the specific point in the app flow where the user has just experienced clear value.

For Mumigo: when the user taps on a bus stop and sees the bus moving live on the map → the "magic moment" of the app.

**That's when you ask for the rating.** Not on first launch (the user has no opinion). Not when they cancel (they're frustrated). At the moment of value-delivery.

The flywheel:

```
More 5-star ratings → higher organic rank for your keywords
→ more downloads from search
→ more golden moments → more rating prompts → more ratings
```

ASO + ratings compound together. They're not independent — they multiply.

## The reverse-trial paywall (the 16× conversion lift)

A specific paywall variant that's distinct from but complementary to ASO. John used this to take Mumigo from $8K/month to $30K/month.

### Standard paywall (0.5% conversion)

- 3 pricing options on first launch — 7-day free trial for yearly plan, weekly plan, lifetime plan.
- Most users tap close and never come back.

### Reverse-trial paywall (8% conversion = 16× lift)

- Same 3 options on first launch.
- **If user taps close, the app starts a reverse trial automatically** — *"Enjoy a week of pro on us."*
- All pro features unlock for 7 days **without payment or commitment**.
- After 7 days, the user has experienced the value → much higher conversion at the natural expiry.

The mechanism: **the user who taps close is signaling "I'm not ready to pay yet."** Forcing them to pay never converts. Giving them 7 days of value first, then asking, converts at 16× the rate.

This is adjacent to onboarding-length-as-conversion-lever from Mat ([[I Built a 20K Month Mobile App in 6 Months]]) and Connor's "design the onboarding before the product" thesis ([[I Vibe Coded a 20K Month Mobile App in 14 Days]]).

## "Event-based analytics > vanity metrics"

John's broader lesson — adjacent to but powering the ASO + paywall mechanics:

> *"For the first couple of years, I was relying on vanity metrics — monthly active users. That wasn't moving the needle. It was only when I moved to event-based analytics that growth really happened. Being able to set up A/B tests for different paywalls to see which one is more effective by trusting the data."*

Use **Mixpanel or PostHog** for event-based tracking. A/B test:

- Onboarding flows.
- Paywall presentations.
- Pricing tier orders.
- Ratings-ask timing.

The 16× paywall conversion lift came from **A/B testing ~10 paywall variants over 2-3 months**. Without event-based analytics + A/B testing, the lift wouldn't exist.

## Anti-patterns

- **Adding generic keywords and stopping.** Mumigo would never have scaled if "subway tracker" was the keyword set. The depth is location + terminology + localization.
- **Skipping localization.** Free keyword density left on the table.
- **Asking for ratings on first launch / random moments.** Conversion is much worse than at the golden moment.
- **Using a static paywall forever.** A/B test paywalls. The 16× lift came from testing 10+ variants.
- **Treating ASO as a single setup task.** Continuously add new keywords as you expand markets / localize / find new autocomplete patterns.

## Cross-source connections

- **Adjacent to Max's ASO research** ([[I Make 10K Month From 28 Apps]]) — Max used Astro for ASO keyword research as part of his 28-apps-in-8-months portfolio velocity. John's variant is much deeper (localization multiplier + autocomplete + golden moments + reverse-trial paywall).
- **Reinforces "Onboarding-length-as-conversion-lever"** — Mat ([[I Built a 20K Month Mobile App in 6 Months]]) + John's reverse-trial paywall + Connor's "design onboarding before product" ([[I Vibe Coded a 20K Month Mobile App in 14 Days]]) all operate on the conversion-flow lever rather than the acquisition-spend lever.
- **Reinforces "solve a problem you have"** origin pattern — John built Mumigo because he hated waiting for Edinburgh buses in the rain. Same shape as Ethan/wrestling, Steve/post-100lb, Bo/tax-expat, Mat/Christian-pivot, Pri/wellness.
- **"$0 marketing spend, millions of users"** is adjacent to [[Free Tools Marketing Playbook]] (Bhanu) — both leverage organic search as the entire distribution wedge. Bhanu's mechanism is Google web SEO; John's is Apple App Store ASO.

## Closing principle

> *"Two things. Number one: solve a problem that you have. When you're working nights and weekends, you're hitting walls all the time — solving your own problem is the best way to get past that block. Secondly: rely on event-based analytics, not vanity metrics. Trust the data."*

## Sources

- [[How I Built a 30K Month Mobile App]] — John Makavoy / Mumigo: the full 3-step ASO playbook + localization multiplier + golden-moment ratings + reverse-trial paywall case study.

## Related

- [[Free Tools Marketing Playbook]] — sibling $0-CAC organic-search wedge (Google web SEO variant)
- [[Mobile UGC Spark Ads Playbook]] — alternative paid-ads progression
- [[Indie App Founders]] — synthesis
