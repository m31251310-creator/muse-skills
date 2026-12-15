---
name: dispatching-parallel-agents
description: Split independent problem domains across parallel agents with self-contained briefs, then integrate and verify.
---

# dispatching-parallel-agents

Source: obra/superpowers (MIT, 337,899 stars, updated 2026-12-15; checked 2026-12-15). Learned as a self-written method summary after safety scan; no upstream installers, hooks, npx, scripts, or keys executed/used.

## When to Use
Two or more independent tasks/failures with no shared state and no sequential dependency — different subsystems, unrelated test files, separate research questions. Do not use when failures are related (one fix may cure others), when full-system context is needed first, when the problem is still exploratory, or when agents would edit the same files/resources.

## Procedure
1. Group by problem domain, one agent per domain. If independence is doubtful, investigate together first instead of dispatching.
2. Write each brief to be self-contained — agents do not inherit session history: specific scope (one file/subsystem/question), clear goal, explicit constraints (what not to change), the concrete evidence (error text, test names, inputs), and the exact output expected back (root cause + changes, or findings + sources).
3. Dispatch all independent briefs in the same batch so they actually run concurrently; one-per-message is sequential execution in disguise. Keep the coordinator's context for integration, not for redoing the work.
4. Integrate critically: read every summary, check for conflicting edits, spot-check for systematic errors (agents can all be wrong the same way), then run the full verification (whole test suite / cross-check) before claiming done. Reconcile each result; a delegation is done only when its result is folded in.

## Pitfalls
Too-broad scope ("fix all the tests"), no context (agent guesses), no constraints (agent refactors everything), vague output ("fix it"), and parallel agents sharing mutable state. Also: treating a spawn/acceptance receipt as progress or completion.

## Verification
Each domain returns a summary tied to evidence, no conflicting changes, the combined result passes full-suite verification, and anything an agent could not resolve is named rather than silently dropped.
