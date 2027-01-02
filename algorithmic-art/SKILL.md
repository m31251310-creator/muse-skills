---
name: algorithmic-art
description: Create generative/algorithmic art with seeded randomness and interactive parameter exploration (flow fields, particle systems, noise fields). Use when asked for art made by code, generative art, or a living visual system rather than a static image. Create original work; never copy a living artist's style.
---

# 演算法藝術（先哲學、後系統）

Source: anthropics/skills (Apache-2.0, 214,306 stars, updated 2027-01-02; checked 2027-01-02). Self-written summary; method only. Upstream template files were NOT copied, no CDN/fonts fetched at learn time, no installer run. Complements canvas-design (static piece): this owns living, seeded, parametric systems.

## Two Steps, In Order
1. **Algorithmic philosophy first** (a short .md): name the movement in 1-2 words, then 4-6 paragraphs on how it manifests through computational processes, noise/randomness, particle behavior, temporal evolution, and parametric variation. Each aspect mentioned once; no redundancy. The philosophy is a worldview to be expressed in code, not a picture description — leave interpretive room for the implementation.
2. **Express it as a system** (interactive viewer + algorithm): ~90% algorithmic generation, ~10% essential parameters. Beauty lives in the process; every run is a variation, not a copy.

## Seeded Randomness (Non-Negotiable)
- Always seed both the RNG and the noise generator (`randomSeed(seed)` + `noiseSeed(seed)` in p5.js terms, or the equivalent pair elsewhere). Same seed → identical output, every time; that reproducibility is what makes a variation shareable and a bug reportable.
- The seed is a first-class control in the UI, shown and editable, with prev/next/random seed actions — not buried in code.
- A subtle conceptual seed (the subject the user hinted at) is woven into parameters and behavior, felt rather than labeled; never a literal illustration pasted on top.

## Parameters Emerge From the Philosophy
- Ask "what qualities of this system can be adjusted?" — parameters control quantities the philosophy names (particle count, noise scale/octaves, flow strength, trail fade, equilibrium time), not "pattern type" switches.
- Each parameter gets a sensible range and default tuned so the default seed already looks composed; the extremes should degrade gracefully, not explode.
- Color emerges from system state where possible (velocity, density, age) instead of a static palette applied afterwards; a limited palette still bounds it.

## Craft Rules
- Controlled chaos, not noise: tune until patterns emerge with purpose; if a region is empty or saturated, that is a parameter bug, not "randomness".
- Performance is part of the piece: cap particle counts, precompute noise fields when static, stop or slow at equilibrium instead of burning CPU forever; respect reduced-motion for ambient use.
- Viewer layout: canvas is the hero; controls grouped Seed → Parameters → Colors → Actions (download PNG, reset). Controls never cover the work.
- Originality: build from processes (flow fields, circle packing, L-systems, interference), never imitate a named artist's signature output.

## Verify
- Same seed twice → pixel-identical (or state-identical) result; different seed → same family, different individual.
- Default view needs no slider touching to look finished; every slider visibly changes the system in the direction its label promises.
- Export (PNG) captures exactly what is on screen at the stated seed.
