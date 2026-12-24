---
name: frontend-ui-engineering
description: Build production-quality, accessible, responsive user-facing UI: composition over configuration, simplest state that works, design-system adherence without the generic AI aesthetic, keyboard/ARIA/focus discipline, and every loading/empty/error state designed. Use when building or modifying interfaces, pages or components, implementing layouts or state, or when output must look production-made rather than AI-generated.
---

# 前端 UI 工程

Source: addyosmani/agent-skills frontend-ui-engineering (MIT, 126,501 stars, latest commit 2026-12-22; checked 2026-12-24). Learned as a self-written method summary after safety scan; no upstream installer/script was executed. Complements frontend-design (visual direction) and accessibility-wcag (audit) — this owns building the component correctly in the first place.

## When to Use
New components/pages, modifying user-facing interfaces, responsive layouts, adding interactivity/state, fixing visual or UX issues. Verify with the project's own test/type/lint commands; never install a framework or runner just to check — if none exists, review against the checklist and say what could not be run.

## Component Architecture
- Colocate component, tests, stories, hook, types in one folder.
- Composition over configuration: nested composable pieces (Card > CardHeader/CardBody) beat one component with a dozen variant/content props.
- One component, one job; over ~200 lines is a split signal.
- Separate data fetching (container: loading/error/empty branches) from presentation (pure render of given data). Every container branch is a designed state, never a blank screen.

## State: Simplest That Works
Local state → lifted (2–3 siblings) → context (theme/auth/locale, read-heavy) → URL state (filters/pagination/shareable) → server state with cache → global store only for complex app-wide client state. Prop drilling past 3 levels means restructure or context, not more props.

## Design System Adherence
- Reference-led quality: when a distinct direction is needed, study 2–3 trusted reference screens, record hierarchy/density/navigation/controls/responsive/interaction decisions, write a short design contract (screen's job, primary action, required states, responsive rules, patterns to reject), then rebuild the structure in the product's own tokens and language. References are evidence, never templates; never copy branding, proprietary text, imagery or exact layout.
- Avoid the AI aesthetic: purple/indigo everything, excessive gradients, maximum rounding everywhere, generic hero sections, lorem-ipsum copy (hides wrapping/overflow problems — use realistic content), oversized uniform padding, stock card grids, layered shadows. Each signals template, not product.
- Spacing on the project's scale only (no invented 13px); type hierarchy h1→h2→h3→body→small without skipping levels or styling non-headings as headings; semantic color tokens (text-primary, bg-surface) not raw hex; contrast 4.5:1 normal / 3:1 large; never color alone to convey state.

## Accessibility (WCAG 2.1 AA)
Menus/dialogs/tabs/listboxes/comboboxes follow the WAI-ARIA APG pattern exactly. Interactive elements are real buttons/links (keyboard-focusable by default), never clickable divs. Icon-only controls get aria-label; inputs get labels. Dialogs move focus in on open and trap it. Empty/error states use role="status" with a heading, explanation and next action.

## Responsive and Loading
Mobile-first, expanding at breakpoints; test 320 / 768 / 1024 / 1440px. Content loading uses skeletons (role="status", aria-busy), not spinners. Optimistic updates cancel in-flight refetch, snapshot for rollback, and refetch on settle so the server copy wins.

## Red Flags
Components over 200 lines; inline styles or arbitrary pixel values; missing loading/empty/error/permission states; no keyboard pass; red/green as sole state signal; generic AI look; "responsive/accessibility later" (retrofitting costs multiples); unstyled UI because "design isn't final" — use system defaults.

## Verification
- [ ] Renders without console errors; Tab reaches and operates every interactive element
- [ ] Screen reader conveys content and structure; no axe/devtools accessibility warnings
- [ ] Works at 320/768/1024/1440px; loading, empty, error, success, permission states handled where applicable
- [ ] Spacing, colors, typography follow the project's design system; realistic content, not placeholder
- [ ] Checks run are the project's own; anything not runnable is stated, not silently skipped
