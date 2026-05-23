---
title: How I Built a $13K/Month SaaS
channel: Starter Story
upload_date: 2026-01-21
founder: Aayush
product: Elephas
url: https://www.youtube.com/watch?v=R4BS_UiTBPw
---

# How I Built a 13K Month SaaS

*Aayush — Elephas, a native macOS AI assistant for local document chat / personal knowledge bases. $150K/yr ARR (~$12-13K/month). Two-stage growth playbook: Reddit → SEO. Built native in Swift with Claude Code as primary dev tool.*

## Snapshot

- **Product:** Elephas, native Mac AI assistant. Index local files (PDFs, Apple Notes, folders), create "super brains" (knowledge bases), chat with them, generate content. Offline mode using open-source models.
- **Founders:** Kumar (engineering, started solo) + Aayush (marketing, joined as cofounder after 5-6 months of consulting). 2-person team.
- **Trajectory:** $0 → $150K ARR over 3 years. ~$110K via Gumroad, ~$12K via Mac App Store, plus Setapp bundle revenue + iOS App Store.
- **Pricing:** Monthly + annual subscriptions + **lifetime deal** (expected by Mac-app customers). 3 standard plans. Lifetime price raised gradually over time.
- **Web traffic:** ~180K visits/year.

## Origin

Aayush was a mechanical engineer who learned affiliate marketing pre-COVID. Got into freelancing, then quit an 11-year corporate job. Started consulting with early-stage startups on product + marketing. Worked with Kumar on Elephas for 5-6 months; results were good enough that Kumar invited him to join as co-founder + go all-in.

## The playbook: Reddit → SEO

Aayush is explicit that these are sequential, not parallel. Each phase has a clear "this stops working at scale" point.

### Phase 1: Reddit (0 → 3K MRR over 6 months)

Reddit is where you get **early feedback + early traction + niche-audience qualitative data** that no other platform delivers.

- Reddit users hate marketers but "appreciate if you can explain the logic and talk to them like adults."
- Show-don't-tell: video demos > written claims.

#### Aayush's Reddit playbook (3 steps)

1. **Make a list of 15+ subreddits where your ICP lives.** Use [Map of Reddit](https://github.com/anvaka/map-of-reddit) (free open-source GitHub project) — enter one subreddit, get the map of related ones. Smaller subreddits (5K+ members) are often better — mods are more forgiving, audiences are more niche, fewer rules.
2. **Pick one feature your product solves. Make a short video demo. Explain why you built it.** Wrap in problem→solution→story framing ("me or my friend was facing this problem, so I built this feature"). Add UTM tracking to your CTA link. Post to one subreddit. Analyze performance.
3. **Tweak copy, repeat on next subreddit. One subreddit per day.** Never post to all in one day — Reddit audiences overlap and you'll look spammy.

#### Negativity is the entry fee

- "Yes, we got hate. You will get hate. You will get banned. It's okay." Develop a thick skin. Have backup accounts.
- The qualitative engagement data — comments, mood, vibe — is what makes Reddit worth it. Posts with 0 upvotes still teach you something.

### Phase 2: SEO (3K → 12K+ MRR over the next 12 months)

Aayush stumbled into SEO accidentally: he wrote support articles for early customers (e.g., "how to create OpenAI API keys"). One ranked #1 on Google for 6-8 months. They realized Google was a real inbound channel. Then they did keyword research deliberately.

#### Aayush's SEO playbook

1. **Know your exact positioning in the market** — where your customer locates you in the landscape. For Elephas: "ChatGPT Mac apps" was the wedge ("ChatGPT apps" too broad; "ChatGPT Mac apps" had real demand and few competitors).
2. **Keyword research targeting low-volume, high-intent, low-competition.** Ahrefs filter: KD <20 and volume >500. Skip high-volume keywords until you have domain authority.
3. **Make a list of 30-50 topics. Start with 2-3 posts/week, scale to 6-7.**
4. **Use AI as research assistant, not writer.** Find what's already working, make a scaffold/outline, then add net-new info — your personal insights, user data, market intelligence. *"As long as you can add net-new information to the internet, you'll win with SEO."*

#### Big-win article example

`18 best ChatGPT Mac apps free and paid` — listicle highlighting all the best Mac apps in the niche (including Elephas). Ranked #1 on Google → high-intent traffic + conversions. Also pulled in AI-answer-engine traffic (ChatGPT, Perplexity reference the article) — that audience is even higher intent because they've already made up their mind to buy.

### Why this works in harmony

- **Reddit** = fast feedback, niche traction, early audience qual data.
- **SEO** = sustainable scalable high-intent traffic.
- Reddit hits a diminishing-returns wall after ~$3K MRR; SEO compounds without ceiling.

## Build stack

- **Native Swift** Mac app.
- **Claude Code** = primary AI tool ("the #1 AI tool everyone should be using right now"). Used for both dev + marketing tasks. $100/mo Max plan.
- **Ahrefs** $129/mo for keyword research.
- **Neuron Writer** for pre-publish SEO checks.
- **Map of Reddit** for subreddit research.
- **NotifyMe** for mentions monitoring (Reddit + social).
- **ClickUp** for project management.
- **Discord** for both team comms AND user community (active feedback channel).
- **SuperBlock** for hosting; **Mailerlite** for email; **Plausible** for analytics; **Google Search Console** for SEO.

## Closing advice

**"Put more buy buttons on the internet."** Most founders build in silence for 6 months with only a free signup — and "nobody buys" is what they learn. The growth from a real buy button (does the prospect flinch, ignore, or pay?) is unlike anything else. Aayush + Kumar combined have 30+ failed projects before Elephas. "Get failure out of the way as fast as possible. Test ideas in short sprints. Fail fast, learn fast. Double down on what works."

## Sources

- [How I Built a $13K/Month SaaS — Aayush, Elephas](../../raw/transcripts/2026-01-21_how-i-built-a-13k-month-saas_R4BS_UiTBPw.md)

## Related

- [[Starter Story]] — channel
- [[Reddit Distribution Playbook]] — primary case study (paired with Roman/Goji Berry)
- [[Google Search Stack]] — Mickey's adjacent organic+paid Google playbook
- [[Boring Niche Thesis]] — adjacent "find an underserved keyword cluster" framing
- [[Indie App Founders]] — synthesis
