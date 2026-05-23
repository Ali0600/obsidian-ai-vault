---
title: "How I Built It: $400K/Month Mobile App (Gravl)"
channel: Starter Story
upload_date: 2025-11-13
founder: Julian
product: Gravl
url: https://www.youtube.com/watch?v=2dfMUtHlQik
---

# How I Built It 400K Month Mobile App Gravl

*Julian — Gravl, an AI fitness app providing smart workouts for the gym. **$400K/month (last month $440K), 70K+ subscribers, 2 years post-launch**. Argentina-based developer. **Cloned the UI/UX of Fitbot (a major incumbent fitness app) but built a proper workout engine** because Fitbot's actual workouts were "weird and sometimes dangerous." Distribution: paid ads on Meta + TikTok, with **Spanish-language translation + South America targeting** as the crucial expansion lever (cheaper ads, less competition). Previous startup: influencer-marketing platform for mobile games — taught Julian the user-acquisition math that made Gravl's paid-ads scaling work.*

## Snapshot

- **Product:** Gravl. AI fitness app for strength training + gym workouts. Adapts to your gym equipment, weekly goal, gender/weight/age, training split. Includes calorie tracker, practice mode with form-feedback, weight journal, 24/7 in-app support with real humans.
- **Founder:** Julian + 2 co-founders (Matias does growth/ads + Aaron does growth). Argentina-born, moved to Australia. Software-engineering background (Atlassian + TV channels + investment fund + small startups).
- **Pricing:** Mobile subscription with hard paywall before sign-in. Multiple tier options.
- **Trajectory:** Launched 2 years ago. $440K last month. **70K+ subscribers**.
- **Team:** Grew to 13-14 people (mix of full-time + contractors + part-timers).
- **Costs:** ~$50-80K/mo salaries + ~33% of revenue on Meta/TikTok/Google/Apple-search ads + $1K/mo MMP + $1K/mo infra/AI + 15% Apple cut + 1% RevenueCat.

## Origin: a failed influencer-marketing platform → fitness app

- Co-founders started a startup pre-COVID: **influencer-marketing platform for mobile games**.
- Pivoted into being more of a marketing agency — *"something none of us signed up for."*
- BUT the agency taught them deeply about **user acquisition + marketing numbers**.
- After seeing the revenue numbers other apps were doing (especially fitness apps), they decided: *"Let's use our marketing background to start our own app."*
- Julian's personal background: dad owned a fitness center → all childhood time at the gym. Fitness was both the domain expertise + personal passion.

## The clone-and-improve story (Fitbot UX + better workout engine)

Julian's first attempt was a generic workout tracker (similar to Hevy, Strong). Realized: *"I'm not adding any value. It just felt like a copy of what they were doing."*

Then a friend showed him **Fitbot** — the dominant workout app providing AI-generated workouts on-the-spot.

> *"When he showed me the app, I was like, 'Oh, this is amazing — it provides workouts on the spot and you don't really have to do anything else.' But then I started using it, doing some research, I noticed the workouts were weird and even a bit dangerous sometimes. The more I used it, I was like, 'Wow, OK, these workouts are actually bad.' That's what triggered me. 'OK, this is it. We need to build Fitbot UI/UX with an actual proper workout engine.'"*

**The clone: UI/UX. The improvement: the actual workout-generation logic.** Total MVP build: 2-3 months.

The hard part wasn't the front-end (copy of Fitbot). It was the **business logic for generating custom workouts** — equipment, weekly goal, consistency, gender, weight, age, training split. Lots of branching combinations.

## Distribution: Reddit launch → paid ads → Spanish-language scale

### Phase 1: Reddit launch

> *"I'm a massive supporter of Reddit as a distribution channel."*

- Posted thread "How I built Gravl" (then called "Games AI") on Reddit.
- Shared technical specs.
- Got **300K+ impressions, hundreds of likes in the first hours, a few thousand users**.
- Many were developers + gym-curious — they actually used the app + gave bug + feature feedback.
- This validation gave Julian the push to add a subscription model.

### Phase 2: First subscription + paid ads

- Activated paid ads day-of-subscription-launch.
- **Got first subscription within 10 minutes of activating ads** → *"biggest high probably I've ever had."*

### Phase 3: Spanish-language + South America (the crucial multiplier)

> *"After that, we translated the app to Spanish. We started running ads on South America. And we were spending less than 50 bucks a day on ads. That's what worked for us from the start up until this day."*

The insight: Julian + Matias are Spanish-speaking → it made sense for them to **translate + run ads on cheaper, less-competitive markets**.

This is the same "target non-US markets" pattern Flo + Steve articulated, now confirmed by Julian as a 3rd source.

## The 5-tip paid-ads playbook

### Tip 1: Validate before spending money on ads

Validate not just that the product works, but that **people are willing to pay for it**. Otherwise you burn the ad budget on broken funnels.

### Tip 2: Translate + run ads on cheaper markets

If you have language skills, leverage them. Spanish, French, Portuguese-speaking markets have huge audiences with less paid-ads competition than US English.

### Tip 3: Start small with $50 content

- You can pay influencers/content creators as low as $50 per piece.
- Use AI tools to create videos.
- CapCut to edit your own videos.
- *"It's not as hard as you think to create an ad. The hard thing is creating the volume."*

### Tip 4: UGC is king

Most ads that work are UGC content. AI videos are emerging but UGC dominates.

### Tip 5: Copy what works from competitors' Meta Ads Library

> *"Good thing about Meta Ads Library is it's all public. You can go into any of your competition's dashboard and see which ads are working for them. There's no secret sauce. Just copy what works."*

## Build stack

- **Mobile:** React Native + Expo.
- **Backend:** .NET (for core functionality + custom workout engine).
- **Admin dashboards:** Next.js + React.
- **AI coding:** Cursor. *"I'm very specific which files to touch, don't let the AI just go rogue."*
- **Subscriptions:** RevenueCat (1%).
- **Apple cut:** 15%.
- **MMP:** ~$1K/mo.
- **Infrastructure + AI bills:** ~$1K/mo.
- **Ads:** ~33% of revenue.

## Closing advice

> *"Be proud of what you build. Cuz at least for me, the motivation that comes from building something that I'm excited about can't be matched by anything else. It's always easier to grind and work for zero dollars when you love what you're doing."*

> *"Don't give up too soon. It's a long road. Building is just not even half of it. Be ready to do all the hustling — the Reddit stuff, the ads that don't work — you're going to get some punches. But also knowing when to give up. We probably dragged our previous startup for an extra year. Should have called it days way earlier."*

## Cross-source connections

- **Reinforces "App Cloning + niche/improvement" pattern** alongside David (Stopper cloned Quitter), Mat (Prayer Lock copied Praycreen), Ethan (Cut Coach), George (onboarding from Opel/Cali), Max (study 2-3 competitors per new app). Julian's variant is **clone the UI/UX of a major incumbent + replace the core engine**. Now 6+ sources for the pattern.
- **Reinforces "target non-US markets"** alongside Flo (Latin America/France/South America) and Steve (non-US App Store audiences). Now 3 sources.
- **Reinforces "Reddit launch" mechanism** — codified in [[Reddit Distribution Playbook]] but Julian's "thread on how I built it with technical specs" variant is distinct from the more tactical playbooks of Aayush + Roman.
- **Co-founder-as-leverage thesis** — Julian + Matias + Aaron, each specializing (dev / growth / growth). Same shape as Anton + Loic + Hassam + others.

## Sources

- [How I Built It: $400K/Month Mobile App (Gravl) — Julian, Gravl](../../raw/transcripts/2025-11-13_how-i-built-it-400k-month-mobile-app-gravl_2dfMUtHlQik.md)

## Related

- [[Starter Story]] — channel
- [[App Cloning Playbook]] — primary case study for the clone-UI-improve-engine variant
- [[Reddit Distribution Playbook]] — adjacent launch mechanism
- [[Mobile UGC Spark Ads Playbook]] — sibling paid-ads playbook
- [[Indie App Founders]] — synthesis
