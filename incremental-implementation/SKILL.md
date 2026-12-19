---
name: incremental-implementation
description: Deliver multi-file changes in thin, verifiable vertical slices: one logical thing at a time, keep the system working after each slice, scope discipline, safe defaults, rollback-friendly steps.
---

# 增量實作

Source: addyosmani/agent-skills incremental-implementation (MIT, 125,496 stars, updated 2026-12-18; checked 2026-12-18). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
Any multi-file change, new feature from a plan, refactor, or when tempted to write a large amount of code before testing. Not needed for a single-file, single-function change whose scope is already minimal.

## The Increment Cycle
For each slice: implement the smallest complete piece → test → verify it actually works (tests, build, manual check) → save progress (commit only when authorized) → next slice, carrying forward instead of restarting. Each increment leaves the system in a working, testable state; bugs found in slice 1 are cheap, bugs compounded through slices 2–5 are not.

## Slicing Strategies
- **Vertical (preferred):** one complete path through the stack per slice (data + API + basic UI), so each slice is end-to-end usable.
- **Contract-first:** when frontend/backend or two agents work in parallel, slice 0 defines the contract (types/interfaces), then each side builds against it, then integrate.
- **Risk-first:** prove the most uncertain piece first (connection, hardware, third-party API); if it fails, learn before investing in the rest. Especially apt for ESP32/firmware and broker-API work: prove flashing/connectivity on one device/account before building on it.

## Rules
0. **Simplicity first:** ask what is the simplest thing that could work; three similar lines beat a premature abstraction; optimize only after correctness is proven.
0.5. **Scope discipline:** touch only what the task requires. Do not clean up adjacent code, refactor untouched imports, or add unrequested features. Note out-of-scope findings ("noticed but not touching") instead of fixing them.
1. **One thing at a time:** each increment changes one logical thing; do not mix a new feature, a refactor, and a config change in one step.
2. **Keep it compilable:** after each increment the project builds and existing tests pass; never leave a broken state between slices.
3. **Feature flags for incomplete work:** unfinished features stay off by default and opt-in, so small increments can land without exposing half-built behavior.
4. **Safe defaults:** new behavior defaults to the conservative option (disabled, read-only, no notification/order) unless explicitly enabled.
5. **Rollback-friendly:** prefer additive changes; keep modifications minimal; separate deleting something from replacing it; migrations need a way back.

## Working With Agents
Give each agent one slice with explicit in-scope and out-of-scope lists, plus the exact verification commands. Do not re-run a verification command on unchanged code — it adds no information.

## Verification
Each slice: does one thing completely, existing tests pass, build succeeds, type/lint checks pass where the stack has them, new behavior demonstrably works, progress saved with a descriptive record.
