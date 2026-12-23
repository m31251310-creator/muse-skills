---
name: constraint-driven-development
description: Establish a project's quality bar as a written, numbered contract (CONSTRAINTS.md) and stop agents quietly lowering it — detect the stack before asking, four questions each with a sane default, enforced vs measured-not-enforced dimensions, diff checks for weakened thresholds, skipped tests, and new suppressions, and ratchets when no target number exists yet. Use when no quality bar is written down, when defining standards or quality gates, when an agent keeps silencing checks or skipping tests to get green, or before autonomous loops where the only guard is a test suite the agent also wrote.
---

# 約束驅動開發（品質門檻契約）

Source: addyosmani/agent-skills constraint-driven-development (MIT, 126,304 stars, pushed 2026-12-22; checked 2026-12-23). Learned as a self-written method summary after safety scan; upstream tool-install examples were NOT executed or adopted — only the method below. Installing any checker still needs its own stars/license/safety check and user confirmation.

## When to Use
Starting a project or significant feature with no written quality bar; defining standards; coverage/performance/accessibility numbers being re-argued per change instead of decided once; an agent producing more code than anyone reads; before autonomous loops. Skip for one-off scripts and throwaway prototypes (the floor below still applies), and when a CONSTRAINTS.md already exists and is not changing — read and follow it instead. Spec-driven development says what to build, TDD proves it works, this skill defines "good enough to ship" before the argument starts. Complements ci-cd-and-automation (running gates) — this owns the numbers and guarding the bar itself.

## Loading Rule
Setting constraints needs a live user. In non-interactive runs (scheduled, autonomous), do not invent the contract: apply the floor, note that you did, and flag the rest for a human decision.

## Process
1. **Detect before asking.** Read what the repo already says: language/stack manifests, test runner and existing tests, linter configs, current coverage, CI workflows, agent instruction files. Report findings in two lines; ask only what is left. Never ask what you can read.
2. **Four questions, each with a default** (so "I don't know" is a complete answer): which dimensions beyond the floor to enforce (coverage, security scanning, performance, accessibility, architecture boundaries — state each pick's cost); block or warn when a check fails mid-task (default: block on floor, warn on the rest for two weeks); target numbers or measure-and-hold (default: measure); slowest tolerable check before hand-back (default ~90s at task end, unlimited in CI). Stop at four.
3. **Write CONSTRAINTS.md** at repo root, reviewable in diffs, with: last-reviewed date and owner; the floor; enforced dimensions as a table where every row names the rule, the exact command producing the verdict, and when it runs (a number with no command is an aspiration, not a constraint); measured-not-enforced metrics with today's value and direction; exceptions with ID, rule, path, reason, owner, and expiry. Point agent instruction files at it: read before writing code, never weaken it to make a change pass. The file is canonical; wrapper scripts mirror it, and if they drift the file wins.
4. **Wire checks to lifecycle by cost.** Fast checks (types, lint, secrets, floor) in the edit loop scoped to changed files; related tests and changed-line coverage at task end; everything at review; direction/no-regression checks in CI. A check that stalls the agent gets switched off, and a switched-off gate is worse than none because the bar still looks real. Scope expensive checks to the diff; reuse artifacts the suite already produces instead of re-running for a number.
5. **Prove enforcement before claiming it.** Run each gate's real command against a known violation and a clean control: violation fails, control passes, scanner errors fail too, below-threshold findings pass. Generating a report alone does not enforce a number.
6. **Guard the bar itself.** Agents rarely craft loopholes; they take the cheapest road to green. Watch the diff for five moves: threshold moved down or check removed; test made easier (skip added, file deleted, assertions stripped); checker silenced (new suppression comments, especially ones disabling coverage/security checks); unfinished work (throwing stub, empty catch, TODO as implementation); a new exception nobody discussed. Tightening the bar is silent; loosening it must be loud and reviewed.
7. **Ratchets when there is no number.** Setting 80% coverage on a 62% codebase makes a permanently red build people learn to ignore. Record today's value and refuse to get worse; improvements update the record, drops are the finding. Allow ~0.5% tolerance for unrelated drift.

## The Floor (always enforced, no setup)
No new suppression comments; no unimplemented stubs or empty catch blocks; no skipped/deleted tests without a reason in the commit message; no secrets in source (scan with redaction on, report rule and location, never the value); the constraints file itself is never weakened to make a change pass.

## Sane Defaults (state number and reason together)
Changed-line coverage ≥80%; project coverage = today, must not fall; dependency vulnerabilities: nothing high or above; LCP ≤2500ms, CLS ≤0.1; accessibility: zero critical/serious violations; exception lifetime 90 days. A threshold without a rationale gets deleted by the next person who hits it. Prefer checks the agent cannot fake by writing non-working code (external standards/databases/real-browser measurement) over purely self-written suites; at least one external constraint should exist.

## Red Flags
Constraints with numbers but no verdict command; gates nobody can say block vs decorate; thresholds edited in the same change they would have failed; suppressions or skips appearing without discussion; permanent red builds; expensive checks in the edit loop; claiming enforcement from a report that never failed on a known violation.

## Verification
- [ ] Stack detected from the repo before any question; at most four questions, each with a default
- [ ] CONSTRAINTS.md written with floor, enforced rows naming commands, measured ratchets, expiring exceptions
- [ ] Each gate proven on violation + clean control before being called enforced
- [ ] Diff checked for the five bar-weakening moves; loosening is loud, tightening silent
- [ ] Non-interactive runs applied the floor only and flagged the rest, never invented the contract
