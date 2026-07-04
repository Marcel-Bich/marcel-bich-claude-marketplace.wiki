# Claude Code Signal Plugin - Desktop Notifications

Desktop notifications showing what Claude Code is working on - stay informed even when the terminal is not in focus.

**Use case:** You're working in your IDE or browser while Claude Code runs in a terminal. With this plugin, you'll see desktop notifications about what Claude is doing - no need to constantly switch back to the terminal.

Works great with `claude --dangerously-skip-permissions` for autonomous workflows where you want to monitor progress without watching the terminal.

## Features

- **Live Status** - See what Claude is working on without switching to the terminal
- **Desktop Notifications** - Non-stacking notifications that replace each other
- **Sound Alerts** - Configurable volume, separate for completion and attention sounds
- **AI Summaries** - Optional Haiku-powered summaries of completed work (disabled by default)
- **Kitty Tab Indicator** - Visual tab title prefix during active Claude sessions (kitty terminal only)
- **Smart Filtering** - No spam from subagents, debounced notifications
- **Cross-Platform** - Works on Linux and WSL2 (Windows 10/11)

## Requirements

### Linux
- Desktop notifications (GNOME, KDE, etc.)
- `jq` - JSON processor (install: `sudo apt install jq`)
- `gdbus` or `notify-send` - For desktop notifications
- Sound alerts (optional) - the plugin uses the first available player, in this order:
  - `paplay` + `pactl` (PulseAudio, `pulseaudio-utils`) - honours the configured volume
  - `pw-play` (PipeWire, `pipewire-bin` on Debian/Ubuntu) - honours the configured volume
  - `ffplay` (ffmpeg) - last resort, plays at full volume
- `bc` - For volume calculations (optional)

### WSL2 (Windows 10/11)
- `jq` - JSON processor (install: `sudo apt install jq`)
- `powershell.exe` - For Windows toast notifications and sounds (available by default in WSL)
- Optional: [BurntToast](https://github.com/Windos/BurntToast) PowerShell module for better notifications

## Installation

```bash
claude plugin marketplace add Marcel-Bich/marcel-bich-claude-marketplace
claude plugin install signal@marcel-bich-claude-marketplace
```

## Configuration

Configure via environment variables in `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_MB_NOTIFY_HAIKU": "false",
    "CLAUDE_MB_NOTIFY_SOUND_COMPLETE": "0.4",
    "CLAUDE_MB_NOTIFY_SOUND_ATTENTION": "0.25"
  }
}
```

### Options

| Variable | Default | Description |
|----------|---------|-------------|
| `CLAUDE_MB_NOTIFY_HAIKU` | `false` | Enable AI summaries on task completion |
| `CLAUDE_MB_NOTIFY_SOUND_COMPLETE` | `0.4` | Completion sound volume (0-1, 0 = off) |
| `CLAUDE_MB_NOTIFY_SOUND_ATTENTION` | `0.25` | Attention sound volume (0-1, 0 = off) |
| `CLAUDE_MB_KITTY_TAB` | `true` | Kitty tab title indicator (true/false) |

### Sound Volume

Sound volume is relative to your system volume:
- `0.4` = 40% of current system volume
- `0.25` = 25% of current system volume
- `0` = Sound disabled

### AI Summaries (disabled by default)

> **Cost Warning:** Enabling this feature will use your Anthropic API credits. Each notification triggers a Haiku API call which costs real money. You are responsible for monitoring your own API usage and costs.

When enabled (`CLAUDE_MB_NOTIFY_HAIKU=true`), the plugin uses Haiku to generate a brief summary of the work completed. This:
- **Costs API credits** (~0.001-0.01 USD per notification, depending on context size)
- Requires the `claude` CLI to be available and authenticated
- Shows a one-sentence summary in the notification

## Notification Types

### Completion (Stop)
- Triggered when a task completes
- Shows AI summary (if enabled) or generic message
- Plays `complete.oga` sound

### Tool Waiting (PreToolUse)
- Triggered when Bash commands need approval
- Shows the command being executed
- Plays `message.oga` sound

### Input Required (Notification)
- Triggered for permission prompts, idle prompts, etc.
- Shows what type of input is needed
- Plays `message.oga` sound

## Kitty Tab Indicator

When running Claude Code inside the [kitty terminal](https://sw.kovidgoyal.net/kitty/), the plugin can mark the tab title with a prefix so you can see at a glance which tab has an active session -- even when you have many tabs open.

### How it works

- **Session start:** The tab title is prefixed with `[ai...]` (e.g. `[ai...] my-project`)
- **Input required:** The prefix changes to `[ask]` when user input or permission is needed
- **Session end:** The prefix changes to `[fin]` (e.g. `[fin] my-project`)
- **Tab focused for 3 seconds:** The original title is restored automatically

The kitty tab title is also used in desktop notifications for context, so you can see which project a notification belongs to.

This makes it easy to spot which tab Claude is working in and whether the session is still running or finished.

### Configuration

The indicator is **enabled by default** when kitty is detected. To disable it:

```json
{
  "env": {
    "CLAUDE_MB_KITTY_TAB": "false"
  }
}
```

### Requirements

Your `kitty.conf` must have remote control enabled:

```
allow_remote_control yes
listen_on unix:/tmp/mykitty
```

Without these settings, kitty does not expose the socket needed to read and set tab titles. The plugin will silently skip the indicator if the socket is not found.

### tmux support

The indicator also works inside tmux sessions running in kitty. The plugin detects the tmux client and resolves the correct kitty window PID through the process tree.

## Troubleshooting

### No notifications appearing
- Check if `notify-send` or `gdbus` is installed
- Verify your desktop environment supports notifications

### No sound
- Check if a supported player is installed: `paplay` (PulseAudio), `pw-play` (PipeWire), or `ffplay` (ffmpeg)
- For PulseAudio, verify it is running: `pactl info`
- On PipeWire-only systems (e.g. Ubuntu 24.04 without `pulseaudio-utils`), install `pipewire-bin` for `pw-play`
- Check sound volume isn't set to 0

### Notifications stacking
- The plugin uses gdbus for notification replacement
- If falling back to notify-send, stacking may occur

### WSL: No notifications appearing
- Verify `powershell.exe` is accessible from WSL: `which powershell.exe`
- Install BurntToast for better notifications: `powershell.exe -c "Install-Module -Name BurntToast -Scope CurrentUser"`
- Check Windows notification settings (Settings > System > Notifications)

### Kitty tab indicator not appearing
- Verify `allow_remote_control yes` is set in your `kitty.conf`
- Verify `listen_on unix:/tmp/mykitty` is set in your `kitty.conf`
- Check that the socket exists: `ls /tmp/mykitty*`
- Make sure `CLAUDE_MB_KITTY_TAB` is not set to `false`
- Enable debug logging with `CLAUDE_MB_SIGNAL_DEBUG=true` for details

### WSL: No sound
- Windows sounds are played via PowerShell's MediaPlayer API
- Check if Windows sounds are enabled in your system settings
- Volume is converted from Linux scale (0.4 Linux = 0.05 Windows)

## Updating

1. Run `/plugin` in Claude Code
2. Go to **Marketplaces** tab and select "Update marketplace"
3. Go to **Installed** tab and update the signal plugin
4. Restart Claude Code

## Disclaimer

This software is provided "as is", without warranty of any kind. Use at your own risk.

- The author is **not responsible** for any costs, damages, or issues arising from use of this plugin
- **You are solely responsible** for any API costs incurred (especially when enabling Haiku summaries)
- **You are solely responsible** for ensuring this plugin is compatible with your system
- No support or maintenance is guaranteed

## License

MIT - See [LICENSE](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/plugins/signal/LICENSE) for full terms.

---

**See also:** [Dogma](./Claude-Code-Dogma-Plugin) | [Limit](./Claude-Code-Limit-Plugin) | [All Plugins](./Home)

---

<details>
<summary>Keywords / Tags</summary>

Claude Code, Claude Code Plugin, Claude Code Extension, Claude Code Kitty, Claude Code Kitty Tab, Claude Code Tab Indicator, Kitty Terminal, Kitty Tab Title, Claude Code Notifications, Claude Code Desktop Notifications, Claude Code Terminal Notifications, Claude Code Alerts, Claude Code Sound, Claude Code Audio, Claude Code Toast, Claude Code Status, Claude Code Progress, Claude Code Monitoring, Claude Code Background, Claude Code Autonomous, Claude Code Dangerously Skip Permissions, Anthropic CLI, Anthropic Plugin, Anthropic Extension, Anthropic Claude, Anthropic AI, AI Agent Notifications, AI Agent Alerts, AI Agent Status, AI Agent Monitoring, AI Code Assistant, AI Coding, AI Programming, AI Development, Desktop Notifications, Terminal Notifications, System Notifications, Toast Notifications, Push Notifications, Sound Alerts, Audio Alerts, Notification Sound, Complete Sound, Attention Sound, WSL, WSL2, WSL Notifications, Windows Subsystem Linux, Windows 10, Windows 11, Windows Notifications, Linux Notifications, GNOME Notifications, KDE Notifications, Ubuntu Notifications, Debian Notifications, notify-send, gdbus, BurntToast, PowerShell Notifications, PulseAudio, paplay, pactl, Cross Platform, Background Tasks, Autonomous Coding, Haiku Summary, AI Summary, Task Completion, Tool Waiting, Permission Prompt, Input Required, Claude Code Hooks, Stop Hook, PreToolUse Hook, Notification Hook, Marcel Bich, marcel-bich-claude-marketplace, signal plugin, notification plugin

</details>
