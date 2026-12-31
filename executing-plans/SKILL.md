---
name: executing-plans
description: Execute an implementation plan inline, task by task in the current session — isolated branch/worktree first, a ledger file as durable memory across compaction, TDD per step with Expected outputs compared, deviations recorded as rulings, a completion contract with evidence per task, and one fresh-context whole-branch review at the end. Use when the owner chose inline execution or no subagent tool is available.
---

# 執行實作計畫（帳本記憶＋逐任務證據）

Source: obra/superpowers (MIT, 346,164 stars, updated 2026-12-31; checked 2026-12-31). Learned as a self-written method summary after safety scan; upstream installer/hooks/scripts were NOT run, no keys requested. Upstream's "never pause to check in / decide conflicts yourself" is NOT adopted wholesale: irreversible, destructive, security-sensitive, or externally visible steps still stop for the owner's explicit approval, as do the user's own confirmation gates.

## Core Principle
The plan already did the thinking. Execute it exactly, prove each step with a test you watched fail and then pass, and leave a record that survives your own forgetting. Inline execution trades per-task fresh contexts for one context plus one reviewer at the end; the brief is the spec, the ledger is your memory, TDD is the per-task gate, the final reviewer is the second pair of eyes.

## Setup
- **Never on main**: check the current branch first; if it is main/master, create a branch or isolated worktree before touching any file. "Execute the plan" is a request to do the work, not consent to land it on main. Name the branch in the final message.
- **Ledger file, not just todos**: conversation memory does not survive compaction, and an executor that loses its place re-implements tasks whose commits already exist. Keep a progress ledger whose first line names the plan file; tasks with a completion line are DONE — trust the ledger and `git log` over recollection. A ledger naming a different plan is another plan's record: leave it.
- Read the plan and its spec (the spec is the authority; conflicts inside the plan resolve against it). A plan with no reachable spec gets a ledger note — rulings without one are provisional.
- **Pre-flight interface scan**: for every task consuming what an earlier task produces, one ledger row (producer vs consumer, what you found); tasks sharing nothing get no row. Resolve conflicts against the spec and record the ruling beside its row before Task 1.

## Task Loop
1. Read the task brief in full every time — what you remember is a summary; the brief has the exact values, signatures, and test cases. Record BASE (the commit the task range is cut from), never `HEAD~1`.
2. Work steps in RED→GREEN order. Watching the test fail is a step, not a formality — a test that passes before the implementation exists is a finding about the test.
3. Every command step has an Expected output: run it, read it, compare. Three outcomes:
   - Matches → next step.
   - Code is wrong → systematic debugging; never patch the symptom to make output match.
   - Plan is wrong (contradicts spec, interface mismatch, impossible command) → smallest change that satisfies the spec, recorded in the ledger as a ruling with why and what it costs if wrong. Deviating without a ledgered ruling is a decision made in secret.
4. Redirect long test output to a file and read the tail; bookkeeping rides along with work (ledger append in the same call as the commit), never a call of its own.

## Completion Contract (per task, with evidence in this session)
- Every test the brief names exists, ran, and its output was read.
- The final test run for the task passed, with command, exit status, and summary line recorded in the ledger completion line (commits base..head, test command → result, log file).
- Every Expected line was compared against real output.
- Every deviation has a ruling line in the ledger.
A failing run records nothing; the task is not complete.

## Stop Conditions (only these, but always these)
Irreversible or destructive operations; security-sensitive actions; side effects outside the worktree that norms say to ask about first (merge, push to a shared branch, publish); a plan so broken every path forward is a guess. Plus any confirmation gate the owner has set. For those, stop and ask — with the evidence and options, not a bare stall.

## Final Whole-Branch Review
- Finish the plan's closing sections first (they are in no task brief); run every check they name.
- One fresh-context reviewer on the most capable available model checks the whole branch — this is the one fresh context inline execution buys; do not skip it or replace it with your own read of the diff. Give it the review package (merge-base..HEAD), plan and spec paths, the Review Focus list verbatim, and the ledger's ruling lines. Without a subagent tool, do a separate self-review pass and say so plainly — weaker, and the owner decides if it is enough.
- Re-grade findings by effect on a person using the software, not by whether the spec names the input. Critical/Important enter ONE fix pass, each fix verified by a test that failed first, then the whole suite green; record each fix in the ledger. Minor findings go to the ledger as deferred and to the final message — never into the fix pass. A finding you decline to fix is a ruling with why and cost if wrong. No second fix pass, no re-review dispatch.
- Collect every ruling and deferred minor into the final message, exhaustive and in order — that is the only place decisions taken on the owner's behalf reach them. Then hand off to finishing-a-development-branch.

## Verification
- [ ] Branch/worktree isolated before first edit; branch named in final message
- [ ] Ledger created with plan identity; completed tasks never redone after compaction
- [ ] Each step's Expected compared; deviations ledgered as rulings with cost if wrong
- [ ] Per-task completion contract met with recorded test evidence
- [ ] Fresh-context whole-branch review done; one fix pass; rulings/minors reported exhaustively
