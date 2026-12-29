# Clean up small stale items

Priority: low
Source: `.planning/audits/drift-2026-12-29.md` D8

## Evidence

`scripts/dawn-chrome.mjs:5` names "dawn-gate CI", but the workflow is `dawn-chrome`. `index.html:271-272` tracks `data-cta` clicks, but no element has that attribute. `.github/workflows/dawn-chrome.yml:12` uses Node 20 (end of life since April 2026) while `dawn-publish.yml` uses 24. `.claude/` is ignored only through the local `.git/info/exclude`.

## Why it matters

Each is harmless today but misleads the next reader. On a fresh clone, agent worktrees would show up as untracked files.

## Suggested fix

Fix the comment at its shared source if the script is generated, add `data-cta` to the Compute button or drop the handler, use Node 24 in both workflows, and add a `.gitignore` with `.claude/`.
