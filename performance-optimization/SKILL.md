---
name: performance-optimization
description: Evidence-led performance: measure, find real bottleneck, fix only that, re-measure, guard.
---

# performance-optimization

Source: addyosmani/agent-skills (MIT, ~124k stars, pushed 2026-12-03; example commands not executed). Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
Something is slow/spinning/regressed with a reported or measured problem. Not speculative optimization.
## Procedure
1. Measure baseline first: load time, request count/size, LCP/INP/CLS, backend time, data counts. No numbers, no 'faster' claim.
2. Identify real bottleneck by symptom+evidence: first load = bundle/images/waterfall; jank = re-render/main thread; endpoint = N+1/no pagination/no index.
3. Fix only the bottleneck, one at a time: sized modern images + lazy load, pagination/virtualization, kill N+1, cache keys with all inputs, code splitting, avoid re-renders.
4. Verify same conditions; keep only if improvement beats noise and nothing broke, else revert; record failed attempts too.
5. Guard with budgets (reference: JS gzip <200KB, LCP <=2.5s, INP <=200ms, CLS <=0.1, tune per device/network).
## Pitfalls
Guessing the bottleneck; optimizing without baseline.
## Verification
Before/after numbers under same conditions in the report.
