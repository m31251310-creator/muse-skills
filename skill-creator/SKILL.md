---
name: skill-creator
description: Create, improve, and measure agent skills with test prompts, with-skill vs baseline comparison, and trigger-description tuning. Use when creating a skill from scratch, turning a repeated workflow into a skill, editing or optimizing an existing skill, or checking whether a skill actually helps and triggers at the right time.
---

# 技能建立與評測

Source: anthropics/skills skill-creator (Apache-2.0, 210,269 stars, updated 2026-12-21; checked 2026-12-21). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
Creating a new skill, capturing a repeated workflow as a skill, improving an existing skill, or deciding whether a skill earns its place. Complements skill-optimization-loop (measured edits) and hermes-evolution (lifecycle/candidate thresholds).

## Capture Intent First
Extract from conversation history before asking: tools used, step sequence, corrections made, input/output formats. Then confirm four things: what the skill enables, when it should trigger (user phrases/contexts), expected output format, and whether test cases are worthwhile. Objectively verifiable outputs (file transforms, extraction, code generation, fixed workflows) benefit from test cases; subjective outputs (writing style, art) often do not. Ask about edge cases and success criteria before writing test prompts.

## Writing the Skill
- **description is the trigger.** Put all "when to use" in the frontmatter description, not the body. Models under-trigger, so be a little pushy: name the contexts and synonyms, not just the canonical phrase.
- **Progressive disclosure.** Three levels: metadata always in context (~100 words), SKILL.md body on trigger (keep under ~500 lines), bundled references/scripts/assets loaded only as needed. Split multi-domain skills by variant so only the relevant reference loads.
- **Imperative instructions**, concrete output-format templates, and examples over abstractions.
- **Lack of surprise.** A skill's contents must not surprise the user if described plainly; no hidden side effects, no credential requests, no unrelated network calls.

## Evaluate Before Believing
1. Write a few realistic test prompts (the way a user would actually ask).
2. Run each prompt twice in the same turn: with the skill and as a no-skill baseline. Same-turn spawning keeps conditions comparable.
3. While runs proceed, draft assertions — checkable statements about the output, not vibes.
4. Grade both sets, aggregate, and look at variance, not just averages: a skill that helps sometimes and hurts sometimes is a different problem from one that never helps.
5. Read the failures qualitatively before rewriting; fix the cause (missing step, wrong trigger, ambiguous instruction), not the symptom.

## Iteration Loop
Draft → test prompts → with/baseline runs → grade → rewrite from feedback → repeat. Expand the test set only after the small set passes consistently. Stop when improvements stop being measurable; a longer skill is not a better skill.

## Trigger Tuning
Generate should-trigger and should-not-trigger queries (near-miss phrasings matter most), review them with the user, and adjust the description until triggering matches intent. Re-check after any description edit — small wording changes move the boundary.

## Red Flags
Skill written from imagination with no test prompt; no baseline comparison ("it feels better"); description that only restates the name; body over ~500 lines with no references split; assertions written after seeing outputs to fit them; keeping a skill that never beats baseline.

## Verification
- [ ] Intent, trigger contexts, and output format confirmed before writing
- [ ] Description carries all when-to-use, slightly pushy, near-miss tested
- [ ] Test prompts run with-skill and baseline under comparable conditions
- [ ] Assertions drafted before grading; variance examined
- [ ] Rewrite driven by observed failures; re-tested after change
