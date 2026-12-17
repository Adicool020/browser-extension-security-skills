---
name: update-supply-chain
description: "Review how extension code updates reach users and who can push them."
---

# Update Supply Chain

Review how extension code updates reach users and who can push them.

## Workflow

1. Check who controls the store listing and signing keys, and their account security.
2. Review build reproducibility: can a release be matched to reviewed source?
3. Pin and audit dependencies; a compromised package ships to every user.
4. Watch for ownership transfers and sudden permission increases in updates.
5. Keep a rollback and user-communication plan for a bad release.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only your own extensions and pages, or targets with explicit authorization. Never collect another user's browsing data.
- Document what was actually tested, with dates and versions, so results stay reproducible.
