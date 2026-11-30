# Review Lenses & Verification Gate

Activate only the lenses relevant to what the diff touches. Do not force one finding per lens—zero findings is valid.

## Severity Scale

Rate by real impact and reachability, not style preference:

| Level | Meaning | Action |
|---|---|---|
| **P0** | Data loss/corruption, exploitable security flaw, crash/broken build in normal path, shipped immutable migration altered | **Blocks merge** |
| **P1** | Behavioral regression, wrong calculation/status, race condition, silent failure hiding real errors, broken contract | **Must fix** |
| **P2** | Real edge-case defect, meaningful scale/perf hazard, structural regression that worsens complexity or leaks boundaries | **Should fix** |
| **P3** | Narrow maintainability polish or minor simplification *(soft-cap ≤ 3; never block)* | **Optional** |

Mark each finding **`Confirmed`** (proven directly in source/tests) or **`Plausible`** (strong evidence, specific runtime condition needed). If you cannot verify a concern after reading callers and guards, move it to **Open Questions / Residual Risks**.

## Conditional Lenses

### 1. Silent Failures & Error Coercion *(trigger: try/catch, fallbacks, status mapping, API/UI error paths)*
- Swallowed exceptions, empty catches, or broad catches that hide unrelated errors.
- Misclassifying operational failures (timeouts, DB/network errors) as benign domain states (e.g. "not configured", empty list, `0`, or `"valid"`).
- Unjustified fallbacks to fake defaults or mock data in production code.
- Post-commit cleanup steps that can fail and roll back or mask a committed result.
- Fire-and-forget async work that drops exceptions or outlives request-scoped resources.

### 2. Security & Trust Boundaries *(trigger: auth, inputs, SQL, files, rendering, API routes, secrets, config)*
- Assume inputs crossing trust boundaries are untrusted unless verified otherwise.
- Check injection, auth/authz bypass, tenant/resource isolation (IDOR), path traversal, unsafe rendering/XSS, open redirects, secret exposure in logs/responses, and fail-open defaults.
- Verify auth and validation execute at the real server/data boundary, not only in the UI.
- **Concrete exploit rule**: Only flag realistic paths stating *(a)* attacker-controlled input, *(b)* missing control, and *(c)* concrete impact. Skip generic security reminders.

### 3. Scale, Concurrency & Multi-Environment Safety *(trigger: SQL/DB, async/parallel, batch jobs, caching, migrations, config)*
- Production multi-tenant scale: N+1 queries, unbounded scans/loops, missing command timeouts on large deletes/rebuilds, unnecessary sequential awaits on hot paths.
- Concurrency: thread-unsafe shared handles inside parallel loops, races between in-flight jobs and reset/delete paths, partial writes missing transactions.
- Multi-environment / rollout assumptions: hardcoded tenant/region IDs, deploy-order hazards between schema and app code, backward compatibility with existing stored data.
- Migrations: flag edits to versioned migrations only when evidence shows the migration already shipped or repo policy declares versioned scripts immutable.

### 4. Test Signal & Coverage Gaps *(trigger: behavior changes or test diffs)*
- Missing regression tests for bug fixes, critical calculations, auth boundaries, or failure paths.
- Test strength: ask *"if I inverted this condition or removed this guard, would a test fail?"* Flag tests that only mirror mocks or implementation details while leaving behavior untested.
- Note low-signal or duplicate test bloat (do not block on it; flag as P3 or suggest a `degrease` pass).

### 5. Architecture, Blast Radius & Inherited PRs *(trigger: shared modules, refactors, legacy areas, colleague/junior PRs)*
- **Legacy & boundary leaks**: Feature logic bleeding into shared modules, or unintended edits to legacy endpoints/pages.
- **Complexity reduction vs. relocation**: If a refactor moves the same branching into a new wrapper without reducing concepts a reader holds, name the concrete move (delete pass-through, collapse branches, reuse canonical helper, make type boundary explicit).
- **Inherited PR scrutiny**: Explicitly call out questionable new API endpoints, schema/view additions, or dependency bumps and whether they are justified by the feature.

## False-Positive Verification Gate

Before emitting ANY finding, confirm all four:
1. **In scope?** Introduced by this diff (or explicitly labeled `Pre-existing` if the change directly triggers or relies on it).
2. **Verified in full pinned context?** Checked callers, guards, types, and surrounding code—not guessed from the hunk.
3. **Not tooling or settled design?** Skip lint/format issues tooling already catches and deliberate tradeoffs documented in repo rules/ADRs.
4. **Concrete failure scenario?** Exact input, state, or environment is stated. Otherwise, park in **Open Questions / Residual Risks** or drop it.
