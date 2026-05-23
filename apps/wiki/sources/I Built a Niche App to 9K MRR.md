# I Built a Niche App to 9K MRR

*Starter Story interview with Jonathan Fishner — co-founder of Chartbrew (and ChartDB), an open-source database visualization tool for developers. $9K MRR with 250K developers using the product and 21K GitHub stars. Headline: Hacker News "Show HN" front-page launch + freemium-to-paid open-source dynamics.*

## Overview

Chartbrew is an open-source self-hosted DB visualization tool — developers install it locally, point it at their database, get charts. Monetization happens via the paid cloud-hosted version (Chartbrew Cloud) that handles real-time collaboration and team features.

The product launched 16 months ago after a pivot from a more ambitious "SQL + AI database client" that needed credentials, software install, and trust — too much friction. ChartDB (the spinoff product mentioned) reduced to one focused thing: paste a JSON query result → get a visual database schema diagram. Easy to demo, no install required, "wow effect" immediate.

## Monetization

- **$9.4K MRR** at time of interview.
- **Open-source self-hosted free**, paid cloud-hosted version is the monetization.
- **21K+ GitHub stars** on Chartbrew (the open-source repo).
- **250K developers** have used the product (mostly free, via the open-source distribution).

The freemium-to-paid SaaS pattern: developers find via GitHub / Hacker News → use the open-source self-hosted version → eventually need team features (real-time collaboration) → upgrade to paid cloud.

## Build stack & tools

A developer-facing modern stack:

- **React + Vite** — frontend.
- **Node.js** — backend.
- **Tailwind** — styling.
- **React Flow** — canvas for entity-relationship diagrams.
- **Claude Code (Max plan, $200/mo)** — primary dev tool.
- **Tricom (compliance, $500/mo)** — SOC 2 / ISO 27001 compliance automation (big clients started requesting it).
- **ChatGPT + API ($70/mo total)** — AI assistant features.
- **AWS ($600/mo)** — cloud hosting.
- **Better Analytics ($25/mo)** — own analytics.
- **Framer ($30/mo)** — marketing website.
- **Stripe** — billing.
- **Crisp** — user chat.
- **Ahrefs** — SEO research.
- **Resend** — transactional email (referenced — used for signup emails).

## Marketing channels

**Hacker News "Show HN" front-page launch** was the unlock. Three weeks of development → prepared launch → posted as "Show HN" → hit front page → thousands of developers landing on the product same day.

Other ongoing channels:

- **GitHub stars + open-source visibility** — the product is discoverable through GitHub search and open-source directories.
- **Reddit self-hosted subreddits** — where developers searching for self-hosted alternatives congregate.
- **Internal team sharing** — when one developer at a company uses Chartbrew, they show it to the team.

## Growth tactics — Jonathan's developer-tools playbook

If a developer was starting over building dev tools today:

1. **Be the user / build for yourself.** You see the value right away; you understand the workflow because you've experienced it.
2. **Design for constraints, not for ideal.** Developers prefer self-hosted tools they can test locally without signup walls. Reduce friction aggressively — Chartbrew has no signup required, no sales calls, no credentials needed.
3. **Start with a wedge, not the full vision.** Begin with the minimal thing people will appreciate immediately. The original SQL+AI database client failed because it required too much trust upfront. ChartDB reduced to one thing.
4. **Let usage lead monetization.** Don't guess where to charge. Watch how customers use the product over time; their patterns reveal what they'd pay for (e.g., team collaboration emerged organically as the paid hook).
5. **Market where your ICP lives.** Don't invent new channels. For developers: GitHub + Hacker News + Reddit self-hosted subreddits + internal team referrals.

### What worked about the Hacker News launch specifically

- **Open-source positioning.** Developers can test with no signup; lowers the trust barrier.
- **Unique product wedge.** Something they hadn't seen before. Visual DB schema generation was the specific surprise.
- **Front-page upvotes compound.** Once on front page, more developers see it, upvote, and the cycle continues for a day or two.

## Origin story

Jonathan and co-founder started building Chartbrew 16 months ago. Initial direction (SQL+AI database client) didn't get adoption because of trust/install friction. **Pivoted to ChartDB** — paste a query, get a visual chart — and that's the version that worked. Same team, narrower wedge.

## Failed pivots before traction

- **The original SQL+AI database client.** Required credentials, software install, deep trust from engineers. Too much friction; "had a big stop because people don't really adopt that." Pivot to visualization-only was the wedge.
- The interview frames this as "we had a big stop" — explicit acknowledgment that the first direction failed before they found the angle that worked.

## Lessons / what they'd do differently

- *"Pick one core value and defend it aggressively."* When they doubled down entirely on making database visualization obvious and ignored everything else, things started working.
- **The "one wedge" doctrine.** Developers want one thing done well, not five things done okay.
- *"You can start with one wedge and do one thing really well. Like database visualization, which is not something that I even knew was a product before."* — Pat Walls's reaction. The lesson: niching down enough to be the obvious winner in a small category beats trying to be a generalist in a big one.

## Citation

- [transcript](../raw/transcripts/2026-02-25_i-built-a-niche-app-to-9k-mrr_7vz6b_Ohdl0.md)
- Video: [Starter Story on YouTube](https://www.youtube.com/watch?v=7vz6b_Ohdl0) (uploaded 2026-02-25)

## Related

- [[Indie App Founders]] — primary synthesis feed.
- [[Starter Story]] — the channel.
- *Candidate concept page for next synthesis-review:* developer-tools-specific dynamics (Hacker News launch + open-source freemium + GitHub discoverability) are distinct enough that a focused "Open-Source Developer Tools Playbook" concept page could be justified if a 2nd source lands. Currently 1 explicit source; deferred.
