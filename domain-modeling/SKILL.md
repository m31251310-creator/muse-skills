---
name: domain-modeling
description: Build and sharpen a project's domain model — canonical glossary terms, bounded contexts, and sparing ADRs — as design happens. Use when terminology is fuzzy or overloaded, discussing codebase language, writing a GLOSSARY, or recording a hard-to-reverse decision. Not for merely reading existing vocabulary, or for decisions that are cheap to reverse.
---
# 領域建模（術語表＋有界脈絡＋克制的 ADR）

Source: mattpocock/skills domain-modeling (MIT, 357,532 stars, updated 2026-12-26; checked 2026-12-26). Learned as a self-written method summary after safety scan; no installer/script run, no keys requested. Complements documentation-and-adrs (record format/drift) and interview-me (extract intent): this owns actively challenging and crystallising the project's language while designing.

## Core Idea
The active discipline: challenge terms, invent edge-case scenarios, and write the glossary and decisions down the moment they crystallise — not batching them up later, and not merely consuming existing vocabulary.

## File Structure
- Single bounded context (default): `GLOSSARY.md` at root, `docs/adr/NNNN-slug.md` for decisions.
- Multiple contexts: a `GLOSSARY-MAP.md` at root pointing to each context's own `GLOSSARY.md` and `docs/adr/`; system-wide ADRs stay at root.
- Create files lazily — only when there is something to write.

## During the Session
1. **Challenge against the glossary.** A term conflicting with existing language gets called out immediately: "Your glossary defines X as …, but you seem to mean Y. Which is it?"
2. **Sharpen fuzzy language.** Vague/overloaded terms get a precise canonical proposal: "By 'account' do you mean the Customer or the User? Those are different things."
3. **Qualify generic nouns.** When a generic noun (action, event, status, type) would mean two things in one context, qualify it with its owning concept; across contexts leave it bare — the context already qualifies it.
4. **Concrete scenarios.** Stress-test relationships with specific edge-case scenarios that force precision about boundaries between concepts.
5. **Cross-reference with code.** When someone states how something works, check whether the code agrees; surface contradictions instead of silently picking one.
6. **Update GLOSSARY.md inline** the moment a term resolves. The glossary contains definitions only — no implementation details, no spec/scratch-pad material, no decision rationale.
7. **Offer ADRs sparingly** — only when all three hold: hard to reverse, surprising without context, and the result of a real trade-off with genuine alternatives. Missing any one → skip the ADR.

## Red Flags
Same word meaning two things unchallenged; glossary polluted with implementation notes; ADR for a reversible/obvious choice; terms resolved in conversation but never written down; batching glossary updates "for later".

## Verification
- [ ] Conflicting/fuzzy terms challenged and resolved to canonical names
- [ ] Edge-case scenarios used to test concept boundaries
- [ ] Glossary updated inline, definitions only
- [ ] Each ADR passes all three tests (hard to reverse / surprising / real trade-off)
