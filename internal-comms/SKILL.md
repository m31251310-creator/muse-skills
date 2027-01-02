---
name: internal-comms
description: Write internal communications in the format that fits the type — 3P updates (Progress/Plans/Problems), status and leadership updates, project updates, incident reports, newsletters, FAQs. Use whenever asked to draft a status report, team update, incident summary, or FAQ answer for an internal audience.
---

# 內部溝通寫作（先分型、再套格式）

Source: anthropics/skills (Apache-2.0, 214,306 stars, updated 2027-01-02; checked 2027-01-02). Self-written summary; method only. Upstream example guideline files were NOT copied; the formats below are restated from the method, adapted to plain-language reporting. No installer or script run.

## Core Move: Identify the Type Before Writing
The same facts become different documents depending on type. Name the type first; if it matches none, ask what format the reader expects instead of inventing one.
- **3P update** — Progress / Plans / Problems, in that order, each a short list. Progress is what shipped or was verified (not effort spent); Plans is the next concrete steps with owners/dates; Problems is blockers stated plainly with what is needed to unblock. No problem buried in progress, no plan without an owner.
- **Status / leadership update** — lead with the outcome and the decision needed, then evidence. One line of "where it stands", then what changed since last time, then risks. Detail goes below the fold; a reader who stops after three lines still has the truth.
- **Project update** — milestone state against the plan: done, in progress (with % only if measurable), slipped (with new date and reason). Never report activity as progress.
- **Incident report** — timeline first (detected → mitigated → resolved, with times), impact in user terms, root cause only when verified (otherwise "cause under investigation" plus what was ruled out), follow-ups with owners. No speculation dressed as cause, no blame language.
- **Newsletter** — scannable sections, one idea per block, links instead of pasted detail; written for skimmers.
- **FAQ answers** — answer the question actually asked in the first sentence, then the caveat; if the honest answer is "it depends", say on what, in one line.

## Rules Across Types
- Facts the reader will act on (dates, numbers, names, links) are copied from source, never recalled; unverified items are marked as unverified, not smoothed over.
- Bad news early and plain: a slipped date, a failed check, an unknown cause — stated where the reader will see it, with the next step attached.
- Match the audience's language and format conventions (headings, length, channel); a chat update is not a memo.
- Length is set by the type, not by how much was done: 3P fits a screen, an incident report fits the timeline, a status update fits three lines plus evidence.
- Close with the ask, if any: decision needed, approval needed, or explicitly "no action needed" — never leave the reader guessing whether they must do something.

## Verify Before Sending
- [ ] Type named and format matches it
- [ ] Every date/number/name traceable to a source checked this round
- [ ] Problems/blockers visible, each with an owner or an explicit ask
- [ ] Nothing claimed as done that was only started or scheduled
