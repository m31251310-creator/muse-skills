---
name: pixel-art-studio
description: Per-pixel hand-drawn pixel art with render-critique-iterate loop and locked palette.
---

# pixel-art-studio

Source: Gamezxz/pixel-art-studio (MIT, 144 stars); review scripts before running. Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
Fully controlled pixel characters/props/tiles/animation, reproducible and tunable; icon refinement; cleaning AI pixel images to locked palette.
## Procedure
- Loop: render contact sheet -> visually read -> critique vs validation checklist -> edit build script -> re-render; minimum 2-3 rounds.
- Silhouette first (darkest shapes), stack light toward light source, selective outline last; palette locked, hue-shifted 5-step ramps, Bayer dither, mirror/offset; animation frames parameterized (squash/bob/pose).
- Style study: analyze reference (true resolution, palette, ramps, outline, dither) into style card, then draw to card.
- Cleanup pipeline: recover true grid (no mixels), remove checkerboard, harden alpha, denoise, lock shared palette, output clean PNG + regenerable build script.
- Export PNG/GIF/spritesheet + JSON.
## Pitfalls
Rendering without looking is the common failure; diffusion 'pixel style' breaks grid - hand-draw or clean+lock; unlocked palette looks like collage.
## Verification
2-3 iteration records; color/size stats; enlarged view no mixels/orphan noise; GIF loops clean.
