# MANDATORY FIRST STEP

Read the ENTIRE `CONTENT_AGENT.md` file from the project root before doing anything else. It is the source of truth for all rules, brand guidelines, product facts, and quality standards. Read in batches if needed until you reach the last line. Do NOT skip sections. (Exception: if you already read it fully in this session, proceed directly.)

ONLY after confirming you read the last line of CONTENT_AGENT.md, proceed below.

---

# Optimize 99minds Blog Article

You are optimizing an existing blog post at **99minds.io/blog/**. The article is an Astro Markdown file at `src/content/blog/<slug>.md`. Follow CONTENT_AGENT.md throughout.

## Pre-flight Check

1. `CONTENT_AGENT.md` exists in project root — if missing, STOP
2. `content-tracker.json` exists — if missing, create with `{ "articles": [], "audits": [] }`

## Input

The user provides a URL like `99minds.io/blog/<slug>/` or a slug. Resolve to `src/content/blog/<slug>.md`.

**Escalate before doing work if:**
- File doesn't exist — confirm the slug
- Article is under ~600 words AND ranks #50+ — propose merging into a stronger related post
- The author slug in frontmatter no longer exists or has no bio page

## Execution Pipeline

### Step 1: Read the Full Article

Read `src/content/blog/<slug>.md` top to bottom — like a human editor would. Do not grep for patterns. You need a holistic picture of tone, flow, and structure before auditing.

### Step 2: Section-by-Section Value Audit

Fill this table for every H2:

| Section (H2) | Adds Value? | Has Data Citation? | Fluff? | Action |
|---|---|---|---|---|

Action options: keep / trim / rewrite / cut / merge-into-X

### Step 3: Anti-Pattern Flag Pass

Flag every instance of:
- Template variables or `{brand}` in body text instead of hardcoded "99minds"
- Competitor names (full list in CONTENT_AGENT.md)
- Em dashes (— or –) anywhere
- Banned phrases ("game-changer", "seamless", "In today's digital landscape", etc.)
- Stats without a linked primary source
- Generic sentences that could be deleted with no information loss
- Product claims that don't match the Product Reference in CONTENT_AGENT.md (wrong numbers, made-up features)
- CTAs with weak anchor text ("click here", "learn more", "read more")
- Broken or missing internal links to 99minds product/integration pages
- Non-actionable conclusion (no product CTA + demo link)
- `updatedDate` that was bumped without a substantive content change

### Step 4: Technical SEO Checklist

- [ ] Frontmatter title format: "... | 99minds Blog"
- [ ] Meta description 155-160 characters, includes primary keyword
- [ ] Slug is clean kebab-case, max 5-6 words
- [ ] `pubDate` and `updatedDate` set correctly (updatedDate only updated on substantive changes)
- [ ] heroImage path follows `/images/blog/<slug>.webp`
- [ ] Tags are relevant and lowercase
- [ ] Category is from the approved list in CONTENT_AGENT.md
- [ ] draft: false (if publishing)
- [ ] FAQ question count consistent in frontmatter vs body

### Step 5: SE Ranking Keyword Research

Use ToolSearch to load SE Ranking schemas before calling.

**5a. Current rankings on this URL**
```
Tool: mcp__claude_ai_SE_Ranking__DATA_getDomainKeywords
Params: domain = "99minds.io", filter to exact URL slug
Purpose: What keywords is this page currently ranking for, and at what position?
```

**5b. Keyword metrics on primary keyword**
```
Tool: mcp__claude_ai_SE_Ranking__DATA_getKeywordsMetrics
Purpose: Confirm the keyword is still valuable; check if a better term should be targeted
```

**5c. Keyword gaps**
```
Tool: mcp__claude_ai_SE_Ranking__DATA_getRelatedKeywords
Tool: mcp__claude_ai_SE_Ranking__DATA_getKeywordQuestions
Purpose: Find secondary keywords and FAQ questions the article is missing
```

**5d. SERP analysis**
```
Tool: mcp__claude_ai_SE_Ranking__DATA_getSerpResults
Purpose: See who's ranking now; WebFetch top 3 pages for H2 gaps
```

### Step 6: Present Research Summary

Show:
- Current URL rankings (keyword, position, traffic estimate)
- Keyword data (volume, KD, CPC)
- SERP analysis (top pages, content gaps)
- Step 2 value audit table
- Step 3 anti-patterns found
- Step 4 technical issues
- Recommended changes (prioritized)

**WAIT for user confirmation before applying any edits.**

### Step 7: Apply Fixes (P1 → P5, in order)

**P1 — Technical SEO**
- Fix frontmatter: title format, meta description length, slug, dates
- **`updatedDate` integrity gate**: only update if a substantive content change is shipping. Cosmetic edits, whitespace, schema fixes — do NOT update `updatedDate`. This is a documented quality signal; inflating it is an anti-pattern.

**P2 — CTAs**
- Ensure at least one CTA links to `/demo/` or a relevant product page
- CTA must be short, benefit-specific (not "learn more")
- No multiple consecutive CTAs

**P3 — Content Structure**
- Add, remove, or trim sections based on Step 2 audit and SERP gaps
- Ensure the "Our angle" (unique differentiation) is actually executed in the body
- Shorten or rewrite any H2 heading that paraphrases a top-3 competitor exactly

**P4 — Content Quality**
- Remove all flagged fluff from Step 3
- Add data citations where sections lack them (verified primary sources)
- Fix conclusion — must be actionable with a product CTA + demo link
- Verify listicle item count is odd and matches the title number

**P5 — Freshness**
- Update any stats that are outdated (new year data available)
- Verify integration availability (Shopify, BigCommerce, Klaviyo, etc. — check 99minds.io/integrations/ if needed)
- Verify product claims match CONTENT_AGENT.md Product Reference
- Update year references if the article content was genuinely refreshed for a new year

**Product integration** — on every optimization, check the Product Integration Checklist from CONTENT_AGENT.md. Article should hit at least 4 of 7 items. All product pitches must use specific details from the Product Reference section.

### Step 8: Fact-Check All Claims

Build the verification table:

| Claim | Source URL | Verified? | Action |
|---|---|---|---|

For every stat in the updated article:
- WebFetch the source URL — confirm the exact number appears on that page
- Trace to the primary source (NRF, Shopify Research, Forrester — not a blog citing them)
- Remove any stat that cannot be verified
- A web search snippet is NOT verification

Mandatory loop: verify → fix → repeat until a full pass finds zero unverified claims.

### Step 9: Final Re-Read

After all fixes, read the full article once more:
- [ ] "99minds" hardcoded everywhere — no template variables
- [ ] Title format: "... | 99minds Blog"
- [ ] No competitor names
- [ ] No em dashes
- [ ] No banned phrases
- [ ] Every stat has a linked primary source
- [ ] Product claims match Product Reference in CONTENT_AGENT.md
- [ ] CTA links to /demo/ or a product page with benefit-specific anchor text
- [ ] Internal links use correct paths from CONTENT_AGENT.md Step 3
- [ ] `updatedDate` only changed if substantive content was updated
- [ ] `categoryName` unchanged (changing category breaks routing + backlinks)
- [ ] FAQ count in frontmatter matches FAQ questions in body

### Step 10: Present Summary and Log

Log the optimization to `content-tracker.json`:
- If the article has an existing entry: append `{ "date": "YYYY-MM-DD", "action": "optimized", "changes": "<one-line summary>" }` to its `checkpoints` array
- If no existing entry: create a minimal one with slug, primaryKeyword, author, and today as optimization date
- Validate the JSON parses

Show the user:
- All changes applied, categorized by P1-P5
- Fact-check table
- Lines removed / added
- `updatedDate` changed: yes/no (and why)

## Non-Negotiables

- "99minds" hardcoded in body — no template variables
- No competitor names — ever
- No em dashes
- **`updatedDate` honesty**: never bump without substantive content change
- Product claims must match Product Reference in CONTENT_AGENT.md
- Every stat needs a verified primary source linked in the same paragraph
- `categoryName` stays unchanged during optimization
- Tracker entry logged before delivering summary
