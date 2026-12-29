# Pin the year pillar with a test

Priority: medium
Source: `.planning/audits/drift-2026-12-29.md` D5

## Evidence

The repo has no test files. The formula at `index.html:51` is correct today according to `.planning/audits/coverage-2026-12-28.md`, but no check covers it.

## Why it matters

A changed offset or list order would show wrong pillars while CI stays green. The page promises test-pinned calculations.

## Suggested fix

Follow "Smallest useful test setup" in the coverage audit: one `node --test` file, no dependency, plus a CI step. Start with 1984 甲子, 1994 甲戌, 2024 甲辰, 2026 丙午. Run `dawn-publish.mjs check .` to confirm the test folder stays private.
