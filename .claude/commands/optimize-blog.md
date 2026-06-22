# MANDATORY FIRST STEP - DO THIS BEFORE ANYTHING ELSE

Read the ENTIRE `CONTENT_AGENT.md` file from the project root from line 1 to the last line. The file is ~2500 lines — read in batches: `Read(offset=0, limit=200)`, `Read(offset=200, limit=200)`, etc., until you reach the end. Do NOT skip sections. Do NOT ask questions. Do NOT run pre-flight checks. Do NOT start optimizing. Just read it first. (Exception: if the ENTIRE file was already read earlier in this same session, including any edits made since, do not re-read it - proceed directly.)

Why: this file is the source of truth for rules, templates, patterns, checklists, competitor lists, product integration, and quality standards. Past sessions that skimmed it produced mistakes that needed multiple re-reads to fix — reading it once up front is cheaper.

ONLY after you have confirmed you read the last line of CONTENT_AGENT.md, proceed below.

---

# Optimize Blog/Hub Page

You are optimizing an existing blog or learning hub page on testmuai.com. Follow the CONTENT_AGENT.md instruction file you just read — every line of it. The pipeline below tells you when each part of CONTENT_AGENT.md applies; CONTENT_AGENT.md itself remains the source of truth on the rules.

## Pre-flight Check

Verify ALL FOUR before starting. If anything fails, fix it before proceeding.

1. **CONTENT_AGENT.md exists**: use the `Read` tool on `CONTENT_AGENT.md` (lines 1-5). If the file is missing, STOP and tell the user.

2. **Agent skills**: `ls c:/Website/Learninghub-blog/.claude/skills/agent-skills/README.md`
   - If missing: `cd c:/Website/Learninghub-blog && git clone https://github.com/LambdaTest/agent-skills.git .claude/skills/agent-skills`

3. **Browser Cloud SDK**: `ls node_modules/@testmuai/browser-cloud/package.json`
   - If missing: `npm install @testmuai/browser-cloud`
   - Used for fact-checking when WebFetch fails (403, JS-rendered pages)
   - Credentials: username `keys`, accessKey `RHTeZ4KrrfUIMN3q7jBkrGdaF3UUSJZmGYg2XY5LSXdHfhvzJd`

4. **Product context files**: `ls c:/Website/Learninghub-blog/product-context/` — 11 product context MD files (KaneAI, Kane CLI, Agent Testing, Browser Cloud, HyperExecute, Automation Cloud, App Automation, Real Device Cloud, Real-Time Testing, Test Management, Accessibility Testing). If the folder is missing, STOP and tell the user.

Do not proceed until all four pass. The browser-cloud check matters because Ahrefs blogs and several SaaS sites return 403 to WebFetch — without it, fact-checking silently degrades to web-search snippets, which the rules forbid.

## Input

The user provides a URL like `testmuai.com/blog/<slug>/` or `testmuai.com/learning-hub/<slug>/`. Extract the file path: `pages/blog/<slug>/index.js` or `pages/learning-hub/<slug>/index.js`.

**Edge cases — escalate to the user before doing work:**
- Path doesn't resolve to a file → confirm the slug or get a different URL.
- Article body is under ~800 words AND currently ranks #50+ → propose merging into a stronger sibling article instead of rewriting (cheaper for SEO; consolidates link equity).
- The article's `categoryName` is in a deprecated category → confirm whether to recategorize as part of the optimization.
- The original author no longer exists in `LhAuthorList.json`, OR their `expertise[]` no longer matches the article's topic → flag with 2-3 candidate replacements; do not silently re-author.

## Execution Pipeline

### Step 1: Read the index.js Top to Bottom

Read the entire file from line 1 to the last line — like a human editor would, not chunked-grepping for patterns. The remaining audit steps depend on having a holistic mental picture of the article first; if you skip ahead to grepping, you miss tone and flow issues that don't match a regex.

### Step 2: Section-by-Section Value Audit

Fill this table for every H2:

| Section (H2) | Adds Value? | Has Data Citation? | Fluff? | Action |
|---|---|---|---|---|

Action options: keep / trim / rewrite / cut / merge-into-X.

### Step 3: Anti-Pattern Flag Pass

While reading, flag every instance of:
- Hardcoded brand text using `{BrandName}` or `${BrandName}` in body content (only `${brandMetaName}` belongs in title/OG/schema)
- "TestMu AI AI-native" / brand+AI repetition in adjacent words
- Outdated device-count claims ("3000+ devices", "5000+ devices" → must be 10,000+ real devices; browser/OS combinations are correctly 3,000+ - don't conflate the two metrics)
- Competitor names (the 40+ banned list is in CONTENT_AGENT.md)
- Em dashes anywhere
- Filler transitions and banned phrases
- Generic sentences that could be deleted with no information lost
- Stats without a linked primary source
- `target="_blank"` on internal links
- `text-lambda-900` (should be `text-blue-80`)
- Missing `key` props on Anchors inside LearningHubNote
- Bare HTML tags without a Text wrapper
- Non-actionable conclusion (no product CTA + docs link)
- `class=` instead of `className=`

### Step 4: Technical SEO Checklist

Run the 18+ automated checks from CONTENT_AGENT.md (meta length, schema integrity, breadcrumb, FAQ count match, trailing slashes on internal links, OG image declared, etc.).

### Step 5: Ahrefs Keyword Research

Run all 5 calls:
- `keywords-explorer-overview` — volume, KD, parent topic, intents
- `site-explorer-organic-keywords` on the exact URL — current rankings (which keywords this page actually wins)
- `keywords-explorer-matching-terms` — secondary keywords, question keywords for FAQ gaps
- `keywords-explorer-related-terms` — also-rank-for keywords. These often surface why a page is stuck at #11-15: it covers the head term but not the related cluster Google expects.
- `serp-overview` — top 10 ranking pages, content gaps, differentiation

**Ahrefs backup**: if an Ahrefs call fails with a connection/unavailable error, fall back to the Semrush API via `node scripts/semrush.mjs <command>` per CONTENT_AGENT.md "Backup data source: Semrush API" (label Semrush-sourced numbers; backup only).

WebFetch the top 2-3 competitor pages to extract H2 structure and find content gaps. If WebFetch returns 403, fall back to Browser Cloud `client.scrape({ url, format: 'text' })`.

### Step 6: Present Research Summary

Show the user:
- Keyword data (volume, KD, parent topic)
- Current rankings on this URL
- SERP analysis (who ranks, DR, refdomains)
- Content audit findings (Step 2 value table + Step 3 anti-patterns + Step 4 technical issues)
- Recommended changes

**WAIT for user confirmation before applying any edits.**

### Step 7: Apply Fixes (P1 → P5)

Apply in this order. Order matters because P1 (technical) is mechanical and unblocks P3 (structure), and P5 (freshness) shouldn't run until the body is final.

**P1 — Technical SEO**
- Meta, schema, dates, trailing slashes, variable usage (`${brandMetaName}` in title/OG only), imports.
- **`dateModified` integrity gate**: only bump `dateModified` if a substantive content change ships in this pass. Cosmetic, whitespace, or schema-only edits leave the date alone. Same rule for year stamps in titles.

**P2 — CTAs and Notes**
- CTA/Note counts are ranges, not a template: 1-2 CTAs + 1-2 Notes (including the disclosure Note). Never back-to-back; full H2 between any two; different CTA variants.
- **AI authorship disclosure**: if the article lacks a `LearningHubNote` at the END of the body (immediately before the FAQ section) naming the author + matching expertise tag + linking to `/editorial-policy-processes/`, add it. If a legacy disclosure exists at the top, MOVE it to end-of-body.

**P3 — Content Structure**
- Add, remove, or trim sections; fix headings; shorten TOC names (under ~30 chars).
- **Overview box**: update if present; ADD one if the article qualifies (comparison, listicle, or explainer with 2+ comparison-style sections / "vs" keyword target) and lacks it.
- **Originality check** for each H2: if a section paraphrases top-3 SERP competitors, rewrite it using TestMu AI's own data, screenshots, or angle.
- **First-hand experience signals**: every article needs at least one real artifact (Browser Cloud screenshot, real build URL, real console output).

**P4 — Content Quality**
- Remove fluff, add data citations, fix conclusion.
- **Title check**: if the title is clickbait, has exclamation marks, or its listicle number doesn't match the body item count, fix it.

**P5 — Freshness**
- Update years, verify tool names, pricing, product claims (10,000+ real devices, 3,000+ browser/OS combinations - never swap the two).
- **YMYL tier**: cite standards bodies only (OWASP, W3C, NIST, ISO, gdpr.eu). Add `dateReviewed` to schema.
- **Author re-verification**: re-check `LhAuthorList.json` — does the current author's `expertise[]` still match the optimized topic?

**Product integration in every section where it fits naturally:**
- **Product pitch grounding (MANDATORY)**: read the `product-context/*.md` file(s) matching the topic BEFORE writing or rewriting pitch sections. At least ONE product pitch must be grounded in a context file read this session.
- Link to product pages (`/test-intelligence/`, `/test-analytics/`, `/kane-ai/`, `/real-device-cloud/`, `/test-manager/`)
- Link to docs (`/support/docs/...`)
- Use LearningHubNote with registration CTA where appropriate

**Code examples should use:**
- Selenium Playground: https://www.testmuai.com/selenium-playground/
- Ecommerce Playground: https://ecommerce-playground.lambdatest.io/
- agent-skills patterns from `.claude/skills/agent-skills/`

### Step 8: Fact-Check All Claims (Separate Pass)

Build the table:

| Line | Claim | Source URL | Verified? | Action |
|---|---|---|---|---|

For every stat, date, URL, or real-world example:
- WebFetch each cited URL, confirm the exact number exists on that page.
- If WebFetch fails (403), fall back to Browser Cloud `client.scrape({ url, format: 'text' })`.
- Trace stats to the PRIMARY source (McKinsey itself, not a blog citing McKinsey).
- Verify own product claims (10,000+ real devices, 3,000+ browser/OS combinations).
- Remove unverifiable stats; fix wrong dates and links.
- Every data claim names its source in the same paragraph: linked `<Anchor>` on first mention, plain text name on subsequent mentions.
- Web search snippets are not a verification source — WebFetch the actual page.

Run the Mandatory Verification Loop from CONTENT_AGENT.md: verify → fix → repeat until a full pass produces zero issues.

### Step 8b: Verify Code Examples on TestMu Cloud

If the article contains test automation code (Selenium, Playwright, Cypress, Appium):
1. Extract each example.
2. Run it on TestMu AI cloud via `@testmuai/browser-cloud`.
3. If it fails, fix it in the article.
4. Use agent-skills patterns at `.claude/skills/agent-skills/`.
5. Skip pseudocode, config snippets, and CLI commands.

### Step 8c: People-First Audit

Per CONTENT_AGENT.md "People-First Audit" — answer in writing, include in the user-facing summary:
1. Who, specifically, is the reader? (role + company size + decision they're making)
2. What will they DO differently after reading?
3. What original value does this article add to the SERP? (was the differentiation table's "Our angle" actually executed?)
4. Will the reader need to search again?

Vague answers fail. Revise and re-audit until all four are concrete.

### Step 9: Final Re-Read

Read the entire body once more after all fixes. Verify:
- "TestMu AI" hardcoded everywhere in body — no `{BrandName}` or `${BrandName}` in content
- Only `${brandMetaName}` in title/OG/schema headline
- Every sentence adds value
- Conclusion is actionable with product CTA + docs link
- Product claims current (10,000+ real devices, 3,000+ browser/OS combos)
- **Product Integration Checklist** — at least 5 of 10 hit (full list in CONTENT_AGENT.md)
- No orphaned references to removed sections
- CTA/Note spacing correct (alternating, full H2 between each)
- TOC names short (under ~30 chars)
- `categoryName` UNCHANGED from original
- FAQ component count matches FAQ schema count
- All internal links have trailing slashes
- No competitor names anywhere
- No em dashes anywhere
- Any image added during optimization is compressed WebP under 100 KB

### Step 10: Present Summary

Log the optimization to `content-tracker.json`: if the page has an entry, append `{date, action: "optimized", changes: "<one-line summary>"}` to its `checkpoints`; if it predates the tracker, add a minimal entry (slug, primaryKeyword, author, today's date as the optimization date). Validate the JSON parses.

Show:
- All changes applied (categorized by P1-P5)
- Fact-check table
- People-First Audit answers (all 4)
- Lines removed/added
- Before/after metrics

## Non-Negotiables

The full ruleset lives in CONTENT_AGENT.md. These are the rules most often violated and worth keeping front-of-mind:

- **Brand name handling**: hardcode "TestMu AI" in body content. `${brandMetaName}` only in title/OG/schema headline. URL variables (`${baseUrl}`, `${resourcesHost}`) are still used.
- **No competitors**: the 40+ banned names are listed in CONTENT_AGENT.md. No links to competitor sites either.
- **`dateModified` honesty**: never bump without a substantive content change. Cosmetic edits don't count.
- **CTA/Note layout**: counts are ranges (1-2 CTAs, 1-2 Notes including disclosure) — do not pad pages to a fixed 2/2 template. Never back-to-back; full H2 between any two; different CTA variants.
- **Tracker**: log the optimization to `content-tracker.json`.
- **`<ul className="list-decimal">` for ordered lists, never `<ol>`.**
- **Listicle item counts are odd** (7, 9, 11, 13, 15). Title number must equal body count.
- **Internal links**: trailing slash on every internal link, never `target="_blank"` on internals, `text-blue-80` not `text-lambda-900`.
- **Stats**: every stat names its source in the same paragraph; primary source preferred; no stat is reused across articles in the workspace.
- **`categoryName` stays unchanged** during optimization.
- **Author verification**: chosen author exists in `LhAuthorList.json`, has the topic in `expertise[]`, and `/learning-hub/author/<slug>/` returns 200.
- **First-hand experience artifact required**: ≥1 real screenshot, build URL, or console output.
- **YMYL topics**: standards bodies only as sources, `dateReviewed` in schema, reviewer named in disclosure Note.
- **Product context**: read the matching `product-context/*.md` before pitching; at least ONE product pitch per article is grounded in its context file.
