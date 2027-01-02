---
name: accessibility-engineering
description: Audit an existing interface for WCAG 2.2 AA conformance and remediate verified violations — automated scan first, then keyboard/screen-reader/visual manual passes. Use before shipping a user-facing change, when a11y issues are reported, or when triaging axe/pa11y findings. Not for building new components from scratch (that is frontend-ui-engineering / accessibility-wcag).
---

# 無障礙工程（稽核與修復）

Source: addyosmani/agent-skills (MIT, 127,906 stars, updated 2027-01-02; checked 2027-01-02). Self-written summary; method only. Upstream audit script and npx tool invocations were NOT run or adopted as-is — if automated tools are used, pin versions and get approval first like any dependency. Complements accessibility-wcag (build-time rules): this owns audit → triage → remediation of an interface that already exists.

## Order of Work
1. **Route construction away**: new components, interaction patterns, focus management → build-time skill first. Return here once the interface exists.
2. **Automated audit** (axe-core / pa11y class tools): a smoke test, not proof of conformance. Group findings by severity — Critical (blocks screen-reader access: missing alt on informative images, empty buttons), Serious (low contrast, missing labels), Moderate (heading skips, redundant ARIA), Minor (missing lang on inner elements). Verify each finding is real by inspecting the element; automated tools produce false positives.
3. **Manual passes** (mandatory; automation cannot prove these):
   - Keyboard: Tab through everything (focus always visible), Enter/Space activate, Escape closes modals, arrows in lists, no keyboard traps.
   - Screen reader: navigate by heading, landmark, and link (links must make sense out of context); form labels and errors announced; dynamic updates announced.
   - Visual: contrast 4.5:1 text / 3:1 large text / 3:1 UI components; 200% zoom without breakage or overlap; forced-colors mode; prefers-reduced-motion disables animation; focus ring visible on every background.
4. **Fix in this order**: root cause first (div → button, add label, real alt text); ARIA only as a bridge where native HTML cannot express the pattern; re-run automated + manual check after each fix.

## Rationalizations to Reject
- "Fix a11y later" — remediation compounds; audit before shipping.
- "Axe passed, we're done" — a green score is not conformance; keyboard and screen-reader behavior still unproven.
- "Internal tool, doesn't need it" / "few users" — requirement, not a usage-share calculation; keyboard access and clear structure help everyone.
- "aria-label everywhere" — semantic HTML first; ARIA overuse is maintenance debt.
- "The design system handles it" — primitives may be accessible; composition decides whether the page is.

## Red Flags
Clickable-but-not-focusable elements; color as the only state signal; focus outline removed without replacement; unlabeled inputs/buttons/links; skipped heading levels; modals that don't trap and restore focus; meaningful images without alt (or decorative ones without empty alt); touch targets under the WCAG 2.2 AA 24×24 CSS px size-or-spacing rule (44×44 is the AAA target); autoplaying media without controls; low-contrast placeholder text.

## Verification
- [ ] Automated audit: no Critical or Serious violations
- [ ] All interactive elements keyboard-operable, focus order matches visual order
- [ ] Screen-reader heading/landmark/link navigation verified with a named browser + AT pair — or recorded as untested, never reported as verified
- [ ] Contrast, 200% zoom, reduced-motion, forced-colors checked
- [ ] Every input labeled; dynamic changes announced (aria-live where appropriate)
