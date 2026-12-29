# Give this site a working analytics opt-out

Priority: high
Source: `.planning/audits/drift-2026-12-29.md` D2

## Evidence

`index.html:62` says "opt-out in footer/settings". Nothing calls `DA.setOptOut` (`index.html:240`). The footer link goes to `dawnstudio.app/privacy`, whose switch saves to that origin only.

## Why it matters

A visitor who opts out on the privacy page is still tracked here.

## Suggested fix

Prefer a fix in the shared footer (`dawn-studio` `lib/dawn-chrome`), since other Dawn subdomains may have the same gap: a small control that calls `DA.setOptOut` on the current site. Then correct the comment and the privacy page wording. Done when opting out here results in no further requests to PostHog after a reload.
