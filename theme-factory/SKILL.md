---
name: theme-factory
description: Apply a consistent named theme (cohesive color palette with hex codes plus complementary header/body font pairing) to an artifact — slides, docs, reports, HTML pages — by showing theme options, waiting for explicit selection, then applying the chosen theme throughout; or generate a custom theme from a short description and show it for review before applying. Use when styling an artifact needs a coherent visual identity rather than ad-hoc colors.
---

# 主題工廠（先選主題、再套用）

Source: anthropics/skills theme-factory (Apache-2.0 per its LICENSE.txt, 211,913 stars, updated 2026-12-25; checked 2026-12-25). Learned as a self-written method summary after safety scan. Deliberately NOT adopted: copying its bundled theme files/showcase PDF (only the method is learned; palettes are composed per artifact) and any on-demand font downloading (use fonts already available with known license; a new font needs its own license/source check and user confirmation).

## What a Theme Is
A named, reusable bundle: cohesive color palette (hex codes, with roles — background, surface, text, accent), complementary font pairing (headers vs body), and a distinct visual identity suited to a context/audience. One theme per artifact, applied consistently everywhere; ad-hoc per-page colors are the failure mode this prevents.

## Process
1. **Show options visually.** Present a small set of named candidate themes (name + palette swatches + font pairing + one-line character) so the user chooses from something seen, not described. Do not modify the showcase; it is for viewing.
2. **Wait for explicit selection.** No applying on a guess; "whatever" gets re-asked as a concrete choice between two.
3. **Apply the chosen theme throughout:** read its full specification first, then apply colors/fonts consistently across every slide/page/section, checking contrast and readability as you go (never sacrifice legibility for identity).
4. **Verify as a set:** flip through the whole artifact — identity holds, no stray off-theme colors/fonts, text readable on every background.

## Preset Directions (compose palettes fresh; names are archetypes)
Ocean Depths (calm maritime), Sunset Boulevard (warm vibrant), Forest Canopy (earthy grounded), Modern Minimalist (grayscale contemporary), Golden Hour (warm autumnal), Arctic Frost (cool crisp), Desert Rose (soft dusty), Tech Innovation (bold modern), Botanical Garden (fresh organic), Midnight Galaxy (dark cosmic). Pick the archetype that fits audience/context, then build its palette with role-labeled hex codes and a header/body pairing.

## Custom Theme
When no preset fits, generate one from the user's description: give it a similar descriptive name, derive palette + font pairing from the brief, show it for review and verification, and only apply after approval — same explicit-selection gate as presets.

## Rules
- Contrast first: body text meets readability on its background in both light/dark contexts the artifact will be seen in; color alone never carries state.
- Semantic roles over raw hex sprinkled inline; one accent used sparingly beats five competing accents.
- Fonts: available-and-licensed only; pairing must cover the artifact's actual scripts (e.g. Traditional Chinese) — a Latin-only display font needs a stated CJK fallback.
- Theme changes the styling layer only; content, structure, and data stay untouched unless separately asked.

## Verification
- [ ] Options shown visually; explicit selection received before applying
- [ ] Palette role-labeled with hex codes; header/body pairing stated
- [ ] Applied consistently across the whole artifact, no off-theme strays
- [ ] Contrast/readability checked on every background; CJK fallback stated if needed
- [ ] No fonts downloaded or assets copied without license check and confirmation
