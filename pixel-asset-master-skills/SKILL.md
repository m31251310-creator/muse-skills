---
name: pixel-asset-master-skills
description: Standardized pixel asset pipeline: spec lock, palette, generation, QA, export.
---

# pixel-asset-master-skills

Source: 424431185/pixel-asset-master-skills (MIT, 137 stars); upstream scripts NOT copied/executed, optional image APIs not used. Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
Producing pixel sprites/tiles/icons/UI/VFX/backgrounds as PNG + sprite sheets with palette and manifest.
## Procedure
- Strict order: brief -> project -> style confirm -> strategy confirm -> generate -> post-process -> export. Blocking steps wait for user.
- Spec lock file is contract: canvas size, palette, style; re-read before every asset; all colors/sizes from spec.
- Style tiers: NES 16/32px 4-8 colors, SNES 32/64 8-16, modern 32/64 16-32, minimal 8/16 2-4, denser tiers up.
- Strategy six: canvas, asset count, platform, palette, outline/dither style, animation (directions/actions/frames).
- Generate one by one: visual build, QA gate, design note per asset.
- Tiles: strict palette quantization, no AA/semi-transparent edges, irregular non-geometric patterns for repeatable terrain, ~70/15/10/5 color distribution, seamless wrap, feature density <=1%, 2x2 tile test.
- Export PNGs, sheet, palette files, manifest.
## Pitfalls
No external image API keys in chat/projects; scripts must be reviewed before any run; palette drift if spec not locked.
## Verification
QA per asset: palette-only colors, no orphan pixels, readable silhouette at native size, seamless tiles pass 2x2.
