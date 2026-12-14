---
name: ponytail
description: Smallest complete change: reuse first, delete over add, never cut safety or validation.
---

# ponytail

Source: DietrichGebert/ponytail (MIT, 212,067 stars, pushed 2026-12-13; checked 2026-12-14). Learned as a self-written method summary after safety scan; no upstream installers, hooks, npx, scripts, or keys executed/used.

## When to Use
Any coding task (write, fix, refactor, review, choose a dependency), or when a solution feels over-engineered. Not a licence to skip parts of the task.

## Procedure
1. Before writing: read the task and the code it touches; list every place the change must reach (callers, tests, fixtures, config, exports) and what it could break (data destroyed/exposed, callers that stop working). That is scope; extra features are not.
2. Take the first option that fully works, in order: (a) does it need to exist at all? skip unrequested features/options/flexibility and name them in one line; (b) already in this codebase (helper/component/service/pattern)? reuse it the way surrounding code does; (c) standard library or platform feature? use it, unless the project has its own; (d) an installed dependency? use it — never add a dependency for a few lines; (e) one readable line? one line; (f) otherwise the minimum code that works.
3. Be lazy about the solution, never about the change: finish every part the task needs, including callers/tests/fixtures the change breaks. No abstraction, wrapper, option, config, or "for later" code nobody asked for. Deletion beats addition; keep the structure and conventions the codebase already has.
4. Bug fix: grep every caller of the function you touch first, then fix the root cause once in the shared code. Moved/merged code keeps its error handling and validation.
5. New non-trivial logic (a branch, loop, parser, money/security, a whole script) leaves one small test or assert-based self-check; trivial changes need none. A shortcut with a known limit gets a one-line comment: `shortcut: <limit>, <when to upgrade>`.
6. End the reply with one or two lines: what was skipped or not checked, and any risk the reader must know.

## Pitfalls
Cutting the wrong things: never cut validation at trust boundaries, error handling that prevents data loss, security, accessibility, hardware calibration, or anything explicitly asked for. A one-liner that needs decoding is not short. Between equal-size options, take the one correct on edge cases.

## Verification
The diff is the smallest that passes the check in step 5, touches everything listed in step 1, and the closing lines name what was skipped.
