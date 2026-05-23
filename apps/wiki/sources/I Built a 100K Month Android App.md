# I Built a 100K Month Android App

*Starter Story interview with Steve — bootstrapper of Joinable, an AI calorie counter. ~$100K/month, ~$1M ARR. Contrarian thesis: **80% of revenue from Android**, because iOS CPMs are 4x higher while conversion is only 20% better. Includes a detailed Google Play Ads playbook.*

## Overview

Joinable is an all-in-one AI nutrition assistant — log meals by text or photo, tracks calories/macros, weight over time, gives insights. Built ~18 months ago, scaled from <$1K revenue to $100K+/month over 12 months. Bootstrapped with co-founder.

The defining frame is **Android-first**, against the "iOS is where the money is" conventional wisdom. The supporting infrastructure is a tightly disciplined Google Ads playbook.

## Monetization

- **$125K revenue in the last 28 days at time of interview; $80K MRR; ~$1M ARR.**
- **~30,000 active subscribers; 40,000 total** (some lapsed).
- **80% of users and 80% of revenue from Android; 20% from iOS.**
- **Two subscription tiers** (monthly + annual). Specifics not shown.
- **Total ad spend lifetime: ~$500K; revenue attributed to Google Ads: ~$500K.** Effectively 100% break-even ROAS. The model is *not* "ads as profit center" — it's "ads as growth-buy at break-even, profit comes from the long-tail of subscriber retention beyond first-year payback."

## Build stack & tools

Heavily Google ecosystem (since Google is the customer-acquisition channel):

- **Firebase + GA4** — backend + analytics.
- **BigQuery + GCP** — data warehouse + cloud infrastructure.
- **Google Play** — distribution.
- **Google Ads** — primary growth channel.
- **RevenueCat** — subscription management.
- **Cloud Code + Cloud Co-Work** — $100/mo. AI-assisted dev.
- **OpenAI premium** — $20/mo, general usage.
- **GitHub Copilot** — $39/mo.
- **Code Rabbit** — $30/mo, code review.
- **Fixer** — $30/mo, AI email support automation.
- **8n (n8n)** — $24/mo, operations automation.
- **AppFollow** — $180/mo, app store optimization (ASO) tracking.
- **Webflow** — $18/mo, landing page.

Total tooling: ~$450/mo. Modest for $80K MRR.

## Marketing channels

Almost exclusively **Google Ads** spread across Google's full digital real estate: display network, Google Search, YouTube, Discover, and most importantly Google Play search results (the "bread and butter").

Day-zero distribution: **Product Hunt launch** — got featured on front page, ~few-hundred installs, 2 converted to paid subscribers. That was the validation threshold to proceed.

## Marketing tools

- **AppFollow** for ASO research/tracking ($180/mo) — meaningful spend, signals ASO is treated as a primary growth lever alongside Google Ads.

## Growth tactics — the Google Play Ads playbook

A 6-step framework, surprisingly tactical:

### 1. Set up attribution and measurement

Track in-app events (install, paywall view, trial start, purchase + transaction value) and send all of this to Google Ads. The algorithm optimizes against these events; without proper measurement, you can't optimize.

### 2. Launch install campaigns to feed the algorithm baseline

Google Ads app campaigns require **10 pieces of copy** (5 headlines, 5 descriptions) and up to **20 images and 20 videos**. Flood the campaign with assets; let the algorithm pick winners.

Practical tip: use stock images for the initial install campaign if you don't have custom creative ready — get baseline data flowing first.

### 3. Asset optimization phase

After the install campaign runs for a while, you'll have early data:

- Start small ($10-15/day budget) and ramp.
- Build custom images replacing stock; iterate on copy.
- **Take big swings, not small tweaks.** Don't A/B test the font color. Test entirely different visual themes, messaging frames, story arcs.
- **Update Play Store assets.** Google App campaigns pull from your Play Store listing (screenshots, title, subtitle, description). These are where most of the leverage is, not the ad creative itself.

### 4. TCPA campaign (target cost-per-acquisition)

Once your assets are baselined, switch to TCPA campaigns where you tell Google a target acquisition cost and let the algorithm hit it.

**Budget rule: 10× your CPI in daily budget.** Google's algorithm needs ~10 target events per day to optimize effectively. If your CPI (cost per install) is $15, you need $150/day budget. Underbudgeting starves the algorithm.

### 5. Scale as data accumulates

After 1-2 months, you'll know your CAC baseline. Increase budgets in line with Google's best practices.

### 6. Optimize product conversion rate continuously

Your subscription conversion rate should always be climbing. A/B test the paywall, test pricing, test the business model. As conversion rises, ad spend becomes more efficient → you can bid higher → you win more impressions → flywheel.

## Origin story

- Lost 100 lbs (45 kg) himself — from 125 kg to 80 kg — by religiously tracking calories.
- Used many competing apps during the weight-loss journey, knew the space deeply, knew what was broken: **too much complexity, no simple solution.**
- Co-founded Joinable with a co-founder to deliver "the same value with way less complexity."
- Bootstrapped from day one — capital-constrained, which is what *forced* the Android-first decision.

## The Android thesis (worth its own concept page candidate)

Steve's contrarian case for Android-first apps in 2026:

1. **Cheaper CPMs.** iOS ad costs are ~4× Android. For a bootstrapped business, that's the difference between sustainable and unsustainable unit economics.
2. **Conversion gap is real but smaller than the cost gap.** Per RevenueCat's *State of Subscription Apps Report 2025*: iOS users convert ~20% better than Android. iOS is 4× more expensive to acquire but only 20% better at converting → Android wins on unit economics.
3. **App saturation is iOS-skewed.** Over the past few years, iOS app submissions have ~5×'d while Android has ~2×'d. The competitive density is wildly higher on iOS — which is where every "vibe coder" is shipping. Android is structurally less crowded.
4. **Cross-platform spillover.** Running Android-only ads can still generate iOS installs (users search the app on iOS after seeing Android ads). Bonus.
5. **Opportunity in niche overlaps.** The real opportunity isn't "build the next big consumer app" but "find a niche that doesn't have a good app on Android yet and build that."

## Failed pivots before traction

Not deeply discussed in the interview — Joinable seems to have hit early on Product Hunt and the founders proceeded methodically from there.

## Lessons / what they'd do differently

- *"Start creating content earlier. Document the journey."* Steve avoided content for ~a decade as a software developer and feels behind on the skill set now. Plans to start.
- **Follow data, not Twitter takes.** Multiple times he emphasized: read the RevenueCat report, look at *your* dashboards, make decisions on numbers — not on what's trending on X.
- **Simplicity is the wedge.** In a market with established complex competitors (MyFitnessPal etc.), the differentiation can simply be "faster, less complex, focused on the one core flow."

## Citation

- [transcript](../raw/transcripts/2026-03-25_i-built-a-100k-month-android-app_0pp4X58q_0s.md)
- Video: [Starter Story on YouTube](https://www.youtube.com/watch?v=0pp4X58q_0s) (uploaded 2026-03-25)

## Related

- [[Indie App Founders]] — primary synthesis feed.
- [[Starter Story]] — the channel.
- *Candidate new concept page:* `[[Google Play Ads Playbook]]` — Steve's 6-step framework. Could be paired or merged with a broader `[[Android-First App Strategy]]` page.
