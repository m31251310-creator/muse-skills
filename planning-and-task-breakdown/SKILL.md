---
name: planning-and-task-breakdown
description: Break work into small, ordered, verifiable tasks with explicit acceptance criteria before implementing. Use when a spec exists but the work feels too large to start, when parallelizing across agents/sessions, or when scope must be communicated.
---

# 規劃與任務拆解

Source: addyosmani/agent-skills planning-and-task-breakdown (MIT, 125,647 stars, updated 2026-12-19; checked 2026-12-19). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
A spec or clear requirements exist but implementation units, order, or scope are unclear; work will be split across multiple agents or sessions. Skip for single-file changes with obvious scope or specs that already contain well-defined tasks.

## Process
1. **Plan read-only first.** Read the spec and relevant code, identify existing patterns, map dependencies, note risks/unknowns. Output is a plan + task list, not code.
2. **Dependency graph.** Map what depends on what; implement bottom-up, foundations first.
3. **Slice vertically.** One complete feature path per task (data + API + UI), never "all DB, then all API, then all UI" — horizontal slices deliver nothing testable until the end.
4. **Write tasks** with: one-paragraph description, testable acceptance criteria (≤3 bullets), verification steps (focused tests, build, manual check), dependencies, files likely touched, estimated scope.
5. **Order and checkpoint.** Dependencies satisfied, each task leaves the system working, verification checkpoint every 2–3 tasks, high-risk tasks early (fail fast).

## Sizing
XS = 1 file, S = 1–2, M = 3–5 (one feature slice), L = 5–8 (break further), XL = 8+ (always break). Agents perform best on S/M. Split when: more than one focused session, acceptance criteria exceed 3 bullets, touches 2+ independent subsystems, or the title needs "and".

## Plan Files Discipline
- Plan document (decisions, risks, open questions) always markdown; task list in the designated target (default checklist file, or the project's tracker if one is designated — never scatter across both).
- **Never overwrite an incomplete plan.** If an existing plan/task list has unchecked tasks for different work, stop and ask; those tasks may be mid-build in another session. Same work being replanned → update in place. Never bulk-close another plan's open items to make room.

## Parallelization
Safe: independent feature slices, tests for finished features, documentation. Sequential: DB migrations, shared state, dependency chains. Needs coordination: shared API contracts — define the contract first, then parallelize.

## Red Flags
Implementation started without a written task list; tasks like "implement the feature" with no acceptance criteria; no verification steps; all tasks XL; no checkpoints; dependency order ignored; stale plan silently replaced.

## Verification
Every task has acceptance criteria + verification step; dependencies identified and ordered; no task touches more than ~5 files; checkpoints between phases; no incomplete plan overwritten without explicit confirmation; human reviewed the plan before implementation.
