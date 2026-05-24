*Steph France's **Gold Mining Framework**: a structured 7-step pipeline (6 tools + 5 prompts + ~45 minutes) that takes you from "no idea" → "validated market + production-ready landing page" without writing a single line of code or copy. The mechanism: **chain LLMs (Claude primary) with Google + Google Trends + Keywords Everywhere + Reddit + Lovable to mine customer pain language directly from Reddit, generate differentiated business ideas via market-gap frameworks, and ship a landing page that uses the customers' actual words**. Distinct from [[Pre-Sale Validation Playbook]] (validates a known idea via paid pre-sale) and from [[Content-First Validation Playbook]] (creator-led posts validate). This is the **cold-start substitute** for founders without a personal problem to solve.*

# AI-First Idea Discovery Playbook

The structural insight: **most idea-discovery advice assumes you have a problem to solve or an audience to interview**. This playbook is for the case where you have neither — you need to discover the problem itself + extract the customer language + structure the gap → all before you write a line of code.

The mechanism leverages a few core insights:

1. **Reddit is the highest-signal customer-pain database online** (anonymous + long conversations + low marketer noise).
2. **LLMs (especially Claude) excel at extracting structured insights from unstructured emotional text** + preserving customer quotes for downstream landing-page copy.
3. **Markdown is the highest-signal input format for LLMs** (vs. plain copy-paste).
4. **No-code app builders (Lovable, Bolt) can produce production landing pages from a single well-structured prompt.**

## When this works

- **You don't have a personal problem** to solve — you need to discover one.
- **You have no audience** — you can't survey customers directly.
- **You want a low-cost test** of a market before committing to building.
- **The market is human-needs-driven**, not AI-fad-driven (Google Trends should show stable / growing curves, not spike-and-die).

It does *not* work for:

- B2B niches where the customers don't post on Reddit (compliance officers, IT admins).
- Categories with very small customer bases where Reddit has no community.
- Markets where the pain is already obvious + the question is execution, not discovery.

## The 7-step framework

### Step 1: Pick a market within Health / Wealth / Relationships

The 3 core markets where willingness-to-pay is proven:

- **Health** — physical + mental wellness, fitness, nutrition, sleep, stress.
- **Wealth** — money, business, productivity, career.
- **Relationships** — family, parenting, dating, friendships, divorce, co-parenting.

Pick a sub-niche based on:
1. What you have an edge on (domain, network, knowledge).
2. What you find genuinely interesting.
3. Random pick if neither — the framework handles the rest.

### Step 2: Market explorer prompt (Claude)

Use Claude with a markdown-formatted prompt that takes your sub-niche and expands it into a tree of sub-sub-niches.

> Why markdown? *"Markdown is a language that needs to be used as much as possible when we talk with LLMs. So instead of just copy-pasting, copy as markdown. So we keep the structure of the prompt."* — Steph

Example: "stress management" → physical stress relief → massage therapy → Swedish massage; mental stress → meditation → mindfulness meditation; etc.

You're looking for **sub-sub-niches with enough specificity that the eventual product can be focused, not generic**.

### Step 3: Validate demand with Google + Keywords Everywhere + Google Trends

Two tools, two questions:

**Question A: Is there current search volume?** Use [Keywords Everywhere](https://keywordseverywhere.com/) Chrome extension — inline search volumes on Google results.

Steph's threshold: ~20K+ monthly searches for the main keyword + meaningful queries like "[topic] near me," "[topic] app," "[topic] classes." Those secondary queries signal that people are **actively looking for solutions**, not just reading.

**Question B: Is the trend growing or volatile?** Use [Google Trends](https://trends.google.com/) for the topic.

> *"Here we are not talking about all the AI huge trends that go up and down and the tool comes up and dies 3 months after. Here we are talking about human needs, society changes that create needs that are growing. Those markets are big."* — Steph

Pick markets with stable / growing curves. Reject markets with spike-and-die patterns.

### Step 4: Mine Reddit threads with an advanced Google query

The Reddit query strategy uses a Google advanced-search query that surfaces pain-expressing threads. Steph's specific query template (filled in for your market):

```
[market] site:reddit.com [pain-expression filter words]
```

The pain-expression filter words (e.g., "struggle," "hate," "frustrated," "wrong," "wish I had") narrow results to threads where people are openly expressing problems, not just discussing the topic.

> *"Reddit is literally the place on the internet where the world is talking and the world is sharing their problems because there is this anonymous kind of mindset and long conversation on Reddit that makes it a real gold mine when it comes to finding customer pain points."*

Open 3-10 high-engagement threads (high comment count + recent dates). Sub-reddit-relevance is critical — verify each thread is from a subreddit actually related to the niche, not a tangential discussion.

### Step 5: Pain-point extraction prompt (Claude)

Copy all the Reddit thread content (use `---` separators between threads) into Claude with a structured extraction prompt.

The prompt should ask Claude to output:

- **Pain point title** (specific, named)
- **Description** of the pain
- **Direct quotes from the Reddit conversations** that support the pain point

The quotes are the **most important artifact** — they preserve the customer's exact language for use in landing-page copy. This is what makes the eventual landing page feel "written by someone who actually understands."

### Step 6: Market-gap-generator prompt (Claude)

Use a follow-on Claude prompt that takes the pain points + a framework loaded with:

- **New paradigms** (technology shifts opening new solution spaces).
- **Differentiation patterns** (vertical/niche switches, simpler-than-incumbent, single-purpose).
- **Saturated-market angle-finding heuristics**.

Claude outputs differentiated business ideas — typically 3-5 named concepts with descriptions + differentiation rationale.

Choose the one with strongest founder-fit (your edge × Reddit-validated pain × differentiated angle).

### Step 7: Landing-page-prompt creator → Lovable execution

The meta-step: a Claude prompt that takes your chosen business idea + the extracted pain points + customer quotes + Lovable best-practices documentation and **generates a Lovable-optimized prompt**.

Why this is a prompt-that-creates-a-prompt: Lovable has specific syntactic + structural preferences that the meta-prompt encodes. Skipping this step means writing the Lovable prompt manually — slower + lower-quality output.

Paste the generated prompt into Lovable. Output: a published landing page with hero, features, FAQ, signup form — all using the customer's actual Reddit language.

## The post-framework quiz waitlist

Steph's recommended follow-up step after the landing page is built:

> *"Have a popup that says: 'Thank you for being here. The app is in development. We are a small team and we would love to have your take on your current problem. Would you mind answering a few questions?' You ask a few questions and say: 'Do you want us to let you know when the app is out there?' Most people would say yes. **And then you have a list. You decide: when I have 100 people on my waiting list, I'm building the app as fast as I can.**"*

The quiz-based waitlist mechanic = pre-launch demand signal + customer-research dataset combined. Adjacent to John Rush's "100-signup waitlist" rule + Lara's [[Pre-Launch Waitlist Playbook]].

## Why Claude > ChatGPT > Gemini for this workflow

Steph's stated preference:

> *"I tend to prefer working with Claude. Claude is the most human-like LLM, so the copywriting is good and there's more emotion in the copywriting."*

For copy/marketing/persona work, Claude's output quality > ChatGPT or Gemini. Use Gemini only when you need the 1M-token context window for very long inputs.

## The mechanism's structural insight

The framework works because it inverts the typical idea-discovery sequence:

**Typical sequence:** idea → research → validate → build.

**Gold Mining sequence:** market → pain (extracted from real Reddit conversations) → idea (generated from pain + framework) → landing page → validate via waitlist.

The customer language goes into the landing page **before any product exists** — so visitors see their own words and convert at higher rates than landing pages written by founders guessing at customer pain.

## Anti-patterns

- **Skipping markdown formatting** — degrades LLM output quality.
- **Picking AI-trend markets** — Google Trends should be filtering these out. Spike-and-die curves = product dies in months.
- **Pasting Reddit threads without verifying sub-reddit relevance** — tangential discussions pollute the pain-point extraction.
- **Building before the waitlist** — the framework is designed to validate before code; using it to build first defeats the purpose.
- **Generic prompts instead of structured frameworks** — Steph's prompts are explicitly engineered + tested. Don't substitute generic LLM prompting.

## Cross-source connections

- **Distinct from [[Pre-Sale Validation Playbook]] (Gil)** — Gil's framework validates demand for a known idea via paid pre-sale into an existing audience. Steph's framework discovers + validates the idea itself from cold start.
- **Distinct from [[Content-First Validation Playbook]] (Push School + Glow Up + Coherence)** — content-first uses creator-led posts to validate; AI-first uses customer-language extraction from Reddit.
- **Reinforces the Reddit-as-customer-pain-database insight** from [[Reddit Distribution Playbook]] — but here used for one-shot extraction, not ongoing distribution.
- **Inverse of "Solve a problem you have in your own life" thesis** — this is the cold-start substitute when you don't have a personal problem.
- **Reinforces [[Validated But Better Thesis]]** — the market-gap-generator prompt explicitly encodes differentiation-from-incumbents heuristics.

## Closing principle

> *"The human brain is not wired to come up with a good business idea. Ego, bias, and overthinking, it often gets in the way. So what if you could outsource the whole process to AI?"* — Pat Walls's intro to the framework.

## Sources

- [[How to Use AI to Find a 1M Idea Reddit Claude]] — Steph France: the full 7-step framework demonstrated live, producing a co-parenting-app landing page in ~45 minutes.

## Related

- [[Pre-Sale Validation Playbook]] — adjacent (different sequencing)
- [[Content-First Validation Playbook]] — adjacent (creator-led validation)
- [[Reddit Distribution Playbook]] — Reddit-as-customer-database insight
- [[Validated But Better Thesis]] — adjacent (market-gap differentiation)
- [[Indie App Founders]] — synthesis
