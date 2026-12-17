---
name: privacy-data-minimization
description: "Audit what browsing data an extension collects, sends, and retains."
---

# Privacy Data Minimization

Audit what browsing data an extension collects, sends, and retains.

## Workflow

1. Map every network call: destination, payload, trigger, and user consent.
2. Check history, tab, and cookie access against the stated purpose.
3. Verify analytics identifiers are not tied to visited URLs.
4. Read the privacy policy against observed traffic; flag every mismatch.
5. Provide a working off switch that stops collection, not just the UI.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only your own extensions and pages, or targets with explicit authorization. Never collect another user's browsing data.
- Document what was actually tested, with dates and versions, so results stay reproducible.
