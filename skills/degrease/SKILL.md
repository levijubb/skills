---
name: degrease
description: >-
  Surgical AI-slop cleanup and code simplification skill. Mutates scoped files
  in place to strip unnecessary comments, dead code, pass-through wrappers,
  speculative abstractions, style leaks, accidental drift, and low-signal tests
  while preserving exact behavior and visual/product intent. Not for read-only
  bug/security audits—use code-review for those. For combined "review and
  degrease/deslop" requests, run code-review first, fix confirmed bugs, then
  run degrease. Triggers on "degrease", "deslop", "de-slop", "prune slop",
  "cleanup pass", "remove unnecessary comments", "remove useless tests", or
  "clean up this branch/PR".
---

# Degrease

Strip bloat and AI slop from scoped changes to leave the cleanest, simplest, most idiomatic code possible—without breaking behavior, losing edge-case semantics, or redesigning visual intent.

## Hard Rules

1. **Scoped mutations only.** Edit only files belonging to the target diff/branch (plus direct orphans your edits create). Never drive-by refactor unrelated files.
2. **Multi-agent working-tree safety.** Inspect `git status --short` first. Never run destructive git commands (`git stash`, `git restore`, `git checkout --`, `git reset`, `git add`, `git clean`) unless explicitly instructed. Never commit or push unless explicitly asked. If a file contains overlapping edits from another session, stop on those hunks and continue elsewhere.
3. **Review-only files.** Never auto-edit versioned migrations, lockfiles, or generated files—surface accidental drift for the user unless explicitly told to revert it.
4. **Repo rules override.** Read `AGENTS.md`, `CLAUDE.md`, and local skills first. Respect all forbidden commands (e.g. disallowed build/migration commands) and use the repo's exact test/lint/format commands.
5. **No bulk regex rewrites across files.** Make targeted, reviewable edits via standard file-edit tools.
6. **Every meaningful deletion earns its place.** Never delete a guard, config filter, fallback, or test without verifying what it protected and logging it in the Deletion Ledger.
7. **Direct, matter-of-fact output.** Skip praise and internal narration. A degrease pass that deletes nothing must explain why.

## Execution Flow

### 1. Pin Scope & Baseline

1. **Resolve scope**:
   - **Default**: Branch changes since the true parent/merge-base (`git merge-base <parent> HEAD` → `git diff <base>...HEAD`) **plus** current uncommitted work. (On a stacked branch, use the parent branch, not `main`.)
   - **Explicit target**: Respect user-specified scope (e.g. "staged changes only", "uncommitted only", specific files/PR).
   - **Staged + unstaged awareness**: Note if target files already have staged hunks. Editing them leaves cleanup unstaged on top of the index—state this clearly in the summary and never blindly format whole files over unrelated unstaged work.
2. **Capture baseline**: Read repo rules (`AGENTS.md`, `CLAUDE.md`, local skills). Run permitted baseline checks (focused tests, typecheck, lint) *before* editing so pre-existing failures are separated from edit-induced ones.
3. **If combined with review/bug-fixing**: Run `code-review` first, apply confirmed bug fixes and any regression tests, **freeze those bugfix hunks**, and degrease around them so cleanup never undoes a fix or deletes a new regression test.

### 2. Pre-Flight Drift & Intent Check

Scan `git diff --stat` and deleted lines before editing:
- Flag (and revert only if clearly accidental and authorized) unrequested package/manifest bumps, lockfile churn, debug logs, temp files, or legacy-area edits.
- Flag questionable new API endpoints, DB views, or schema changes for the user rather than silently breaking contracts.
- For inherited / colleague / junior PRs: identify the author's product and visual intent upfront so simplification cleans up implementation without replacing their intended design.

### 3. Degrease Pass *(follow this order)*

Read [references/playbook.md](references/playbook.md) and apply cleanups in sequence:

1. **Comments, dead code & orphans**: Prune "what" narration, redundant docstrings, stale/changelog comments, unused imports/exports, commented-out code, and demo data. **Never strip working directives** (`eslint-disable`, `@ts-expect-error`, `#pragma`, `#nullable`, license headers, ticketed `TODO`s).
2. **Structure, types & styling**: Remove pass-through wrappers, single-use abstractions, duplicated logic (reuse canonical repo helpers), abnormal defensive clutter, `any`/unsafe casts, and leaked global CSS overrides. Keep working UI class strings intact unless deduplicating exact repeats.
   - Track **every edit that touches control flow, nullability, or error handling** in a separate **Behaviour-adjacent** list.
3. **Verify before touching tests**: Run existing tests and typecheck/lint after structural edits. If an existing behavioral test fails, assume your refactor broke behavior—fix the code, never weaken the test.
4. **Prune low-signal tests LAST**: Only after structural cleanup passes all existing tests, remove or consolidate duplicate, pass-through, or brittle implementation-coupled tests. For every deleted test, verify and record the surviving test/assertion that still catches that behavior if inverted.

### 4. Equivalence Self-Diff & Final Verification

1. **Inspect your own delta** against the starting state. For any rewritten function, trace `null`, `empty`, `0`, `unavailable`, and `error` inputs before vs after to verify nothing silently coerced (e.g. `unavailable` → `0` or swallowed errors).
2. **Run permitted repo checks**: Lint, scoped formatting (changed files only, never clobbering unrelated edits), unused-code/export checker (if the repo has one), typecheck, and focused tests.
3. **UI verification**: If visual classes, layout, or styling changed, verify in the browser using the repo's verification skill if available; otherwise explicitly report `Visual parity unverified`.
4. **Large-refactor recommendation**: On substantial refactors, recommend (or run, if requested and a different-model tool exists) an independent `code-review` pass on the final diff.

## Output Format

1. **Summary**: Scope cleaned, net line delta (`+X / -Y`), and git state note (e.g. uncommitted edits sitting on top of staged hunks).
2. **Behaviour-Adjacent Edits** *(only if any)*: Every edit touching control flow, nullability, or catch/fallback logic, with `file:line` and why behavior is preserved.
3. **Deletion Ledger** *(required whenever guards, branches, abstractions, or tests are removed)*: One line each — what was removed, what it covered, and why it's dead or where coverage survives.
4. **Slop Removed & Drift Flagged**: Grouped concisely (comments, structure/dedup, styling, tests) plus any suspicious API/schema/dependency drift surfaced.
5. **Verification & Gaps**: Baseline vs post-edit checks run, and anything unverified (browser/UI, live DB, disallowed build commands).
