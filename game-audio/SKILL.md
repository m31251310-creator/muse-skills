---
name: game-audio
description: Procedural Web Audio SFX/BGM: playTone/playNotes/playNoise, master bus, gesture unlock.
---

# game-audio

Source: PlayableIntelligence/game-creator (MIT, 400 stars, updated 2026-12-12); Strudel AGPL optional, not used. Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
Browser game/space sound without audio files: level-up, hit, explosion, EXP claim, UI click, BGM.
## Procedure
- Single AudioManager + master GainNode; events bridge to sounds; BGM step sequencer on audio clock.
- playTone(freq,type,dur,gain,filter): oscillator -> lowpass -> gain exponential decay to 0.001 -> master.
- playNotes(notes,...): scheduled arpeggios. playNoise(dur,gain,lpf,hpf): noise buffer + filters for explosion/whoosh.
- Recipes: level-up square arpeggio C4-E4-G4-C5-E5; score E5-B5; hit low square 65Hz; click sine 523Hz; swing noise.
- BGM: schedule ~100ms ahead, check every 25ms, pattern arrays with variation; never setTimeout for rhythm.
- Mix: master 0.2-0.5, per-sound envelope, BGM under SFX, mute+volume persisted; pitch/gain jitter +-5%; cap simultaneous sounds.
## Pitfalls
AudioContext outside gesture stays suspended silently - init/resume in pointerdown/keydown. No exponential tail = clicks. Stop/disconnect finished nodes.
## Verification
Play each sound in browser; gesture-before silent/after normal; offline render peak 0.05-0.99 ending silent; rapid triggers no clipping/node leak.
