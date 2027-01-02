---
name: diagnosing-bugs
description: Diagnosis loop for hard bugs and performance regressions — build a tight, red-capable feedback loop before hypothesizing, reproduce and minimise, rank falsifiable hypotheses, instrument one variable at a time, fix behind a regression test at the correct seam, clean up. Use when something is broken, throwing, failing or slow and the cause is not obvious.
---

# 診斷難 bug（先建紅燈迴圈、再談假設）

Source: mattpocock/skills (MIT, 363,637 stars, updated 2027-01-01; checked 2027-01-01). Learned as a self-written method summary after safety scan; upstream scripts were NOT run or adopted, no keys requested. Complements systematic-debugging and debugging-and-error-recovery: this owns the feedback-loop-first discipline and its completion criteria. Skip phases only when explicitly justified.

## Redact First
This method shows commands, outputs and captured artifacts — redact every secret first (`<REDACTED>`), build loops against env vars so credentials stay in the environment, quote only signal lines from artifacts that carry auth headers. If redacted output can't support diagnosis, say so and ask.

## Phase 1: Build a Feedback Loop (this IS the skill)
With a tight pass/fail signal that goes red on THIS bug, the cause will be found; without one, staring at code won't save you. Spend disproportionate effort here. Construction options, roughly in order: failing test at whatever seam reaches the bug; HTTP script against a running dev server; CLI invocation with fixture input diffed against a known-good snapshot; headless-browser script asserting on DOM/console/network; replay of a captured trace in isolation; throwaway harness (minimal subset, mocked deps, one function call); property/fuzz loop for sometimes-wrong output; bisection harness automating "boot at state X, check"; differential loop (old vs new version/config, same input, diff); structured human-in-the-loop script as last resort.
Then tighten the loop as a product: faster (cache setup, narrow scope), sharper signal (assert the specific symptom, not "didn't crash"), more deterministic (pin time, seed RNG, isolate filesystem, freeze network). A 30-second flaky loop is barely better than none; a 2-second deterministic one is a superpower. For non-deterministic bugs the goal is a higher reproduction rate — loop the trigger, parallelise, add stress — 50% flake is debuggable, 1% is not.
If a loop genuinely cannot be built: stop, list what was tried, ask for the reproducing environment, a redacted captured artifact, or permission for temporary instrumentation. Do not hypothesise without a loop.
**Done when** one already-run command is: red-capable (drives the real bug path, asserts the user's exact symptom), deterministic (or pinned high repro rate), fast (seconds), agent-runnable unattended. Reading code to build a theory before this command exists is the exact failure this prevents.

## Phase 2: Reproduce + Minimise
Run the loop, watch it go red. Confirm it produces the failure mode the user described (wrong bug = wrong fix), reproducibly, with the exact symptom captured. Then shrink to the smallest scenario still red: cut inputs/callers/config/data/steps one at a time, re-running after each cut, keeping only what's load-bearing. Done when removing any remaining element turns it green. The minimal repro shrinks hypothesis space and becomes the regression test.

## Phase 3: Hypothesise
Generate 3-5 ranked hypotheses BEFORE testing any — a single hypothesis anchors on the first plausible idea. Each must be falsifiable with a stated prediction: "If X is the cause, then changing Y makes it disappear / changing Z makes it worse." No prediction = a vibe; discard or sharpen. Show the ranked list to the user before testing when they're available — domain knowledge re-ranks instantly; don't block if they're away.

## Phase 4: Instrument
Each probe maps to a specific Phase-3 prediction; change one variable at a time. Preference: debugger/REPL inspection (one breakpoint beats ten logs), then targeted logs at hypothesis-distinguishing boundaries, never "log everything and grep". Tag every debug log with a unique prefix so cleanup is one grep. Performance branch: logs are usually wrong — baseline measurement first (timing harness, profiler, query plan), then bisect. Measure first, fix second.

## Phase 5: Fix + Regression Test
Write the regression test before the fix, only if a correct seam exists — one exercising the real bug pattern as it occurs at the call site. A too-shallow seam gives false confidence; if no correct seam exists, that itself is the finding (architecture prevents locking the bug down) — note and flag it. With a seam: minimised repro → failing test → watch it fail (if red was forced by mutation, diff against pristine to prove the mutation landed) → fix → watch it pass → re-run the original un-minimised loop.

## Phase 6: Cleanup
Before declaring done: original repro no longer reproduces; regression test passes (or missing seam documented); all tagged instrumentation removed (grep the prefix); throwaway prototypes deleted or moved to a clearly-marked debug place; the correct hypothesis stated in the commit/PR message so the next debugger learns.

## Verification
- [ ] One red-capable, deterministic, fast, agent-runnable command exists and was run before hypothesizing
- [ ] Repro matches the user's symptom and is minimised to load-bearing elements only
- [ ] 3-5 falsifiable ranked hypotheses with predictions before testing
- [ ] Probes map to predictions, one variable at a time, debug logs tagged
- [ ] Regression test at a correct seam (or its absence documented); original loop green; cleanup grep clean
