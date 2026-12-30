---
name: subagent-driven-development
description: Execute an implementation plan task-by-task with a fresh implementer subagent per task, a spec+quality review after each, a fix loop until clean, and a broad whole-branch review at the end. Use when a written plan has mostly independent tasks and quality matters more than raw speed. Not for tightly coupled tasks sharing mutable state, and not a substitute for user decisions.
---

# 子代理驅動開發（新鮮脈絡＋逐任務審查）

Source: obra/superpowers (MIT, 345,615 stars, updated 2026-12-30; checked 2026-12-30). Learned as a self-written method summary after safety scan; upstream installer/hooks were NOT run, no keys requested. Adapted: upstream's "never pause to check in / rulings not stalls" is NOT adopted where a decision belongs to the user — those still go through the user's confirmation channel; only plan-internal ambiguities get a recorded ruling.

## Core Loop
Fresh implementer per task + review after each task + broad final review. Subagents get exactly the context you construct for them — never your session history — which keeps them focused and preserves the coordinator's context for coordination.

## Setup
- Confirm the plan exists and tasks are mostly independent; tightly coupled tasks go inline instead.
- Keep a ledger: task list, status, and every ruling recorded as `Ruling: <decision> — <why> — <cost if wrong>` so rework is visible and undoable.
- Pick model/effort per task by difficulty, not one size for all.

## Task Loop
1. **Dispatch**: brief is self-contained — goal, files in scope, constraints, acceptance criteria, what not to touch.
2. **Handle the report**: read what was actually done and the evidence, not just the claim. A "done" without inspectable output is not done.
3. **Review the task**: two lenses, separately — spec compliance (built what was asked, nothing extra) and code quality (clear, tested, no scope creep).
4. **Fix loop**: findings go back to a fixer with the exact finding; re-review only the changed scope; repeat until clean or escalate with the stuck point named.
5. **Complete the task**: mark the ledger only after review passes; commit as its own save point.

## Stops That Still Stop
Irreversible/destructive operations, security-sensitive actions, side effects outside the worktree (merge, push to a shared branch, publish), and a plan so broken every path is a guess. In this workspace, anything needing the user's decision also stops and goes to the user with options — never silently ruled away.

## Final Review
After all tasks pass individually, one broad whole-branch review checks cross-task consistency: naming, duplicated logic, integration seams, and whether the whole still matches the spec's intent. Per-task green does not imply whole-branch green.

## Verification
- [ ] Each task had a fresh, self-contained brief and a spec+quality review
- [ ] Fix loop closed every finding or named the stuck point
- [ ] Ledger shows status and rulings; user-owned decisions were not self-ruled
- [ ] Whole-branch review ran after the last task, not instead of per-task reviews
