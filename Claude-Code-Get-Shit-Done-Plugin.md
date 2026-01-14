# Get Shit Done Plugin

> Third-party plugin by [TÂCHES (glittercowboy)](https://github.com/glittercowboy)

Installer for TÂCHES' Get-Shit-Done workflow system - a meta-prompting, context engineering and spec-driven development system for Claude Code.

## About

This plugin is an **installer** that copies GSD commands and resources to the correct locations:

- `~/.claude/commands/gsd/` (slash commands)
- `~/.claude/get-shit-done/` (templates, workflows, references)

After setup, you use the original GSD commands directly - this plugin provides no wrappers or modifications.

**Original Repository:** https://github.com/glittercowboy/get-shit-done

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
| `/gsd:setup` | Install GSD to ~/.claude/ |
| `/gsd:uninstall` | Remove GSD from ~/.claude/ |

After setup, use the GSD commands (e.g., `/gsd:new-project`, `/gsd:map-codebase`, `/gsd:help`).

## Documentation

**[Full documentation on the original repository](https://github.com/glittercowboy/get-shit-done)**

## License

MIT - [TÂCHES](https://github.com/glittercowboy/get-shit-done/blob/main/LICENSE)

---

**Tags:** Claude Code, Third Party Plugin, Community Plugin, Project Management, Context Engineering, Meta-Prompting, Spec-Driven Development, GSD, Get Shit Done, TÂCHES, glittercowboy

**Original Author:** [TÂCHES (glittercowboy)](https://github.com/glittercowboy)
