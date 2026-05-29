# H5P Video Controls Fix - Progress Notes (28 May 2026)

## Problem
H5P Interactive Video activity me landscape mode me video controls visible nahi hote.
- Landscape + Fullscreen: controls cut/hidden
- Landscape + No Fullscreen: controls hidden
- Left/right white space in fullscreen

## What's Fixed ✅
1. **Landscape + No Fullscreen** — Controls fully visible (removed `max-height: 100%` from `.core-iframe-container`)
2. **Landscape + Fullscreen** — Controls visible with scrolling (added `display: block`, `overflow: auto` on host in fullscreen)
3. **Scrolling works** — User can scroll to see all content (video, images, controls)

## What's Remaining ❌
1. **Left/right white space in fullscreen** — H5P content doesn't fill full width
   - Root cause: H5P online player (cross-origin iframe) sets `max-width` on `.h5p-content` internally
   - Cannot fix from app side because iframe is cross-origin (`moodleappfs://` vs `https://`)
   - **Server-side fix needed**: Add custom CSS on Moodle server

## Server-Side Fix for Width (Moodle Admin)
Go to: Site Administration → Appearance → Additional HTML → Within HEAD
Add:
```html
<style>
.h5p-content { max-width: 100% !important; }
.h5p-iframe-wrapper { max-width: 100% !important; }
.h5p-container { max-width: 100% !important; }
</style>
```

## Key Files Modified
- `src/core/components/iframe/iframe.scss` — Fullscreen styles (display:block, overflow:auto, no max-height)
- `src/core/components/iframe/iframe.ts` — toggleFullscreen (postMessage to iframe)
- `src/core/features/h5p/assets/js/h5p.js` — useFakeFullScreen=true, before/done functions
- `src/core/features/h5p/assets/moodle/js/embed.js` — Forward enterFullScreen/exitFullScreen messages
- `src/core/features/h5p/components/h5p-iframe/h5p-iframe.ts` — Added display:block style
- `src/theme/components/iframe.scss` — Parent element width overrides in fullscreen

## Branches
- `h5pvideo-fixed-28may2026` — Main fix (controls visible, scrolling works)
- `h5p-width-fix-28may2026` — Width fix attempts (on top of main fix)

## Architecture (for reference)
```
App Page
  └── core-iframe (outer iframe, our component)
        └── H5P online player page (cross-origin: nursingcourses.bodhihealthedu.org)
              └── embed.js (intermediate page)
                    └── .h5p-iframe (inner iframe with actual H5P content)
                          └── H5P Interactive Video / Course Presentation / etc.
```

## Key Insight
- Online H5P content is cross-origin — cannot access iframe DOM from app
- Local/downloaded H5P content uses our modified embed.js and h5p.js — full control
- Old app worked because either: different Moodle version, or content was downloaded locally
- Width issue is purely server-side CSS — needs Moodle admin to add custom CSS
