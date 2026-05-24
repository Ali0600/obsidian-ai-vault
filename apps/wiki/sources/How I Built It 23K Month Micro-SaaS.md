---
title: "How I Built It: $23K/month micro-saas"
channel: Starter Story
upload_date: 2025-08-13
founder: Andy Cloak
product: Data Fetcher
url: https://www.youtube.com/watch?v=NvtsM8Nk72c
---

# How I Built It 23K Month Micro-SaaS

*Andy Cloak — London-based solo founder built **Data Fetcher, an Airtable extension** that connects Airtable to any API. **$23K MRR, 600 paying customers, 5 years in**. Pure micro-SaaS playbook: **find a growing platform**, build the missing tool on its marketplace, ride the platform's distribution. **Borrowed pattern**: copied "API Connector" (a Google Sheets add-on with 100K users) into Airtable. **6-step framework for finding $20K/mo micro-SaaS opportunities** on growing platforms. 85% margins. Strong case study for [[Build on Growing Platforms Playbook]] (new concept).*

## Snapshot

- **Product:** Data Fetcher — Airtable extension. Connects Airtable to any API (Facebook Ads, Google Analytics, custom APIs). Scheduled automatic data pulls.
- **Founder:** Andy Cloak. Solo founder. Lives in London. Background: engineering at university → freelance React developer → multiple side-launches → first SaaS success (a TikTok influencer directory, sold for a few thousand $) → Data Fetcher.
- **Pricing:** Implicit — 600 paying customers across ~$23K MRR (~$38 average rev/customer).
- **Trajectory:** 5 years in → $1K MRR after months → $3K MRR after year 1 → $10K MRR after year 2 → $20K MRR after year 3 → $23K MRR now.
- **Costs:** $2,500/mo hosting (biggest cost), $1,000/mo SaaS tools, $150/mo coworking. **85% margins.**

## The platform-extension origin

Andy was running an IPO newsletter using Airtable to manage financial data. Realized **connecting any API to Airtable was painful**.

Then saw the precedent:

> *"I saw a very similar add-on for Google Sheets called API Connector and they were doing super well. They had like 100,000 users and seemed to be smashing it. Kind of the perfect lifestyle business. Having run into this problem on Airtable before, I thought: could I build this for this new platform that's taken off?"*

Airtable had **just launched their marketplace** — perfect timing window. Andy validated by reading Airtable forums to find the actual pain points users were facing.

## The 6-step framework for finding $20K/mo micro-SaaS opportunities

The full Andy framework (a new playbook worth its own concept page):

### Step 1: Find a growing platform

Use [Exploding Topics](https://explodingtopics.com/) to identify platforms in early-growth phase. Airtable, Notion, Figma, etc. — platforms where the user base is still expanding and the marketplace is still under-served.

### Step 2: Find a pain point on that platform

Look in:
- Platform forums.
- Reddit.
- Twitter.

You want the use case people are openly complaining about.

### Step 3: Borrow a proven add-on/pattern from a more established platform

For Andy: Google Sheets had "API Connector" → Airtable needed the equivalent. **Borrow the proven UX**, make it feel native to the new platform.

### Step 4: Check you can integrate

- Is there a public API?
- Is there a marketplace?
- Is there an extension SDK?

Without integration paths, the opportunity is dead.

### Step 5: Napkin math the opportunity

- How many users does this platform have?
- How common is this problem?
- How much are people willing to pay? (Use the established platform's price points as anchors — assume rough parity on the growing platform.)

### Step 6: Assess "will the platform crush you?"

The single hardest step. You're predicting whether the platform itself will absorb your feature into core:

- Read the platform's public roadmap.
- Read support forums for hints.
- Ask: how "native" does my tool feel? (More native = higher crush risk.)

Data Fetcher sits in a sweet spot between Airtable's scripting (technical) and Airtable's no-code imports (limited) — flexible enough that Airtable is unlikely to build it into core.

## Pros and cons of building on a growing platform

**Pros:**
- **Distribution** — marketplace gives you a steady stream of qualified leads.
- **Trust** — platform approval transfers credibility.
- **Sweet-spot opportunity size** — big enough to change your life financially, small enough that VCs don't pile in.

**Cons:**
- **Platform risk** — your tool could become redundant overnight if the platform absorbs the feature.

## What's hot for building on right now (Andy's picks, mid-2025)

1. **Notion** — "not the newest tool, but still growing like crazy, and the API is relatively new. Opportunities around automation, reporting, getting data in and out of Notion."
2. **Figma** — "loads of little opportunities with things like exporting Figma to Webflow / Framer / whatever CMS or web design tool."
3. **NOT ChatGPT / Claude** — "everyone and their dog is building for ChatGPT and Claude. So much competition. You're better off trying to use those tools to superpower your business and your tool."

## Growth mechanics

Pure content marketing + integrations focus:

- First customers from being early on Airtable marketplace.
- Spotted repeat use cases / repeat APIs people were connecting to.
- Wrote blog posts + YouTube videos around those use cases.
- Built no-code integrations for less-technical users → unlocked next tier of growth.
- **Rinse and repeat for years.**

## The "Claude as business coach" mechanic

Andy's actual quote on staying focused:

> *"Over the few years, I've wasted probably 6 months trying to launch side businesses. Each time, the thing that I tell myself is that it was because of platform risk or market saturation. But really, it was cuz growth had slowed and I was getting bored and losing motivation. What I do now, it's a bit weird, but I use Claude as kind of like a business coach. Every time I start to get distracted or I'm not working hard enough, I literally go to Claude and I say, 'Be my business coach and make me focus on the thing that's working and talk me out of trying to launch something new.' And I'm embarrassed to say that it actually works pretty well."*

Novel use-case for LLMs — not for code, but for **focus discipline against shiny-object syndrome**. Worth flagging as a meta-pattern.

## Build stack

- **Extension:** TypeScript + React + Airtable's extension SDK.
- **Back end:** TypeScript + Postgres + GraphQL + Node.
- **Front end / marketing site:** Next.js + Tailwind + Shadcn.
- **Hosting:** Heroku (API + DB), Hatchbox (workers — low-cost).
- **Customer support:** Help Scout.
- **Email:** Fastmail.
- **Analytics:** Plausible.
- **Email newsletter:** Mailerlite.
- **Revenue analytics:** ChartMogul.
- **Project mgmt / roadmap / content pipeline:** Airtable itself.

## Closing advice

> *"I'd tell young Andy to do proper user testing. Do it early and do it often because I wasted almost an entire year without ever speaking to the people that are using what I'd built. In one afternoon, I found all of these UX issues and solving those increased the revenue, increased the usage, increased everything almost overnight."*

The user-research lesson — strongly aligns with Bhanu (SiteGPT), Roman (Goji Berry), Anish (Save Wise), and other founders on the channel who broke through by talking to customers.

## Cross-source connections

- **New concept candidate: [[Build on Growing Platforms Playbook]]** — Andy's 6-step framework is novel and well-articulated. Also reinforced by Steve/Joinable (Google Play), Eyal+Yali/Prop GPT (real estate platform), and historically by Pontus/Cursor Directory (built on Cursor's marketplace momentum).
- **Reinforces [[App Cloning Playbook]]** — Andy explicitly cloned "API Connector" (Google Sheets) into Airtable. Same mechanic, different platform.
- **Reinforces "AI-as-builder posture"** — uses Cursor for code, Claude as business coach. Novel "Claude as business coach" mechanic worth noting.
- **Reinforces [[Validated But Better Thesis]]** — proven pattern (API Connector) + better fit (native to growing platform).
- **Lifestyle business pricing** — 85% margins, 600 customers, solo founder. Classic micro-SaaS economics.

## Sources

- [How I Built It: $23K/month micro-saas — Andy Cloak, Data Fetcher](../../raw/transcripts/2025-08-13_how-i-built-it-23k-month-micro-saas_NvtsM8Nk72c.md)

## Related

- [[Starter Story]] — channel
- [[Build on Growing Platforms Playbook]] — primary case study
- [[App Cloning Playbook]] — adjacent
- [[Validated But Better Thesis]] — adjacent
- [[Indie App Founders]] — synthesis
