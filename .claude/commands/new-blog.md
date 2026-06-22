# MANDATORY FIRST STEP

Read the ENTIRE `CONTENT_AGENT.md` file from the project root before doing anything else. It is the source of truth for all rules, brand guidelines, product facts, and quality standards. Read in batches if needed (`offset=0, limit=200`, etc.) until you reach the last line. Do NOT skip sections. (Exception: if you already read it fully in this session, proceed directly.)

ONLY after confirming you read the last line of CONTENT_AGENT.md, proceed below.

---

# Create New 99minds Blog Article

You are creating a new blog article for **99minds.io/blog/**. The output is an Astro Markdown file at `src/content/blog/<slug>.md`. Follow CONTENT_AGENT.md throughout — this file tells you WHEN each section applies.

## Pre-flight Check

Before starting, verify:
1. `CONTENT_AGENT.md` exists in the project root — if missing, STOP and tell the user
2. `content-tracker.json` exists at the project root — if missing, create it with `{ "articles": [], "audits": [] }`

## Input

The user provides a topic (e.g., "loyalty programs for Shopify" or "how to reduce returns with store credit"). Extract:
- **Content type**: standard article / listicle / comparison / how-to (infer from topic; ask only if truly ambiguous)
- **Author**: ask only if not provided

## Execution Pipeline

### Step 0: Niche-Fit Gate

Per CONTENT_AGENT.md Niche-Fit Gate — answer in writing: "Why is 99minds.io a credible voice on this topic?"

Acceptable: 99minds has a product for it, serves businesses on this platform, has case study results in this area, or the topic is core e-commerce retention strategy.

Unacceptable: "the keyword has volume", "competitors rank for it", "it's trending."

If the answer is unacceptable, stop and ask the user before proceeding.

### Step 0b: Existing Coverage Check

Search for existing blog posts on this topic:
- Glob for `src/content/blog/**/*.md` matching the topic slug
- Grep the topic keyword across existing post titles

If a closely matching post exists AND ranks #11-50 (from SE Ranking), recommend `/optimize-blog` on that URL instead — optimization preserves link equity a new article would split.

### Step 1: SE Ranking Keyword Research

Use ToolSearch to load SE Ranking tool schemas before calling. Run all of these:

**1a. Keyword metrics** (`mcp__claude_ai_SE_Ranking__DATA_getKeywordsMetrics`)
- Get volume, KD, CPC for the target keyword
- If KD > 65, find a long-tail variation with KD < 40
- If a broader term has 2x+ more volume, recommend targeting that instead

**1b. Related + similar keywords** (`getRelatedKeywords`, `getSimilarKeywords`)
- Find 10-15 secondary keywords to weave into the article

**1c. Long-tail keywords** (`getLongTailKeywords`)
- Identify phrases for H2/H3 headings

**1d. Question keywords** (`getKeywordQuestions`)
- Find "how to", "what is", "why" questions for the FAQ section

**1e. Cannibalization check** (`getDomainKeywords` on 99minds.io)
- Filter by the topic keyword to find existing ranked pages
- If 99minds.io already ranks #1-10: recommend updating that page instead

**1f. SERP analysis** (`getSerpResults`)
- Get top 10 ranking pages
- WebFetch the top 3 to extract H2/H3 structure, word count, unique angles
- Build the differentiation table (what ALL cover / what NONE cover / our angle)

If you cannot fill the "Our angle" column concretely, stop and return to Step 0 with the user.

### Step 2: Web Research

- WebSearch for current statistics, industry data, platform updates relevant to the topic
- WebFetch official sources to verify stats (Shopify Research, NRF, Forrester, Loyalty360, etc.)
- Find data with PRIMARY sources — not aggregator blogs

### Step 3: Internal Linking Strategy

Identify 4-6 internal links from CONTENT_AGENT.md Step 3 (product pages + integration pages + related blog posts). Match links to sections where they're contextually relevant.

### Step 4: Present Keyword Research Summary

Show the full summary per CONTENT_AGENT.md Step 5 format:
- Primary keyword (volume, KD, CPC, intent)
- Top secondary keywords
- Existing 99minds.io rankings
- SERP analysis (format, avg word count, coverage gaps)
- Our angle
- Internal link targets

**WAIT for user confirmation before writing.**

### Step 5: Footprint Check

Read `content-tracker.json`. Choose for this article — each DIFFERENT from the last 2 entries:
- Structural archetype: A (table-led) / B (narrative) / C (question-led) / D (data study)
- Opening hook: stat-led / problem-led / scenario-led
- CTA placement: mid / end / mid+end

### Step 6: Write the Article

Generate `src/content/blog/<slug>.md` per CONTENT_AGENT.md Step 6:

**Frontmatter** — title, description (155-160 chars), pubDate, updatedDate, author, heroImage, tags, category, draft: false

**Body structure** — match the article type (guide/listicle/comparison) from CONTENT_AGENT.md Step 6b

**Body content rules:**
- Open with the chosen hook (stat/problem/scenario) — include primary keyword in first 100 words
- Every H2 has at least one verified data citation with a linked source
- Every sentence teaches something or helps the reader decide — zero fluff
- 60-70% bullets/lists, 30-40% prose
- Max 3 sentences per paragraph
- Bold key stats and decision-critical terms
- Tables for 3+ items across 3+ attributes
- Place CTA per footprint check (formatted as a horizontal rule block per CONTENT_AGENT.md)
- FAQ section last: 6-8 questions from Step 1d, each answer self-contained

**Brand rules (most violated — read carefully):**
- Hardcode "99minds" in all body text
- Title: "Article Title | 99minds Blog"
- NEVER mention competitor names (full list in CONTENT_AGENT.md)
- NEVER use em dashes (— or –)

**Product integration:** hit at least 4 of 7 checklist items from CONTENT_AGENT.md Product Integration Checklist. All product claims must match the Product Reference section in CONTENT_AGENT.md.

### Step 7: Fact-Check All Claims

Build the verification table:

| Claim | Source URL | Verified? | Action |
|---|---|---|---|

For every stat and number: WebFetch the source URL and confirm the exact figure appears on that page. Remove any unverifiable stat. A search snippet is not verification.

Mandatory verification loop: verify → fix → repeat until a full pass finds zero unverified claims.

### Step 8: Final Review

Read the generated file and confirm:
- [ ] "99minds" hardcoded throughout — no template variables in content
- [ ] Title: "... | 99minds Blog"
- [ ] Meta description 155-160 characters
- [ ] No competitor names anywhere
- [ ] No em dashes anywhere
- [ ] Every internal link uses the correct path from CONTENT_AGENT.md Step 3
- [ ] Listicle item count in title equals body count (odd number)
- [ ] FAQ question count matches frontmatter faqCount
- [ ] CTA links to /demo/ or a specific product page
- [ ] Product claims match the Product Reference section in CONTENT_AGENT.md
- [ ] Footprint: archetype/hook/CTA differ from last 2 entries in content-tracker.json
- [ ] Tracker entry appended to content-tracker.json (JSON parses cleanly)

### Step 9: Deliver to User

Include:
- Keyword research summary
- Niche-fit answer
- Author used
- Content structure overview (H2 outline)
- Fact-check table
- Internal link map
- Footprint choices (archetype, hook, CTA placement)
- First /content-report checkpoint date (publish date + 14 days)
- Hero image needed: `/images/blog/<slug>.webp` (note dimensions and content description so user can create or request it)

## Non-Negotiables

- Hardcode "99minds" in body — never template variables
- No competitor names — ever (full list in CONTENT_AGENT.md)
- No em dashes
- Product claims must match Product Reference in CONTENT_AGENT.md — no made-up numbers
- Every stat needs a verified primary source linked in the same paragraph
- Listicle item counts are odd (5, 7, 9, 11, 13) — title number must equal body count
- Footprint rotation: archetype/hook/CTA each differ from last 2 tracker entries
- Append tracker entry before delivering
