# Build Stacks and Tools

*Cross-source reference for every tool, framework, and piece of infrastructure that recurs across the indie app founder interviews. The first half maps **recurring stack archetypes** (the combinations that work together for different kinds of products); the second half is a **tool catalog by category** with brief descriptions, costs where known, and which sources cite each. Use this as a navigation hub when you want to quickly see what's used for which job — and which founders are using it.*

## How to use this page

- **Starting a new product?** Skim the [stack archetypes](#recurring-stack-archetypes) first. Pick the closest match to what you're building, then read the tool catalog entries for each component to confirm fit.
- **Want to evaluate a specific tool?** Jump to its category in the [tool catalog](#tool-catalog). Each entry tells you what it does + cost + which founders use it. Click into source pages for context on *how* they use it.
- **Looking for "what does X founder use"?** Each source page (in `apps/wiki/sources/`) has a full "Build stack & tools" section listing their actual stack. This page is the inverse view — what tool is used by which sources.
- **Tools mentioned only as sponsors** (not actually used by founders) — flagged inline so you can distinguish sponsorship plugs from genuine recommendations.

## Recurring stack archetypes

Founders converge on these combinations because the pieces fit together. Each archetype reflects a specific kind of product and founder constraint.

### No-code SaaS stack

**Components:** Bubble.io (whole app) + Framer (marketing site) + Ghost (content) + Customer.io (email) + Stripe (billing) + SavvyCal (scheduling).

**Used by:** [[I Make 1.7M a Year in a Boring Niche]] (Bo / Savvy Nomad, $1.7M ARR), [[I Make 60K a Month From the Most Boring SaaS]] (Thomas / Packager, $60K/mo — uses Bubble + GitHub Actions + Microsoft Azure variant).

**Best for:** B2B / compliance / boring-niche SaaS where the founder is non-technical or wants the ability to delegate dev to non-coders. Faster iteration than custom code at the cost of some flexibility ceiling.

### Lightweight indie mobile stack

**Components:** Supabase (backend) + Vercel (web) + Figma (design) + Claude Code or Cursor (dev).

**Used by:** [[I Built a 20K App in 83 Days]] (Brian / Once), [[My App Makes 20K a Month]] (Ethan / Cut Coach — uses Cursor variant + adds OpenAI API + RevenueCat + Mixpanel + Superwall + cron-job.org).

**Best for:** Solo founders building B2C mobile apps quickly with AI tools. The stack is calibrated for shipping in 1-2 months from idea to App Store.

### Native iOS + AI-coding stack

**Components:** Xcode (native iOS) + Claude Code Max (AI dev) + RevenueCat (subscriptions) + Superwall (paywall A/B testing) + Figma (design).

**Used by:** [[How This App Makes 35K a Month]] (Flo / Money AI — adds Appwrite, OpenAI, Anthropic, Helm), [[Im 14 and I Built a 14K Month App]] (Evan / Locked — adds Supabase).

**Best for:** iOS-only apps where native API access matters (e.g., Apple Pay automation, Shortcuts integration) and the dev is solo.

### Modern TypeScript SaaS stack

**Components:** TypeScript + React + Node.js + Postgres + Redis + Auth0 + Prisma + Zod + Docker.

**Used by:** [[I Made 1.5M from an App Youve Never Heard Of]] (Jordan / Parakeet Chat), [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan / Lancer — uses Next.js + Node.js + GCP + Firestore + Open Router variant).

**Best for:** Custom-code SaaS at scale where you need flexibility AI tools can't yet give you. Often chosen when the founder already has prior agency experience with the stack and just reuses it.

### Cross-platform mobile (Flutter-based)

**Components:** Flutter + Firebase + RevenueCat + Vimeo (videos) + OneSignal (push).

**Used by:** [[My App Made 120K in 24 Hours]] (Umberto / Flogga).

**Best for:** Apps where iOS+Android parity matters more than native performance. Faster cross-platform shipping at the cost of some platform-specific polish.

### Android-first / Google ecosystem stack

**Components:** Firebase + GA4 + BigQuery + GCP + Google Play + Google Ads + RevenueCat.

**Used by:** [[I Built a 100K Month Android App]] (Steve / Joinable — also uses Claude Code, OpenAI premium, GitHub Copilot, Code Rabbit, Fixer, n8n, AppFollow, Webflow).

**Best for:** Bootstrapped mobile apps where Android unit economics dominate (CPM ~4× cheaper than iOS). The integration with Google Ads as the primary growth channel is the wedge. See [[Google Play Ads Playbook]].

### Open-source developer-tool stack

**Components:** React + Vite + Node.js + Tailwind + React Flow (canvas) + Tricom (compliance) + Stripe + Crisp (chat) + Ahrefs (SEO).

**Used by:** [[I Built a Niche App to 9K MRR]] (Jonathan / Chartbrew).

**Best for:** Developer-facing products with open-source freemium + paid cloud monetization. Hacker News launch is the typical wedge; compliance becomes important quickly because customers ask for SOC 2.

### Cheap consumer-traffic stack

**Components:** Cloudflare (hosting + domains + DB, mostly free) + Supabase ($20/mo) + PostHog (startup credits) + Google AdSense + Repurpose.io (cross-posting).

**Used by:** [[I Make 15K a Month From One Website]] (Maddox / Duckmath, ~$20/month operating cost for 1.5M monthly users).

**Best for:** High-volume / low-intent consumer sites where ad revenue is the model and unit cost per user must be near-zero.

### WordPress plugin / portfolio stack

**Components:** WordPress (host) + Easy Digital Downloads ($300/yr — e-commerce + licensing) + ClickUp (PM) + GitHub (free) + Zapier (automations).

**Used by:** [[I Make 150K a Month From 20 Tiny Apps]] (Katie / Barn2 — 19 plugins, $1.7M ARR over 10 years).

**Best for:** Plugin / extension products in mature platform ecosystems (WordPress, WooCommerce, Shopify). Cross-promotion across the portfolio is the multiplier — see [[Multi-Product Cross-Promotion]].

### Mobile B2C with industrial UGC

**Components:** React Native + RevenueCat + Superwall + PostHog + SideShift (creator inbound) + Typeform (creator onboarding) + Atio (creator CRM) + Discord (creator management).

**Used by:** [[My Two Apps Make 150K a Month Each]] (Nicole / Glam Up + Sprout — 4 consumer apps, 400-500M monthly views across creator network).

**Best for:** Consumer apps that scale via industrial-scale creator pipelines. The infrastructure for managing 200+ creators is non-trivial — this is the system that makes it work. See [[Influencer Marketing for Indie Apps]] for the broader playbook context.

---

## Tool catalog

Organized by category. Each entry: **Tool** (cost if known) — what it does + how founders use it. **Used by:** [[Source 1]], [[Source 2]], ...

### AI coding / dev tools

The category that's reshaping indie founder economics most. See [[Indie App Founders#AI-as-builder posture]] for the cross-source observations about how this shift has changed what builders do.

- **Cursor** (~$20-40/mo) — AI-powered code editor; the cleanest "vibe coding" option for indies. Used by [[My App Makes 20K a Month]] (Ethan), [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan, with Opus 4.5), [[How This 250K SaaS Got Its First 100 Users]] (Joseph, in rotation), [[Zero to 40K With One Marketing Channel]] (Mickey), [[I Make 15K a Month From One Website]] (Maddox, later phase).
- **Claude Code / Cloud Code** ($100-200/mo Max plan) — Anthropic's AI coding tool. Often the primary dev mechanism for solo founders. Used by [[I Built a 20K App in 83 Days]] (Brian — "lives on Cloud Code"), [[How This App Makes 35K a Month]] (Flo), [[Im 14 and I Built a 14K Month App]] (Evan), [[How This 250K SaaS Got Its First 100 Users]] (Joseph), [[I Built a Niche App to 9K MRR]] (Jonathan, Max plan), [[I Built a 100K Month Android App]] (Steve), [[Zero to 40K With One Marketing Channel]] (Mickey), [[I Make 16K a Month Even in a Tiny Niche]] (Nick, later phase).
- **Cloud Co-Work** — Companion tool to Claude Code. Used by [[I Built a 100K Month Android App]] (Steve).
- **Codex** (OpenAI) — Coding model/tool. Used in rotation by [[How This 250K SaaS Got Its First 100 Users]] (Joseph).
- **GitHub Copilot** ($39/mo) — Microsoft's AI completion. Used by [[I Built a 100K Month Android App]] (Steve), [[I Make 16K a Month Even in a Tiny Niche]] (Nick, early phase before Claude Code).
- **ChatGPT** ($20/mo + API) — General-purpose AI assistant; often paired with Cursor for design/code help. Used by [[My App Makes 20K a Month]] (Ethan), [[I Make 1.7M a Year in a Boring Niche]] (Bo, for ops tasks), [[How I Built a 12K Month Micro-SaaS]] (Vikash), [[I Built a Niche App to 9K MRR]] (Jonathan, $70/mo all-in).
- **Conductor** — Runs parallel Claude Code instances on different git worktrees. Multi-pane AI-coding tactic for solo speed. Used by [[I Built a 20K App in 83 Days]] (Brian).
- **Code Rabbit** ($30/mo) — AI-powered code review. Used by [[I Built a 100K Month Android App]] (Steve).
- **Xcode** (free) — Apple's native iOS development environment. Used by [[How This App Makes 35K a Month]] (Flo), [[Im 14 and I Built a 14K Month App]] (Evan).
- **GitHub** (free) — Source code hosting + open-source distribution. Used by [[I Make 150K a Month From 20 Tiny Apps]] (Katie), [[I Built a 100K Month Android App]] (Steve), [[I Built a Niche App to 9K MRR]] (Jonathan, 21K+ stars on his open-source repo).
- **GitHub Actions** (free tier) — CI/CD on GitHub. Used by [[I Make 60K a Month From the Most Boring SaaS]] (Thomas).

### No-code / Low-code builders

- **Bubble.io** — Visual full-stack app builder. Powers two meaningful businesses in the wiki: $1.7M ARR (Savvy Nomad) and $60K/mo (Packager). Used by [[I Make 1.7M a Year in a Boring Niche]] (Bo), [[I Make 60K a Month From the Most Boring SaaS]] (Thomas).
- **Framer** ($30/mo) — Marketing site builder. Used by [[I Make 1.7M a Year in a Boring Niche]] (Bo), [[I Built a Niche App to 9K MRR]] (Jonathan).
- **Webflow** ($18/mo) — Marketing site builder. Used by [[I Built a 100K Month Android App]] (Steve).
- **Ghost** — Content publishing platform (open-source / hosted). Used by [[I Make 1.7M a Year in a Boring Niche]] (Bo).

### Frontend / Mobile frameworks

- **React** — Web frontend library. Used by [[I Made 1.5M from an App Youve Never Heard Of]] (Jordan), [[I Built a Niche App to 9K MRR]] (Jonathan), [[I Make 17K a Month With One Strategy]] (Ben), [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan).
- **React Native** — Cross-platform mobile from React. Used by [[My Two Apps Make 150K a Month Each]] (Nicole), [[I Built a 20K App in 83 Days]] (Brian, implied), [[My App Makes 20K a Month]] (Ethan, implied).
- **Next.js** — React framework with server-side rendering. Used by [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan).
- **Vite** — Modern build tool / dev server. Used by [[I Built a Niche App to 9K MRR]] (Jonathan).
- **Node.js** — JavaScript runtime. Used by [[I Made 1.5M from an App Youve Never Heard Of]] (Jordan), [[I Built a Niche App to 9K MRR]] (Jonathan), [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan).
- **TypeScript** — JavaScript with static types. Used by [[I Made 1.5M from an App Youve Never Heard Of]] (Jordan), [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan), [[I Built a Niche App to 9K MRR]] (Jonathan).
- **Tailwind** — Utility-first CSS framework. Used by [[I Built a Niche App to 9K MRR]] (Jonathan).
- **React Flow** — Canvas / node-based editor library. Used by [[I Built a Niche App to 9K MRR]] (Jonathan, for ER diagrams).
- **Flutter** — Google's cross-platform mobile framework. Used by [[My App Made 120K in 24 Hours]] (Umberto).

### Backend / Database

- **Supabase** ($20/mo+) — Open-source Firebase alternative; Postgres + auth + realtime + storage. Indie favorite. Used by [[I Built a 20K App in 83 Days]] (Brian), [[My App Makes 20K a Month]] (Ethan), [[Im 14 and I Built a 14K Month App]] (Evan), [[I Make 15K a Month From One Website]] (Maddox).
- **Firebase** ($25/mo) — Google's BaaS. Used by [[My App Made 120K in 24 Hours]] (Umberto), [[I Built a 100K Month Android App]] (Steve).
- **Postgres** — Relational database. Used by [[I Made 1.5M from an App Youve Never Heard Of]] (Jordan); also underlies Supabase.
- **Redis** — In-memory database. Used by [[I Made 1.5M from an App Youve Never Heard Of]] (Jordan, for queuing).
- **MongoDB** — Document database. Used by [[I Make 17K a Month With One Strategy]] (Ben).
- **Auth0** — Authentication as a service. Used by [[I Made 1.5M from an App Youve Never Heard Of]] (Jordan).
- **Prisma** — TypeScript ORM. Used by [[I Made 1.5M from an App Youve Never Heard Of]] (Jordan).
- **Zod** — TypeScript schema validation. Used by [[I Made 1.5M from an App Youve Never Heard Of]] (Jordan).
- **Docker** — Container deployment. Used by [[I Made 1.5M from an App Youve Never Heard Of]] (Jordan).
- **Appwrite** (~$25/mo combined w/ AI request infra) — Self-hostable BaaS alternative. Used by [[How This App Makes 35K a Month]] (Flo).
- **Easy Digital Downloads** ($300/yr) — WordPress e-commerce + licensing plugin. The e-commerce layer for plugin businesses. Used by [[I Make 150K a Month From 20 Tiny Apps]] (Katie).
- **Firestore** — Google's serverless NoSQL DB. Used by [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan).

### Hosting / Cloud Infrastructure

- **AWS** ($600/mo at scale) — Amazon's cloud. Default for established SaaS. Used by [[I Make 17K a Month With One Strategy]] (Ben), [[I Built a Niche App to 9K MRR]] (Jonathan), [[How This 250K SaaS Got Its First 100 Users]] (Joseph).
- **Vercel** — Frontend hosting + serverless. Indie default for React/Next.js apps. Used by [[I Built a 20K App in 83 Days]] (Brian), [[My App Makes 20K a Month]] (Ethan), [[I Make 16K a Month Even in a Tiny Niche]] (Nick).
- **Cloudflare** — Hosting + CDN + DB + DNS (mostly free). Cheapest serious hosting option. Used by [[I Make 15K a Month From One Website]] (Maddox).
- **Hetzner** — German cloud (cheaper VPS / dedicated). Used by [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan, alongside GCP), [[I Make 16K a Month Even in a Tiny Niche]] (Nick, for scrapers).
- **GCP (Google Cloud)** — Google's cloud platform. Used by [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan), [[I Built a 100K Month Android App]] (Steve).
- **Microsoft Azure** — Microsoft's cloud (Functions). Used by [[I Make 60K a Month From the Most Boring SaaS]] (Thomas, for serverless functions).
- **BigQuery** — Google data warehouse. Used by [[I Make 1.7M a Year in a Boring Niche]] (Bo), [[I Built a 100K Month Android App]] (Steve).
- **Elastic Search** — Search + data store. Used by [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan, for job/data queries).
- **Oxylabs** — Proxy provider for safe scraping / platform interaction. Used by [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan), [[I Make 16K a Month Even in a Tiny Niche]] (Nick).

### LLM / AI APIs

- **OpenAI API** — GPT models behind in-app AI features. Used by [[My App Makes 20K a Month]] (Ethan), [[How This App Makes 35K a Month]] (Flo, for "easier tasks"), [[I Built a Niche App to 9K MRR]] (Jonathan), [[I Built a 100K Month Android App]] (Steve).
- **Anthropic API** — Claude models, often for "deeper analysis" tasks. Used by [[How This App Makes 35K a Month]] (Flo).
- **Open Router** — LLM API routing layer; single API for multiple providers. Used by [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan).
- **Gemini** (Google) — Google's LLM. Used by [[I Make 16K a Month Even in a Tiny Niche]] (Nick, for text).
- **FAL (fal.ai)** — AI image generation. Used by [[I Make 16K a Month Even in a Tiny Niche]] (Nick).

### Payments / Subscription / Monetization

- **Stripe** — Universal payment processor. **Used by every source.** The default; no debate.
- **RevenueCat** ($400/mo at scale) — Subscription management + cross-platform receipt handling + paywall A/B testing. Mobile-app default. Used by [[My Two Apps Make 150K a Month Each]] (Nicole), [[My App Makes 20K a Month]] (Ethan), [[How This App Makes 35K a Month]] (Flo), [[My App Made 120K in 24 Hours]] (Umberto), [[I Built a 100K Month Android App]] (Steve), [[I Make 17K a Month With One Strategy]] (Ben).
- **Superwall** (~1% revenue share) — Mobile paywall A/B testing. Pairs with RevenueCat. Used by [[My Two Apps Make 150K a Month Each]] (Nicole), [[My App Makes 20K a Month]] (Ethan), [[Im 14 and I Built a 14K Month App]] (Evan).
- **Gumroad** — Digital sales platform (great for one-time purchases + LTDs). Used by [[How I Built a 12K Month Micro-SaaS]] (Vikash, $12K/mo plugin).
- **Lemon Squeezy** — Merchant of record for digital goods (handles VAT/tax). Used by [[I Make 16K a Month Even in a Tiny Niche]] (Nick, legacy customers).
- **Google AdSense** — Display ad monetization for web traffic. Used by [[I Make 15K a Month From One Website]] (Maddox, $15K/mo at 1.5M monthly users).
- **Helm** ($175 lifetime) — App Store Connect alternative for easier iOS app management. Used by [[How This App Makes 35K a Month]] (Flo).

### Analytics

- **PostHog** ($25-50/mo, generous startup credits — Maddox got $50K) — Product analytics + A/B testing + session replays. Indie favorite for full-stack analytics. Used by [[My Two Apps Make 150K a Month Each]] (Nicole), [[I Make 15K a Month From One Website]] (Maddox), [[Zero to 40K With One Marketing Channel]] (Mickey).
- **GA4 (Google Analytics 4)** — Google's analytics. Used by [[I Built a 100K Month Android App]] (Steve).
- **Mixpanel** — Product analytics. Used by [[My App Makes 20K a Month]] (Ethan).
- **Better Analytics** ($25/mo) — Lightweight first-party analytics. Used by [[I Built a Niche App to 9K MRR]] (Jonathan).
- **Power BI** — Microsoft data viz / dashboards. Used by [[I Make 1.7M a Year in a Boring Niche]] (Bo, on top of BigQuery).
- **DataFast** — Revenue attribution per channel. Used by [[Zero to 40K With One Marketing Channel]] (Mickey).
- **ChartMogul** (free tier exists) — SaaS subscription metrics. Used by [[I Built a Niche App to 9K MRR]] (Jonathan).
- **TurnKey** — Churn analysis. Used by [[I Make 1.7M a Year in a Boring Niche]] (Bo).

### Email

- **Customer.io** — Lifecycle + transactional email at scale. Used by [[I Make 1.7M a Year in a Boring Niche]] (Bo).
- **Postmark** — Transactional email (developer-friendly). Used by [[How This 250K SaaS Got Its First 100 Users]] (Joseph).
- **Intercom** — Marketing + onboarding + support unified. Used by [[How This 250K SaaS Got Its First 100 Users]] (Joseph).
- **SendGrid** — Transactional email. Used by [[I Make 17K a Month With One Strategy]] (Ben).
- **Resend** — Modern developer-friendly transactional email. Used by [[I Built a Niche App to 9K MRR]] (Jonathan, signup emails).
- **Loops** — Transactional + churn-prevention email flows for SaaS. Used by [[I Make 16K a Month Even in a Tiny Niche]] (Nick).
- **OneSignal** — Push notifications. Used by [[My App Made 120K in 24 Hours]] (Umberto).
- **Fixer** ($30/mo) — AI-powered email support automation. Used by [[I Built a 100K Month Android App]] (Steve).

### Customer support / Comms

- **Crisp** — Live chat for product sites. Used by [[I Built a Niche App to 9K MRR]] (Jonathan).
- **Discord** — Community + creator chat. Used by [[My Two Apps Make 150K a Month Each]] (Nicole, for UGC creator pipeline), [[I Make 15K a Month From One Website]] (Maddox, 7K-member community).
- **Telegram** — Early-adopter feedback channel (private group). Used by [[My App Made 120K in 24 Hours]] (Umberto, LTD-buyer feedback flywheel).
- **Zoom** ($20/mo) — Video calls. Used by [[How I Built a 12K Month Micro-SaaS]] (Vikash, for support calls).
- **Cal.com** (free tier) — Scheduling. Used by [[How I Built a 12K Month Micro-SaaS]] (Vikash).
- **SavvyCal** — Scheduling. Used by [[I Make 1.7M a Year in a Boring Niche]] (Bo).

### Marketing / SEO

- **Ahrefs** ($200/mo+) — SEO research + back-link tracking + competitive analysis. The default SEO tool across founders. Used by [[I Make 1.7M a Year in a Boring Niche]] (Bo), [[I Built a Niche App to 9K MRR]] (Jonathan), [[How This 250K SaaS Got Its First 100 Users]] (Joseph), [[Zero to 40K With One Marketing Channel]] (Mickey).
- **Keywords Everywhere** — Keyword volume research browser extension. Used by [[I Make 17K a Month With One Strategy]] (Ben, for YouTube SEO).
- **VidIQ** — YouTube SEO tool. Used by [[I Make 17K a Month With One Strategy]] (Ben, alongside Keywords Everywhere).
- **Sensor Tower** — App Store competitive intelligence. Mostly used to credibly pitch influencers on partnership upside. Used by [[How This App Makes 35K a Month]] (Flo).
- **AppFollow** ($180/mo) — App Store Optimization tracking. Used by [[I Built a 100K Month Android App]] (Steve).
- **Clay** — GTM enrichment / sales prospecting data. Used by [[How This 250K SaaS Got Its First 100 Users]] (Joseph).
- **Tolt** — Affiliate marketing tracking + automated payouts. Unblocks scaling beyond 2-3 affiliates. Used by [[I Built a 10K SaaS Using Other Peoples Customers]] (Ivan, for the [[Connector Strategy]]).

### Creator / Community pipeline

- **SideShift** — Inbound application platform for UGC creators. Used by [[My Two Apps Make 150K a Month Each]] (Nicole).
- **Typeform** — Application form / onboarding intake (often paired with video modules + quizzes for creator training). Used by [[My Two Apps Make 150K a Month Each]] (Nicole).
- **Atio** — CRM for creator pipeline management. Used by [[My Two Apps Make 150K a Month Each]] (Nicole).

### Productivity / Ops

- **Linear** — Task management + Slack/Claude integrations. Used by [[How This 250K SaaS Got Its First 100 Users]] (Joseph).
- **ClickUp** — All-in-one PM + chat + time tracking. Used by [[I Make 150K a Month From 20 Tiny Apps]] (Katie, for the Barn2 plugin business).
- **monday.com** — Project tracking. Used by [[I Make 60K a Month From the Most Boring SaaS]] (Thomas).
- **Notion** ($12/mo) — Content system / docs / wiki. Used by [[How I Built a 12K Month Micro-SaaS]] (Vikash).
- **Zapier** — Automations across SaaS tools. Used by [[I Make 150K a Month From 20 Tiny Apps]] (Katie), [[How This 250K SaaS Got Its First 100 Users]] (Joseph).
- **n8n** ($24/mo) — Open-source Zapier alternative for operations automation. Used by [[I Built a 100K Month Android App]] (Steve).

### Content creation / Video / Recording

- **Komodo** ($19 lifetime via AppSumo) — Loom alternative for tutorial recording. Used by [[How I Built a 12K Month Micro-SaaS]] (Vikash).
- **Boromi** — Screen recorder for YouTube tutorials. Used by [[How I Built a 12K Month Micro-SaaS]] (Vikash).
- **Boldes** ($15/mo) — Customer support ticket management. Used by [[How I Built a 12K Month Micro-SaaS]] (Vikash).
- **Sanja** — Review showcase widget. Used by [[How I Built a 12K Month Micro-SaaS]] (Vikash).
- **Repurpose.io** — Auto cross-post TikTok videos to YouTube Shorts, Instagram Reels, Snapchat. Essential for the volume-strategy TikTok playbook. Used by [[I Make 15K a Month From One Website]] (Maddox).
- **Vimeo** — Video hosting alternative to YouTube for embedded product videos. Used by [[My App Made 120K in 24 Hours]] (Umberto, for yoga-pose tutorials).
- **Adobe Photoshop** ($40/mo) — Required as host application for plugins like Bulk Mockup. Used by [[How I Built a 12K Month Micro-SaaS]] (Vikash).

### Scheduling / Cron

- **cron-job.org** (free) — Scheduled task / cron service. Used by [[My App Makes 20K a Month]] (Ethan).

### Compliance

- **Tricom** ($500/mo) — Compliance automation (SOC 2 / ISO 27001) for products selling into bigger companies. Used by [[I Built a Niche App to 9K MRR]] (Jonathan, once clients started asking).
- **Vanta** — *Sponsor across multiple Starter Story episodes*, not actually a founder's tool in the wiki. AI-native SOC 2 / ISO 27001 compliance automation. Frequent sponsorship plug; treat as a known-good vendor but no first-party wiki source uses it.
- **Delve** — *Sponsor across multiple Starter Story episodes*, similar to Vanta. AI-native compliance platform with Slack support + auditor network. Sponsorship plug, not first-party usage.

### Distribution / Marketplaces

- **Acquire.com** — Marketplace for buying / selling small SaaS businesses. Used by [[I Spent 24 Hours With a SaaS Millionaire]] (Jeremy, sold Task Magic for mid-upper 7 figures); referenced as the path for small-business exits.
- **AppSumo** — Lifetime-deal marketplace + lead magnet. Mostly cited as the distribution channel for cheap lifetime deals on tools (e.g., Komodo at $19 lifetime). Also referenced in [[Boring Niche Thesis]] as a source for competitive review research.
- **Microsoft 365** — Licensing for staff. Used by [[I Make 60K a Month From the Most Boring SaaS]] (Thomas).
- **Helm** — see Payments section (also discussed there because it's a payment / app-store hybrid).

---

## What's notably missing from the wiki

Tools founders did NOT mention much, despite being prominent in the indie hacker conversation generally:

- **Rails** — no Ruby on Rails users across 23 sources. The TypeScript / React / Node.js / Postgres stack dominates.
- **Django** — same. No explicit Django users.
- **Stripe Atlas** — sometimes referenced for incorporation but not as a wiki-source-cited tool.
- **Notion as a database / CMS** — Notion appears as a content/docs tool (Vikash) but no one uses Notion-as-product-DB.
- **Bun** — newer JS runtime; no mentions.
- **Convex** / **PlanetScale** / **Neon** — modern serverless DB alternatives; no mentions despite the indie buzz.

If these come up in future ingests, add them to the relevant categories above.

---

## Sources

This page consolidates tool mentions across all 23 ingested sources. See [[Indie App Founders]] for the cross-source synthesis and [[Starter Story]] for context on the source channel.

Source pages each have their own "Build stack & tools" section with the founder's specific stack:

- [[I Make 1.7M a Year in a Boring Niche]], [[My Two Apps Make 150K a Month Each]], [[I Built a 20K App in 83 Days]], [[How I Work 77K Month Solopreneur]], [[I Made 1.5M from an App Youve Never Heard Of]]
- [[I Spent 24 Hours With a SaaS Millionaire]], [[My App Makes 20K a Month]], [[How This App Makes 35K a Month]], [[Im 14 and I Built a 14K Month App]], [[My App Made 120K in 24 Hours]], [[I Built a 100K Month Android App]]
- [[I Make 250K a Month From 13 Businesses]], [[I Make 17K a Month With One Strategy]], [[I Make 60K a Month From the Most Boring SaaS]], [[How This 250K SaaS Got Its First 100 Users]], [[I Built a 10K SaaS Using Other Peoples Customers]], [[Zero to 40K With One Marketing Channel]]
- [[I Make 15K a Month From One Website]], [[I Built a Niche App to 9K MRR]], [[I Sold My Company]], [[How I Built a 12K Month Micro-SaaS]], [[I Make 150K a Month From 20 Tiny Apps]], [[I Make 16K a Month Even in a Tiny Niche]]

---

## Related

- [[Indie App Founders]] — synthesis page. The Build stacks & tools and Marketing tools sections have cross-source observations; this page is the inverse view (what tool → which sources use it).
- [[Starter Story]] — the source channel.
- [[Boring Niche Thesis]] — particularly relevant for the "Bubble.io for non-technical operators" pattern.
- [[Google Play Ads Playbook]] — the Android-first ecosystem playbook.
- [[YouTube Search Playbook]], [[Content Flywheel]], [[Google Search Stack]] — relevant for the marketing / SEO tools subsection.
- [[apps/index|Apps domain index]]
