---
title: I Built an App with Cursor and Made $100K on Launch Day
channel: Starter Story
upload_date: 2025-06-07
founder: Alex Finn
product: Creator Buddy
url: https://www.youtube.com/watch?v=4hMg_CZauJs
---

# I Built an App with Cursor and Made 100K on Launch Day

*Alex Finn — built **Creator Buddy, an AI X-content coach** to **$300K ARR / $25K MRR / 500 active paid subscribers / 80% margins** in **3 months**. **$100K ARR in 15 minutes of launch day → $200K in 2 hours → $300K in 2 weeks**. Pre-launch sequence: **3 years of X content** (including a viral Elon-Musk-retweeted thread on the X algorithm in March 2023 → hundreds of thousands of followers) → quit MongoDB consulting job → 6-7 months building + iterating with beta testers → launched. **The cleanest "audience-as-moat + AI-as-builder + tweet-as-launch" combo on this channel.** Plus the **micro-steps prompting framework for Cursor**: break features into the smallest building blocks for AI → fewer bugs + faster shipping. Cleanest articulation of "knowledge and product is no longer the moat — your distribution is."*

## Snapshot

- **Product:** Creator Buddy — AI X-content coach. Pulls user's tweets via X API + AI reads + coaches on better content.
- **Founder:** Alex Finn. Tech consultant at MongoDB → started X content December 2021 → went viral with Elon-Musk-retweeted X-algorithm thread March 2023 → hundreds of thousands of X followers → quit job → built Creator Buddy.
- **Trajectory:** Started building August 2024 (when he discovered Cursor) → 6-7 months iterating with 150 beta testers → launched January 24 2025 → **$100K ARR in 15 minutes / $200K in 2 hours / $300K in 2 weeks**.
- **Costs:** ~$5,300/mo total. Biggest: **X API at $5K/mo**. Cursor + Vercel + Supabase + AI APIs + Resend = ~$300/mo combined. **80% margins.**

## The Elon-Musk-retweeted X-algorithm thread

The audience origin story:

> *"In March 2023, Elon Musk open-sources the X algorithm code. I immediately open up the GitHub, I go through all the code, and I decide to write a thread on Twitter about the open-source algorithm. I go over how it works, the different variables, how things go viral. **And that thread I wrote on the algorithm goes super viral. Elon retweets it. Mark Cuban engages with it. I get hundreds of thousands of followers.**"*

The trigger event: **major platform announces something → write the explainer thread within hours → catch the algorithmic wave + benefit from amplifier accounts engaging with the topic**. Adjacent to Yasser/Chatbase's amplifier-account-tagging mechanic from wave 13, but the amplifier here is the platform's own announcement.

## The micro-steps prompting framework for Cursor

The single most-cited useful tactic from Alex's interview:

> *"The separating factor from people who use Cursor well and don't use Cursor well is the way you communicate what you want the AI to do. **The smaller you can break down your problems, your challenges, your requests, the better your results will be.** So let's say I'm trying to build a feature around AI brain dumps. What I would do is try to break that feature down into the smallest building blocks possible. So my first request would be: 'can you build an input where a user can enter in an essay or a brain dump?' Then I'd say: 'next I want you to build a button that will eventually repurpose the content.' Then: 'now I want you to command the AI model to take that essay and turn it into a tweet.' While it seems like that would take much longer, you'll actually get done a lot more and a lot faster because you're not going to run into bugs."*

The bonus tactic:

> *"If you actually have ChatGPT up on the side, you can say: 'here's a feature I want to build, can you break it down into micro steps' — and then just take that output and put it into Cursor."*

The mechanism: **AI compiles best when scoped to one primitive at a time**. Splitting features into single-primitive prompts reduces hallucination + reduces context bloat + reduces bug cascades. Worth flagging as a sub-pattern of [[AI-as-builder posture]] in synthesis.

## The "knowledge and product is no longer the moat — distribution is"

The cleanest distribution-as-moat articulation on the channel:

> *"Now that anyone can build any software they want, **knowledge and product is no longer the moat. The moat is your distribution.** How can I get as many eyes and attention on this as possible? Cuz that's going to be my moat. Someone goes out and builds Creator Buddy 2.0, the exact same app in 5 seconds, but they have 10 followers — I'm going to outsell them in circles. They're not even going to know about the other person's app."*

Direct alignment with [[Audience As Moat Thesis]]. Strongest articulation yet.

## "Yes, I had an audience — but I built it"

The pushback against "audience-as-moat is just a starting-condition thing":

> *"Of course that's why I was able to make so much money is because I have an audience. **But at the same time, I have an audience cuz I spent 3 years creating content.** A big reason why I blew up on Twitter so much is I was able to quickly form opinions around the way the algorithm worked, the way the platform worked. **It took me 5 minutes a day to tweet. Do that and then you can have an audience too.**"*

The compounding-audience argument. Aligns with Florin Pop's 100-startups + Rob Hallum's 4-type-content loop + Lewis Pereira's 4-years-of-shipping framings.

## The launch-day mechanics

The pre-launch sequence:

1. **Beta tested in December 2024** with 150 beta testers from the audience. Met with each individually to walk through.
2. **Continuously iterated** based on observed behavior + feedback.
3. **Announced launch 12 days in advance** (January 12 → January 24 launch).
4. **Spent the day on X Spaces talking about Creator Buddy** all day.
5. **Hundreds ready to buy minute one** of launch.

The result: $100K ARR in 15 minutes.

## "Just figure it out" — the mindset reframe

Alex's biggest mindset shift:

> *"The biggest lesson I learned is just like the moment I get a challenge, my mindset now needs to be — for the first time ever — just figure it out. Instead of having that gut instinct to hire a landing page consultant, hire a thumbnail consultant, hire whatever. **I'm just going to go to AI and just figure it out.** And if you change your mindset to figure-it-out mode, you can do anything. You can have a one-person business with absolutely no help whatsoever."*

The AI-as-consultant-replacement framing. Adjacent to Andy Cloak's "Claude as business coach" mechanic from wave 12.

## Build stack

- **AI IDE:** Started on Cursor → switched to Windsurf in October 2024 *("Cursor's IQ went down")*.
- **Product manager:** ChatGPT o3.
- **Framework:** Next.js.
- **Hosting:** Vercel ($20/mo).
- **Database:** Supabase ($20/mo).
- **LLMs:** Claude + ChatGPT + others (~$250/mo).
- **Email:** Resend ($5/mo).
- **X API:** $5,000/mo (biggest single cost).

## Cross-source connections

- **Canonical [[Audience As Moat Thesis]] case study** — 3 years of X content + Elon-retweeted thread → hundreds of thousands of followers → $300K ARR in 90 days. Strongest articulation of "audience-as-moat is the moat" on the channel.
- **Reinforces [[Tweet-as-Launch Playbook]]** — the launch tweet was the natural end of a 3-year sequence; the platform-announcement-explainer-thread pattern (March 2023) is the audience-origin variant.
- **Novel "AI-as-builder micro-steps framework"** — worth flagging as a synthesis sub-pattern.
- **Reinforces "Solve a problem you have in your own life"** — Alex was tracking his tweets in a spreadsheet manually before building Creator Buddy.
- **Counter to "AI moves so fast you'll lose tooling preferences"** — Alex specifically switched from Cursor to Windsurf because of a perceived IQ drop in October 2024. Tooling-fluidity as ongoing discipline.

## Sources

- [I Built an App with Cursor and Made $100K on Launch Day — Alex Finn, Creator Buddy](../../raw/transcripts/2025-06-07_i-built-an-app-with-cursor-and-made-100k-on-launch-day_4hMg_CZauJs.md)

## Related

- [[Starter Story]] — channel
- [[Audience As Moat Thesis]] — canonical case study
- [[Tweet-as-Launch Playbook]] — pre-launch + launch-day variant
- [[Build in Public Playbook]] — 3-year X-content arc
- [[Indie App Founders]] — synthesis
