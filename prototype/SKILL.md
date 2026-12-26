---
name: prototype
description: Build a throwaway prototype that answers one design question — either logic/state-model feel or UI look — then capture the verdict and discard the code. Use when unsure whether a state model handles edge cases, what a page should look like, or before committing to a layout/game mechanic. Not for production features, bug fixes, or questions a spec/interview already settled.
---
# 拋棄式原型（先回答問題、再丟掉程式）

Source: mattpocock/skills prototype (MIT, 357,532 stars, updated 2026-12-26; checked 2026-12-26). Learned as a self-written method summary after safety scan; no installer/script run, no keys requested. Complements brainstorming/interview-me (decide intent) and incremental-implementation (build for real): this owns the cheap experiment in between.

## Core Idea
A prototype is throwaway code that answers a question; the question decides the shape. Getting the branch wrong wastes the whole prototype.

## Pick a Branch
- "Does this logic / state model feel right?" → logic prototype.
- "What should this look like?" → UI prototype.
- Ambiguous and user unreachable: default to whichever matches surrounding code (backend module → logic; page/component → UI) and state the assumption at the top.

## Rules for Both
1. Throwaway from day one, clearly named as prototype; locate near where it will be used, obey existing routing conventions, invent no new top-level structure.
2. Trivial to run: one command, or a single HTML file double-clicked. No thinking required to start.
3. No persistence by default — state in memory; persistence is what the prototype is checking, not something to depend on. If the question is about a DB, use a scratch DB / clearly-named wipe-me file.
4. Skip polish: no tests, no error handling beyond runnable, no abstractions. Learn fast.
5. Surface full relevant state after every action / variant switch.
6. Capture when done: fold the validated decision into real code, keep the prototype as a primary source on a throwaway branch (out of main) with a pointer from the issue, and record the verdict + the question it settled. Main keeps only the decision.

## Logic Branch
- Single self-contained HTML file (no framework/bundler/server), speakable by non-developers: labels in domain language, not code.
- State the question visibly at the top, not just in a comment.
- Isolate logic as a pure portable module (reducer / state machine / pure functions / class with clear surface); page is a thin shell, nothing flows back into the module — so the validated part lifts into the real codebase.
- Layout: title + one-line question, current-state panel (labelled fields, highlight what changed), free-play buttons (one per action), guided walkthrough scenarios (happy path, tricky edge case, illegal attempt; each resets to a known initial state).
- Anti-patterns: adding tests, wiring the real DB, generalising for hypothetical futures, blurring logic into DOM, shipping the HTML shell.

## UI Branch
- Several radically different variants on one route, switchable via `?variant=` and a floating bottom bar (arrows + label, keyboard ←/→ unless typing in a field, URL-synced, visually distinct, hidden in production builds).
- Prefer mounting variants inside the existing page (real header/data/density) over a vacuum throwaway route; new route only when no plausible host exists.
- Default 3 variants, cap 5. Variants must differ structurally (layout, hierarchy, primary affordance) — colour/copy tweaks are wallpaper; if too similar, redo one with explicit "no card grid"-style constraints.
- Hand over the URL + variant keys; the real design is often "header from B, sidebar from C".
- Anti-patterns: sharing a Layout across variants (defeats the point), wiring real mutations (stub them), promoting variant code directly to production (rewrite properly when folding in).

## Verification
- [ ] One explicit question stated; branch matches it
- [ ] Runs trivially; state visible after every action
- [ ] No persistence/tests/polish beyond the question
- [ ] Verdict recorded; prototype captured out of main, decision folded in properly rewritten
