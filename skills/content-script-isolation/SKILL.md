---
name: content-script-isolation
description: "Check that page scripts cannot reach extension privileges through content scripts."
---

# Content Script Isolation

Check that page scripts cannot reach extension privileges through content scripts.

## Workflow

1. Inventory what content scripts inject into the page world and what they read back.
2. Treat every DOM value and page message as attacker-controlled input.
3. Verify no privileged API result is written into page-readable storage.
4. Check prototype pollution paths between isolated and main worlds.
5. Test on a hostile test page that actively probes for extension bridges.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only your own extensions and pages, or targets with explicit authorization. Never collect another user's browsing data.
- Document what was actually tested, with dates and versions, so results stay reproducible.
