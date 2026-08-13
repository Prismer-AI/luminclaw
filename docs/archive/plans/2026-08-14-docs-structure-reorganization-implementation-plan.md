# Documentation Structure Reorganization Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Reorganize current documentation by responsibility, consolidate every historical document under `docs/archive/`, and align developer and agent guidance with the new structure.

**Architecture:** Keep `docs/README.md` as the only top-level document. Place current contracts under `reference/`, implementation explanations under `architecture/`, dated engineering evidence under `operations/`, and all completed analyses/plans/assets under `archive/`. Update only navigation and guide content; runtime behavior remains unchanged.

**Tech Stack:** Markdown, Git renames, TypeScript type checking, shell-based link validation.

---

### Task 1: Move current references into responsibility directories

**Files:**
- Move: `docs/API.md` → `docs/reference/API.md`
- Move: `docs/DUAL_LOOP_ARCHITECTURE.md` → `docs/architecture/DUAL_LOOP_ARCHITECTURE.md`
- Move: `docs/MEMORY.md` → `docs/architecture/MEMORY.md`
- Move: `docs/TOOL_COMPLETION_INVARIANTS.md` → `docs/architecture/TOOL_COMPLETION_INVARIANTS.md`
- Move: `docs/PROJECT_STATUS.md` → `docs/operations/PROJECT_STATUS.md`
- Move: `docs/TEST_COVERAGE.md` → `docs/operations/TEST_COVERAGE.md`

- [x] **Step 1: Create target directories and move files with Git**

Run:

```bash
mkdir -p docs/reference docs/architecture docs/operations
git mv docs/API.md docs/reference/API.md
git mv docs/DUAL_LOOP_ARCHITECTURE.md docs/architecture/DUAL_LOOP_ARCHITECTURE.md
git mv docs/MEMORY.md docs/architecture/MEMORY.md
git mv docs/TOOL_COMPLETION_INVARIANTS.md docs/architecture/TOOL_COMPLETION_INVARIANTS.md
git mv docs/PROJECT_STATUS.md docs/operations/PROJECT_STATUS.md
git mv docs/TEST_COVERAGE.md docs/operations/TEST_COVERAGE.md
```

Expected: `docs/` top-level Markdown files contain only `README.md`.

- [x] **Step 2: Confirm content preservation**

Run `git status --short` and confirm all six files are reported as moves or as delete/add pairs whose contents remain intact.

### Task 2: Consolidate historical plans under the archive

**Files:**
- Move: `docs/archive/superpowers/plans/*` → `docs/archive/plans/`
- Move: `docs/superpowers/plans/2026-08-14-docs-refresh-and-archive.md` → `docs/archive/plans/`
- Modify: `docs/archive/README.md`

- [x] **Step 1: Flatten archived plans**

Move the 17 historical plan/measurement files from `docs/archive/superpowers/plans/` into `docs/archive/plans/`. Stop if any basename already exists; never overwrite an archive record.

- [x] **Step 2: Archive the completed refresh plan**

Move `2026-08-14-docs-refresh-and-archive.md` into `docs/archive/plans/`. The design and this implementation plan already live in the final archive location.

- [x] **Step 3: Update the archive inventory**

Change the archive table to use `plans/`, record the final plan count, and state that design/implementation records are archived when their work is complete.

### Task 3: Repair live documentation navigation

**Files:**
- Modify: `docs/README.md`
- Modify: `docs/reference/API.md`
- Modify: `docs/architecture/DUAL_LOOP_ARCHITECTURE.md`
- Modify: `docs/architecture/MEMORY.md`
- Modify: `docs/architecture/TOOL_COMPLETION_INVARIANTS.md`
- Modify: `docs/operations/PROJECT_STATUS.md`
- Modify: `docs/operations/TEST_COVERAGE.md`

- [x] **Step 1: Rewrite the documentation index**

Point the current-document table at `reference/`, `architecture/`, and `operations/`. Remove the live `superpowers/plans` reference and link maintenance history to `archive/plans/`.

- [x] **Step 2: Recalculate cross-document relative links**

Use these mappings:

```text
architecture -> reference:  ../reference/
architecture -> operations: ../operations/
architecture -> archive:    ../archive/
operations   -> reference:   ../reference/
operations   -> architecture: ../architecture/
```

Keep same-directory links as `./FILE.md`.

- [x] **Step 3: Search for stale live paths**

Run:

```bash
rg -n 'docs/superpowers|archive/superpowers|\]\(\./(API|PROJECT_STATUS|DUAL_LOOP_ARCHITECTURE|MEMORY|TEST_COVERAGE|TOOL_COMPLETION_INVARIANTS)\.md' docs --glob '!archive/**'
```

Expected: no stale matches.

### Task 4: Align developer and agent guidance

**Files:**
- Modify: `CLAUDE.md`
- Create: `AGENTS.md`
- Modify: `templates/base/AGENTS.md`
- Modify: `README.md`
- Modify: `src/task/message-queue.ts`
- Modify: `tests/capability/dual-loop-capabilities.test.ts`

- [x] **Step 1: Rewrite `CLAUDE.md` as a stable developer entry**

Document the current TypeScript/Rust/Embedded surfaces, source directories, loop modes, configuration categories, and verified commands. Link detailed facts to `docs/README.md`; do not copy volatile test totals or wire schemas.

- [x] **Step 2: Add root `AGENTS.md`**

Define repository navigation, authoritative docs, safe editing rules, archive lifecycle, and proportional verification. Explicitly distinguish this file from `templates/base/AGENTS.md`.

- [x] **Step 3: Refresh the runtime template**

Keep `templates/base/AGENTS.md` focused on end-user agent behavior: cite sources, use tools, verify results before claiming completion, ask before destructive actions, disclose unavailable capabilities, and clarify ambiguous requests.

- [x] **Step 4: Repair external path references and stale examples**

Update root `README.md` to `docs/reference/API.md`, import FileMemoryBackend from the package root, and construct `MemoryStore` with a backend instance. Update the two source/test comments to `docs/archive/plans/<existing-file>.md`. Do not change executable code.

### Task 5: Verify and record completion

**Files:**
- Modify: `docs/archive/plans/2026-08-14-docs-structure-reorganization-implementation-plan.md`

- [x] **Step 1: Verify tree and archive counts**

Confirm the only top-level Markdown file in `docs/` is `README.md`, no `docs/superpowers` or `docs/archive/superpowers` files remain, and archive counts match the inventory.

- [x] **Step 2: Verify all Markdown relative links**

Run a local link checker over root Markdown files, `templates/**/*.md`, and `docs/**/*.md`. Expected: zero missing relative targets.

- [x] **Step 3: Run repository checks**

Run:

```bash
git diff --check
npm run typecheck
```

Expected: both exit 0.

- [x] **Step 4: Review scope and rename preservation**

Confirm runtime source changes are limited to comment paths, template changes contain no repository-maintenance instructions, generated directories remain ignored, and historical files were not deleted or overwritten.

- [x] **Step 5: Mark every completed checkbox**

Update this plan only after its corresponding command or content review succeeds.
