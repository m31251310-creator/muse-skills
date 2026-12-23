---
name: code-simplification
description: Simplify working code for clarity without changing behavior — reduce nesting, split long functions, fix misleading names, remove dead code and needless abstraction, one verified change at a time. Use when code works but is hard to read, maintain, or extend, when reviewing accumulated complexity, or when asked to clean up or refactor code that already passes tests.
---

# 程式簡化（不改行為）

Source: addyosmani/agent-skills code-simplification (MIT, 126,304 stars, pushed 2026-12-22; checked 2026-12-23). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
After a feature works and tests pass but the implementation feels heavier than it needs to be; during review when readability is flagged; when consolidating logic scattered across files. Skip when code is already clean, when you do not yet understand what it does, when the "simpler" version is measurably slower on a performance-critical path, or when the module is about to be rewritten anyway. Complements ponytail (smallest complete change when writing) — this skill is for reshaping existing working code.

## Five Principles
1. **Preserve behavior exactly.** Inputs, outputs, side effects, ordering, error behavior, and edge cases stay identical. Before each change ask: same output for every input? same errors? same side effects? existing tests pass unmodified? If unsure, do not make the change.
2. **Follow project conventions.** Simplification means more consistent with this codebase, not imposing outside taste: match neighboring naming, error handling, import order, and type-annotation depth. Breaking local consistency is churn, not simplification.
3. **Clarity over cleverness.** Explicit code beats compact code that needs a mental pause: named intermediate steps over dense chains, lookup/if-chains over nested ternaries.
4. **Maintain balance.** Over-simplification is a failure mode: inlining away a name that carried a concept, merging two simple functions into one complex one, removing an abstraction that existed for testability or extension, optimizing line count instead of comprehension.
5. **Scope to what changed.** Default to recently modified code; no drive-by refactors of unrelated code unless asked. Unscoped cleanup makes noisy diffs and hidden regressions.

## Process
1. **Understand before touching (Chesterton's Fence).** Answer first: this code's responsibility, who calls it, what it calls, edge cases and error paths, which tests pin the behavior, and why it might have been written this way (performance, platform constraint, history — check blame). Cannot answer → read more, do not simplify yet.
2. **Find concrete signals, not vibes.** Structural: nesting 3+ levels (guard clauses), functions 50+ lines (split by responsibility), nested ternaries, boolean flag parameters (`doThing(true,false,true)` → options object or separate functions), repeated conditionals (named predicate). Naming: generic `data/result/temp`, abbreviations, names that lie (`get` that mutates), comments explaining "what" (delete) vs "why" (keep). Redundancy: duplicated 5+ lines, dead code (confirm truly dead first), valueless wrappers, factory-for-a-factory, redundant type assertions.
3. **Apply incrementally.** One simplification at a time, run tests after each, revert on failure. Refactoring ships separately from feature/bugfix changes — a PR doing both is two PRs. If a refactor would touch 500+ lines, use codemods/AST transforms instead of hand edits.
4. **Verify the whole.** Is it genuinely easier to understand? Any new pattern inconsistent with the codebase? Is the diff clean and reviewable? If the "simplified" version is harder to review, revert — not every attempt succeeds.

## Red Flags
Simplifying code you cannot explain; batching many untested simplifications; editing tests to make a refactor pass; fewer lines but harder reading; renaming for personal taste against local convention; touching unrelated files "while here".

## Verification
- [ ] Behavior, errors, and side effects provably unchanged; existing tests pass unmodified
- [ ] Each change made and tested separately; refactor separate from feature changes
- [ ] Result matches project conventions and is easier for a newcomer to follow
- [ ] Scope limited to the code in question; diff reviewable
