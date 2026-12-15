---
name: test-driven-development
description: Write a failing test first, watch it fail for the right reason, then minimal code to green.
---

# test-driven-development

Source: obra/superpowers (MIT, 337,899 stars, updated 2026-12-15; checked 2026-12-15). Learned as a self-written method summary after safety scan; no upstream installers, hooks, npx, scripts, or keys executed/used.

## When to Use
Implementing a feature or fixing a bug in code that can be tested. For a bug, the first test is the reproduction. Pure exploration/prototyping and generated code are exceptions; throw exploration away before starting for real.

## Procedure
1. RED: write one minimal test for one behavior, with a name that states the behavior, asserting on real behavior — mocks only when unavoidable, and never asserting on mock behavior itself. Before writing it, name the production change that would make it fail.
2. Verify RED: run it and watch it fail for the expected reason (feature missing), not an error or typo. If it passes immediately, it tests existing behavior — fix the test. This step is what proves the test can catch the bug.
3. GREEN: write the simplest code that passes; no extra options, features, or refactoring beyond the test.
4. Verify GREEN: the new test passes, output is clean, and the project's whole suite passes — not just the file you touched. Report any failure that run shows, including pre-existing ones, by name.
5. REFACTOR only while green: remove duplication, improve names, extract helpers; add no behavior. Then repeat with the next behavior.
6. Test design feedback: a test that is hard to write usually means the interface is hard to use or too coupled; simplify the design or inject dependencies instead of mocking everything. Keep test-only helpers out of production classes.

## Pitfalls
Code before test, tests written after (biased toward what the code already does and never seen failing), keeping pre-test code "as reference", and rationalizing "just this once". Tests-after and tests-first answer different questions: what it does vs what it should do.

## Verification
Every new behavior has a test that was watched failing first for the right reason, minimal code made it pass, the full suite is green with clean output, and edge cases/errors are covered.
