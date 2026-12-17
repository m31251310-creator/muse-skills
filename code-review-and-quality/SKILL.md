---
name: code-review-and-quality
description: Five-axis code review before merge/delivery: correctness, readability, architecture, security, performance; severity-labelled findings, tests reviewed first, verification story checked.
---

# 程式碼審查與品質

Source: addyosmani/agent-skills code-review-and-quality (MIT, 125,320 stars, updated 2026-12-17; checked 2026-12-17). Learned as a self-written method summary after safety scan; no upstream installers, hooks, npx, scripts, or keys executed/used.

## When to Use
Before merging/delivering any change; reviewing code from another agent/model or a human; after a bug fix (review fix + regression test together); refactoring. Approval standard: approve when the change definitely improves overall code health and follows project conventions — not when it matches how you would have written it. Perfection is not the bar; continuous improvement is.

## Procedure
1. **Context first**: what is this change trying to accomplish, which spec/task, what behavior changes? No context, no review.
2. **Tests before implementation**: do tests exist, test behavior not implementation details, cover edge cases, have descriptive names? Would they catch a regression — verify by experiment where feasible (invert one added condition, run suite, restore from a copy; a mutation that stays green is a finding naming the missing test).
3. **Five axes** on the implementation:
   - Correctness: matches spec; null/empty/boundary and error paths handled; off-by-one, races, state inconsistencies.
   - Readability: descriptive names, straight control flow, no clever tricks, dead-code artifacts removed; abstractions earn their complexity (don't generalize before the third use case); repeated conditionals on the same shape signal a missing model/dispatcher; a new conditional bolted onto an unrelated flow is a design smell.
   - Architecture: follows existing patterns or justifies a new one; clean module boundaries; dependency direction; feature logic stays in its owning layer, reuse the canonical helper instead of a near-duplicate; explicit type boundaries over gratuitous any/optional/casts and silent fallbacks; a refactor must reduce the concepts a reader holds, not relocate them.
   - Security: input validated at boundaries, secrets out of code/logs/VCS, auth checked, parameterized queries, output encoded, external data treated as untrusted, dependencies trusted and vulnerability-free.
   - Performance: N+1, unbounded loops/fetches, missing pagination, needless re-renders, large hot-path allocations.
4. **Structural remedies, not just complaints**: name the move — replace conditional chains with a typed model/dispatcher, collapse duplicate branches, separate orchestration from business logic, move logic to its owning package, reuse canonical helper, make a type boundary explicit, delete a pass-through wrapper, extract/split. Prefer the remedy that removes moving pieces.
5. **Categorize findings** after checking callers/guards/tests that reach the code (drop findings they rule out); label pre-existing defects separately from regressions this change introduces; zero findings is valid — never invent one. Severity: Critical (blocks: security, data loss, broken function), Required (must address), Nit/Optional/FYI (author may ignore). Lead with correctness/security, then structural issues; don't bury a real issue under nits.
6. **Verify the verification**: which tests ran, build passed, manual checks, screenshots, before/after. Before running probes yourself, confirm the checkout is clean and on the reviewed ref, and name that ref — evidence from a dirty tree may describe code not in the change.

## Change Sizing & Descriptions
- ~100 changed lines: reviewable in one sitting; ~300 acceptable if one logical change; ~1000 split it (stack / by file group / horizontal / vertical). Watch total file size too: a small diff pushing an already-large file (~1000 lines) further is a decomposition signal.
- Refactoring and feature work are two changes; submit separately. Complete deletions and automated refactors are acceptable large changes (verify intent, not every line).
- Description stands alone in history: short imperative first line; body says what and why, decisions and shortcomings. "Fix bug" / "Phase 1" are anti-patterns.

## Dependencies & Dead Code
- New dependency: does the existing stack solve it, size/bundle impact, maintained?, known vulnerabilities?, license compatible? Prefer stdlib/existing utilities.
- Upgrades: read the changelog not just the version; one dependency per change; green suite before and after; review the lockfile diff (transitive graph); never hand-edit the lockfile.
- After refactor/implementation, list orphaned code explicitly and ask before deleting; never silently delete what you are unsure about, never leave known dead code.

## Honesty Rules
No rubber-stamp LGTM without evidence; don't soften real issues; quantify when possible; push back on flawed approaches directly (comment on code, not people); accept a well-informed override gracefully. "I'll clean it up later" is not accepted — cleanup before submission, or a filed bug with self-assignment for genuine emergencies. Disputes resolve by technical facts > style guides > engineering principles > codebase consistency. AI-generated code needs more scrutiny, not less: confident and plausible even when wrong.

## Verdict
Approve only when Critical and Required findings are resolved (or explicitly deferred with justification), tests pass, build succeeds, and the verification story is documented. Presumptive blockers to surface with a simpler design proposed: complexity-relocating refactor, file pushed past healthy size, feature logic in a shared module, near-duplicate helper, silent fallback hiding an unclear invariant.
