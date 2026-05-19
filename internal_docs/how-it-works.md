# How clawpatch works

clawpatch is an automated code review pipeline built on one core insight: a narrow, focused AI prompt beats a broad one every time. Instead of asking an AI to review your whole codebase, clawpatch slices it into semantic units — one controller, one job, one CLI command — and reviews each in complete isolation. This is where the efficiency and accuracy come from.

---

## The four stages

```
clawpatch init        → create state directory
clawpatch map         → discover features (slices to review)
clawpatch review      → call AI on each feature, persist findings
clawpatch report      → render findings as Markdown
clawpatch fix         → apply one targeted patch
clawpatch revalidate  → re-check a finding after an edit
```

Everything is stored as JSON in `.clawpatch/`. All state is resumable: interrupted runs can be restarted without losing prior work.

---

## Stage 1: Init

`clawpatch init` creates the state directory with this structure:

```
.clawpatch/
├── config.json      ← limits, provider, commands
├── project.json     ← detected languages, frameworks, git metadata
├── features/        ← one JSON per feature (written by map)
├── findings/        ← one JSON per finding (written by review)
└── patches/         ← one JSON per patch attempt (written by fix)
```

`project.json` captures what was detected: language list, package managers, test commands. The mapper and reviewer use this at runtime.

---

## Stage 2: Map — discovering features

Mapping runs in two phases. Both are deterministic given the same repository state.

### Phase 1: heuristic mapping

Sixteen language-specific mappers run in parallel. Each mapper understands one tech stack and produces **feature seeds** — lightweight records that say "this group of files belongs together and should be reviewed as a unit."

The mappers and what they target:

| Mapper | What it finds |
|--------|--------------|
| `laravel` | Controllers, form requests, Artisan commands, jobs, services, Eloquent models, migrations, test suites |
| `node` | npm package bins, workspace scripts |
| `next` | Next.js routes (page routes and app dir) |
| `react` | React Router routes |
| `node-routes` | Express/Fastify route files |
| `python` | Packages, Flask/FastAPI/Django routes, pytest suites, console scripts |
| `ruby` | Gems, Rails apps, executables, tests |
| `go` | Go packages and commands |
| `rust` | Cargo crates and binaries |
| `dotnet` | C# projects, ASP.NET endpoints, source groups |
| `gradle` | Java/Kotlin Gradle modules |
| `c-cpp` | CMake targets, standalone binaries |
| `swift` | SwiftPM targets and tests |
| `elixir` | Mix projects and Phoenix routes |
| `apple` | Xcode targets |
| `config` | Stand-alone config files (Dockerfile, CI YAML, etc.) |

Each mapper works by reading the actual files. For example, the Laravel mapper:

1. Reads `composer.json` to verify `laravel/framework` is a dependency (or checks for an `artisan` file).
2. Walks `app/Http/Controllers/*.php`, extracting the declared class name, resolving namespace imports, and matching controllers to their route definitions by parsing `routes/web.php` and `routes/api.php`.
3. Walks `app/Console/Commands/*.php` and extracts the `$signature` property to name each feature accurately (e.g., `"og:generate"` rather than `"GenerateOgImageCommand"`).
4. For each class, resolves `use` imports that are `App\*` and adds those files as **context files** — files that the reviewer can read for background but is not primarily responsible for.
5. Finds associated tests by matching filename stems (e.g., `UserControllerTest.php` links to `UserController.php`).

The result of heuristic mapping is a flat list of seeds. Duplicate seeds (same kind + source + entrypath + identity key) are dropped.

### Phase 2: optional agent mapping

After heuristic mapping, clawpatch checks whether the map is **meaningful**:

```
weak if:
  - no features produced
  - source files exist but only config features were produced
  - source file count ≥ 4 and coverage < 25%
  - source file count ≥ 12 and fewer than 3 non-config features
```

If the map is weak (the heuristics didn't recognize the stack), clawpatch takes a repo inventory — a sample of up to 400 files, 500 source files, and 200 test files — and sends it to the AI provider with the **agent map prompt** (see [Prompt design](prompt-design.md)). The AI produces a JSON list of features using the same schema. Those features are merged with the heuristic results: the heuristic map is kept as a baseline, and the AI fills in the gaps.

### Feature records

Each seed becomes a `FeatureRecord` persisted to `.clawpatch/features/<featureId>.json`. The key fields:

| Field | Purpose |
|-------|---------|
| `kind` | `cli-command`, `route`, `service`, `job`, `agent-tool`, `library`, `config`, `test-suite`, `infra` |
| `ownedFiles` | Files the reviewer is primarily responsible for |
| `contextFiles` | Supporting files (tests, schemas, deps) the reviewer can read |
| `tests` | Executable test files for this feature |
| `trustBoundaries` | Which trust boundaries this feature crosses (user-input, network, database, secrets, etc.) |
| `status` | `pending → claimed → reviewed → needs-fix → fixing → fixed → revalidated` |

The `trustBoundaries` field is important: it tells the reviewer what threat model to apply. A controller tagged `["user-input", "auth", "database"]` gets scrutinized for injection, authorization bypass, and query safety. A migration tagged `["database"]` gets scrutinized for data loss and rollback safety.

---

## Stage 3: Review — calling the AI

`clawpatch review --limit 10 --jobs 3` selects up to 10 pending features and reviews them 3 at a time in parallel.

For each feature:

1. **Claim**: Write a lock file (`lock.json`) so parallel workers don't double-review.
2. **Build prompt**: Call `buildReviewPrompt()` in `src/prompt.ts`. This is the secret sauce — see [Prompt design](prompt-design.md).
3. **Call provider**: Write the prompt to a temp file and spawn the provider (Codex, Grok, OpenCode, Pi, or ACPX). For Codex, this is `codex exec --sandbox read-only --output-schema schema.json --output-last-message output.json -`.
4. **Parse output**: The provider is constrained to return strict JSON matching a Zod-validated schema.
5. **Persist findings**: Each finding gets its own `FindingRecord` in `.clawpatch/findings/`.
6. **Update status**: Feature moves from `pending` to `reviewed` (or `needs-fix` if findings have high confidence).

The read-only sandbox is enforced differently per provider:

| Provider | Enforcement |
|----------|-------------|
| Codex | `--sandbox read-only` (kernel-level restriction) |
| Grok | `--disallowed-tools "search_replace,run_terminal_cmd,Agent"` |
| OpenCode | `OPENCODE_PERMISSION` env var denying bash, edit, task, webfetch |
| Pi | `--tools read` (allowlist, not blocklist) |
| ACPX | `--approve-reads` (approves reads only) |

### What a finding looks like

```json
{
  "findingId": "find-abc123",
  "featureId": "feat-xyz789",
  "title": "Missing OG image replacement check before deletion",
  "category": "bug",
  "severity": "high",
  "confidence": "high",
  "evidence": [
    {
      "path": "app/Console/Commands/GenerateOgImage.php",
      "startLine": 42,
      "endLine": 55,
      "symbol": "handle",
      "quote": "$filesystem->delete($existingPath);"
    }
  ],
  "reasoning": "The command deletes the existing OG image before generating the replacement...",
  "recommendation": "Generate the replacement first, then swap atomically.",
  "whyTestsDoNotAlreadyCoverThis": "...",
  "suggestedRegressionTest": "...",
  "minimumFixScope": "Reorder the delete/generate calls in GenerateOgImage::handle()"
}
```

Every finding must cite evidence pointing at a file that was actually included in the prompt. This is one of the core constraints in the prompt — see [Prompt design](prompt-design.md).

---

## Stage 4: Report

`clawpatch report` reads all `FindingRecord` files and renders them as Markdown. Filter by severity or category:

```bash
clawpatch report --severity high
clawpatch report --category security
```

---

## Stage 5: Fix

`clawpatch fix --finding <findingId>`:

1. Refuses to run if the git worktree is dirty (by default).
2. Builds a fix prompt with the finding, the feature, and all relevant file contents.
3. Calls the provider with a **write-capable** sandbox (`workspace-write` for Codex, `--dangerously-skip-permissions` for OpenCode, `--approve-all` for ACPX).
4. The provider edits files and returns a JSON plan: which files it changed, what validation commands to run.
5. clawpatch runs those validation commands and records the results.
6. Shows a `git diff`. You decide whether to commit.

clawpatch never commits or pushes automatically.

---

## Stage 6: Revalidate

`clawpatch revalidate --finding <findingId>` re-checks a finding against the current repository state. The provider reads the evidence paths and decides: `fixed`, `open`, `false-positive`, or `uncertain`. Useful after a manual edit that might address a finding.

---

## State machine

Features move through a strict status machine:

```
pending
  │
  ├─[review]──→ reviewed
  │               │
  │               └─[has high-confidence findings]──→ needs-fix
  │                                                      │
  │                                                ─[fix]─┤
  │                                                        └──→ fixing ──→ fixed
  │
  └─[skip]──→ skipped ──[next map]──→ pending
```

If files in a feature change between `map` runs (clawpatch detects this by comparing the stable feature JSON), the feature resets to `pending`.

---

## Why it's fast and token-efficient

Each review is scoped to one feature: typically 1–8 owned files plus some context files. Each file is truncated at 24 KB. The provider gets a small, complete, self-contained prompt and returns a small, structured JSON response. There's no back-and-forth — one call per feature.

Parallelism multiplies this: `--jobs 3` runs three features simultaneously. The 43-feature demo in the video reviewed 10 features in about 1 minute using ~3% of a Codex weekly quota.

Compare this to asking an AI to review the entire codebase: context grows with every file, the AI drifts toward generic observations, and token cost scales with repo size. clawpatch keeps token cost proportional to the number of features reviewed, not the size of the codebase.
