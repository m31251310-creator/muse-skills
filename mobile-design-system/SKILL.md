---
name: mobile-design-system
description: Mobile hard rules: safe areas, touch targets, keyboard, bottom sheets for phone-first web apps.
---

# mobile-design-system

Source: Ludi-Herry/mobile-design-system-skill (69 stars, MIT, checked 2026-12-12 via chars-muse/muse-skills summary). Learned 2026-12-13 from chars-muse/muse-skills summary after safety scan; method only - no upstream installers, npx, scripts, or keys executed/used.

## When to Use
Phone-first web app/space UI, especially fixed bottom bars, inputs, bottom sheets; auditing mobile hard faults.
## Procedure
- Safe areas: env(safe-area-inset-*) everywhere; fixed bottom buttons never under Home Indicator; account status bar 44-62pt, bottom 34pt, plus app chrome.
- Touch: iOS >=44x44pt, Android >=48x48dp; expand small icons via container/::after; core actions in thumb zone (bottom third).
- Keyboard: focused input scrollIntoView center; >=300px bottom buffer; precise inputmode; one-time-code autocomplete where relevant.
- Bottom sheets: 30/60/80% heights, drag handle, lock background scroll (overscroll-contain), form sheets never silently close on backdrop tap.
- Gestures: iOS edge-swipe-back vs horizontal carousels; platform nav conventions.
- i18n: flexible bottom bars, long labels degrade to verb/icon, line-height >=1.5 for tall scripts, never clip text with overflow hidden.
- Details: hairline borders; never port desktop multi-column tables to phone - use cards/single column.
## Pitfalls
These are hard gates, not suggestions; desktop tables on phone cause horizontal-scroll disasters.
## Verification
Real/simulated phone size: bottom buttons unobscured, keyboard shows input, sheet drag doesn't move background, min touch >=44pt.
