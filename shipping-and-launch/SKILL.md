---
name: shipping-and-launch
description: Prepare production launches safely — pre-launch checklist (code, security, performance, accessibility, infrastructure, docs), feature flags, staged rollout with advance/hold/rollback thresholds, post-launch verification, error-budget gates, and a written rollback plan. Use when deploying a feature to production, releasing a significant change, migrating data or infrastructure, opening a beta, or asking what must be in place before shipping.
---

# 上線與發布

Source: addyosmani/agent-skills shipping-and-launch (MIT, 126,304 stars, pushed 2026-12-22; checked 2026-12-23). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
First production deploy, significant user-facing release, data/infrastructure migration, beta opening — any deployment carrying risk, which is all of them. Complements ci-cd-and-automation (gates on every change) and verify_production_delivery (checking the shipped state): this skill owns the launch decision, rollout pacing, and rollback readiness. Every launch should be reversible, observable, and incremental; success is defined before shipping, not after.

## Pre-Launch Checklist
- **Code:** all tests pass, build clean, lint/type checks pass, reviewed, no launch-blocking TODOs or debug logging, expected failure modes handled.
- **Security:** no secrets in code or version control, dependency audit free of critical/high findings, input validation on user-facing endpoints, auth checks in place, security headers, rate limiting on auth endpoints, CORS pinned to specific origins.
- **Performance:** Core Web Vitals in "good" range, no N+1 on critical paths, images optimized, bundle within budget, indexes on hot queries, static caching configured.
- **Accessibility:** keyboard navigation, screen-reader structure, WCAG AA contrast (4.5:1 text), focus management for modals/dynamic content, descriptive field-associated errors.
- **Infrastructure:** production env vars set, migrations applied or ready, DNS/SSL, CDN, logging and error reporting live, health endpoint responding.
- **Docs:** README/setup, API docs, ADRs for architectural decisions, changelog, user-facing docs current.

## Feature Flags
Decouple deployment from release: deploy with flag OFF → enable for team/beta → gradual rollout (5% → 25% → 50% → 100%) monitoring at each step → remove flag and dead path after full rollout. Every flag has an owner and an expiration date; clean up within ~2 weeks of full rollout; do not nest flags; test both states in CI. Even "simple" changes benefit from a kill switch.

## Staged Rollout and Thresholds
Sequence: staging (full suite + manual smoke of critical flows) → production flag OFF (health check, no new errors) → team ON (24h watch) → canary 5% (24–48h, compare against baseline) → 25/50/100% with the same monitoring and the ability to step back at any point → full rollout, monitor a week, clean up the flag.

Decide by numbers, not optimism:
- Error rate within 10% of baseline → advance; 10–100% above → hold and investigate; >2x → roll back.
- P95 latency within 20% → advance; 20–50% → hold; >50% → roll back.
- New client JS errors in >0.1% of sessions, business metrics down >5%, data-integrity issues, or a discovered vulnerability → roll back immediately.

## Monitoring and First Hour
Watch application (error rate by endpoint, p50/p95/p99 latency, volume, key business metrics), infrastructure (CPU/memory, DB pool, disk, queue depth), and client (Web Vitals, JS errors) signals. Errors are reported server-side without exposing internals to users. In the first hour: health endpoint 200, no new error types, latency normal, critical flow tested manually, logs flowing and readable, rollback mechanism confirmed (dry run if possible). Someone owns watching the deploy — no unattended launches.

## Error Budget Gate
Remaining error budget decides pace objectively: >20% ship normally with close monitoring; 0–20% slow rollouts only, no high-risk changes; exhausted → freeze feature work and focus on reliability until reset. A high burn rate during canary is a hold signal even when every other threshold looks green.

## Rollback Plan (written before deploying)
Trigger conditions with numbers; steps (disable flag first, or redeploy previous version); verification after rollback (health, error monitoring); who is notified; database considerations (migration rollback verified, new-feature data preserved or cleaned); expected time to roll back (flag <1 min, redeploy <5 min, DB <15 min). Rolling back is responsible engineering, not failure.

## Red Flags
No rollback plan; no production monitoring; big-bang release with no staging; flags without owner/expiry; production config done from memory instead of code; shipping late on a Friday; error budget exhausted but feature pace unchanged; "it worked in staging" as the whole argument.

## Verification
- [ ] Checklist green in all six sections; flag configured if applicable
- [ ] Rollback plan documented with numeric triggers before deploy
- [ ] Monitoring dashboards live; first-hour checks done after deploy
- [ ] Rollout advanced/held/rolled back by thresholds, not by feel
- [ ] Error-budget state known and pace adjusted to it
