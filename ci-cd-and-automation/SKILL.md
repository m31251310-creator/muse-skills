---
name: ci-cd-and-automation
description: Set up and maintain CI/CD quality gates and deployment automation — lint, type check, tests, build, security audit on every change, staged rollouts, feature flags, and rollback plans. Use when setting up or modifying build/deployment pipelines, automating quality gates, debugging CI failures, or deciding how a change reaches production safely.
---

# CI/CD 與自動化品質閘門

Source: addyosmani/agent-skills ci-cd-and-automation (MIT, 126,087 stars, updated 2026-12-22; checked 2026-12-22). Learned as a self-written method summary after safety scan; upstream example commands (npx, deploy tokens, secret placeholders) were NOT executed or adopted — only the method below.

## When to Use
Setting up a project's pipeline, adding automated checks, configuring deployment, or debugging CI failures. Complements verification-before-completion (manual evidence before claiming done) — this skill makes the gates automatic so they run on every change, not just when someone remembers.

## Core Principles
- **Shift left:** catch problems at the earliest gate. A lint failure costs minutes; the same bug in production costs hours. Order: static checks → unit tests → build → integration → e2e → security audit.
- **Faster is safer:** small batches, frequent releases. A 3-change deploy is debuggable; a 30-change one is not. Frequent releases also prove the release process itself works.
- **No gate can be skipped.** Lint fails → fix the lint, don't disable the rule. Test fails → fix the code, don't skip the test. Silencing a gate converts it into decoration.

## Pipeline Design
- Run on every PR and push to main; failures block merge (branch protection, required status checks, no force-push to main).
- Provision what a fresh checkout lacks (gitignored fixtures, seed data, env templates) explicitly before gates run, or the gate validates a different environment than production.
- Secrets live in the platform secrets manager, never in code or CI config. CI never holds production secrets; test credentials are separate and still go through secrets, not hardcoded values.
- Feed CI failures back into the loop with the specific error output, fix, and verify locally before pushing again — don't push-and-pray.

## Deployment Strategies
- **Preview deployments** per PR for manual verification before merge.
- **Feature flags** decouple deploy from release: ship dark, canary 1% → 10% → 100%, roll back by disabling the flag instead of redeploying. Every flag gets a cleanup date at creation; immortal flags are debt.
- **Staged rollout:** staging auto-deploy → manual verification → production → monitor a defined window → rollback on errors.
- **Every deployment is reversible.** A rollback path (previous version, flag off, revert) is designed before the deploy, not improvised during an incident. Pass user inputs to deploy scripts via environment variables, never string-interpolated into shell.

## Keeping CI Healthy
- Flaky tests mask real bugs — fix the flakiness, don't just re-run.
- Pipeline over ~10 minutes: cache dependencies, parallelize independent jobs, path-filter unrelated jobs, shard test suites, move slow tests to a schedule. Optimize, never skip.
- Dependency updates automated (Dependabot/Renovate) with a cap on open PRs.
- Someone owns keeping CI green (build cop): when it breaks, fix or revert first, blame later. Broken builds left standing teach everyone to ignore red.

## Red Flags
No CI at all; failures ignored or silenced; tests disabled to make the pipeline pass; production deploys without staging verification; no rollback mechanism; secrets in code/config; "this change is trivial, skip CI"; "we'll add CI later" (later never comes — set it up day one).

## Verification
- [ ] All gates present (lint, types, tests, build, audit) and ordered cheap-first
- [ ] Pipeline runs on every PR and push to main; failures block merge
- [ ] Secrets only in secrets manager; CI has no production secrets
- [ ] Deployment has staging/preview verification and a tested rollback path
- [ ] Feature flags have cleanup dates
- [ ] Pipeline runtime acceptable; flaky tests tracked and fixed, not re-run
