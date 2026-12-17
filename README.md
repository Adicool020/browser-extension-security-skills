# browser-extension-security-skills

Practical browser extension security skills: permissions, messaging, and update supply chain. Written from hands-on extension review experience; test only extensions and pages you are authorized to assess.

## Skills

| Skill | What it covers |
|---|---|
| [manifest-permission-audit](skills/manifest-permission-audit/SKILL.md) | Review extension permissions against what the features actually need. |
| [content-script-isolation](skills/content-script-isolation/SKILL.md) | Check that page scripts cannot reach extension privileges through content scripts. |
| [message-passing-validation](skills/message-passing-validation/SKILL.md) | Audit runtime messaging so only intended senders can trigger privileged actions. |
| [extension-storage-secrets](skills/extension-storage-secrets/SKILL.md) | Keep tokens and keys out of places pages or other extensions can read. |
| [update-supply-chain](skills/update-supply-chain/SKILL.md) | Review how extension code updates reach users and who can push them. |
| [wallet-extension-origin-binding](skills/wallet-extension-origin-binding/SKILL.md) | Verify a wallet extension binds approvals to the real requesting origin. |
| [csp-and-remote-code](skills/csp-and-remote-code/SKILL.md) | Ensure extension pages cannot be turned into remote-code loaders. |
| [privacy-data-minimization](skills/privacy-data-minimization/SKILL.md) | Audit what browsing data an extension collects, sends, and retains. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Test only your own extensions and pages, or targets with explicit authorization. Never collect another user's browsing data.

## License

MIT. See [LICENSE](LICENSE).
