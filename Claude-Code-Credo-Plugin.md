# Claude Code Credo Plugin

Opinionated workflow guides and best practices - the preacher's proven patterns for Claude Code projects.

## Overview

Credo (Latin: "I believe") provides battle-tested workflows for Claude Code projects. These are patterns refined through daily use - a belief system for productive development.

Instead of wandering in darkness, follow the proven path.

## Installation

```bash
claude plugin install credo@marcel-bich-claude-marketplace
```

Or within a Claude session:
```
/plugin install credo@marcel-bich-claude-marketplace
```

**Note:** Restart Claude after installation for the plugin to take effect.

## Commands

| Command | Description |
|---------|-------------|
| `/credo:setup` | Set up Claude Code with plugins, instructions, and project structure |
| `/credo:psalm` | Interactive guide to available topics and workflows (runs setup first) |
| `/credo:session-init` | Initialize session with main agent workflow instructions |

## Usage

**For new projects or first-time setup:**
```
/credo:setup
```

This handles plugin installation, Claude instructions sync, and project initialization.

**For exploring topics and workflows:**
Run `/credo:psalm` to get an interactive menu:

```
What would you like to explore?

- Project Setup: Step-by-step workflow for new or existing projects (Recommended)
- Parallel Development: Run multiple features simultaneously with hydra
- Code Quality: Automatic linting and formatting
- Debugging: Systematic debugging methodology
- Decision Making: Mental frameworks for tough choices
- Something else: Ask your own question
```

Or provide a topic directly:
```
/credo:psalm How do I set up a new project?
```

## Topics Covered

### Project Setup Workflow

Complete step-by-step guide for:
- **Greenfield projects** - Start from scratch with proper structure
- **Brownfield projects** - Add Claude Code to existing codebases

Includes prerequisites check, plugin installation, language settings, Claude instructions sync, and GSD workflow integration.

### Parallel Development (hydra)

Run multiple features simultaneously without Git conflicts:
- Worktree creation and management
- Agent spawning with custom settings
- Merging and cleanup

### Code Quality (dogma)

Automatic formatting and linting:
- ESLint + Prettier setup
- Pre-commit hooks
- Version synchronization

### Debugging (gsd)

Systematic debugging methodology:
- Hypotheses formulation
- Test-driven investigation
- Logging strategies

### Documentation (import)

Cache and search API docs locally:
- Bypass AI-blocking sites
- Local search
- Auto-update

### Decision Making (consider)

Mental frameworks for tough choices:
- First principles thinking
- SWOT analysis
- 10-10-10 rule
- Eisenhower matrix

## Prerequisites

Credo works best with these plugins from marcel-bich-claude-marketplace:

| Plugin | Purpose | Required |
|--------|---------|----------|
| **get-shit-done** | Project planning, roadmaps, phases | Yes |
| **dogma** | Claude instructions sync, linting hooks | Yes |
| **hydra** | Parallel worktree execution | Optional |

### Automatic Setup

When you run `/credo:psalm`, the preacher automatically:

1. **Checks for required plugins** - If dogma or get-shit-done are missing, offers to install them
2. **Checks for teachings** - If `CLAUDE/` directory is missing, offers to run `/dogma:sync`

This means new users can simply run `/credo:psalm` and be guided through the complete setup process.

## The Preacher's Tips

**Worktree settings BEFORE spawn:** When using hydra, configure `.claude/settings.json` in the worktree BEFORE spawning agents.

**Avoid interrupting running processes:** Don't add intermediate messages while Claude is working. Instead:
1. Keep a notepad alongside Claude
2. Write down everything that comes to mind
3. Process notes after current task completes

Discipline brings clarity. Chaos breeds confusion.

## Configuration

No configuration required. Credo provides guidance, not automation.

To disable parts of other plugins (e.g., no linting for non-code projects), create `.claude/settings.local.json`:

```json
{
  "env": {
    "CLAUDE_MB_DOGMA_LINT_ON_STOP": "false",
    "CLAUDE_MB_DOGMA_PRE_COMMIT_LINT": "false",
    "CLAUDE_MB_DOGMA_SKIP_LINT_CHECK": "true"
  }
}
```

## Source Code

- [Plugin Directory](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/tree/main/plugins/credo)

## License

MIT
