---
name: wallet-extension-origin-binding
description: "Verify a wallet extension binds approvals to the real requesting origin."
---

# Wallet Extension Origin Binding

Verify a wallet extension binds approvals to the real requesting origin.

## Workflow

1. Check the approval screen shows the true origin, not a page-supplied label.
2. Test iframes: an unapproved embedded origin must not inherit approval.
3. Verify approval is per-origin and per-action, not a blanket session grant.
4. Probe sighash and typed-data rendering for what-you-see-is-what-you-sign.
5. Confirm disconnect and revoke actually cut the site's access.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only your own extensions and pages, or targets with explicit authorization. Never collect another user's browsing data.
- Document what was actually tested, with dates and versions, so results stay reproducible.
