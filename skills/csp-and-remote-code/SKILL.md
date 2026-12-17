---
name: csp-and-remote-code
description: "Ensure extension pages cannot be turned into remote-code loaders."
---

# Csp And Remote Code

Ensure extension pages cannot be turned into remote-code loaders.

## Workflow

1. Check content security policy on extension pages; no unsafe-eval or remote scripts.
2. Search for eval, Function, and innerHTML sinks fed by remote data.
3. Verify remote config cannot change behavior beyond declared bounds.
4. Review declarativeNetRequest rules for overbroad blocking or redirects.
5. Test that a compromised API response cannot execute code in the extension.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only your own extensions and pages, or targets with explicit authorization. Never collect another user's browsing data.
- Document what was actually tested, with dates and versions, so results stay reproducible.
