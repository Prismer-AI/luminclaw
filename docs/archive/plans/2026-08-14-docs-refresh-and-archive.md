# Documentation Refresh and Archive Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make `docs/` accurately describe the repository at commit `9f1bf56`, expose verified limitations, and separate current reference material from historical design and implementation records.

**Architecture:** `docs/README.md` becomes the navigation and lifecycle-policy entry point, while `docs/PROJECT_STATUS.md` records the dated audit evidence and prioritized gaps. Current API, architecture, memory, testing, and invariant references stay at the top level; superseded analyses, completed plans, measurements, and unused brand assets move under `docs/archive/` without deleting history.

**Tech Stack:** Markdown, TypeScript 5, Vitest 3, Rust/Cargo, shell-based link and build verification.

---

### Task 1: Establish the documentation information architecture

**Files:**
- Create: `docs/README.md`
- Create: `docs/PROJECT_STATUS.md`
- Create: `docs/archive/README.md`

- [x] **Step 1: Create the top-level documentation index**

List each current reference document, its authority and update trigger. State that archived files are historical evidence rather than current contracts.

- [x] **Step 2: Write the dated project-status audit**

Record commit/version/runtime scope, source layout, validation results from 2026-08-14, capability boundaries, risk-ranked findings, documentation drift, and recommended next actions. Every material claim must name the source file or command that supports it.

- [x] **Step 3: Define the archive policy and inventory**

Document the archive categories, original paths, archive reason, and rule that archived files are not maintained for current correctness.

### Task 2: Archive superseded analysis and completed execution records

**Files:**
- Move: `docs/01-agent-loop-analysis.md` through `docs/06-improvement-roadmap.md` → `docs/archive/analysis/`
- Move: `docs/2026-03-26-dual-loop-v2-design.md` → `docs/archive/analysis/`
- Move: the 17 pre-2026-08-14 files in `docs/superpowers/plans/` → `docs/archive/superpowers/plans/`
- Move: `docs/luminlogo.png`, `docs/luminpulse logo.svg` → `docs/archive/assets/`

- [x] **Step 1: Move historical files with `git mv`**

Preserve filenames and Git history. Leave the current refresh plan in `docs/superpowers/plans/`.

- [x] **Step 2: Repair live references to moved files**

Update current-document links to their new archive locations. Leave literal paths inside archived measurement records unchanged when they describe the historical execution environment.

### Task 3: Correct the external and programmatic API reference

**Files:**
- Modify: `docs/API.md`

- [x] **Step 1: Reconcile HTTP routes with `src/server.ts`**

Document `/`, `/health`, `/v1/tools`, `/v1/chat`, `/v1/artifacts`, `/v1/tasks`, task lookup, cancel and resume, including current status/error behavior and single-versus-dual semantics.

- [x] **Step 2: Split WebSocket wire events from internal EventBus events**

Document only the event types actually forwarded by `handleWebSocket`. Explicitly note that `task.*`, `thinking.delta`, `iteration.start`, `tool.progress`, `memory.accessed`, and the background dual-loop `chat.final` are currently internal events and are not forwarded by the gateway switch.

- [x] **Step 3: Correct IPC and library examples**

Use the actual `EventBus.subscribe(handler)` signature, the actual `runAgent(): Promise<void>` behavior, current root exports, and the `@prismer/agent-core/embedded` factory contract.

### Task 4: Refresh architecture, memory, tests, and invariants

**Files:**
- Modify: `docs/DUAL_LOOP_ARCHITECTURE.md`
- Modify: `docs/MEMORY.md`
- Modify: `docs/TEST_COVERAGE.md`
- Modify: `docs/TOOL_COMPLETION_INVARIANTS.md`

- [x] **Step 1: Remove stale dual-loop contradictions**

Update revision/test counts and implemented planning behavior; remove already-implemented task polling and response fields from future work; add the embedded runtime boundary and the concurrent shared-state limitation.

- [x] **Step 2: Correct memory ownership and parity claims**

Point the Node file backend to `src/memory-file-backend.ts`, show the required `new MemoryStore(new FileMemoryBackend(workspaceDir))` construction, and state that TypeScript currently ignores tag filters while Rust implements them despite declaring `tag_filtering: false`.

- [x] **Step 3: Replace static test totals with a reproducible snapshot**

Record `679 passed / 58 skipped` across 65 Vitest files, the Rust `618 passed / 1 ignored / 1 environment-sensitive failure` result, typecheck/build results, embedded bundle size, credentials/flags required for skipped suites, and the absence of a measured coverage percentage.

- [x] **Step 4: Align ordering invariants with current partitioned execution**

Describe concurrent batches only for tools that opt into `isConcurrencySafe`, serial execution otherwise, event collection/yield timing, abort result synthesis, and the tests that cover these behaviors.

### Task 5: Verify the reorganized documentation and repository state

**Files:**
- Modify: `docs/superpowers/plans/2026-08-14-docs-refresh-and-archive.md`

- [x] **Step 1: Check links and stale paths**

Run a local Markdown-link checker script over `README.md`, `ROADMAP.md`, and `docs/**/*.md`; expect zero missing relative targets. Search live docs for old `docs/superpowers/plans/2026-04-*` paths and stale test totals.

- [x] **Step 2: Re-run proportional build verification**

Run `npm run typecheck`, `npm test -- --reporter=dot`, and `npm run build:embedded`; expect the same successful results captured in `PROJECT_STATUS.md`. Run the Rust suite with only the known environment-sensitive assertion filtered and expect all remaining tests to pass.

- [x] **Step 3: Review the final diff**

Confirm only documentation paths changed, archived files are preserved as renames, generated `dist/`, `node_modules/`, `rust/target/`, and `workspace/` remain ignored, and no user changes were overwritten.

- [x] **Step 4: Mark this plan complete**

Check every completed step only after its command or content review succeeds.
