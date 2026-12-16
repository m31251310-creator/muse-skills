---
name: skill-optimization-loop
description: Improve a skill document like a trainable parameter — bounded edits from scored attempts, accepted only when held-out validation strictly improves.
---

# skill-optimization-loop

Source: microsoft/SkillOpt (MIT, 19,978 stars, updated 2026-12-16; checked 2026-12-16). Learned as a self-written method summary after safety scan; upstream package, installers, backends, and API keys were not installed or used — only the method is adopted.

## When to Use
When a reusable skill, prompt, or playbook should get measurably better from feedback instead of one-shot generation or loose self-revision — e.g. recurring research, extraction, or review procedures with scorable outcomes.

## Procedure
1. Treat the skill document as the trainable state and the model as frozen: improvement comes from editing the document, not from extra inference-time calls. Keep the deployed artifact compact.
2. Collect scored attempts (rollouts): run the current skill on real or representative tasks and score outcomes with a fixed rubric or mechanical check, keeping the full denominator including failures.
3. Reflect and aggregate: turn scored failures into a small set of bounded add / delete / replace edits to the single skill document. Cap the edit budget per round (a textual learning rate) so one noisy batch cannot rewrite everything.
4. Validation gate: accept a candidate edit only when it strictly improves a held-out validation set that was not used to propose the edit. Keep a rejected-edit buffer so the same losing edit is not re-proposed.
5. Slow/meta update: periodically consolidate what the fast rounds learned into stable principles, separate from per-round patches, to avoid drift and overfitting to recent cases.
6. Deploy the best validated version only; record which version scored what, so a regression can roll back to the previous best.

## Pitfalls
Accepting edits because they sound better, validating on the same cases that suggested the edit, unbounded rewrites, hiding failures from the denominator, and claiming improvement without a held-out comparison. Benchmark claims from any upstream paper are their results, not yours — re-measure locally.

## Verification
A version history where each accepted edit shows its held-out score before/after, rejected edits are logged with reasons, and the deployed skill is the best validated version rather than the newest draft.
