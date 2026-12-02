---
name: agent-desktop
description: Operate native desktop applications through the agent-desktop CLI and OS accessibility tree. Use when the user requests desktop-app inspection, interaction, UI automation, or verification. Not a browser automation tool.
---

# Agent Desktop

## Purpose

Use the `agent-desktop` CLI to observe and operate native desktop applications through the operating system accessibility tree. The CLI returns structured JSON and snapshot-scoped element references; the calling agent performs the observe, act, and verify loop.

Agent Desktop is a desktop-control tool, not an AI agent or browser automation framework. It does not embed a model and cannot reliably inspect UI that exposes no accessibility tree.

## When to use

Use this skill when the user asks to:
- Inspect a native desktop app's windows, controls, or accessible UI.
- Click, type, select, scroll, or otherwise interact with a desktop app.
- Automate a local desktop workflow with user authorization.
- Verify whether a desktop interaction produced the intended UI state.
- Diagnose an Agent Desktop permission, target, or interaction error.

## When not to use

Do not use this skill when:
- The task is website/browser automation. Use a browser-specific tool such as BrowserAct instead.
- The user only needs a simple explanation and no desktop interaction.
- The target application or surface is not available through Agent Desktop's supported accessibility APIs.
- The user has not authorized the requested interaction, especially when it changes data or sends information.

## Requirements and installation

The documented npm installation requires Node.js 18 or later.

Install the CLI globally:

```bash
npm install -g agent-desktop
```

Verify the executable:

```bash
agent-desktop version
agent-desktop status
```

The CLI also has platform-specific requirements and permissions. Check the official installation and platform documentation before troubleshooting or building from source:
- https://agent-browser.dev/desktop/installation
- https://agent-browser.dev/desktop/platforms/macos
- https://agent-browser.dev/desktop/platforms/windows
- https://agent-browser.dev/desktop/platforms/linux

## Mandatory bootstrap before first interaction

Before the first desktop action in a session, run:

```bash
agent-desktop status
agent-desktop skills get desktop
agent-desktop skills get platform
```

Read and follow the Markdown content returned in the JSON envelope's `data.content`. The CLI bundles version-matched desktop and platform guidance, so this runtime content is authoritative over a stale copied guide.

- `status` reports platform, permissions, supported surfaces, and state.
- `skills get desktop` provides the core observe-act-verify loop, reference rules, and retry policy.
- `skills get platform` provides the guidance for the OS running the binary.

If the CLI is unavailable, explain that it must be installed and do not claim to have inspected or operated the desktop.

## Operating workflow

1. **Identify the target app.** Use `agent-desktop list-apps` when the installed app name is uncertain. Do not guess application identifiers.
2. **Check readiness.** Inspect `agent-desktop status`. Confirm that required permissions are granted and that supported surfaces are available.
3. **Observe first.** Take a snapshot of the intended app/window. Use interactive output when action references are needed:
   ```bash
   agent-desktop snapshot --app "<app-name>" -i
   ```
4. **Narrow the target.** For dense interfaces, use a skeleton snapshot and drill into the relevant region. For multiple matching windows, inspect candidates and select an explicit window ID rather than guessing.
5. **Act on a current reference.** Use the complete snapshot-qualified reference exactly as returned, for example `@<snapshot_id>:e3`. Never invent a ref or use an unqualified `@eN`.
6. **Verify the result.** After an action, inspect the returned JSON and observe the UI again or use an appropriate `wait`/read command. A delivered action is not automatically proof that the intended application state changed.
7. **Recover carefully.** If a ref is stale, take a fresh snapshot and identify the target again. If an error includes `error.disposition.retry`, retry only when its value is `safe`. Never repeat an action marked `unsafe`.
8. **Report accurately.** Distinguish an action being dispatched from its effect being verified. Report permission gaps, unsupported surfaces, incomplete snapshots, or uncertain results.

## Safety, privacy, and confirmation

- Treat desktop snapshots, clipboard contents, screenshots, command output, and traces as potentially private. Do not upload or disclose them unless the user explicitly authorizes that transfer.
- Do not read or expose passwords, authentication tokens, private messages, financial details, or other sensitive data unless they are necessary for the user's explicitly authorized task.
- Ask for explicit confirmation before consequential actions such as submitting forms, sending messages, posting content, uploading files, making purchases, deleting data, changing settings, or confirming irreversible dialogs.
- Do not use desktop control to bypass authentication, access controls, security prompts, or other restrictions.
- Use only the application and scope the user authorized. Do not assume that access to a logged-in desktop session grants permission to perform every available action.
- Do not switch to headed/physical input or use destructive key combinations to bypass a policy denial. Follow the runtime skill and require user authorization for the intended effect.
- Keep credentials and sensitive values out of shell arguments, logs, reports, screenshots, and generated artifacts wherever possible.

## Interaction principles

- Prefer semantic accessibility actions on refs over coordinate-based or physical mouse input.
- Re-observe after UI changes; references belong to their snapshot and may become stale.
- Use explicit app and window targets when multiple candidates exist.
- Check snapshot completeness before treating the observed tree as exhaustive.
- Use `--headed` only when the task genuinely requires physical input and the user has authorized it.
- On PowerShell, quote refs such as `'@s8f3k2p9:e3'` to avoid PowerShell interpreting `@` as splatting syntax.

## Useful commands

```bash
# Read current runtime guides
agent-desktop skills get desktop
agent-desktop skills get platform

# Inspect app and windows
agent-desktop list-apps
agent-desktop list-windows --app "<app-name>"

# Observe interactive elements
agent-desktop snapshot --app "<app-name>" -i

# Act on a ref from the latest snapshot
agent-desktop click "@<snapshot_id>:e3"

# Verify a state change
agent-desktop snapshot --app "<app-name>" -i
```

Consult the runtime skill and command-specific help before using less common commands, flags, sessions, batch operations, or platform-specific features.

## Output expectations

For a completed task, state:
- Which application/window was operated.
- The actions performed.
- Whether the intended result was verified.
- Any permission or platform limitations.
- Any action that was skipped pending user confirmation.

Never report success solely because a CLI command returned `ok: true`.

## References

- Upstream repository: https://github.com/vercel-labs/agent-desktop
- Official skills documentation: https://agent-browser.dev/desktop/skills
- Quick start: https://agent-browser.dev/desktop/quick-start
- JSON output contract: https://agent-browser.dev/desktop/json-output
- Error recovery: https://agent-browser.dev/desktop/errors-and-recovery
- Upstream license: Apache-2.0. See `UPSTREAM-LICENSE` in this folder.

## Changelog

- `0.1.0` — Added a portable integration skill based on the official Agent Desktop documentation. Runtime guides remain authoritative.
