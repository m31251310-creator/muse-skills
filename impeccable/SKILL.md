---
name: impeccable
description: Design vocabulary and review loop for existing interfaces — name one precise move (bolder/quieter/distill/typeset/layout/polish/harden) aimed at one narrow target, critique against usability heuristics, audit accessibility/performance/theming/responsive with P0–P3 findings, and scan for generic AI-design tells. Use when a page or component looks generic, needs a directed design change instead of "make it pop", or needs a scored design review before shipping. Not for building a brand identity from scratch.
---

# 設計詞彙與評審（精準下令＋critique/audit）

Source: pbakaus/impeccable (Apache-2.0, 132,237 stars, updated 2026-12-29; checked 2026-12-29). Learned as a self-written method summary after safety scan; upstream `npx` installer, design hook, engine-binary download, live-mode script execution, and telemetry were NOT adopted or run, no keys requested. Complements frontend-design (building) and web-design-guidelines (rule audit): this owns directing one design move and scoring what exists.

## Context Before Moves
Two short context files keep every later change on-brand: a product brief (who it is for, what it must do, constraints — ask only what cannot be inferred from the code) and a design-system capture (existing colors, type, spacing, components as actually used). Read both before steering; update them when a decision changes, or later moves drift.

## Name the Move, Narrow the Target
Vague direction ("make it pop", "looks off") makes the agent guess. Use a named move on a narrow target — one section reviewed closely beats a whole page at a glance:
- **Steer**: bolder (amplify a safe design), quieter (tone down a loud one), distill (remove what the page does not need), colorize, typeset (fonts/hierarchy/sizing), layout (spacing/rhythm), animate (transitions/feedback), delight (personality), overdrive (shaders/spring/scroll effects — only when the surface earns it).
- **Finish**: polish (final pass before shipping), harden (errors, i18n, overflow, edge cases), clarify (rewrite unclear copy), adapt (screen sizes/devices), optimize (loading/rendering), onboard (first-run and empty states).
- **Plan**: shape (plan UX before code), extract (pull repeated patterns into the design system).

One move, one target, then re-check. Stacking moves in one pass hides which change helped.

## Critique and Audit Are Different Reviews
- **Critique** scores the design against usability heuristics and ranks what to fix first — a UX judgment, ordered by user impact.
- **Audit** is the technical quality report: accessibility, performance, theming, responsive behavior, findings ranked P0 (blocking) to P3 (polish).
Run critique to decide direction, audit to decide shippability. Do not merge them into one undifferentiated list.

## Slop Tells to Scan For
Generic AI-design defaults that recur across models: one font for everything, purple-to-blue gradients, cards nested in cards, gray text on colored backgrounds, a rounded-square icon tile above every heading, cream background with thin serif and pill buttons. Also quality tells: cramped padding, skipped heading levels, low contrast, tiny text. Source-only checks catch pattern tells; contrast and text-size need the rendered page — check both, and say which kind of check was actually done. Waivers must carry a reason and be re-checked for staleness; a waiver that no longer matches anything silently swallows the next finding.

## Rules
- Strongest on interfaces that already exist: point at a page/component and iterate; new pages need the product brief first.
- Never inject live-edit tooling into a deployed site or weaken production CSP for it; local checkout only.
- Hooks that run outside approval and auto-downloaded binaries are a supply-chain decision for the owner, never a silent default.

## Verification
- [ ] Product brief and design-system capture read (or created) before steering
- [ ] Each change is one named move on one narrow target, re-checked after
- [ ] Critique (UX, ranked by impact) and audit (technical, P0–P3) reported separately
- [ ] Slop scan states whether rendered-page checks (contrast/text size) actually ran
