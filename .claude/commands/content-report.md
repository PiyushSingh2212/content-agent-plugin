# Content Performance Report

You are running the post-publish measurement loop for 99minds.io/blog/ content. This closes the publish → rank → learn cycle defined in CONTENT_AGENT.md under "Sitewide Footprint & Measurement."

## Pre-flight

1. `content-tracker.json` exists at the project root. If missing, STOP and tell the user.
2. SE Ranking MCP tools are available (`mcp__claude_ai_SE_Ranking__DATA_*`). Use ToolSearch to load schemas before calling.

## Step 1: Determine Which Articles Are Due a Checkpoint

Read `content-tracker.json`. An article is due when today is at or past `publishDate` + 14 days AND it lacks a checkpoint for the current window.

Windows: **2 weeks, 4 weeks, 8 weeks** after publish. After 8 weeks, check quarterly.

## Step 2: Pull Performance Per Due Article

For each due article:

**Rankings (always):**
```
Tool: mcp__claude_ai_SE_Ranking__DATA_getDomainKeywords
Params: domain = "99minds.io", filter to exact URL slug
Purpose: What keywords is this URL ranking for, at what positions?
```

Also pull:
```
Tool: mcp__claude_ai_SE_Ranking__DATA_getUrlOverviewWorldwide  (if available)
Purpose: Traffic estimate, visibility score for the URL
```

If SE Ranking tools fail with a connection error, note it in the checkpoint and retry on next run. Do NOT assign a verdict based on a failed pull.

## Step 3: Assign a Verdict

Based on the best position for the primary keyword (fall back to the best-ranking tracked keyword):

| Position | Verdict | Action |
|---|---|---|
| 1-10 | **HOLD** | Leave the page alone. Note the win. Do NOT touch `updatedDate`. |
| 11-20 | **OPTIMIZE** | Queue `/optimize-blog` on this URL — highest ROI window. |
| 21-50 | **WATCH** | No edits yet; one more checkpoint before optimizing. |
| Not ranking at 8+ weeks | **INVESTIGATE** | Check indexing, cannibalization (SE Ranking domain check on head term), and re-answer the niche-fit question honestly. Recommend merge/redirect if the page has no path to ranking. |

**Two overlay flags:**
- **TITLE/META REWRITE**: SE Ranking shows position ≤10 but CTR is low — the page ranks but the snippet isn't earning clicks. Recommend a title/meta rewrite (cosmetic; `updatedDate` stays unchanged).
- **ALERT — DROP**: Best position fell more than 5 places vs the previous checkpoint. Lead the report with these. A cluster of drops across articles suggests a sitewide issue (algorithm update, footprint problem), not a per-page issue.

## Step 4: Record and Report

**Write to content-tracker.json:**

Append to each checked article's `checkpoints` array:
```json
{
  "date": "YYYY-MM-DD",
  "window": "2w|4w|8w|quarterly",
  "bestPosition": N,
  "primaryKeywordPosition": N,
  "estimatedTraffic": N,
  "verdict": "HOLD|OPTIMIZE|WATCH|INVESTIGATE",
  "notes": ""
}
```
Omit fields you couldn't measure. Validate the JSON parses.

**Footprint audit** — if 10+ articles have been added since the last entry in `audits`, run the footprint audit:
- Sample the 10 most recent tracker entries
- Check: no archetype is >50% of the sample; no opening hook type is >50%; CTA placements vary; FAQ counts vary
- If any dimension fails, note it — the next batch of articles must break the pattern
- Append to `audits`: `{ "date": "YYYY-MM-DD", "sample": 10, "result": "pass|fail", "notes": "..." }`

**Present report table to user:**

| Slug | Primary Keyword | Window | Position | Movement | Traffic | Verdict | Recommended Action |
|---|---|---|---|---|---|---|---|

Lead with ALERT-DROP items. Follow with OPTIMIZE candidates (highest-traffic first). End with HOLDs and WATCHes.

## Rules

- This command is **read-and-measure only**: do NOT edit articles, frontmatter, or `updatedDate`
- The only file this command writes is `content-tracker.json`
- SE Ranking tool prefix: `mcp__claude_ai_SE_Ranking__DATA_*`
- Verdicts trigger **recommendations**, not automatic edits — the user decides which OPTIMIZE candidates to run `/optimize-blog` on
- Do not compare positions across runs that used different data sources if a tool was unavailable
