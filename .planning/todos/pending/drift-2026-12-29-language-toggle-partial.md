# Finish the 繁中 toggle

Priority: low
Source: `.planning/audits/drift-2026-12-29.md` D6

## Evidence

Only the STATUS and END GOAL text have `data-zh` (`index.html:48-49`), and the STATUS one is English. ROADMAP, the calculator and its result are English only. `apply()` at `index.html:61` never changes `<html lang>`.

## Why it matters

Chinese readers get a mostly English page, screen readers use the wrong language, and analytics always reports `lang` as `en` (`index.html:143`).

## Suggested fix

Translate the remaining text and set `document.documentElement.lang` in `apply()`. Load the `impeccable` skill first.
