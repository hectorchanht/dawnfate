# Fix year input handling and state the 立春 boundary

Priority: medium
Source: `.planning/audits/drift-2026-12-29.md` D4

## Evidence

`index.html:51`: `parseInt` reads `1e3` as year 1. Empty input and 0 do nothing and leave the old result on screen. The page asks only for a Gregorian year.

## Why it matters

BaZi practice usually changes the year pillar at 立春 (about 4 February), so someone born in January can be shown the wrong pillar with no warning.

## Suggested fix

Accept whole years only, and show a message for anything else. Add a note about 立春, or ask for the birth date. Which of the two is a product decision.
