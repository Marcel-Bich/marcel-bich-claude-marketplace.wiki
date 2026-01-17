# Claude Code Limit Plugin - Live API Usage Display

Live API usage display in Claude Code statusline - shows your utilization with colored progress bars and reset times using real Anthropic API data.

**Use case:** You want to see your actual API usage limits (the same data shown by `/usage`) directly in the statusline, updating with each Claude response.

Unlike tools that estimate usage from local logs, this plugin fetches the real utilization data from Anthropic's API.

## Features

- **Real API Data** - Shows actual utilization from Anthropic's OAuth API (same as `/usage`)
- **Colored Progress Bars** - Visual indicators with signal colors based on utilization
- **Multiple Limits** - 5-hour, 7-day, Opus, Sonnet, and Extra Credits
- **Reset Times** - Shows exact reset date and time for each limit
- **CWD Display** - Current working directory
- **Git Info** - Worktree, changes (+X,-Y) with colors (green/red), and branch
- **Context Metrics** - Token count, usable %, and total %
- **Token Metrics** - In, Out, Cached, Total tokens
- **Session Info** - Total duration, API duration, Style, Cost
- **Smart Display** - Only shows limits that are available/relevant
- **Cross-Platform** - Works on Linux, macOS, and WSL2

## Output Example

```
cwd: /home/user/projects/my-app
[wt] main (+15,-3)⎇ feature-branch
Tokens  -> In: 8         Out: 308       Cached: 105.8k   Total: 316
Context -> Ctx: 966.2k   Ctx: 48.3%     Ctx(usable): 60.4%
Session -> Total: 27h4m  API: 1h14m
-
5h all [==--------]  14% reset: 2026-01-08 22:00
7d all [----------]   3% reset: 2026-01-09 20:00
7d Sonnet [=====-----]  52% reset: 2026-01-09 20:00
Opus 4.5 | Style: default | Cost: $27.38
-
Session ID: 1d732ecd-141b-4e10-b222-820b8cc2c164
```

Model names are colored: Haiku (silver), Sonnet (salmon/pink), Opus (gold).

With high utilization (colored in terminal):
```
cwd: /home/user/projects/my-app
[wt] main (+0,-0)⎇ main
Tokens  -> In: 10        Out: 3         Cached: 99.7k    Total: 13
Context -> Ctx: 99.7k    Ctx: 49.9%     Ctx(usable): 62.3%
Session -> Total: 5m     API: 2m
-
5h all [=========-]  85% reset: 2026-01-08 22:00
7d all [===-------]  35% reset: 2026-01-09 20:00
Haiku 3.5 | Style: default | Cost: $0.12
```

## Color Coding

| Utilization | Color  | Meaning |
|-------------|--------|---------|
| < 30%       | Gray   | Low usage |
| 30-49%      | Green  | Normal |
| 50-74%      | Yellow | Moderate |
| 75-89%      | Orange | High |
| >= 90%      | Red    | Critical |

## Displayed Limits

| Label | Description | When Shown |
|-------|-------------|------------|
| 5h all | 5-hour rolling window (all models) | Always |
| 7d all | 7-day rolling window (all models) | Always (if available) |
| 7d Opus | 7-day Opus-specific limit | Only if you have Opus usage |
| 7d Sonnet | 7-day Sonnet-specific limit | Only if utilization > 0 |
| Extra | Extra usage credits | Only if enabled AND used > $0 |

## Requirements

- `jq` - JSON processor (install: `sudo apt install jq`)
- `curl` - HTTP client
- `date` - GNU date (Linux/WSL) or BSD date (macOS)
- Valid Claude Code OAuth session (login via `claude` CLI)

## Installation

```bash
claude plugin marketplace add Marcel-Bich/marcel-bich-claude-marketplace
claude plugin install limit@marcel-bich-claude-marketplace
```

After installation, add the statusline configuration to `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/plugins/marketplaces/marcel-bich-claude-marketplace/plugins/limit/scripts/usage-statusline.sh"
  }
}
```

**Note:** Restart Claude Code after changing settings.json.

## Optional: Combining with ccstatusline

If you want additional customization beyond what limit provides, you can combine it with [ccstatusline](https://www.npmjs.com/package/ccstatusline).

**Important:** Since limit now includes CWD, Git, Context, Tokens, and Session info by default, you should disable duplicate features when using both:

```json
{
  "env": {
    "CLAUDE_MB_LIMIT_CWD": "false",
    "CLAUDE_MB_LIMIT_GIT": "false",
    "CLAUDE_MB_LIMIT_CTX": "false",
    "CLAUDE_MB_LIMIT_TOKENS": "false",
    "CLAUDE_MB_LIMIT_SESSION": "false"
  }
}
```

You have two setup options:

### Option A: Automatic Setup (Recommended)

Run the setup script that creates the wrapper and updates your settings:

**Online (via curl):**
```bash
curl -sL https://raw.githubusercontent.com/Marcel-Bich/marcel-bich-claude-marketplace/main/plugins/limit/scripts/setup-combined-statusline.sh | bash
```

**Local (if plugin already installed):**
```bash
~/.claude/plugins/marketplaces/marcel-bich-claude-marketplace/plugins/limit/scripts/setup-combined-statusline.sh
```

Then restart Claude Code.

### Option B: Manual Setup

**1. Create `~/.claude/statusline-mb-combined.sh`:**

```bash
#!/bin/bash
# Combined statusline: ccstatusline + limit plugin

# Get ccstatusline output (all lines)
CCSTATUS=$(npx -y ccstatusline@latest 2>/dev/null)

# Get limit plugin output
LIMIT=$(~/.claude/plugins/marketplaces/marcel-bich-claude-marketplace/plugins/limit/scripts/usage-statusline.sh 2>/dev/null)

# Combine with newline
if [[ -n "$CCSTATUS" ]] && [[ -n "$LIMIT" ]]; then
    echo -e "$CCSTATUS"
    echo -e "$LIMIT"
elif [[ -n "$LIMIT" ]]; then
    echo -e "$LIMIT"
elif [[ -n "$CCSTATUS" ]]; then
    echo -e "$CCSTATUS"
fi
```

**2. Make it executable:**

```bash
chmod +x ~/.claude/statusline-mb-combined.sh
```

**3. Update `~/.claude/settings.json`:**

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline-mb-combined.sh"
  }
}
```

## Local Device Tracking [experimental]

Track usage per device to see which machine contributes how much to your limit.

**Note:** This feature is experimental and may change in future versions.

### Enable Local Tracking

```bash
export CLAUDE_MB_LIMIT_LOCAL=true
```

Or in `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_MB_LIMIT_LOCAL": "true"
  }
}
```

### Local Tracking Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `CLAUDE_MB_LIMIT_LOCAL` | `false` | Enable local device tracking |
| `CLAUDE_MB_LIMIT_DEVICE_LABEL` | `$(hostname)` | Custom device label (e.g., "work-laptop") |

### How It Works

1. When enabled, the plugin tracks all API usage in `~/.claude/marcel-bich-claude-marketplace/limit/state.json`
2. Uses token-based calculation with dynamic calibration for accuracy
3. Reset-aware: automatically handles 5h/7d window resets (times rounded to nearest hour)
4. Local progress bars appear directly below their global counterparts with device hostname
5. Local percentage = your device's share of total tracked usage

### Example Output

```
5h all [====------] 14% reset: 2026-01-16 22:00
5h all [===-------] 10% reset: 2026-01-16 22:00 (work-laptop)
7d all [==--------]  8% reset: 2026-01-20 00:00
7d all [=---------]  3% reset: 2026-01-20 00:00 (work-laptop)
7d Opus [=====-----] 52% reset: 2026-01-20 00:00
```

Each local bar appears directly below its global counterpart with the device name in parentheses. The device name is either the hostname or the custom `CLAUDE_MB_LIMIT_DEVICE_LABEL`.

### Custom Device Label

To use a friendly name instead of hostname for internal tracking:

```bash
export CLAUDE_MB_LIMIT_DEVICE_LABEL="work-macbook"
```

This identifies your device in the usage log file. Useful when tracking multiple devices with the same Claude account - the label determines which entries belong to "this" device.

## Configuration

Configure via environment variables in `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_MB_LIMIT_SHOW_ERRORS": "false",
    "CLAUDE_MB_LIMIT_DEBUG": "false"
  },
  "statusLine": {
    "type": "command",
    "command": "~/.claude/plugins/marketplaces/marcel-bich-claude-marketplace/plugins/limit/scripts/usage-statusline.sh"
  }
}
```

### Options

| Variable | Default | Description |
|----------|---------|-------------|
| `CLAUDE_MB_LIMIT_5H` | `true` | Show 5-hour limit |
| `CLAUDE_MB_LIMIT_7D` | `true` | Show 7-day limit |
| `CLAUDE_MB_LIMIT_OPUS` | `true` | Show Opus limit (if available) |
| `CLAUDE_MB_LIMIT_SONNET` | `true` | Show Sonnet limit (if available) |
| `CLAUDE_MB_LIMIT_EXTRA` | `true` | Show extra credits (if used) |
| `CLAUDE_MB_LIMIT_MODEL` | `true` | Show model name (colored), Style and Cost |
| `CLAUDE_MB_LIMIT_CWD` | `true` | Show current working directory |
| `CLAUDE_MB_LIMIT_GIT` | `true` | Show git info (worktree, changes, branch) |
| `CLAUDE_MB_LIMIT_CTX` | `true` | Show context metrics (length, usable %, total %) |
| `CLAUDE_MB_LIMIT_TOKENS` | `true` | Show token metrics (In, Out, Cached, Total) |
| `CLAUDE_MB_LIMIT_SESSION` | `true` | Show session timing (Total duration, API duration) |
| `CLAUDE_MB_LIMIT_SESSION_ID` | `true` | Show session ID |
| `CLAUDE_MB_LIMIT_SEPARATORS` | `true` | Show separator lines (black dashes) |
| `CLAUDE_MB_LIMIT_LOCAL` | `false` | Enable local device tracking (opt-in) |
| `CLAUDE_MB_LIMIT_DEVICE_LABEL` | `$(hostname)` | Custom device label for local tracking |
| `CLAUDE_MB_LIMIT_COLORS` | `true` | Enable colored output |
| `CLAUDE_MB_LIMIT_PROGRESS` | `true` | Show progress bars |
| `CLAUDE_MB_LIMIT_RESET` | `true` | Show reset times |
| `CLAUDE_MB_LIMIT_SHOW_ERRORS` | `false` | Show "limit: error" on failures |
| `CLAUDE_MB_LIMIT_DEBUG` | `false` | Log to /tmp/claude-mb-limit-debug.log |
| `CLAUDE_MB_LIMIT_CACHE_AGE` | `120` | Cache duration in seconds (rate limiting) |
| `CLAUDE_MB_LIMIT_DEFAULT_COLOR` | `\033[90m` | Default color (ANSI escape sequence) |

### Example: Minimal Output

To show only the 5-hour percentage without colors or progress bars:

```json
{
  "env": {
    "CLAUDE_MB_LIMIT_7D": "false",
    "CLAUDE_MB_LIMIT_COLORS": "false",
    "CLAUDE_MB_LIMIT_PROGRESS": "false",
    "CLAUDE_MB_LIMIT_RESET": "false"
  }
}
```

Output: `5h all  14%`

## How It Works

1. Reads your OAuth token from `~/.claude/.credentials.json`
2. Checks if cached data exists and is fresh (default: 2 minutes)
3. If cache expired, fetches fresh usage data from Anthropic's OAuth API
4. Formats each limit with colored progress bar, percentage, and reset time
5. Updates automatically with each Claude response (statusline refresh)

### Rate Limiting

To avoid excessive API calls, responses are cached for 2 minutes by default. The cache is stored in `/tmp/claude-mb-limit-cache.json`. You can adjust the cache duration via `CLAUDE_MB_LIMIT_CACHE_AGE` (in seconds).

**Warning:** Do not set the cache duration lower than the default. Anthropic may rate-limit or block your account if you make too many API requests. The 2-minute default is a safe value.

## Troubleshooting

### Nothing displayed

- Verify you're logged in: `claude /login`
- Check if credentials exist: `ls ~/.claude/.credentials.json`
- Test manually: Run the script directly in your terminal
- Enable error display: `CLAUDE_MB_LIMIT_SHOW_ERRORS=true ./path/to/script.sh`

### Debug mode

To see the raw API response:
```bash
CLAUDE_MB_LIMIT_DEBUG=true ~/.claude/plugins/marketplaces/marcel-bich-claude-marketplace/plugins/limit/scripts/usage-statusline.sh
```

### Test progress bar colors

To visually test the color transitions without real API data, run the debug script:
```bash
~/.claude/plugins/marketplaces/marcel-bich-claude-marketplace/plugins/limit/scripts/debug-progress.sh
```

This simulates progress from 0% to 100% (5% per second) so you can verify all color thresholds are displayed correctly in your terminal.

### "OAuth token missing user:profile scope"

Some accounts may see this error. Workaround:
1. Run `claude /login` to re-authenticate
2. If issue persists, see: https://github.com/anthropics/claude-code/issues/15243

### Colors not showing

- Ensure your terminal supports ANSI color codes
- Some terminals may need specific configuration for 256-color support (orange)

### macOS date parsing issues

The script supports both GNU date (Linux) and BSD date (macOS). If you encounter issues on macOS, ensure you have a recent version of the system tools.

## Security

This plugin reads your OAuth token from the local credentials file to authenticate API requests. The token is:

- Only used locally to fetch your own usage data
- Never transmitted anywhere except to Anthropic's official API
- Never displayed in the statusline output

**Important:** Do not let Claude Code read or execute this script during a session, as the script output could end up in the conversation context. The statusline runs in a separate process that does not feed back into Claude's context.

## Known Limitations

1. **Unofficial API** - The `/api/oauth/usage` endpoint is not officially documented and may change
2. **Token Expiry** - If your OAuth token expires, you'll need to re-login with `claude /login`
3. **Rate Limits** - The script is called on each statusline refresh; Anthropic may rate-limit excessive calls

## Updating

1. Run `/plugin` in Claude Code
2. Go to **Marketplaces** tab and select "Update marketplace"
3. Go to **Installed** tab and update the limit plugin
4. Restart Claude Code

## Disclaimer

This software is provided "as is", without warranty of any kind. Use at your own risk.

- The author is **not responsible** for any issues arising from use of this plugin
- The API endpoint used is not officially documented and may change without notice
- **You are solely responsible** for ensuring this plugin works with your setup
- No support or maintenance is guaranteed

## License

MIT - See [LICENSE](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/plugins/limit/LICENSE) for full terms.

---

**See also:** [Signal](./Claude-Code-Signal-Plugin) | [Dogma](./Claude-Code-Dogma-Plugin) | [All Plugins](./Home)

---

<details>
<summary>Keywords / Tags</summary>

Claude Code, Claude Code Plugin, Claude Code Extension, Claude Code Usage, Claude Code Limit, Claude Code Rate Limit, Claude Code API Usage, Claude Code Statusline, Claude Code Status Bar, Claude Code Progress Bar, Claude Code Utilization, Claude Code Quota, Claude Code Credits, Claude Code Tokens, Claude Code Cost, Claude Code Billing, Claude Code Subscription, Claude Code Max, Claude Code Pro, Claude Code 5h Limit, Claude Code 7d Limit, Claude Code Opus Limit, Claude Code Sonnet Limit, Claude Code Reset Time, Anthropic CLI, Anthropic Plugin, Anthropic Extension, Anthropic Claude, Anthropic AI, Anthropic API, Anthropic OAuth, Anthropic Usage, Anthropic Billing, Anthropic Limits, Anthropic Rate Limit, AI Agent Usage, AI Agent Limits, AI Agent Quota, AI Agent Cost, AI Code Assistant, AI Coding, AI Programming, AI Development, API Usage Tracking, API Rate Limit, API Quota, API Credits, Usage Display, Usage Monitor, Usage Tracker, Live Usage, Real-time Usage, Statusline, Status Bar, Progress Bar, Terminal Statusline, CLI Statusline, Colored Progress Bar, ANSI Colors, WSL, WSL2, Windows Subsystem Linux, Windows 10, Windows 11, Linux, macOS, Ubuntu, Debian, Cross Platform, ccstatusline, OAuth Token, Credentials, API Key, Cache, Rate Limiting, jq, curl, bash, Shell Script, Marcel Bich, marcel-bich-claude-marketplace, limit plugin, usage plugin, rate limit plugin

</details>
