# Add a CLAUDE.md with the commands and rules of this repo

Priority: medium
Source: `.planning/audits/drift-2026-12-29.md` D3

## Evidence

No CLAUDE.md or AGENTS.md. `README.md` has no commands. The rules are spread over `dawn-chrome.json:2`, `.github/workflows/dawn-publish.yml:3` and `functions/_middleware.js:2-4`.

## Why it matters

A new session can edit generated chrome by hand, or add a file that is not on the publish allowlist, and only learn from red CI.

## Suggested fix

Write a short CLAUDE.md: `index.html` is the whole site; edit header and footer through `dawn-chrome.json` and `node scripts/dawn-chrome.mjs sync`; a new site file needs `dawn-publish.mjs sync .`; do not edit shared blocks; the integration branch is `main`; how to run each check.
