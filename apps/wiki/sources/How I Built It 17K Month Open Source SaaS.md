---
title: "How I Built It: $17K/Month Open Source SaaS"
channel: Starter Story
upload_date: 2026-01-28
founder: Nevo
product: Postiz
url: https://www.youtube.com/watch?v=RPM4ImzcIFc
---

# How I Built It: 17K Month Open Source SaaS

*Nevo — Postiz, an open-source social-media scheduling tool supporting 25 platforms (biggest in category). $17K MRR with 472 subscribers, 3,830 trials since Aug 2025, 21% trial-to-paid, 80% margins, 19% churn (which he's working to lower). Distribution wedge: pure open-source playbook executed at high cadence.*

## Snapshot

- **Product:** Postiz. Schedule posts to 25 social-media platforms (most of any scheduler). Open-source (self-host) + paid cloud version. AI tools (image gen, video gen, text formatting) baked in.
- **Founder:** Nevo. Previously worked at Novu (open-source notification infra), grew them from 0 to 32K GitHub stars over 2 years. Then a year consulting startups on open-source go-to-market. Built Postiz to escape consulting + return to building.
- **Pricing:** SaaS tiers — Standard / Team / Pro / Ultimate. Most users target the Standard plan; upsell via features more than channel limits.
- **Trajectory:** Aug 2025 launch → $17K MRR. 472 subscribers, 21% trial→paid conversion, 80% margins.

## Why open source is the 2026 distribution wedge

Nevo's thesis: AI makes building cheap → market is flooded → **differentiation is brand**, not code. Open-source is one of the few ways for a bootstrapped founder to:

- Introduce your project to millions of developers.
- Get word-of-mouth, blog posts, user-generated content for free.
- Pre-built credibility (live commits, active community).
- High-domain-authority backlinks via open-source directory listings.
- **Optionally** monetize via self-hosting enterprise support (where the real money is, if you want it).

Crucially: **don't try to make developers pay**. They won't. Treat the open-source version as a free tier; the cloud version monetizes the non-dev buyers + teams that want collaboration.

## On copying

- Don't fear someone forking your repo and competing. Nevo has seen multiple competitors fork Postiz, abandon within 2 weeks. *"You are the brand. Anyone competing with you will always be one step behind and probably abandon at some point."*

## Open source launch playbook (5 steps)

### Step 1: Prep your repo like a marketing landing page

- GitHub README *is* your landing page. Treat it that way.
- If you have an alternative ("open-source alternative to Buffer / Hootsuite / etc.") — say so up top. Fastest possible context.
- Add a license (MIT, Apache 2, or AGPL3 — pick deliberately).
- **Create issues in advance** for features you want help building. Devs landing on a repo don't know what to work on; ready-made issues let them say "assign me to this issue" instead of guessing.
- **Open a Discord server.** Devs want chat-based interaction. Copy Postiz's channel layout.
- **Dockerize.** If self-deployment is hard, devs churn. Docker = clone → run → working. Without it, you won't trend.

### Step 2-5: Get traffic — all in the same week

The goal: maximum traffic burst → land on GitHub's trending feed → compounding.

#### Channel 1: Dev.to / Medium / Hackernoon

- Write articles about what you built, how you built it, or "top 10 open-source X in 2026" listicles.
- These platforms feed **Google Discover** — most of Nevo's traffic to these articles comes from Discover, not search. Invest in title + cover image like you would for YouTube.

#### Channel 2: Hacker News Show HN

- Register your HN account ~2 weeks before launch.
- Submit: `Show HN: <project name>` linking to your **GitHub repo, not your main website** — HN's algo prefers repos for OSS launches.
- Open-source is favored on HN; if it lands on the front page, ~10K views.

#### Channel 3: Reddit `/r/selfhosted` (and others)

- This is the one place on Reddit where self-promotion is *expected*. Post your project + every new version.
- Pro tip: use "I" not "we." Down-to-earth, building-in-public tone. Ask for a star at the end.
- Crosspost to `/r/webdev`, `/r/programming`, and AI-niche subs (`/r/localllama`, `/r/aiagent`, `/r/langchain`) when relevant.

#### Channel 4: Lemmy (the underrated alt-Reddit)

- Lemmy is a self-hosted Reddit. *"They're not great at anything else except open source, but for open source, they're crazy. Every time I post, I get at least 100 upvotes."*
- Highly under-used by founders.

#### Channel 5: Everything else you've got

- X, LinkedIn, newsletter — funnel all of it to the GitHub repo, not your website.

All five must hit in the same week to compound onto GitHub's trending feed. Once trending, stars, Discord joins, PRs, forks all rocket upward.

## What developers do for you

Nevo's framing of free distribution:

- **Word of mouth** at companies (a dev mentions Postiz to non-dev colleagues looking for the same problem).
- **User-generated content** on social media — Nevo finds new Postiz posts every day by searching.
- **Code contributions** (faster bug-finding and feature iteration).
- **Blog posts + reviews** — free SEO from third parties.
- **Directory listings** with high domain authority — free backlinks.
- **Credibility for non-devs** — they look at GitHub, see active commits, conclude the product is real.

## Build / ops stack

- **Hosting:** Railway (backend) + Vercel (Next.js marketing site only — backend runs on Railway).
- **SEO:** Semrush + Ahrefs (dashboard tier, $20/mo).
- **Email + transactional:** Resend.
- **Storage:** Cloudflare R2.
- **Short links / affiliate:** Dub.co.
- **Analytics:** Plausible.
- **AI:** OpenAI + Fal.ai (image + video gen).
- **Video conversion:** Transload (~$600/mo, his largest single line item — converts videos to per-platform sizes so posts don't fail).
- **SEO content:** Outrrench, 1 article/day.
- **AI assistant:** Cursor $20/mo.
- **IDE:** WebStorm.
- **Newsletter:** Beehiiv.
- **Customer support:** Discord ($0).
- **GitHub Copilot, Sentry, GitHub Actions:** free for open-source projects.

Margin = ~80%.

## Closing advice

"Learn before you build." Nevo had multiple failed startups before he started reading — *Traction*, Alex Hormozi's *$100M Offers*, Russell Brunson's lead gen. Once he had a foundation, his decisions got smarter. Anti-pattern: starting B2C without understanding distribution. Spend half your time learning, half creating.

## Sources

- [How I Built It: $17K/Month Open Source SaaS — Nevo, Postiz](../../raw/transcripts/2026-01-28_how-i-built-it-17k-month-open-source-saas_RPM4ImzcIFc.md)

## Related

- [[Starter Story]] — channel
- [[Open Source SaaS Launch Playbook]] — primary case study
- [[I Built a Niche App to 9K MRR]] — Jonathan/Chartbrew, second open-source-distribution-wedge source
- [[Reddit Distribution Playbook]] — adjacent (r/selfhosted is a Reddit channel)
- [[Indie App Founders]] — synthesis
