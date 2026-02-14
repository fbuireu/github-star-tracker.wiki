Architectural decisions, technology choices, and engineering philosophy behind GitHub Star Tracker.

---

## Architecture Philosophy

### Functional Core, Imperative Shell

The action follows a clear architectural pattern that separates pure business logic from side effects:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
graph TB
    subgraph "GitHub Actions Runtime"
        runtime["Node.js Runtime"]
        sdk["GitHub Actions SDK"]
    end

    subgraph "Functional Core (Pure)"
        filter["Repository Filtering"]
        compare["Delta Computation"]
        format["Report Formatting"]
    end

    subgraph "Imperative Shell (Effects)"
        api["GitHub API Calls"]
        git["Git Operations"]
        smtp["Email Delivery"]
    end

    runtime --> sdk
    sdk --> api
    api --> filter
    filter --> compare
    compare --> format
    format --> git
    format --> smtp

    style runtime fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style filter fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style compare fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style format fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style api fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style git fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style smtp fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
```

**Core Principles:**

- **Pure Functions** — All business logic (filtering, comparison, formatting) is deterministic and testable
- **Isolated Side Effects** — API calls, Git operations, and email are pushed to the edges
- **Single Orchestrator** — `index.ts` coordinates all phases with explicit error handling
- **No Shared Mutable State** — Data flows unidirectionally through the pipeline

**Benefits:**

- Easy to test (pure functions don't require mocking)
- Changes to external systems don't affect core logic
- Clear separation of "what to do" vs "how to interact with the world"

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
| Cross-platform | ✅ Works everywhere | Linux only |

**Decision:** Node.js provides better performance and simpler maintenance.

---

### esbuild as Bundler

**Why esbuild?**

- **Speed** — 10-100x faster than alternatives
- **Zero Configuration** — Works out-of-box for TypeScript
- **Tree Shaking** — Removes unused code automatically
- **Single Binary** — No plugin ecosystem complexity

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

### Why Orphan Branch for Data Storage?

**Problem:** Where to store historical tracking data?

**Options Considered:**

| Solution | Storage Limits | History | Automation | Portability | External Dependencies | Decision |
|----------|----------------|---------|------------|-------------|----------------------|----------|
| **Same branch as code** | Unlimited | Clutters commit log | Native Git | ✅ Portable | None | ❌ Mixes concerns |
| **GitHub Releases** | 2GB per release | Immutable blobs | API-heavy | ⚠️ GitHub-only | GitHub API | ❌ Not updateable |
| **External Database** | Depends on service | Requires migrations | API-heavy | ❌ Not portable | Database service | ❌ Complex setup |
| **Orphan Branch** | Unlimited* | Full Git history | Native Git | ✅ Portable | None | ✅ **Selected** |

<sub>* Within Git LFS limits if needed</sub>

**Decision:** Orphan branch provides the best balance of simplicity, portability, and functionality.

**Technical Implementation:** Uses Git worktrees to manipulate the data branch without affecting main branch checkout.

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
| **Command** | `git checkout star-tracker-data` | `git worktree add .star-tracker-data` |
| **Working Tree** | Entire tree switches | Isolated subdirectory |
| **File Handles** | ❌ Destroyed on switch | ✅ Preserved |
| **IDE Integration** | ⚠️ Breaks on switch | ✅ Remains stable |
| **Clean State Required** | ✅ Yes | ❌ No |
| **Performance** | Slow for large repos | Fast |
| **Simultaneous Access** | ❌ One branch at a time | ✅ Both accessible |

**Decision:** Worktrees eliminate entire classes of problems with minimal complexity increase.

---

## Data Persistence Strategy

### Orphan Branch Architecture

**Structural Isolation:**

```
main branch
├── src/
├── tests/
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

**Implementation:** Sliding window that evicts oldest snapshots when limit reached.

---

## Testing Philosophy

### Test Categories

| Test Type | Scope | Examples | Mocking Level | Purpose |
|-----------|-------|----------|---------------|--------|
| **Unit Tests** | Pure functions | Configuration parsing, delta computation, badge generation | None | Test business logic in isolation |
| **Integration Tests** | Module interaction | API + filtering, report + i18n | Minimal (external APIs only) | Test system components working together |
| **End-to-End Tests** | Full workflows | Complete orchestration, error handling, edge cases | Heavy (all external systems) | Test complete action execution |

### Mocking Strategy

**Principle:** Mock at the boundary, not in the middle.

```typescript
// ✅ Good: Mock external API
const mockGitHub = { rest: { repos: { listForAuthenticatedUser: mockFn } } };

// ❌ Bad: Mock internal function
const mockFilterRepos = vi.fn();
```

**Benefits:**
- Tests remain valid when internal implementation changes
- Real code paths exercised
- Confidence in actual behavior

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
| **`/user/repos` Endpoint** | ❌ Not accessible | ✅ Accessible |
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

- **GitHub API** — Maximize page size (100 repos/page)
- **Bundling** — Tree shaking removes unused code
- **Caching** — Nothing cached between runs (stateless execution)
- **Memory** — Single-pass algorithms, no unnecessary allocations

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

## Related Documentation

- **[How It Works](How-It-Works)** — Detailed execution flow and implementation
- **[Configuration](Configuration)** — All available options
- **[Data Management](Data-Management)** — Storage format and retention
- **[API Reference](API-Reference)** — Inputs and outputs
