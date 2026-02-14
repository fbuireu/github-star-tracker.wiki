Deep dive into the technical execution flow and architecture of GitHub Star Tracker.

---

## Execution Flow

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart TD
    trigger(["Workflow Trigger"])
    config["Parse configuration"]
    fetch["Query GitHub REST API(repositories endpoint)"]
    filter["Apply filter criteria"]
    init["Initialize orphan branch"]
    read["Deserialize previous  state snapshot"]
    compare["Compute delta metrics"]
    md["Markdown report"]
    json["JSON dataset"]
    svg["SVG badge"]
    html["HTML digest"]
    commit["Git commit & push (data branch)"]
    setout["Export action outputs"]
    email{"SMTP configured?"}
    send["Dispatch notification"]

    trigger --> config --> fetch --> filter
    filter --> init --> read --> compare
    compare --> md & json & svg & html
    md & json & svg & html --> commit --> setout --> email
    email -->|Yes| send

    style trigger fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style config fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style fetch fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style filter fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style init fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style read fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style compare fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style md fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style json fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style svg fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style html fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style commit fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    style setout fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    style email fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    style send fill:#fce4ec,stroke:#880e4f,stroke-width:2px
```

---

## Phase 1: Initialization & Configuration

### Entry Point

**File:** `src/index.ts` → `run()` function

The action starts execution in the `run()` function, which acts as the orchestrator for all subsequent operations.

```typescript
async function run(): Promise<void> {
  let dataDir: string | null = null;
  try {
    const token = core.getInput('github-token', { required: true });
    const octokit = github.getOctokit(token);
    const config = loadConfig();
    const t = getTranslations(config.locale);
    // ...
  } catch (error) {
    core.setFailed(error.message);
  } finally {
    if (dataDir) cleanup(dataDir);
  }
}
```

**Key operations:**

1. **PAT Extraction** — Retrieves the Personal Access Token from action inputs using `@actions/core`
2. **Octokit Instantiation** — Creates authenticated GitHub API client with the provided token
3. **Configuration Loading** — Calls `loadConfig()` to merge file-based and input-based configuration
4. **i18n Bootstrap** — Loads translation strings based on the configured locale

### Configuration Resolution

**File:** `src/config.ts` → `loadConfig()` function

Configuration follows a **layered precedence model**:

```
Action Inputs > Config File (YAML) > Built-in Defaults
```

**Step-by-step resolution:**

1. **File Discovery** — Attempts to load YAML from `config-path` input (default: `star-tracker.yml`)
2. **YAML Parsing** — Uses `js-yaml` to deserialize configuration file content
3. **Input Extraction** — Retrieves all action inputs via `@actions/core`
4. **Merge Strategy** — Action inputs override file config; missing values fall back to `DEFAULTS` constant
5. **Validation** — Ensures `visibility` is one of `['public', 'private', 'all']` and `locale` is valid

**Configuration Schema:**

| Property | Type | Purpose | Default |
|----------|------|---------|---------|
| `visibility` | `'public' \| 'private' \| 'all'` | GitHub API visibility filter | `'all'` |
| `includeArchived` | `boolean` | Include archived repositories | `false` |
| `includeForks` | `boolean` | Include forked repositories | `false` |
| `excludeRepos` | `string[]` | Blacklist of repository names | `[]` |
| `onlyRepos` | `string[]` | Whitelist (overrides all filters) | `[]` |
| `minStars` | `number` | Minimum star threshold | `0` |
| `dataBranch` | `string` | Git branch for data storage | `'star-tracker-data'` |
| `maxHistory` | `number` | Snapshot retention limit | `52` |
| `includeCharts` | `boolean` | Generate trend charts | `true` |
| `locale` | `'en' \| 'es' \| 'ca' \| 'it'` | Localization language | `'en'` |

---

## Phase 2: Data Fetching

### Repository Enumeration

**File:** `src/tracking/repos.ts` → `fetchRepos()` function

Queries the **GitHub REST API v3** to enumerate all repositories accessible by the authenticated user.

**Technical Implementation:**

```typescript
export async function fetchRepos({ octokit, config }): Promise<GitHubRepo[]> {
  const repos: GitHubRepo[] = [];
  let page = 1;

  const params = { 
    per_page: 100, 
    sort: 'full_name',
    visibility: config.visibility === 'all' ? 'all' : config.visibility 
  };

  while (true) {
    const { data } = await octokit.rest.repos.listForAuthenticatedUser({ ...params, page });
    if (data.length === 0) break;
    repos.push(...data);
    if (data.length < 100) break;
    page++;
  }

  return repos;
}
```

**API Details:**

- **Endpoint:** `GET /user/repos`
- **Pagination:** Manual iteration with 100 repos/page (GitHub API maximum)
- **Authentication:** Bearer token via Personal Access Token
- **Required Scope:** `repo` (private repos) or `public_repo` (public only)
- **Rate Limits:** 5000 requests/hour for authenticated users

**Error Scenarios:**

- `401 Unauthorized` — Invalid or expired PAT
- `403 Forbidden` — Insufficient token scopes
- `Network timeouts` — Propagated with descriptive error message including HTTP status

### Repository Filtering

**File:** `src/tracking/repos.ts` → `filterRepos()` function

Applies client-side filtering to the fetched repository list based on configuration criteria.

**Filter Pipeline:**

1. **Whitelist Check** (`onlyRepos`) — If defined, **short-circuits all other filters** and returns only matching repos
2. **Archived Filter** — Removes repos where `archived === true` (unless `includeArchived` is enabled)
3. **Fork Filter** — Removes repos where `fork === true` (unless `includeForks` is enabled)
4. **Blacklist Filter** (`excludeRepos`) — Removes repos by exact name match
5. **Star Threshold** (`minStars`) — Removes repos where `stargazers_count < minStars`

**Performance Characteristics:**

- Time Complexity: O(n) where n = total repositories fetched
- Memory: Single-pass filtering with no additional allocations
- Logging: Each filter logs reduction count via `@actions/core.info()`

### Data Transformation

**File:** `src/tracking/repos.ts` → `mapRepos()` function

Transforms GitHub API response objects into normalized internal `RepoInfo` schema.

**Schema Mapping:**

```typescript
GitHubRepo (API) → RepoInfo (Internal)
{
  name: string                → name
  full_name: string           → fullName
  owner: { login: string }    → owner
  private: boolean            → private
  archived: boolean           → archived
  fork: boolean               → fork
  stargazers_count: number    → stars
}
```

**Rationale:** Decouples internal logic from GitHub API schema, allowing flexibility if API contract changes.

---

## Phase 3: Git Worktree Management

### Orphan Branch Initialization

**File:** `src/data/data-branch.ts` → `initializeDataBranch()` function

Creates or accesses a **Git worktree** for the data branch, isolating data persistence from source code.

**Why Orphan Branches?**

- **Zero Coupling** — Data branch shares no commit history with `main`
- **Clean Separation** — Source code and tracking data never intermix
- **Independent Evolution** — Data branch can be force-pushed without affecting source history
- **Reduced Clutter** — Prevents data commits from polluting main branch commit log

**Technical Workflow:**

```typescript
export function initializeDataBranch(dataBranch: string): string {
  // 1. Configure Git identity for commits
  execute('git config user.name "github-actions[bot]"');
  execute('git config user.email "github-actions[bot]@users.noreply.github.com"');

  // 2. Check if data branch exists remotely
  let branchExists = false;
  try {
    execute(`git ls-remote --exit-code --heads origin ${dataBranch}`);
    branchExists = true;
  } catch { /* branch doesn't exist */ }

  // 3. Remove stale worktree if present
  if (fs.existsSync(DATA_DIR)) {
    execute(`git worktree remove ${DATA_DIR} --force`);
  }

  // 4. Create worktree
  if (branchExists) {
    execute(`git fetch origin ${dataBranch}`);
    execute(`git worktree add ${DATA_DIR} origin/${dataBranch}`);
  } else {
    // First run: create orphan branch
    execute(`git worktree add --detach ${DATA_DIR}`);
    execute(`git checkout --orphan ${dataBranch}`, { cwd: DATA_DIR });
    execute('git rm -rf . || true', { cwd: DATA_DIR });
    execute('git commit --allow-empty -m "Initialize star tracker data"', { cwd: DATA_DIR });
  }

  return DATA_DIR; // ".star-tracker-data"
}
```

**Git Worktree Mechanics:**

- **Primary Worktree** — The action runs in the main repo checkout (`GITHUB_WORKSPACE`)
- **Secondary Worktree** — Created at `.star-tracker-data/` pointing to the data branch
- **Isolation** — Both worktrees share the same `.git` directory but have independent working trees
- **Concurrency** — Allows simultaneous operations on different branches without checkout conflicts

### State Deserialization

**File:** `src/data/data-branch.ts` → `readHistory()` function

Reads the persisted snapshot history from JSON storage.

```typescript
export function readHistory(dataDir: string): History {
  const filePath = path.join(dataDir, 'stars-data.json');
  if (!fs.existsSync(filePath)) {
    return { snapshots: [] }; // First run
  }
  const content = fs.readFileSync(filePath, 'utf8');
  return JSON.parse(content) as History;
}
```

**JSON Schema (`stars-data.json`):**

```json
{
  "snapshots": [
    {
      "timestamp": "2026-02-14T10:30:00.000Z",
      "totalStars": 1523,
      "repos": [
        {
          "fullName": "user/repo",
          "name": "repo",
          "owner": "user",
          "stars": 42
        }
      ]
    }
  ]
}
```

**Snapshot Retention:**

- Only the **last snapshot** is used for comparison
- History is **pruned** to `maxHistory` entries after each run (default: 52 weeks)
- Older snapshots are retained for **trend visualization** in charts

---

## Phase 4: State Comparison

### Delta Computation

**File:** `src/tracking/stars.ts` → `compareStars()` function

Performs a **diff** between current and previous repository states to detect changes.

**Algorithm:**

1. **Index Previous State** — Build hash map `prevMap: { [fullName]: stars }` from previous snapshot
2. **Index Current State** — Build hash map `currentMap: { [fullName]: true }` for existence checks
3. **Compute Deltas for Current Repos**:
   ```typescript
   for (const repo of currentRepos) {
     const previous = prevMap[repo.fullName] ?? null;
     const delta = previous === null ? 0 : repo.stars - previous;
     repoResults.push({ ...repo, previous, delta, isNew: previous === null });
   }
   ```
4. **Detect Removed Repos**:
   ```typescript
   for (const prevRepo of previousSnapshot.repos) {
     if (!currentMap[prevRepo.fullName]) {
       repoResults.push({
         ...prevRepo,
         current: 0,
         delta: -prevRepo.stars,
         isRemoved: true
       });
     }
   }
   ```

**Summary Aggregation:**

```typescript
const summary: Summary = {
  totalStars: sum(activeRepos.map(r => r.current)),
  totalPrevious: previousSnapshot?.totalStars ?? 0,
  totalDelta: totalStars - totalPrevious,
  newStars: sum(repos.filter(r => r.delta > 0).map(r => r.delta)),
  lostStars: sum(repos.filter(r => r.delta < 0).map(r => abs(r.delta))),
  changed: repoResults.some(r => r.delta !== 0 || r.isNew || r.isRemoved)
};
```

**Edge Cases Handled:**

- **First Run** — `previousSnapshot === null`, all repos marked with `delta: 0` and `isNew: false`
- **Repository Renamed** — Appears as removed (old name) + new (new name)
- **Repository Deleted** — Marked with `isRemoved: true`, `current: 0`
- **No Changes** — `summary.changed === false`, can skip email notification

---

## Phase 5: Report Generation

### Markdown Report

**File:** `src/reporting/report.ts` → `generateMarkdownReport()` function

Produces a **GitHub Flavored Markdown** report with tables and optional charts.

**Structure:**

1. **Header** — Title with total star count and delta
2. **Summary Table** — Localized stats (total, gained, lost, trend)
3. **Repository Table** — Sortable columns: name, current stars, delta, change percentage
4. **Trend Chart** — Base64-encoded Chart.js image (if `includeCharts: true`)
5. **Footer** — Timestamp and attribution

**Technical Details:**

- **Sorting:** Repositories sorted by absolute delta (descending)
- **Formatting:** Numbers localized per `locale` (e.g., `1,523` for en, `1.523` for es)
- **Emoji Indicators:** 📈 for gains, 📉 for losses, ⭐ for new repos, 🗑️ for removed
- **Output:** Committed as `README.md` in data branch

### HTML Report

**File:** `src/reporting/report.ts` → `generateHtmlReport()` function

Generates **self-contained HTML** optimized for email delivery.

**Features:**

- **Inline CSS** — No external stylesheets (email client compatibility)
- **Responsive Tables** — Mobile-friendly styling
- **Interactive Charts** — Chart.js embedded with `<script>` tag
- **Semantic HTML** — Proper `<table>`, `<thead>`, `<tbody>` structure
- **Accessibility** — ARIA labels and table captions

**Output Destinations:**

- **Action Output:** Set via `core.setOutput('report-html', htmlReport)`
- **Email Body:** Used as HTML payload in SMTP delivery

### SVG Badge

**File:** `src/reporting/badge.ts` → `generateBadge()` function

Creates a **Shields.io-compatible SVG badge** displaying total star count.

**Badge Structure:**

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="100" height="20">
  <rect fill="#555" width="55" height="20"/>
  <text x="27" y="15" fill="#fff">Stars</text>
  <rect fill="#4c1" x="55" width="45" height="20"/>
  <text x="77" y="15" fill="#fff">1.5k</text>
</svg>
```

**Features:**

- **Number Formatting:** Abbreviated (1.5k, 42k, 1.2M)
- **Localized Label:** "Stars" translated per `locale`
- **Static Asset:** Committed as `stars-badge.svg` in data branch
- **Usage:** Can be embedded in README: `![Stars](https://raw.githubusercontent.com/user/repo/star-tracker-data/stars-badge.svg)`

---

## Phase 6: Persistence & Commit

### History Serialization

**File:** `src/data/data-branch.ts` → `writeHistory()` function

Appends the new snapshot to the history and prunes old entries.

```typescript
export function writeHistory({ dataDir, history, maxHistory }): void {
  const snapshot = createSnapshot({ currentRepos, summary });
  history.snapshots.push(snapshot);

  // Prune history to last N snapshots
  if (history.snapshots.length > maxHistory) {
    history.snapshots = history.snapshots.slice(-maxHistory);
  }

  const filePath = path.join(dataDir, 'stars-data.json');
  fs.writeFileSync(filePath, JSON.stringify(history, null, 2));
}
```

**Pruning Strategy:**

- **Retention Window:** Keeps last `maxHistory` snapshots (default: 52)
- **Sliding Window:** Oldest snapshots evicted automatically
- **Manual Override:** Users can set `max-history: 0` for unlimited retention

### Git Commit

**File:** `src/data/data-branch.ts` → `commitAndPush()` function

Stages, commits, and pushes all changes to the data branch.

```typescript
export function commitAndPush({ dataDir, dataBranch, message }): boolean {
  const cwd = path.resolve(dataDir);

  execute('git add -A', { cwd });

  // Check if there are staged changes
  try {
    execute('git diff --cached --quiet', { cwd });
    core.info('No data changes to commit');
    return false; // No changes
  } catch { /* Changes exist, proceed */ }

  execute(`git commit -m "${message}"`, { cwd });
  execute(`git push origin HEAD:${dataBranch}`, { cwd });
  core.info(`Data committed and pushed to ${dataBranch}`);
  return true;
}
```

**Commit Message Format:**

```
Update star data — 1,523 total (+15)
```

**Idempotency:**

- If no files changed, `git diff --cached --quiet` succeeds (exit code 0)
- No commit is created, preventing empty commits
- Returns `false` to skip email notification (if configured)

---

## Phase 7: Output & Notifications

### Action Outputs

**File:** `src/index.ts`

All computed data is exported as **GitHub Actions outputs** for downstream steps.

```typescript
core.setOutput('report', markdownReport);
core.setOutput('report-html', htmlReport);
core.setOutput('total-stars', String(summary.totalStars));
core.setOutput('stars-changed', String(summary.changed));
core.setOutput('new-stars', String(summary.newStars));
core.setOutput('lost-stars', String(summary.lostStars));
```

**Usage in Workflows:**

```yaml
- uses: fbuireu/github-star-tracker@v1
  id: tracker
  with:
    github-token: ${{ secrets.STAR_TRACKER_TOKEN }}

- name: Comment on PR
  if: steps.tracker.outputs.stars-changed == 'true'
  run: |
    echo "New stars: ${{ steps.tracker.outputs.new-stars }}"
```

### Email Notifications

**File:** `src/reporting/email.ts` → `sendEmail()` function

Sends HTML report via **SMTP** using `nodemailer`.

**Configuration:**

```typescript
const emailConfig = {
  host: core.getInput('smtp-host'),
  port: Number.parseInt(core.getInput('smtp-port')),
  secure: false, // STARTTLS on port 587
  auth: {
    user: core.getInput('smtp-username'),
    pass: core.getInput('smtp-password')
  }
};
```

**Delivery Logic:**

1. **Check SMTP Config** — Only sends if `smtp-host` is provided
2. **Change Detection** — By default, skips email if `summary.changed === false`
3. **Force Send** — Can override with `send-on-no-changes: true`
4. **Error Handling** — Logs warnings on failure but **does not fail the action**

**Email Template:**

- **Subject:** `GitHub Stars Update: 1,523 (+15)`
- **From:** Configurable via `email-from` input
- **To:** Single recipient via `email-to` input
- **Body:** Full HTML report with inline styles

---

## Error Handling & Cleanup

### Exception Handling

**File:** `src/index.ts` → `run()` function

All errors are caught at the top level and reported via `@actions/core`.

```typescript
async function run(): Promise<void> {
  let dataDir: string | null = null;
  try {
    // All action logic
  } catch (error) {
    const err = error as Error;
    core.setFailed(`Action failed: ${err.message}`);
  } finally {
    if (dataDir) cleanup(dataDir);
  }
}
```

**Failure Modes:**

- **API Errors** — Caught in `fetchRepos()`, re-thrown with descriptive context
- **Git Errors** — Caught in `execute()`, augmented with command and stderr
- **File I/O Errors** — Propagated from `fs` operations
- **Email Errors** — Logged as warnings via `core.warning()`, do not fail action

### Worktree Cleanup

**File:** `src/data/data-branch.ts` → `cleanup()` function

Ensures the temporary worktree is removed regardless of success or failure.

```typescript
export function cleanup(dataDir: string): void {
  try {
    execute(`git worktree remove ${dataDir} --force`);
  } catch {
    core.debug(`Worktree cleanup for "${dataDir}" failed, may already be removed`);
  }
}
```

**Guarantees:**

- Always executed via `finally` block
- Uses `--force` flag to remove even with uncommitted changes
- Failure is non-fatal (logged as debug, not error)

---

## Performance Characteristics

| Metric | Value | Notes |
|--------|-------|-------|
| **API Calls** | `⌈repos / 100⌉` | Pagination with 100 repos/page |
| **Network I/O** | ~50KB/100 repos | JSON response size |
| **Disk I/O** | 3 writes | `stars-data.json`, `README.md`, `stars-badge.svg` |
| **Git Operations** | 5 commands | fetch, worktree, commit, push, cleanup |
| **Memory Usage** | <50MB | Action runtime overhead |
| **Execution Time** | 30-60s | Depends on repo count and API latency |

---

