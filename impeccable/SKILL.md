---
name: impeccable
description: Anti-slop UI critique/audit/polish workflow with P0-P3 ranking for existing interfaces.
---

# impeccable

Source: pbakaus/impeccable (Apache-2.0, 125,472 stars, pushed 2026-12-12; upstream npx/binary NOT executed). Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
Reviewing/refining an existing interface; heuristic critique, a11y/performance/responsive audit, targeted polish. New builds: shape first.
## Procedure
- Context first: who/what/constraints plus existing visual system (fonts, palette, spacing, components); every change checked against it.
- Precise verbs, one target at a time: critique, audit (P0 blocking to P3 polish), polish, distill, bolder/quieter, typeset/layout/colorize/animate. Never vague 'make it prettier'.
- Call out AI-slop traces in place: generic fonts, purple-blue gradients, cards-in-cards, gray text on color, icon tiles by every heading, cramped spacing, skipped heading levels. Fix locally, don't rebuild whole page.
- Verify rendered result at real sizes, phone width first, batch fixes per round.
## Pitfalls
Never run upstream installer/binary without explicit user consent and script review. User's aesthetic verdict wins.
## Verification
Report with P0-P3 list and what was fixed per item, screenshot at shipping size.
