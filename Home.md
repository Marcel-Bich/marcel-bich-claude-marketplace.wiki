# Claude Code Plugins by Marcel Bich

A collection of productivity plugins for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Anthropic's official CLI for Claude.

## Available Plugins

| Plugin | Description |
|--------|-------------|
| [Dogma](./Claude-Code-Dogma-Plugin) | Rules enforcement and instruction sync for Claude Code |
| [Signal](./Claude-Code-Signal-Plugin) | Desktop notifications for Claude Code |
| [Limit](./Claude-Code-Limit-Plugin) | Live API usage display in statusline |

## Quick Installation

```bash
# Add the marketplace
claude plugin marketplace add Marcel-Bich/marcel-bich-claude-marketplace

# Install a plugin
claude plugin install dogma@marcel-bich-claude-marketplace
claude plugin install signal@marcel-bich-claude-marketplace
claude plugin install limit@marcel-bich-claude-marketplace
```

## Requirements

All plugins require:
- `jq` - JSON processor (install: `sudo apt install jq`)

## Updating Plugins

1. Run `/plugin` in Claude Code
2. Go to **Marketplaces** tab and select "Update marketplace"
3. Go to **Installed** tab and update individual plugins
4. Restart Claude Code

## Source Code

- [GitHub Repository](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace)

---

**Tags:** Claude Code, Anthropic, CLI, Plugins, Productivity, Desktop Notifications, API Usage, Rules Enforcement, WSL, Windows, Linux, macOS

**Author:** [Marcel Bich](https://github.com/Marcel-Bich)
