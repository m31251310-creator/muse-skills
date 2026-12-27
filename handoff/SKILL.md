---
name: handoff
description: Compact the current conversation/work state into a handoff document a fresh agent can pick up and continue from. Use when switching agents/sessions, ending a long session mid-task, or handing work to another agent or reviewer. Not for recording decisions permanently (ADR/issue) or for status reports to the user.
---
# 交接文件（讓下一個代理接得上）

Source: mattpocock/skills handoff (MIT, 358,092 stars, updated 2026-12-27; checked 2026-12-27). Learned as a self-written method summary after safety scan; no installer/script run, no keys requested. Adapted: upstream saves to the OS temp dir; here save where the project's own relay/handover convention lives (durable, findable), temp only when no convention exists. Complements context-engineering (what an agent sees) and documentation-and-adrs (permanent record): this owns the baton pass itself.

## Core Idea
A handoff is written for a fresh agent with none of this conversation. Everything it needs to continue — and nothing it can look up faster than reading — goes in, stamped with when it was true.

## Document Contents
1. **Date/time written**, up front, with the explicit warning: every claim was true then and may have moved on — verify live state (branches, PRs, issues, schedules, balances, running jobs) before acting on it.
2. **Goal and current state**: what is being done, what is done (with evidence: commit, file, test result), what is in flight, what is blocked and on whom/what.
3. **Next step**, concrete enough to start without re-deciding settled questions; plus the decision rules already settled, so they are not re-litigated.
4. **Suggested skills** section: name which skills the next agent should invoke for the remaining work.
5. **Pointers, not copies.** Do not duplicate content already captured in specs, plans, ADRs, issues, commits, or diffs — reference by path/URL. Duplicated state drifts; pointers don't.
6. **Tailor to the next session's focus** when it is known: lead with what that session will do, demote the rest to pointers.

## Safety
- Redact sensitive information: API keys, passwords, tokens, personal data. A handoff never carries credentials — name where the authorised holder keeps them, never the value.
- Mark unverified claims as unverified; a confident-sounding guess in a handoff becomes the next agent's false premise.
- State what was explicitly not done / not authorised, so silence is not read as permission.

## Anti-patterns
Chat-log dumps; restating the spec; no timestamp; "almost done" without evidence; credentials or personal data inline; handoff saved somewhere the next agent will never look; settled decisions left ambiguous enough to reopen.

## Verification
- [ ] Timestamp + verify-before-acting warning present
- [ ] Done/in-flight/blocked/next-step each explicit, done items carry evidence
- [ ] Suggested skills named; existing artifacts referenced, not copied
- [ ] No secrets or personal data; unverified claims labelled
