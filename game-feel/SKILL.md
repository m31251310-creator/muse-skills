---
name: game-feel
description: Game feel/juice: tiered feedback packages, trauma shake, hit-stop, squash, accessibility switches.
---

# game-feel

Source: gamedev-skills/awesome-gamedev-agent-skills (Apache-2.0, 14,813 stars, updated 2026-12-12). Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
Hits/jumps/pickups/level-ups/buttons feel flat; monster combat, mastery animations, EXP claims; deciding feedback tiers.
## Procedure
- Mechanics first, juice on events (hit/landed/picked_up/died); add event hooks, don't poll.
- One felt hit = 5-8 small feedbacks within ~100ms. Exaggerated but brief; ends at exact rest; tier by importance.
- Tiers via single feedback(tier,pos): small trauma .10-.20 no hit-stop 0-4 particles; medium .30-.50 hit-stop .04-.06s 6-12 particles+flash; large .70-1.00 hit-stop .10-.15s 20-40 particles+flash+scale+numbers.
- Start 2-3 channels per event, add until readable, stop. Hit-stop/shake only for impact events.
- Trauma model: accumulates, decays ~1.2-1.5/s, offset=trauma^2, smooth sine sums, visual layer only, real-time decay.
- Hit-stop: timescale ~0.05 for 40-80ms (heavy 100-150ms), recovery on real clock, latest trigger owns recovery.
- Easing never linear for spatial motion; squash 10-25%; UI pop 150-250ms; knockback fast decay; hit flash 60-120ms.
- Accessibility shipped: shake intensity 0-100%, reduce flash, reduce camera motion, prefers-reduced-motion.
## Pitfalls
Juice on routine actions = noise/dizziness; shake writing entity coords changes gameplay; residual offsets accumulate.
## Verification
Double-trigger test: timescale returns 1.0, trauma to 0, tweens end exactly at rest; real-device readability/comfort.
