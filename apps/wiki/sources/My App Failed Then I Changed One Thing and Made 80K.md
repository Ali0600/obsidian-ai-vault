---
title: My app failed, then I changed one thing, and made $80K
channel: Starter Story
upload_date: 2025-10-08
founder: Praneeth
product: Rabbit Holes AI / Canvas Mode
url: https://www.youtube.com/watch?v=hYW9YDwHE20
---

# My App Failed Then I Changed One Thing and Made 80K

*Praneeth — Indian-American founder who quit his **$250K/year software engineering job** to build apps. Built **Rabbit Holes AI / Canvas Mode** — a canvas-first AI chat tool for power users. **First version with subscription/freemium model got no traction. Pivoted to BYOK (bring-your-own-keys) + one-time-purchase desktop app → $80K in 6 months, 1,200 paying users, 75% margins, 38K unique visitors**. The pricing-pivot story is the central insight: **for power-AI-user audiences who are subscription-fatigued + already paying for multiple LLM subs, a BYOK-one-time-purchase model is the conversion unlock**. Distinct from the typical "ship subscription SaaS" default.*

## Snapshot

- **Product:** Rabbit Holes AI / Canvas Mode. Canvas-first AI chat tool where conversations branch into nodes rather than running linearly. Built for power AI users who hit context limits on ChatGPT.
- **Founder:** Praneeth. Quit $250K/year software engineering job to go all-in on apps. 6-7 years of prior failed projects appealing to peers rather than markets.
- **Pricing:** **One-time purchase with BYOK (bring-your-own-keys)**. Started at $29 for first 100 users → $49 next tier → bumping higher + moving to recurring model as they cross 1,200 users.
- **Trajectory:** First version (subscription/freemium) failed. After pivot to BYOK + one-time desktop: **$80K in 6 months. 1,200 paying users (60% lifetime, 40% one-time-purchase-with-1yr-update). 38K unique visitors to date. ~75% margins.**

## Origin: $250K job → broken-by-multiple-AI-tabs personal pain

> *"I was trying to work on one of my old ideas, and I was using ChatGPT, Perplexity, and Claude to teach myself. I found myself distributed across a bunch of different tabs. Each one had different expertise — Claude was better for coding, GPT for high-level architecture, Perplexity for real-time info. The UX designer in me thought, 'OK, this is a frictional experience, and it's going to be much better if I can do it all in one tab.'"*

The canvas-with-branching mechanic emerged from his own daily frustration with linear chat tools.

## The pricing pivot (the central lesson)

### Phase 1: Standard SaaS subscription + freemium (failed)

Praneeth's defaults from prior products: **web app with subscription + freemium tier with limited free questions, then paywall**. Got some interest, never converted to real dollars.

His diagnosis of why it failed:

1. **No personal-brand audience** to support the launch.
2. **Power AI users (his ICP) are already subscription-saturated** — they're paying for ChatGPT Plus + Claude Pro + Perplexity Pro + etc. Adding another monthly subscription is a high-friction ask.

### Phase 2: BYOK + one-time-purchase desktop app

The pivot mechanics:

- **Bring-your-own-keys (BYOK):** users plug in their own OpenAI/Anthropic/etc. API keys. **Praneeth incurs zero AI cost** — it's offloaded to the user.
- **Desktop app:** runs on the user's computer. **No server costs.**
- **One-time purchase:** $29 → $49 → higher as the product matures. **Build once, sell many times.**

The result:

> *"As soon as they changed it, a lot of people actually started paying. They were more serious in terms of giving feedback. It felt much more refreshing — people were not only more serious, but also more helpful in believing in this early-stage product."*

**$80K in 6 months following the pivot.**

## "Every bootstrap business should do an LTD model"

Praneeth's broader thesis:

> *"I think every bootstrap business should do an LTD model. The pricing and how they do it should vary according to their unique product use cases and costs, but I think a VC-style freemium would not work for a bootstrap model. Having venture capital actually means you can offset your truth-seeking — you can delay your product-market fit, hope people come on board. That's not a luxury bootstrap businesses have."*

The framing: **freemium is a VC-funded luxury, not a bootstrap-default**. Bootstrap founders need real money in early to validate + extend runway.

## When BYOK + one-time-purchase makes sense

Praneeth's criteria for this pricing model:

- **AI-cost-heavy product** — your users would otherwise burn your margin paying for inference. BYOK fixes that.
- **Power-user ICP** — they already have API access. Asking them to plug in their keys is a low-friction ask.
- **Desktop or local-compute viable** — runs without server-side infrastructure.
- **Subscription-fatigued audience** — they actively prefer one-time purchases.

Doesn't work for:

- Consumer apps where users don't know what an API key is.
- Server-required products (real-time chat, multiplayer, etc.).
- High-ongoing-maintenance products where you need recurring revenue to fund support + updates.

## "Charge early and charge real money"

Praneeth's tactical advice:

> *"If you already have a subscription model, have a lifetime deal alongside it. Even if it's limited, have it. It gives you a boost in morale with this chunk of cash coming in, and you have a much more validated idea + a good sizable user base willing to actively give feedback."*

This aligns with Mike's [[10-Step LTD-Funded SaaS Playbook]] thesis but applied to AI apps specifically.

## Build stack

- **AI coding:** Cursor (~$200/mo for max subscription).
- **Landing page:** Next.js hosted on Vercel (~$50/mo).
- **Desktop app:** Electron + React + TypeScript.
- **Hosting:** Cloudflare (minimal cost — just landing page).
- **AI integration:** **Vercel's AI SDK** — provides unified abstraction across multiple AI providers ("a huge accelerant — I could focus on the front end and have almost nothing to worry about integrating with these multiple AI providers").

## Costs (with the BYOK + one-time model)

- Landing page hosting: ~$50/mo on Vercel.
- Cursor subscription: ~$200/mo.
- **No AI API costs** (users pay their own).
- **No server costs** (desktop app runs on user's machine).
- Total: ~$250/mo regardless of user count.

The unit economics: **selling licenses at $29-49 with virtually no marginal cost = ~95%+ gross margins** (~75% net after sales/marketing/Cursor).

## "Stop appealing to your peers"

Praneeth's closing advice:

> *"For the last 5-6 years, I was operating as a skillsmen — I was appealing to my peers (other software engineers, indie hackers). Totally not the mindset to have as an entrepreneur. Your purpose should be about finding product-market fit, finding something you're going to put out in the market and they're going to reward you in return."*

The trap: building things impressive to other builders rather than valuable to actual customers.

## Cross-source connections

- **Extends [[Pre-Sale Validation Playbook]] / [[10-Step LTD-Funded SaaS Playbook]]** — the LTD + one-time-purchase mechanic with the specific BYOK twist for AI apps.
- **Reinforces "Validated but better" thesis** — Praneeth's app competes against ChatGPT/Claude's linear chat with a canvas+branching variant. Now 9+ sources for this pattern.
- **Reinforces "Audience-as-moat thesis"** in the inverse — Praneeth's failure of subscription-V1 came largely from *not having an audience*. Switching to BYOK + one-time made the product self-validating via cash collection rather than audience-driven adoption.
- **Reinforces full-time-job → quit pattern** alongside Lewis Pereira, Brian, Mickey, Umberto, Gil, Dominico, Chris. Praneeth's $250K/yr → all-in is a specific high-stakes variant of this.

## Sources

- [My app failed, then I changed one thing, and made $80K — Praneeth, Rabbit Holes AI / Canvas Mode](../../raw/transcripts/2025-10-08_my-app-failed-then-i-changed-one-thing-and-made-80k_hYW9YDwHE20.md)

## Related

- [[Starter Story]] — channel
- [[10-Step LTD-Funded SaaS Playbook]] — adjacent LTD-funded model (different mechanic but same thesis)
- [[Pre-Sale Validation Playbook]] — adjacent "charge before/early" thesis
- [[App Cloning Playbook]] — Canvas Mode is "validated but better" against ChatGPT
- [[Indie App Founders]] — synthesis
