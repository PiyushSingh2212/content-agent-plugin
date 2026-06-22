# 99minds Content Agent Plugin

This plugin provides three slash commands for managing blog content on **99minds.io/blog/**.

## Commands

| Command | Description |
|---|---|
| `/new-blog` | Create a new blog article — keyword research → outline → Astro Markdown file → fact-check |
| `/optimize-blog` | Optimize an existing article — audit → SE Ranking → SERP gaps → P1-P5 fixes → fact-check |
| `/content-report` | Post-publish measurement — pull SE Ranking data → assign verdict → update content-tracker.json |

## Master Rules File

`CONTENT_AGENT.md` at the project root is the source of truth for all content rules, brand guidelines, product facts, and quality standards. Both `/new-blog` and `/optimize-blog` read it in full before starting.

Key sections:
- **Niche-Fit Gate** — which topics 99minds is credible on
- **SE Ranking keyword research** — 6-step research pipeline using `mcp__claude_ai_SE_Ranking__DATA_*` tools
- **Internal linking** — 9 product pages + integration pages + blog posts
- **Brand rules** — hardcode "99minds", competitor ban list (Yotpo, Smile.io, Rise.ai, etc.)
- **Product Reference** — verified facts and results for all 9 products (do not make up numbers)
- **Astro Markdown format** — frontmatter schema, body structure, CTA format, FAQ conventions
- **Footprint rotation** — archetype/hook/CTA vary across articles via content-tracker.json

## Target Platform

- Blog: **99minds.io/blog/**
- File format: **Astro Markdown** (`src/content/blog/<slug>.md`)
- SEO tool: **SE Ranking MCP** (`mcp__claude_ai_SE_Ranking__DATA_*`)
- Audience: e-commerce merchants on Shopify, BigCommerce, WooCommerce; DTC brands; retail operators

## Prerequisites

- SE Ranking MCP server connected in Claude Code settings
- `content-tracker.json` at project root (auto-created on first `/new-blog` run)
