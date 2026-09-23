# Claude Code Limit Plugin - Live API Usage Display

Live API usage in Claude Code statusline - colored progress bars, Git info, tokens, session metrics, device tracking, and more.

**Use case:** You want to see your actual API usage limits (the same data shown by `/usage`) directly in the statusline, updating with each Claude response.

Unlike tools that estimate usage from local logs, this plugin fetches the real utilization data from Anthropic's API.

## Features

- **Real API Data** - Shows actual utilization from Anthropic's OAuth API (same as `/usage`)
- **Colored Progress Bars** - Visual indicators with signal colors based on utilization
- **Multiple Limits** - 5-hour, 7-day, Sonnet, and Extra Credits
- **Reset Times** - Shows exact reset date and time for each limit
- **Highscore Tracking** - Track your highest token usage per plan (enabled by default)
- **LimitAt Achievement** - Discover real plan limits when hitting >95% API usage
- **CWD Display** - Current working directory
- **Git Info** - Worktree, changes (+X,-Y) with colors (green/red), and branch, prefixed with `git: <parent>/<repo>` showing the resolved target repo (follows the agent into whatever repo it last worked in, even from a non-git hub directory)
- **Context Metrics** - Used tokens, tokens left, context max, context left %
- **Token Metrics** - Input, Output, Cached, User Tokens
- **Session Info** - Session duration, API duration, session cost
- **Smart Display** - Only shows limits that are available/relevant
- **Cross-Platform** - Works on Linux, macOS, and WSL2
- **Provider Support** - Native Anthropic API plus z.ai / GLM Coding Plan (auto-detected via `ANTHROPIC_BASE_URL`)

## Commands

| Command | Description |
|---------|-------------|
| `/limit:highscore` | Display all highscores and LimitAt achievements |

## Output Example

```
cwd: /home/user/projects/my-app
git: projects/my-app
[wt] main (+15,-3)⎇ feature-branch
Tokens  -> Input: 8         Output: 308       Cached: 105.8k   User Tokens: 316
Context -> UsedT: 966.2k   TkLeft: 48.3%     CtxMax: 60.4%     ContextLeft: 80.0%
Session -> Sessn: 27h4m    APIuse: 1h14m    SnCost: $2.50
-
5h all [==--------]  14% reset: 2026-01-08 22:00
7d all [----------]   3% reset: 2026-01-09 20:00
7d Sonnet [=====-----]  52% reset: 2026-01-09 20:00
Opus 4.5 | High | default | LifetimeTotal: 15.2M $27.38 | Device: my-desktop
-
Session ID: 1d732ecd-141b-4e10-b222-820b8cc2c164    Profile: .claude
Caption: Implement session caption in statusline
```

Model names are colored: Haiku (silver), Sonnet (salmon/pink), Opus (gold).

The model line reads `<Model> | <Effort> | <style> | LifetimeTotal: ... | Device: ...`. The effort
level (Low/Medium/High/XHigh/Max) is the live session value from the statusline stdin
`effort.level`, so it follows `/effort` changes immediately. The segment is omitted when the
model does not support reasoning effort. Ultracode is reported by Claude Code as `xhigh` and
therefore shows as `XHigh`.

With high utilization (colored in terminal):
```
cwd: /home/user/projects/my-app
git: projects/my-app
[wt] main (+0,-0)⎇ main
Tokens  -> Input: 10        Output: 3         Cached: 99.7k    User Tokens: 13
Context -> UsedT: 99.7k    TkLeft: 49.9%     CtxMax: 62.3%     ContextLeft: 80.0%
Session -> Sessn: 5m    APIuse: 2m    SnCost: $0.12
-
5h all [=========-]  85% reset: 2026-01-08 22:00
7d all [===-------]  35% reset: 2026-01-09 20:00
Sonnet 4 | Medium | default | LifetimeTotal: 200.5k $0.12 | Device: my-desktop
```

The `git:` line shows the resolved target repo as `<parent>/<repo>` (the last two path
segments), and all git info below it (worktree, changes, branch) is read from that repo,
not necessarily the cwd. The target is resolved in this order:

1. **Work repo** - the repo the MAIN agent last worked in, captured live from its
   Edit/Write and Bash `cd` / `git -C` calls by a PostToolUse hook. The line therefore
   follows the agent into whatever repo it touches, even from a non-git hub directory.
   Tracking is per-session (parallel sessions never collide) and subagents are excluded,
   so only the main agent's own work moves the line. A SessionEnd hook cleans up the
   per-session state file.
2. **cwd discovery** - the repo found by walking up from the current working directory.
3. **credo session-pin** - the repo pinned for the credo project layer (a soft
   dependency; used as a fallback when the cwd is a hub with no git repo).

Sources 1 and 3 are soft dependencies - without them, only cwd-based discovery is used.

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
| 7d Sonnet | 7-day Sonnet-specific limit | Only if utilization > 0 |
| Extra | Extra usage credits | Only if enabled AND used > $0 |
| 7d Opus | 7-day Opus-specific limit | Future-ready: appears once Anthropic includes Opus utilization in API response |

## Requirements

- `jq` - JSON processor (install: `sudo apt install jq`)
- `curl` - HTTP client
- `date` - GNU date (Linux/WSL) or BSD date (macOS)
- Valid Claude Code OAuth session (login via `claude` CLI)

## Provider Support

The plugin auto-detects the provider via `ANTHROPIC_BASE_URL`:

- **Native Anthropic API** (empty or `api.anthropic.com`): full feature set, OAuth usage endpoint, lifetime token/cost accounting.
- **z.ai / GLM Coding Plan** (`https://api.z.ai/api/anthropic`): shows the GLM quota (5h / weekly tokens + monthly MCP) in the same bar/color style, plus context, git, session info and agent context injection. Anthropic-only parts (OAuth usage, lifetime accounting) are skipped.
- **Other custom base URLs**: rendered without provider limits (no quota endpoint known); everything else still works.

When a profile's `projects/` directory is shared with a non-Anthropic profile (e.g. via symlink), only native `claude-*` models are counted in the token accounting - foreign models like GLM are never counted as Anthropic usage.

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
    "command": "~/.claude/plugins/marketplaces/marcel-bich-claude-marketplace/plugins/limit/scripts/usage-statusline.sh",
    "refreshInterval": 20
  }
}
```

`refreshInterval` (seconds) makes Claude Code re-render the statusline on a timer, not only
on assistant messages. It MUST be larger than how long the statusline takes to render:
Claude Code cancels an in-flight render when the next tick fires, so a value below the
render time makes the statusline never appear. The default is 20 because the
ccstatusline-combined setup shells out to `npx` and can take several seconds; a plain, fast
statusline can go lower. Without it the statusline freezes while the main session is idle -
for example during a long-running subagent - so the remaining budget you see can be minutes
stale. With it the usage stays live even while a subagent works. It does not increase API
calls: the statusline is token-free and reads a cache, and the token-owning refresh keeps
its own throttle (a floor plus a jittered 90-150s cadence, guarded by a lock).

If you configured the statusline before `refreshInterval` existed AND the limit plugin is
enabled, a SessionStart hook detects the missing field and adds it deterministically (with a
backup; a restart activates it). Opt out or set the value with
`CLAUDE_MB_LIMIT_AUTO_REFRESH_INTERVAL` (`0` disables, a positive integer sets the seconds).
Plugin hooks do not run when the plugin is disabled, so a statusline-only setup (plugin
installed but disabled) is NOT auto-healed - add `refreshInterval` manually as shown above.

**What updates live, and what counts subagents.** On each render the script recomputes its
self-sourced values: the 5h / 7d / weekly bars (account-wide API usage, so subagent
consumption IS included), session timing, git, and the JSONL-based lifetime token/cost
totals (main + subagents). These stay current on every tick, even while a subagent runs.
The values Claude Code passes on stdin behave differently: the session cost
(`total_cost_usd`) is session-wide and so does include subagent API calls, whereas the
context-window tokens and percentage reflect only the main conversation's most recent API
response - subagents have their own separate context windows and are not summed into it.
Measured behavior: the session cost updates live on each render while a subagent runs - it
does not wait for the subagent to return (the main context stays frozen meanwhile, since it
reflects only the main conversation). So the session cost, the account-wide 5h / 7d bars, and
the lifetime totals all track subagent consumption live; only the context-window
tokens/percentage stay main-only.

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
| `CLAUDE_MB_LIMIT_SONNET` | `true` | Show Sonnet limit (if available) |
| `CLAUDE_MB_LIMIT_EXTRA` | `true` | Show extra credits (if used) |
| `CLAUDE_MB_LIMIT_MODEL` | `true` | Show model name (colored), Style, LifetimeTotal, and Device |
| `CLAUDE_MB_LIMIT_CWD` | `true` | Show current working directory |
| `CLAUDE_MB_LIMIT_GIT` | `true` | Show git info (worktree, changes, branch) |
| `CLAUDE_MB_LIMIT_CTX` | `true` | Show context metrics (UsedT, TkLeft, CtxMax, ContextLeft) |
| `CLAUDE_MB_LIMIT_TOKENS` | `true` | Show token metrics (Input, Output, Cached, User Tokens) |
| `CLAUDE_MB_LIMIT_SESSION` | `true` | Show session timing (Sessn, APIuse, SnCost) |
| `CLAUDE_MB_LIMIT_SESSION_ID` | `true` | Show session ID |
| `CLAUDE_MB_LIMIT_CAPTION` | `true` | Show session caption (from /rename, summary, or first prompt) |
| `CLAUDE_MB_LIMIT_PROFILE` | `true` | Show active profile name (e.g., `.claude-work`) |
| `CLAUDE_MB_LIMIT_SEPARATORS` | `true` | Show separator lines (black dashes) |
| `CLAUDE_MB_LIMIT_COLORS` | `true` | Enable colored output |
| `CLAUDE_MB_LIMIT_PROGRESS` | `true` | Show progress bars |
| `CLAUDE_MB_LIMIT_RESET` | `true` | Show reset times |
| `CLAUDE_MB_LIMIT_SHOW_ERRORS` | `false` | Show "limit: error" on failures |
| `CLAUDE_MB_LIMIT_DEBUG` | `false` | Log to /tmp/claude-mb-limit-debug_${PROFILE_NAME}.log |
| `CLAUDE_MB_LIMIT_AUTO_REFRESH_INTERVAL` | `20` | Statusline `refreshInterval` (seconds) the SessionStart hook adds when the field is missing; `0` disables the auto-heal, a positive integer sets the seconds |
| `CLAUDE_MB_LIMIT_REFRESH_CADENCE` | `150` | Base seconds between usage-API refreshes; plus 0-60s jitter -> 150-210s (avg ~180). This is the knob for usage-endpoint rate limits |
| `CLAUDE_MB_LIMIT_CACHE_AGE` | `120` | Max age (seconds) of the local JSONL token-accounting scan cache. No API calls - unrelated to rate limits |
| `CLAUDE_MB_LIMIT_DEFAULT_COLOR` | `\033[90m` | Default color (ANSI escape sequence) |
| `CLAUDE_MB_LIMIT_LOCAL` | `true` | Enable highscore tracking (device-local usage) |
| `CLAUDE_MB_LIMIT_DEVICE_LABEL` | hostname | Custom device label for highscore display |
| `CLAUDE_CONFIG_DIR` | `~/.claude` | Base directory for Claude config (multi-account support) |
| `CLAUDE_MB_LIMIT_OPUS` | `true` | Show Opus limit (future-ready: appears once Anthropic includes Opus utilization in API response) |
| `CLAUDE_MB_LIMIT_HISTORY_ENABLED` | `true` | Enable history tracking for average display |
| `CLAUDE_MB_LIMIT_HISTORY_INTERVAL` | `600` | Minimum seconds between history writes (10 min) |
| `CLAUDE_MB_LIMIT_HISTORY_DAYS` | `28` | History retention in days |
| `CLAUDE_MB_LIMIT_PROGRESSBAR_MODE` | `auto-compact` | Progress bar mode. `auto-compact`: 100% = the auto-compact trigger point (a tacho); `full`: 100% = the full context window |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | (unset) | Exact auto-compact trigger point in tokens. Highest precedence; capped at the window size. No tilde |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | (unset) | Exact auto-compact trigger as a percentage (1-100) of the full window. No tilde |
| `CLAUDE_MB_LIMIT_AUTOCOMPACT_FALLBACK_PCT` | `83` | Conservative fallback percentage used only when the real trigger is unknown. Shown with a leading `~` (estimated) |
| `CLAUDE_MB_LIMIT_CTX_CACHE` | `true` | Statusline writes a per-session cache `/tmp/claude-mb-context-cache_${session_id}.json` (window size, limits, cost) |
| `CLAUDE_MB_LIMIT_INJECT` | `true` | Inject hook feeds a short status line into the agent's context (UserPromptSubmit + PostToolUse) |
| `CLAUDE_MB_LIMIT_COMPACT_SKILL` | (unset) | The skill the agent should run when a threshold is reached, e.g. `/my-skill`. Empty = status only, no skill named |
| `CLAUDE_MB_LIMIT_INJECT_INTERVAL` | `120` | Minimum seconds between routine status injects (throttle) |
| `CLAUDE_MB_LIMIT_INJECT_DELTA` | `1` | Minimum change (pct points) in ctx/5h/weekly to re-inject a routine status (delta-guard) |
| `CLAUDE_MB_LIMIT_INJECT_THRESHOLDS` | `80,92` | Comma-separated %% of the way to auto-compact at which the skill hint fires (any count, e.g. `33,66,92`) |
| `CLAUDE_MB_LIMIT_INJECT_MAX_AGE` | `300` | Ignore the cache (inject nothing) if older than this many seconds - avoids reporting stale numbers |

### Multi-Account Support

If you use multiple Claude accounts (e.g., personal and work), you can run separate profiles by setting `CLAUDE_CONFIG_DIR`:

```bash
# Work account
export CLAUDE_CONFIG_DIR=~/.claude-work
claude

# Personal account (default)
claude
```

Each profile gets its own:
- Credentials (`$CLAUDE_CONFIG_DIR/.credentials.json`)
- Highscore state (`$CLAUDE_CONFIG_DIR/marcel-bich-claude-marketplace/limit/`)
- History data

This is useful when you want separate usage tracking per account.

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

## Agent Context Injection

The agent (Claude) cannot read the statusline - it runs as a separate process and
never sees the rendered line. This feature gives the running agent its own resource
usage so it can act on it (for example run a securing or compacting skill before an
auto-compact loses progress), even during long autonomous runs where no user prompts
arrive.

How it works:

- The **statusline** writes a small per-session cache `/tmp/claude-mb-context-cache_${session_id}.json`
  with the values Claude Code hands only to the statusline: the context fill percentage
  and window size (`context_window_size` is canonical - it reflects model switches AND
  the 1M beta mid-session automatically, no lookup table to maintain), plus the 5h /
  weekly limits and session cost. One file per session, so parallel sessions never
  overwrite each other.
- The **inject hook** (`scripts/inject-status.sh`, on `UserPromptSubmit` + `PostToolUse`)
  reads that cache and injects a short status line through `additionalContext` - visible
  to the agent, without flooding the user chat. It stays silent if the cache is missing
  or stale (`CLAUDE_MB_LIMIT_INJECT_MAX_AGE`), so it never reports outdated numbers.
- It is **throttled** (`CLAUDE_MB_LIMIT_INJECT_INTERVAL`) and **delta-guarded**
  (`CLAUDE_MB_LIMIT_INJECT_DELTA`): a routine status re-injects only when at least that many
  percentage points changed in ctx/5h/weekly, so quiet phases inject nothing. Each threshold in
  `CLAUDE_MB_LIMIT_INJECT_THRESHOLDS` fires once and adds an action hint to run the
  skill from `CLAUDE_MB_LIMIT_COMPACT_SKILL`. Thresholds reset after a compact drops the fill.

You decide what runs at the thresholds. This plugin ships no skill of its own: set
`CLAUDE_MB_LIMIT_COMPACT_SKILL` to whatever skill should auto-run (any skill, e.g.
`/my-skill`). If it is unset, the agent only gets a "secure progress" hint without a
skill name. Set the trigger points with `CLAUDE_MB_LIMIT_INJECT_THRESHOLDS`
(comma-separated, any number of values, e.g. `80,92` or `33,66,92`).

Since limit v2.32.0 the context percentage is a tacho: the fill relative to the
auto-compact trigger point, not the full window. So the threshold values are percent
of the way to auto-compact. A leading `~` on the percentage means the trigger point is
an estimate (the conservative fallback) rather than a value read from a setting or env
override. The trigger point is resolved in this precedence: `CLAUDE_CODE_AUTO_COMPACT_WINDOW`
(exact tokens) -> the `autoCompactWindow` setting -> `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`
(exact percent of the full window) -> the `CLAUDE_MB_LIMIT_AUTOCOMPACT_FALLBACK_PCT`
fallback (default 83, shown with `~`).

Example injected line (with `CLAUDE_MB_LIMIT_COMPACT_SKILL=/my-skill`):

```
[limit] Context ~85% (170k/200k) | 5h 64% | Weekly 31% | $4.20
ACTION: Context at >= 80% of the way to auto-compact - run /my-skill now to secure progress before it triggers.
```

## Highscore Tracking

Highscore tracking is enabled by default. Disable with `CLAUDE_MB_LIMIT_LOCAL=false` if you don't want device-local tracking.

### The Concept

Instead of complex calibration algorithms, we track the **highest token usage ever measured** on this device:

- **Highscores can only increase, never decrease** - Your record only gets broken by higher usage
- **Converges to real limit over time** - The more you work, the closer your highscore gets to the real API limit
- **Separate highscores per plan** - Switching between max20, max5, and pro uses the correct highscore
- **5h and 7d are independent records** - Each time window has its own highscore

### Why Highscores?

When you share a Claude account across multiple devices, the API shows your **total** usage across all devices. But you cannot know how much of that usage came from YOUR device.

Highscore tracking solves this elegantly:
- We measure tokens consumed on THIS device
- We compare against your personal best (highscore)
- Over time, your highscore converges toward the real limit
- No complex multi-device calibration needed

### Output with Highscore Enabled

```
5h all [==--------]  14% reset: 2026-01-08 22:00 [LimitAt:15.2M]
5h all [=====-----] ~50% reset: 2026-01-08 22:00 [Highest:7.5M/15.2M] (my-desktop)
7d all [----------]   3% reset: 2026-01-09 20:00
7d all [=---------]  ~8% reset: 2026-01-09 20:00 [Highest:4.2M/52.3M] (my-desktop)
```

- **Line 1:** API/User-wide usage (all devices)
- **Line 2:** Local/Device usage showing `~` prefix (estimated from highscore), your `[Highest:current/record]`, and device name

### LimitAt Achievement (Easter-Egg)

When you break your highscore while at **>95% API utilization**, you have effectively discovered the **real limit** of your plan!

```
5h all [==========]  98% reset: 2026-01-08 22:00 [LimitAt:15.2M]
```

`[LimitAt:X.XM]` shows the discovered real limit. This is displayed only when:
1. You set a new highscore AND
2. Your API utilization is >= 95% at that moment

Think of it as an achievement: "Find the real limit of your plan!"

### State File Format

Highscore data is stored in `~/.claude/marcel-bich-claude-marketplace/limit/limit-highscore-state_${PROFILE_NAME}.json`:

```json
{
  "plan": "max20",
  "highscores": {
    "max20": {"5h": 5200000, "7d": 52300000},
    "max5": {"5h": 2100000, "7d": 18700000},
    "pro": {"5h": 480000, "7d": 3200000},
    "unknown": {"5h": 1000000, "7d": 10000000}
  },
  "limits_at": {
    "max20": {"5h": 15200000, "7d": null},
    "max5": {"5h": null, "7d": null},
    "pro": {"5h": null, "7d": null},
    "unknown": {"5h": null, "7d": null}
  },
  "window_tokens_5h": 2300000,
  "window_tokens_7d": 8700000,
  "last_5h_reset": "2026-01-18T04:00:00Z",
  "last_7d_reset": "2026-01-15T04:00:00Z"
}
```

**Fields explained:**
- `plan` - Current detected plan (from credentials.json)
- `highscores` - Highest recorded usage per plan, per window
- `limits_at` - Discovered real limits (only filled when achievement triggered)
- `window_tokens_*` - Current accumulator for the active window
- `last_*_reset` - Last known reset time (to detect window resets)

### Plan Detection

The plugin automatically detects your plan from `~/.claude/.credentials.json`:

| Plan | Detection (from rateLimitTier) |
|------|--------------------------------|
| max20 | Contains "20x" |
| max5 | Contains "5x" |
| pro | Contains "pro" |
| unknown | Fallback if nothing matches |

Example credential entry:
```json
{
  "claudeAiOauth": {
    "subscriptionType": "max",
    "rateLimitTier": "default_claude_max_20x"
  }
}
```

### Default Highscore Values

Conservative starting values (will be exceeded quickly with normal usage):

| Plan | 5h Default | 7d Default |
|------|-----------|-----------|
| max20 | 1.0M | 10.0M |
| max5 | 500K | 5.0M |
| pro | 200K | 2.0M |
| unknown | 1.0M | 10.0M |

### Environment Variables for Highscore

| Variable | Default | Description |
|----------|---------|-------------|
| `CLAUDE_MB_LIMIT_LOCAL` | `true` | Enable highscore tracking |
| `CLAUDE_MB_LIMIT_DEVICE_LABEL` | hostname | Custom label shown in statusline |

### /limit:highscore Command

Run `/limit:highscore` to see all your highscores and achievements:

```
## Highscore Status

**Aktueller Plan:** max20

### Highscores (alle Plaene)

| Plan | 5h Highest | 7d Highest |
|------|-----------|-----------|
| max20 | 5.2M | 52.3M |
| max5 | 2.1M | 18.7M |
| pro | 480K | 3.2M |

### LimitAt Achievements

| Plan | 5h LimitAt | 7d LimitAt |
|------|-----------|-----------|
| max20 | 15.2M | - |

### Aktuelles Window

- 5h: 2.3M tokens
- 7d: 8.7M tokens
- Device: my-desktop
```

### FAQ

**Q: What happens when the 5h/7d window resets?**
A: Window tokens reset to 0. Your highscore remains unchanged.

**Q: What happens when I downgrade my plan (e.g., max20 to pro)?**
A: The plugin automatically detects the new plan and uses the corresponding highscore. Each plan has its own separate records.

**Q: Can I reset my highscores?**
A: Delete `~/.claude/marcel-bich-claude-marketplace/limit/limit-highscore-state_${PROFILE_NAME}.json` to start fresh.

**Q: Why is LimitAt not showing?**
A: LimitAt only appears when you break your highscore at >95% API utilization. Most users never hit this - it is an achievement, not a regular feature.

## Average Display

The plugin shows rolling averages for each limit line (enabled by default).

### Output

```
5h all [==--------]  14% reset: 2026-01-08 22:00 [Average:12%/15%]
7d all [----------]   3% reset: 2026-01-09 20:00 [Average:5%/8%]
```

The format is `[Average:LOCAL%/API%]`:
- **LOCAL%** - Average utilization from this device (24h window for 5h, 7d window for 7d)
- **API%** - Average utilization from the API (all devices)

### Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `CLAUDE_MB_LIMIT_AVERAGE` | `true` | Show average display |

History data is stored in `~/.claude/marcel-bich-claude-marketplace/limit/limit-history_${PROFILE_NAME}.jsonl`.

## LifetimeTotal Tracking

The model line shows `LifetimeTotal: X.XM $XX.XX` - your accumulated token usage and cost across all sessions on this device.

### How It Works

- Scans JSONL conversation logs in `~/.claude/projects/`
- Uses byte-offset tracking for efficient incremental scanning (only reads new data)
- Per-model pricing: Haiku, Sonnet, and Opus tokens are priced separately
- Accumulated totals persist in state files between sessions

### State Files

State is stored in `~/.claude/marcel-bich-claude-marketplace/limit/`:
- `limit-main-agent-state_${PROFILE_NAME}.json` - Main agent tokens
- `limit-subagent-state_${PROFILE_NAME}.json` - Subagent tokens

**Note:** If state files are deleted, totals reset. Only currently existing JSONL files can be rescanned - tokens from deleted logs are lost.

## How It Works

1. Reads your OAuth token from `~/.claude/.credentials.json`
2. Checks if cached data exists and is fresh (default: 2 minutes)
3. If cache expired, fetches fresh usage data from Anthropic's OAuth API
4. Formats each limit with colored progress bar, percentage, and reset time
5. Updates automatically with each Claude response (statusline refresh)

### Rate Limiting

To avoid excessive API calls, the usage endpoint is only re-fetched on a jittered cadence (default 150-210s, avg ~180), with a 60s hard floor and error backoff. The cache is stored in `/tmp/claude-mb-limit-cache_${PROFILE_NAME}.json`. If you hit usage-endpoint rate limits, raise the cadence via `CLAUDE_MB_LIMIT_REFRESH_CADENCE` (base seconds, default 150). Note: `CLAUDE_MB_LIMIT_CACHE_AGE` is a different setting - it only bounds the local JSONL token-accounting scan and makes no API calls, so it has no effect on rate limits.

**Warning:** Do not lower `CLAUDE_MB_LIMIT_REFRESH_CADENCE` below the default. Anthropic may rate-limit or block your account if you make too many usage-endpoint requests. The default is a safe value - raise it, do not lower it.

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
