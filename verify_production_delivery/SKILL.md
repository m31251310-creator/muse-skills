---
name: verify_production_delivery
description: Verify production state and every entry point before claiming delivery.
---

# verify_production_delivery

Source: chars-muse/muse-skills summary (method text, no scripts/keys). Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
Before claiming any space/data delivery is done; recurring ingestion jobs; public mirrors.
## Procedure
- Define done first: exact result user should see - counts, date range, sources, exclusions - before changing anything.
- Test/local/background success proves only that environment. Read back production data; compare count and newest items vs before; check requested items by name/date/id, not just rising totals.
- Each store separate until proven otherwise: preview, DB, export, hosted copy, public link. Check every store your claim names.
- Sample new items for filter precision; check each source separately; confirm backfill covered full range; verify source limits before thresholds.
- Exercise every entry point: tabs, card types, buttons; phone layout; scroll/hide on the element that actually scrolls; watch loading to completion in real page; cap retries, poll with timeout.
- Public mirror: scan for personal identifiers/handles/links, zero hits before share; open actual public link fresh and compare; never evade platform review blocks.
## Pitfalls
Notification/fetch success/total increase are not proof of stored-and-rendered.
## Verification
Report production counts, source mix, date coverage read back; name anything unconfirmed.
