# Get Shit Done Plugin

> Third-party plugin by [Lex Christopherson (TACHES)](https://github.com/glittercowboy)

Meta-prompting, context engineering and spec-driven development system for Claude Code.

## About

This is a **wrapper plugin** for convenient marketplace installation. All code and credit belongs to the original author. We only provide the packaging - no modifications have been made.

**Original Repository:** https://github.com/glittercowboy/get-shit-done

Thank you, Lex, for building this in the open and inspiring others to dream big and just ship it.

## What it does

GSD (Get Shit Done) solves "context rot" - the quality degradation that happens when Claude fills its context window. It provides:

- Structured project initialization with deep questioning
- Roadmap and phase-based development
- State tracking across sessions
- Subagent orchestration for clean context
- Atomic git commits

## Installation

```bash
claude plugin install get-shit-done@marcel-bich-claude-marketplace
```

Then run once:

```
/gsd:setup
```

## Commands

| Command | Description |
|---------|-------------|
| `/gsd:setup` | Install resources (run once after plugin install) |
| `/gsd:new-project` | Start a new project |
| `/gsd:create-roadmap` | Create project roadmap |
| `/gsd:progress` | View current progress |
| `/gsd:help` | Full command reference |

See `/gsd:help` for all 27 commands.

## Documentation

**[Full documentation on the original repository](https://github.com/glittercowboy/get-shit-done)**

## License

MIT - [Lex Christopherson](https://github.com/glittercowboy/get-shit-done/blob/main/LICENSE)

---

**Tags:** Claude Code, Third Party Plugin, Community Plugin, Project Management, Context Engineering, Meta-Prompting, Spec-Driven Development, GSD, Get Shit Done, TACHES, Lex Christopherson

**Original Author:** [Lex Christopherson](https://github.com/glittercowboy)
