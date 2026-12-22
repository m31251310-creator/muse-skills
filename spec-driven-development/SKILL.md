---
name: spec-driven-development
description: Write a structured specification before coding — objective, commands, structure, style, testing strategy, and Always/Ask/Never boundaries, with human approval gates between specify, plan, tasks, and implement. Use when starting a new project, feature, or significant change with no spec yet, when requirements are vague or ambiguous, when one request bundles several independently testable capabilities, or when evolving a shipped spec into a V2 or delta spec.
---

# 規格先行開發

Source: addyosmani/agent-skills spec-driven-development (MIT, 126,087 stars, updated 2026-12-22; checked 2026-12-22). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
New project/feature, ambiguous requirements, multi-module changes, architectural decisions, or work over ~30 minutes. Skip for single-line fixes and unambiguous self-contained changes. Complements brainstorming (clarify intent) and planning-and-task-breakdown (slice approved work) — this skill owns the written spec and its approval gates.

## Gated Workflow
Specify → Plan → Tasks → Implement, each phase human-reviewed before the next begins. Do not advance on an unvalidated phase.

### Phase 0: Scope Check (only when bundled)
If one request bundles several independently testable capabilities (distinct consumers/data, acceptance criteria that cluster into separately shippable groups, one part cuttable without rewriting others), propose a small capability map first: module id (stable kebab-case, never renamed mid-initiative), responsibility, dependencies, build order. No dependency cycles — mutual dependency means one module. The map is gated like every phase; then recurse Specify→Implement per module in dependency order. Single-capability requests skip Phase 0 entirely.

### Phase 1: Specify
- **Surface assumptions first**, before writing spec content: list what you're assuming and invite correction. Silent assumption-filling is the most dangerous misunderstanding.
- Cover six areas: Objective (what/why/who/success), Commands (full executable commands with flags), Project Structure, Code Style (one real snippet beats paragraphs), Testing Strategy, Boundaries (Always do / Ask first / Never do).
- Add Success Criteria (specific, testable), Out of Scope (Deferred), and Open Questions.
- **Reframe vague requirements as measurable criteria** ("make it faster" → latency/layout targets) and confirm the targets.
- **Stop after saving the spec.** Summarize, list open questions, ask for approval, and end the turn. Planning or code in the same turn as the spec defeats the gate.

### Phases 2–4: Plan, Tasks, Implement
Plan components, dependencies, order, risks, parallel vs sequential, verification checkpoints. Break into single-session tasks, each with acceptance criteria, a verification step, and touched files (~5 max). Implement one task at a time with incremental-implementation and test-driven-development, loading only the relevant spec sections.

## Keeping the Spec Alive
- Decisions or scope change → update the spec first, then implement. Spec lives in version control beside the code; PRs reference the spec section they implement.
- **Version every spec** (title carries V1/V2). Ideas that miss this version go to Out of Scope (Deferred) — captured, not lost, and not silently included mid-build. Mid-build ideas park in Deferred; re-scoping happens between versions.
- **Follow-up changes get a delta spec**, not a hand-edit of the shipped one: objective, current behavior, new behavior, success criteria including what must NOT change, boundary deltas only. One change per delta. After shipping, fold the outcome back into the original spec and mark the delta implemented. The original always describes the current system; deltas describe transitions.
- If the project already uses a spec system (e.g. OpenSpec), keep its format/storage; this skill owns clarification, content, and gates, not a duplicate file.

## Red Flags
Coding without written requirements; "should I just start building?"; implementing unmentioned features; undocumented architectural decisions; writing the spec and starting plan/code in the same turn; V1 growing mid-implementation; editing a shipped spec for a change instead of writing a delta; module boundaries decided implicitly during implementation.

## Verification
- [ ] Assumptions surfaced and corrected/confirmed before spec content
- [ ] Six core areas covered (delta specs: changed areas + inherited rest)
- [ ] Success criteria specific and testable; boundaries defined
- [ ] Human approved the spec in a later turn than it was written
- [ ] Deferred ideas captured under Out of Scope, not dropped or smuggled in
- [ ] Bundled capabilities had an approved capability map before module specs
