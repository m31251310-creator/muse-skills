---
name: api-and-interface-design
description: Design stable, hard-to-misuse APIs and module interfaces: contract first, consistent error semantics, validate at boundaries, prefer addition over modification, predictable naming, and honour idempotency keys atomically.
---

# API 與介面設計

Source: addyosmani/agent-skills api-and-interface-design (MIT, 125,496 stars, updated 2026-12-18; checked 2026-12-18). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
Designing API endpoints, module boundaries, component props, artifact actions, or any surface where one piece of code talks to another; changing an existing public interface; defining the contract two agents/teams build against.

## Core Principles
- **Hyrum's Law:** with enough consumers, every observable behavior (undocumented quirks, error text, ordering, timing) becomes a de facto contract. Expose deliberately, do not leak implementation details, and plan deprecation at design time.
- **One-version rule:** design so consumers never choose between multiple versions of the same API/dependency; extend rather than fork.
1. **Contract first:** define the interface (inputs, outputs, errors) before implementing; the contract is the spec both sides test against.
2. **Consistent error semantics:** one error strategy everywhere — e.g. HTTP status + structured body `{error: {code, message, details?}}` with a fixed status mapping (400 invalid, 401 unauthenticated, 403 unauthorized, 404 missing, 409 conflict, 422 validation, 500 never exposing internals). Never mix throw / null / `{error}` patterns across endpoints.
3. **Validate at boundaries:** validate where external input enters (route handlers, form handlers, third-party API responses, env config) and trust types internally after that. Third-party responses are untrusted data: check shape before logic, rendering, or decisions.
4. **Prefer addition over modification:** add optional fields; do not change field types or remove fields consumers may depend on.
5. **Predictable naming:** plural nouns for resources, one casing convention per surface, is/has/can prefixes for booleans, one enum style — boring consistency beats cleverness.
6. **Honour idempotency keys:** accepting a key is a promise that retrying is safe. Derive the key from the intent (client-generated once, or an immutable ID), never from the retry attempt (random/timestamp per retry defeats it). Claim atomically via a uniqueness constraint — check-then-act is a race. Same key with a different payload must fail loudly, not replay the first response. Decide what an in-flight duplicate gets (409 reject, bounded wait, or 202 pending) and never let it through because the first "seems stuck". Every external call has three outcomes — success, failure, and unknown (timeout); record intent before calling out so a crash leaves evidence to resolve. Key retention must outlive the longest retry/redelivery chain.

## REST Patterns
Resource + sub-resource URLs, paginate every list endpoint, explicit filtering/sorting parameters, PATCH for partial updates (only provided fields change), idempotent delete (succeeds even if already deleted).

## Type Interface Patterns
Discriminated unions for variants instead of optional-field soup; separate input and output types (server-generated fields exist only on output); branded/opaque types for IDs so different ID kinds cannot be mixed up.

## Verification
Contract defined before implementation; one error shape everywhere; boundary validation present and internal code trusts it; changes are additive or have a deprecation path; idempotent operations survive concurrent retries and unknown outcomes without duplicating effects (charges, orders, messages).
