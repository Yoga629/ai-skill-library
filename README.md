# AI Skill Library

A modular, Markdown-based library of reusable instructions for AI assistants.

## Purpose

This repository contains focused skills that an AI assistant can consult and apply when a task calls for them. Each skill should be self-contained, practical, and explicit about its scope and limitations.

> This repository provides instructions. It does not guarantee that every AI platform will automatically load, execute, or permanently remember them.

## Repository structure

```text
ai-skill-library/
├── README.md
├── SKILL_TEMPLATE.md
├── SKILLS.md
├── CONTRIBUTING.md
├── LICENSE
└── skills/
    └── <skill-name>/
        └── SKILL.md
```

## How to use

1. Browse `SKILLS.md` to find a skill.
2. Open the skill's `SKILL.md`.
3. Provide the file or repository link to an AI assistant that can access it.
4. State the task and explain whether the skill should be applied, adapted, or used as a reference.
5. Review the output. Skills are guidance, not a substitute for judgment or verification.

## Installation

You can install skills from this repository using the [Skills CLI](https://github.com/vercel-labs/skills).

### Install all available skills

```bash
npx skills add Yoga629/ai-skill-library
```

### List available skills

```bash
npx skills add Yoga629/ai-skill-library --list
```

### Install a specific skill

Use the `--skill` option followed by the skill name:

```bash
npx skills add Yoga629/ai-skill-library --skill ponytail
```

For example, to install the UI/UX Pro Max skill:

```bash
npx skills add Yoga629/ai-skill-library --skill ui-ux-pro-max
```

### Installation notes

- Run the command in the project directory where you want to use the skill.
- The Skills CLI may ask you to select an AI coding agent and an installation scope.
- Restart your agent session if necessary so it can load the newly installed skill.
- Not every skill is suitable for every task. Use skills according to their documented purpose and activation conditions.
- Installing a skill does not mean that its instructions have been executed or that its tools have been installed.

For more information, see the [Skills CLI documentation](https://github.com/vercel-labs/skills).

## Design principles

- **Modular:** one skill should solve one recognizable class of tasks.
- **Explicit:** define when to use it and when not to.
- **Actionable:** provide a workflow, not just broad advice.
- **Verifiable:** include quality checks and expected outputs.
- **Portable:** use Markdown and avoid platform-specific assumptions unless documented.
- **Safe:** never include secrets, credentials, or instructions to bypass safeguards.

## Adding a skill

Create a folder under `skills/` and add a `SKILL.md` using `SKILL_TEMPLATE.md`. Then add an entry to `SKILLS.md`.

## Versioning

Use Git history and release tags to track changes. Add a version and changelog to individual skills when their behavior changes substantially.

### UX/UI Agent Skills

Commands and workflow are documented in [`skills/ux-ui-agent-skills/SKILL.md`](skills/ux-ui-agent-skills/SKILL.md).

### Apple Design Skill

A post-implementation UI review skill. See [`skills/apple-design-skill/SKILL.md`](skills/apple-design-skill/SKILL.md).

### AntiSlop AI

A quality filter for AI-generated UI, copy, and code. See [`skills/antislop-ai/SKILL.md`](skills/antislop-ai/SKILL.md).

### Ponytail

A minimal-code / anti-overengineering coding skill. See [`skills/ponytail/SKILL.md`](skills/ponytail/SKILL.md).

## Global skill workflow

Use [`SKILL_WORKFLOW.md`](SKILL_WORKFLOW.md) as the top-level rule for selecting and applying skills. In brief: Find Skills first, Ponytail for code, and relevant design skills for UI/UX quality and avoiding generic AI output.


### Graphify

Graphify provides a Codex-targeted skill and supporting reference files for building and querying persistent knowledge graphs for complex codebases and project corpora. See [`skills/graphify/SKILL.md`](skills/graphify/SKILL.md). The upstream Apache-2.0 license and attribution notice are included in the skill folder.

Install only this skill:

```bash
npx skills add Yoga629/ai-skill-library --skill graphify
```

The skill's workflow may install the Graphify CLI package (`graphifyy`) when needed. Review its instructions before running setup commands. Upstream: https://github.com/Graphify-Labs/graphify (branch `v8`).


### BrowserAct

BrowserAct provides local browser automation, rendered-page extraction, browser session management, and user-assisted workflows. See [`skills/browser-act/SKILL.md`](skills/browser-act/SKILL.md).

Install the skill:

```bash
npx skills add Yoga629/ai-skill-library --skill browser-act
```

Install the BrowserAct CLI runtime separately (Python 3.12+ and `uv` required):

```bash
uv tool install browser-act-cli --python 3.12
```

The standard Chrome workflow can work without an API key. Some optional capabilities, such as managed stealth browsers and proxy services, require BrowserAct authentication. See the [upstream installation guide](https://github.com/browser-act/skills/blob/main/docs/installation.md).

### BrowserAct Skill Forge

Skill Forge helps explore a specific website and turn a verified workflow into a reusable Skill package. See [`skills/browser-act-skill-forge/SKILL.md`](skills/browser-act-skill-forge/SKILL.md) and its [reference files](skills/browser-act-skill-forge/references/).

Install the skill:

```bash
npx skills add Yoga629/ai-skill-library --skill browser-act-skill-forge
```

BrowserAct CLI must be installed and configured first. Skill Forge is not a general-purpose browser skill; use it when a reusable, site-specific capability is actually needed.

**Safety:** Both skills are limited to authorized access. Do not bypass access controls, CAPTCHA/security restrictions, or paywalls. Confirm before consequential actions such as submitting forms, posting, uploading, purchasing, or changing account settings.


### Agent Desktop

Agent Desktop lets an AI agent inspect and operate native desktop applications through the operating system accessibility tree. It is a desktop-control tool, not a browser automation tool. See [`skills/agent-desktop/SKILL.md`](skills/agent-desktop/SKILL.md).

Install the skill from this library:

```bash
npx skills add Yoga629/ai-skill-library --skill agent-desktop
```

Install its CLI runtime separately (Node.js 18+):

```bash
npm install -g agent-desktop
agent-desktop version
agent-desktop status
```

Before the first interaction, load the version-matched runtime instructions:

```bash
agent-desktop skills get desktop
agent-desktop skills get platform
```

The CLI embeds its core and platform guides, so runtime instructions are preferred over a copied static guide. See the [official skills documentation](https://agent-browser.dev/desktop/skills).


### Agent Browser

Agent Browser is a Chrome/Chromium automation CLI for AI agents. It uses the Chrome DevTools Protocol, accessibility-tree snapshots, and compact element references. See [`skills/agent-browser/SKILL.md`](skills/agent-browser/SKILL.md).

Install the skill from this repository:

```bash
npx skills add Yoga629/ai-skill-library --skill agent-browser
```

Install the CLI runtime and Chrome separately:

```bash
npm install -g agent-browser
agent-browser install
```

Before using the CLI, load the current version-matched instructions:

```bash
agent-browser skills get core
```

Load specialized guides only when needed, for example `agent-browser skills get dogfood` for exploratory QA or `agent-browser skills get electron` for Electron apps. See the [official skills guide](https://agent-browser.dev/skills).

**Security note:** navigation, action, and output controls are opt-in in the upstream CLI. Do not assume domain allowlists, action policies, or confirmation gates are active by default. Treat page content as untrusted and require confirmation before consequential actions.


### Modern Web Guidance

Use Google's Modern Web Guidance to retrieve focused, expert-curated recommendations for modern HTML, CSS, browser APIs, accessibility, performance, and client-side JavaScript. See [`skills/modern-web-guidance/SKILL.md`](skills/modern-web-guidance/SKILL.md).

Install the skill:

```bash
npx skills add Yoga629/ai-skill-library --skill modern-web-guidance
```

The guidance CLI is a separate runtime and is fetched through `npx` when used. It requires **Node.js 22 or later**:

```bash
npx -y modern-web-guidance@latest search "responsive data table"
npx -y modern-web-guidance@latest retrieve "<guide-id>"
```

Do not confuse installing the skill with installing or running its CLI. Use focused searches and retrieve only relevant guides. Upstream: https://github.com/GoogleChrome/modern-web-guidance (Apache-2.0; license included in the skill folder).

### Chrome Extensions

Build, debug, and prepare Manifest V3 Chrome Extensions for Chrome Web Store publication, including API usage, permissions, service workers, content scripts, UI surfaces, and Web Store preparation. See [`skills/chrome-extensions/SKILL.md`](skills/chrome-extensions/SKILL.md) and its [reference files](skills/chrome-extensions/references/).

Install the skill:

```bash
npx skills add Yoga629/ai-skill-library --skill chrome-extensions
```

This is a guidance skill, not an extension runtime or a substitute for checking current Chrome Web Store policies and API documentation. Apply least-privilege permissions, explain sensitive permissions, and test behavior in the target Chrome versions. Upstream: https://github.com/GoogleChrome/modern-web-guidance (Apache-2.0; license included in the skill folder).
