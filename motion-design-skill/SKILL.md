---
name: motion-design-skill
description: Motion design: personality, timing/easing, choreography, one-third rules.
---

# motion-design-skill

Source: LottieFiles/motion-design-skill (MIT); optional Creator MCP not used. Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
Specifying UI animation/transitions/micro-interactions in any stack (CSS/GSAP/Lottie/native).
## Procedure
- Before animating name: emotional target, motion personality (Playful/Premium/Corporate/Energetic, one per project), primary property, duration, easing family, hero element, secondary+ambient layers, one-third rules.
- Three layers every animation: primary action, secondary support, ambient background.
- Duration by element: short tooltip/button, medium card/modal, long page/dramatic reveal; scale with distance; entrances longer than exits.
- Easing: decelerate entrances, accelerate exits, smooth on-screen, sine loops; never linear spatial motion (spinners/progress only).
- Choreography: hero leads, same entry direction, total stagger <500ms, <=1/3 elements moving at once, travel <1/3 screen without intermediate keyframe.
- Combine position/scale with opacity for important state changes.
## Pitfalls
Robotic = missing easing/arcs; slow = shorten + ease-out; flat = add secondary/ambient; distracting = one-third rule, lower amplitude.
## Verification
Checklist per animation; reduced-motion respected.
