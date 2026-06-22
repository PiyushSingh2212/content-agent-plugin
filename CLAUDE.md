# Content Agent Plugin

This plugin provides three slash commands for managing blog and learning hub content on testmuai.com.

## Commands

| Command | Description |
|---|---|
| `/new-blog` | Create a new blog or learning hub article (full pipeline: keyword research → outline → writing → fact-check → publish) |
| `/optimize-blog` | Optimize an existing article (audit → Ahrefs → SERP gaps → apply P1-P5 fixes → fact-check) |
| `/content-report` | Run the post-publish measurement loop (pull rankings + GSC data → assign verdict → update content-tracker.json) |

## Master Rules File

**CONTENT_AGENT.md** at the project root is the source of truth for all content rules, templates, brand guidelines, SEO standards, and quality checklists. Both `/new-blog` and `/optimize-blog` require reading it in full before starting.

When working in this project, be aware that CONTENT_AGENT.md contains:
- Brand rules (TestMu AI naming, competitor ban list)
- Component templates (Text, Anchor, LearningHubNote, LearningHubCta)
- SEO pipeline (Ahrefs keyword research, SERP analysis, internal linking)
- Quality standards (E-E-A-T, People-First Audit, fact-checking)
- Footprint management (archetype rotation, disclosure variants, content-tracker.json)

## Prerequisites

- Ahrefs MCP server connected (`mcp__ahrefs__*` tools)
- `@testmuai/browser-cloud` SDK installed
- `product-context/` folder with 11 product context files
- `content-tracker.json` at repo root (auto-created on first `/new-blog` run)
