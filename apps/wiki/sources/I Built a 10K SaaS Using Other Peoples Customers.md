# I Built a 10K SaaS Using Other Peoples Customers

*Starter Story interview with Ivan — Macedonian dev-agency owner who built Lancer, an AI agent that automates Upwork job qualification and proposal-writing. $10K MRR in 3-4 months post-launch, zero paid ads. The headline is the "Connector" strategy — identifying one layer above your ICP and turning those connectors into high-ticket affiliates.*

## Overview

Lancer automates the boring repetitive work of finding jobs on Upwork and writing personalized proposals. Built initially as an internal tool for Ivan's agency (MB Masters, 7-figure revenue, 20 employees), then released as a standalone product after a beta with 3 friend agencies closed 3 five-figure clients in 2 weeks.

The substance of the interview: a partnership-driven growth model where you don't try to build an audience or run ads — you find one layer above your ICP and convince *those* people to sell for you.

## Monetization

- **$10K/month MRR** by month 3-4 post-launch.
- **Three-tier subscription:**
  - **Pay-as-you-go: $79/month** for 30 proposals, $2 per extra proposal.
  - **Light: $300/month** for 250 proposals, $1.50 per extra proposal.
  - **Unlimited (launch offer): $500/month.**
- Subscription model, premium pricing for B2B.

## Build stack & tools

- **TypeScript** (frontend + backend) via **Next.js + Node.js** — same stack as Ivan's agency uses.
- **GCP + Firestore** — hosting + database.
- **Open Router** — LLM API routing layer.
- **Hetzner + GCP** — combined hosting for cost optimization.
- **Various proxy providers** — for safe Upwork account connections.
- **Elastic Search** — querying jobs + data storage.
- **Tolt** — affiliate marketing software for tracking + automated payouts.
- **Cursor with Opus 4.5** — "we barely touch any actual programming language" anymore.

## Marketing channels

**One channel: connector-affiliates.** Zero paid ads, zero audience building. Two Upwork coaches drove most of the growth.

## Growth tactics — the Connector Strategy

Worth its own concept page — proposed: `[[Connector Strategy]]`.

The core insight: trying to sell a $200/month SaaS via direct sales means hundreds of one-on-one calls. Convincing **one connector** to bring you 5-20 of their existing customers per month becomes a high-ticket sales call. The economics flip from "thousands of low-stakes pitches" to "dozens of high-stakes pitches."

### What makes a good connector?

- Has a network of YOUR ICP (paying customers, not just followers).
- Commands trust and respect within that network — referrals from them carry weight.
- Strong sales ability is a bonus, not a requirement.

For Lancer's ICP (Upwork freelancers/agencies), the connectors are **Upwork coaches**:

- Each coach has 5-20 paying clients/month paying them $600-1,000 to help win Upwork jobs.
- Their Upwork profiles already have great reviews → they're trusted authorities.
- Lancer is a natural upsell to their coaching customers.

### 5-step playbook

1. **Define your ICP.** Specifically: who self-onboards easily + doesn't churn? For Lancer, agencies > freelancers (higher volume of proposals + lower churn).
2. **Find the connector layer.** One step above the ICP. Who has a network of these customers + commands their trust?
3. **Send personalized pitches.** Deeply researched, reference their work. A long Loom video referencing their content > a generic cold email. Closing one connector justifies effort that wouldn't make sense for a single subscriber.
4. **Negotiate commission structure.** Standard 20-30% lifetime commission. Optionally pay upfront. Specifics vary based on connector size, social media presence, existing competitor agreements.
5. **Track + automate payouts.** Tolt (affiliate marketing software) handles the operational complexity.

### Lancer's specific commission structure

- **30% lifetime commission** if connector signs + onboards a client themselves.
- **20% lifetime commission** for plain referrals.

### How Ivan landed his two connectors

- **First coach:** intro through a beta user who already worked with him. Just demoed the product.
- **Second coach:** cold LinkedIn outreach + "offered him $1,000 to jump on a call with me — essentially paid him to be our user." Paying for the meeting itself was the unlock; once he saw the product, he became an evangelist.

### Adjacent observation about AI agents

Ivan's meta-thesis: "Every platform with a huge user base is something you can automate and build something on top of." Upwork is just one example; Fiverr, Pinterest, Poshmark, LinkedIn, Photoshop all have similar opportunity surfaces. AI agents that automate platform-specific tedious work is an emerging app category worth tracking across future ingests.

## Origin story

- Ran MB Masters, a TypeScript dev agency for 5 years. Grew to 20 employees, 7-figure revenue.
- Upwork was the agency's primary client acquisition channel.
- Built Lancer initially as an internal tool to automate the agency's Upwork bidding.
- 3-friend beta test closed 5-figure clients within 2 weeks → validated as standalone product.

## Failed pivots before traction

- **Debated going all-in on AI products when OpenAI first released their API.** Stuck with the dev agency instead. In retrospect: "probably the wrong approach since the problems you get to solve when building and growing a software product are so highly leveraged."
- **The agency itself wasn't a failure** — it made significant money. But it had a hard ceiling and lacked the high-leverage skill development that product building offers.

## Lessons / what they'd do differently

- *"Start building software products right there and then."* Ivan delayed jumping in to optimize for income security via the dev agency. The agency made money but capped his learning.
- **"The problems you get to solve when building software are highly leveraged and applicable to almost any online business. Mastering them would be worth more than any income you can generate in a year or two — even six-figure salaries."**
- **"We are still very early in this tech revolution."** Decades of opportunity ahead; the time to start is now.

## Citation

- [transcript](../raw/transcripts/2026-03-08_i-built-a-10k-month-saas-using-other-people-s-customers_LKARRA0MvY4.md)
- Video: [Starter Story on YouTube](https://www.youtube.com/watch?v=LKARRA0MvY4) (uploaded 2026-03-08)

## Related

- [[Indie App Founders]] — primary synthesis feed.
- [[Starter Story]] — the channel.
- *Candidate new concept page:* `[[Connector Strategy]]` — the one-layer-above-ICP affiliate model.
