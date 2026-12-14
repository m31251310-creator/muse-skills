---
name: doubt-driven-development
description: Fresh-context adversarial review of non-trivial decisions before they stand; reviewer gets artifact + contract, never the author's conclusion.
---

# doubt-driven-development

Source: addyosmani/agent-skills (MIT, 124,597 stars, pushed 2026-12-03; checked 2026-12-14). Learned as a self-written method summary after safety scan; no upstream installers, npx, scripts, or keys executed/used. Cross-model invocation shapes in the upstream text are not adopted as commands here.

## When to Use
A decision is non-trivial when it adds/modifies branching logic, crosses a module or service boundary, asserts a property types/compilers cannot verify (thread safety, idempotence, ordering, invariants), depends on context a future reader cannot see, or has irreversible blast radius (production deploy, data migration, public API change). Also before claiming a non-obvious fact ("this is safe", "this scales"). Not for mechanical, easily reversible edits.

## Procedure
1. CLAIM: write the decision in 2-3 lines plus why it matters. If it cannot be written that compactly, it is a vibe, not a decision — surface it before scrutinising it.
2. EXTRACT: isolate the smallest reviewable unit — the diff or function (not the whole file), or the proposal in 3-5 sentences plus its constraints, or the claim plus its evidence. Strip your reasoning (handing over conclusions returns validation of conclusions); keep evidence, including anything that contradicts the claim. Decompose anything too large to hold in one read.
3. DOUBT: give a fresh-context reviewer only ARTIFACT + CONTRACT (never the CLAIM) with an adversarial brief: assume the author is overconfident; look for unstated assumptions, unhandled edge cases, hidden coupling/shared state, contract violations, broken conventions, failure under unexpected input. Issues only — no validation, no summary; "no issues found after thorough examination" must be explicit.
4. Cross-model second opinion (different model family) catches shared blind spots; offer it and let the user decide cost. If invoked, verify the tool exists and works first, pass only artifact + contract + adversarial brief, prefer stdin/file over shell-quoted arguments so embedded backticks or `$(...)` stay inert, and use a read-only sandbox where available. If it is unavailable or fails, say so — never silently fall back to single-model.
5. RECONCILE: classify every finding against the artifact text (real / already handled / out of scope) and fold real ones back into the decision.
6. STOP: bounded loop — stop when findings turn trivial, after 3 cycles, or on user override. Do not recurse the doubt cycle on its own output indefinitely.

## Pitfalls
Reviewing a finished artifact only (that is a verdict, not in-flight course correction); priming the reviewer with your conclusion; balanced strengths-and-weaknesses output diluting the issues list; treating a confident answer as a correct one — long sessions quietly turn assumptions into "facts".

## Verification
The claim, extracted unit, reviewer findings, and per-finding classification are recorded; unresolved findings are named, not buried.
