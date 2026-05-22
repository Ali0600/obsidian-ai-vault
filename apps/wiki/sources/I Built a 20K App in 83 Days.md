# I Built a 20K App in 83 Days

*Starter Story interview with Brian Shin, co-founder of Once — a "disposable camera" mobile app for events (weddings, birthdays, corporate). Hit $20K MRR within 83 days of launch via a sharp pre-build validation framework Brian calls the "commitment metric."*

## Overview

Brian and his girlfriend launched Once in December 2025. The app simulates a disposable-camera experience for group events: invitees take photos within the event window; the album reveals later, like film development. Pricing scales with guest count. Three months in: ~10-12K weekly active users, ~300 events booked in February, ~700 in March, $22K in monthly revenue.

The notable thing about this source is **the validation framework**, not the product itself.

## Monetization

- **Usage-based pricing keyed to guest count.** $2 for ~10-person events; $50 for ~150-person events. Pay-per-event, not subscription.
- **$22K monthly revenue at the 3-month mark.** Roughly $20K MRR claimed.
- **No subscription tier visible** — straightforward one-time purchase per event.

## Build stack & tools

- **Figma** — all design lives here. Brian was explicit that he *did not use AI for design.* *"Design requires taste… the more opinionated, the better design that could possibly come out."*
- **Claude Code** — Brian's primary dev tool. *"I basically live on Cloud Code."*
- **Conductor** — runs multiple Claude Code instances in parallel on different work trees. Surfaced as a new tool worth tracking.
- **Supabase** — database + backend.
- **Vercel** — hosted the original web validation app; still runs web aspects of the product.
- **React Native** (inferred from the iOS context, not stated explicitly) for the mobile build.

The validation app was a **web prototype built in 1-2 weeks** that "broke many times" during a friend's Halloween party. Brian then threw it away and rebuilt for mobile.

## Marketing channels

The growth playbook is heavy on cold outreach + personal network mining:

- **Personal network sweep.** Open three tabs side-by-side (X, LinkedIn, Instagram/Facebook), walk the friend list, circle anyone with an event coming up. Resulted in 4 friends → first events (Halloween, birthday, wedding, networking).
- **Hashtag-based cold DMs.** Searched IG `#wedding` and `#birthdayparty`, built a list of 250-300 potential customers cross-platform, sent 2-3 sentence cold messages. 15 replies, 12 events booked in the first month.

Quote on outreach intensity: *"If you haven't been banned in these platforms at least two times, you haven't tried enough."*

## Growth tactics — the commitment metric framework

This is the novel insight worth its own concept page. Brian's pre-build validation playbook:

1. **Define the commitment metric.** Two parts — commitment for yourself (specific date + customer/usage number) and commitment from prospective users (a real action that signals usage intent, not just an email). For Once: 10 event hosts agreeing to use the product at a real upcoming event.
2. **Exhaust your personal network** — using the three-tab method above. Apply the **Mom Test** — don't accept validation from people who love you.
3. **Build a quick mock-up — 2-3 days max.** Figma or AI tools. No matter how crappy, it has to be presentable.
4. **Go where your users live.** Reddit, TikTok, IG, YouTube — learn the platform's ins and outs because this same channel will become your launch channel.
5. **Hit the commitment number before writing real code.** For Once: 10 event commitments before a single line of production code.

The thesis: in an AI-coding era where building is cheap, the asymmetric advantage is being willing to *not build* until commitment lands. A real usage commitment is "almost proxy to a payment."

## Origin story

Brian previously co-founded a venture-backed B2B startup (50 people, sales-driven). The experience taught him what running a "fast-growth company" actually looks like — and while there, he discovered the indie hacker / bootstrap community. *"They were validating in a very small way, so that it's rather a safer, smaller bet."* He went bootstrap deliberately for full product control.

The idea itself came from him and his girlfriend traveling to 7-8 countries with physical disposable cameras and loving the constraints — limited shots, delayed reveal, candid feel. *"Why don't we try to build a digital experience that almost replicates that traditional disposable camera?"*

## Failed pivots before traction

- **Previous startup** — VC-backed B2B, no failure narrative shared, but the move to bootstrap reads as a deliberate antidote to the VC path rather than a failure recovery.
- **Web app prototype was thrown away** after Halloween party validation — counts as a deliberate disposable prototype, not a pivot.

## Lessons

- *"Stop overthinking and just launch."* Marketing/sales/strategy questions matter less than getting the first version in front of real users.
- *"Spend that time talking to more users… your assumptions and your guesswork may go to nothing once you launch."*
- Validation > building in an AI era. The cost of building has collapsed; the cost of being wrong has not.
- Design is one of the few things AI is still bad at. Don't shortcut taste.

## Audience signal from comments

The audience signal is mixed — and instructive:

- **Multiple "this isn't novel" comments.** `@hellochriis`: *"Isn't that functionality already built into Google Photos and iCloud Shared Albums?"* `@pablonescafebar6043`: *"my best friend had a platform like this at their wedding 3 years ago."* `@rayrayray`: *"forgot to mention that this wasn't your idea... it's a clone of existing apps."* Worth surfacing: product novelty is overstated; the *execution* is the value, not the idea.
- **Photo-storage / cost concerns.** `@cenkyenikoylu2670`: *"do the photos remain on the server forever? This would create a huge server cost."* `@jl86nl`: *"Could be a security nightmare if that gets hacked."* These point at unit-economics and operational risk the interview didn't cover.
- **One $20K revenue claim doubted** (`@Camus1212`).
- **Recurring "no underlying expense disclosure" theme** (`@leo-shopify`): comments asking for LLM/API cost transparency across the channel. Suggests the synthesis page should track "claimed revenue" separately from "verified net economics" when possible.
- **The cheat-sheet phone-number gate** (`@oscarsperspective7681`) — separate from product, but it's audience-signal that the channel's lead-gen feels skeevy.

## Citation

- [transcript](../raw/transcripts/2026-05-10_i-built-a-20k-month-app-in-83-days_r4R_Hlw7sbo.md)
- [comments](../raw/comments/2026-05-10_i-built-a-20k-month-app-in-83-days_r4R_Hlw7sbo.md)
- Video: [Starter Story on YouTube](https://www.youtube.com/watch?v=r4R_Hlw7sbo) (uploaded 2026-05-10)

## Related

- [[Indie App Founders]] — heavy contributor to Growth tactics (commitment metric) and Marketing channels.
- *Candidate new concept page:* `Commitment Metric` — pre-build validation framework. Distinct enough from generic "validation" to deserve its own page.
