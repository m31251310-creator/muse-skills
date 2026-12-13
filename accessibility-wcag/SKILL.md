---
name: accessibility-wcag
description: WCAG 2.2 AA audit/fix: contrast, touch targets, focus, keyboard, names.
---

# accessibility-wcag

Source: addyosmani/web-quality-skills accessibility (MIT, ~3.2k stars, updated 2026-08-24; npx not executed). Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
Building/reviewing any UI, especially brand/member colors on light backgrounds. Not a substitute for assistive-tech testing.
## Procedure
1. Lighthouse accessibility audit on rendered page; locate failing nodes, don't grep blindly.
2. Accessibility tree: names/roles/states/landmarks/heading structure.
3. Manual keyboard flow Tab/Enter/Space/Esc; fix source, rerun same audit + manual check.
4. Automation catches only part: Lighthouse 100 != WCAG conformance.
- Contrast AA: text >=4.5:1, large text >=3:1, UI/graphics >=3:1; never color alone for meaning.
- Touch targets >=24 CSS px WCAG floor; primary mobile buttons much larger (>=44).
- Focus visible via :focus-visible >=3:1; never bare outline:none; sticky bars must not fully obscure focus (scroll-margin).
- All keyboard operable, no traps; native button/a/form first; dialog focus trap.
- Meaningful images alt, decorative alt='', icon buttons accessible names; captions/transcripts when possible.
- POUR self-check: Perceivable/Operable/Understandable/Robust.
## Pitfalls
Brand colors on light bg: compute contrast before shipping, not after screenshot complaint.
## Verification
Audit rerun + keyboard walk evidence; contrast numbers for key pairs.
