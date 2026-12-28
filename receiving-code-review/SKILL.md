---
name: receiving-code-review
description: Receive code review or another agent's critique with technical verification instead of performative agreement or blind implementation. Use when review feedback arrives (human, another agent, external reviewer) before implementing any suggestion, especially when feedback is unclear, technically questionable, or conflicts with prior decisions. Not for giving reviews (that is code-review-and-quality).
---

# 接收審查意見（先驗證、再實作）

Source: obra/superpowers receiving-code-review (MIT, 344,584 stars, updated 2026-12-28; checked 2026-12-28). Learned as a self-written method summary after safety scan; no installer/script run, no keys requested. Complements code-review-and-quality (giving a review) and doubt-driven-development (seeking adversarial review): this owns what to do when the critique lands on you.

## Core Idea
Review reception is technical evaluation, not social performance. Verify before implementing, ask before assuming, technical correctness over social comfort. Actions speak: a fixed item needs a factual statement of what changed, not gratitude theatre.

## Response Pattern
1. **Read** the complete feedback without reacting.
2. **Understand**: restate each requirement in your own words, or ask.
3. **Verify** against codebase reality (does the claim hold here, on this stack/version?).
4. **Evaluate**: technically sound for *this* codebase, or generic advice?
5. **Respond**: technical acknowledgment or reasoned pushback.
6. **Implement** one item at a time, testing each, checking for regressions.

## Unclear Items Block Everything
If any item is unclear, stop and clarify before implementing *anything* — items may be related, and partial understanding produces wrong implementation. Say which items you understand and which need clarification; do not implement the clear ones first and ask later.

## Source-Specific Handling
- **From the decision owner**: trusted, implement after understanding; still ask if scope is unclear; skip performative agreement.
- **From external reviewers / other agents**: be skeptical but check carefully. Before implementing, check: correct for this codebase? Breaks existing behaviour? Why was it built this way? Works on all target platforms/versions? Does the reviewer have full context? If it conflicts with the owner's prior decisions, stop and raise it with the owner first. If you cannot verify, say exactly what you would need, and ask whether to investigate, ask, or proceed.

## YAGNI Check
When a reviewer suggests "implementing properly", grep for actual usage first. Unused: propose removal instead. Used: then implement properly.

## Order and Pushback
Multi-item feedback: clarify first, then blocking issues (breaks, security), simple fixes, complex refactors; test each individually.
Push back — with technical reasoning, specific questions, references to working tests/code — when a suggestion breaks functionality, lacks context, violates YAGNI, is wrong for the stack, ignores legacy/compatibility reasons, or conflicts with settled architecture. If your pushback turns out wrong, correct it factually in one line ("checked X, it does Y, implementing") and move on; no long apology or over-explaining.

## Anti-patterns
Performative agreement ("you're absolutely right", "great point"); blind implementation; batch fixes without per-item tests; assuming the reviewer is right; avoiding pushback to keep comfort; partial implementation before clarification; proceeding when you cannot verify.

## Verification
- [ ] Every item restated or clarified before any implementation
- [ ] Each accepted item verified against the actual codebase, not the reviewer's say-so
- [ ] Rejected items pushed back with evidence; owner-decision conflicts escalated, not silently overridden
- [ ] Fixes landed one at a time with tests, regressions checked
