---
name: writing-skills
description: Write or edit a skill as test-driven development applied to process documentation — baseline failure first, minimal guidance addressing the exact rationalizations observed, re-test, close loopholes. Use when creating a new skill, editing an existing one, or verifying a skill actually changes agent behavior before relying on it.
---

# 寫技能（文件版 TDD：先看失敗、再寫指引）

Source: obra/superpowers (MIT, 346,591 stars, updated 2027-01-01; checked 2027-01-01). Learned as a self-written method summary after safety scan; upstream installer/hooks/scripts were NOT run, no keys requested. Complements skill-creator (creating/evaluating skills): this owns the baseline-first testing discipline and matching guidance form to failure type. Adapted to this library's reality: learned summaries are tested in use (verification counts), not by batch pressure-runs before every save.

## Core Principle
A skill is a reusable technique/pattern/reference, not a narrative of solving something once. If you never watched an agent fail without the skill, you don't know whether the skill teaches the right thing. Create one when the technique wasn't obvious, will be referenced across projects, applies broadly, and others would benefit. Don't create for one-offs, well-documented standard practice, project-specific conventions (those go in project instructions), or mechanical constraints (automate those; save documentation for judgment).

## RED → GREEN → REFACTOR
- **RED (baseline)**: run a scenario that tempts the failure WITHOUT the skill. Document exact behavior and the rationalizations used, verbatim, and which pressures triggered them. For discipline skills use combined pressures (time, sunk cost, authority, exhaustion); technique skills: application + variation + missing-information scenarios; pattern skills: recognition + counter-examples (when NOT to apply); reference skills: retrieval + application + gap checks.
- **GREEN (minimal skill)**: write only what addresses the observed failures — no extra content for hypothetical cases. Re-run the same scenarios WITH the skill; the agent should now comply/apply correctly.
- **REFACTOR**: new rationalization appears → add an explicit counter, re-test until stable.
- "Obviously clear / just a reference / testing is overkill / I'll test if problems emerge" are the standard excuses; clear to the author ≠ clear to other agents. Reading ≠ using.

## Match the Form to the Failure
Classify the baseline failure before writing; the wrong form backfires measurably:
- **Skips a known rule under pressure** → prohibition + rationalization table + red flags. Soft guidance ("prefer/consider") fails here.
- **Complies but output shape is wrong** → positive recipe/contract stating what the output IS, parts in order. Prohibition lists backfire: under a competing incentive agents negotiate with "don't X" and can produce more of the unwanted thing than no guidance at all.
- **Omits a required element** → structural fix: a REQUIRED field/slot in the template they already fill, not prose reminders.
- **Behavior depends on a condition** → conditional keyed to an observable predicate, not an unconditional rule plus exemptions.
- No nuance clauses ("unless it matters" reopens negotiation); express real exceptions as their own observable conditional. Exemption clauses don't scope — restructure so the rule can't reach the exempt part.

## Micro-Test Wording Before Full Scenarios
Full pressure runs are slow; verify wording first: one fresh-context sample per call with realistic surrounding context (not the guidance in isolation), always a no-guidance control (if the control doesn't fail, there is nothing to fix — stop), 5+ reps per variant (single samples lie), manually read every flagged match (automated counts overstate), and treat variance as a metric — five different interpretations means the wording isn't binding; tighten form before adding words. Micro-tests verify wording; they don't replace pressure scenarios for discipline skills.

## Discovery: description is the trigger
Future agents find skills by searching descriptions. The `description` states only WHEN to use it — triggering conditions and symptoms, "Use when…" — and never summarizes the workflow, because an agent that reads a workflow summary follows the summary instead of reading the skill. Name: lowercase letters/digits/hyphens, matches directory, ≤64 chars. Frontmatter `name` + `description` required. Keywords for search (errors, symptoms, tools) early and often; clear overview with core principle; quick-reference and common-mistakes where they earn their place.

## Structure
Flat namespace, one searchable directory per skill; SKILL.md main reference, supporting files only for heavy reference (100+ lines) or reusable tools/templates; principles and small patterns stay inline. One excellent, complete, runnable example beats many mediocre or multi-language ones. Anti-patterns: narrative session stories, fill-in-the-blank templates, code inside flowcharts, generic labels (helper1/step3). Flowcharts only when the decision is non-obvious.

## Verification
- [ ] Baseline failure observed and rationalizations recorded before writing (or, for learned summaries, first real uses tracked as the test)
- [ ] Guidance form matches failure type; no nuance/exemption clauses reopening negotiation
- [ ] Description says when, not workflow; name/frontmatter valid; searchable keywords present
- [ ] Same scenarios pass with the skill; new rationalizations countered and re-tested
- [ ] One excellent example; supporting files only for heavy reference/tools
