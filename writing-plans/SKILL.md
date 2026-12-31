---
name: writing-plans
description: Turn a spec or requirements into an implementation plan a fresh implementer can execute without guessing the decisions — file map first, right-sized tasks each carrying its own test cycle and review gate, steps that are one action with a checkable result, interfaces stated exactly, and a self-review against the spec before handoff. Use before touching code on any multi-step task.
---

# 撰寫實作計畫（決策寫死、步驟可查）

Source: obra/superpowers (MIT, 346,164 stars, updated 2026-12-31; checked 2026-12-31). Learned as a self-written method summary after safety scan; upstream installer/hooks were NOT run, no keys requested.

## Core Principle
Write the plan for an implementer who has not seen the codebase or the spec. They can write idiomatic code once they know the exact interface and the exact test; what they cannot know is what you decided — which files, which names and signatures, which values from the spec, which tests prove each task. The plan is the set of decisions the implementer cannot make alone. A plan longer than the code it describes has written the code instead of deciding.

## Before Tasks: Scope and File Map
- If the spec covers multiple independent subsystems, split into separate plans — each produces working, testable software on its own.
- Map files first: which are created/modified and what each is responsible for. One clear responsibility per file; files that change together live together; split by responsibility, not technical layer. In existing codebases follow established patterns — do not unilaterally restructure.

## Task Right-Sizing
A task is the smallest unit that carries its own test cycle and is worth a fresh reviewer's gate. Fold setup, scaffolding, and documentation into the task whose deliverable needs them; split only where a reviewer could meaningfully reject one task while approving its neighbor. Each task ends with an independently testable deliverable.

## Steps: One Action, Checkable Result
- "Write the failing test" / "Run it, confirm it fails" / "Implement minimal code" / "Run tests, confirm pass" / "Commit" are each a step.
- A step is done when the implementer can write exactly one reasonable thing from it: unambiguous, not complete.
  - Test step: the test name and its assertions as code, with the spec's exact values.
  - Code step: exact signature (name, parameters, return type), the file, and the values the spec pins. A body appears only for an algorithm the signature and tests do not determine, or exact copy the spec fixes.
  - Verification step: the command and the output that means it passed.
  - Cross-task reference: point at the other task's Interfaces block; do not repeat its code.
- Lines that decide nothing ("TBD", "handle edge cases", "add appropriate validation", "write tests for the above", a type no task defines) are plan defects.

## Plan Header (every plan)
Goal (one sentence), Architecture (2-3 sentences), Tech Stack, Spec path (the plan argues from the spec, so the spec travels with it), Global Constraints (project-wide requirements copied verbatim with exact values), and Review Focus: the five input classes or failure modes the spec implies but no task's tests exercise, most likely to bite first — each line gets its test added to the task that owns the code. An empty Review Focus means you checked and found none, not that you skipped the check.

## Task Structure
Files (Create/Modify/Test exact paths), Interfaces (Consumes: exact signatures from earlier tasks; Produces: exact names/types later tasks rely on — this block is how an implementer who sees only their task learns neighboring names), then checkbox steps in RED→GREEN order.

## Self-Review (run yourself, not a subagent)
1. Spec coverage: point each spec requirement at a task; list gaps.
2. Step scan: every step lets the implementer write exactly one reasonable thing, no more.
3. Type consistency: names/signatures/property names match across tasks.
4. Review Focus: each listed failure mode has its test in the owning task.
5. Proportion: plan length vs spec length; code blocks should not be most of the document.
Fix issues inline; a spec requirement with no task gets a task.

## Handoff
Save the plan where the project keeps plans (user preference overrides any default path), link it for review, and let the owner confirm it captures what they want and choose the execution approach (subagent-driven vs inline/native) before implementation — with a one-sentence recommendation grounded in task interdependence, task count, and cost of a shipped mistake. Do not start implementing on an unreviewed plan.

## Verification
- [ ] Scope split so each plan is independently testable; file map precedes tasks
- [ ] Every task carries its own test cycle; every step is one checkable action
- [ ] Interfaces blocks state exact signatures both ways; no undecided lines
- [ ] Self-review (coverage, steps, types, review focus, proportion) done and fixed inline
- [ ] Owner reviewed the plan and chose the execution approach before code
