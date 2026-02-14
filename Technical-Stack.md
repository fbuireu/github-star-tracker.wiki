Architectural decisions, technology choices, and engineering philosophy behind GitHub Star Tracker.

---

## Architecture Philosophy

### Mini DDD with Functional Core

The action follows a **Mini Domain-Driven Design** architecture combined with a **Functional Core, Imperative Shell** pattern. Each bounded context owns its data types and operations, with dependencies flowing strictly inward:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
graph TB
    subgraph "Bootstrap"
        index["index.ts"]
    end

    subgraph "Application Layer"
        tracker["tracker.ts — Orchestrator"]
    end

    subgraph "Domain Layer (Pure)"
        types["types.ts — Core Types"]
        comparison["comparison.ts — Delta Computation"]
        snapshot["snapshot.ts — Immutable History"]
        formatting["formatting.ts — Display Helpers"]
    end

    subgraph "Config Layer"
        configTypes["types.ts — Config Schema"]
        defaults["defaults.ts — Default Values"]
        parsers["parsers.ts — Pure Parsers"]
        loader["loader.ts — Config Resolution"]
    end

    subgraph "Infrastructure Layer (Effects)"
        subgraph "github/"
            ghTypes["types.ts — Anti-Corruption Layer"]
            client["client.ts — API Client"]
            filters["filters.ts — Repo Filtering"]
        end
        subgraph "git/"
            commands["commands.ts — Shell Executor"]
            worktree["worktree.ts — Branch Management"]
        end
        subgraph "persistence/"
            storage["storage.ts — File I/O & Git Commit"]
        end
        subgraph "notification/"
            email["email.ts — SMTP Delivery"]
        end
    end

    subgraph "Presentation Layer (Pure)"
        shared["shared.ts — Report Data Prep"]
        markdown["markdown.ts — Markdown Report"]
        html["html.ts — HTML Report"]
        chart["chart.ts — Trend Charts"]
        badge["badge.ts — SVG Badge"]
        constants["constants.ts — Visual Constants"]
    end

    index --> tracker
    tracker --> loader
    tracker --> comparison
    tracker --> snapshot
    tracker --> filters
    tracker --> worktree
    tracker --> storage
    tracker --> markdown
    tracker --> html
    tracker --> badge
    tracker --> email

    comparison --> types
    snapshot --> types
    formatting --> types
    filters --> client
    filters --> ghTypes
    client --> ghTypes
    worktree --> commands
    storage --> commands
    markdown --> shared
    html --> shared
    shared --> types
    markdown --> chart
    html --> chart
    badge --> constants
    chart --> constants

    style index fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style tracker fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style types fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style comparison fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style snapshot fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style formatting fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style client fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style filters fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style worktree fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style storage fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style email fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style commands fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style ghTypes fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style markdown fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style html fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style chart fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style badge fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style shared fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style constants fill:#fff3e0,stroke:#e65100,stroke-width:2px
```

### Bounded Contexts

The codebase is organized into five bounded contexts, each with a clear responsibility:

| Context | Directory | Responsibility | Purity |
|---------|-----------|----------------|--------|
| **Domain** | `src/domain/` | Core types, star comparison, snapshot management, formatting | Pure |
| **Config** | `src/config/` | Configuration schema, defaults, parsing, loading | Mostly pure (I/O in loader) |
| **Infrastructure** | `src/infrastructure/` | GitHub API, Git operations, file persistence, email delivery | Side effects |
| **Presentation** | `src/presentation/` | Markdown, HTML, chart, badge generation | Pure |
| **Application** | `src/application/` | Orchestration of all bounded contexts | Coordinator |

### Core Principles

- **Dependency Rule** — Dependencies flow inward: Infrastructure and Presentation depend on Domain, never the reverse
- **Anti-Corruption Layer** — `infrastructure/github/types.ts` isolates the GitHub API shape from domain types
- **Immutable Data** — `addSnapshot()` returns a new `History` instead of mutating the existing one
- **Pure Functions** — All business logic (comparison, formatting, report generation) is deterministic and testable
- **Isolated Side Effects** — API calls, Git operations, file I/O, and email are pushed to the edges
- **Single Orchestrator** — `application/tracker.ts` coordinates all phases with explicit error handling
- **Thin Bootstrap** — `index.ts` is a two-line file that delegates immediately to the orchestrator
- **Named Parameters** — All functions with 2+ arguments use destructured named params with an interface (`function foo({ a, b }: FooParams)`)
- **Path Aliases** — Cross-layer imports use aliases (`@domain/*`, `@infrastructure/*`, etc.); same-layer imports stay relative

**Benefits:**

- Easy to test — pure functions don't require mocking (98%+ statement coverage)
- Changes to external systems don't affect core logic
- Clear separation of "what to do" vs "how to interact with the world"
- Each module can be understood, tested, and modified independently

---

## Project Structure

```
src/
├── index.ts                              # Bootstrap (2 lines)
├── application/
│   └── tracker.ts                        # Orchestrator
├── domain/
│   ├── types.ts                          # RepoInfo, Snapshot, History, Summary, ComparisonResults
│   ├── comparison.ts                     # compareStars(), createSnapshot()
│   ├── snapshot.ts                       # getLastSnapshot(), addSnapshot() (immutable)
│   └── formatting.ts                     # formatCount(), deltaIndicator(), trendIcon(), formatDate()
├── config/
│   ├── types.ts                          # Config, Visibility types
│   ├── defaults.ts                       # DEFAULTS, VALID_VISIBILITIES
│   ├── parsers.ts                        # parseList(), parseBool(), parseNumber()
│   └── loader.ts                         # loadConfig(), loadConfigFile()
├── infrastructure/
│   ├── github/
│   │   ├── types.ts                      # Octokit, GitHubRepo (anti-corruption layer)
│   │   ├── client.ts                     # fetchRepos()
│   │   └── filters.ts                    # filterRepos(), mapRepos(), getRepos()
│   ├── git/
│   │   ├── commands.ts                   # execute() shell helper
│   │   └── worktree.ts                   # initializeDataBranch(), cleanup()
│   ├── notification/
│   │   └── email.ts                      # EmailConfig, getEmailConfig(), sendEmail()
│   └── persistence/
│       └── storage.ts                    # readHistory(), writeHistory(), writeReport(), writeBadge(), commitAndPush()
├── presentation/
│   ├── constants.ts                      # COLORS, CHART, BADGE, TOP_REPOS_COUNT
│   ├── shared.ts                         # prepareReportData(), GenerateReportParams, ReportData
│   ├── markdown.ts                       # generateMarkdownReport()
│   ├── html.ts                           # generateHtmlReport()
│   ├── chart.ts                          # generateChartUrl(), generateComparisonChartUrl(), generatePerRepoChartUrl()
│   ├── badge.ts                          # generateBadge()
│   └── index.ts                          # Re-exports
└── i18n/
    ├── index.ts                          # getTranslations(), Locale type
    ├── en.json
    ├── es.json
    ├── ca.json
    └── it.json
```

### Path Aliases

Cross-layer imports use aliases configured in `tsconfig.json`, resolved by `vite-tsconfig-paths` (Vitest) and `esbuild` alias:

| Alias | Maps to |
|-------|---------|
| `@application/*` | `src/application/*` |
| `@config/*` | `src/config/*` |
| `@domain/*` | `src/domain/*` |
| `@i18n` | `src/i18n/index.ts` |
| `@infrastructure/*` | `src/infrastructure/*` |
| `@presentation/*` | `src/presentation/*` |

Same-layer imports stay relative (e.g., `./types`, `./commands`).

### Dependency Flow

```
application → config, domain, i18n, infrastructure, presentation
presentation → domain, i18n
infrastructure → config, domain, i18n
config → i18n
domain → i18n
i18n → (none)
```

---

## Technology Choices

### TypeScript over JavaScript

**Why TypeScript?**

| Benefit | Description | Impact |
|---------|-------------|--------|
| **Early Error Detection** | Catch bugs at compile-time, not runtime | Fewer production bugs |
| **Self-Documenting Code** | Types serve as inline documentation | Better maintainability |
| **Refactoring Confidence** | IDE can safely rename and restructure | Safer large-scale changes |
| **GitHub Actions Compatible** | Native support in Node.js actions | Zero configuration needed |

**Strict Mode Philosophy:**

The project uses TypeScript's strict mode to eliminate entire classes of bugs:
- No implicit `any`
- Strict null checks
- No unused locals/parameters

**Trade-off:** Slightly more verbose code for significantly fewer runtime errors.

---

### Node.js as Runtime

**Why Node.js?**

- **GitHub Actions Native** — First-class support, no Docker overhead
- **Async/Await** — Natural fit for API calls and I/O operations
- **Fast Startup** — Action runs in seconds, not minutes
- **Rich Ecosystem** — Mature libraries for all requirements

**Alternative Considered: Docker-based action**

| Criterion | Node.js Action | Docker Action |
|-----------|----------------|---------------|
| Startup Time | ~2-5 seconds | ~30-60 seconds |
| Size | <1MB bundled | ~100MB+ image |
| Maintenance | npm dependencies | Dockerfile + deps |
| Cross-platform | Works everywhere | Linux only |

**Decision:** Node.js provides better performance and simpler maintenance.

---

### Biome as Linter/Formatter

**Why Biome?**

- **All-in-one** — Replaces both ESLint and Prettier with a single tool
- **Speed** — Written in Rust, orders of magnitude faster than ESLint
- **Zero Configuration** — Opinionated defaults that just work
- **Import Sorting** — Automatic import organization built-in

**Why Not ESLint + Prettier?**

| Criterion | Biome | ESLint + Prettier |
|-----------|-------|-------------------|
| Tools needed | 1 | 2 (+ config to avoid conflicts) |
| Speed | ~100ms | ~3-5s |
| Configuration | Minimal | Multiple config files |
| TypeScript | Native | Requires parser plugin |

**Decision:** Biome provides faster feedback with simpler setup.

---

### esbuild as Bundler

**Why esbuild?**

- **Speed** — 10-100x faster than alternatives
- **Zero Configuration** — Works out-of-box for TypeScript
- **Tree Shaking** — Removes unused code automatically
- **Single Binary** — No plugin ecosystem complexity
- **Alias Support** — Resolves path aliases natively via `alias` config

**Alternatives Considered:**

| Tool | Build Time | Configuration | TypeScript |
|------|------------|---------------|------------|
| esbuild | ~100ms | Minimal | Native |
| Webpack | ~5s | Complex | Requires loader |
| Rollup | ~2s | Moderate | Requires plugin |
| tsc | ~3s | Simple | Native (no bundling) |

**Decision:** esbuild offers the best speed-to-simplicity ratio. For a GitHub Action where build time matters but advanced features don't, it's optimal.

---

### Vitest over Jest

**Why Vitest?**

- **Modern** — Built for ESM and TypeScript-first
- **Fast** — Instant hot module reloading in watch mode
- **Less Configuration** — Works with TypeScript out-of-box
- **Better DX** — Clearer error messages and stack traces
- **Vite Plugin Ecosystem** — `vite-tsconfig-paths` resolves path aliases seamlessly

**Why Not Jest?**

Jest is mature and battle-tested, but:
- Requires `ts-jest` for TypeScript support
- Slower in watch mode
- CommonJS-oriented (more configuration for ESM)

**Decision:** For a new project with TypeScript, Vitest provides better defaults and faster iteration.

---

### pnpm over npm/yarn

**Why pnpm?**

| Feature | pnpm | npm | yarn |
|---------|------|-----|------|
| **Disk Usage** | Symlinks to global store | Duplicates per project | Duplicates per project |
| **Dependency Strictness** | Prevents phantom deps | Allows phantom deps | Allows phantom deps |
| **Speed** | Fast | Slower | Fast |
| **Lockfile Conflicts** | Minimal | Frequent | Frequent |

**Philosophy:** Correctness over convenience. pnpm's strictness catches dependency issues early.

---

## Design Decisions

### Why Mini DDD?

**Problem:** The original codebase had a flat file structure where responsibilities were mixed across files. `config.ts` was a god file (parsing, loading, defaults, types). `report.ts` contained both Markdown and HTML generation. Utility functions lived in a generic `utils.ts`.

**Options Considered:**

| Approach | Pros | Cons |
|----------|------|------|
| **Flat structure** | Simple for small projects | Mixes concerns, hard to navigate |
| **Feature-based** | Good for UI projects | Doesn't fit a pipeline architecture |
| **Full DDD** | Clean boundaries | Overkill for a small action |
| **Mini DDD** | Clean boundaries, right-sized | Slightly more directories |

**Decision:** Mini DDD provides the benefits of domain separation without the ceremony of full DDD. Five bounded contexts (domain, config, infrastructure, presentation, application) map naturally to the action's pipeline stages.

**Key Patterns Applied:**

- **Anti-Corruption Layer** — `infrastructure/github/types.ts` defines `GitHubRepo` mirroring the API shape, preventing GitHub's schema from leaking into domain types
- **Immutable Operations** — `addSnapshot()` returns a new `History` instead of mutating, making the data flow explicit and testable
- **Shared Report Data** — `presentation/shared.ts` extracts common data preparation used by both Markdown and HTML reports, eliminating duplication
- **Infrastructure Cohesion** — Email notification lives under `infrastructure/notification/` alongside other side-effect modules (git, github, persistence), keeping all I/O in one layer

---

### Why Orphan Branch for Data Storage?

**Problem:** Where to store historical tracking data?

**Options Considered:**

| Solution | Storage Limits | History | Automation | Portability | External Dependencies | Decision |
|----------|----------------|---------|------------|-------------|----------------------|----------|
| **Same branch as code** | Unlimited | Clutters commit log | Native Git | Portable | None | Mixes concerns |
| **GitHub Releases** | 2GB per release | Immutable blobs | API-heavy | GitHub-only | GitHub API | Not updateable |
| **External Database** | Depends on service | Requires migrations | API-heavy | Not portable | Database service | Complex setup |
| **Orphan Branch** | Unlimited* | Full Git history | Native Git | Portable | None | **Selected** |

<sub>* Within Git LFS limits if needed</sub>

**Decision:** Orphan branch provides the best balance of simplicity, portability, and functionality.

**Technical Implementation:** Uses Git worktrees to manipulate the data branch without affecting main branch checkout. The worktree directory is dynamically derived from the `dataBranch` configuration parameter (`.${dataBranch}`), ensuring it adapts when users customize the branch name.

---

### Why JSON for Data Storage?

**Problem:** How to serialize snapshot history?

**Options Considered:**

| Format | Pros | Cons |
|--------|------|------|
| **JSON** | Native parsing, TypeScript-friendly, universal | Less readable than YAML |
| **YAML** | Human-readable, comments | Requires parser library, slower |
| **CSV** | Compact, Excel-compatible | Poor for nested data, no types |
| **SQLite** | Queryable, efficient | Binary file, harder to diff in Git |

**Decision:** JSON offers:
- Native `JSON.parse()` (no dependencies)
- TypeScript integration
- Git-friendly (text diffing works)
- Universal support

**Trade-off:** Slightly less readable than YAML, but significantly faster and simpler.

---

### Why Custom i18n Instead of Library?

**Problem:** How to support multiple languages?

**Options Considered:**

| Solution | Bundle Size | Complexity | Features |
|----------|-------------|------------|----------|
| **i18next** | ~70KB | High | Plural rules, interpolation, namespaces |
| **react-intl** | ~50KB | High | React-specific, formatted messages |
| **Custom** | ~5KB | Low | Simple key-value translations |

**Requirements Analysis:**
- Need: 4 languages (en, es, ca, it)
- Need: Simple string substitution
- Don't need: Plural rules, date formatting, complex interpolation

**Decision:** Custom solution is 14x smaller and meets all requirements without external dependencies.

**Implementation:** Simple key-value JSON files loaded at build time.

---

### Why Nodemailer for Email?

**Problem:** How to send email notifications?

**Options Considered:**

| Solution | Flexibility | Bundle Size | Cost |
|----------|-------------|-------------|------|
| **Nodemailer** | Any SMTP provider | ~250KB | Free (BYO SMTP) |
| **SendGrid SDK** | SendGrid only | ~800KB | Requires account |
| **Mailgun SDK** | Mailgun only | ~600KB | Requires account |
| **AWS SES SDK** | AWS only | ~1.5MB | Requires AWS account |

**Decision:** Nodemailer allows users to:
- Choose any SMTP provider (Gmail, Mailgun, AWS SES, custom)
- Use existing email infrastructure
- No vendor lock-in
- Smallest bundle size among feature-complete options

---

### Why Git Worktrees Over Branch Switching?

**Problem:** How to manage data branch without affecting main branch?

**Comparison:**

| Aspect | Branch Switching (`git checkout`) | Git Worktrees |
|--------|-----------------------------------|---------------|
| **Working Tree** | Entire tree switches | Isolated subdirectory |
| **File Handles** | Destroyed on switch | Preserved |
| **IDE Integration** | Breaks on switch | Remains stable |
| **Clean State Required** | Yes | No |
| **Performance** | Slow for large repos | Fast |
| **Simultaneous Access** | One branch at a time | Both accessible |

**Decision:** Worktrees eliminate entire classes of problems with minimal complexity increase.

**Dynamic Directory:** The worktree directory is derived as `.${dataBranch}` from the configurable branch name, rather than being hardcoded. This ensures the directory adapts when users customize `data-branch`.

---

## Data Persistence Strategy

### Orphan Branch Architecture

**Structural Isolation:**

```
main branch
├── src/
│   ├── domain/
│   ├── config/
│   ├── infrastructure/
│   ├── presentation/
│   └── application/
└── README.md (project docs)

star-tracker-data branch (orphan)
├── README.md (star report)
├── stars-data.json (history)
└── stars-badge.svg (badge)
```

**Key Characteristics:**

- **No Shared History** — Data branch has zero commits in common with main
- **Independent Evolution** — Can force-push without affecting source code
- **Git Operations** — All standard Git tools work (diff, log, blame)
- **Portable** — Cloning repository includes all data

### Snapshot Retention Strategy

**Why Limit History?**

Unbounded growth would eventually cause:
- Slower Git operations
- Larger repository clones
- Higher storage costs

**Configurable Retention:**

Users can set `max-history` to:
- `52` (default) — One year of weekly snapshots
- `365` — Daily tracking for a year
- `0` — Unlimited (for archives)

**Implementation:** Immutable sliding window via `addSnapshot()`:

```typescript
interface AddSnapshotParams {
  history: History;
  snapshot: Snapshot;
  maxHistory: number;
}

export function addSnapshot({ history, snapshot, maxHistory }: AddSnapshotParams): History {
  const snapshots = [...history.snapshots, snapshot].slice(-maxHistory);
  return { snapshots };
}
```

Pruning lives in the domain layer as a pure function, completely decoupled from persistence I/O.

---

## Testing Philosophy

### Test Categories

| Test Type | Scope | Examples | Mocking Level | Purpose |
|-----------|-------|----------|---------------|--------|
| **Unit Tests** | Pure functions | Delta computation, formatting, parsing, badge generation | None | Test business logic in isolation |
| **Integration Tests** | Module interaction | API + filtering, report + i18n + charts | Minimal (external APIs only) | Test system components working together |
| **Boundary Tests** | Side effects | Git worktree, persistence, email | Heavy (all external systems) | Test infrastructure layer contracts |
| **Orchestrator Tests** | Full pipeline | Tracker happy path, error handling, email branches | Full mocking (all dependencies) | Test coordination logic and edge cases |

### Coverage Strategy

| Layer | Coverage Target | Rationale |
|-------|----------------|-----------|
| Domain | ~100% | Pure functions, zero excuses |
| Config | ~95% | Pure parsers + loader I/O edge cases |
| Infrastructure | ~100% | Mocked boundaries, test all paths |
| Presentation | ~98% | Template output assertions |
| Application | ~100% | Mocked dependencies, test orchestration logic |

**Current:** 98.65% statement coverage, 100% function coverage across 125 tests.

### Mocking Strategy

**Principle:** Mock at the boundary, not in the middle.

```typescript
// Good: Mock external API
const mockGitHub = { rest: { repos: { listForAuthenticatedUser: mockFn } } };

// Bad: Mock internal function
const mockFilterRepos = vi.fn();
```

**Orchestrator Exception:** `tracker.ts` tests mock all imported modules because the orchestrator's job is coordination — the test verifies *that* modules are called correctly, not *how* they work internally.

**Benefits:**
- Tests remain valid when internal implementation changes
- Real code paths exercised
- Confidence in actual behavior

### Excluded from Coverage

Files excluded from coverage thresholds (pure types, constants, or bootstrap code):

- `src/index.ts` — Two-line bootstrap
- `src/**/{types,defaults,constants}.ts` — Pure type definitions and static constants
- `src/**/*.test.ts` — Test files themselves

---

## Security Architecture

### Principle of Least Privilege

**PAT Scopes:**

The action requires minimal permissions:

| Requirement | Minimum Scope | Access Level |
|-------------|---------------|--------------|
| List repos | `repo` (classic) | Read repositories |
| Read stars | `public_repo` (classic) | Read public metadata |
| Fine-grained | `metadata:read` | Read-only metadata |

**Why Not `GITHUB_TOKEN`?**

| Aspect | `GITHUB_TOKEN` | Personal Access Token (PAT) |
|--------|----------------|-----------------------------|
| **Scope** | Current repository only | All user repositories |
| **`/user/repos` Endpoint** | Not accessible | Accessible |
| **Security Model** | Intentionally restrictive | User-controlled permissions |
| **Setup** | Automatic | Requires manual creation |

**Trade-off:** Requires user to create PAT, but ensures action can access necessary repositories.

### Secrets Management

**No Secrets Stored:**

- PAT read from action inputs (ephemeral)
- SMTP credentials read from action inputs (ephemeral)
- All sensitive data cleared after execution
- No logging of credentials

**Data Privacy:**

- Only public metadata committed (repo names, star counts)
- Private repository contents never accessed
- Recommendation: Use `exclude-repos` for sensitive projects

---

## Performance Philosophy

### Optimization Strategy

**Priority Order:**

1. **Correctness** — Never sacrifice correctness for speed
2. **Simplicity** — Prefer simple, maintainable code
3. **Speed** — Optimize only measurable bottlenecks

**Practical Optimizations:**

- **GitHub API** — Maximize page size (`REPOS_PER_PAGE = 100`)
- **Bundling** — Tree shaking removes unused code
- **Caching** — Nothing cached between runs (stateless execution)
- **Memory** — Single-pass algorithms, no unnecessary allocations
- **Named Constants** — `REPOS_PER_PAGE`, `SECURE_SMTP_PORT`, `TOP_REPOS_COUNT` eliminate magic numbers

**Anti-pattern Avoided:** Premature optimization. The action runs in ~30-60 seconds for typical usage — further optimization provides diminishing returns.

---

## Dependency Philosophy

### Zero Runtime Dependencies

**Goal:** Bundle all dependencies into single `dist/index.js` file.

**Benefits:**
- **Faster Execution** — No `npm install` at runtime
- **Reliability** — No risk of registry downtime
- **Security** — Attack surface limited to build-time
- **Simplicity** — Action is just one JavaScript file

**Implementation:** esbuild bundles all production dependencies.

### Minimal Production Dependencies

**Current Dependencies:**
- `@actions/core` — GitHub Actions integration (unavoidable)
- `@actions/github` — Octokit client (unavoidable)
- `js-yaml` — Configuration file parsing
- `nodemailer` — SMTP email delivery

**Dependency Evaluation Criteria:**

Before adding any dependency:

| Criterion | Question | Threshold |
|-----------|----------|----------|
| **Complexity** | Can this be implemented in-house? | <200 lines of code |
| **Maintenance** | Is the library actively maintained? | Regular updates, responsive maintainers |
| **Dependencies** | Does it bring many sub-dependencies? | Prefer libraries with minimal deps |
| **Size** | Is the bundle size acceptable? | Evaluate cost vs benefit |

**Philosophy:** Dependencies are liabilities. Only add when benefit significantly exceeds cost.

---

## Script Composition

### Composable Pipeline

All scripts build on each other through composition:

```
lint          biome check .                              Base verification (lint + format + imports)
format        pnpm run lint --write                      Composes lint with auto-fix
typecheck     tsc --noEmit                               Type checking
check         pnpm run lint && pnpm run typecheck        Composes lint + typecheck
test          vitest run                                 Run tests
test:watch    vitest                                     Watch mode
test:coverage vitest run --coverage                      Tests with V8 coverage
validate      pnpm run check && pnpm run test:coverage && pnpm run build
build         tsx esbuild.config.ts                      Bundle to dist/
```

**Composition Graph:**

```
validate
├── check
│   ├── lint (biome check)
│   └── typecheck (tsc)
├── test:coverage (vitest)
└── build (esbuild)

format
└── lint --write (biome check --write)
```

### Git Hooks (Husky)

- **pre-commit**: `pnpm run format && pnpm run check && pnpm run build && git add .`
- **commit-msg**: `pnpm exec commitlint --edit $1`

---

## CI/CD Pipeline

### Workflow Configuration

| Workflow | Trigger | Concurrency |
|----------|---------|-------------|
| **CI** | Push/PR to `main` | `ci-${{ github.ref }}` (cancel-in-progress) |
| **Release** | Push to `main` | `release` (no cancel) |

### Validation Pipeline

```yaml
pnpm run validate = check + test:coverage + build
```

| Step | Tool | Purpose |
|------|------|---------|
| `check` | Biome + tsc | Lint, format, type-check |
| `test:coverage` | Vitest + v8 | 125 tests, 98%+ coverage |
| `build` | esbuild | Bundle to `dist/index.js` |

### Release Strategy

**semantic-release** automates versioning based on conventional commits:

- `fix:` → Patch release
- `feat:` → Minor release
- `BREAKING CHANGE:` → Major release

Major version tags (e.g., `v1`) are automatically updated to point to the latest release, enabling `uses: fbuireu/github-star-tracker@v1` to always resolve to the latest compatible version.
