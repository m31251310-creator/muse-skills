---
name: systematic-debugging
description: Find root cause with evidence before any fix; one hypothesis, one variable at a time.
---

# systematic-debugging

Source: obra/superpowers (MIT, 337,899 stars, updated 2026-12-15; checked 2026-12-15). Learned as a self-written method summary after safety scan; no upstream installers, hooks, npx, scripts, or keys executed/used.

## When to Use
Any bug, test failure, build failure, or unexpected behavior — especially under time pressure, after a failed fix, or when the cause is not fully understood. Symptom patches without a cause are treated as failure.

## Procedure
1. Investigate first, fix later: read the full error/stack trace, reproduce reliably with exact steps, and check recent changes (diff, dependencies, config, environment). If it cannot be reproduced, gather more data instead of guessing.
2. Multi-component systems: instrument each boundary once — what enters, what exits, whether config/env propagates — then locate the failing layer from that evidence before digging into one component. Never print secret values; presence/absence only.
3. Pattern analysis: find similar working code, read the reference implementation completely, list every difference from the broken path (however small), and name the dependencies/assumptions involved.
4. One hypothesis at a time: state "X is the cause because Y", test it with the smallest change that varies one thing, and verify before continuing. If disproven, form a new hypothesis; do not stack more fixes on top.
5. Implement: first leave a failing reproduction (automated test if possible), then a single root-cause fix with no bundled refactoring. Verify the original symptom is gone and the wider suite still passes.
6. Three failed fixes is an architecture signal, not a cue for fix #4: stop, question shared state/coupling and whether the pattern itself is sound, and discuss before continuing. If investigation truly shows an environmental/timing cause, document what was checked and add handling plus monitoring.

## Pitfalls
"Quick fix now, investigate later", changing several things at once, adapting a reference pattern from a skim, and treating visible symptoms as the cause. Each of these means: return to step 1.

## Verification
A written cause backed by reproduction evidence, a test that failed before and passes after, no regressions in the project's suite, and — if three fixes failed — an explicit architecture discussion instead of another patch.
