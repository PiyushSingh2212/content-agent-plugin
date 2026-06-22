# MANDATORY FIRST STEP - DO THIS BEFORE ANYTHING ELSE

Read the ENTIRE `CONTENT_AGENT.md` file from the project root from line 1 to the last line. The file is ~2500 lines — read in batches: `Read(offset=0, limit=200)`, `Read(offset=200, limit=200)`, etc., until you reach the end. Do NOT skip sections. Do NOT ask questions. Do NOT run pre-flight checks. Do NOT generate any content. Just read it first. (Exception: if the ENTIRE file was already read earlier in this same session, including any edits made since, do not re-read it - proceed directly.)

Why: this file is the source of truth for rules, templates, patterns, checklists, competitor lists, product integration, and quality standards. Past sessions that skimmed it produced mistakes that needed multiple re-reads to fix — reading it once up front is cheaper.

ONLY after you have confirmed you read the last line of CONTENT_AGENT.md, proceed below.

---

# Create New Blog/Hub Article

You are creating a new blog or learning hub article for testmuai.com. Follow the CONTENT_AGENT.md instruction file you just read — every line of it. The pipeline below tells you when each part of CONTENT_AGENT.md applies; CONTENT_AGENT.md itself remains the source of truth on the rules.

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

The user provides a topic like "AI testing tools" or "Cypress vs Playwright". Extract:
- Content type: blog or learning-hub (default: blog)
- Article type: blog post, listicle, comparison, tutorial, guide
- Author name: ask only if not provided

## Execution Pipeline

### Step 0: Niche-Fit Gate

Per CONTENT_AGENT.md "Niche-Fit Gate" — answer in writing: "Why is testmuai.com a credible voice on this topic?"

Acceptable answers:
- TestMu AI has product surface area for it
- We have docs covering it
- We have prior coverage to build on
- An author has it in `expertise[]`
- The topic is testing-adjacent foundational knowledge

Unacceptable: "the keyword has volume", "competitors rank for it", "it's trending".

If the answer is unacceptable, escalate to the user and wait. Do not proceed to Ahrefs — keyword research on an off-brand topic wastes API calls and produces content that won't rank without authority.

### Step 0b: Author Verification

Read `c:/Website/Learninghub-blog/components/LearningChapters/LhAuthorList.json`. Pick an author whose `expertise[]` matches the topic AND whose `about` bio is non-trivial. WebFetch `${baseUrl}/learning-hub/author/<slug>/` to confirm the page returns 200.

For YMYL articles (security/compliance/accessibility/regulated), expertise match is mandatory — Google demands a topic-matched author for YMYL E-E-A-T. If no matching author exists, escalate with 2-3 candidates. Do not silently pick.

### Step 0c: Existing Coverage Check

Before any Ahrefs spend, search the codebase for existing pages on this topic:
- `Glob` for `pages/blog/**/index.js` and `pages/learning-hub/**/index.js` matching the slug
- `Grep` the topic keyword across page titles

If a closely matching page exists AND ranks #11-50, recommend `/optimize-blog` on that URL instead — optimization keeps existing backlinks and link equity, which a new article would split.

### Step 1: Ahrefs Keyword Research

Run all calls from CONTENT_AGENT.md:
- 1a. `keywords-explorer-overview` — volume, KD, parent topic, intents
- 1b. `keywords-explorer-matching-terms` — secondary keywords, limit 20, volume ≥ 100
- 1c. `keywords-explorer-related-terms` — also-rank-for keywords
- 1d. `site-explorer-organic-keywords` on testmuai.com — cannibalization check
- 1e. `serp-overview` — top 10 pages, content gaps, differentiation

If 1d shows the page already exists and ranks, stop and recommend optimization. (This is the fallback if Step 0c missed an existing page — Ahrefs sees pages that filesystem search may not.)

**If an Ahrefs call fails with a connection/unavailable error** (its MCP can drop mid-session), fall back to the Semrush API via `node scripts/semrush.mjs <command>` per CONTENT_AGENT.md "Backup data source: Semrush API" (command map there; key is sourced from CONTENT_AGENT.md, no --env-file needed). LABEL any Semrush-sourced number (its volume/difficulty differs from Ahrefs; CPC is in USD dollars). Semrush is backup only, never the default.

### Step 2: SERP Competitor Analysis

WebFetch the top 2-3 ranking pages. Extract H2/H3 structure, word count, unique angles, and cited stats.

Build the differentiation table:

| What ALL cover | What NONE cover | Our angle |
|---|---|---|

The "Our angle" column is the article's reason to exist. If you can't fill it concretely, the article shouldn't be written — return to Step 0.

### Step 3: Web Research

- WebSearch for current facts, tools, statistics
- WebFetch official docs for technical verification
- Find data citations from PRIMARY sources (McKinsey, CISQ, etc. — not aggregator blogs)

### Step 4: Internal Linking Strategy

Identify 5-8 pages to link to across all 4 repos:
- Learning Hub articles
- Blog posts
- Product pages (`/test-manager/`, `/kane-ai/`, `/test-intelligence/`, `/real-device-cloud/`, etc.)
- Documentation (`/support/docs/...`)
- Free tools (`/free-online-tools/...`)
- Tutorial sections (`/selenium/`, `/playwright/`, etc.)

### Step 5: Present Keyword Research Summary

Show the complete summary in the CONTENT_AGENT.md format. Include SERP analysis and the differentiation table.

**WAIT for user confirmation before generating.**

### Step 5b: Footprint Check (after confirmation, before skeleton)

Read `content-tracker.json` at the repo root. Choose for this article, each DIFFERENT from at least the last 2 entries:
- **Structural archetype** (A table-led / B narrative walkthrough / C question-led / D data study — definitions in CONTENT_AGENT.md "Sitewide Footprint & Measurement")
- **Opening hook** (stat-led / problem-led / scenario-led)
- **Disclosure variant** (1 / 2 / 3)
- **CTA/Note counts within ranges** (1-2 CTAs, 1-2 Notes including disclosure) — do not default to 2/2
- **Overview box yes/no** — required for comparisons and listicles; required CONSIDERATION for explainers with 2+ comparison-style sections or a "vs" keyword target. Record the decision; it fills the tracker's `overviewBox` field.

Also verify velocity: ≤3 AI-assisted articles this week, no same-archetype article publishing the same day. Record all choices — they go into the tracker entry at Step 9.

### Step 6a: Generate File Skeleton

Build the index.js shell first — easier to spot structural issues before the body fills the file:
- Imports (exact list from CONTENT_AGENT.md)
- `learningtoc` array — SHORT names (under ~30 chars), listicle H3s as numbered children
- `faqs` array — 6-10 for blogs, 8-12 for hubs
- Component function shape
- `Layout` with `head` (title with `${brandMetaName}`, meta desc 155-160 chars, keywords, OG tags, Twitter tags)
- Article schema, Breadcrumb schema, FAQ schema — as LITERAL objects, not `.map()` (the FAQ schema component the codebase uses expects literal objects; `.map()` produces serialization edge cases)
- `ArticleContent` with all props
- Empty body sections matching the TOC

### Step 6b: Write Body Content

Fill each H2 section. Content rules from CONTENT_AGENT.md, summarized:

- Open with the hook chosen in Step 5b (stat-led, problem-led, or scenario-led — varied from the last 2 articles). A verified primary-source stat must still appear within the first two sections; it just must not be sentence one of every article on the site.
- Every H2 has at least 1 data citation with linked source
- Every sentence teaches something specific or helps the reader decide
- Zero fluff, zero filler transitions, zero banned phrases
- 60-70% bullet/list content, 30-40% prose
- Max 3 sentences per paragraph
- Bold for key stats and terms
- Tables for comparisons (3+ items across 3+ attributes)
- Actionable conclusion with product CTA + docs link

**Brand name rules — the most-violated rule across past articles:**
- Hardcode "TestMu AI" in body content. Do not use `{BrandName}` or `${BrandName}` in body.
- `${brandMetaName}` ONLY in title, OG title, Twitter title, schema headline.
- URL variables still used: `${baseUrl}`, `${resourcesHost}`.
- LearningHubNote: hardcode "TestMu AI" in text, use the internal `/register/` path for the registration CTA link (NOT `${accountsHost}/register`; no `nobaseurl`, no `target="_blank"`).

**Categories**: use ONLY categories from `components/Blog/BlogList.json`. Open the file and verify the category exists before using it.

**Register the blog in `components/Blog/BlogList.json` (MANDATORY - easy to forget)**: after generating the file, prepend an entry to the array so the blog shows in the `/blog/` listing and counts toward the author's "Blogs: N" byline. The byline (`components/LearningChapters/Author.js`) counts BlogList.json entries by `author` (exact match), NOT the author's `publishedArticles`/`hubs` fields. Entry shape: `{ "url", "title": "<Title> | TestMu AI (Formerly LambdaTest)", "description", "image": "https://assets.testmuai.com/resources/images/meta/<slug>.webp", "category": [...], "author": "<exact name>", "date": "<Month D, YYYY>", "readTime": "<N> min read" }`. Validate the JSON parses.

### Step 6c: E-E-A-T + Product Integration Checklist

After the body is written, run this as a literal checklist. Mark each item ✓ or ✗ in your working notes; fix any ✗ before moving on.

**Google Helpful-Content (all required):**
- [ ] `LearningHubNote` placed at the END of the body, immediately before the FAQ section. Names the chosen author (linked to `/learning-hub/author/<slug>/`) + matching expertise tag + link to `/editorial-policy-processes/`.
- [ ] For YMYL topics, the same Note also names a topic-matched reviewer.
- [ ] At least one first-hand experience artifact: real Browser Cloud screenshot, real TestMu build URL, or real console output. Tell the user where to upload screenshots and which `<Image>` references which file.
- [ ] Title is descriptive, no exclamation marks, listicle item count in title equals body item count.
- [ ] Year stamps only on genuinely refreshed/researched content.
- [ ] Word counts are completeness floors, not goals — no padding.
- [ ] YMYL: cite standards bodies only (OWASP, W3C, NIST, ISO, gdpr.eu); `dateReviewed` in schema; "Reviewed by" line in disclosure Note.

**Product pitch grounding (MANDATORY)**: read the `product-context/*.md` file(s) matching the topic BEFORE writing the pitch sections (file → product → product-page map is in CONTENT_AGENT.md under "Product Context Files"). At least ONE product pitch in the article must be grounded in a context file read this session — capabilities, feature names, and numbers must match the file, not memory — and the pitch must include a contextual internal link to that product's page (the table's "Product page to link" column).

**Product integration — at least 5 of these 10:**
- [ ] 1. "TestMu AI" mentioned in intro or first H2
- [ ] 2. ≥1 product page linked (`/real-device-cloud/`, `/kane-ai/`, `/test-manager/`, `/test-analytics/`, `/test-intelligence/`)
- [ ] 3. ≥1 documentation link (`/support/docs/...`)
- [ ] 4. ≥1 `LearningHubNote` with registration CTA
- [ ] 5. Conclusion has product CTA with docs link
- [ ] 6. Certification linked if relevant (`/certifications/`)
- [ ] 7. Code examples use TestMu cloud config
- [ ] 8. YouTube video embedded if one exists for the topic
- [ ] 9. Free tools linked if applicable (`/free-online-tools/`)
- [ ] 10. In listicles, tool #1 is "TestMu AI (Formerly LambdaTest)" — literal string, not the BrandName variable

**Distribution rules:**
- Each mention highlights a DIFFERENT capability — no repeated pitch
- 3-5 natural mentions total, not every paragraph
- Pitch where the product solves a problem the section is discussing
- CTA/Note counts per the Step 5b footprint choice: 1-2 LearningHubCta (different variants when 2) + 1-2 LearningHubNote (including the disclosure Note; marketing Note optional). Never back-to-back; full H2 between any two; when the article has 2+2, alternate Note → CTA → Note → CTA
- Code examples use testmuai.com playground URLs (Selenium Playground, Ecommerce Playground)
- Reference `.claude/skills/agent-skills/` for correct test automation patterns

### Step 7: Fact-Check All Claims

Build the table BEFORE delivering:

| Line | Claim | Source URL | Verified? | Action |
|---|---|---|---|---|

For every cited stat:
- WebFetch the URL — confirm the exact number exists on that page.
- If WebFetch fails (403), use Browser Cloud `client.scrape({ url, format: 'text' })`.
- Trace to the PRIMARY source — never cite a blog citing McKinsey when McKinsey itself is reachable.
- Remove unverifiable stats.
- No stat overlap with previously optimized articles in the workspace.
- Every data claim names its source in the same paragraph: linked `<Anchor>` on first mention, plain text on subsequent mentions; each external URL is linked once per article.
- Web search snippets are not a verification source — WebFetch the actual page.

Run the Mandatory Verification Loop from CONTENT_AGENT.md: verify → fix → repeat until a full pass produces zero issues.

### Step 7b: Verify Code Examples on TestMu Cloud

If the article contains test automation code:
1. Extract each example from the generated file.
2. Run on TestMu AI cloud via `@testmuai/browser-cloud`.
3. If code fails, fix it before delivering.
4. Use agent-skills patterns at `.claude/skills/agent-skills/`.
5. Use `testmuai.com/selenium-playground/` or `ecommerce-playground.lambdatest.io/` as test URLs.
6. Skip pseudocode, config snippets, CLI commands.

### Step 7c: People-First Audit

Per CONTENT_AGENT.md "People-First Audit" — answer in writing, include in the user-facing summary:
1. Who, specifically, is the reader? (role + company size + decision they're making — not "QA professionals")
2. What will they DO differently after reading? (concrete action — not "be informed")
3. What original value does this article add to the SERP? (the "Our angle" column from Step 2 — must be executed in body)
4. Will the reader need to search again? (if yes, fix it)

Vague answers fail. Revise the article and re-audit until all four are concrete.

### Step 8: Final Content Review

Read the generated file line by line. Verify:
- "TestMu AI" hardcoded in all body text — no `{BrandName}` or `${BrandName}` in content
- Every sentence adds value
- No competitor names
- No em dashes
- No `target="_blank"` on internal links
- No `text-lambda-900` (use `text-blue-80`)
- TOC ids MUST match content div ids
- FAQ component array MUST match FAQ JSON-LD schema exactly
- All internal links have trailing slashes
- CTA/Note spacing correct (alternating, full H2 between each)
- Listicle count matches title (odd number)
- Product claims: 10,000+ real devices, 3,000+ browser/OS combinations (never swap the two)
- No "TestMu AI AI..." repetition in adjacent words
- Bare HTML tags wrapped in Text components
- `categoryName` from BlogList.json
- New blog registered in `components/Blog/BlogList.json`
- Footprint: archetype, opening hook, and disclosure variant each differ from the last 2 entries in `content-tracker.json`
- Tracker entry appended to `content-tracker.json` with the full fingerprint (JSON parses)
- Meta description 155-160 chars
- OG image generated via the meta-image-generator tool and saved to `website-assets/resources/images/meta/<slug>.webp`
- Every in-content image compressed to WebP under 100 KB

### Step 9: Present to User

Deliver with:
- Keyword research summary
- Niche-fit answer ("Why testmuai.com is a credible voice on this topic")
- Author choice + verification (slug, expertise match, bio, page status)
- Content structure overview
- Fact-check table
- People-First Audit answers (all 4)
- Note that the OG image was generated and lives in the `website-assets` repo, which must deploy to the CDN
- Note about first-hand-experience screenshots needed (where to upload, which `<Image>` references which file)
- Internal link map
- JSON snippet to append to the chosen author's `review[]` array in `LhAuthorList.json` (post-publish task)
- Confirmation that the article's entry was appended to `content-tracker.json`, plus its first `/content-report` checkpoint date (publish + 2 weeks)
- Reciprocal links: which 1-2 existing related articles were edited to link TO the new article (de-orphaning; their dateModified untouched)

## Non-Negotiables

The full ruleset lives in CONTENT_AGENT.md. These are the rules most often violated and worth keeping front-of-mind:

- **Brand name handling**: hardcode "TestMu AI" in body content. `${brandMetaName}` only in title/OG/schema headline. URL variables (`${baseUrl}`, `${resourcesHost}`) are still used; the registration CTA uses the internal `/register/` path.
- **No competitors**: the 40+ banned names are listed in CONTENT_AGENT.md. No links to competitor sites either.
- **CTA/Note layout**: counts are ranges (1-2 CTAs, 1-2 Notes including disclosure), chosen per the footprint check — never the same fixed template on every article. Never back-to-back; full H2 between any two; different CTA variants.
- **Footprint + tracker**: archetype/hook/disclosure variant differ from the last 2 articles; entry appended to `content-tracker.json` at delivery.
- **`<ul className="list-decimal">` for ordered lists, never `<ol>`.**
- **Listicle item counts are odd** (7, 9, 11, 13, 15). Title number must equal body count.
- **FAQ schema as literal objects, not `.map()`.**
- **Internal links**: trailing slash on every internal link, never `target="_blank"` on internals, `text-blue-80` not `text-lambda-900`.
- **Stats**: every stat names its source in the same paragraph; primary source preferred; no stat is reused across articles.
- **Author verification**: chosen author exists in `LhAuthorList.json`, has the topic in `expertise[]`, and `/learning-hub/author/<slug>/` returns 200.
- **First-hand experience artifact required**: ≥1 real screenshot, build URL, or console output.
- **`datePublished` and `dateModified`** set to today's date for new content.
- **OG image**: the agent GENERATES it with the meta-image-generator API and saves it to `website-assets/resources/images/meta/<slug>.webp`.
- **Categories** from `components/Blog/BlogList.json` — verify before using.
- **YMYL topics**: standards bodies only as sources, `dateReviewed` in schema, reviewer named in disclosure Note.
- **Video schema** required if a YouTube embed is present.
- **Product context**: read the matching `product-context/*.md` before pitching; at least ONE product pitch per article is grounded in its context file.
