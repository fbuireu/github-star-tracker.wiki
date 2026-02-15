A detailed overview of current limitations, the technical reasons behind each one, and the design decisions that led to the chosen approach.

---

## 🔑 GitHub Token Scope

### Limitation

The default `GITHUB_TOKEN` provided by GitHub Actions is **not sufficient** for this action. A Personal Access Token (PAT) with `repo` or `public_repo` scope is required.

### Why

The `GITHUB_TOKEN` is scoped to the **current repository only**. GitHub Star Tracker needs to list **all repositories owned by the authenticated user** via `GET /user/repos`, which requires broader access. This is a GitHub API restriction — the automatic token simply cannot enumerate repos outside the triggering repository.

### Approach

The action requires the user to create a PAT and store it as a repository secret (`STAR_TRACKER_TOKEN`). Both classic tokens and fine-grained tokens are supported.

- Classic: `repo` (private + public) or `public_repo` (public only)
- Fine-grained: `Repository access → All repositories` with `Metadata: Read-only`

See **[Personal Access Token (PAT)](Personal-Access-Token-(PAT))** for a step-by-step setup guide.

---

## ⚡ Stargazer API Rate Limits

### Limitation

When `track-stargazers` is enabled, fetching stargazers is **API-intensive**. Each repository requires `ceil(stars / 100)` API calls. A repo with 1,500 stars needs 15 API calls just for stargazers. With many high-star repos, the authenticated rate limit of **5,000 requests/hour** can be approached or exceeded.

### Why

The GitHub Stargazers API (`GET /repos/{owner}/{repo}/stargazers`) paginates at 100 results per page. There is no endpoint to fetch only "recent" or "new" stargazers — the action must retrieve the full list and diff against the previously stored map to determine who's new.

Additionally, stargazers are fetched **sequentially per repo** (not in parallel) to be rate-limit friendly and avoid triggering GitHub's secondary abuse limits.

### Approach

- **Opt-in by default**: `track-stargazers` defaults to `false`. It is never activated unless explicitly requested, so existing users incur zero additional API cost.
- **Per-repo error tolerance**: If fetching stargazers fails for one repository (e.g., due to rate limiting), the action logs a warning and continues with the remaining repos instead of aborting the entire run.
- **Separate persistence**: Stargazer data is stored in `stargazers.json` (repo → login array), separate from `stars-data.json`. This keeps the diff lightweight — only login strings are compared, not full user objects.

### Mitigation tips

- Use `only-repos` to limit tracking to specific repos of interest.
- Combine with `min-stars` to avoid fetching stargazers for low-activity repos.
- Run the workflow weekly instead of daily to stay well within rate limits.

| Repository stars | API calls per repo | 10 repos | 50 repos |
|:-----------------|:-------------------|:---------|:---------|
| 100              | 1                  | 10       | 50       |
| 500              | 5                  | 50       | 250      |
| 1,000            | 10                 | 100      | 500      |
| 5,000            | 50                 | 500      | 2,500    |

---

## 🔮 Forecast Accuracy

### Limitation

Growth forecasts are **trend extrapolations**, not predictive models. They assume that recent growth patterns will continue unchanged. Sudden events — a viral Hacker News post, a project being archived, a major release — are not anticipated.

### Why

The action has access only to its own historical snapshots (star counts per run). It has no external signals (social media mentions, download counts, contributor activity) that could improve predictions. Adding external data sources would introduce API dependencies and configuration complexity disproportionate to the value.

### Approach

Two complementary methods are provided, each with different strengths:

**Linear Regression** fits a straight line through all historical data points using least squares. It is resilient to noise and captures long-term trends, but it reacts slowly to recent changes.

```
predicted(week) = slope * (n - 1 + week) + intercept
```

**Weighted Moving Average** computes deltas between consecutive snapshots and weights recent deltas higher. It is more responsive to recent acceleration or deceleration, but more sensitive to short-term noise.

```
predicted(week) = lastValue + avgWeightedDelta * week
```

Both methods clamp predictions to non-negative integers via `Math.max(0, Math.round(...))` to avoid nonsensical outputs (e.g., -3 stars).

Forecasts require a minimum of **3 snapshots** (`MIN_SNAPSHOTS = 3`) and project **4 weeks ahead** (`FORECAST_WEEKS = 4`). These thresholds are intentionally conservative — with fewer data points, any extrapolation would be unreliable.

### Interpretation guide

| Scenario | LR says | WMA says | Interpretation |
|:---------|:--------|:---------|:---------------|
| Steady growth | +10/week | +10/week | Consistent trend, both agree |
| Recent acceleration | +8/week | +15/week | WMA detects recent surge, LR is more conservative |
| Recent slowdown | +12/week | +5/week | WMA detects deceleration, LR still reflects historical average |
| Stagnation | +0/week | +0/week | No growth trend detected |

---

## 📊 Chart Rendering

### Limitation

Charts are **static PNG images** generated via [QuickChart.io](https://quickchart.io), an external service. There is no interactive zooming, panning, tooltips, or click-to-drill-down.

### Why

GitHub Markdown and HTML emails do not support JavaScript. This rules out client-side chart libraries (Chart.js, D3, Highcharts, etc.) in the report output. The two remaining options for chart rendering are:

1. **Server-side image generation** (QuickChart.io, chartimage.com, etc.)
2. **ASCII/text charts** (limited visual quality)

QuickChart was chosen because it uses the Chart.js configuration format (well-documented, flexible), requires no API key for basic usage, and produces high-quality images suitable for both Markdown and HTML email rendering.

### Approach

- Charts are encoded as **URL query parameters** (`GET /chart?c={config}`), avoiding the need for POST requests or authentication.
- The chart configuration is JSON-encoded and URL-encoded, with dimensions fixed at `800x400` pixels.
- Data points are capped at **30** (`CHART.maxDataPoints`) to keep URLs within browser and email client limits (~8KB URL).
- Comparison charts are limited to **10 repositories** (`CHART.maxComparison`) with a predefined color palette.
- Forecast charts use **dashed lines** (`borderDash: [8, 4]` for LR, `[4, 4]` for WMA) to visually distinguish projections from historical data.
- Milestone annotations (50, 100, 500, 1K, 5K, 10K stars) appear as horizontal dashed lines when milestones fall within the chart's visible range.

### Implications

- If QuickChart.io is down or unreachable, charts will appear as broken images. The report text content is unaffected.
- Some corporate networks or email security filters may block external image URLs. Charts won't render in those environments.
- Chart URLs are deterministic — the same data produces the same URL, enabling browser caching.

---

## 📧 Email Client Compatibility

### Limitation

HTML reports rely on **inline styles** for formatting. Some email clients strip or modify certain CSS properties, leading to visual differences. The `<details>` HTML element (used for collapsible sections) is **not supported** in email clients.

### Why

Email HTML rendering is notoriously inconsistent across clients. Outlook uses the Word rendering engine, Gmail strips `<style>` tags and class attributes, Apple Mail has its own quirks. The lowest common denominator for cross-client compatibility is inline CSS applied directly to each element.

### Approach

- **All styles are inline**: Every HTML element in the report carries its own `style` attribute. No external stylesheets, no `<style>` blocks, no CSS classes.
- **No `<details>` in HTML reports**: Collapsible sections (`<details>`/`<summary>`) are used in Markdown reports (for GitHub rendering) but excluded from HTML reports, since email clients do not support them. Per-repo stargazer lists and forecast tables are displayed flat in HTML.
- **System fonts**: The font stack uses `-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif` — safe system fonts that render consistently everywhere.
- **`max-width: 600px`**: The report container is capped at 600px, the standard width for email layouts.
- **No external CSS frameworks**: No Bootstrap, Tailwind, or similar. Every pixel of styling is self-contained in the HTML string.

### What may vary across clients

| Feature | Gmail | Outlook | Apple Mail |
|:--------|:------|:--------|:-----------|
| Inline styles | Supported | Mostly supported | Supported |
| External images (charts) | Blocked by default, click to load | Blocked by default | Loaded automatically |
| `border-radius` (avatar circles) | Supported | Ignored (renders square) | Supported |
| `flex` layout (stargazer rows) | Supported | Partially supported | Supported |

---

## 📅 Snapshot Granularity

### Limitation

Star data is captured **once per workflow run**. If the action runs daily, there is one data point per day. Intra-day changes (e.g., a repo gaining and then losing 5 stars within the same day) are invisible.

### Why

The action is designed to run as a GitHub Actions workflow, which is triggered by a cron schedule (typically daily or weekly) or manually. Each run produces exactly one snapshot containing the current star count for every tracked repository. There is no continuous monitoring or webhook-based approach.

### Approach

- **One snapshot per run**: The `trackStars` function reads the current state of all repos, compares against the last stored snapshot, and appends a new entry to the history.
- **History rotation**: Old snapshots are pruned via `maxHistory` (default: 52, i.e., ~1 year of weekly runs). This prevents unbounded growth of `stars-data.json`.
- **Timestamp precision**: Each snapshot is timestamped with `new Date().toISOString()`, providing millisecond precision for the moment the run occurred.

### Increasing granularity

If finer granularity is needed, increase the workflow schedule frequency:

```yaml
on:
  schedule:
    - cron: '0 */6 * * *'  # Every 6 hours
```

Keep in mind that more frequent runs consume more API calls and produce more snapshots. Adjust `max-history` accordingly to avoid storing excessive data.

---

## 🔒 Stargazer Data Privacy

### Limitation

When `track-stargazers` is enabled, **usernames and avatar URLs** of people who starred your repos are stored in `stargazers.json` on the data branch. This data is publicly visible if the repository is public.

### Why

To compute the diff between runs (who is new since last time), the action needs to persist the previous list of stargazer logins. The diff is login-based: `current_logins - previous_logins = new_stargazers`.

### Approach

- **Minimal data stored**: `stargazers.json` contains only `{ "owner/repo": ["login1", "login2"] }` — login names, no avatars, no dates. Full user details (avatar, profile URL, starred_at) are only shown in reports, not persisted.
- **Data branch isolation**: Stargazer data is stored on a separate `star-tracker-data` branch, not on `main`. This keeps the main branch clean.
- **Opt-in only**: `track-stargazers` defaults to `false`. Users must explicitly enable it.
- **All data is already public**: GitHub stargazer lists are publicly visible on any repository. The action stores the same information that's already accessible via the GitHub UI.

---

## 📚 Additional Resources

- **[Configuration](Configuration)** — All available options and settings
- **[API Reference](API-Reference)** — Complete inputs and outputs documentation
- **[Troubleshooting](Troubleshooting)** — Common issues and solutions
- **[Star Trend Charts](Star-Trend-Charts)** — Chart visualization setup
- **[Email Notifications](Email-Notifications)** — Email configuration guide
