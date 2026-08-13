# Branch Governance Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Establish protected `feature/* → develop → main` development flow with staged GitHub Actions checks and synchronized repository guidance.

**Architecture:** Feature branches run fast TypeScript validation before PR merge into develop. Develop runs the broader TypeScript/Embedded/package/Rust matrix and is the only valid source for main release PRs. GitHub branch protection requires the corresponding uniquely named checks and blocks direct pushes, force-pushes, and deletion.

**Tech Stack:** Git, GitHub CLI/API, GitHub Actions, Node.js 20, Vitest, Cargo.

---

### Task 1: Add staged CI workflows

**Files:**
- Create: `.github/workflows/feature-ci.yml`
- Create: `.github/workflows/integration-ci.yml`

- [x] **Step 1: Add Feature CI**

Create a workflow named `Feature checks` for pushes to `feature/**` and pull requests into develop. Add jobs named `feature-source-policy` and `feature-typescript`; the source job accepts only heads beginning `feature/`, while TypeScript runs `npm ci`, typecheck, and default Vitest on Node 20.

- [x] **Step 2: Add Integration CI**

Create a workflow named `Integration checks` for pushes to develop and pull requests into main. Add jobs named `integration-source-policy`, `integration-typescript`, and `integration-rust`; require a develop head for main PRs, run the full TypeScript/Embedded/npm-pack sequence, and run Cargo with only the documented unreachable-network case filtered.

- [x] **Step 3: Validate workflow structure locally**

Parse both files with Ruby's standard YAML parser and assert their job keys and branch triggers. Run the local commands represented by both workflows before pushing.

### Task 2: Document the branch workflow

**Files:**
- Modify: `CLAUDE.md`
- Modify: `AGENTS.md`
- Modify: `docs/archive/plans/2026-08-14-branch-governance-design.md`

- [x] **Step 1: Update `CLAUDE.md`**

Add a Branch Workflow section with branch roles, branch creation from develop, PR destinations, validation scope, and release promotion. State that direct pushes to develop/main are protected.

- [x] **Step 2: Update root `AGENTS.md`**

Add enforceable agent rules: begin work from updated develop, use `feature/<topic>`, run feature checks, PR to develop, and never bypass protected checks or push directly to long-lived branches.

- [x] **Step 3: Finalize the design status**

After remote verification succeeds, change the design status from `待实施` to `已实施`.

### Task 3: Create and publish branches

**Files:** Git refs and remote branches only.

- [x] **Step 1: Commit CI and guide changes on the current feature work**

Run local Feature CI commands, commit the workflows/guides/plan, then rename `OOXXXXOO/lumin` to `feature/docs-reorganization`.

- [x] **Step 2: Create and push develop from main**

Create local develop at `main` (`9f1bf56`) and push it to origin with upstream tracking. Do not move main.

- [x] **Step 3: Push the feature branch**

Push `feature/docs-reorganization` to origin and set upstream.

### Task 4: Validate and merge the first feature PR

**Files:** GitHub pull request and develop branch.

- [x] **Step 1: Open the PR**

Create `feature/docs-reorganization → develop` with a summary of the documentation structure, agent guides, CI, and branch governance.

- [x] **Step 2: Wait for Feature CI**

Use `gh pr checks --watch`; require both `feature-source-policy` and `feature-typescript` to succeed. Do not bypass failures.

- [x] **Step 3: Protect develop**

Configure classic branch protection with strict required checks, required PRs, linear history, conversation resolution, admin enforcement, and force-push/deletion disabled.

- [x] **Step 4: Squash merge and clean the feature branch**

Squash merge the PR, switch the worktree to develop, fast-forward from origin, then delete the merged local and remote feature branch.

### Task 5: Validate develop and protect main

**Files:** GitHub Actions runs, repository settings, main branch protection.

- [x] **Step 1: Wait for Integration CI on develop**

Require `integration-typescript` and `integration-rust` to pass on the merged develop commit. The source-policy job is intentionally skipped on a push event.

- [x] **Step 2: Protect main**

Require strict `integration-source-policy`, `integration-typescript`, and `integration-rust` checks plus PRs, linear history, conversation resolution, admin enforcement, and force-push/deletion disabled.

- [x] **Step 3: Enable automatic head-branch deletion**

Set repository `delete_branch_on_merge=true`; keep main as the default branch and do not create a release PR or npm publication.

### Task 6: Verify final local and remote state

**Files:**
- Modify: `docs/archive/plans/2026-08-14-branch-governance-implementation-plan.md`

- [x] **Step 1: Inspect remote branches and protections**

Verify main/develop SHAs, default branch, required checks, PR requirement, admin enforcement, linear history, conversation resolution, and force-push/deletion settings via `gh api`.

- [x] **Step 2: Verify local state**

Confirm the current branch is clean develop, main remains at `9f1bf56`, and the completed feature is absent locally and remotely.

- [x] **Step 3: Mark the design and plan complete**

Commit the final status updates to develop through a follow-up feature branch and the same protected PR flow; do not push directly to develop.
