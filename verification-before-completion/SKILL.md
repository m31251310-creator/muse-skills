---
name: verification-before-completion
description: No completion, fixed, or passing claims without fresh verification evidence run and read in this turn.
---

# verification-before-completion

Source: obra/superpowers (MIT, 338,562 stars, updated 2026-12-16; checked 2026-12-16). Learned as a self-written method summary after safety scan; no upstream installers, hooks, npx, scripts, or keys executed/used.

## When to Use
Before any claim that work is complete, fixed, passing, or ready — and before committing, pushing, delivering, or moving to the next task. Applies to paraphrases and implications of success, not just exact words.

## Procedure (the gate)
1. Identify what command or check would prove this exact claim.
2. Run it fully and fresh — not a previous run, not a partial check.
3. Read the full output: exit code, failure counts, actual values.
4. Compare output to the claim. If it does not confirm, state the actual status with the evidence. If it confirms, state the claim together with the evidence.
5. Only then make the claim.

## Evidence Standards
- "Tests pass" needs test output with zero failures, not "should pass".
- "Build succeeds" needs the build's exit code; a linter passing is not a build.
- "Bug fixed" needs the original symptom re-tested, not just changed code.
- "Regression test works" needs the red-green cycle: pass with fix, fail without, pass again.
- "Agent/subagent finished" needs independent inspection of the diff or artifact, not the agent's success report.
- "Requirements met" needs a line-by-line checklist against the request; passing tests alone do not prove it.

## Pitfalls
"Should / probably / seems to", expressing satisfaction before checking, trusting delegated success reports, partial verification extrapolated to the whole, and "just this once" under time pressure. Confidence is not evidence; a different wording does not exempt the claim.

## Verification
Every success statement in the report can be pointed at a fresh command output, diff, or read-back obtained in the same turn; anything unproven is reported as unproven with what remains to check.
