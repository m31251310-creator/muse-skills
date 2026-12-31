---
name: requesting-code-review
description: Dispatch a fresh-context code reviewer at the moments review pays — after a major feature, before merge, when stuck, before refactoring, after a complex bug fix — handing it precisely crafted context (description, plan/requirements, base and head SHAs), never your session history, then acting on findings by severity. Use when completing tasks or before merging to verify work meets requirements.
---

# 請求程式碼審查（新鮮脈絡、精準上下文）

Source: obra/superpowers (MIT, 346,164 stars, updated 2026-12-31; checked 2026-12-31). Learned as a self-written method summary after safety scan; upstream installer/hooks were NOT run, no keys requested.

## Core Principle
Review early, review often. The reviewer gets precisely crafted context for evaluation — never your session's history. That keeps the reviewer on the work product, not your thought process, and keeps the diff and evaluation in its context instead of burning the coordinator's window needed to keep driving the work.

## When to Request
- **Mandatory**: after completing a major feature; before merging to the main branch.
- **Optional but valuable**: when stuck (fresh perspective); before refactoring (baseline check); after fixing a complex bug.
- Do not double-review: if the execution method already reviews per task (subagent-driven) or ends with a whole-branch review (executing-plans), follow those steps instead of adding your own review after each task.

## How to Request
1. Get the exact range: BASE_SHA (merge-base with the target branch, or the commit the work started from) and HEAD_SHA. Never guess the range from memory.
2. Dispatch a reviewer (subagent or another agent) with exactly four things: a brief description of what was built, the plan or requirements it should satisfy, BASE_SHA, and HEAD_SHA. Add the plan's Review Focus list verbatim if one exists, and any ledgered rulings the reviewer should weigh.
3. Specify the model explicitly when the tool allows — an omitted model inherits the session's, which may not be the most capable; review is a judgment task.

## Acting on Feedback
- Critical issues: fix immediately.
- Important issues: fix before proceeding.
- Minor issues: note for later (ledger/deferred list), do not silently drop.
- Reviewer wrong: push back with technical reasoning and code/tests that prove it works; request clarification where the finding is ambiguous. Valid technical feedback is never argued with just because it is inconvenient.
- Re-grade by effect: a finding labeled Minor because the spec was silent may still be Important for the person using the software. Severity labels are advice; the gate is yours.

## Red Flags
- Skipping review because "it's simple".
- Reviewing the diff inline yourself instead of dispatching — same author, same blind spots, and it burns coordinator context.
- Handing the reviewer your whole session history "so it understands".
- Ignoring Critical issues, or proceeding with unfixed Important issues.
- Treating a reviewer's silence on an area as approval of that area.

## Verification
- [ ] Review requested at a mandatory moment (major feature done / pre-merge), not skipped for simplicity
- [ ] Reviewer got description + requirements + exact BASE/HEAD SHAs, not session history
- [ ] Findings acted on by severity; minors recorded, not dropped
- [ ] Pushback, where used, carried technical reasoning and proof
