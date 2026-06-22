# Content Performance Report (measurement loop)

You are running the post-publish measurement loop for testmuai.com blog/hub content. This closes the publish → rank → learn cycle defined in CONTENT_AGENT.md under "Sitewide Footprint & Measurement".

## Pre-flight

1. `content-tracker.json` exists at `c:/Website/Learninghub-blog/content-tracker.json`. If missing, STOP and tell the user (it is created by the first `/new-blog` run after 2026-06-11).
2. Ahrefs MCP tools are available (`mcp__ahrefs__site-explorer-organic-keywords`). GSC tools (`mcp__ahrefs__gsc-pages`, `mcp__ahrefs__gsc-keywords`) are optional extras - use them if they respond, skip silently if the project is not connected.

## Step 1: Determine which articles are due a checkpoint

Read `content-tracker.json`. An article is due when today is at or past `publishDate` + 14 days and it lacks a checkpoint for the current window. Windows: 2 weeks, 4 weeks, 8 weeks after publish. After the 8-week checkpoint, check quarterly.

## Step 2: Pull performance per due article

For each due article:

1. **Rankings** (always):
```
Tool: mcp__ahrefs__site-explorer-organic-keywords
Params:
  target: "testmuai.com<slug>"   (e.g. "testmuai.com/blog/agentic-search/")
  mode: "exact"
  country: "US"
  date: "<today YYYY-MM-DD>"
  select: "keyword,volume,best_position,sum_traffic"
  order_by: "volume:desc"
  limit: 20
```
2. **Search performance** (if GSC tools respond): impressions and clicks for the page via `mcp__ahrefs__gsc-pages`, and query-level data via `mcp__ahrefs__gsc-keywords`.

## Step 3: Assign a verdict

Based on `best_position` for the primary keyword (fall back to the best-ranking tracked keyword):

| Position | Verdict | Action |
|---|---|---|
| 1-10 | **HOLD** | Leave the page alone. Note the win. Do NOT touch dateModified. |
| 11-20 | **OPTIMIZE** | Queue `/optimize-blog` on the URL - these are the highest-ROI improvements. |
| 21-50 | **WATCH** | No edits yet; one more checkpoint before optimizing. |
| Not ranking at 8+ weeks | **INVESTIGATE** | Check indexing (site: search / GSC), check cannibalization (Ahrefs isubstring on the head term), and re-answer the niche-fit question honestly. Recommend merge/redirect if the page has no path to ranking. |

Two overlay flags (apply on top of the verdict):
- **TITLE/META REWRITE**: GSC shows position ≤10 but CTR under ~2% - the page ranks but the snippet doesn't earn the click. Recommend a title/meta rewrite (cosmetic edit; `dateModified` stays untouched per the integrity gate).
- **ALERT - DROP**: `bestPosition` fell more than 5 places vs the previous checkpoint. Lead the report with these; a cluster of drops across articles suggests a sitewide issue (algorithm update, footprint problem), not a per-page one.

## Step 4: Record and report

1. Append to each checked article's `checkpoints` array: `{"date": "YYYY-MM-DD", "window": "2w|4w|8w|quarterly", "bestPosition": N, "sumTraffic": N, "impressions": N, "clicks": N, "verdict": "HOLD|OPTIMIZE|WATCH|INVESTIGATE"}`. Omit fields you could not measure. Validate the JSON parses.
2. **Footprint audit**: if 10+ articles have been added since the last entry in `audits`, run the Footprint Audit checklist from CONTENT_AGENT.md (archetype/hook/disclosure/CTA/FAQ distributions over the last 10 entries) and append `{"date", "sample": N, "result": "pass|fail", "notes"}` to `audits`.
3. Present a report table to the user: slug | primary keyword | window | position (and movement vs last checkpoint) | traffic | verdict | recommended action. Lead with anything that changed verdict since last run.

## Rules

- This command is read-and-measure: do NOT edit articles, BlogList.json, or dateModified. The only file it writes is `content-tracker.json`.
- Ahrefs tool prefix is `mcp__ahrefs__`. CPC values are in USD cents.
- **Ahrefs backup**: if the ranking pull fails with a connection/unavailable error, fall back to the Semrush API via `node scripts/semrush.mjs url "https://www.testmuai.com<slug>" us 30` (exact-URL organic positions) per CONTENT_AGENT.md "Backup data source: Semrush API". Label the checkpoint's source as Semrush and note that its positions may differ slightly from Ahrefs, so compare like-for-like across checkpoints (don't read an Ahrefs→Semrush source switch as a real ranking move).
- Verdicts trigger recommendations, not automatic edits - the user decides which OPTIMIZE candidates to run `/optimize-blog` on.
