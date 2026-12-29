---
name: gstack-review
description: Pre-landing review and ship-evidence loop — review everything on the branch including uncommitted work, fix only bugs that can be proven, ask when a fix is a design choice, and open the PR stating what was tested and how to undo. Use when a branch has changes ready for review or shipping, especially when tests pass but nobody has checked what the tests actually prove. Not for implementing features or merging.
---

# 落地前審查與出貨證據（只修可證明的 bug）

Source: garrytan/gstack (MIT, 146,242 stars, updated 2026-12-29; checked 2026-12-29). Learned as a self-written method summary after safety scan; upstream setup script, Bun install, command-guard/timeline hooks, telemetry, and second-model code sharing were NOT adopted or run, no keys requested. Complements code-review-and-quality (five-axis review) and receiving-code-review: this owns the branch-wide pre-landing pass and the ship record. Upstream's own published evals (2026-12-28) show no clear benefit over a plain review yet — adopt the evidence discipline, not the marketing.

## The Loop
1. **Before building — question the idea**: one question at a time, offer two or three ways to do it, write a design doc, write no code.
2. **With changes — review**: read everything on the branch, uncommitted work included (uncommitted is where half-finished intent hides).
3. **Ready — ship**: merge the base branch in, run the tests, check the docs, push, and open the PR. Merging stays the owner's call.

## Review Rules That Matter
- **Fix only what can be proven.** A critical finding names file:line, the concrete failure (input → wrong output), and who it hurts. If running code or a test cannot prove it, it is informational, not critical.
- **Ask when the fix is a design choice.** Present the options with a recommendation (A restore the dropped checks, recommended / B keep as is) instead of silently picking.
- **Tests passing is not evidence.** Check what the tests prove: a rewritten test that still passes with the bug reintroduced has lost its key checks — flag that as a finding even when the suite is green.
- **Unvalidated input at the boundary** (page params, ids, ranges) is a finding even if the happy path works.
- Review does not commit or push. Fixes land in the working tree for the owner to see.

## Ship Record
The PR description states what was tested and how to undo the change. "Tests pass" alone is not a ship record: name the suites/commands run, what was checked manually, what was not checked, and the revert path. A reviewer should be able to judge risk without re-running anything.

## Guard Honesty
A destructive-command guard only protects when someone is there to answer its prompt; unattended runs mostly get warnings. Never present a guard, hook, or checklist as protection in a mode where it cannot actually block. Publish eval losses alongside wins; a skill with no measured benefit is a hypothesis, not a guarantee.

## Verification
- [ ] Review covered uncommitted work, not only committed diffs
- [ ] Every critical finding is proven (repro or failing check), design choices asked not assumed
- [ ] Test quality checked (would the suite catch the bug if reintroduced?)
- [ ] PR/ship note states what was tested, what was not, and how to undo; merge left to owner
