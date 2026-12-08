---
name: openrect-shortcuts
description: Discover relevant desktop shortcut actions in OpenRect Link and propose phone remote buttons from installed applications or user-defined key bindings. Use when configuring OpenRect shortcuts; not for general desktop control or editing other applications' preferences.
---

Use the installed OpenRect Link tool on the computer being configured. It exposes the same action service through a local CLI and a dedicated MCP connection. Loading this skill alone does not grant local execution access.

If the host has the OpenRect shortcuts MCP tools, call `get_shortcut_guide`, then `list_shortcut_actions`. Otherwise locate the installed application executable and invoke it directly, without a shell wrapper:

- macOS: `/Applications/OpenRect Link.app/Contents/MacOS/openrect-link --shortcuts guide`
- Windows: the installed `openrect-link.exe --shortcuts guide`

For a nonstandard installation, obtain the actual executable location from the user or application; do not download or install a substitute binary. The desktop Shortcuts page's Agent panel provides the exact command and can enable the connection. Never read or print authentication files or tokens.

CLI commands return JSON: `catalog`, `guide`, `propose`, and `status`. `propose` reads one JSON object from stdin. `status` takes a proposal ID as its next argument. Use the returned current guide and catalog schema. The guide and compatible signed application rules may update independently of the app.

Prefer candidate IDs returned by discovery. Preserve distinctions between local configuration, application-menu bindings, system conventions and unverified default presets. Custom definitions support `keys`, optional `holdKeys`, `microphone`, and `interaction` (`trigger`: `tap` / `doubleTap` / `hold`, `pressCount`: 1 / 2, optional `voiceTarget`: `doubao`). A phone gesture and the receiver's target press count are independent.

Submit `{ "requestId": "a fresh UUID", "catalogRevision": "catalog.revision", "candidateIds": ["returned-id"], "custom": [] }` through `propose` or `propose_shortcut_actions`. Keep the UUID for status checks and reuse the identical request on retries. This creates a pending proposal for the user to inspect in the desktop Shortcuts page; it does not save active buttons. Report the returned proposal ID and check its status when useful. Let the user decide which actions to apply, edit or reject. Do not retry a timed-out proposal blindly; query status/catalog first.

Do not test by posting system keys, opening microphones or sending audio to a recognizer during discovery. A shortcut dispatch acknowledgement, microphone level or active input stream does not establish transcription success. State unsupported capabilities and missing evidence explicitly. Apply and test are separate user actions in the desktop UI.
