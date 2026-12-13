---
name: pixelforge
description: Pure-Python pixel asset generation with locked palette and automated QA.
---

# pixelforge

Source: ervareza/agent-skill-pixel-art (MIT, 26 stars); review scripts before running. Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
Batch pixel icons/tiles/VFX/UI 9-slice; 16x16/32x32 skill nodes, badges, gems locked to one palette; walk cycles; sprite cleanup.
## Procedure
- Choose one project palette first; silhouette readable at small size before color.
- Characters via layered rig (shadow/cape/torso/head/hair/weapon/outline), actions idle/walk/run/attack/cast/hurt/die, parameterized frames.
- Icons/UI: RPG items, 9-slice; tiles: Wang/Blob autotile, isometric, seamless via toroidal noise/Voronoi.
- VFX: seeded procedural effects, reproducible. Cleanup: map dirty AI PNGs to strict palette, remove checkerboard.
- QA mandatory: anti-aliasing, orphan pixels, off-palette colors, jaggies/double pixels, cropping, loop hygiene, seamlessness.
- Web export PNG/GIF + image-rendering: pixelated.
## Pitfalls
Low stars; procedural characters cap below hand-drawn/AI-master quality - icons/tiles fit best. Unlocked palette = inconsistent set.
## Verification
QA all pass; icons readable at 1x and enlarged; exports open in target.
