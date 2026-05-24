---
title: How I Used Reddit To Build a $25K/Month Business
channel: Starter Story
upload_date: 2025-08-09
founder: Anish
product: Save Wise
url: https://www.youtube.com/watch?v=3X4VneEHvig
---

# How I Used Reddit To Build a 25K Month Business

*Anish — solo-founder built **Save Wise, a credit card points + airline miles platform** to **$25K MRR in 15 months**. Tech veteran (Microsoft, Instagram, Foursquare, Dropbox) → quit to scratch his own itch (stacking deals, coupons, promo codes, credit card points manually was too painful). **Product Hunt / Hacker News / Indie Hackers all flopped** (95% bounce rate). Cold outreach to 300+ influencers got **1 reply**. Then pivoted to **Reddit + Facebook groups** of users (not builders) — broke out via a viral Facebook post in "Rakuten Stacks" → 1,500 visitors → flywheel began. **97% of revenue is lifetime plans, not subscriptions**. **5-step Reddit + Facebook playbook**. Strongly reinforces [[Reddit Distribution Playbook]] + the "consumers hate subscriptions" pattern from Praneeth/Rabbit Holes.*

## Snapshot

- **Product:** Save Wise — credit card points + airline miles platform. Stacks Rakuten + American Express offers + promo codes automatically for what you're already buying.
- **Founder:** Anish. Solopreneur. Background: Microsoft, Instagram, Foursquare, Dropbox.
- **Pricing:** Pro plan (initially subscription) — but **97% of revenue is lifetime plan** after customers self-requested it.
- **Trajectory:** 15 months to **$25K MRR**. Tens of thousands of users, ~1,500 paying customers.
- **Built it because:** "If nothing else, this is a thing that I would want."

## The failed launches — and the strategy pivot

Anish's documented failures before finding the channel that worked:

> *"I posted on Product Hunt. I posted on Hacker News. I posted on Indie Hackers. And I actually got tons of traffic and then quickly realized that none of those people stuck. I think the bounce rate was like 95-96%. I got none of the feedback that I was actually looking for."*

> *"Then I thought, I need to reach out to influencers and creators and people who have big audiences that can really push my product for me. I probably sent 300, 400 different emails and messages. I got a single email back out of all of those. Nobody who has an audience or influence cares about a product that is not ready and is still looking for feedback."*

The lesson: **builder communities are the wrong place for consumer products**. Indie hackers care about how you built it, not whether they need it. Cold outreach to influencers fails on unfinished products.

## The pivot: Reddit + Facebook groups of *users*, not *builders*

> *"Focus on subreddits that were more related to using products rather than building products unlike the indie hackers and the SAS subreddits. Focus on the Facebook groups where people organized around travel and credit card points and things like that."*

This is the critical insight — **distribution channel must match the customer, not the channel the founder happens to live on.**

## The 5-step Reddit + Facebook groups playbook

### Step 1: Brainstorm 5-15 keywords/interests/demographics

Who are your target users actually interested in? What words do they use? Anish's tool: **Map of Reddit** — enter a single subreddit (e.g. credit cards) and it visually maps all related subreddit communities. Let you traverse the network of adjacent communities to find ones you wouldn't have searched for.

### Step 2: Lurk before posting (most important step)

> *"When you join these Reddit and Facebook groups, do not initially post in those groups. Pay attention to what the kinds of things people were talking about. How were they talking about them? That gave me a really good way to brainstorm what was the way to actually enter into the conversation rather than just heavily promoting and advertising my product because that was simply not going to work."*

### Step 3: Identify the goal for each community

What do you want out of *this specific community*? Could be:
- Understanding what other products people use.
- Understanding what problems people have.
- Getting people to try your product.

The goal heavily influences how you post.

### Step 4: Start in the comments before top-level posts

> *"Starting in the comments is a very low-risk way of figuring out is this type of stuff you're saying or asking actually resonating with the community. Once you feel like you're starting to gain traction in a Facebook group or a subreddit, then you can gradually work your way to a top-level post."*

For Reddit specifically: many subreddits have **weekly Q&A threads** where you can drop a link in the comments. Anish did this every week for 3.5 months, gathered feedback, built features people asked for, *then* messaged the moderator to ask permission for a top-level post. The moderator-approved top-level post **blew up**.

### Step 5: Set up F5bot keyword alerts

For when people mention your product or topic areas in real-time. Email alerts → respond fast → gather feedback or offer help.

### And: be aggressively helpful

> *"There are so many people out there looking for advice, looking for opinions from people who are not necessarily experts, but just know a little bit more than them. Once I figured out a way to just organically and naturally be helpful by giving tips to people on how to earn credit card points online, which is again very related to my product, that then earned me the right to also mention my product in some of these comments and posts."*

The Reddit-as-store mechanic: **earn the right to mention your product by being useful first.**

## The breakout Facebook post

Anish found a Facebook group called "Rakuten Stacks: How to Double-Dip with Rakuten" with thousands of people **manually compiling these offers in spreadsheets**.

He wrote a SQL query that pulled the entire list automatically from his product's database, exported to a Google Sheet, and posted it in the group with a link to his website at the bottom.

> *"I had over 1,500 people visit the website just from posting this spreadsheet in this Facebook group."*

The mechanic: **manually doing the thing the group is gathering to do** (then giving away the result for free + linking your product as the source) is the cleanest distribution play possible. Solves their pain immediately AND demos the product.

## "Consumers hate subscriptions" — the 97%-lifetime-plan finding

> *"I learned consumers hate subscriptions. I initially launched a subscription product and the day that I launched a subscription product, I had several emails from members who wanted to buy the pro product asking for a lifetime membership where they were willing to pay for two plus years worth of the pro membership all upfront. That is now about 97% of the revenue — people choosing the lifetime plan over a monthly or yearly subscription plan."*

Strongly reinforces Praneeth/Rabbit Holes (consumer apps in mass-market verticals do better on one-time / lifetime pricing).

## Build stack

- **Front end:** Next.js, hosted on Vercel.
- **Backend / data:** Azure (data processing, database).
- **Database tooling:** Retool.
- **Auth:** Clerk.
- **UI design:** **V0.dev** — "perhaps the biggest unlock for me in the last 6 months. Before I was trying to design everything in Figma."
- **Analytics:** PostHog (product) + Google Analytics (real-time traffic).
- **AI tooling:** ChatGPT + Copilot + Cursor.

## Closing advice

> *"Understanding your target customer is even more useful for the marketing part of it and going to market — figuring out where do my target customers hang out on the internet. Never forget about your target customer, who they are, because it'll guide you not just for what to build, but how to go and get that product into their hands."*

The ICP-as-distribution-compass framing. Aligns with Praneeth's 1:1 ICP obsession, Lara's "your ICP determines your channel," Mark/design-agency's "find trending brands your audience already cares about."

## Cross-source connections

- **Reinforces [[Reddit Distribution Playbook]]** — adds Facebook groups as a parallel mechanic to Reddit. Now spans Roman (Goji Berry), Pri (Wellness app), Anish — 3+ sources.
- **Reinforces "consumers hate subscriptions" thesis** alongside Praneeth/Rabbit Holes. Now 2 sources — promote to a synthesis bullet or concept page candidate.
- **Reinforces [[App Cloning Playbook]] / [[Validated But Better Thesis]]** — automating what users were doing manually in Facebook groups.
- **Reinforces "solve a problem you have in your own life"** thesis alongside Andy/DataFetcher, Roman, Lewis, Mat, Anya, and many others. Now 9+ sources.
- **F5bot + Map of Reddit + Retool + V0.dev** — tool stack worth adding to [[Build Stacks and Tools]] reference.

## Sources

- [How I Used Reddit To Build a $25K/Month Business — Anish, Save Wise](../../raw/transcripts/2025-08-09_how-i-used-reddit-to-build-a-25k-month-business_3X4VneEHvig.md)

## Related

- [[Starter Story]] — channel
- [[Reddit Distribution Playbook]] — primary case study (now extended with Facebook groups)
- [[App Cloning Playbook]] — adjacent (automating what users manually do)
- [[Indie App Founders]] — synthesis
