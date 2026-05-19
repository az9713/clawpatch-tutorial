# clawpatch testing journal

Two projects reviewed on 2026-05-19 using clawpatch v0.3.0 and Codex CLI v0.128.0 (model: gpt-5.5, reasoning effort: high by default).

---

## Projects under review

| Project | Path | Features mapped | Findings |
|---------|------|-----------------|---------|
| pi-main | `~/Downloads/pi-main` | 88 | 2 |
| clawpatch-main | `~/Downloads/clawpatch_ai_coding_daily/clawpatch-main` | 19 | 0 |

---

## Project 1: pi-main

pi is a TypeScript monorepo — a coding agent CLI with OAuth providers, AI integrations, image generation, and a web UI package.

### Mapping

```bash
cd ~/Downloads/pi-main
clawpatch init
clawpatch map
```

The heuristic mapper ran all 16 mappers. Only two produced results:

| Mapper | Seeds |
|--------|-------|
| node | 86 |
| config | 2 |
| all others | 0 |

Total: **88 features**. Source coverage was strong (332 of 433 source files owned), so the agent mapper was skipped.

### Run 1 — trusted directory error

```bash
clawpatch review --limit 10
```

All 10 features failed immediately:

```
error: codex provider failed: Not inside a trusted directory
       and --skip-git-repo-check was not specified.
```

**Cause:** The directory had no `.git` folder. Codex refuses to run in directories it hasn't verified as git repositories.

**Fix:**

```bash
git init
```

### Run 2 — review after git init

```bash
clawpatch review --limit 10
```

Duration: ~5 minutes. 10 features claimed, 3 completed, 7 errored.

| Feature | Result | Findings |
|---------|--------|---------|
| `feat_config_0c1c23856a` — Project config tsconfig.json | reviewed | 0 |
| `feat_cli-command_43869144c1` — Node source packages/coding-agent/src/cli | reviewed | 0 |
| `feat_library_05da695ebc` — Node source packages/ai/src/providers/images | reviewed | **2** |
| `feat_cli-command_1931c92fa4` — CLI command pi | error | — |
| `feat_cli-command_465b8c261e` — Node source packages/ai/src/:cli | error | — |
| `feat_cli-command_4a750338ae` — CLI command pi-ai | error | — |
| `feat_cli-command_6e5c97c703` — Node source packages/coding-agent/src/:cli | error | — |
| `feat_config_7528cb5b98` — Project config package.json | error | — |
| `feat_library_0a26eb290e` — Node package @earendil-works/pi-web-ui | error | — |
| `feat_library_11df6f4481` — Node source packages/coding-agent/src/core/compaction | error | — |

The 7 errors all had the same cause: `malformed provider review output: evidence quote does not match file contents`. The affected files were:

- `packages/coding-agent/src/cli.ts` (2 features)
- `packages/ai/src/cli.ts` (2 features)
- `package.json`
- `packages/coding-agent/src/package-manager-cli.ts`
- `packages/web-ui/README.md`
- `packages/coding-agent/src/core/compaction/compaction.ts`

**Cause:** gpt-5.5 is a reasoning model running at high effort. Rather than copying code verbatim into the `quote` field of its JSON output, it regenerates the text from its internal representation — which captures meaning but not exact characters. clawpatch validates every quote against the real file and rejects the entire finding if there is any mismatch. The findings themselves may have been valid; the problem was only the quote field.

### Run 3 — lower reasoning effort

Attempt to resolve the quote mismatch by reducing gpt-5.5's reasoning depth:

```bash
clawpatch review --limit 3 --reasoning-effort low
```

| Feature | Result | Findings |
|---------|--------|---------|
| `feat_cli-command_1931c92fa4` — CLI command pi | reviewed | 0 |
| `feat_cli-command_465b8c261e` — Node source packages/ai/src/:cli | error | — |
| `feat_cli-command_4a750338ae` — CLI command pi-ai | error | — |

`packages/ai/src/cli.ts` failed again on both attempts. Lower reasoning effort reduced errors from 7/10 to 2/3, but did not eliminate them. The file is straightforward TypeScript (an OAuth CLI with no unusual syntax), suggesting the problem is gpt-5.5's generation behaviour rather than something specific to the file's content.

### Findings — pi-main

Both findings came from a single feature: `packages/ai/src/providers/images/openrouter.ts` and its sibling `register-builtins.ts`.

---

#### Finding 1 — Security · Medium confidence

**Title:** OpenAI client disables browser secret-key protection

**File:** `packages/ai/src/providers/images/openrouter.ts`
**Lines:** 113–120
**Symbol:** `createClient`

**Evidence:**
```
dangerouslyAllowBrowser: true
```

**Reasoning:** The OpenAI SDK blocks browser usage by default because API keys are secrets. This provider sets `dangerouslyAllowBrowser: true` unconditionally while also accepting raw provider API keys. Any consumer that accidentally bundles this image provider into browser code loses that runtime guard and can expose the OpenRouter key client-side.

**Recommendation:** Remove `dangerouslyAllowBrowser` unless this provider has an explicit browser-safe credential flow. If browser usage is intentional, gate it behind an explicit option with a documentation warning that raw API keys must not be used in client bundles.

**Suggested regression test:** Add a unit test or static assertion that verifies `dangerouslyAllowBrowser` is not enabled by default for raw API-key clients.

**Minimum fix scope:** Change the `createClient` configuration in `packages/ai/src/providers/images/openrouter.ts` and add focused coverage for the default client options.

---

#### Finding 2 — Bug · Low severity · Medium confidence

**Title:** Error handler can throw while formatting non-Error values

**File:** `packages/ai/src/providers/images/openrouter.ts`
**Lines:** 101–104
**Symbol:** `generateImagesOpenRouter`

**Evidence:**
```typescript
output.errorMessage = error instanceof Error ? error.message : JSON.stringify(error);
```

**Reasoning:** The function converts failures into an `AssistantImages` result with `stopReason: error`. However, `JSON.stringify` itself throws for circular objects or BigInt values. If a user-provided hook such as `onPayload` throws a circular object, the catch block attempts `JSON.stringify` on it and throws a `TypeError` — which escapes the catch block instead of returning the expected error result. The safer fallback pattern (`String(error)`) is already used elsewhere in `register-builtins.ts`.

**Reproduction:** Call `generateImagesOpenRouter` with an `options.onPayload` that throws a circular object. The catch block throws a TypeError instead of resolving with `stopReason: error`.

**Recommendation:** Replace `JSON.stringify(error)` with `String(error)` or a small safe formatter for unknown thrown values, matching the pattern already used in `register-builtins.ts`.

**Suggested regression test:** Add a test that throws a circular object from `onPayload` and asserts `generateImagesOpenRouter` resolves to `stopReason: error` with a string `errorMessage`.

**Minimum fix scope:** Replace the `JSON.stringify` fallback in `packages/ai/src/providers/images/openrouter.ts` and cover the non-Error thrown-value path.

---

## Project 2: clawpatch-main

clawpatch running on its own source code — a TypeScript CLI tool with 15 source files and a test suite.

### Mapping

```bash
cd ~/Downloads/clawpatch_ai_coding_daily/clawpatch-main
clawpatch init
clawpatch map
```

| Mapper | Seeds |
|--------|-------|
| node | 15 |
| config | 4 |
| all others | 0 |

Total: **19 features**. All 50 source files were owned by mapped features (100% coverage), so the agent mapper was skipped.

### Run 1 — trusted directory error

```bash
clawpatch review --limit 3
```

Same error as pi-main — no `.git` folder present.

```bash
git init
```

### Run 2 — clean review

```bash
clawpatch review --limit 3
```

Duration: ~2.5 minutes.

| Feature | Result | Elapsed | Findings |
|---------|--------|---------|---------|
| `feat_cli-command_68bab8a97a` — CLI command clawpatch | reviewed | 32s | 0 |
| `feat_config_0c1c23856a` — Project config tsconfig.json | reviewed | 27s | 0 |
| `feat_cli-command_c708252bd0` — Node source src/:cli | reviewed | 163s | 0 |

No quote mismatch errors. No findings. The clawpatch source is clean for these three features.

Note: 16 features remain pending. The two reviewed so far (CLI entry point and tsconfig) are the most security-relevant — the CLI is the trust boundary and the config affects compilation strictness.

### Findings — clawpatch-main

**None.** All three reviewed features passed with zero findings.

---

## Cross-project observations

### The trusted directory requirement

Both projects needed `git init` before Codex would run. This is a Codex CLI requirement, not a clawpatch requirement. clawpatch exposes `--skip-git-repo-check` as a pass-through flag to bypass it without initialising git, but initialising git is the cleaner long-term solution since it also enables future use of `clawpatch ci --since origin/main`.

### The quote mismatch problem

gpt-5.5 at high reasoning effort consistently failed quote validation on pi-main but not on clawpatch-main. Lowering reasoning effort to `low` reduced errors but did not eliminate them. The pattern points to gpt-5.5's reasoning mode synthesising code rather than transcribing it.

The specific files that failed consistently across both runs were TypeScript CLI files with string-heavy content (help text, template literals, `padEnd` formatting). These are precisely the kinds of content a reasoning model summarises rather than copies.

The practical workaround is to use the `pi` provider (Claude), which tends to be more literal when filling structured output fields:

```bash
clawpatch review --limit 10 --provider pi
```

### Token efficiency

The one successful full review (pi-main, images feature) used:
- Prompt: 14,994 bytes
- Approximate tokens: ~3,749
- Files included: 3
- Time: ~145 seconds
- Findings: 2 real, actionable issues

This is consistent with the design goal: a narrow, bounded prompt per feature produces a small number of high-quality findings rather than a large number of speculative ones.
