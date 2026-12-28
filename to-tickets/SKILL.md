---
name: to-tickets
description: Break a plan, spec, or conversation into tracer-bullet tickets, each a narrow complete vertical slice declaring its blocking edges, then publish them to the tracker in dependency order. Use when approved work needs splitting into agent-grabbable issues/tasks with explicit dependencies. Not for deciding what to build (spec/planning first) or for a single small task.
---

# 拆成工單（曳光彈垂直切片＋阻擋邊）

Source: mattpocock/skills to-tickets (MIT, 358,646 stars, updated 2026-12-28; checked 2026-12-28). Learned as a self-written method summary after safety scan; no installer/script run, no keys requested. Complements planning-and-task-breakdown (the plan itself) and incremental-implementation (executing slices): this owns turning an approved plan into publishable tickets with dependency edges.

## Core Idea
Each ticket is a **tracer bullet**: a narrow but complete path through every layer (schema, API, UI, tests), demoable or verifiable on its own, sized to fit one fresh context window. Horizontal slices (one layer at a time) prove nothing until the end; vertical slices prove the whole path early. Each ticket declares its **blocking edges** — the tickets that must finish before it can start. No blockers means it can start immediately; the set of such tickets is the frontier to work.

## Process
1. **Gather context** from the conversation; if given a spec/issue reference, read its full body and comments.
2. **Explore the codebase** if not already done: ticket wording uses the project's domain glossary and respects existing ADRs. Look for prefactoring that makes the change easy first ("make the change easy, then make the easy change") and sequence it before the slices that need it.
3. **Draft the slices** with blocking edges.
4. **Quiz the owner before publishing**: numbered list, each with title, blocked-by, and what end-to-end behaviour it delivers. Ask whether granularity feels right, whether edges only point at genuine gates, and whether anything should merge or split. Iterate until approved — publishing unapproved breakdowns creates tracker noise.
5. **Publish in dependency order** (blockers first) so edges can reference real identifiers: one issue per ticket on a real tracker (native blocking links where available, sub-issues of the source issue where applicable), or one file per ticket locally, numbered in dependency order — never one combined file. Do not close or modify the parent issue.

## Wide Refactors Are the Exception
A wide refactor is one mechanical change whose blast radius fans across the codebase (rename a column, retype a shared symbol): no vertical slice can land green. Sequence it as **expand–contract**: expand (add the new form beside the old, nothing breaks), migrate call sites in batches sized by blast radius (per package/directory, each batch its own ticket blocked by the expand, CI green throughout because the old form still exists), contract (delete the old form in a ticket blocked by every migrate batch). If even batches cannot stay green alone, they share an integration branch blocking a final integrate-and-verify ticket; green is promised only there.

## Ticket Content
What to build (end-to-end behaviour from the user's perspective, not a layer-by-layer implementation list), acceptance criteria as checkboxes, blocked-by references or "None (can start immediately)". Avoid specific file paths and code snippets — they go stale fast. Exception: a prototype snippet that encodes a decision more precisely than prose (state machine, reducer, schema, type shape) may be inlined, trimmed to the decision-rich parts and noted as coming from a prototype.

## Anti-patterns
Horizontal layer tickets; slices too big for one context window; edges pointing at non-gates (false serialization) or missing real gates; publishing before the owner approves granularity; forcing a wide refactor into tracer bullets; implementation-detail tickets that rot before they are picked up.

## Verification
- [ ] Every ticket is a complete vertical slice, independently verifiable
- [ ] Blocking edges reviewed with the owner; frontier identified
- [ ] Wide refactors sequenced expand–contract, not sliced vertically
- [ ] Published blockers-first; parent issue untouched
