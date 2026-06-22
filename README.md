# Content Agent Plugin for Claude Code

A Claude Code plugin providing an end-to-end content pipeline for testmuai.com blog and learning hub articles.

## What's included

| File | Purpose |
|---|---|
| `CONTENT_AGENT.md` | Master rules: brand guidelines, SEO pipeline, quality standards (~2500 lines) |
| `.claude/commands/new-blog.md` | `/new-blog` — create a new article from scratch |
| `.claude/commands/optimize-blog.md` | `/optimize-blog` — improve an existing article |
| `.claude/commands/content-report.md` | `/content-report` — post-publish ranking measurement |

## Installation

### Option A: Use as a project plugin (recommended)

Clone this repo into your content project's `.claude/` directory or alongside it, then point Claude Code at it:

```jsonc
// .claude/settings.json in your content project
{
  "plugins": [
    { "path": "../content-agent-plugin" }
  ]
}
```

Or copy the files directly into your project:
```
cp content-agent-plugin/CONTENT_AGENT.md        your-project/CONTENT_AGENT.md
cp content-agent-plugin/.claude/commands/*.md   your-project/.claude/commands/
```

### Option B: Install globally

Copy the commands to your global Claude Code commands directory:
```bash
cp .claude/commands/*.md ~/.claude/commands/
```

Note: global install means the commands won't auto-load `CONTENT_AGENT.md` from a project root — you'll need to ensure the file is accessible.

## Usage

Open the content project in Claude Code, then:

```
/new-blog AI testing tools
/new-blog Cypress vs Playwright comparison
/optimize-blog testmuai.com/blog/selenium-automation/
/content-report
```

## Prerequisites

Before using `/new-blog` or `/optimize-blog`:

1. **Ahrefs MCP** — Connect the Ahrefs MCP server in Claude Code settings
2. **Browser Cloud SDK** — `npm install @testmuai/browser-cloud` in the project root
3. **Product context files** — `product-context/` folder with 11 product MD files at the project root
4. **Agent skills** — Cloned into `.claude/skills/agent-skills/` (commands will clone automatically if missing)

## Commands reference

### `/new-blog <topic>`

Full pipeline:
1. Niche-fit gate (E-E-A-T credibility check)
2. Author verification against `LhAuthorList.json`
3. Ahrefs keyword research (overview, matching terms, related terms, cannibalization check, SERP analysis)
4. Internal linking strategy (5-8 links across 4 repos)
5. Keyword summary → wait for confirmation
6. Footprint check (archetype/hook/disclosure rotation via `content-tracker.json`)
7. Generate `index.js` file (skeleton → body → checklist)
8. Fact-check all claims against primary sources
9. Verify code examples on TestMu cloud
10. Register in `BlogList.json`, append to `content-tracker.json`

### `/optimize-blog <url>`

Full pipeline:
1. Read the full article
2. Section-by-section value audit
3. Anti-pattern flag pass (brand vars, em dashes, competitors, missing sources)
4. Technical SEO checklist
5. Ahrefs keyword research on the exact URL
6. SERP competitor analysis
7. Summary → wait for confirmation
8. Apply P1-P5 fixes (technical → CTAs → structure → quality → freshness)
9. Fact-check all claims
10. Log optimization to `content-tracker.json`

### `/content-report`

- Reads `content-tracker.json` for articles due a checkpoint (2w / 4w / 8w / quarterly)
- Pulls rankings via Ahrefs `site-explorer-organic-keywords` (mode: exact)
- Assigns verdict: HOLD / OPTIMIZE / WATCH / INVESTIGATE
- Appends checkpoint to `content-tracker.json`
- Runs footprint audit if 10+ new articles since last audit

## File structure

```
content-agent-plugin/
├── CLAUDE.md                          ← loaded automatically by Claude Code
├── CONTENT_AGENT.md                   ← master rules (read by commands at runtime)
├── README.md
└── .claude/
    └── commands/
        ├── new-blog.md                ← /new-blog command
        ├── optimize-blog.md           ← /optimize-blog command
        └── content-report.md          ← /content-report command
```
