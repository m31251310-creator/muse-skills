---
name: unslop
description: Remove the AI-generated look from a UI without changing what the product is — audit the tells, set a direction derived from the product itself, then fix spacing, color, icons, copy, type, layout, details, visuals and motion in that order, ending with a screen only this product could have. Use when asked to polish, clean up or redesign a screen that looks AI-generated (purple gradients, glows, gradient text, emoji labels, hype badges, uneven spacing).
---

# 去 AI 味 UI（安靜外框、一個亮點）

Source: heydamir/unslop by Damir Sokolovsky (CC BY 4.0, 36,002 stars, updated 2027-01-01; checked 2027-01-01). This is a self-written adaptation summary; credit kept per CC BY 4.0. Upstream scripts (snapshot/story render) were NOT run or adopted, no keys requested. Complements impeccable (design vocabulary/critique) and frontend-design: this owns the ordered de-slop pass over an existing screen.

## Core Idea
AI-looking UI fails predictably: everything glows, every label has an emoji, spacing is arbitrary, copy shouts. Fix the craft, keep the product — features, content and section order stay; every size, color, word and image becomes deliberate. Removing slop is half the job: clean-but-generic is the next template. Richness goes into one or two memorable content moments (a rendered object, a real chart, an image from the product's world); the chrome (nav, buttons, borders, labels) stays quiet. One bright element per screen, text on calm space, previews that look like the real product with plausible data.

## Run Order
1. **Look at the screen** as users see it (render/screenshot), not only code.
2. **Audit**: list every tell, one line each with where it lives. For Chinese/Japanese/Korean screens, script rules win where they differ (proper font family for the script, no italic, line-breaking for the script, lang set).
3. **Decide how much to change**: heavy slop → full process; light slop → polish mode (fix only audit findings, direction from existing brand, bigger ideas as suggestions); no slop → say so, at most 2-3 small refinements with exact values, apply only on agreement. Never change a good screen just to differ.
4. **Direction first, then stop for approval** (unless told to just do it): five lines derived from what the product does and for whom, never from trends — Product (one plain sentence), Character (2-3 concrete words; "clean/modern/minimal/premium" banned, they fit every template), World (the place/material the product belongs to; sets neutral tint, accent, visual), Moments (1-2 places richness lives), Signature (one small detail only this product would have, used consistently). A real existing brand (logo, color, typeface) is kept and built around; gradient+sparkle+glow is slop even in a logo.
5. **Nine passes in order**, each finished across the whole screen before the next: spacing → color → icons → copy → type → layout → details → visuals → motion. Spacing first (rhythm changes how everything reads), copy before type/layout (headline length decides size/placement), visuals/motion last (fit a screen that already works).
6. **Check** against the audit list on a fresh render; fix anything still listed. Render at most ~3 times per run.
7. **Report** direction + a few lines per pass. Generated images cost money: show prompt/model/size with the direction and ask first, even under "just do it".

## The Passes (essence)
- **Spacing**: 4px grid; same thing same size; space inside a group < space between groups; icons/labels/numbers each in one aligned column; padding follows density (panels ~16, cards 20-24, page edges 24-32); kill one-off values that break rhythm.
- **Color**: one neutral ramp tinted toward the world; three text roles (primary/secondary/muted); one accent in the chrome, used rarely (primary action, selection, the one number that matters); rich color only inside the moments, each hue meaning something; accent-with-text contrast ≥4.5:1; no hue gradients, gradient text, colored glows/shadows, blobs, neon borders; hairline borders; dark-theme depth from surface steps, not shadows. Dashboards stay neutral — content carries color.
- **Icons**: emoji-as-icon becomes a line icon from one set, one size/stroke, colored by text role, fixed box width and gap; drop icons that add nothing.
- **Copy**: headlines say what it does for whom, in plain words, using facts already present — invent none; no exclamation marks, no greeting headlines, short labels, changes state their comparison, short strings end without periods, no hype words; unverifiable claims are confirmed-and-quieted or removed; proof (counts, testimonials, logos) only from the page or the owner, never fabricated — keep a visible placeholder or remove; mock preview data looks real, marketing proof never does.
- **Type**: family chosen for character (keep a real brand font); few sizes, weights 400/500 (600 rare), hierarchy from size+color not weight; sentence case, no wide-tracked uppercase labels; tabular numbers, one format; no italic emphasis.
- **Layout**: keep sections/order; real app proportions (never shrink an app into a narrow centered column); hero is a scene or asymmetric split, not stacked-and-centered; one primary + at most one secondary action; first screen composed whole, no dead band; mobile stacks in reading order, nothing below 11px.
- **Details**: nested radii (inner = outer − padding, floor 4; not everything a pill); counts/meta as quiet text; charts on muted grid, one accent per chart, one main chart clearly biggest, chart type matched to data; stat cards are numbers, not decoration; vary card sizes for rhythm; active state = surface step + hairline, hover/focus visible inside palette; signature detail appears where it belongs and nowhere else.
- **Visuals**: decorative filler (blobs, orbs, glowing grids, hologram robots) goes; dashboards rarely need generated images — moments come from the product itself; generate only for hero scenes, empty states, onboarding, marketing, or on request; take qualities from references, never their subject/layout.
- **Motion**: remove looping/bouncy/parallax motion that explains nothing; keep feedback motion; name transitioned properties, never animate layout properties; one easing curve, few durations; at most one entrance.

## Do Not
Rename the product, change what it is, replace removed decoration with new decoration or swap one trend for another, invent features/claims/data, or fall back to the same look for every product.

## Verification
- [ ] Direction written (5 lines) and approved before editing; every pass follows it
- [ ] Spacing on 4px scale, equal things equal sizes, columns aligned
- [ ] One tinted neutral ramp, three text roles, one accent ≥4.5:1; no gradients/glows/blobs
- [ ] No emoji in interface; one icon set, one size/stroke
- [ ] Copy plain and specific; no hype, no unverified claims, no fabricated proof
- [ ] Template check: swapping in another product's name would NOT still fit
