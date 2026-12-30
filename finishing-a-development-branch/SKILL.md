---
name: finishing-a-development-branch
description: Close out a completed branch safely — verify the full test suite, detect the environment (worktree, detached HEAD, base branch), present integration options (merge locally, push and open a PR, keep as-is, discard only on explicit instruction), execute the chosen one, verify tests on the merged result, then clean up. Never delete never-committed files on your own authority.
---

# 開發分支收尾（驗證→選項→執行→清理）

Source: obra/superpowers (MIT, 345,615 stars, updated 2026-12-30; checked 2026-12-30). Learned as a self-written method summary after safety scan; upstream installer/hooks were NOT run, no keys requested.

## Core Principle
Verify tests → detect environment → present options → execute the choice → clean up. In that order; the menu comes after a green suite, not before.

## Never-Committed Files Are Not Yours to Delete
Anything `git status --porcelain` lists exists nowhere else — not on a branch, not in history, not recoverable. "Clean up", "remove the worktree", and "delete the branch" do not cover these files; only the owner's answer about these specific files does. No answer (skipped question, non-interactive run) means **keep them**: leave files and worktree in place, finish the rest, and end with the file list and the question.

## Steps
1. **Verify tests**: run the project's full suite. Failures → report them and stop; do not present integration options over a red suite.
2. **Detect environment**: worktree or normal checkout (`--git-dir` vs `--git-common-dir`), current branch or detached HEAD, and capture the worktree path before any directory change. List worktree-only files; their presence blocks cleanup, not integration.
3. **Determine base branch**: the branch this work merges into (from the plan/PR target or repo default) — confirm, do not assume `main`.
4. **Present options**: merge locally / push and create a PR / keep as-is. Discard is never a default option; it happens only on explicit instruction naming the work.
5. **Execute the choice**:
   - Merge locally: merge first, verify success, then run tests on the merged result before removing anything.
   - Push + PR: from a detached HEAD, name the new remote branch explicitly (`git push origin HEAD:refs/heads/<name>`).
   - Keep as-is: report branch, path, and state so it can be resumed.
6. **Cleanup**: remove the worktree and branch only after integration is verified and no never-committed files remain undecided.

## Rules
- Tests green on the branch is not tests green after merge — re-verify on the merged result.
- A failed merge or test run stops cleanup; the worktree stays as evidence and recovery point.
- Report exactly what was merged/pushed/kept/discarded, with branch names and paths.

## Verification
- [ ] Full suite green before options were presented
- [ ] Environment and base branch detected, not assumed
- [ ] Owner chose the integration path; discard only on explicit instruction
- [ ] Tests re-verified on the merged result; never-committed files untouched without an answer
