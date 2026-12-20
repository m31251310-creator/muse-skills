---
name: git-workflow-and-versioning
description: Structure git work as small atomic save points with why-first messages, short-lived branches, pre-commit hygiene, and semantic versioning with a human changelog. Use when committing, branching, splitting messy uncommitted work, pushing, resolving conflicts, or cutting a release.
---

# Git 工作流與版本管理

Source: addyosmani/agent-skills git-workflow-and-versioning (MIT, 125,806 stars, updated 2026-12-20; checked 2026-12-20). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
Any code change that will be committed, branched, pushed, or released; splitting a messy working tree; parallel agents touching the same repo. The discipline matters more than the branching model.

## Core Rules
1. **Main stays deployable.** Short-lived branches (merge in 1–3 days); long-lived branches are hidden merge risk. Prefer feature flags over weeks-long branches; release branches only to stabilize.
2. **Commit early, per verified slice.** Implement slice → test → verify → commit → next slice. Never accumulate a giant uncommitted pile; each commit is a save point you can revert to.
3. **Atomic commits.** One logical thing per commit, self-contained and revertible alone. Separate formatting from behavior, refactoring from features.
4. **Messages explain why.** `<type>: <short description>` (feat/fix/refactor/test/docs/chore) plus a body stating intent and reasoning, not what the diff already shows. "update", "fix", "misc" are red flags.
5. **Size changes.** ~100 lines easy to review, ~300 acceptable for one logical change, ~1000 split first.

## Parallel Work
Use worktrees for parallel agent streams: one directory + branch per stream, no branch switching, failed experiments deleted without loss, merge explicitly when done. Name branches `feature/…`, `fix/…`, `chore/…`, `refactor/…`; delete after merge.

## Change Summary
After modifying, report: changes made (file + what), things intentionally not touched (scope discipline), and potential concerns (strictness, new dependencies). The "didn't touch" list catches wrong assumptions early.

## Pre-Commit Hygiene
Inspect the staged diff; check staged filenames/content for secret-like material and review any hit before committing; run tests, lint, and type checks. `.gitignore` must cover dependencies, build output, env files, and keys. Commit generated files only when the project expects them (lockfiles, migrations), never build output or env files.

## Debugging With History
Bisect to find the introducing commit; read recent log/diff for the touched area; blame for line provenance; search messages by keyword. History is documentation only if commits stayed atomic.

## Versioning & Changelog
- Semantic versioning for anything with consumers: MAJOR = breaking, MINOR = backward-compatible feature, PATCH = backward-compatible fix. Judge by observable behavior, not diff size; when unsure whether breaking, assume it is.
- Tag releases as immutable points; derive the version from the tag instead of hand-editing it in scattered files.
- Changelog is curated for humans by impact (Added/Changed/Fixed/Deprecated/Removed/Security), newest first, written in the same change — never dumped commit messages reconstructed at release time.

## Red Flags
Large uncommitted accumulation; vague messages; formatting mixed with behavior; missing `.gitignore`; committed env/build artifacts; diverging long-lived branches; force-push to shared branches; breaking change under a minor/patch bump; untagged release; version out of sync with tag.

## Verification
Each commit: one logical thing, why-first message, tests passed before committing, no secrets in diff, no formatting-only mixing, ignore rules cover standard exclusions. Each release: bump matches impact, tagged, changelog entry curated by user impact.
