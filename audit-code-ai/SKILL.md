---
name: audit-code-ai
description: Use when the user asks to audit, review, or quality-check uncommitted or recently committed code changes across one or more repositories. Triggers include "audit this", "review code changes", "check imports / dead code / duplication / architecture violations / risks", "is this safe to merge", or after a large refactor, feature, or fix spanning multiple files. Reviews import integrity, dead code, placement, duplication, architecture compliance, code quality, and risks. Spawns parallel review subagents, one per repo or major module, and synthesises a single severity-tagged report.
---

# Audit Code AI

A disciplined, parallelisable review process for code changes. Spawns one subagent per repo (or per major module in a monorepo), each running the same **six-dimension** audit, then synthesises findings into a single severity-tagged report with `file:line` references and concrete fixes.

**Core principle:** Never rubber-stamp. Every CRITICAL/HIGH finding must cite `file_path:line_number` and propose a fix. Distinguish regressions introduced by the change from pre-existing issues — the diff is the scope, not the whole codebase.

**The six dimensions:**
1. **Dead code** — unused imports, methods, parameters, unreachable call sites.
2. **Placement & structure** — files/types in the right module, abstraction boundaries.
3. **Duplication & fragmentation** — sibling paths that drifted, cohesive code that got split.
4. **Architecture compliance** — layer violations, dependency direction, pattern consistency, module cohesion, ADR compliance.
5. **Code quality** — error handling parity, resource leaks, race conditions, protocol robustness.
6. **Risks** — external dependency assumptions, connection drops, billing correctness, backward compat.

## Mandatory import-integrity audit

For every changed source file, compare the import block before and after the change. Check both directions:

- Flag a removed import when its symbol is still used, or when the module provides required registration, polyfills, styles, decorators, module augmentation, or other side effects.
- Flag a newly added import only when it is genuinely unused or redundant. Account for type-only usage, JSX transforms, decorators, re-exports, dynamic access, and intentional side-effect imports.
- Check default vs named imports, aliases, import paths and casing, and `import type` vs runtime imports.
- Verify with full-file usage plus the project's lint, type-check, or build command when available. Do not rely on text search alone.
- If evidence is inconclusive, mark the item as needing verification instead of asserting a bug.

Report import findings in a dedicated `Import integrity` section before `Dead code`. Cite the import line and the usage, lint, type-check, or build evidence. Say `No issues found` when both removed and added imports are correct.

## Mandatory check for new code comments

New code comments are prohibited. In every review, including small diffs and new or untracked source files, report each introduced comment at its file and line. Include inline and block comments, documentation comments, TODOs, tool suppressions, and commented-out code. Use the language syntax and compare both versions to exclude comment markers inside literals and existing comments carried over unchanged.

If a comment describes a workaround, unresolved decision, or failure, explain the underlying issue in the report and raise it with the user. If removing a directive would change tool behavior, report the consequence for discussion. Propose a resolution in the report and wait for approval before editing.

## When to use

- User says "audit", "review", "check", "quality-check" on recent changes
- After a large refactor, new feature, or multi-file fix
- Before merging or committing significant work
- User asks "is this safe to ship?"
- Cross-repo changes (e.g. frontend + backend)

## When NOT to use

- Single-file tweak (< 20 lines) — review inline, no subagent overhead
- Pure formatting / lint fixes — the linter already reviewed it
- The user wants a focused security audit only — use a dedicated security skill/tool instead

## Process

### Phase 1 — Scope detection

**Goal:** determine exactly what changed and where, before spending subagent budget.

1. **Detect repos.** For each candidate working directory, run `git diff --stat` and `git status --porcelain`. If the user named multiple repos, check each. In a monorepo, identify the top-level directories with the most churn.

2. **Classify change size.**
   - **Small** (< 3 files, < 100 lines diff): review inline. Skip subagents.
   - **Medium** (3-15 files): single subagent.
   - **Large** (> 15 files or > 500 lines): one subagent per repo, or per major module in a monorepo.

3. **Capture the baseline.** For repos with test suites, note the pre-existing failure count before blaming the change for any breakage:
   ```
   git stash && <test-cmd> 2>&1 | tail -5 ; git stash pop
   ```
   This is the single most common review error: attributing pre-existing failures to the change under review. Always establish the baseline.

### Phase 2 — Dispatch parallel reviewers

**Goal:** maximise coverage without sequential bottleneck.

Spawn one `general` subagent per repo (or per module in a monorepo). Each subagent gets the **dispatch template** below, customised with:
- The repo path
- The `git diff` command to run
- Any context the user provided about *why* the change was made (architecture decisions, feature goal, tradeoffs accepted)

**Dispatch in parallel** — issue all subagent calls in a single message. Do not wait for one to finish before starting the next.

#### Subagent dispatch template

```
You are a senior code reviewer. Review the uncommitted changes in
<REPO_PATH>.

## Context (provided by the author)
<CONTEXT_FROM_USER — why this change exists, what it tries to achieve,
any tradeoffs already accepted>

## Steps (execute ALL of these)

1. Run `git -C <REPO_PATH> diff --stat` for an overview.
2. Run `git -C <REPO_PATH> diff` and read the FULL diff.
3. Run `git -C <REPO_PATH> status` to see new untracked files.
4. Read the FULL content of every significantly changed file — do
   not review from the diff alone. The diff shows what was added;
   the file shows whether it fits.
5. Run the mandatory import-integrity audit for every changed source
   file. Read both the pre-change and current import blocks, validate
   removed and added imports against the full file, and use lint,
   type-check, or build evidence when available. Include a dedicated
   `Import integrity` section in the report.
6. If the change touched tests, run the test suite and report the
   pass/fail counts. If there are failures, determine whether they
   are pre-existing or introduced by this change (stash + re-run).
7. Compare sibling files: if a function was split into two paths
   (e.g. process vs process_streaming), diff them for logic that
   should have been shared but diverged.
8. Detect the project's architecture: read 2-3 existing files in
   the same directory/layer to learn the established patterns
   (naming, layering, DI style, error handling convention). Then
   check whether the new code follows those patterns. Check
   AGENTS.md / CLAUDE.md / CONTEXT.md / docs/adr/ for documented
   conventions and architecture decisions.

## Report — produce a markdown document with these six sections

### 1. Dead code
- Imports, methods, variables, types, parameters now unused.
- Call sites that became unreachable after the refactor.
- Test mocks that no longer match the code paths the tests exercise.

### 2. Placement & structure
- Are new types/classes/modules in the right file, or should they
  live elsewhere (e.g. streaming events in a schemas module vs the
  orchestrator)?
- Are abstractions extracted at the right boundary (too coarse =
  duplication; too fine = fragmentation)?
- Does the file organisation match the project's existing conventions?

### 3. Duplication & fragmentation
- How much code is duplicated between sibling paths (e.g. the
  streaming and non-streaming variants of the same operation)?
  Quantify: "~90% duplicated" or "~15 lines differ".
- Copy-pasted blocks that will drift when one path is fixed and the
  other is forgotten.
- Did the refactor fragment anything that was previously cohesive?

### 4. Architecture compliance

**Detect the project's architecture style first**, then check
whether the new code respects it. Look at directory structure, import
patterns in existing files, and any documented conventions
(`AGENTS.md`, `CONTEXT.md`, `docs/adr/`).

- **Layer violations** — does the new code skip layers or cross
  boundaries it shouldn't?
  Examples: UI component calling DB/repository directly; presentation
  importing infrastructure; route handler embedding business logic
  instead of delegating to a service/use-case; DTO leaking into the
  domain layer.
- **Dependency direction** — do new imports flow in the permitted
  direction (e.g. presentation → application → domain → infrastructure),
  or does the change introduce a reverse/circular dependency?
  Check: does a lower layer now import from a higher layer? Does a
  domain module import from infrastructure?
- **Pattern consistency** — does the new code follow the project's
  established patterns?
  If the project uses Repository pattern, does the new code bypass it
  with raw ORM/SQL calls? If it uses a service/use-case layer, does
  the new route handler embed logic that belongs there? If it uses
  dependency injection, does the new code construct dependencies
  inline instead?
- **Module cohesion** — does each changed module have a single,
  clear responsibility, or does the change mix concerns that were
  previously separated?
  Example: a route file that now contains business logic + parsing +
  persistence instead of just delegation. An orchestrator that now
  also defines wire-format types that belong in a schemas module.
- **Abstraction placement** — are new types/interfaces/enums defined
  where the project convention expects them (e.g. domain types in
  `schemas/`, wire types in `contract.ts`, error codes in
  `exceptions.py`), or were they dumped in the nearest file for
  convenience?
- **Naming / vocabulary** — does the new code use the project's
  domain language (from `CONTEXT.md` if it exists), or does it invent
  new terms that don't match the established vocabulary?
- **ADR compliance** — does the change contradict any recorded
  Architecture Decision in `docs/adr/`? Flag as a finding (the ADR
  may need updating, not the code).

### 5. Code quality audit
- Apply the mandatory check for new code comments above. Include every violation in the findings, even if the comment is the only issue. State the underlying problem or decision for discussion.
- Error handling: does the new path handle every error case the
  existing path handles? List missing cases.
- Resource leaks: unclosed streams, unreleased handles, orphaned
  timers/listeners, generators that could hang.
- Race conditions: shared mutable state across concurrent operations
  (asyncio.gather, Promise.all, goroutines, threads).
- Input validation: is the new path as strict as the old one?
- Type safety: loose annotations (object/any) that lose type checking.
- Protocol robustness: if the code parses a wire format (SSE, JSON,
  multipart), is it robust to malformed/partial input?

### 6. Risks
- What breaks if an external dependency behaves differently than
  expected (drops a header, ignores a flag, returns unexpected shape)?
- What happens if the connection drops mid-operation? Does the user
  get a clean error or a silent hang?
- Is billing / state mutation still correct? Could the change cause
  double-charging or lost updates?
- Backward compatibility: does the change break existing callers /
  clients / endpoints that are still in production?
- Deployment: is there a risk of proxy / CDN / platform behaviour
  breaking the change (e.g. SSE buffering, websocket timeouts)?

Tag each finding with a severity:
  CRITICAL — data loss, security hole, or broken core flow.
  HIGH    — likely bug, resource leak, or silent failure on a common path.
  MEDIUM  — maintainability hazard, missing edge case, or minor risk.
  LOW     — style, naming, or cosmetic.
  NIT     — subjective preference.

Include `file_path:line_number` for every finding. Be honest — do
not rubber-stamp. If the code is genuinely clean in a dimension,
say "No issues found" for that dimension and move on.
```

### Phase 3 — Synthesise

**Goal:** one unified report, not N disconnected subagent outputs.

Collect each subagent's findings. Then:

1. **De-duplicate.** Cross-repo findings often overlap (e.g. the FE review flags "no AbortController" and the BE review flags "stream can hang"). Merge these into a single finding that names both sides.

2. **Cross-reference.** A finding in repo A may have a root cause or fix in repo B. Stitch them together:
   > "CRITICAL — Stream never cancelled. FE `AITeacherClient.tsx:600` has no AbortController; BE `conversation.py:550` has no server-side cancellation. Fix: FE aborts on unmount; BE should also handle client-disconnect."

3. **Rank by blast radius.** Order CRITICAL/HIGH findings by how many users / requests they affect, not just severity. A HIGH that only fires on an error path is less urgent than a HIGH on every request.

4. **Verify against baseline.** For each "test failure" finding, confirm it is not pre-existing (from Phase 1 baseline). Mark pre-existing failures as `[pre-existing]` so the user does not waste time chasing them.

### Phase 4 — Present

Output the report as a structured markdown document:

```
## Audit summary

<N> repos reviewed, <M> findings (<X> CRITICAL, <Y> HIGH, ...).

### CRITICAL
- [**CRITICAL**] <title> — `file:line` — <one-line description>. Fix: <suggestion>.

### HIGH
...

### MEDIUM
...

### Cross-cutting risks
...

### Pre-existing issues (not introduced by this change)
...
```

Then ask: "Want me to fix the CRITICAL/HIGH findings?"

**Do not start fixing until the user confirms.** The report is the deliverable; fixes are a separate decision.

## Severity rubric

| Tag | Meaning | Example |
|-----|---------|---------|
| CRITICAL | Data loss, security hole, broken core flow, or deadlocks | Stream never cancelled → setState on unmounted component |
| HIGH | Likely bug, resource leak, or silent failure on a common path | JSON.parse without try/catch → one malformed chunk kills the stream |
| MEDIUM | Maintainability hazard, missing edge case, architecture drift, or minor risk | ~90% code duplication between two sibling routes; route handler bypassing service layer |
| LOW | Style, naming, or cosmetic | Dead parameter that no caller passes |
| NIT | Subjective preference | `_TeachStreamMeta` could live in provider file |

## Iron rules

1. **Always establish the baseline before blaming the change.** `git stash && <test-cmd> && git stash pop`. Pre-existing failures are noise.
2. **Never review from the diff alone.** Read the full file. The diff shows what was added; the file shows whether it fits.
3. **Every finding cites `file:line`.** No vague "the streaming code has a problem".
4. **Compare siblings.** If the change split one path into two (sync/streaming, old/new), diff them explicitly for drift.
5. **Detect the architecture before judging it.** Read 2-3 existing files in the same layer to learn the project's conventions, THEN check whether the new code follows them. Do not apply generic "best practices" that contradict the project's established style.
6. **Distinguish change-introduced from pre-existing.** Tag the latter `[pre-existing]`.
7. **Don't rubber-stamp.** If a dimension is clean, say "No issues found" — don't invent filler.
8. **Report is the deliverable.** Ask before fixing. The user decides what to act on.

## Common pitfalls

| Pitfall | Fix |
|---------|-----|
| Subagent returns empty / truncated | Re-dispatch with a shorter, more structured prompt. Remind the agent: "Output a full report — do NOT return an empty message." |
| Reviewer blames the change for pre-existing test failures | Always run `git stash && test && stash pop` to baseline. Tag pre-existing as `[pre-existing]`. |
| Reviewer invents findings to seem thorough | "No issues found" is a valid and preferred answer for a clean dimension. State this in the prompt. |
| Findings lack `file:line` | Reject the report and re-request with explicit "Include `file_path:line_number` for every finding." |
| Cross-repo interaction missed | Phase 3 synthesise step must explicitly look for FE↔BE, client↔server root-cause links. |
| Reviewer summarises instead of auditing | The prompt says "review", not "summarise what changed". Emphasise: find problems, don't narrate the diff. |

## Adapting to project context

- **If `AGENTS.md` / `CLAUDE.md` exists:** read it for project-specific conventions (testing commands, lint rules, architecture decisions). Feed the relevant conventions into the subagent prompt so it checks compliance.
- **If `CONTEXT.md` exists (domain glossary):** pass domain terms to the subagent so it uses the right vocabulary in findings.
- **If `docs/adr/` exists:** check whether the change contradicts any recorded decision. Flag contradictions as a finding, not a violation — the ADR may need updating.
- **If the project has a lint/typecheck command:** ask the subagent to run it and report results.
