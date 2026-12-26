---
name: web-design-guidelines
description: Review UI code against web interface guidelines (accessibility, focus, forms, animation, typography, performance, touch, dark mode, i18n) and report terse file:line findings. Use when asked to review UI, audit design/UX/accessibility, or check a site against best practices. Not for building new UI from scratch (frontend-design) or deep WCAG conformance audits.
---
# 網頁介面準則審查（file:line 逐條對照）

Source: vercel-labs/agent-skills web-design-guidelines (MIT per repo README, 36,372 stars, updated 2026-12-26; checked 2026-12-26). Learned as a self-written method summary after safety scan; its guideline-update curl step was not run and no network rules are fetched at review time. Complements accessibility-wcag (conformance) and frontend-ui-engineering (building): this owns the fast pre-ship checklist review of existing UI code.

## Process
1. Read the specified files (or ask which files/pattern).
2. Check against every rule category below.
3. Output grouped by file, terse `file:line - issue` findings, `✓ pass` for clean files. State issue + location; explain only when the fix is non-obvious. No preamble.

## Rule Categories
- **Accessibility:** icon-only buttons need `aria-label`; form controls need label; semantic HTML before ARIA (`<button>` actions, `<a>` navigation, never `<div onClick>`); images `alt` (empty if decorative), decorative icons `aria-hidden`; async updates `aria-live="polite"`; hierarchical headings + skip link; media captions/keyboard support.
- **Focus:** visible `focus-visible` indicator; never remove outline without replacement; sticky chrome must not cover the focused element.
- **Forms:** correct `type`/`inputmode`/`autocomplete`/meaningful `name`; never block paste; clickable labels; inline errors + focus first error; submit stays enabled until request starts, then spinner; warn before navigating away with unsaved changes.
- **Animation:** honour `prefers-reduced-motion`; animate `transform`/`opacity` only; never `transition: all`; interruptible; pause/stop/hide controls for autoplay motion over 5s.
- **Typography/content:** ellipsis character, curly quotes, non-breaking spaces with units, tabular numbers for numeric columns, balanced heading wrap; containers handle long/empty/very-long user content (`min-w-0`, truncate/line-clamp, real empty states).
- **Images/performance:** explicit width/height (no CLS), lazy below fold, priority above fold; virtualise lists over ~50 items; no layout reads in render; batch DOM reads/writes.
- **Navigation/state:** URL reflects filters/tabs/pagination; real links for navigation (cmd-click works); destructive actions need confirmation or undo, never immediate.
- **Touch/layout:** `touch-action: manipulation`, overscroll containment in modals/drawers, safe-area insets for full-bleed, no unwanted scrollbars, flex/grid over JS measurement, drag alternatives for gesture-only actions, `autoFocus` sparingly (never mobile by default).
- **Dark mode/i18n:** `color-scheme` on root, `theme-color` matches background, native select colours set explicitly; `Intl.DateTimeFormat`/`Intl.NumberFormat` instead of hardcoded formats; `translate="no"` on brand names/code tokens.
- **Copy:** active voice, specific button labels, error messages include the fix/next step, second person.

## Anti-patterns to Flag
Zoom disabled (`user-scalable=no`), paste blocked, `transition: all`, outline removed without replacement, click-handler divs, dimensionless images, unvirtualised large lists, unlabelled inputs/icon buttons, hardcoded date/number formats, unjustified `autoFocus`, animated GIF where muted video works, gesture-only actions.

## Verification
- [ ] Every category checked, not just the obvious ones
- [ ] Findings are `file:line` and terse; clean files marked pass
- [ ] No rules fetched from the network mid-review; checklist version is the one in this file
