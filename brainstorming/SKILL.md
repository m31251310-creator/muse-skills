---
name: brainstorming
description: Clarify intent, why, and trade-offs before building anything non-trivial; ask only questions whose answers change the result.
---

# brainstorming

Source: obra/superpowers (MIT, 338,562 stars, updated 2026-12-16; checked 2026-12-16). Learned as a self-written method summary after safety scan; no upstream installers, hooks, npx, scripts, or keys executed/used.

## When to Use
Before creative or non-trivial work: a new feature, page, game, workflow, or behavior change where something material is unspecified. Skip the full process for a clear small task (do it and say what was done) or a standalone one-file thing with obvious defaults (build it, name the defaults chosen).

## Procedure
1. Look before asking: read the existing project, spec, or context first until you can explain how the relevant parts work today and what the change would touch. Never ask what the context already answers or reopen settled decisions.
2. Echo back the request in your own words — what they want, who it is for, and why — plus findings that bear on it, stated as what they mean for the request. Invite correction in one line.
3. Ask only when the answer would change what gets built and neither request nor project answers it. One question at a time, in the user's own terms, saying why you ask. When choices can be named, sketch each concretely with its trade-off and which you would pick. Everything else is your call: state it as a correctable proposal and move forward.
4. Explore the why: what makes this special, why now, what success looks like, goals / non-goals / anti-goals, prior art they loved or hated, current state and what was tried, and the concrete artifact they will look at (screen, flow, structure).
5. Play it back, lay out 2–3 approaches with trade-offs, let the user pick, then write a short design (intent and why, goals/non-goals, constraints, chosen approach, decided details, what is left to the builder) sized to the work. Get approval before implementing.
6. Classify open questions: already answered by context (cite it), minor (builder decides without changing what the user gets), or theirs (only the user can answer and it changes the result). Only the last kind blocks.

## Pitfalls
Building on a guessed interpretation, asking a long questionnaire, asking about process/file placement, reopening decided points, and treating a spec as complete without confirming its shape. If the user says skip the questions and just build, state any significant how-choice in one line and proceed.

## Verification
The user has confirmed the echoed intent and chosen approach, the written design matches what they approved, and no unanswered "theirs" question remains that would change the result.
