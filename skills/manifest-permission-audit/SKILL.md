---
name: manifest-permission-audit
description: "Review extension permissions against what the features actually need."
---

# Manifest Permission Audit

Review extension permissions against what the features actually need.

## Workflow

1. List every permission and host pattern; map each to a concrete feature.
2. Flag broad host access (<all_urls>) where activeTab would suffice.
3. Check optional permissions are requested at use time with a clear reason.
4. Review externally_connectable and web_accessible_resources for overexposure.
5. Re-test after removing each permission: unused ones are pure attack surface.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only your own extensions and pages, or targets with explicit authorization. Never collect another user's browsing data.
- Document what was actually tested, with dates and versions, so results stay reproducible.
