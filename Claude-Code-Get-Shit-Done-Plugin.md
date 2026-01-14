# Get Shit Done Plugin

> Third-party plugin by [TÂCHES (glittercowboy)](https://github.com/glittercowboy)

Installer for TÂCHES' Get-Shit-Done workflow system - a meta-prompting, context engineering and spec-driven development system for Claude Code.

## About

This plugin is an **installer** that clones the original GSD repository to `~/.claude/get-shit-done/`. After setup, you use the original commands directly - this plugin provides no wrappers or modifications.

**Original Repository:** https://github.com/glittercowboy/get-shit-done

## Installation

```bash
claude plugin install get-shit-done@marcel-bich-claude-marketplace
```

Then run once to clone the GSD repository:

```
/gsd:setup
```

## Commands

| Command | Description |
|---------|-------------|
| `/gsd:setup` | Clone GSD to ~/.claude/get-shit-done/ |
| `/gsd:uninstall` | Remove GSD from ~/.claude/get-shit-done/ |

After setup, use the original GSD commands (e.g., `/new-project`, `/progress`, `/help`).

## Documentation

**[Full documentation on the original repository](https://github.com/glittercowboy/get-shit-done)**

## License

MIT - [TÂCHES](https://github.com/glittercowboy/get-shit-done/blob/main/LICENSE)

---

**Tags:** Claude Code, Third Party Plugin, Community Plugin, Project Management, Context Engineering, Meta-Prompting, Spec-Driven Development, GSD, Get Shit Done, TÂCHES, glittercowboy

**Original Author:** [TÂCHES (glittercowboy)](https://github.com/glittercowboy)
