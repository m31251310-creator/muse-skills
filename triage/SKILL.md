---
name: triage
description: Move issues and external PRs through a small state machine of triage roles — categorise, verify the claim against the codebase, grill if needed, and write agent-ready briefs. Use when an issue tracker / war-room queue needs sorting into what an agent can pick up, what needs a human, what needs more info, and what will not be done. Not for implementing the issues themselves.
---

# 議題分診（狀態機＋代理就緒簡報）

Source: mattpocock/skills triage (MIT, 358,646 stars, updated 2026-12-28; checked 2026-12-28). Learned as a self-written method summary after safety scan; no installer/script run, no keys requested; upstream setup command not run — role names below are canonical and map to whatever labels the tracker actually uses. Complements to-tickets (creating tickets) and handoff (briefing one successor): this owns sorting an incoming queue.

## The State Machine
Every triaged item carries exactly one **category** role (`bug`: something is broken; `enhancement`: new feature or improvement) and one **state** role:
- `needs-triage` — maintainer needs to evaluate
- `needs-info` — waiting on the reporter
- `ready-for-agent` — fully specified, an AFK agent can pick it up
- `ready-for-human` — needs human implementation/judgment
- `wontfix` — will not be actioned

Unlabeled items enter at `needs-triage`; from there they move to one of the other four. `needs-info` returns to `needs-triage` when the reporter replies. The maintainer can override at any time; flag unusual transitions and ask before proceeding. If state roles conflict on one item, flag it and ask before doing anything else. An external PR is an issue with attached code: same roles, where `ready-for-agent` means a brief is attached and an agent takes the next step on the diff, `ready-for-human` means ready for a human to merge. Collaborators' in-flight PRs are not triage work; an explicitly named PR always is.

## Showing What Needs Attention
Three buckets, oldest first, with counts and a one-line summary each: unlabeled (never triaged), `needs-triage`, and `needs-info` where the reporter has been active since the last triage notes. Let the maintainer pick; do not silently start working the queue.

## Triaging One Item
1. **Gather context**: full body, comments, labels, author, dates (diff too for a PR); parse prior triage notes so resolved questions are not re-asked. Explore the codebase with the domain glossary, respecting ADRs. Run two checks: **redundancy** — search for an existing implementation by domain concept, not the request's wording, and report where you looked; **prior rejection** — check the out-of-scope knowledge base for a resembling past rejection and surface it.
2. **Recommend** category and state with reasoning, plus a brief relevant codebase summary. Wait for direction.
3. **Verify the claim** before any grilling: reproduce a bug from the reporter's steps; for a PR, check the diff does what it claims and run the relevant tests. Report confirmed (with code path), failed, or insufficient detail (a strong `needs-info` signal). A confirmed verification makes a much stronger brief.
4. **Grill if needed**: sharpen terms and decisions a round of questions at a time, updating the glossary/ADRs inline as decisions land.
5. **Apply the outcome**: `ready-for-agent` gets an agent brief (durable: what to build, acceptance criteria, constraints — written to survive without the conversation); `ready-for-human` gets the same structure plus why it cannot be delegated; `needs-info` gets triage notes (what is established so far / what is still needed, as specific actionable questions, never "please provide more info"); `wontfix` closes with the reason — already implemented (point to where it lives; do not record it as rejected), rejected bug (polite explanation), or rejected enhancement (record in the out-of-scope KB and link it, so the next identical request is answered from record, not re-litigated).

## Rules That Keep It Honest
- Comments posted during triage identify themselves as AI-generated triage, so readers know the provenance.
- A maintainer's quick override ("move #42 to ready-for-agent") is trusted and applied directly after confirming the actions (role change, comment, close); skip grilling, but ask whether they want a brief written if none exists.
- Resuming: read prior triage notes first, check whether the reporter answered, present an updated picture; never re-ask resolved questions.

## Anti-patterns
Two state roles at once; briefs that depend on conversation context; `needs-info` without specific questions; closing as wontfix without recording rejected enhancements; re-triaging from scratch over prior notes; treating a collaborator's in-flight PR as queue work.

## Verification
- [ ] Each item has exactly one category and one state role
- [ ] Claims verified against the codebase before briefs are written
- [ ] Agent briefs are self-contained; needs-info questions are specific
- [ ] Rejected enhancements recorded out-of-scope; already-implemented pointed to, not recorded as rejected
