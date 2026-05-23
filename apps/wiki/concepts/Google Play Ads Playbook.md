# Google Play Ads Playbook

*A 6-step framework for growing an Android consumer app to $100K+/month via Google Ads. Includes the contrarian "Android-first" thesis underpinning it: iOS CPMs are ~4× Android while conversion is only ~20% better, so Android wins on bootstrapped unit economics. Articulated by Steve in his Joinable interview.*

## The Android-first thesis

The standard advice in indie consumer-app circles is "build iOS first, iOS users pay more." Steve's contrarian case:

1. **iOS CPMs are ~4× Android.** For a bootstrapped business, this difference is the gap between sustainable and unsustainable unit economics.
2. **The iOS conversion advantage is real but smaller than the cost gap.** Per RevenueCat's *State of Subscription Apps Report 2025*, iOS users convert ~20% better than Android. iOS being 4× more expensive to acquire while only 20% better at converting means **Android wins on unit economics by a wide margin.**
3. **iOS is increasingly saturated.** Over the past few years, iOS app submissions ~5×'d while Android ~2×'d. iOS is where every "vibe coder" is shipping. Android has structurally less competitive density.
4. **Cross-platform spillover.** Running Android-only ads still generates iOS installs (users see Android ads, then search the app on iOS). Free upside.
5. **The niche-overlap opportunity is larger on Android.** Successful iOS apps with no good Android equivalent are a documented arbitrage; building those Android equivalents is a high-return move.

Joinable is the proof point: ~$1M ARR, **80% from Android.**

## The 6-step Google Play Ads playbook

### Step 1: Set up attribution and measurement

Before any ad spend, instrument your app to send every meaningful event to Google Ads:

- App install.
- Paywall view.
- Trial start.
- Purchase (with transaction value).

Google's algorithm optimizes against these events. Without proper attribution, the algorithm has no signal to optimize on; you'll burn budget on installs that don't convert.

### Step 2: Launch install campaigns to feed the algorithm baseline

Google Ads app campaigns require **a lot of creative:**

- 5 headlines.
- 5 descriptions.
- Up to 20 images.
- Up to 20 videos.

The strategy: **flood the campaign with assets and let Google's algorithm pick winners.** Don't try to perfectly art-direct the first run.

Practical concession: if you don't have custom creative ready, use **stock images and stock videos.** Get baseline data flowing first; you can replace stock with custom creative once you know what messaging the algorithm is favoring.

### Step 3: Asset optimization phase

Once install campaigns have run for a week or two, you'll have early signal. This is the iteration phase:

- **Start small** ($10-15/day budget) and ramp.
- **Build custom images replacing stock** based on what's converting.
- **Take big swings, not small tweaks.** Don't A/B test the font color. Test entirely different visual themes, messaging frames, story arcs. Small tweaks are noise; big swings produce signal.
- **Update Play Store assets** — screenshots, app title, subtitle, description. Google App campaigns pull from your Play Store listing as part of the creative mix. The Play Store assets are where most of the leverage is, not the ad creative itself.

The Play Store update step is the most under-appreciated. Founders obsess over ad copy and ignore that their Play Store listing is what users see immediately after the ad — and bad Play Store assets kill conversion no matter how good the ad was.

### Step 4: TCPA campaign (target cost-per-acquisition)

Once your assets are baselined and converting predictably, switch from install campaigns to TCPA campaigns. You give Google a target acquisition cost; the algorithm optimizes to hit it.

**Budget rule: 10× your CPI in daily budget.**

If your CPI (cost per install) is $15, you need $150/day budget. The math: Google's algorithm needs ~10 target events per day to optimize effectively. Underbudgeting starves the algorithm — it has too few data points to find what works, and your campaign performs worse than it would at a higher budget.

This is counterintuitive: *spending more daily often makes the campaign cheaper per acquisition* because the algorithm finally has enough signal.

### Step 5: Scale as data accumulates

After 1-2 months of TCPA campaigns, you'll know your CAC baseline. Now scale:

- **Increase budgets in line with Google's best-practices** (usually 20-30% jumps at a time; bigger jumps reset learning).
- **Roll out to more countries** once you've validated home-market economics.
- **Test new creative themes** continuously while old ones serve as the steady-state.

### Step 6: Optimize product conversion rate continuously

The most important step, and the easiest to deprioritize. Your subscription conversion rate should *always be climbing*. Levers:

- **Paywall A/B testing** via Superwall or RevenueCat. Test layouts, copy, social proof, trial length.
- **Pricing tests.** Higher prices often convert *better* if they signal quality.
- **Business model tests.** Trial vs. premium-from-start. Weekly vs. monthly vs. annual offerings.
- **Onboarding flow tests.** Where users drop off, what hooks them.

As conversion rate rises, every dollar of ad spend becomes more efficient → you can bid higher CPIs while maintaining margin → you win more impressions → your impressions train the algorithm further → flywheel.

## Concrete economics

Joinable's specific numbers as of the interview:

- **Total Google Ads spend (lifetime):** ~$500K.
- **Revenue attributed to Google Ads:** ~$500K.
- **ROAS:** 1.0× — effectively break-even on first-year payback.

This looks bad until you remember: subscription apps have multi-year retention. The actual profit is the long-tail of subscribers retained past first-year payback. **Break-even on first-year-attribution is a viable strategy** for subscription products with strong retention; the real profit comes 12-36 months later from the same users.

## What you need beyond the playbook itself

- **Google ecosystem buy-in.** Joinable uses Firebase, GA4, BigQuery, GCP, Google Play, Google Ads as a tightly integrated stack. This isn't a coincidence — staying in one ecosystem makes the attribution and measurement work much smoother.
- **AppFollow or similar ASO tracking** (~$180/mo). ASO is the second pillar alongside Google Ads, since Google Play search results are where most of the conversion happens.
- **RevenueCat** (or equivalent) for subscription management and conversion-rate A/B testing.
- **A bootstrap-friendly capital structure.** This whole playbook is calibrated for break-even ROAS; if you need cash-on-cash positive ROAS from day one, the math doesn't work.

## Anti-patterns

- **Skipping attribution setup.** Without it, Google Ads can't optimize. You'll burn budget.
- **Small-tweak A/B testing on creative.** Tests font colors and CTA wording. The algorithm needs *big* signal differences to learn.
- **Ignoring Play Store assets.** The ad gets the click; the Play Store listing converts it. Bad listing kills good ads.
- **Underbudgeting TCPA campaigns.** Less than 10× CPI starves the algorithm. The campaign underperforms not because the targeting is wrong but because there's not enough data.
- **Treating "iOS only" as default.** The case for Android-first is strong for bootstrapped consumer subscription apps. Question the iOS-default assumption.

## When it applies

- **Consumer subscription apps** with clear, measurable funnels (calorie tracker, expense tracker, habit tracker, fitness, etc.).
- **Bootstrapped capital structure** where break-even ROAS is acceptable.
- **Niche overlap opportunities** where an iOS-successful app has no good Android equivalent.

## When it doesn't apply

- **iOS-only product categories** (e.g., Apple Watch apps, deep iOS-OS integrations).
- **Non-subscription monetization** (in-app purchase one-shots, ad-supported apps) — the long-tail retention math doesn't apply.
- **VC-backed apps** that need cash-on-cash positive unit economics fast for next-round narratives.

## Sources

- [[I Built a 100K Month Android App]] — Steve's interview, walking through the playbook end-to-end with Joinable's actual numbers and the Android-first thesis citing RevenueCat's report.

## Related

- [[Indie App Founders]] — synthesis page; this concept appears under Growth tactics.
- [[apps/index|Apps domain index]]
- *External reference:* RevenueCat *State of Subscription Apps Report 2025* — the data anchor for the Android-first thesis.
