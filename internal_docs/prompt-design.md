# Prompt design — the secret sauce

`src/prompt.ts` is where clawpatch's accuracy comes from. Every call to a provider — map, review, fix, revalidate — is driven by a crafted prompt built from live repository data. This doc explains each prompt in detail.

---

## The three review prompts

### 1. Agent map prompt (`buildAgentMapPrompt`)

Used only when the heuristic mapper produces a weak coverage result. The agent map prompt sends the AI a repo inventory — not the file contents, just the file paths — and asks it to group them into features.

The full prompt (from `src/prompt.ts:36`):

```
You are mapping a repository into semantic clawpatch review slices.

Return strict JSON only. No markdown fences.

Goal:
- split the repository into coherent packages/features that should be reviewed together
- prefer many bounded review units over one giant bucket
- use tests and context files to explain intent
- do not invent paths; use only paths from the inventory
- do not own generated, vendored, lock, build, or dependency-cache files
```

The inventory payload is a JSON object containing:

- `manifests` — detected manifest files (package.json, go.mod, composer.json, Cargo.toml, etc.)
- `topLevelDirs` — top-level directory names
- `sourceFiles` — up to 500 source file paths (`.ts`, `.go`, `.php`, etc., excluding tests)
- `testFiles` — up to 200 test file paths
- `files` — up to 400 total file paths

The output is a typed JSON array of feature objects — same schema as heuristic seeds — validated by Zod before being used. Any features with no valid owned files are discarded.

> **Note:** The agent map prompt sends only paths, never file contents. It's fast and cheap — typically a few seconds and minimal tokens.

---

### 2. Review prompt (`buildReviewPrompt`)

This is the core of clawpatch. Every review call uses this prompt.

**Structure:**

```
You are reviewing one semantic feature for clawpatch.

Return strict JSON only. No markdown fences.

Project: <project JSON: name, detected languages/frameworks>

Feature: <full feature JSON: title, kind, trustBoundaries, entrypoints,
          ownedFiles, contextFiles, tests, summary>

[Additional reviewer guidance from --prompt-file, if any]

Review categories:
- correctness bugs
- security issues
- race/concurrency bugs
- data loss/corruption
- resource leaks
- bad error handling
- permission/auth gaps
- API contract mismatches
- missing/weak tests
- release/build hazards
- maintainability risks with concrete impact

[Precision instructions]

Prompt context: <manifest of included files, byte counts, truncation flags>

Files:
--- path/to/file.ts
<file contents, truncated at 24 KB>

--- path/to/test.ts
<file contents, truncated at 24 KB>
```

**Why include the feature JSON?** The feature record carries metadata the reviewer uses:

- `kind` (`cli-command`, `route`, `job`, etc.) sets the reviewer's mental model
- `trustBoundaries` (`["user-input", "auth", "database"]`) focuses threat modeling
- `summary` gives English-language context from the mapper
- `tests` tells the reviewer which files encode the intended behavior

**Why include the prompt context manifest?** The reviewer knows which files are owned versus context, and which were truncated. This lets it reason accurately about what evidence it has — it won't hallucinate about file contents it never received.

---

### The precision instructions — where accuracy is enforced

The most important part of the review prompt is its behavioral rules:

```
Inspect owned files, context files, and linked tests. Treat included tests as first-class
evidence of intended behavior. If tests contradict a suspected bug, either skip it or
downgrade confidence and explain the uncertainty.
```

This prevents a common AI failure: reporting something as a bug when the tests prove it's intentional behavior. The test files are included precisely so the reviewer can consult them.

```
Avoid reporting behavior as a bug solely because a helper name implies a broader contract.
```

This prevents a subtler failure: assuming a function like `safeDelete()` must handle all edge cases just because of its name.

```
Deduplicate sibling/root-cause issues: when the same bug pattern appears in multiple owned files,
emit one finding with multiple evidence refs instead of separate one-off findings.
```

Without this, an AI reviewing five controllers with the same missing auth check would emit five findings. With this, it emits one finding with five evidence references.

```
Avoid speculative low-evidence findings. Evidence must point at included files.
```

This is the constraint that makes reports actionable. Every finding must cite a specific file, line range, or quoted code from the included files. No vague "you should probably add error handling" without pointing at the specific line.

---

### The output schema

The review prompt demands strict JSON matching this shape:

```json
{
  "findings": [
    {
      "title": "string",
      "category": "bug|security|performance|concurrency|api-contract|data-loss|test-gap|docs-gap|build-release|maintainability",
      "severity": "critical|high|medium|low",
      "confidence": "high|medium|low",
      "evidence": [{"path": "string", "startLine": 1, "endLine": 1, "symbol": null, "quote": null}],
      "reasoning": "string",
      "reproduction": null,
      "recommendation": "string",
      "whyTestsDoNotAlreadyCoverThis": "string",
      "suggestedRegressionTest": "string or null",
      "minimumFixScope": "string"
    }
  ],
  "inspected": {"files": ["string"], "symbols": ["string"], "notes": ["string"]}
}
```

For Codex, this schema is enforced via `--output-schema`: Codex's output is constrained to match it at the token generation level, eliminating format errors entirely. For other providers (Grok, OpenCode, Pi, ACPX), the schema is included in the prompt and the output is validated by Zod before being accepted.

**The `whyTestsDoNotAlreadyCoverThis` and `suggestedRegressionTest` fields** force the AI to reason about test coverage. A reviewer that can't explain why existing tests miss a bug is more likely to be reporting a false positive.

**The `minimumFixScope` field** disciplines the fix phase. When `clawpatch fix` is called, it uses this field to scope the fix prompt narrowly. A fix to a single method doesn't need the whole file rewritten.

---

### File inclusion and truncation

`buildReviewPromptBundle` selects files in order:

1. Owned files, up to `config.review.maxOwnedFiles` (default: unlimited, configurable)
2. Context files, up to `config.review.maxContextFiles`
3. Each file truncated to 24 000 characters (`REVIEW_PROMPT_FILE_CHAR_LIMIT`)
4. Truncated files get `\n...[truncated]` appended

Files are included verbatim, prefixed `--- path/to/file`:

```
--- app/Console/Commands/GenerateOgImage.php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
...
```

The prompt context manifest reports which files were omitted (due to limits) and which were truncated. The reviewer can factor this into its confidence assessments.

**Path traversal protection:** Every file path is validated against the repository root. Symlinks are resolved and checked. Paths that escape the root are silently skipped.

---

### 3. Fix prompt (`buildFixPrompt`)

The fix prompt is structurally similar to the review prompt but scoped to a single finding:

```
You are clawpatch applying one small repair in the current repository.

Fix only the finding below. Keep the patch minimal. Add or update focused tests when feasible.
Do not commit, push, switch branches, or run destructive git commands.
After editing, return strict JSON only:
{
  "summary": "string",
  "findingIds": ["string"],
  "plannedFiles": ["string"],
  "risk": "low|medium|high",
  "steps": ["string"],
  "validationCommands": ["string"]
}

Finding: <full finding JSON>

Feature: <full feature JSON>

Relevant files:
--- path/to/file.ts
...
```

The file selection prioritizes evidence paths first, then owned files, then context files. This keeps the fix prompt small and forces the AI to focus on the lines cited in the finding.

The `validationCommands` output field is executed by clawpatch after the fix. If the project has configured `typecheck`, `lint`, or `test` commands, the AI is expected to include them. A fix that breaks the build is caught immediately.

---

### 4. Revalidate prompt (`buildRevalidatePrompt`)

The simplest prompt. Takes the finding JSON and the repo root:

```
Revalidate this clawpatch finding against the current repository at /path/to/repo.

Check whether the original evidence paths/lines still exist. If evidence moved or changed,
decide whether the issue is fixed, stale/false-positive, still open elsewhere, or uncertain.
Use tests and current code as evidence; do not assume a missing line means fixed.

Return strict JSON only:
{"outcome":"fixed|open|false-positive|uncertain","reasoning":"string","commands":["string"]}

Finding: <full finding JSON>
```

The revalidate provider has read-only access, no file contents in the prompt (it reads the repo itself), and returns a four-state outcome. The `"do not assume a missing line means fixed"` instruction prevents the AI from declaring a victory because the code was refactored rather than actually fixed.

---

## Deslopify mode

`clawpatch review --mode deslopify` activates a separate review personality that ignores correctness and security and hunts only for **AI-generated code patterns** with concrete maintenance cost:

- Semantic duplication across files (same logic copy-pasted in three controllers)
- Shadow modules and thin wrappers (a `SafeDatabase` class that just forwards to `Database`)
- Production-included debug/demo artifacts
- Dead legacy paths kept alive by tests
- Cargo-cult defensive code (broad `try/catch` at trust boundaries that aren't real trust boundaries)
- Tautological tests (tests that assert internal state rather than behavior)
- Type silencing and band-aid hacks (`// @ts-ignore`, sleeps as synchronization, `return true` where an error should propagate)

Deslopify mode is injected as an additional block in the review prompt:

```
Deslopify mode:
- report only simplification findings in category "maintainability" or "performance"
- stay separate from normal review: do not look for general bugs, security issues,
  API contract problems, or missing edge-case handling
- focus on locally provable AI-slop patterns whose likely fix is deletion,
  consolidation, or reuse of an existing local pattern
...
- every finding must have a concrete maintenance or runtime cost in the included files
- prefer deletion, consolidation, or existing local patterns over new abstractions
- do not report file size, explicit generated files, normal framework boilerplate,
  or domain modules that merely look large
```

The key phrase is **"locally provable"** — every deslopify finding must be demonstrable from the files in the prompt, not inferred from naming conventions or general principles.

---

## Why this design works

The fundamental bet clawpatch makes is that **scope controls quality**. An AI given 50 files finds 50 things to say, most of them noise. An AI given 3 owned files plus their tests, with explicit instructions about what counts as evidence, finds 2–5 things — and they're real.

The specific design choices that enforce this:

1. **Heuristic mapping ensures ownership clarity.** Owned files are the primary subject; context files are reference material. The reviewer knows the difference.

2. **Trust boundaries focus threat modeling.** A feature tagged `["user-input", "database"]` gets a security-minded reviewer. A feature tagged `["filesystem"]` gets a file-safety-minded reviewer. Both are the same AI — but the framing shifts the output.

3. **Tests are first-class evidence.** Including test files in the prompt prevents false positives and forces the AI to reconcile its findings with the intended behavior the tests encode.

4. **Structured output with line-level evidence.** Every finding needs a line number or a quoted string. This forces the AI to actually locate the problem, not hypothesize about it.

5. **Deduplication at the root cause.** One finding with five evidence references is more useful than five duplicate findings. The prompt enforces root-cause thinking.

6. **Mandatory explanation for test gaps.** The `whyTestsDoNotAlreadyCoverThis` field forces the reviewer to engage with test coverage before claiming something is a bug.

Together, these constraints turn a general-purpose AI into a focused code reviewer that produces findings worth reading.
