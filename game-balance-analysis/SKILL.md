---
name: game-balance-analysis
description: Game numeric balance: goals, executable models, three player archetypes, arrival-time math.
---

# game-balance-analysis

Source: Yuki001/game-dev-skills (147 stars, updated 2026-12-11; no license file upstream - method summary only). Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
EXP curves, leveling, power inflation, enhancement odds, random rewards; any concrete game numbers.
## Procedure
- Separate confirmed rules / computed predictions / design assumptions / unknowns before modeling.
- Pick balance goals first (math relation, difficulty, pacing, strategy diversity, relative value, actual+perceived fairness); state tradeoffs openly.
- Classify option relations: transitive, intransitive (counter cycles), situational, mixed; don't flatten counters into one strength curve.
- Random systems three layers: math distribution, player utility (thresholds/loss/streaks), perceived fairness.
- Executable verification: run baseline/typical/edge scenarios; fixed seeds + distributions for random models; three archetypes (casual/regular/heavy) arrival times.
- Model before parameters: if results clash with known cases, fix model, add regression check.
- End with recommended values/options/verdict + verification plan, translated to player feel (time/tasks per reward).
## Pitfalls
Qualitative-only commentary; linear EXP too fast late, steep exponential kills casuals; expected value hides worst-percentile experience - add pity floors.
## Verification
Model actually ran; every value answers 'how long/how many'; falsifying evidence named.
