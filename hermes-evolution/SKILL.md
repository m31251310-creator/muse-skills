---
name: hermes-evolution
description: Skill lifecycle: closed learning loop, candidate promotion gates, archive never delete.
---

# hermes-evolution

Source: NousResearch/hermes-agent method (MIT, 270k+ stars); do not install Hermes itself. Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
After complex tasks (turn experience into reusable skill); periodic skill-library review; writing/revising custom skills.
## Procedure
- Closed loop: after complex work ask what method will recur; record as candidate with scope; promote only after validated use gate (5 uses + 2 improvements) and user consent; patch skill in place when it errs, log patch_count.
- Lifecycle records per skill: use_count, patch_count, last_activity_at, state active/stale/archived, pinned. Update on every real use.
- Long-unused: mark stale, archive if done - never delete skill files; pinned exempt from auto-archive; judge by usage data, not impression.
- Authoring: one-line capability description, no marketing words; sections When to Use/Prerequisites/Procedure/Pitfalls/Verification; simple ~100 lines, complex ~200; Verification = checkable evidence.
- Trajectory compression: goal, key decisions, failures+fixes, verification, file locations; failures as valuable as successes.
## Pitfalls
Never fabricate usage data; start at 0. Do not install/run upstream installers.
## Verification
SKILL.md exists with sections, usage record present, library synced; read back files before claiming learned.
