---
title: "How We Built It: $900K Open Source SaaS"
channel: Starter Story
upload_date: 2025-08-16
founder: Mark + Julia (husband-and-wife co-founders)
product: Papermark
url: https://www.youtube.com/watch?v=F8i0kkrQ8_o
---

# How We Built It 900K Open Source SaaS

*Mark + Julia — husband-and-wife duo built **Papermark, an open-source DocSend alternative**, to **$75K MRR / approaching $1M ARR** in **1.5 years**. **Started literally as a single tweet** — Mark posted "I'm going to build an open-source alternative to DocSend" → 40K views in hours → built MVP over the weekend → launch tweet got 100K views → first paying customers came asking to give money for the hosted version. Open-core model: self-hosted free, paid cloud, enterprise license. **7K GitHub stars, 60 contributors, 30K users, 800K document views**. Third open-source SaaS source on the channel, strongly reinforces [[Open Source SaaS Launch Playbook]] alongside Nevo/Postiz and Jonathan/Cal.com.*

## Snapshot

- **Product:** Papermark — open-source DocSend alternative. Document analytics + sharing platform. Turn documents into links, share with password protection + watermarks, get analytics on who viewed what for how long.
- **Founders:** Mark + Julia. Husband-and-wife duo. Julia had zero coding experience before this — taught herself by building on top of existing open-source.
- **Pricing:** Self-hosted free / hosted cloud paid / enterprise license (open-core model).
- **Trajectory:** Tweet (40K views) → weekend MVP → Monday launch tweet (100K views) → first paying customers in days → **$20K MRR after year 1 → $75K MRR mid-year 2 → approaching $1M ARR**.
- **Key numbers:** 30,000 users, ~1,000 customers, 60 contributors, 7,000 GitHub stars, 800,000 document views (north-star metric).

## "Papermark started as a tweet"

The origin in their own words:

> *"It started as a tweet. I pushed out a tweet and basically said like 'I'm going to build an open source alternative to DocSend' and it went just like crazy. Within a couple hours it got like 40,000 views. Lots of people mentioned that they would love to see this as an open source project. So over the weekend, I actually built the first MVP, the first version that was usable and pushed out on Monday the launch tweet and it got like 100K views. And then soon after their first customers came and were asking 'Can we give you money to buy the service?'"*

The pattern: **stated intent goes viral → demand validates instantly → MVP shipped before momentum dies → paying customers self-select in within days**. Three-step compression of the standard build-validate-launch cycle into one weekend.

## Why open-source was the right bet

Mark's 4 reasons:

### 1. Highly defensible

> *"You have nothing to hide behind. You essentially give away the core product for free. There's no need for anyone else to build the same project and charge anything for it because it's essentially already as low as it can get."*

The moat is *not* the source code (which is free) — it's the hosted service, enterprise relationships, and community gravity.

### 2. Zero barrier to entry → scalable

People come to the project every day. Some self-host. Some contribute. Some convert to paid cloud because they don't want to deal with hosting overhead. Each path adds to the funnel.

### 3. Community-driven R&D velocity

> *"Incumbents only have employees that maintain the software. We have the community looking through the projects, monitoring it, seeing where they can contribute new features. If they find issues, they can immediately swoop in and provide a solution. The velocity with the community is just immense."*

This is the key competitive lever against legacy incumbents — DocSend itself has been around 10+ years but "doesn't innovate anymore."

### 4. Auditable / high trust

For enterprise/finance customers, **the code can be audited by any third party**. No need to grant access for security review.

## Where to find open-source business opportunities

Mark's framework:

> *"With the era of AI, founders can target much smaller niches and like smaller markets. The kind of key markets that I see today that are being rebuilt is anything that has to do with like a CRM. They have become so large that the software itself is very complex and they try to do this one-size-fits-all. Why not build a very targeted CRM for veterinarians or office building managers that have a very specific use case?"*

The pattern: find a vertical/niche where the incumbent is too generalist for the market, build the **simple open-source vertical-specific version**.

Plus the binary question:

> *"Think to yourself: is there an open source alternative? Does it make sense to build an open source alternative? Is the market massive? Is there enough room for other players?"*

## Growth mechanics

- **Open-source IS build-in-public.** *"Building in public with open source is extremely natural because you have nothing to hide behind. There's no downside to sharing the small progress even that you're making."*
- **Hacktoberfest participation** — month-long open-source hackathon brought community surge.
- **Ship faster than incumbents** — customers notice the shipping velocity gap, switch to feature-parity-plus.

## The Julia path: from zero-coding to co-founder

> *"From my experience, I didn't know how to code at all and I decided okay I'm going to build the first project. I took existing open source to build on top of and then what I built I also made open source and I feel so much push and support from the open source community."*

Open-source community as **on-ramp for non-coders** to enter SaaS founding. Distinct from the AI-as-builder posture (Cursor / Claude Code / Lovable) — Julia explicitly attributes her ability to ship to the open-source community's mentorship and contribution support.

## Build stack

- **Two Next.js projects:** marketing site + app.papermark.com.
- **Language:** TypeScript.
- **AI IDE:** Cursor (Mark mentions it as standard).
- **Hosting:** Vercel.
- **Database:** PlanetScale (Postgres).
- **Background jobs:** Trigger.dev.
- **Email:** Resend ("fan favorite these days").
- **Payments:** Stripe.
- **Code hosting:** GitHub.

## Cost structure

- **~80% on freelancers + founder salaries.**
- **~15% on marketing/growth experiments.**
- **~5-6% on tools.**

## Closing advice

Mark's:

> *"Being an open-source alternative to any big incumbent isn't a sure-fire success. You need to reach at least feature parity with the existing tools in the market and then you need to out-ship them. You want to become the clear successor to the incumbents, not just be an alternative that's also there. And you need to turn that excitement around open source into product momentum. So convert them into paying customers or even users of your tool."*

Julia's:

> *"If you want to try open source and see really what it is, you need to jump into it. Just do it open source from the beginning. Try to be part of the community. Help people contribute and they will do the same."*

## Cross-source connections

- **Third open-source SaaS source** on the channel alongside [[How I Built It 17K Month Open Source SaaS]] (Nevo/Postiz) and [[I Sold My Company]] (Jonathan/Cal.com). Solidifies [[Open Source SaaS Launch Playbook]] as a 3-source concept.
- **Reinforces [[Build in Public Playbook]]** — open-source IS build-in-public by definition.
- **Tweet-as-launch case study** — alongside Mark/design agency, Loic, Marc Lou, Rob Hallum. Reinforces audience-as-moat thesis (Mark already had Twitter following).
- **Reinforces [[Validated But Better Thesis]]** — DocSend is the validated incumbent, Papermark is the simpler open-source alternative.
- **Husband-and-wife co-founder team** — distinct case study among solo and tech-founder pairs.

## Sources

- [How We Built It: $900K Open Source SaaS — Mark + Julia, Papermark](../../raw/transcripts/2025-08-16_how-we-built-it-900k-open-source-saas_F8i0kkrQ8_o.md)

## Related

- [[Starter Story]] — channel
- [[Open Source SaaS Launch Playbook]] — primary case study
- [[Build in Public Playbook]] — adjacent mechanism
- [[Validated But Better Thesis]] — adjacent thesis
- [[Indie App Founders]] — synthesis
