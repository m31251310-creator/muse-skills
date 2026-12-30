---
name: using-git-worktrees
description: Ensure feature work happens in an isolated git worktree — detect existing isolation first (including the submodule trap), prefer native platform tools, fall back to manual git worktree only with consent, then set up the project and verify a clean test baseline before touching code. Use when starting feature work or executing a plan that should not disturb the current checkout.
---

# Git Worktree 隔離工作區（先偵測、再建立）

Source: obra/superpowers (MIT, 345,615 stars, updated 2026-12-30; checked 2026-12-30). Learned as a self-written method summary after safety scan; upstream installer/hooks were NOT run, no keys requested.

## Core Principle
Detect existing isolation first, then native tools, then manual git. Never fight the harness, and never nest a worktree inside a worktree.

## Step 0: Detect Existing Isolation
Compare `git rev-parse --git-dir` with `--git-common-dir` (resolved to absolute paths), note the current branch and `HEAD`:
- Different dirs → already in a linked worktree; skip creation, report branch state (detached HEAD means branch creation is needed at finish time).
- Submodule guard first: if `git rev-parse --show-superproject-working-tree` returns a path, you are in a submodule, not a worktree — treat as a normal checkout.
- Same dir → normal checkout. If no standing preference is recorded, ask consent before creating a worktree; honor a declared preference without re-asking, and work in place if declined.

## Step 1: Create the Isolated Workspace
1. **Native tools first** when the platform provides them — they manage placement, branch naming, and cleanup.
2. **Manual fallback**: `git worktree add <path> -b <branch>` in a sibling directory (never inside the repo), named for the task. Check the target path and branch name do not already exist before adding.

## Step 2: Project Setup
A fresh worktree has no installed dependencies or local config. Run the project's own setup (install deps, copy example env without secrets, build generated files) using its documented commands — do not invent setup steps or copy credential files into the worktree.

## Step 3: Verify Clean Baseline
Run the test suite (or the project's smoke check) before any change and record the result. A baseline that is already red must be reported as pre-existing, so later failures are attributable to your change, not inherited silently.

## Rules
- One worktree per task/branch; parallel agents each get their own, never share one checkout.
- Uncommitted files in a worktree exist nowhere else — cleanup decisions about them belong to the owner (see finishing-a-development-branch).
- Remove the worktree only after the branch is integrated or explicitly discarded.

## Verification
- [ ] Isolation detected (worktree vs submodule vs normal) before creating anything
- [ ] Native tool used, or manual fallback with consent and a sibling path
- [ ] Project setup ran from documented commands, no secrets copied in
- [ ] Baseline test result recorded before the first change
