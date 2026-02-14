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
    config["Parse configuration<br/><code>config/loader.ts</code>"]
    fetch["Query GitHub REST API<br/><code>infrastructure/github/client.ts</code>"]
    filter["Apply filter criteria<br/><code>infrastructure/github/filters.ts</code>"]
    init["Initialize orphan branch<br/><code>infrastructure/git/worktree.ts</code>"]
    read["Deserialize previous state<br/><code>infrastructure/persistence/storage.ts</code>"]
    compare["Compute delta metrics<br/><code>domain/comparison.ts</code>"]
    snapshot["Create immutable snapshot<br/><code>domain/snapshot.ts</code>"]
    md["Markdown report<br/><code>reporting/markdown.ts</code>"]
    json["JSON dataset<br/><code>infrastructure/persistence/storage.ts</code>"]
    svg["SVG badge<br/><code>reporting/badge.ts</code>"]
    html["HTML digest<br/><code>reporting/html.ts</code>"]
    commit["Git commit & push<br/><code>infrastructure/persistence/storage.ts</code>"]
    setout["Export action outputs<br/><code>application/tracker.ts</code>"]
    email{"SMTP configured?<br/><code>notification/email.ts</code>"}
    send["Dispatch notification"]

    trigger --> config --> fetch --> filter
    filter --> init --> read --> compare
    compare --> snapshot
    snapshot --> md & json & svg & html
    md & json & svg & html --> commit --> setout --> email
    email -->|Yes| send

    style trigger fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style config fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style fetch fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style filter fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style init fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style read fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style compare fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style snapshot fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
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

## Phase 1: Bootstrap & Configuration

### Entry Point

**File:** `src/index.ts`

The action's entry point is a thin two-line bootstrap that delegates immediately to the application orchestrator:

```typescript
import { trackStars } from './application/tracker';

trackStars();
```

This separation ensures `index.ts` has zero logic — it exists only to satisfy the `action.yml` `main` entry and hand off to the orchestrator.

### Orchestrator

**File:** `src/application/tracker.ts` → `trackStars()` function

The orchestrator coordinates all bounded contexts in a single try/catch/finally flow:

```typescript
export async function trackStars(): Promise<void> {
  let dataDir: string | null = null;
  try {
    const token = core.getInput('github-token', { required: true });
    const octokit = github.getOctokit(token);
    const config = loadConfig();
    // ... fetch, compare, generate, persist, notify
  } catch (error) {
    core.setFailed(`Star Tracker failed: ${err.message}`);
  } finally {
    if (dataDir) cleanup(dataDir);
  }
}
```

**Key operations:**

1. **PAT Extraction** — Retrieves the Personal Access Token from action inputs via `@actions/core`
2. **Octokit Instantiation** — Creates authenticated GitHub API client with the provided token
3. **Configuration Loading** — Calls `loadConfig()` from the config bounded context
4. **i18n Bootstrap** — Loads translation strings based on the configured locale

### Configuration Resolution

**File:** `src/config/loader.ts` → `loadConfig()` function

Configuration follows a **layered precedence model**:

```
Action Inputs > Config File (YAML) > Built-in Defaults
```

**Step-by-step resolution:**

1. **File Discovery** — `loadConfigFile()` attempts to load YAML from `config-path` input (default: `star-tracker.yml`)
2. **YAML Parsing** — Uses `js-yaml` to deserialize configuration file content
3. **Input Extraction** — Retrieves all action inputs via `@actions/core`
4. **Pure Parsing** — `parsers.ts` provides `parseList()`, `parseBool()`, `parseNumber()` for type-safe conversion
5. **Merge Strategy** — Action inputs override file config; missing values fall back to `DEFAULTS` constant from `defaults.ts`
6. **Validation** — Ensures `visibility` is one of `VALID_VISIBILITIES` and `locale` passes `isValidLocale()`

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
| `sendOnNoChanges` | `boolean` | Send email even when no stars changed | `false` |

**Config Module Structure:**

```
config/
├── types.ts     # Config interface, Visibility type
├── defaults.ts  # DEFAULTS constant, VALID_VISIBILITIES array
├── parsers.ts   # Pure parsing functions (no I/O)
└── loader.ts    # loadConfigFile() + loadConfig() (reads inputs + file)
```

---

## Phase 2: Data Fetching

### Repository Enumeration

**File:** `src/infrastructure/github/client.ts` → `fetchRepos()` function

Queries the **GitHub REST API v3** to enumerate all repositories accessible by the authenticated user.

**Technical Implementation:**

```typescript
const REPOS_PER_PAGE = 100;

export async function fetchRepos({ octokit, config }: FetchReposParams): Promise<GitHubRepo[]> {
  const repos: GitHubRepo[] = [];
  let page = 1;

  const params: Record<string, unknown> = { per_page: REPOS_PER_PAGE, sort: 'full_name' };
  params.visibility =
    config.visibility === 'public' || config.visibility === 'private'
      ? config.visibility
      : 'all';

  while (true) {
    const { data } = await octokit.rest.repos.listForAuthenticatedUser({ ...params, page });
    if (data.length === 0) break;
    repos.push(...(data as unknown as GitHubRepo[]));
    if (data.length < REPOS_PER_PAGE) break;
    page++;
  }

  return repos;
}
```

**API Details:**

- **Endpoint:** `GET /user/repos`
- **Pagination:** Manual iteration with `REPOS_PER_PAGE = 100` (GitHub API maximum)
- **Authentication:** Bearer token via Personal Access Token
- **Required Scope:** `repo` (private repos) or `public_repo` (public only)
- **Rate Limits:** 5000 requests/hour for authenticated users

**Error Scenarios:**

- `401 Unauthorized` — Invalid or expired PAT
- `403 Forbidden` — Insufficient token scopes
- `Network timeouts` — Propagated with descriptive error message including HTTP status

### Anti-Corruption Layer

**File:** `src/infrastructure/github/types.ts`

Defines the boundary between the GitHub API's schema and the domain's internal types:

```typescript
export type Octokit = InstanceType<typeof GitHub>;

export interface GitHubRepo {
  name: string;
  full_name: string;
  owner: { login: string };
  private: boolean;
  archived: boolean;
  fork: boolean;
  stargazers_count: number;
}
```

**Rationale:** Decouples internal logic from GitHub API schema. If GitHub changes their response format, only `types.ts` and `filters.ts` need updating — domain types remain stable.

### Repository Filtering

**File:** `src/infrastructure/github/filters.ts` → `filterRepos()` function

Applies client-side filtering to the fetched repository list based on configuration criteria.

**Filter Pipeline:**

1. **Whitelist Check** (`onlyRepos`) — If defined, **short-circuits all other filters** and returns only matching repos
2. **Archived Filter** — Removes repos where `archived === true` (unless `includeArchived` is enabled)
3. **Fork Filter** — Removes repos where `fork === true` (unless `includeForks` is enabled)
4. **Blacklist Filter** (`excludeRepos`) — Removes repos by exact name match
5. **Star Threshold** (`minStars`) — Removes repos where `stargazers_count < minStars`

### Data Transformation

**File:** `src/infrastructure/github/filters.ts` → `mapRepos()` function

Transforms GitHub API response objects into normalized internal `RepoInfo` schema:

```typescript
GitHubRepo (API)              →  RepoInfo (Domain)
{                             →  {
  name: string                →    name: string
  full_name: string           →    fullName: string
  owner: { login: string }    →    owner: string
  private: boolean            →    private: boolean
  archived: boolean           →    archived: boolean
  fork: boolean               →    fork: boolean
  stargazers_count: number    →    stars: number
}                             →  }
```

### Composed Pipeline

**File:** `src/infrastructure/github/filters.ts` → `getRepos()` function

The `getRepos()` function composes the full pipeline: fetch → filter → map.

```typescript
export async function getRepos({ octokit, config }: GetReposParams): Promise<RepoInfo[]> {
  const allRepos = await fetchRepos({ octokit, config });
  const filtered = filterRepos({ repos: allRepos, config });
  return mapRepos(filtered);
}
```

---

## Phase 3: Git Worktree Management

### Orphan Branch Initialization

**File:** `src/infrastructure/git/worktree.ts` → `initializeDataBranch()` function

Creates or accesses a **Git worktree** for the data branch, isolating data persistence from source code.

**Dynamic Directory Derivation:**

The worktree directory is derived from the configurable `dataBranch` parameter:

```typescript
export function initializeDataBranch(dataBranch: string): string {
  const dataDir = `.${dataBranch}`;
  // ...
  return dataDir;
}
```

This ensures the directory adapts when users customize `data-branch` (e.g., `data-branch: my-stars` → `.my-stars/`).

**Technical Workflow:**

```typescript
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
if (fs.existsSync(dataDir)) {
  execute(`git worktree remove ${dataDir} --force`);
}

// 4. Create worktree
if (branchExists) {
  execute(`git fetch origin ${dataBranch}`);
  execute(`git worktree add ${dataDir} origin/${dataBranch}`);
} else {
  // First run: create orphan branch
  execute(`git worktree add --detach ${dataDir}`);
  execute(`git checkout --orphan ${dataBranch}`, { cwd: path.resolve(dataDir) });
  execute('git rm -rf . || true', { cwd: path.resolve(dataDir) });
  execute('git commit --allow-empty -m "Initialize star tracker data"', {
    cwd: path.resolve(dataDir),
  });
}

return dataDir;
```

**Git Worktree Mechanics:**

- **Primary Worktree** — The action runs in the main repo checkout (`GITHUB_WORKSPACE`)
- **Secondary Worktree** — Created at `.${dataBranch}/` pointing to the data branch
- **Isolation** — Both worktrees share the same `.git` directory but have independent working trees
- **Concurrency** — Allows simultaneous operations on different branches without checkout conflicts

### Shell Command Execution

**File:** `src/infrastructure/git/commands.ts` → `execute()` function

A thin wrapper around `execSync` that provides consistent error formatting:

```typescript
export function execute(cmd: string, options: Record<string, unknown> = {}): string {
  try {
    return execSync(cmd, {
      encoding: 'utf8',
      stdio: ['pipe', 'pipe', 'pipe'],
      ...options,
    }).trim();
  } catch (error: unknown) {
    const err = error as { stderr?: string; message?: string };
    const detail = err.stderr?.trim() || err.message || 'Unknown error';
    throw new Error(`Git command failed: "${cmd}"\n${detail}`);
  }
}
```

### State Deserialization

**File:** `src/infrastructure/persistence/storage.ts` → `readHistory()` function

Reads the persisted snapshot history from JSON storage:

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

---

## Phase 4: State Comparison

### Delta Computation

**File:** `src/domain/comparison.ts` → `compareStars()` function

Performs a **diff** between current and previous repository states to detect changes. This is a pure function with zero side effects.

**Algorithm:**

1. **Index Previous State** — Build hash map `prevMap: { [fullName]: stars }` from previous snapshot
2. **Index Current State** — Build hash map `currentMap: { [fullName]: true }` for existence checks
3. **Compute Deltas for Current Repos:**
   ```typescript
   for (const repo of currentRepos) {
     const previous = prevMap[repo.fullName] ?? null;
     const delta = previous === null ? 0 : repo.stars - previous;
     repoResults.push({ ...repo, previous, delta, isNew: previous === null, isRemoved: false });
   }
   ```
4. **Detect Removed Repos:**
   ```typescript
   if (previousSnapshot?.repos) {
     for (const repo of previousSnapshot.repos) {
       if (!currentMap[repo.fullName]) {
         repoResults.push({ ...repo, current: 0, delta: -repo.stars, isNew: false, isRemoved: true });
       }
     }
   }
   ```

**Summary Aggregation:**

```typescript
const summary: Summary = {
  totalStars,
  totalPrevious: previousSnapshot?.totalStars ?? 0,
  totalDelta: totalStars - totalPrevious,
  newStars: gained,   // sum of positive deltas
  lostStars: lost,    // sum of absolute negative deltas
  changed: repoResults.some((repo) => repo.delta !== 0 || repo.isNew || repo.isRemoved),
};
```

**Edge Cases Handled:**

- **First Run** — `previousSnapshot === null`, all repos marked with `delta: 0` and `isNew: false`
- **Repository Renamed** — Appears as removed (old name) + new (new name)
- **Repository Deleted** — Marked with `isRemoved: true`, `current: 0`
- **No Changes** — `summary.changed === false`, can skip email notification

### Immutable Snapshot Management

**File:** `src/domain/snapshot.ts`

Two pure functions manage snapshot lifecycle:

```typescript
export function getLastSnapshot(history: History): Snapshot | null {
  if (!history.snapshots || history.snapshots.length === 0) return null;
  return history.snapshots.at(-1) ?? null;
}

export function addSnapshot(history: History, snapshot: Snapshot, maxHistory: number): History {
  const snapshots = [...history.snapshots, snapshot].slice(-maxHistory);
  return { snapshots };
}
```

**Key Design Decision:** `addSnapshot()` returns a **new `History`** instead of mutating the existing one. This makes the data flow explicit in the orchestrator:

```typescript
const snapshot = createSnapshot({ currentRepos: repos, summary });
const updatedHistory = addSnapshot(history, snapshot, config.maxHistory);
writeHistory({ dataDir, history: updatedHistory });
```

The pruning logic (`slice(-maxHistory)`) lives in the domain layer as a pure function, completely decoupled from file I/O.

---

## Phase 5: Report Generation

### Shared Report Data

**File:** `src/reporting/shared.ts`

Both Markdown and HTML reports need the same pre-processed data. Instead of duplicating this logic, `prepareReportData()` extracts it:

```typescript
export function prepareReportData(
  results: ComparisonResults,
  previousTimestamp: string | null,
  locale: Locale,
): ReportData {
  const activeRepos = repos.filter((r) => !r.isRemoved);
  return {
    activeRepos,
    newRepos: repos.filter((r) => r.isNew),
    removedRepos: repos.filter((r) => r.isRemoved),
    sorted: [...activeRepos].sort((a, b) => b.current - a.current),
    now: new Date().toISOString().split('T')[0],
    prev: previousTimestamp ? previousTimestamp.split('T')[0] : t.report.firstRun,
  };
}
```

### Markdown Report

**File:** `src/reporting/markdown.ts` → `generateMarkdownReport()` function

Produces a **GitHub Flavored Markdown** report with tables and optional charts.

**Structure:**

1. **Header** — Title with total star count and delta
2. **Comparison Note** — Reference to previous snapshot date
3. **Chart Section** — Star history chart + per-repo comparison chart (optional)
4. **Repository Table** — Sorted columns: name (linked), stars, delta, trend icon
5. **New Repositories** — Listed with star count
6. **Removed Repositories** — Listed with previous star count
7. **Summary** — Stars gained, lost, net change
8. **Footer** — Timestamp and attribution link

**Technical Details:**

- Uses `prepareReportData()` from `shared.ts` to avoid duplicating filtering/sorting logic
- Charts generated via `generateChartUrl()` and `generateComparisonChartUrl()` from `chart.ts`
- Top repos for comparison limited to `TOP_REPOS_COUNT = 5` from `constants.ts`
- **Output:** Committed as `README.md` in data branch

### HTML Report

**File:** `src/reporting/html.ts` → `generateHtmlReport()` function

Generates **self-contained HTML** optimized for email delivery.

**Features:**

- **Inline CSS** — No external stylesheets (email client compatibility)
- **Color Constants** — All colors from `COLORS` in `constants.ts` (e.g., `#28a745` for positive, `#d73a49` for negative)
- **Helper Function** — `deltaColor()` maps positive/negative/zero deltas to semantic colors
- **Semantic HTML** — Proper `<table>`, `<thead>`, `<tbody>` structure

**Output Destinations:**

- **Action Output:** Set via `core.setOutput('report-html', htmlReport)`
- **Email Body:** Used as HTML payload in SMTP delivery

### Chart Generation

**File:** `src/reporting/chart.ts`

Generates chart URLs using QuickChart.io with shared builder functions:

| Function | Purpose | Output |
|----------|---------|--------|
| `generateChartUrl()` | Total star trend over time | Line chart URL |
| `generatePerRepoChartUrl()` | Single repo star history | Line chart URL |
| `generateComparisonChartUrl()` | Top N repos overlaid | Multi-line chart URL |

**Internal Helpers (DRY):**

- `buildChartOptions(title, showLegend)` — Shared chart options builder
- `buildChartUrl(config)` — Shared URL encoder
- `buildChartConfig(labels, datasets, title, showLegend)` — Shared config assembler

All chart functions return `null` when history has fewer than 2 snapshots.

### SVG Badge

**File:** `src/reporting/badge.ts` → `generateBadge()` function

Creates a **Shields.io-compatible SVG badge** displaying total star count.

**Features:**

- **Number Formatting:** Abbreviated via `formatCount()` from domain (1.5k, 42k, 1.2M)
- **Localized Label:** "Stars" translated per `locale`
- **Dimensions:** Computed from `BADGE` constants (char widths, padding, height, border radius)
- **Static Asset:** Committed as `stars-badge.svg` in data branch
- **Usage:** `![Stars](https://raw.githubusercontent.com/user/repo/star-tracker-data/stars-badge.svg)`

---

## Phase 6: Persistence & Commit

### History Serialization

**File:** `src/infrastructure/persistence/storage.ts` → `writeHistory()` function

Writes the already-pruned history to disk. Note that pruning happens in the domain layer via `addSnapshot()` — the persistence layer only handles serialization:

```typescript
export function writeHistory({ dataDir, history }: WriteHistoryParams): void {
  const filePath = path.join(dataDir, 'stars-data.json');
  fs.writeFileSync(filePath, JSON.stringify(history, null, 2));
}
```

**Separation of Concerns:**

| Responsibility | Layer | Function |
|----------------|-------|----------|
| Snapshot creation | Domain | `createSnapshot()` |
| History pruning | Domain | `addSnapshot()` (immutable) |
| File serialization | Infrastructure | `writeHistory()` |
| Report writing | Infrastructure | `writeReport()` |
| Badge writing | Infrastructure | `writeBadge()` |

### Git Commit

**File:** `src/infrastructure/persistence/storage.ts` → `commitAndPush()` function

Stages, commits, and pushes all changes to the data branch:

```typescript
export function commitAndPush({ dataDir, dataBranch, message }: CommitAndPushParams): boolean {
  const cwd = path.resolve(dataDir);

  execute('git add -A', { cwd });

  try {
    execute('git diff --cached --quiet', { cwd });
    core.info('No data changes to commit');
    return false;
  } catch {
    core.debug('Staged changes detected, proceeding with commit');
  }

  execute(`git commit -m "${message}"`, { cwd });
  execute(`git push origin HEAD:${dataBranch}`, { cwd });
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
- Returns `false` to signal no data changes

---

## Phase 7: Output & Notifications

### Action Outputs

**File:** `src/application/tracker.ts` → `setOutputs()` helper

All computed data is exported as **GitHub Actions outputs** for downstream steps:

```typescript
function setOutputs(summary: Summary, markdownReport: string, htmlReport: string): void {
  core.setOutput('report', markdownReport);
  core.setOutput('report-html', htmlReport);
  core.setOutput('total-stars', String(summary.totalStars));
  core.setOutput('stars-changed', String(summary.changed));
  core.setOutput('new-stars', String(summary.newStars));
  core.setOutput('lost-stars', String(summary.lostStars));
}
```

A separate `setEmptyOutputs()` helper handles the early-exit case when no repos match filters.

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

**File:** `src/notification/email.ts`

The email module is its own bounded context, separate from reporting.

**Configuration:** `getEmailConfig()` reads SMTP settings from action inputs:

```typescript
export function getEmailConfig(locale: Locale): EmailConfig | null {
  const host = core.getInput('smtp-host');
  if (!host) return null;

  return {
    host,
    port: Number.parseInt(core.getInput('smtp-port') || '587', 10),
    username: core.getInput('smtp-username'),
    password: core.getInput('smtp-password'),
    to: core.getInput('email-to'),
    from: core.getInput('email-from') || t.email.defaultFrom,
  };
}
```

**Delivery Logic (`sendEmail()`):**

1. **Null Check** — Returns `false` if `emailConfig` is null (SMTP not configured)
2. **Recipient Check** — Returns `false` if `email-to` is empty
3. **Secure Detection** — Uses `SECURE_SMTP_PORT = 465` constant to toggle `secure: true`
4. **Auth Optional** — Omits `auth` when username/password are empty (for relays that don't require auth)
5. **Error Handling** — Caught in orchestrator, logged as warning, **does not fail the action**

**Email Template:**

- **Subject:** `GitHub Stars Update: 1,523 (+15)` (localized)
- **From:** Configurable via `email-from` input (default: localized "GitHub Star Tracker")
- **To:** Single recipient via `email-to` input
- **Body:** Full HTML report with inline styles

---

## Error Handling & Cleanup

### Exception Handling

**File:** `src/application/tracker.ts` → `trackStars()` function

All errors are caught at the top level and reported via `@actions/core`:

```typescript
export async function trackStars(): Promise<void> {
  let dataDir: string | null = null;
  try {
    // All action logic
  } catch (error) {
    const err = error as Error;
    core.setFailed(`Star Tracker failed: ${err.message}`);
    if (err.stack) core.debug(err.stack);
  } finally {
    if (dataDir) cleanup(dataDir);
  }
}
```

**Failure Modes:**

| Error Source | Handling | Severity |
|-------------|----------|----------|
| **API Errors** | Caught in `fetchRepos()`, re-thrown with HTTP status | Fatal |
| **Git Errors** | Caught in `execute()`, augmented with command and stderr | Fatal |
| **File I/O Errors** | Propagated from `fs` operations | Fatal |
| **Email Errors** | Caught in orchestrator, logged via `core.warning()` | Non-fatal |
| **Invalid Config** | Thrown during `loadConfig()` validation | Fatal |

### Worktree Cleanup

**File:** `src/infrastructure/git/worktree.ts` → `cleanup()` function

Ensures the temporary worktree is removed regardless of success or failure:

```typescript
export function cleanup(dataDir: string): void {
  try {
    execute(`git worktree remove ${dataDir} --force`);
  } catch {
    core.debug(`Worktree cleanup for "${dataDir}" failed, it may have already been removed`);
  }
}
```

**Guarantees:**

- Always executed via `finally` block in the orchestrator
- Uses `--force` flag to remove even with uncommitted changes
- Failure is non-fatal (logged as debug, not error)

---

## Module Dependency Map

```
application/tracker.ts
  ├── config/loader.ts
  │     ├── config/defaults.ts
  │     ├── config/parsers.ts
  │     └── config/types.ts
  ├── domain/comparison.ts
  │     └── domain/types.ts
  ├── domain/snapshot.ts
  │     └── domain/types.ts
  ├── domain/formatting.ts
  ├── infrastructure/github/filters.ts
  │     ├── infrastructure/github/client.ts
  │     │     └── infrastructure/github/types.ts
  │     └── domain/types.ts
  ├── infrastructure/git/worktree.ts
  │     └── infrastructure/git/commands.ts
  ├── infrastructure/persistence/storage.ts
  │     ├── domain/types.ts
  │     └── infrastructure/git/commands.ts
  ├── reporting/markdown.ts
  │     ├── reporting/shared.ts
  │     ├── reporting/chart.ts
  │     └── reporting/constants.ts
  ├── reporting/html.ts
  │     ├── reporting/shared.ts
  │     ├── reporting/chart.ts
  │     └── reporting/constants.ts
  ├── reporting/badge.ts
  │     ├── domain/formatting.ts
  │     └── reporting/constants.ts
  ├── notification/email.ts
  └── i18n/
```

---

## Performance Characteristics

| Metric | Value | Notes |
|--------|-------|-------|
| **API Calls** | `⌈repos / 100⌉` | Pagination with `REPOS_PER_PAGE = 100` |
| **Network I/O** | ~50KB/100 repos | JSON response size |
| **Disk I/O** | 3 writes | `stars-data.json`, `README.md`, `stars-badge.svg` |
| **Git Operations** | 5 commands | fetch, worktree add, commit, push, worktree remove |
| **Memory Usage** | <50MB | Action runtime overhead |
| **Execution Time** | 30-60s | Depends on repo count and API latency |
| **Test Suite** | 111 tests in ~4s | 98% statement coverage |
| **Build** | ~100ms | esbuild with tree shaking |
