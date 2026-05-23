---
title: How We Grew Our App to $30K/Month
channel: Starter Story
upload_date: 2025-12-20
founders: Alejandro and Mario
product: Push School
url: https://www.youtube.com/watch?v=ST2ROUFbdvU
---

# How We Grew Our App to 30K Month

*Alejandro + Mario — Push School (later Push Scroll), an app that blocks social media until you do push-ups. **The "content-first validation" archetype**: made a viral TikTok with fake AI push-up-detection footage from YouTube → 80K views → 500+ comments begging them to build → built MVP in 2 weeks → launched with another TikTok → 20-30K downloads → $30K MRR in 4 months. ~300K downloads, ~4K paying customers, hard paywall at ~$30/year.*

## Snapshot

- **Product:** Push School. Blocks Instagram/TikTok/etc. until the user does push-ups (or squats, or planks). Each rep = 1 minute of screen time. Duolingo-style streak/journey tab.
- **Founders:** Alejandro (software engineer; previously built a silly app with 5M downloads; quit job to do "something against doom-scrolling") + Mario (CS student, multiple failed startups, found Alejandro via YC Co-Founder Match). YC-style match around a validated TikTok signal.
- **Pricing:** **Hard paywall.** ~$30/year. 4 months post-launch: $30K/mo.
- **Trajectory:** ~300K downloads across iOS + Android. 4K paying customers. Now scaling with ads after organic floor was established.

## The breakthrough: validation before code

Before building anything, Alejandro made a TikTok video pitching the app *as if it existed*:

- **Used fake footage:** AI push-up detection from a YouTube video he found.
- **Showed the workflow:** phone against the wall, push-ups, then social media unlocks.
- **Hook:** *"What if you could stop your doom-scrolling addiction by doing 20 push-ups?"*

The video hit **~80K views** with 500+ comments asking him to build the app.

This single piece of content was the validation. Only then did he actually build the MVP (in ~2 weeks, 3 screens, half-broken push-up detector). Launched via another TikTok offering free access to anyone who downloaded in the first week → 20-30K downloads → $30K MRR.

The framing: *"For consumer apps, it's extremely important to validate your idea first with virality. You want to get one viral TikTok video."*

## Why this video worked

Alejandro decomposed the elements:

### The hook

- *"What if you could stop your doom-scrolling addiction by doing 20 push-ups?"*
- **Clear enough for a 5-year-old** to understand.
- **Curiosity gap:** what do push-ups have to do with doom-scrolling? The unexpected connection is the engagement trigger.
- **Novel and original:** no existing app does this.

### Visualizing without an app

The realization: people don't care **how** you solve the problem. They care **that** you solve it.

- AI push-up detection clip from YouTube → visual proof the mechanic works.
- Phone against the wall → physical setup is intuitive.
- The unlock-after-push-ups moment → the value delivery.

Three visuals, no built product, complete value visualization.

### Strong CTA at the end

*"Should I build this?"* — explicit call for validation. The 500+ "yes please" comments answered it.

## The 6-step content-first playbook (Alejandro + Mario's framing)

### Step 1: Warm up a TikTok account

- **New iPhone, US SIM (or US VPN 24/7).** This is critical — TikTok geo-targets.
- Download TikTok, create account, watch videos in your niche **15-30 min/day for 3 days**.
- Scroll + like + comment.
- Tells TikTok's algorithm you're not a bot.
- Side effect: by watching everything, you understand why videos go viral and find potential apps to copy + improve.

When picking a niche: **look at hashtag volumes**. Big hashtags = open door. Push School's discovery: doom-scrolling was a giant hashtag with high engagement.

### Step 2: Start posting

- Replicate a working trend, put your app idea on it.
- Once per day initially.
- Once a video catches traction → scale to **4-6 videos/day**.
- Find a trend that's **easy to reproduce, faceless** if needed, and replicable across multiple accounts.

### Step 3: Add anchor link when traction hits

- Once a video hits ~100K+ views, **add a TikTok anchor link** (the download-now button on the video).
- Most of Push School's downloads came from anchor links.
- **Don't add it under 1,000 views** — it'll kill the video.

### Step 4: Scale across multiple accounts

- 2-3 accounts per phone. More accounts = more phones.
- At peak: **7 accounts × 8-12 videos/day**.
- The more videos you post, the more revenue compounds.

### Step 5: Build the MVP (only after validation)

- Should be **embarrassingly simple**. Three screens for Push School.
- Half-broken push-up detector, app-blocker, exercise gate.
- App Store approval takes weeks — so build during the validation/Discord-community-building phase.
- **Give it free to the first wave** (week 1) to drive initial downloads + reviews. Everyone after = hard paywall.

### Step 6: Scale with UGC + paid ads

- After ~$5-10K MRR organically, layer on UGC creators + paid ads.
- Use your organic data to know which formats actually convert (not just go viral).
- Iterate on the funnel — fix broken parts before optimizing what works.

## Key insights cross-source

### Distribution before product (the inversion)

Most founders build first, then market. Push School inverted it: **content first, product later.** Validates the idea before any code is written.

Adjacent: [[Pre-Launch Waitlist Playbook]] (Lara/Cleo) — same inversion logic, different mechanic (LinkedIn content + waitlist nurture instead of TikTok virality).

### One viral video can fund the launch

> *"With one video, you can literally reach 5-10K MR. It happened to us — one video got 6 million views, that converted to around 10K MR."*

For consumer apps in visual-friendly niches, a single viral video can replace months of paid ads spend.

### Build in mind with distribution from day one

Mario's closing distillation:

> *"Build your consumer product with distribution in mind first and foremost. It will literally make your life 10 times easier in the long run."*

## Build stack

- **Cross-platform mobile:** Compose Multiplatform (Kotlin Multiplatform).
- **Backend + auth + DB:** Supabase.
- **Paywall + A/B:** Superwall.
- **Analytics:** Amplitude.
- **Bug tracking:** Sentry.
- **AI assistant:** Claude Code Max.

## Closing advice

Mario: *"Build your consumer product with distribution in mind first and foremost. It will literally make your life 10 times easier in the long run."*

Alejandro: *"Don't be afraid to invest money. I'm cheap, but time is money. Paying an extra $200 for advice could have a huge return."*

## Sources

- [How We Grew Our App to $30K/Month — Alejandro + Mario, Push School](../../raw/transcripts/2025-12-20_how-we-grew-our-app-to-30k-month_ST2ROUFbdvU.md)

## Related

- [[Starter Story]] — channel
- [[Content-First Validation Playbook]] — primary case study (paired with Louis/Glow Up)
- [[Pre-Launch Waitlist Playbook]] — sibling "validate before building" inversion
- [[Mobile UGC Spark Ads Playbook]] — scale-via-paid-ads layer on top
- [[Indie App Founders]] — synthesis
