# Replace the stale analytics module and check it in CI

Priority: high
Source: `.planning/audits/drift-2026-12-29.md` D1

## Evidence

`index.html:148` says 1.1.0; `dawn-analytics` ships 1.5.0. Its `scripts/check-inline.mjs index.html` exits 1. In `index.html:225-233`, `endSession` disables sending before it calls `flush()`.

## Why it matters

`session_end` is never sent, and events lack the IP and person-profile settings that the Dawn privacy page describes.

## Suggested fix

Inline `browser/dawn-analytics.js` from `hectorchanht/dawn-analytics` unchanged, keeping the `DA.init` block at `index.html:263-285`. Add a CI step that runs `check-inline.mjs` on `index.html`. Two changes come with the new version: client error capture is on by default, and `session_end` sends `duration_s` instead of `duration_bucket`. Done when check-inline exits 0 and a real browser sends `session_end` on leaving the page.
