---
name: game-prototype-brief
description: Game prototype loop — a few genre-shaped questions, a one-page brief the owner approves, a playable first build, scripted headless checks, and a handover that marks every brief line built/missing/broken/not assessed and ends "not yet played by a person". Use when starting a new game idea, prototyping a mechanic cheaply, or growing a prototype one feature per sitting. Not for flashing firmware or replacing playtesting.
---

# 遊戲原型迴圈（一頁簡報→可玩首版→逐行交接）

Source: Donchitos/Claude-Code-Game-Studios (MIT, 44,919 stars, updated 2026-12-29; checked 2026-12-29). Learned as a self-written method summary after safety scan; upstream hooks/scripts and multi-agent studio scaffolding were NOT adopted or run, no keys requested. Complements prototype (throwaway code answering one question) and game-feel/game-balance-analysis: this owns the brief-to-playable-to-handover loop for a whole game idea.

## 1. Questions Before Code
One round of questions picked from the genre: the choices that shape the game, how it should feel, how it looks, how hard it is, the goal. Each question carries a usual answer so "you pick" works. A vague idea ("a racing game") gets two or three one-line pitches to choose from first — do not interrogate a blank.

## 2. One-Page Brief, Owner Approves
Write `design/game-brief.md`: the owner's words kept as typed, the look, the first minute, the challenge, the features, and what is left for later. The owner reads it and says build it or change something first. No build before the brief is approved; the brief is the contract the handover is checked against.

## 3. Playable First Build
A browser game that opens with a double-click, isolated in its own prototype folder: every figure drawn (no emoji art), no copy of another game, not trivially easy. Tuning values live in one config place with seeded randomness so runs are reproducible. Effort is a dial the owner sets — cheaper builds are thinner, say so.

## 4. Checked Before Handover
A few scripted key presses in a headless browser show it opens with no errors and responds. Text too small, overlapping, or off screen and screens that freeze get fixed in one round. Then every line of the brief is marked **built / missing / broken** from screenshots and code, or **not assessed** when it could not be checked (no browser available, check not run). A passing test says nothing about a menu drawn off-screen — visual claims need a screenshot. The handover card says what passed, what is still broken, and what was guessed, and ends: **"Not yet played by a person."** The owner's play is the real test.

## 5. Grow One Feature at a Time
- Each accepted change is a checkpoint to return to; changes are checked against what the owner said to keep and to avoid.
- Tuning requests gain a tweak panel with a slider for every value; the shipped copy is clean, without panel or working files.
- After every feature, replay the same seeded run and show any change — that is the regression check.
- Stories/tickets only when asked. Finishing means a cut list (what to remove), a polish list, and a date the game is to ship.
- Rigor is a setting, not a default: minimal (one-page brief, solo review) for prototypes; full design docs and QA evidence only when the project earns them.

## Verification
- [ ] Brief approved by owner before building; owner's words preserved verbatim in it
- [ ] First build playable by double-click, tuning in config, seeded randomness
- [ ] Headless key-press check ran (or marked not assessed), visual claims backed by screenshots
- [ ] Handover marks every brief line built/missing/broken/not assessed and ends "not yet played by a person"
