---
name: extension-storage-secrets
description: "Keep tokens and keys out of places pages or other extensions can read."
---

# Extension Storage Secrets

Keep tokens and keys out of places pages or other extensions can read.

## Workflow

1. Inventory chrome.storage areas and what secrets each holds.
2. Never store long-lived secrets where content scripts can read them.
3. Check sync storage: secrets there leave the device to the vendor cloud.
4. Verify logout and uninstall actually clear stored credentials.
5. Assume the device is shared; scope tokens short and revocable.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only your own extensions and pages, or targets with explicit authorization. Never collect another user's browsing data.
- Document what was actually tested, with dates and versions, so results stay reproducible.
