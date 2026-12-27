---
name: codebase-design
description: Design deep modules — lots of behaviour behind a small interface at a clean seam — using one shared vocabulary (module, interface, depth, seam, adapter, leverage, locality). Use when designing or improving a module's interface, hunting deepening opportunities, deciding where a seam goes, or making code more testable/AI-navigable. Not for naming domain concepts (domain-modeling) or wire-format API contracts (api-and-interface-design).
---
# 程式碼庫設計（深模組詞彙）

Source: mattpocock/skills codebase-design incl. DEEPENING.md and DESIGN-IT-TWICE.md (MIT, 358,092 stars, updated 2026-12-27; checked 2026-12-27). Learned as a self-written method summary after safety scan; no installer/script run, no keys requested. Complements api-and-interface-design (contract semantics) and domain-modeling (domain language): this owns module shape and where behaviour hides.

## Core Idea
Aim for **deep modules**: a lot of behaviour behind a small interface, placed at a clean seam, testable through that interface. Depth buys **leverage** for callers and **locality** for maintainers (change, bugs, knowledge, verification concentrate in one place).

## Vocabulary (use exactly; consistent language is the point)
- **Module**: anything with an interface and an implementation — function, class, package, or tier-spanning slice. Avoid "component/service/unit".
- **Interface**: everything a caller must know to use it correctly — signature plus invariants, ordering constraints, error modes, required config, performance characteristics. Avoid bare "API/signature" (too narrow).
- **Implementation** vs **Adapter**: implementation is the body inside; an adapter is a concrete thing satisfying an interface at a seam (role, not substance). A small adapter can hide a large implementation and vice versa.
- **Depth**: behaviour exercised per unit of interface learned. Deep = much behaviour, small interface. Shallow = interface nearly as complex as the implementation (pass-throughs).
- **Seam**: where behaviour can be altered without editing in that place; the location the interface lives. Avoid "boundary" (overloaded with bounded context).

## Principles
- Depth is a property of the interface, not the implementation; internally a deep module may compose small swappable parts behind **internal seams** that never leak into the external interface.
- **Deletion test**: imagine deleting the module. Complexity vanishes → it was a pass-through. Complexity reappears across N callers → it was earning its keep.
- **The interface is the test surface.** Callers and tests cross the same seam; wanting to test past it means the shape is wrong. Tests assert observable outcomes, survive internal refactors.
- **One adapter = hypothetical seam; two adapters = real one.** Don't introduce a seam/port unless something actually varies across it (typically production + test).
- Designing an interface, ask: fewer methods? simpler params? more complexity hidden inside?
- Testability: accept dependencies, don't create them; return results instead of producing side effects; small surface = fewer tests, simpler setup.
- Rejected framings: depth as impl-lines/interface-lines ratio (rewards padding); "interface" as just the type keyword.

## Deepening a Cluster (by dependency category)
1. **In-process** (pure computation, no I/O): always deepenable — merge, test through the new interface, no adapter.
2. **Local-substitutable** (local stand-ins exist, e.g. in-memory DB/fs): deepenable with the stand-in in the test suite; seam stays internal.
3. **Remote but owned** (own services over a network): define a port at the seam, inject transport as adapter; in-memory adapter for tests, HTTP/queue adapter in production.
4. **True external** (third-party services): injected port, mock adapter in tests.
- Replace, don't layer: once interface-level tests exist, delete the old shallow-module unit tests they supersede.

## Design It Twice (exploring alternatives)
First interface ideas are rarely the best. Frame the problem space first (constraints, dependency category, a grounding code sketch — not a proposal), then spawn 3+ parallel agents with fresh contexts, each under a different constraint: minimise interface (1–3 entry points), maximise flexibility, optimise the common caller, or ports-and-adapters. Each returns interface, usage example, what it hides, dependency strategy, and trade-offs. Present sequentially, compare on depth/locality/seam placement, then give an opinionated recommendation or hybrid — not a menu.

## Verification
- [ ] Vocabulary used consistently; no "component/boundary" drift
- [ ] Candidate modules pass the deletion test; shallow pass-throughs named
- [ ] Every seam has two real adapters or is removed
- [ ] Tests cross the interface only and assert observable outcomes
