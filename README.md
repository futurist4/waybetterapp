# App GUI (`waybetterapp`)

> Credits and acknowledgments: [waybetterui](https://github.com/waybetterui)

## What this project is

A multi-command skill suite for building, enhancing, auditing, and fixing desktop and native app GUIs (Rust, C++, Windows, and web-shell frameworks like Tauri and Dioxus).

It splits the full workflow into focused commands so you can run a complete build or target a specific fix such as padding, motion, or interaction states without losing the core standard.

## Available commands

| Command | Purpose |
|---|---|
| `gui-design` | Complete end-to-end GUI build and audit standard |
| `build-gui` | Build a new desktop or native app GUI from scratch |
| `enhance-gui` | Restyle and upgrade an existing app GUI from tokens up |
| `audit-gui` | Inspect every view, state, and DPI scale and produce a defect list |
| `fix-padding` | Fix spacing, padding, alignment, overflow, and DPI scaling defects |
| `fix-motion` | Add or fix purposeful transitions, reduced motion, and zero idle repainting |
| `fix-states` | Fix missing interaction states, contrast, keyboard focus, and AccessKit/screen readers |

## Installation

Install the full command suite directly from GitHub:

```bash
npx skills add waybetterui/waybetterapp
```

Or install a single command:

```bash
npx skills add waybetterui/waybetterapp --skill enhance-gui
npx skills add waybetterui/waybetterapp --skill fix-padding
```

### Claude Code Plugin / Marketplace

```text
/plugin marketplace add waybetterui/waybetterapp
/plugin install waybetterapp@waybetterapp
```

### Multi-Agent Discovery

This repository includes ready-to-use agent manifests (`.claude-plugin`, `.cursor-plugin`, `.codex-plugin`, `AGENTS.md`, `CLAUDE.md`) and synchronized skill directories for **Antigravity** (`.agent/skills`), **Universal / Codex** (`.agents/skills`, `.codex/skills`), **Claude Code** (`.claude/skills`), **Cursor** (`.cursor/skills`), **Gemini CLI** (`.gemini/skills`), **GitHub Copilot** (`.github/skills`), **Windsurf** (`.windsurf/skills`), **Kiro**, **OpenCode**, **Qoder**, **Rovo Dev**, **Trae**, **Trae China**, **Veto**, **Mistral Vibe**, **Devin**, **Hermes**, **Pi**, **Oh My Pi**, and **DeepSeek Harness**.

For manual installation, copy the folders inside `skills/` into your agent's skills directory (for example `.agents/skills/`).

Read the complete specification in [skills/gui-design/SKILL.md](skills/gui-design/SKILL.md).

## License

Licensed under the [Apache License 2.0](LICENSE) ([http://www.apache.org/licenses/](http://www.apache.org/licenses/)).
