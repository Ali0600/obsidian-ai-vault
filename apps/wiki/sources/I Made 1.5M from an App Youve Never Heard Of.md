# I Made 1.5M from an App Youve Never Heard Of

*Starter Story interview with Jordan, solo bootstrapper of Parakeet Chat — an AI communication / learning tool for incarcerated people in US federal prison. $1.5M lifetime revenue (~$300K/year), profitable from month two, reached 20% of the federal prison population.*

## Overview

Parakeet Chat is a single-founder SaaS sitting on top of the US federal prison email system. Incarcerated users send emails to a specific address; Jordan's bot processes them, queries ChatGPT (or sports stats / case law / etc.), and emails the reply back. Customers are the **families on the outside** paying $15-20/month for inmates inside. Total reach: ~30,000 users (≈20% of US federal prison population), 9M messages sent.

This is the "find a hidden customer no one's building for" archetype.

## Monetization

- **Lifetime revenue: $1.5M+** since launch (verifiable claim — Jordan references trust-mrr as an external verification source).
- **2025 revenue: ~$300K** ($300K+ in last 12 months at time of recording).
- **Pricing: $15-20/month** depending on plan; yearly discount available.
- **B2B-ish payment model with split customer/user.** Inmates are users; families on outside are customers. This is the unusual structural insight — payment infrastructure can't be inside the closed ecosystem, so it lives on a different side of the wall.
- **MVP took ~1 month to build, ~1 more month for payments; profitable from month two.** 200 paying users in the first month.

## Build stack & tools

- **TypeScript** — primary language. *"I build almost everything in TypeScript."*
- **React** — front end.
- **Postgres** — primary database.
- **Redis** — in-memory database, used with queuing system.
- **Auth0** — login (*"no one wants to write their own login system"*).
- **Prisma** — DB ORM. Notes that with AI it may be less necessary.
- **Zod** — schema validation for inbound data.
- **Docker** — containerized deployment.
- **AI as the new tech stack.** *"At this point, I haven't opened my code editor in 3 to 6 months. I have the AI system writing all the code for me."* — explicit declaration that hand-coding is over for him.

His stack opinion: *"The tech stack is not that important. Sheer speed is."*

## Marketing channels

- **Word of mouth only.** *"It's all word of mouth. Honestly, I know people want a cooler answer, but no, it's just all word of mouth."*
- **Internal referral program.** A user who recruits another paying user gets ~1 month of free credits. Material driver of compounding growth.
- **Closed ecosystem helps.** Inmates can't easily Google or click ads — recommendations within the prison spread laterally fast when a product is good.

## Marketing tools

- None — Jordan was explicit. The prison context constrains channel options to interpersonal recommendation.

## Growth tactics

1. **Find a hidden customer.** *"There's a category 95% of people don't even think of as an industry."* The barrier to entry isn't technical — it's *seeing* the customer at all.
2. **Build the MVP to validate.** *"In this situation… validating the idea and building the MVP were the same thing. I had to build the MVP, get it in front of them in order to validate it."* — Closed-ecosystem customers can't be validated through landing pages.
3. **Personal contacts as the first wedge.** Jordan had one contact inside (a former client who'd been incarcerated) — that single relationship became the seed of all subsequent organic spread.
4. **Treat growth as scientific experimentation.** *"Be willing to experiment, be willing to fail, come up with a strategy — it's probably terrible, but you will get data back and then you will be able to reiterate."*
5. **Cult-customer dynamics.** *"Apple doesn't have customers, they have cult members."* When a product genuinely solves a hidden pain point, customers evangelize freely.

## Origin story

Jordan wanted to be a scientist/astronaut as a kid → master's in science → worked on a moon rover and robotics in grad school → graduated to a Fortune 100 corporate research role → found it boring → taught himself to code → moved to San Francisco → freelance software engineer.

**The trigger for Parakeet Chat:** He was finishing a freelance mobile-app project for a client. Showed up to a Zoom call, the client's girlfriend was there in his place — the client had been sent to prison. Jordan stayed in touch via paper letters for years; learned that prison communication and information services were "a massive scam — not very good quality at very high prices." Saw the opening.

The point Jordan emphasizes: this is a **10-year arc**, not an overnight thing. *"It took me 10 years to get to this point. People say an overnight success — no such thing."*

## Failed pivots before traction

- Not framed as pivots, but Jordan references previously made mistakes: *"I had previously made enough mistakes that I didn't make them later on… the reason things worked out is I've made these mistakes 10 years ago."* — counted as the prior decade of unstated failed attempts.

## Lessons

- **"Everything you think about business is wrong" until you've actually done it.** Most beliefs about entrepreneurship aren't grounded in evidence.
- **Validation is a willingness, not a strategy.** *"It's: do you want to validate? Because as soon as you validate, your idea goes from a little thing in your head that you love and is so protected, to the world. And the world is probably going to spit on it… Accept that you must validate, and you must be willing to let your idea die."*
- **Start now with a stupid idea.** *"You need to come up with some stupid idea, an idiotic idea, but everyone tells you it will not work, and just do it right now. Even if you know it's going to fail — good, even better."*
- **The "no overnight success" lesson.** Apparent overnight successes are 10-year arcs you're seeing the final mile of.
- **Word of mouth beats every channel when the product actually works.** This requires the product to be 10x better than alternatives — Parakeet was, vs. the existing prison-services scam landscape.

## Audience signal from comments

- **A "ChatGPT wrapper" critique** (`@FortbloxNET`): *"its another 100 millionth chatgpt wrapper app… why is nobody just using chatgpt itself but pay 10x more for an app that uses chatgpt API?"* — The answer is the closed-ecosystem distribution: incarcerated users *cannot* access ChatGPT directly. But the comment surfaces a real recurring objection about wrapper-style products in general.
- **A "is the prison admin OK with this?" question** (`@Hajjat`) — left unanswered in the interview. Regulatory/permission posture is a real risk surface that wasn't covered.
- **An attempted name-confusion comment** (`@lomotions2001`) describing "ParakeetAI" as an interview-cheating tool — appears to be either a different product or astroturf. Worth flagging if more confusion appears.
- **One AI-generated summary comment** from `@LoggedOutTimer-m9v` — a Gemini auto-summary with timestamped highlights. Useful as a cross-check on the transcript content; the summary is consistent with what's in the transcript.
- **Standard "are these paid actors?" suspicion** (`@polyglotomathotheophilos1941`) but lower-volume than on the Nicole video.
- One commenter found the interview structure annoying: *"He doesn't talk about the app til almost 9 mins in lol"* — a critique of Starter Story format, not the underlying business.

## Citation

- [transcript](../raw/transcripts/2026-04-12_i-made-1-5m-from-an-app-youve-never-heard-of_bq3-qH-CpYQ.md)
- [comments](../raw/comments/2026-04-12_i-made-1-5m-from-an-app-youve-never-heard-of_bq3-qH-CpYQ.md)
- Video: [Starter Story on YouTube](https://www.youtube.com/watch?v=bq3-qH-CpYQ) (uploaded 2026-04-12)

## Related

- [[Indie App Founders]] — primary feed for Monetization (proxy-payer model), Build stacks, Marketing channels (word-of-mouth + referral), Origin stories, Lessons.
