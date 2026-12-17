---
name: message-passing-validation
description: "Audit runtime messaging so only intended senders can trigger privileged actions."
---

# Message Passing Validation

Audit runtime messaging so only intended senders can trigger privileged actions.

## Workflow

1. List every onMessage and onMessageExternal listener and its sender checks.
2. Verify sender id, origin, and tab are validated before acting, not after.
3. Check message schemas: unknown fields and types must fail closed.
4. Trace each privileged action reachable from a web page message.
5. Fuzz listeners with malformed payloads and confirm nothing executes.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only your own extensions and pages, or targets with explicit authorization. Never collect another user's browsing data.
- Document what was actually tested, with dates and versions, so results stay reproducible.
