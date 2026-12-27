---
name: research
description: Investigate a question against high-trust primary sources and capture findings as one cited Markdown file, delegating the reading legwork to a background agent when that keeps the main thread moving. Use when a topic needs researching, docs/API facts gathering, or evidence checked before a decision. Not for quick lookups a single search settles, or for acting on a live account/site (that needs the live source itself).
---
# 一手來源研究（背景代理＋引用落檔）

Source: mattpocock/skills research (MIT, 358,092 stars, updated 2026-12-27; checked 2026-12-27). Learned as a self-written method summary after safety scan; no installer/script run, no keys requested. Complements source-driven-development (implement against official docs) and experiment-audit (check claimed results): this owns gathering the evidence in the first place.

## Core Idea
Research is reading legwork: delegate it to a background agent with a fresh context so the main thread keeps working, and make the deliverable a single cited file — not a chat summary that evaporates.

## Process
1. **Frame the question** before delegating: what decision does this feed, what would change the answer, what is out of scope. A vague brief returns a vague file.
2. **Primary sources only.** Official docs, source code, specs, first-party APIs/data — not a secondary write-up of them. Follow every claim back to the source that owns it; a blog quoting a spec is a pointer, not evidence.
3. **One Markdown file, every claim cited.** Each factual claim carries its source (link or exact document/section) so a reader can re-check without redoing the search. Separate what sources say from inference drawn from them.
4. **Save where the project already keeps such notes**, matching the existing convention; if none exists, pick somewhere sensible and say where it went.
5. **Report gaps honestly.** Sources that were unreachable, contradictory, or silent on the key point are findings, not embarrassments to paper over. Never substitute a weaker source quietly.

## Briefing the Background Agent
- Self-contained brief: question, decision it feeds, scope limits, where to save, citation format. The agent cannot see the main conversation.
- Name known starting sources (official doc, repo, dataset) and known dead ends, so it does not re-walk them.
- State the stopping rule: what counts as enough (e.g. every sub-question answered from a primary source or explicitly marked unanswered).

## Anti-patterns
Secondary summaries cited as fact; uncited numbers; findings only in chat; silently swapping in a convenient source when the authoritative one is hard to reach; research with no decision attached (scope creep); presenting inference as sourced fact.

## Verification
- [ ] Every load-bearing claim traces to a primary source, cited in the file
- [ ] Inference labelled as inference; contradictions and gaps stated
- [ ] File saved in the project's convention (or location declared)
- [ ] Main thread received the verdict + file path, not a re-dump of the file
