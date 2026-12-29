# Add structured data and a sitemap entry

Priority: low
Source: `.planning/audits/drift-2026-12-29.md` D7

## Evidence

`index.html:2-12` has title, description, canonical and social tags, but no JSON-LD. `https://dawnfate.dawnstudio.app/sitemap.xml` is 404, and `https://dawnstudio.app/sitemap.xml` does not list this site.

## Why it matters

The Dawn consistency template asks every public page to have structured data and a sitemap entry.

## Suggested fix

Add JSON-LD for the page and a one-URL `sitemap.xml`, then run `dawn-publish.mjs sync .` so the new file is on the allowlist.
