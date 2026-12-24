---
name: idea-refine
description: Refine a raw, vague idea into a sharp actionable concept through structured divergent then convergent thinking — How-Might-We framing, 3-5 sharpening questions, 5-8 variations via named lenses, clustering into 2-3 directions, stress-testing value/feasibility/differentiation, surfacing hidden assumptions, and a one-pager with MVP scope and an explicit Not Doing list. Use when an idea is still vague, assumptions need stress-testing before committing, or options should expand before converging. Not for a user unsure what they want at all, or a chosen direction needing a spec.
---

# 想法打磨（發散→收斂）

Source: addyosmani/agent-skills idea-refine (MIT, 126,501 stars, latest commit 2026-12-22; checked 2026-12-24). Learned as a self-written method summary after safety scan; the upstream helper script was NOT run — this is a dialogue method only. Complements brainstorming (intent/why before building) and spec-driven-development (after direction is chosen); this owns turning vagueness into a decidable direction.

## Philosophy
Simplicity is the sophistication: push to the simplest version that solves the real problem. Start from user experience, work backwards to technology. Focus beats breadth — saying no is the work. Challenge every assumption; "how it's usually done" is not a reason.

## Phase 1 — Understand & Expand (divergent)
1. Restate the idea as a crisp "How Might We…" problem statement.
2. Ask 3–5 sharpening questions, no more: who exactly is this for, what does success look like, real constraints (time/tech/resources), what's been tried, why now. Do not proceed until "who" and "success" are clear.
3. Generate 5–8 variations through named lenses: inversion (do the opposite), constraint removal, audience shift, combination with an adjacent idea, 10x simpler, 10x scale, expert lens (what domain experts find obvious). Each variation carries a reason it exists — a story, not a bullet. Inside a codebase, ground variations in the actual architecture and prior art; existing structure is a constraint and an opportunity.

## Phase 2 — Evaluate & Converge
After the user reacts, cluster what resonated into 2–3 genuinely different directions (not variations on a theme). Stress-test each on: user value (painkiller or vitamin, who benefits how much), feasibility (cost and the hardest part), differentiation (why anyone switches). Surface hidden assumptions per direction: what you're betting is true unvalidated, what could kill it, what you're choosing to ignore and why that's acceptable for now. Be honest, not supportive — a yes-machine produces weak ideas; push back on complexity and thin value with specificity and kindness.

## Phase 3 — Sharpen & Ship
Produce a markdown one-pager: Problem Statement (one HMW sentence), Recommended Direction (chosen direction and why, ≤3 paragraphs), Key Assumptions to Validate (each with how to test it), MVP Scope (minimum that tests the core assumption; in/out explicit), Not Doing and Why, Open Questions. The Not Doing list is arguably the most valuable part — make trade-offs explicit. Save only after the user confirms the direction and location; no implementation before that confirmation.

## Anti-patterns
20+ shallow ideas instead of 5–8 considered ones; skipping "who is this for"; no assumptions surfaced before committing; yes-machining; a plan with no Not Doing list; ignoring existing codebase constraints; jumping to the one-pager without phases 1–2; over-engineering the process itself.

## Verification
- [ ] Clear How-Might-We statement; target user and success criteria defined
- [ ] Multiple directions explored, not just the first idea; each stress-tested on value/feasibility/differentiation
- [ ] Hidden assumptions listed with validation strategies
- [ ] Not Doing list makes trade-offs explicit
- [ ] Output is a concrete one-pager, and the user confirmed direction before any implementation
