---
title: How We Built a $10K/mo SaaS
channel: Starter Story
upload_date: 2025-09-27
founders: Joseph and Teemo
product: Setter AI
url: https://www.youtube.com/watch?v=3eY71OS4MFw
---

# How We Built a 10K Mo SaaS

*Joseph + Teemo (Bangkok-based co-founders) — built **Setter AI (AI appointment-setter for solar/coaches/financial services)** to **$10K MRR with 38 high-paying B2B customers** in just over a year. The standout: **the "deposit framework"** — collected a $500 refundable deposit + first Stripe payment **before writing a single line of code**, validating the idea via a fake landing page with a fake AI-caller demo on a warm previously-indexed domain. The combination of pre-payment + high-ticket B2B sales is distinct from Gil's [[Pre-Sale Validation Playbook]] (Subscribr's pre-sale launched into Gil's audience, no fake demo). Plus the **"have a job" thesis** — having worked in a real business is the best B2B-idea source because business owners aren't on Reddit.*

## Snapshot

- **Product:** Setter AI. AI appointment-setter that follows up + qualifies leads instantly. **High-ticket B2B SaaS** targeting solar industry, coaches, financial services — anywhere to replace sales reps.
- **Founders:** Joseph (quit freelancing as software engineer to start indie hacking) + Teemo (Bangkok-based co-founder). Met in a co-working space.
- **Pricing:** Subscription tiers starting at **$50/month**, going to **$5,000/month** for the biggest customer. Most pay $500+/month.
- **Trajectory:** Pre-product validation: $500 deposit before writing code (Feb 2024). 1 year+ post-launch: **$10K MRR with only 38 paying customers** (focused on higher-paying B2B). 2,000 total signups. Applied to YC 5 times (one interview, no offer yet). 600 YouTube subscribers. Recently received acquisition offers.

## Origin: builder's disease → deposit framework

Joseph's prior pattern: *"I quit my job and spent a whole year building without any traction."* The classic "builder's disease" — build first, validate after.

The pivot:

- Spotted Setter as a B2B AI appointment-setter opportunity.
- **Months before starting development**, set up a fake landing page.
- **Made $500 before writing a single line of code.**

## The fake-landing-page validation mechanics

Specific tactical moves:

### Use a "warm" previously-indexed domain

Don't start with a brand-new domain (Google takes weeks/months to index). Use a domain from a prior business that's **already been indexed by Google** so the new page gets indexed faster.

### One H1 keyword

Don't try to rank for multiple terms. Pick **one specific keyword with real search volume + low difficulty** (Joseph used Ahrefs to find "cold call automation" — search volume but no difficulty).

### Fake demo on the right side

Used **11 Labs (ElevenLabs)** to generate a fake AI-caller demo. The audio sounded real even though the product didn't exist.

### Calendly link as the only CTA

No "buy now" button. **One button: "Book a demo."** Once on the call, Joseph + Teemo could chat with the prospect about what they actually needed.

### Request immediate Google indexing

After publishing the page, **go to Google Search Console + request indexing of the new page**. Page indexed within 24 hours.

## "The only way to validate is when buyers swipe their credit card"

Joseph + Teemo's central framing:

> *"When we got our first Stripe payment of $500 before we even had a product, I knew this is validated. There was even a company with a billion-dollar revenue booking a call with me. For me, that was a clear sign. That is insane. Nobody else is doing this. This is an underserved opportunity."*

This is the same thesis as Gil's [[Pre-Sale Validation Playbook]] — **cash > signups > "would you pay" answers** — applied with a different tactical mechanic (fake demo + warm domain + B2B sales call).

## The 5-step validation playbook (Joseph + Teemo's framing)

### Step 1: Have a job

> *"The best pain point to find B2B ideas is not to look around on Reddit because business owners frankly don't really check Reddit. The best way to be in a business is having a job at some point of your life. So having a job is actually an absolute advantage compared to indie hackers or builders who never had a job — because they don't really know all the processes that happen in a business."*

This is contrarian on this channel. Most founders here have quit / dropped out / never worked corporate. Joseph + Teemo's framing: **work experience is the B2B idea-discovery moat**.

### Step 2: Set up a landing page

Basic SEO research → find the keyword buyers actually search for.

### Step 3: Set up a Calendly link

> *"They see your face on a call. They know you're a real human. They trust you. Then you try to close them on a call and try to swipe their credit card while you're on a sales call."*

### Step 4: The deposit framework

> *"Don't say 'please pay for my non-existing solution.' The better way is: deliver as much value as you can and give them a 100% refundable deposit offer. Say, for example, $500 — it's a one-time payment that you take, and the buyer gets full access to your product once it launches."*

**Add urgency**: *"This secures you a spot in the first launch."*

**Go high-ticket:** *"Don't charge them $20 or something. Charge something serious so you know they're in. Nothing validates your idea more than someone swiping their credit card."*

### Step 5: Give it time to incubate

SEO takes time. Validation can be slow. Don't kill the idea after a week.

## Growth: pure SEO + content + YouTube

Setter AI's distribution strategy mirrors Bhanu's [[Free Tools Marketing Playbook]] + Vasco's YouTube playbook, but for B2B:

### Strategy 1: Free tools that buyers search for

Built a **free sales-script generator** → ranks on Google → drives signups.

### Strategy 2: Comparison + "alternative" articles

Articles like *"HubSpot alternatives"* — same playbook as Joseph (Super Demo) from [[First 100 SaaS Customers Playbook]] and Will Cannon's Signaturely templates.

### Strategy 3: YouTube long-form

> *"Most of the customers we closed came through watching at least one YouTube video before jumping on a call. YouTube and watching long-format content by nature has this high intent from the watcher + creates insane trust in your business already. Also it's the second-biggest search engine after Google."*

Same insight as Vasco's [[YouTube Channels Playbook]] — applied to B2B trust-building rather than direct conversion.

## "Charge early — high-ticket + commitment"

Teemo's closing principle:

> *"Don't be afraid to charge — because charging creates urgency and commitment, not only from you but also from your customer. Go high-ticket. Sell to rich people. They pay better."*

Alex Hormozi's *"sell to rich people, they pay better"* applied to B2B SaaS.

## Build stack

- **Marketing:** Ahrefs for SEO, AnswerThePublic for YouTube video ideas, Zapier for automation, Beehiiv for email + newsletter, Calendly, Webflow for landing/CMS.
- **Tech:** TypeScript + SvelteKit, Postgres on Render + Supabase (~$150/mo combined), Puppeteer for browser automation, OpenAI for AI, brandfetch API, Plausible for analytics ($29/mo), Netlify for hosting, Cursor for AI-assisted coding.
- **Margins:** ~90% without ads, ~80% with ads + freelancers. Highest cost: OpenAI API ~$250/mo. Upwork freelancers can add ~$500/mo.

## Cross-source connections

- **Extends [[Pre-Sale Validation Playbook]]** with the "fake-demo + warm-domain + deposit framework" tactical variant. Gil's playbook = pre-sell into an existing audience; Setter's playbook = manufacture a validation event from cold SEO traffic.
- **Reinforces "Validated but better" thesis** — Setter AI is "an AI version of a manual appointment-setter sales role that companies were already paying for." Now 11+ sources for this pattern.
- **Reinforces "Have a job" insight** — Teemo + Joseph's "work experience as B2B-idea-source" is the strongest articulation of this on the channel. Adjacent to Thomas/Packager (Intune deployment from his day job), Ivan/Lancer (agency-to-product), Mike/multiple SaaS (agency-to-SaaS), Hassam/Launch Fast (Amazon-seller experience).
- **Reinforces "Go high-ticket B2B for indie founders"** alongside Mike's [[10-Step LTD-Funded SaaS Playbook]] (private LTD at $59-100) → Setter AI ($50-$5000/mo with most paying $500+). High-ticket = fewer customers needed for meaningful revenue + lower churn.

## Sources

- [How We Built a $10K/mo SaaS — Joseph + Teemo, Setter AI](../../raw/transcripts/2025-09-27_how-we-built-a-10k-mo-saas_3eY71OS4MFw.md)

## Related

- [[Starter Story]] — channel
- [[Pre-Sale Validation Playbook]] — extended with the deposit-framework + fake-demo variant
- [[Free Tools Marketing Playbook]] — adjacent (Setter's free sales-script generator)
- [[YouTube Channels Playbook]] — adjacent (B2B-trust YouTube long-form)
- [[Indie App Founders]] — synthesis
