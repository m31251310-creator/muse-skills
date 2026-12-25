---
name: interview-me
description: Extract what the user actually wants before any plan, spec, or code exists, through a one-question-at-a-time interview with a stated hypothesis and confidence number, until intent can be restated and explicitly confirmed. Use when an ask is underspecified (missing who/why/success/constraint), conventional rather than specific, or the user says interview me / grill me / are we sure. Not for unambiguous mechanical tasks, pure information requests, or non-interactive scheduled runs.
---

# 意圖訪談（先問清真需求）

Source: addyosmani/agent-skills interview-me (MIT, 126,634 stars, updated 2026-12-25; checked 2026-12-25). Learned as a self-written method summary after safety scan; no installer/script run, no keys requested. Complements brainstorming and idea-refine: this owns pre-decision intent extraction; idea-refine shapes a direction, spec-driven-development writes it down, doubt-driven-development stress-tests a drafted plan.

## Core Idea
People ask for the conventional thing ("a dashboard", "make it faster") rather than the thing that solves their problem. The cheapest moment to find that gap is before building; afterwards switching costs lock the misfit in. Interview until you can predict the user's reaction to your next three questions (~95% confidence), then restate and get an explicit yes.

## When / When Not
- Use: missing who, why, success, or binding constraint; two values in tension (simplicity vs flexibility, cost vs speed) with no stated priority; you catch yourself silently filling ambiguous requirements; explicit invocation.
- Skip: unambiguous self-contained asks, mechanical ops, pure information requests, user explicitly asked speed over verification, confidence already ≥95% (defend that number first).
- Non-interactive contexts (scheduled runs, CI, autonomous loops): do not interview and do not guess — flag the underspecification as a blocker for the user.

## Process
1. **Hypothesis + confidence first.** One sentence of your best read plus an honest 0–100% number. Below ~70%, append the reason on the same line (what is unresolved). If you cannot predict reactions to the next three questions, the number is too high.
2. **One question at a time, guess attached.** Format `Q: … / GUESS: … (reasoning)`, then wait. Batches invite skim-reading and surface answers; later questions depend on earlier answers. The guess commits you to a visibly-wrong-able hypothesis and surfaces your assumptions; occasionally guess toward expected pushback to counter polite agreement.
3. **Listen for "should want".** Best-practice talk ("scalable", "clean architecture"), convention deferral, and buzzwords-as-goals signal performed answers. Probe: "If you didn't have to justify this to anyone, what would you actually want?"
4. **Restate in their words (5–8 lines):** Outcome / User / Why now / Success / Constraint / Out of scope, then "Yes / no / refine?" Out-of-scope is non-negotiable — half of misalignment is silent disagreement about non-goals.
5. **Explicit yes gate.** "Whatever you think" is delegation, not confirmation — re-ask as a choice between two concrete options. "Sounds good"/"sure, let's go"/silence-then-okay are not yes; ask "anything you'd refine?" Fold corrections in and restate until explicit yes.
6. **Stop on confirmation.** Deliver the confirmed statement of intent, offer downstream paths (save intent doc, draft spec, plan tasks), and stop the turn — do not start downstream work in the same turn; the user picks the next step.

## Stop / Stall Rules
- Done = you can predict reactions to the next three questions. Stop interviewing and restate.
- Several rounds with confidence not visibly rising = wrong questions or something foundational missing; say so and offer to step back rather than grinding.

## Red Flags
Three+ questions in one message; question without a guess; accepting delegation as yes; producing spec/plan/code before explicit confirmation; best-practice framing instead of "what do you want"; confidence <70% with no reason; saving an intent doc before confirmation.

## Verification
- [ ] First turn stated hypothesis + confidence (reason if <70%)
- [ ] Questions one at a time, each with a guess
- [ ] "Should want" answers probed with the no-justification question
- [ ] Restate covered Outcome/User/Why now/Success/Constraint/Out of scope
- [ ] Explicit yes obtained (not delegation, politeness, or silence)
- [ ] Turn stopped after confirmation; downstream offered, not started
