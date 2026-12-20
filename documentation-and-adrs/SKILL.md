---
name: documentation-and-adrs
description: Record decisions and their reasoning as ADRs, document why not what, and detect documentation drift against version history. Use when making an expensive-to-reverse choice, changing public APIs, shipping user-facing behavior, or checking whether docs still match the code.
---

# 文件與架構決策紀錄

Source: addyosmani/agent-skills documentation-and-adrs (MIT, 125,806 stars, updated 2026-12-20; checked 2026-12-20). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
Significant architecture choices, competing approaches, public API changes, user-facing behavior changes, onboarding humans or agents, or explaining the same thing repeatedly. Skip documenting obvious code or throwaway prototypes.

## ADRs — Record the Why
Write an ADR for choices expensive to reverse: framework/dependency, data model, auth strategy, API architecture, build/hosting, governance rules.
- **Match the existing convention first:** location, format, numbering, and headings already in the repo override any default template. Conflicting evidence gets surfaced, not silently replaced with a second scheme.
- **Default shape:** title, status (proposed/accepted/superseded/deprecated), date, context (requirements and constraints), decision, alternatives considered with pros/cons and rejection reasons, consequences.
- **Lifecycle:** proposed → accepted → superseded or deprecated. Never delete old ADRs; a changed decision gets a new ADR referencing and superseding the old one. A short ADR now prevents re-litigating the same debate later — and stops agents re-deciding settled questions.

## Inline Documentation
- Comment the *why*: non-obvious intent, known gaps, ordering constraints, gotchas — with a link to the ADR when one exists.
- Don't restate code, don't leave TODOs for work you should just do, don't keep commented-out code (history holds it).

## API & README
Public APIs document parameters, returns, errors, and an example, preferably inline with types. README covers one-paragraph purpose, quick start, command table, architecture overview with links to ADRs, and contribution process. Changelog entries are grouped (Added/Fixed/Changed), dated, and appended — never rewritten or collapsed; the log holds the reasons, history holds the old text.

## Documentation for Agents
Rules files state conventions agents must follow; spec files stay current so agents build the right thing; ADRs preserve why past decisions were made; inline gotchas mark known traps.

## Prose Review
Before polishing wording, mark details that must survive: names, numbers, commands, paths, conditions, trade-offs, uncertainty. Replace stock intros and promotional adjectives with concrete information; never swap an unsupported claim for an invented example or stronger guarantee. Compare against the original and restore lost qualifiers; flag what cannot be substantiated instead of polishing it away.

## Drift Detection
A doc that was true when written still sounds authoritative after code moves. Judge staleness from version history, not tone: compare the last commit touching the code path with the last touching the doc path. Code changed after doc → stale; doc after code → current; same commit → changed together. Divergent history, a rebase, a shallow-clone boundary, or a path with no commits (renamed/untracked/typo) means **"can't tell"** — say that, never report it as current. Shallow checkouts resolve cut-off paths to the boundary commit and can fake "changed together"; fetch full history when the answer matters.

## Red Flags
Decisions with no written rationale; public APIs without docs or types; README that doesn't say how to run the project; commented-out code; weeks-old TODOs; docs restating code; rewritten changelogs; a doc called current when commit order was undeterminable.

## Verification
ADRs exist for significant decisions; README covers quick start, commands, architecture; API params/returns documented; gotchas inline where they matter; no commented-out code; rules files current; prose edits preserved details and qualifiers; changelogs appended, not rewritten; undeterminable staleness reported as "can't tell".
