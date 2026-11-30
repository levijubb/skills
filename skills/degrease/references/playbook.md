# Degrease Playbook

Apply these rules in order during Step 3 of `degrease`. Goal: fewer moving parts and faster comprehension—not line-golfing.

## 1. Comment & Doc Slop

- **Delete**:
  - Narration of obvious code (`// Fetch user`, `// Return early if empty`).
  - Redundant JSDoc/XML docstrings on internal or self-explanatory helpers whose names and types already state the contract.
  - Transitional or changelog comments (`// Previously did X`, `// Updated for new flow`).
  - Section banners (`// === Helpers ===`) inconsistent with the surrounding file.
  - Factually inaccurate or stale comments (fix only if genuinely needed, else delete).
- **Keep**:
  - Concise *why* comments capturing non-obvious invariants, business rules, concurrency constraints, or library/platform workarounds.
- **Never delete** *(working directives)*:
  - Linter/compiler directives (`eslint-disable`, `oxlint-disable`, `@ts-expect-error`, `#pragma`, `#nullable`, `// nolint`, `# noqa`, `type: ignore`), license headers, or `TODO`/`FIXME` comments carrying a ticket reference.

## 2. Structural & Abstraction Slop

Apply the **Deletion Test**: imagine deleting a helper, wrapper, prop, or layer. If complexity vanishes, delete it; if complexity reappears across multiple callers, keep it.

- **Delete / inline**:
  - Pass-through wrappers, single-use helpers that obscure the call site, one-consumer adapters, and speculative options/variants used by one caller.
  - Dead code, unreachable branches, unused exports/imports, commented-out blocks, demo/placeholder data, and orphaned files created by this branch.
  - Bespoke near-duplicates of an existing canonical helper or shared component—reuse the canonical one.
- **Simplify without line-golfing**:
  - Reduce concepts and branches rather than relocating the same branching into a new file.
  - Replace `any`, `as unknown as T`, or type-silencing casts with explicit boundaries.
  - Prefer clarity over compactness—never introduce unreadable nested ternaries, dense one-liners, or merged unrelated concerns just to lower line count.

## 3. Defensive Slop vs. Real Guards *(Chesterton's Fence)*

- **Only remove** defensive `try/catch` or null checks when you have verified in callers and types that the path is already validated/trusted *and* matches surrounding file conventions.
- **Never remove** boundary validation, auth checks, real error propagation, or checks protecting `unavailable`/no-data semantics.
- **Chesterton's Fence** *(for deleted guards, config, CI filters, and fallbacks)*: Before deleting an unfamiliar guard, fallback, CI `paths:` filter, or compatibility branch, check callers and `git blame` to confirm why it exists.
- Record every control-flow, nullability, or catch edit in the **Behaviour-Adjacent Edits** section.

## 4. UI & Styling Slop *(frontend diffs)*

- Move feature-specific styling out of global stylesheets or theme stores into the owning component.
- Remove duplicate JSX blocks when consolidating into one local helper/subcomponent removes real repetition.
- **Do not restyle working UI**: Leave existing utility/Tailwind class strings alone unless deduplicating exact repeats or removing clear overrides that visibly fight shared primitives (e.g. conflicting widths/button overrides). Never redesign layout, spacing, colors, or micro-animations during a cleanup pass.
- Any class/layout edit requires browser verification or an explicit `Visual parity unverified` note.

## 5. Low-Signal Test Slop *(run LAST, after structural checks pass)*

- **Prune or consolidate**:
  - Duplicate tests asserting the same behavior with trivial input variations—fold any unique edge case into the stronger existing behavioral test.
  - Pass-through / tautological tests (testing getters, type shapes, mock wiring, or unchanged prop forwarding).
  - Brittle tests locked to internal implementation details or arbitrary markup that fail on harmless refactors without catching user-facing regressions.
  - Oversized inline fixtures—trim to the minimal fields relevant to the assertion.
- **Mandatory survival check**: Before deleting any test, verify what regression it catches (remember: mock call-count assertions can encode *exactly-once* semantics!) and name the surviving test/assertion that would fail if that behavior were inverted. Log every deleted test in the **Deletion Ledger**.

## 6. Inherited / Colleague PR Modifiers

When cleaning up a colleague's or junior engineer's branch/PR:
- Preserve their product and visual intent—clean up the implementation, don't silently replace their design.
- Surface questionable API additions, schema/view changes, or unrequested dependency updates explicitly instead of burying them.
- Target genuine simplification (removing duplicated components, dummy data, dead adapters, scattered global CSS)—net deletions are a healthy signal, never a blind quota.
