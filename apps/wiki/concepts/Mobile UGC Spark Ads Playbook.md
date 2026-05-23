*Mat Baron's playbook for scaling a consumer mobile app via UGC creator reaction videos + TikTok Spark Ads. Prayer Lock: $0 → $20K MRR in 6 months via this mechanic. 58K downloads, 4.9★, 12% review rate, $1.88 cost-per-trial at peak. Distinct from [[Google Play Ads Playbook]] (Android organic via Google Ads) and from [[Influencer Marketing for Indie Apps]] (audience-driven content). Spark Ads = paid amplification of high-performing organic creator videos.*

# Mobile UGC Spark Ads Playbook

For consumer mobile apps where the audience is reachable on TikTok / Instagram, Mat's playbook compresses the path from "no users" to "$20K/month, profitably" into ~6 months. It is the most-explicit articulation of **paid amplification of organic UGC creator content** observed on this channel.

## When it works

- **Consumer mobile apps with a strong emotional or visual hook.** Prayer Lock works because the demo is visceral (your phone literally locks).
- **Apps where competitors already have viral UGC formats.** Mat copied the "GC girl reaction video with demo overlay" format from his biggest competitor.
- **Founders with $4-10K of capital to seed paid ads** (or willing to grind organic-first until they have it).

It does *not* work for:

- B2B / SaaS where the audience isn't on TikTok.
- Categories where the product can't be demoed in 15 seconds.
- Founders unwilling to grind 40 posts/day until something hits.

## The 6-step playbook (Mat's framing)

### Step 1: Pick the niche

- **Use [Sensor Tower](https://sensortower.com/) to find apps doing >$50K/month.** Confirms there's a real market with willingness to pay.
- Avoid undefined niches — pick categories where revenue evidence already exists.

### Step 2: Pick a successful competitor and substantially improve it

- Don't reinvent. Find a competitor doing well; copy what works; add your differentiation.
- Mat copied Praycreen (blocked-phone-until-prayer model). Studied design, features, distribution. Decided he could outdo them on execution.
- This is the Pieter-Levels-style copy-then-improve approach. Cross-references: Ethan ([[My App Makes 20K a Month]]) used the same "stand on shoulders of giants" UI-copying tactic.

### Step 3: Code it in <2 weeks

- **Hard limit.** Otherwise you'll spend forever "improving" the product instead of distributing it.
- Mat coded Prayer Lock in **3 days** with Cursor + Codex CLI + ChatGPT.
- Skip authentication and databases for modern consumer apps where possible — Mat's app has neither (saves on hosting cost + reduces signup friction).

### Step 4: Don't touch the app — obsess over distribution

- Mat hasn't touched Prayer Lock's code in **3+ months**. All energy on growth.
- The temptation to keep "improving" is the #1 trap. Founders who keep building never master distribution.

### Step 5: Iterate onboarding to ≥10% download-to-trial conversion

The gate. Before paid ads, this number must be ≥10%.

- Mat upgraded onboarding from **5 min to 15 min**.
- Counterintuitive: longer onboarding = better conversion *if it tells a story / adds value.*
- The longer onboarding gives the user time to internalize *why* they need the product, not just *what* it does.
- Mat's organic conversion **3×'d** after the onboarding rewrite — before he spent a dollar on ads.

### Step 6: Spark Ads on organic videos doing 10K+ views

- **TikTok Spark Ads > Meta** for consumer mobile apps in Mat's experience.
- $4/trial on TikTok Spark Ads vs. $10/trial on Meta with same creative.
- The mechanic: take organic videos that have already hit 10K+ views and amplify them with paid spend. The algorithm trusts already-viral content.

## The UGC reaction-video format

This is the format Mat's playbook is built around.

### Anatomy

- **Hook:** girl reacting to using the app — exaggerated facial reaction.
- **Demo overlay:** a 15-second screen recording of the app in use, positioned alongside the reaction.
- **No text overlay narration needed** — the reaction *is* the message.

### Volume strategy (early days)

- **~40 posts/day across 12 different accounts.**
- This is what "volume matters here" actually looks like — most founders aren't operating at this volume.
- Mat: took **40 posts** before finding a hook that worked.

### Casting

- **Start with people you already have access to.** Mat started by recording his wife (then girlfriend) doing reactions, for free. The lowest-friction casting move.
- After the format worked, hire one external UGC creator.
- **The 14-day grind.** Mat's external creator took 14 days of posting before cracking one video at 20K views organic. Most founders give up before 14 days.

### Finding the right creator

- Mat noticed a **15-year-old TikTok UGC creator named Matthew** while scrolling. The first 3 seconds of his video signaled talent. Mat reached out, hired him, → consistent 10K+ views/video.
- Heuristic: scroll your own niche on TikTok, look for natural creators whose hooks hit instantly.

## The paid-ads escalation

Mat's sequencing:

### Phase 0: organic-only ($0 ad spend)

- 40 posts/day, find a hook that works, get 10K views/day, ~200-300 downloads/day.
- Hit first **$1K/month** with no paid spend.

### Phase 1: Meta at $20/day (early test)

- Started here. Got mediocre results ($10/trial).
- Discovered the bottleneck wasn't the platform — it was the onboarding (which was bad).

### Phase 2: Rewrite onboarding → re-test paid

- After onboarding rewrite, organic conversion 3×'d.
- Re-tested Meta at $20/day → still ~$10/trial.
- Switched to **TikTok Spark Ads, $20/day, US-only, broad** (no audience targeting, no creative gating) using top UGC creator videos → **$4/trial**.

### Phase 3: All-in

- Threw $4K savings into TikTok ads → October closed at **$10K**.
- Discovered Matthew (the 15yo creator) → his videos pulled $3/trial.
- $6K more into ads on Matthew's videos → November = **$15K**.
- Continued scaling ad spend → December = **$20K** at $360/day spend.
- Cost-per-trial at peak: **$1.88**.

## Why Spark Ads beat Meta for mobile apps (Mat's experience)

- TikTok's algorithm is better at finding consumer mobile-app buyers in the broad-targeting US-only configuration.
- Meta requires more targeting precision; without it, costs balloon.
- Spark Ads inherit the trust of organic creator content (same creator's account, same comments, same likes visible).
- TikTok's CPM for consumer-app categories is lower than Meta's at equivalent volumes.

## Stack

- **Build:** Cursor $20/mo, Codex CLI (included), ChatGPT (questions + simple changes), ~$25/mo Mac desktop app for design iteration.
- **Analytics + paywall:** PostHog $10/mo, Superwall ~20¢/conversion, Singular as MMP (5¢/conversion after 15K free conversions).
- **Backend + hosting:** AWS ~$2/mo (no auth, no DB, very light).
- **AI in-app:** Google Gemini Flash 2.5 ~$9/mo.
- **Total monthly:** ~$60 in tooling + paid ad spend.

## Cross-source connection

- **Distinct from [[Google Play Ads Playbook]]** (Steve / Joinable) — Google Play Ads = Android organic via Google search/Play store. Mobile UGC Spark Ads = TikTok paid amplification of creator content. Different platforms, different funnels, both work.
- **Adjacent to [[Influencer Marketing for Indie Apps]]** — the three influencer playbooks captured there (equity, UGC system, CPM-disciplined) describe *audience-driven* content. Mat's Spark Ads is the **paid-distribution layer on top** — you can run Spark Ads on creator partner content from any of those three.
- **Echoes Pat Walls's observation** that "spark ads on already-viral organic content" is a recurring pattern across founders — Evan ([[Im 14 and I Built a 14K Month App]]) repurposes successful influencer creative into Meta Ads the same way.

## Anti-patterns

- **Running paid ads before onboarding hits 10% conversion.** Burning money to learn what you already know — fix the funnel first.
- **Quitting after 5-10 UGC posts.** Mat took 40 posts to find his first working hook.
- **Over-targeting on TikTok.** Mat's setup was **US-only, no other targeting** — broader = better on TikTok.
- **Doing one format and never iterating.** Each new creator needs 14 days to crack a new video format.

## Closing advice (verbatim from Mat)

> *"I wasted years building stuff nobody wanted. Don't try to build the app of your dreams first. Improve an already-successful app, add your personality, copy others' distribution strategies. Only after you have experience with apps + distribution should you swing for ambitious ideas."*

## Sources

- [[I Built a 20K Month Mobile App in 6 Months]] — Mat / Prayer Lock: the full 6-step playbook + $0 → $20K MRR in 6 months.

## Related

- [[Google Play Ads Playbook]] — Android-paid-ads counterpart
- [[Influencer Marketing for Indie Apps]] — sibling influencer / UGC playbooks
- [[CPM-Disciplined Influencer Playbook]] — Evan's structurally adjacent paid-influencer playbook
- [[Indie App Founders]] — synthesis
