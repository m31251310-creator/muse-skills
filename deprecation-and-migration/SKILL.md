---
name: deprecation-and-migration
description: Deprecate and migrate old systems, APIs, features, and database schemas safely — advisory vs compulsory deprecation, strangler/adapter/feature-flag migration patterns, and expand-contract schema changes without downtime. Use when removing or replacing old code, sunsetting a feature, consolidating duplicates, renaming/dropping a production column, or deciding whether to maintain or sunset a legacy system.
---

# 退役與遷移

Source: addyosmani/agent-skills deprecation-and-migration (MIT, 126,087 stars, updated 2026-12-22; checked 2026-12-22). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
Replacing an old system/API/library, sunsetting a feature, consolidating duplicate implementations, removing dead code others still depend on, or planning a new system's lifecycle. Complements incremental-implementation (thin slices) — migration phases are slices with old and new valid at every step.

## Core Principles
- **Code is a liability.** Every line costs tests, patches, dependency updates, and onboarding overhead. Same function with less code → old code goes.
- **Hyrum's Law:** with enough consumers, every observable behavior — bugs, timing, side effects — becomes depended on. Deprecation therefore requires active migration, not just an announcement.
- **Plan removal at design time:** "How would we remove this in 3 years?" Clean interfaces, flags, and minimal surface make future deprecation cheap.

## The Decision
Answer before deprecating: (1) Still unique value? If yes, maintain. (2) How many consumers depend on it? Quantify scope. (3) Does a replacement exist? If no, build it first — never deprecate without an alternative. (4) Migration cost per consumer vs (5) ongoing maintenance cost of keeping it (security risk, time, complexity), compared over 2–3 years.

- **Advisory** (default): optional migration, warnings/docs/nudges, consumers move on their timeline.
- **Compulsory**: hard deadline, only when security, blockage, or unsustainable cost justifies forcing it — and then migration tooling, docs, and support are mandatory. A deadline alone is not a migration plan.

## Migration Process
1. **Build the replacement:** covers all critical use cases, documented, proven in production — not just theoretically better.
2. **Announce and document:** status, replacement, removal date (or advisory), reason, concrete migration steps with examples.
3. **Migrate incrementally,** one consumer at a time: find touchpoints → switch → verify behavior matches → remove old references → confirm no regressions. **Churn rule:** whoever owns the deprecated thing migrates its users or provides a no-migration compatible path; don't announce and walk away.
4. **Remove only at zero usage:** verify via metrics/logs/dependency analysis, then delete code, tests, docs, config, and the deprecation notices themselves.

## Patterns
- **Strangler:** old and new in parallel, shift traffic 0% → 10% → 50% → 100%, remove old at 0%.
- **Adapter:** old interface delegating to new implementation, translating shapes at the boundary, while consumers migrate.
- **Feature flag:** switch consumers one at a time; instant rollback by flipping back.

## Database Schema: Expand/Contract
Never change a column in place — during rollout old and new code run together, and one will query a column that doesn't exist. Additive phases, each independently deployable and reversible:
1. **Expand:** add new column nullable, alongside the old. Deploy.
2. **Dual-write:** app writes both. Deploy.
3. **Backfill** existing rows in throttled batches, off the hot path (one giant UPDATE locks the table).
4. **Switch reads** to the new column, keep dual-writing. Deploy and bake.
5. **Contract:** stop writing old; drop it in a separate, later deploy.

Rules: additive first, destructive last and alone; every migration has a tested down path before merge; large indexes built without blocking writes; decouple risky cutovers behind a flag.

## Zombie Code
No owner, no recent commits, but active consumers, failing tests, vulnerable dependencies. Two exits only: assign an owner and maintain it, or deprecate with a concrete plan. Limbo is not an option.

## Red Flags
Deprecation with no replacement; announcement with no tooling; "soft" deprecation advisory for years; new features added to a deprecated system; removal without verifying zero consumers; schema change coupled to the code change in one deploy; column renamed/dropped in place; migration with no tested down path.

## Verification
- [ ] Replacement production-proven, covers critical use cases
- [ ] Migration guide with concrete steps; compulsory deprecation has tooling
- [ ] All consumers migrated, verified by usage evidence (not assumption)
- [ ] Old code/tests/docs/config/notices fully removed, no references remain
- [ ] Schema changes shipped expand → backfill → contract; old+new valid at every deploy
- [ ] Destructive steps in their own deploy after no code references the old shape
