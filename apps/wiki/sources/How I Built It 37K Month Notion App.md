---
title: "How I Built It: $37K/Month Notion App"
channel: Starter Story
upload_date: 2024-11-07
founder: Julien Nom
product: NotionForms (notionforms.io)
url: https://www.youtube.com/watch?v=WuzxmeUP6ro
---

# How I Built It 37K Month Notion App

*Julien Nom — 28-year-old French founder built **NotionForms (form builder for Notion users)** to **$37K MRR / 100K registered users**. Built the **MVP in 6 days** when Notion released their official API. **Cloned Airtable's form feature for Notion users.** Strong reinforcement for [[Build on Growing Platforms Playbook]] (Notion — 7th platform-extension case study). Built MVP fast, spammed all Notion communities (Reddit + Facebook groups). **The novel "form-as-viral-distribution" mechanic**: users build forms with NotionForms and share them with end users (who see the "Built with NotionForms" backlink) → **the product itself becomes the distribution channel via embedded backlinks** in user-generated content. Reuses same PHP/Laravel stack for 10+ years to maximize build velocity. $37K MRR / 3 employees + 1 part-time / $3K/mo Google Ads + $5K/mo salaries.*

## Snapshot

- **Founder:** Julien Nom. 28. French. Software engineer at Amazon, 3-hour daily commute → side-project time during commute.
- **Product:** NotionForms — form builder for Notion users. Notion didn't have forms; Airtable did. Julien cloned the Airtable feature into the Notion ecosystem.
- **Pricing:** Subscription. Used to be cheaper; iteratively raised price + added more expensive tiers.
- **Trajectory:** **MVP in 6 days** in 2021 → 100K registered users → **$37K MRR**. Quit job to go full-time after the first year.
- **Costs:** ~$5K salaries (3 FT + 1 PT) + ~$1K servers + ~$3K Google Ads + ~$2K freelancers/month.

## The "build on a platform at API-launch moment" pattern

The cleanest "ride the platform's API release wave" articulation:

> *"I was a Notion user for 2-3 years. I really loved the product. And one day Notion finally released their API, which meant that anyone could build integrations and products on Notion. **I just decided to copy a feature that another database-like product named Airtable had — which were forms. I just spent 6 days working on it, creating a small MVP. Timing was important — and it really helped going on the project.**"*

The mechanism: **the moment a major platform releases its API, the first wave of integration-builders has 6-12 months of low-competition opportunity**. Julien's 6-day MVP captured that window for Notion forms.

Strong reinforcement for [[Build on Growing Platforms Playbook]] — 7th platform-extension case study (Notion).

## "Cannibalize part of an existing community"

Julien's framing of why platform-extensions work:

> *"Building on one platform is easier. You don't have to build the community around it — you can kind of cannibalize part of it and try to solve a sub-issue. Notion already had a huge community — people were really fans of the product, they had a huge subreddit, tons of Facebook groups."*

The mechanism: **launch into an existing platform community, not into the void**. Notion's existing fans become your potential users before you've sold anything.

## "Spam all the Notion communities"

The launch tactic:

> *"I published the project and then I just spammed all the Notion-related communities I could find online. Obviously there is Reddit — which is always a big one for this kind of products. They have a subreddit dedicated to it. People that are really fond of the product so they're curious about discovering new things around it. **Usually people on Reddit don't like links being posted, but because the product was so new and entirely free — there was not even monetization in it — they were kind of OK with me doing that. I was able to get quite a lot of users pretty fast.**"*

The mechanism: **a free + new + platform-extension product is exempt from Reddit's anti-promo rules** in the relevant subreddit. Use the window before you turn on pricing.

## The "form-as-viral-distribution" mechanic (novel)

The single most powerful growth lever:

> *"As people started using it, they were building forms with NotionForms and they were sharing the forms — because that's the purpose of a form builder, you share it, you embed it on your website. **Because of this, people who fill the form get to see what you built. It's easy for you to just add a link back to your product. That becomes viral — because the more users you have, the more people see your product, and then the more users you have.**"*

Same insight as Lucas Herman / Stage Timer (Dropbox-style "logo on every shared timer link"). The product itself is the distribution channel via user-generated artifacts.

Worth flagging: **for product categories where users create artifacts to share with others (forms, timers, surveys, calendars, signatures, decks), the embedded-backlink mechanism is a structural viral loop**.

## Pricing iteration: "kept raising prices, no conversion impact"

> *"Pricing is super hard — you don't want to be too expensive but of course you want to make as much money as you can. So I just looked at all the form builders out there and thought: 'this is a new product, I have 1/10 of all the features they offer, so I need to be cheaper than all of them.' **Over time I experimented a bit — I tried increasing the price slightly, I saw it didn't really have any impact on conversion, so I did it again.**"*

The mechanism: **iterative-price-increases-until-conversion-impact = the right price**. Same insight as Dmytro/Screenshot.one's $5 → $17 pricing arc and multiple other founders' raise-prices learnings.

## "Build in PHP/Laravel for 10 years, reuse the same code"

The unsexy stack-loyalty advantage:

> *"The best way of doing this as a technical person is to focus on the product, not the technology. **I've been using the exact same stack for the past 10 years — pretty much since I started coding. I'm actually using PHP with this framework called Laravel that a lot of developers like to make fun of. Now I'm super proficient with it. I have tons of small pieces of code I can reuse from one project to the other, and that really saves tons of time.**"*

The mechanism: **stack mastery > stack chasing**. 10 years in Laravel = 10× faster builds vs. learning the trendy framework. Adjacent to Lane Wagner (Boot.dev — Go for 10+ years), Angus Chang (Kotlin), Lucas Herman (Vue.js for 10+ years).

Same insight at multiple sources: **AI tooling magnifies the advantage of stack mastery** because AI completes best on libraries you already know deeply.

## "Public roadmap with feature voting" (community-driven product)

Julien's product-development discipline:

> *"Really since the beginning I've only built what people ask me to build. We have tons of buttons within the product where people can click to report a bug, leave us feedback, suggest a feature, or just talk to us. **We use a product called feature.base for a public road map where people can see what's going to be built next.**"*

The mechanism: **public feature voting = product-market-fit signal + community-engagement mechanic**. Users vote for what they want; you build the top-voted; they become evangelists. Adjacent to Erikas's features.vote.

## Build stack

- **Backend:** PHP + Laravel.
- **Frontend:** Vue (Nuxt).
- **Database:** PostgreSQL.
- **Hosting:** AWS.
- **Billing:** Lemon Squeezy.
- **Analytics:** Amplitude.
- **Support chat:** Crisp.
- **Error tracking:** Sentry.
- **Roadmap:** features.vote (was: feature.base).
- **AI IDE:** Cursor (recent addition, "literally speeding up my work by 2×").

## Cross-source connections

- **7th source for [[Build on Growing Platforms Playbook]]** (after Andy/Airtable, Pontus/Cursor, Eyal+Yali/Zillow, Steve/Google Play, Leandro/Workspace, Erikas/Shopify, Julien/Notion).
- **"Form-as-viral-distribution"** mechanic = product-as-distribution-channel pattern. Same insight as Lucas/Stage Timer's logo-on-shared-link. Possible synthesis bullet on "viral-loop-via-user-generated-artifact-embedding."
- **Reinforces "stack mastery > stack chasing"** alongside Lane Wagner, Angus Chang, Lucas Herman, multiple others. Possible synthesis bullet.
- **Reinforces [[Side-Project Marathon Playbook]]** — built during 3-hour daily commute on his way to/from Amazon job.
- **Reinforces "iterative price increases until conversion impact"** alongside Dmytro/Screenshot.one and multiple others.
- **Public feature voting via features.vote** — tool reuse across Julien + Erikas.

## Sources

- [How I Built It: $37K/Month Notion App — Julien Nom / NotionForms](../../raw/transcripts/2024-11-07_how-i-built-it-37k-month-notion-app_WuzxmeUP6ro.md)

## Related

- [[Starter Story]] — channel
- [[Build on Growing Platforms Playbook]] — Notion-extension variant
- [[Validated But Better Thesis]] — adjacent (cloned Airtable forms for Notion)
- [[Indie App Founders]] — synthesis
