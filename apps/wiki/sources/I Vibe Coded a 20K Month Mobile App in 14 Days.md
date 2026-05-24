---
title: I vibe coded a $20K/month mobile app in 14 days
channel: Starter Story
upload_date: 2025-10-26
founder: Connor
product: Payout
url: https://www.youtube.com/watch?v=CwHD6Fg-Mjs
---

# I Vibe Coded a 20K Month Mobile App in 14 Days

*Connor — 23-year-old founder with **6 apps doing $1M+ combined revenue**. Latest app **Payout** (class-action lawsuit discovery) was built in **14 days entirely with Claude Code** as an entry in **RevenueCat's Shipathon** (a 55,000-entrant hackathon). **Won the $65K Build-and-Grow grand prize** by scaling Payout to $20K MRR + 12K downloads + 1,300 subscriptions over the 2-month competition window. The "design the onboarding before the product" playbook + hackathon-as-distribution insight.*

## Snapshot

- **Founder:** Connor. 23. No CS background. Got into building apps ~3 years ago by watching YouTube + staying optimistic about what he was building. 6 apps shipped, **$1M+ combined revenue** across the portfolio.
- **Latest app: Payout.** Class-action lawsuit discovery — helps users find lawsuits they're already applicable for, generate the claim form PDF, mail it in.
- **Trajectory:** Built in 14 days (Aug 2025 hackathon launch). 12K+ downloads, 1,300+ new subscriptions, **$20K/month at recording**.
- **Hackathon:** RevenueCat Shipathon — **55,000 entrants**. Won the **$65K Build-and-Grow grand prize** for highest growth over 2-month window.

## Origin: random night idea → no MacBook → DIY

Connor was a regular kid playing too much video games, staying up late, no computer science background.

> *"One night in the middle of the night, I woke up and just had a random app idea. Wrote down the whole app idea in my notes. The next morning, I started watching YouTube videos. I didn't have a MacBook at the time, didn't have any money — I started doing random tasks, selling random items around my room. Eventually got my hands on an old MacBook."*

The first app: **Hotspot Events** (social). Took 6-8 months. Mostly failed.

**Realization:** social apps are super hard to scale as a one-man team.

Pivot to **utilities + tools** (much easier to scale solo). 3 years of building → $1M+ in subscription revenue across the portfolio.

## The "onboarding first, build second" playbook

This is Connor's strongest contribution: **the onboarding is the conversion lever, not the product.**

### Step 1: Download 20+ competitor apps

- Download apps in your niche **plus** apps you think are beautifully designed (regardless of niche).
- Draw inspiration broadly.

### Step 2: Screenshot every onboarding screen → Figma collage

- Screenshot every single onboarding screen across all 20+ apps.
- Lay them out **in one big line in Figma** so you can see them side-by-side.
- Pick the patterns you like — onboarding questions, graphs, social proof screens, etc.

### Step 3: Redesign with your theme + aesthetic

- Mix-and-match the best patterns from different apps.
- Apply your color palette + brand voice.

### The 4 must-haves for an onboarding that converts

> *"90% of users will probably only ever see your onboarding if you have a paywalled section in your app. Spend a lot of time on this — maybe as much time as designing the actual functionality."*

1. **Invoke emotion.** Purchases are emotional, not logical. Make users feel strongly during onboarding.
2. **Show the strongest incentives.** Demonstrate how the app improves their life. Make benefits obvious.
3. **Personalization.** People want to feel the product is meant for them specifically, not generally.
4. **Charts + graphs (scientific feel).** People trust apps that look "proven to work." Even simple graphs add legitimacy.

### Step 4: Design data structures BEFORE building

A specific vibe-coding-with-AI move that most builders skip:

> *"Make a text document with an explanation as well as some JSON data that explains what your data actually looks like and some information about each of the attributes. By giving it this text document in advance, it allows me to code this thing very quickly."*

Without this, the AI has to guess at your schema → bugs + rebuilds. With it, the AI just translates spec to code.

### Step 5: Build core functionality with Claude Code

- Skip the onboarding initially (build the main features first).
- **Drop competitor screenshots directly into Claude Code** — it reads the images + writes the code for the full screen.
- *"Don't be too picky. It doesn't always get everything right on the first time. Get a version out quickly rather than getting a perfect app out."*

## Validation: innovate vs. modify

Connor splits app ideas into two types:

### Type A: Modified existing idea

> *"Congrats, your app is already validated by other people. Now all you have to do is make some modifications and make it so the app feels like it's your own."*

The same "validated but better" / [[App Cloning Playbook]] thesis.

### Type B: New idea

For genuinely novel ideas:

- Look on TikTok + Instagram. Is anyone talking about the problem?
- Read comments. Are people asking "how do I solve this?"
- **Skip waitlist steps** — with current build speed, just ship and see if it sticks.

> *"I really believe that any app can make thousands of dollars these days. Your idea doesn't have to be some crazy app that changes society to make a couple thousand dollars. There's hundreds of millions of people in the US alone."*

## Growth tactics for Payout

### Phase 1: Influencer collab (organic)

Partnered with a content creator already in the lawsuit-niche audience.

- *"Get them to promote your product. People already have some degree of trust for that influencer."*
- One creator's videos drove **thousands of downloads** to Payout.

### Phase 2: Identify the viral format → scale across creators

- Once one creator's video performs well, replicate the format with more creators.

### Phase 3: Convert organic format → paid ads

Once you know which formats work organically:

> *"My goal is always to get my app to the point where I can run paid ads. It's the most consistent way to drive revenue growth."*

Facebook's recent algorithm balancing: **entertainment + conversion**. The more entertaining your ad, the cheaper to deliver. The more conversion-driving, the better unit economics. The sweet spot is both.

## "Apps that tap core human desires"

Connor's filter for what to build:

> *"There's some core things that all people want — they want to be healthier, they want to make more money, they want to look attractive. I like to make apps that tap into these core human desires."*

Payout literally pays users money (recovers class-action settlements). **Tap a core human desire → cheap acquisition + high willingness to pay.**

## Build stack

- **AI coding:** Claude Code (entire build).
- **Design:** Figma (UI design + App Store screenshots + app icon).
- **Analytics:** Mixpanel.
- **Web/backend:** Next.js + TypeScript + Vercel hosting.
- **Version control:** GitHub.
- **Cross-platform:** Expo.
- **Subscriptions:** RevenueCat.

> *"I use Figma for UI, Mixpanel for analytics, Claude Code for vibe coding. The simpler, the better."*

## Closing advice

> *"Build something simple with a great onboarding. A simple app can make lots of money. You only really need one to three good features and your onboarding will pull most of the weight for you."*

## Cross-source connections

- **Reinforces "Onboarding-length-as-conversion-lever"** alongside Mat ([[I Built a 20K Month Mobile App in 6 Months]] — 5→15 min onboarding 3×'d conversion). Now 2+ sources articulating onboarding as the primary conversion lever.
- **Reinforces [[App Cloning Playbook]]** — Connor's "Type A: modify existing" is a clean articulation of the cloning thesis.
- **Hackathon-as-distribution** is a novel single-source angle: RevenueCat Shipathon at 55,000 entrants is a meaningful audience-amplifier for solo founders.
- **Reinforces "tap core human desires"** alongside Lots's "Christian-niche edge", Pri's "wellness obsession", Steve's "lost-100lbs-built-app". Different framing of the same insight: build where existing emotion exists.
- **Reinforces Claude-Code-as-primary-build-tool** alongside ~20+ other sources.

## Sources

- [I vibe coded a $20K/month mobile app in 14 days — Connor, Payout](../../raw/transcripts/2025-10-26_i-vibe-coded-a-20k-month-mobile-app-in-14-days_CwHD6Fg-Mjs.md)

## Related

- [[Starter Story]] — channel
- [[App Cloning Playbook]] — adjacent "modify existing" thesis
- [[Mobile UGC Spark Ads Playbook]] — sibling paid-ads progression
- [[Indie App Founders]] — synthesis
