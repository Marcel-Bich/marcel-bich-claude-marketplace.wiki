# Claude Code Plugins by Marcel Bich

A collection of productivity plugins for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Anthropic's official CLI for Claude.

## Available Plugins

| Plugin | Description |
|--------|-------------|
| [Credo](./Claude-Code-Credo-Plugin) | The mentor framework - governs how a whole session runs: session modes, work-item lifecycle with a hard Definition of Done, budget-aware autonomy, verify and safety. Recommended default; GSD optional as an alternative task backend. Cloud agents as peers: [Credo Remote Agent Bridge](./Credo-Remote-Bridge) |
| [Dogma](./Claude-Code-Dogma-Plugin) | Intelligent rules sync with enforcement hooks |
| [Hydra](./Claude-Code-Hydra-Plugin) | Git Worktree management for parallel agent execution |
| [Signal](./Claude-Code-Signal-Plugin) | Desktop notifications for Claude Code |
| [Limit](./Claude-Code-Limit-Plugin) | Live API usage display in statusline |
| [Import](./Claude-Code-Import-Plugin) | Import external docs locally (bypass AI-blocking sites) |
| [Marketplace](./Claude-Code-Marketplace-Plugin) | Development tools for local plugin testing |

### Third-Party Plugins

| Plugin | Author | Description |
|--------|--------|-------------|
| [Get Shit Done](./Claude-Code-Get-Shit-Done-Plugin) | Marcel-Bich (secured fork) | Meta-prompting, context engineering and spec-driven development system |

## Requirements

All plugins require:
- `jq` - JSON processor (install: `sudo apt install jq` / `brew install jq`)
- **Supported:** Linux, macOS, WSL2
- **Not supported:** Native Windows / PowerShell (use WSL2 instead)

## Installation

Add this marketplace to Claude Code:

```bash
claude plugin marketplace add Marcel-Bich/marcel-bich-claude-marketplace
```

Or within a Claude session:
```
/plugin marketplace add Marcel-Bich/marcel-bich-claude-marketplace
```

Then install plugins:

```bash
claude plugin install credo@marcel-bich-claude-marketplace
claude plugin install dogma@marcel-bich-claude-marketplace
claude plugin install hydra@marcel-bich-claude-marketplace
claude plugin install signal@marcel-bich-claude-marketplace
claude plugin install limit@marcel-bich-claude-marketplace
claude plugin install import@marcel-bich-claude-marketplace
claude plugin install marketplace@marcel-bich-claude-marketplace
claude plugin install get-shit-done@marcel-bich-claude-marketplace
```

Or within a Claude session:
```
/plugin install credo@marcel-bich-claude-marketplace
/plugin install dogma@marcel-bich-claude-marketplace
/plugin install hydra@marcel-bich-claude-marketplace
/plugin install signal@marcel-bich-claude-marketplace
/plugin install limit@marcel-bich-claude-marketplace
/plugin install import@marcel-bich-claude-marketplace
/plugin install marketplace@marcel-bich-claude-marketplace
/plugin install get-shit-done@marcel-bich-claude-marketplace
```

**Note:** When using `/plugin` commands within a Claude session, restart Claude afterwards for changes to take effect.

## Updating Plugins

1. Run `/plugin` in Claude Code
2. Go to **Marketplaces** tab
3. Enable **"Enable auto-update"** for automatic updates, or select **"Update marketplace"** manually
4. Go to **Installed** tab and update individual plugins
5. Restart Claude Code after updating

## Troubleshooting

### Plugin not found after adding marketplace

If `claude plugin install` says "Plugin not found":

```bash
# 1. Manually update the marketplace clone
cd ~/.claude/plugins/marketplaces/marcel-bich-claude-marketplace
git pull origin main

# 2. Try installing again
claude plugin install <plugin>@marcel-bich-claude-marketplace
```

### Plugin updates not working

If the normal update process via `/plugin` doesn't work:

```bash
# 1. Manually update the marketplace clone
cd ~/.claude/plugins/marketplaces/marcel-bich-claude-marketplace
git pull origin main

# 2. Reinstall the plugin
claude plugin uninstall <plugin>@marcel-bich-claude-marketplace
claude plugin install <plugin>@marcel-bich-claude-marketplace

# 3. Restart Claude Code
```

Replace `<plugin>` with `credo`, `dogma`, `signal`, `limit`, `hydra`, `import`, or `get-shit-done`.

This is a known limitation of the Claude CLI plugin system where the local marketplace clone is not always automatically synced.

## Source Code

- [GitHub Repository](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace)

## License

MIT - See [LICENSE](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/LICENSE) for full terms.

---

**Tags:** Claude Code, Anthropic, CLI, Plugins, Productivity, Workflow Guides, Best Practices, Desktop Notifications, API Usage, Rules Enforcement, Git Worktree, Parallel Agents, Documentation Import, Context7, Playwright, WSL, Windows, Linux, macOS

**Author:** [Marcel Bich](https://github.com/Marcel-Bich)
