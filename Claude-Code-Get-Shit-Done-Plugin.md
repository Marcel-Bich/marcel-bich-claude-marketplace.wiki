# Get Shit Done Plugin

> Third-party workflow, installed from an own secured & frozen fork (markdown skills only)

Installer for the Get-Shit-Done workflow system (own secured & frozen fork, markdown skills only) - a meta-prompting, context engineering and spec-driven development system for Claude Code.

## About

This plugin is an **installer** that copies GSD commands and resources to the correct locations:

- `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/commands/gsd/` (slash commands)
- `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/get-shit-done/` (templates, workflows, references)

After setup, you use the GSD commands directly. Only markdown skills are installed - no executable code, hooks, or npm packages.

**Source:** https://github.com/Marcel-Bich/get-shit-done (secured, frozen fork - pinned snapshot, markdown skills only)

## Installation

```bash
claude plugin install get-shit-done@marcel-bich-claude-marketplace
```

Then run once to install GSD:

```
/gsd:setup
```

**Important:** Restart Claude Code after setup to load the new commands.

## Commands

| Command | Description |
|---------|-------------|
| `/gsd:setup` | Install GSD into the active Claude config dir (`${CLAUDE_CONFIG_DIR:-$HOME/.claude}`) |
| `/gsd:uninstall` | Remove GSD from the active Claude config dir (`${CLAUDE_CONFIG_DIR:-$HOME/.claude}`) |

After setup, use the GSD commands (e.g., `/gsd:new-project`, `/gsd:map-codebase`, `/gsd:help`).

## License

MIT

---

**Tags:** Claude Code, Third Party Plugin, Community Plugin, Project Management, Context Engineering, Meta-Prompting, Spec-Driven Development, GSD, Get Shit Done
