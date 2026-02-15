Current limitations and workarounds for GitHub Star Tracker.

---

## GitHub API Rate Limits

GitHub API has a rate limit of **5,000 requests per hour** for authenticated users.

### Basic Tracking

Normal star tracking is lightweight — one paginated call to list repos, each page returning 100 repos. Even with 500 repos, this uses ~5 API calls.

### Stargazer Tracking

When `track-stargazers: true`, each repository requires `ceil(stars / 100)` additional API calls to fetch the full stargazer list.

| Stars per Repo | API Calls per Repo |
|---|---|
| 100 | 1 |
| 500 | 5 |
| 1,000 | 10 |
| 10,000 | 100 |

**Mitigation:** If you have repos with thousands of stars, consider using `only-repos` to limit stargazer tracking to specific repos, or avoid enabling `track-stargazers` altogether.

---

## Chart Data Points

Charts display a maximum of **30 data points** (`CHART.maxDataPoints`). When history exceeds 30 snapshots, only the most recent 30 are charted.

- The full history is preserved in `stars-data.json` (up to `max-history` snapshots)
- Charts simply sample from the most recent data
- This keeps SVG files small and readable

---

## Comparison Chart Limit

The comparison chart supports a maximum of **10 repositories** (`CHART.maxComparison`). If `top-repos` is set higher than 10, only the top 10 appear in the comparison chart.

Individual per-repo charts are still generated for all repos in the `top-repos` count.

---

## Forecast Accuracy

Growth forecasts use two methods:

- **Linear regression** — best for steady, consistent growth
- **Weighted moving average** — better for recent trend changes

Both methods have inherent limitations:

- Minimum 3 snapshots required to generate forecasts
- Forecasts project 4 weeks ahead, which becomes less accurate over time
- Sudden viral growth or mass unstarring will not be predicted
- Forecasts are informational only, not guarantees

---

## Email Client Compatibility

### Chart Rendering

HTML email reports use static PNG images via QuickChart.io URLs. Some email clients block external images by default — users must click "Show images" to see charts.

### CSS Support

The HTML email uses inline CSS for maximum compatibility. However, some email clients have limited CSS support:

- Outlook (desktop) has reduced CSS support
- Some webmail clients strip certain styles
- The report text is always readable even without styles

### QuickChart.io Dependency

If QuickChart.io is unreachable, chart images appear as broken images. The rest of the report (text, tables) is unaffected.

---

## SVG Animations

The animated SVG charts committed to the data branch use CSS `@keyframes` animations. These work in:

- GitHub Markdown rendering (when viewing the data branch)
- Modern web browsers

They do **not** work in:

- Email clients (which is why HTML emails use QuickChart.io PNGs instead)
- Some older browsers
- Raw file viewers that don't execute CSS

---

## Git Worktree Behavior

The action uses Git worktrees to isolate the data branch from your main checkout. This means:

- The action never runs `git checkout` on your main branch
- The worktree is created at start and removed in a `finally` block
- If the action crashes mid-run, a stale worktree directory may remain — the next run will clean it up automatically

---

## First Run Behavior

On the first run:

- All repos show `delta: 0` (no previous data to compare)
- No charts are generated (need 2+ snapshots)
- No forecasts are generated (need 3+ snapshots)
- The data branch is created as an orphan branch
- No notification is sent (no change to report)

Charts and forecasts appear automatically on subsequent runs.

---

## Private Repository Badges

For private repositories, the star badge (`stars-badge.svg`) is committed to the data branch which inherits the repo's access restrictions. This means:

- Badge URLs will return a 404 for unauthorized users
- Embedding the badge in public READMEs won't work for private repos
- Use action outputs (`total-stars`) instead for external display

---

## Schedule Precision

GitHub Actions cron schedules are not guaranteed to run at the exact specified time. During periods of high load, runs may be delayed by minutes or even hours. This is a GitHub Actions limitation, not specific to this action.

For time-sensitive tracking, combine `schedule` with `workflow_dispatch` for manual runs.

---

## Next Steps

- **[Troubleshooting](Troubleshooting)** — Solutions for common issues
- **[Configuration](Configuration)** — Tuning settings for your use case
- **[Data Management](Data-Management)** — History rotation and storage
