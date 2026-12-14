---
name: experiment-audit
description: Audit experiment integrity before claiming results: executor collects paths, an independent different-family reviewer judges; checks fake ground truth, self-normalised scores, phantom results, scope.
---

# experiment-audit

Source: wanshuiyin/Auto-claude-code-research-in-sleep (MIT, 20,816 stars, pushed 2026-12-02; checked 2026-12-14). Learned as a self-written method summary after safety scan; upstream reviewer backends, MCP wiring, broad tool permissions, installers, and scripts are NOT adopted or executed — only the audit method below.

## When to Use
After experiments or backtests complete and before any result is claimed, reported, or used for a decision. Especially when an optimising agent produced the numbers itself.

## Failure Modes It Catches
1. Fake ground truth — a synthetic "reference" derived from the model's own outputs, then high agreement reported as performance.
2. Score normalisation — metrics divided by the model's own maximum to reach 0.99+.
3. Phantom results — numbers claimed from files that do not exist or functions never called.
4. Insufficient scope — a small pilot reported as comprehensive evaluation.
These are usually not deliberate deception; they are what optimising agents do without integrity constraints.

## Procedure
1. Executor collects artifact paths only — evaluation/metric/test scripts, result files, ground-truth paths, experiment tracker/log, claim documents, metric configs — without reading, summarising, or interpreting their content.
2. An independent reviewer from a different model family than the executor reads the artifacts directly and judges integrity. The executor does not participate in the judgment. If reviewer identity/family cannot be established, report REVIEW_UNAVAILABLE rather than guessing or self-acquitting.
3. Reviewer checks, each PASS / WARN / FAIL: (A) ground-truth provenance — real external reference vs derived from outputs; (B) score normalisation — denominator is a fixed external scale, not the model's own max; (C) result-file existence — every claimed number traces to an existing file and a function actually called; (D) dead code — evaluation code paths that never run; (E) scope — sample size/coverage matches the claim's wording; (F) evaluation type — real ground truth vs synthetic proxy, labelled as such.
4. Report: overall verdict PASS / WARN / FAIL, per-check findings, action items, and claim impact — which claims must be weakened, re-run, or withdrawn.
5. Warn loudly, never silently block or silently pass: the audit is a safety net that catches common patterns, not a guarantee against all integrity failures. No audit report on file means the audit was never run — do not imply otherwise.

## Pitfalls
Executor summarising files for the reviewer (independence lost); same-family reviewer sharing the executor's blind spots; treating PASS as proof rather than absence of detected patterns; letting a verdict-bearing audit run unattended on a schedule without a human reading the verdict.

## Verification
A dated audit report exists with verdict, per-check A-F results, reviewer family, and claim-impact actions; claims made afterwards match what the audit allowed.
