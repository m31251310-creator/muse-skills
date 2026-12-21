---
name: webapp-testing
description: Test local web applications with scripted browser automation — verify frontend functionality, debug UI behavior, capture screenshots and console logs. Use when checking a locally running page or space, reproducing a UI bug, or verifying an interaction works in a real browser rather than by reading code.
---

# 本地網頁實測

Source: anthropics/skills webapp-testing (Apache-2.0, 210,269 stars, updated 2026-12-21; checked 2026-12-21). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
Verifying a locally served page/space actually works: clicking through flows, reproducing UI bugs, checking rendered state, capturing console errors. Complements browser-testing-with-devtools (evidence discipline) — this skill is the decision tree for how to drive the page.

## Decision Tree
1. **Static HTML?** Read the file first to find selectors. If selectors are clear, script against them directly; if not, treat as dynamic.
2. **Dynamic app, server not running?** Start the server as a managed lifecycle (start, wait for readiness on its port, run tests, tear down) — never assume a fixed sleep is enough; poll until it answers.
3. **Server already running?** Reconnaissance-then-action: navigate, wait for network idle, screenshot/inspect rendered DOM, identify selectors from the rendered state, then act.

## Reconnaissance-Then-Action
Never guess selectors from source for a dynamic app. First capture what actually rendered (screenshot, DOM content, list of buttons/inputs/links), then write actions against discovered selectors. The rendered state is the ground truth; source is a hypothesis.

## Waiting Discipline
- Wait for network idle / load state before inspecting a dynamic page — inspecting early reads a half-built DOM and produces false failures.
- Prefer waiting for a specific selector or condition over fixed timeouts; timeouts are a last resort and a flake source.
- Multiple servers (backend + frontend): start all, wait for each port, then test.

## Script Hygiene
- Synchronous automation scripts, headless browser, always close the browser (even on failure).
- Descriptive selectors first: role/text/label, then IDs, then CSS structure. Structural selectors break on harmless layout changes.
- Capture console logs and a screenshot on failure — the artifact is the evidence, not the script's exit code.
- Keep server management separate from test logic so the same tests run against an already-running server.

## Red Flags
Inspecting DOM before load completes; fixed sleeps as synchronization; selectors copied from source that never rendered; test passes but no screenshot/log evidence; server left running after the test; "works" claimed from reading code instead of driving the page.

## Verification
- [ ] Approach chosen by static/dynamic and server-running state, not habit
- [ ] Selectors discovered from rendered state for dynamic pages
- [ ] Waits are condition-based (network idle, selector), not sleeps
- [ ] Failure path captures screenshot + console log
- [ ] Browser closed and test servers torn down
