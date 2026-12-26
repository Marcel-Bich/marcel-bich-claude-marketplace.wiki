# Claude Code Credo Plugin - The Mentor Framework

The mentor framework for Claude Code: a self-contained process layer that governs how a whole session runs - per-session modes, a work-item lifecycle with a hard Definition of Done, budget-aware autonomy, visual verification, and safety rules that travel into every subagent. It is the recommended default; get-shit-done is optional as an alternative task backend.

## Overview

Credo (Latin: "I believe") is the mentor - it governs how a whole session runs, and the other tools slot in around it. It turns a loose set of good habits into an enforced, project-local workflow. Instead of relying on tribal knowledge that drifts between sessions, credo puts the process on disk: the working mode of a session, the status of every task, the requirements you approved, and the safety rules that must survive delegation.

It is opinionated by design and stands alone. No dependency on foreign skills - every rule lives inside the plugin. Only three touchpoints are external and all are documented honestly below: the `limit` plugin (recommended prerequisite for a few features), `tmux` (strongly recommended, needed by the self-compact and self-reload commands) and `ntfy` (optional push notifications).

Design principles:

- **Self-contained** - every rule lives inside credo; there is no dependency on foreign skills.
- **Folder is the truth** - an item's status is the folder its file lives in, not a field that can drift.
- **Proof over claims** - done means audited, and for a UI change visually verified in a real browser, not "the test passed".
- **Rules travel** - safety and quality rules are re-injected into every subagent so delegation cannot dilute them.
- **State survives compaction** - requirements, handoffs, and items live on disk under `.credo/`, not only in conversation.

## Installation

```bash
claude plugin install credo@marcel-bich-claude-marketplace
```

Or within a Claude session:
```
/plugin install credo@marcel-bich-claude-marketplace
```

**Note:** Restart Claude after installation for the plugin to take effect.

After installing, run `/credo:setup` to initialize a project and, optionally, pre-fill config.

**Strongly recommended:** Start Claude Code inside tmux. `/credo:self-compact` and `/credo:self-reload` only work there, and `/credo:self-restart` only waits for an idle pane there. `/credo:setup` detects tmux and helps install it - see [tmux (strongly recommended)](#tmux-strongly-recommended).

## Commands

| Command | Description |
|---------|-------------|
| `/credo:psalm` | Interactive guide to available topics and workflows |
| `/credo:setup` | Interactive setup wizard: install plugins, sync instructions, init project, choose a model preset, detect tmux and help install it (strongly recommended) |
| `/credo:migrate` | Migrate an existing repo into the `.credo/` structure (one-time onboarding) |
| `/credo:project` | Pin which repo credo targets (hub-aware), or show the resolved target |
| `/credo:session-init` | Load the main-agent delegation-first workflow instructions |
| `/credo:session-active` | Set the session mode to active |
| `/credo:session-passive` | Set the session mode to passive |
| `/credo:session-autonomous` | Set the session mode to autonomous |
| `/credo:role-task` | Set this session's default role to task/build (owns implementing GO items incl. commits/push per dogma) |
| `/credo:role-plan` | Set this session's default role to plan/clarify (owns clarifying 1_clarify items, no commits/push) |
| `/credo:role-clear` | Clear this session's default role (back to no role; the agent does everything) |
| `/credo:sandbox-promote` | Promote an accepted sandbox artifact from `.credo/sandbox-tmp/` to `.credo/sandbox/` |
| `/credo:explain` | Explain something in depth (what/why/example/consequences); optional level `full` (default), `medium` or `short` |
| `/credo:optimize` | Run the opt-in optimisation audit for this repo (read-only scan, findings offered one by one) |
| `/credo:disable` | Disable credo for this directory (silence onboarding and the [credo] line here, reversible) |
| `/credo:enable` | Enable credo for this directory (opt in; overrides a previous decline) |
| `/credo:self-restart` | Restart this session and resume exactly the same session in the same profile (e.g. to load plugin updates); `check` (dry run), `run --auto` (any mode, no question: autonomous announced 5 min ahead, interactive announced in chat with a 20 s cancel window) / `run --user-confirmed` (the user asked for it) `[--update]`, always with `--no-background-work` after checking that no own background subagent or shell still runs, `cancel`, `status` |
| `/credo:self-reload` | After a plugin update, the cheap first try: type `/reload-plugins` and `/reload-skills` into this session's own tmux pane once it is idle, then `.` to wake it (60 s fallback re-send); the woken turn checks whether the reload was enough, else `/credo:self-restart --update` (cc-up); `check`, `run --auto [--update]` (any mode, no question; `--user-confirmed` does the same), `cancel`, `status`; no background work of any kind blocks it |
| `/credo:call` | Start, end, mute or unmute a Claude Code voice call (`/voice call`, `hangup`, `mute`, `unmute`) by typing the slash command into a session's own tmux pane under the shared typing lock; `[hangup|mute|unmute|status] [session]`; only on the owner's order (dictated "start a call" / "hang up", the command, or a peer relaying the owner's order), never on an agent's own initiative |
| `/credo:self-compact` | After a green compact-plus report, type the real `/compact` into this session's own tmux pane once it is idle with an empty input field; `check` (dry run), `run --auto` (autonomous only) / `run --user-confirmed` (after an Ask yes), `cancel`, `status`; no background work of any kind blocks it (subagents, shells, scripts, monitors survive `/compact`); afterwards the session wakes itself with `.` |
| `/credo:session-move` | Move sessions (caption or id) from one profile (`CLAUDE_CONFIG_DIR`) to another: dry-run `plan` (detects shared symlinks vs separate profiles per artifact), `copy` + `verify`, the user tests the resume in the target, then `cleanup-script --user-confirmed` writes a literal-path script the user runs; class C (only on the user's explicit invocation, from a new session; refuses live and current sessions; the agent never deletes) |
| `/credo:peer-lan` | Start, stop, or check the LAN peer relay (cross-machine peer messaging, no cloud); also guided setup, network binding, pairing status and the local trusted-peers list (`trust list` / `add` / `remove`) |
| `/credo:peer-remote` | Connect a cloud agent (e.g. a ChatGPT agent) to your Claude Code sessions as a peer: MCP server behind Tailscale Funnel with OAuth pairing and mTLS; `setup`, `start`, `stop`, `status`, `revoke`, `info`, `sign-setup`, `sign-rotate`, `agent-setup`, `agent`, `wake`, `receipts`, `import-state`, `mailbox-setup`, `mailbox-link` - see [Credo Remote Agent Bridge](./Credo-Remote-Bridge) |

Skills and hooks are auto-discovered by Claude Code from the `skills/` and `hooks/` directories, so only the commands are declared in the manifest.

## Session Modes

Every session runs in exactly one of three modes. The mode is per session, stored on disk keyed by the session id (under `~/.claude/credo/session-modes/`, overridable via `CREDO_SESSION_MODES_DIR`), so it survives compaction, new sessions, and subagents. A `UserPromptSubmit` hook re-injects a one-line reminder of the active mode on every prompt and names the matching skill to load, so the mode can never be silently forgotten. The hook is failure-safe: any problem means exit 0 with no output, never a blocked prompt.

A second `UserPromptSubmit` hook (`credo-datetime-inject.sh`) injects the current local date and time on every prompt, independent of the mode and with no dependency on the limit plugin, so the agent is date/time-aware and can sense a large gap since the last prompt. The same hook also refreshes the clock on `PostToolUse` (throttled and delta-guarded), so during long autonomous runs the time stays fresh instead of freezing at the last prompt. On that basis the session skills add three mode-awareness behaviors: when no mode is set the agent proposes a fitting presence mode via the Ask tool (never silently, and autonomous is never proposed or set automatically; when the mode is not even determinable, for example inside a subagent, it neither proposes nor asks), and on opt-in it also pins the session's credo project target (offering the current repo, or asking for the target when the cwd is a launch hub); an autonomous run is never interrupted by a mode-change question, even if the user keeps prompting (a switch happens only on an explicit request or command); and the agent names the active mode in its output from time to time, especially after a long gap. In the presence modes the agent also clarifies one item at a time - each item gets its own Ask round rather than a multi-item dump, and independent questions may share a round. Before an Ask call, the text that introduces the question is written first and followed by one trivial tool call (a buffer such as a read of a known file), because without that buffer the TUI hides the text behind the Ask dialog.

A third `UserPromptSubmit` hook (`credo-skill-nudge.sh`) re-surfaces a single low-cadence self-assess reminder, because the SessionStart knowledge list ages out over a long session and the credo skills get underused. It never forces a skill: the agent is asked to judge by effort and risk and actively use the fitting credo skill (diag / verify / audit / items / requirements-verbatim) on non-trivial or complex work, and skip it on small or trivial changes. It fires in all credo modes. Toggle with `CREDO_SKILL_NUDGE` (default true) and set the cadence with `CREDO_SKILL_NUDGE_EVERY` (default 5); the fire slot is offset by half the window from `credo-attended-reminder.sh` so the two reminders never stack in the same turn.

Repeat subagent notifications get a slim inject. A prompt made only of harness `<task-notification>` blocks that all report a subagent whose task ids were already notified in an earlier prompt of the session (detected by the sourced helper `credo-notify-lib.sh`, state `credo/notify-seen/<session_id>`) gets only the time line (`credo-datetime-inject.sh`) and one short mode line (`session-mode-inject.sh`); the role, attended-reminder, skill-nudge and plugin-freshness injects stay silent and do not count the turn. The first notification of a task id, Monitor events, shell completions, owner prompts and peer messages keep the full bundle; the autonomy pause is not affected.

A `SessionStart` hook (`credo-session-start.sh`) makes each session credo-aware, driven by the same on-disk, session-keyed state so it survives compaction. It has two separate jobs. First, a one-time activation: while the session has made no credo decision yet, and only on a human-present (re)start (`source` is `startup` or `clear`), it asks via the Ask tool whether to use the credo workflow; yes runs `/credo:session-init`, no records a `declined` marker (under `~/.claude/credo/session-decisions/`, overridable via `CREDO_SESSION_DECISIONS_DIR`) so it never asks again. It never asks on `compact`, `resume`, or `fork`, nor while a full-autonomy run is active for that same session (its per-session flag `~/.claude/credo/autonomy/<session_id>/active`), so an autonomous session is never blocked by an unanswerable prompt. Autonomy state is keyed by session_id, so an autonomous run in one session never affects another session. Second, a knowledge re-feed: once credo is active for the session (a mode is set, or the decision is `accepted`), it re-injects the full credo command and skill list on every start - including after a compact, when the model context is gone - tagged by execution class so it is clear which commands the agent may run itself, which need the user, and which it must never trigger autonomously (`/credo:setup`, `/credo:migrate`, `/credo:session-autonomous`). The activation ask can be turned off on its own with `CREDO_SESSION_START_ASK=false`, the whole hook with `CREDO_SESSION_START_INJECT=false`; and when the task backend is `gsd` the workflow text stays silent, since GSD is then the task system rather than credo. Third, it always appends a compact user-shorthand legend (see [Chat Shorthands](#chat-shorthands)), in every state. Like the other hooks it is failure-safe: any problem means exit 0 with no output.

- **active** (`/credo:session-active`) - intensive live collaboration with the user at the keyboard. Progress is logged via the limit thresholds and compact-plus, open GO items are picked up alongside, clarifications happen during subagent waits. No keep-alive.
- **passive** (`/credo:session-passive`) - the agent carries most of the work while the user is reachable only for clarifications. Every item is pushed toward a full GO; only genuinely ambiguous items go back to the user. No keep-alive.
- **autonomous** (`/credo:session-autonomous`) - approved GO items are worked unattended. Keep-alive is hook-enforced: a registered `Stop` hook (`credo-autonomy-keepalive.sh`) blocks a stop when autonomy is active and no self-wake is scheduled, and instructs the agent to call ScheduleWakeup (and mark it); a registered `UserPromptSubmit` hook (`credo-autonomy-clear.sh`) pauses autonomy only on a real owner message - peer messages, harness notices and credo's own typed prompts (`[credo-reminder]` and `[remote chat ...]` also when shown as exactly one paste block with nothing around it, the `[credo-self-restart]` resume prompt, the self-reload/self-compact `.`) never pause it, while own text after a paste still does. While an owner message keeps the run paused and GO items are open, the Stop hook lets the turn end but shows one line per turn end that the agent may stop anytime and how to end the pause (`/credo:session-autonomous`); later owner messages during the pause nudge the agent to re-arm autonomy itself once nothing needs alignment, and a deliberate `credo-autonomy-off.sh` never shows the hint; a registered `Notification` hook (`credo-autonomy-permission-notify.sh`, matcher `permission_prompt`) sends one high-priority ntfy when a permission prompt appears in an autonomous session, because nobody is at the keyboard to answer it. Since dogma v1.49.0 dogma denies (no longer asks) a git add/commit/push that needs the owner's OK (`[?]`) while autonomy is active, so that ntfy no longer fires for it: an unsecurable commit or push is a showstopper, and the agent sends the ntfy itself (`credo-ntfy-send.sh`) and stops. This is a nudge, not a guarantee of infinite wakefulness (staying awake still relies on the agent then scheduling the wake), and it is loop-safe (at most one forced continuation per stop via the `stop_hook_active` guard) and completely inert outside autonomous mode. Budget caps are enforced, ntfy sends immediate come-to-PC pushes (questions, blockers, completion) plus a mandatory content-rich progress digest on a fixed interval, and progress is secured via compact-plus. Near a weekly-limit reset that falls on the same local calendar day the run pauses across the reset via chained wake-ups and resumes on the fresh budget rather than stopping; at the end of a run the machine is only powered down if you opted in at setup (see below).

Each command sets the mode and loads its skill. The three session skills share one canonical common core (defined in the session-active skill) and layer their mode-specific rules on top.

### Session Roles

Orthogonal to the mode, a session can carry a persistent default role that scopes which part of the item lifecycle it owns. Like the mode, the role is stored on disk keyed by the session id, so it survives compaction and new prompts.

- **plan/clarify** (`/credo:role-plan`) - owns clarifying `1_clarify` items; it does not commit or push.
- **task/build** (`/credo:role-task`) - owns implementing GO items, including commits and push per dogma.
- **none** (`/credo:role-clear`) - clears the role, back to no role, so the agent does everything.

Entering autonomous mode needs no credo-specific line in your global `~/.claude/CLAUDE.md`. Two fail-safe mechanisms bootstrap it, and neither turns autonomy on by itself: the `session-autonomous` skill auto-triggers on an unambiguous full-autonomy or AFK-handoff grant (it recognizes both English and German phrasings) and confirms first when the grant is vague - a loose "keep going" or "carry on" is not such a grant; and `session-mode-inject.sh` adds one informational hint line when no mode is set, pointing at `/credo:session-autonomous` and the active/passive commands, without setting any flag or running any command (toggle with `CREDO_AUTONOMY_BOOTSTRAP`, default true). Net effect: a user who never asks for autonomy is never made autonomous, and the host global CLAUDE.md needs no credo-specific line.

### Owner actions in the chat

While the owner is present, actions only the owner can take (a command, an install, a test, a click) are written out in full in the chat reply: a copyable command, numbered steps and the expected result, never "see item" or "see report". The owner counts as present when an owner prompt came within the last hour, in any mode, autonomous included. While the owner is away, the full write-up is skipped and the action stays open; it is presented again in full at the first owner prompt after the absence.

## Chat Shorthands

credo teaches the agent a few short chat shorthands, so you can type them without adding anything to your own `CLAUDE.md` - a plain plugin update is enough. The `SessionStart` hook injects a small legend on every start (`startup`, `resume`, `clear`, `compact`, `fork`), so it survives compaction. It is pure user-intent parsing, not workflow: it applies in every directory - credo active or not, launch hubs, directories without `.credo/`, directories silenced via `/credo:disable`, and the `gsd` backend. Each shorthand refers to what precedes it and has a general meaning first, plus a credo-item mapping when an item is named.

| Shorthand | Meaning |
|-----------|---------|
| `dd` | Done. `<thing> dd` = that thing is done; bare `dd` = the last discussed or requested thing is done; `cc-up dd` = the update is done. On a single Definition of Done point, `dd` ticks only that point, never the whole item. For a credo item (`#123 dd`) the agent runs the normal Definition of Done gate (audit, plus verify for `ui: true`) and on a pass moves it with `credo-item-move.sh 123 done`. The shorthand is your statement, never a gate bypass: if the gate fails, the agent reports instead of moving. |
| `vf` | Verified or verify, by context. In a manual test round where you were asked to check something, `vf` means you checked it and it passes. The scope is exactly what it refers to: on a single Definition of Done point only that point is ticked as verified and the item stays where it is; only when the whole item was under test (`#123 vf`) does it move to `3_verified/` via `credo-item-move.sh 123 verified --user-authorized` (main agent only). Otherwise it is an instruction to verify for real with runtime proof, not a code review (in credo: the verify skill, via subagents). If it is unclear which is meant, the agent asks briefly. |
| `cf` | Start or continue a clarify round: structured questions until the open points are resolved. In credo: the `1_clarify` items, one item per Ask round, or the named one (`#57 cf`). |
| `go` / `bk` / `pk` / `ar` | Item moves, valid only right after an item ref (`#57 go`); bare they are ordinary words. `#N go` = your GO approval: the agent adds a `(GO: <your words>)` line to the item History and moves it to `2_go` if the GO entry gate (G1-G6) passes, otherwise reports why not. `#N bk` = block it: the agent asks for the concrete blocker if you did not name one (`blocked_by` is mandatory) and moves it to `3_blocked`. `#N pk` = park on hold, `#N pk future` = park for later. `#N ar` = archive. All moves go through `credo-item-move.sh`. |
| `???` | Explain the thing it follows (or the last thing, when alone) in depth: What / Why / Example / Consequences. Same behavior as `/credo:explain` (level `full`). |
| `??` | Explain at medium depth: the same four parts, each short (about 66 percent of `???`). Alone, or at the end of any message. Same as `/credo:explain` with level `medium`. |
| `?` | Explain briefly: two or three bullets (about 33 percent of `???`). Alone, or at the end of any message. Same as `/credo:explain` with level `short`. |
| `cc-up` | You fully updated Claude Code (plugins and marketplaces fetched and installed, `/reload-plugins`, full quit and restart, possibly resumed). The running state is current; the agent takes this at face value and never asks for update steps or proof. Also valid when mentioned in passing. |
| `cm` | Commit, following the repo's commit rules. No push. |
| `ph` | Commit and push, following the repo's rules (push only where they allow it). |
| `exclude` / `excluded` | Always the local `.git/info/exclude`, never `.gitignore`. Only `ignore` / `ignored` / `gitignore` means `.gitignore`. |
| `#N` vs `§cct_N` | `#N` only for real items (credo items, issues, PRs, tickets). Claude's harness tasks and any other numbering are `§cct_N` (cct = Claude Code task, e.g. `§cct_2`), so the two never get confused. `§cct_2 dd` = harness task 2 done. |
| Typed codes | Every manual test, every question to the user and every veto-able decision gets a code from its own monotonic counter: tests `T1, T2 ...` under `### 🧪 T3 · <topic>` (numbered steps, answer `T3 vf` or `T3.2 vf` for step 2), questions `Q1, Q2 ...` under `### ❓ Q4 · <topic>` (answer `Q4: ...`), vetos `V1, V2 ...` under their own heading line `### ✋✋ V2 · Veto possible: <what> ✋✋` (German: `Veto möglich`) whenever an agent decided or did something the user may overrule and would notice in the product (behaviour, visible text, money, taste, data; internal process, measurement or tooling decisions only go to the log and the item History) (answer `V12 <objection>` or `V12 ok`). Each block starts with its heading, a `---` line stands before and between blocks, the context of a code stays inside its own block, and a recommendation stands on its own line (`**Recommendation:** ...`); the hooks still read the older `Q4)` heading form. Numbers are never reused or wrapped. A veto has no deadline and stays open until it is resolved by code, with `drop all vetos`, or implicitly when the user already accepted that point elsewhere. The agent closes a veto itself when its item is done or verified and nothing of the decision is open, or when later work superseded it, and notes that in the handoff. Each code carries its emoji wherever it asks something of the user (heading, Ask text or mention), so `🧪 T5`, `❓ Q4` and `✋ V2` never appear as bare codes. A code drops out of the open-codes footer as soon as the prompt answers it (`T3 vf`, `V5 ok`, `Q4: ...`, `drop all vetos`). Each reply ends with all open codes in one footer form, the same everywhere, codes in bold and item refs in backticks (`` **🧪: T3** · **❓: Q4, `#177`** · **✋: V2, V5** ``); the next free number per type survives a compact via the handoff. A code the agent typed by hand instead of taking it from the counter is never issued again: after each reply a Stop hook raises the project's counter to the highest code heading shown (`credo-code-next.sh reconcile`, same heading rule and lock as the counter) and notes the slip to the agent; a code shown again with a different topic is noted once per session. Legacy single letters stay until closed. |

The explain shorthands work alone, as a suffix (`the audit gate ??`, `is that safe??`) or inside a message, where each marker applies to the part right before it (`what about xyz ?? and explain zxy ???`). The longest ending wins (`???` before `??` before `?`), and a normal question that ends with `?` (`Is it done?`) gets the short format.

Turn off only the legend with `CREDO_SESSION_START_SHORTHANDS=false`; `CREDO_SESSION_START_INJECT=false` silences the whole hook, legend included.

## The `.credo/` Structure

`scripts/credo-init.sh` creates a per-project `.credo/` tree in the target repo (idempotent) and adds the git-exclude lines so `.credo/**` is not committed by default (except `RULES.md`, see below). The layout:

```
.credo/
  docs/                stable "how we work here" conventions
  screenshots/         visual-verify evidence: <task>-<viewport>-<YYYY-MM-DD>.png (a PostToolUse hook files screenshots here automatically, even from a hub and for subagents)
  items/
    1_todo/{1_clarify,2_go,3_blocked}
    2_done/
    3_verified/        human-authorized; agent files here only on your explicit instruction
    4_archived/
    parked/{hold,future}
  process/
    requirements/      append-only verbatim log
    handoffs/          rolling HANDOFF.md plus handoffs/archive/
    reports/           diag / audit / verification reports
  checklists/          auto-generated cross-cutting checklists
  generated-skills.md  register of skills built from recurring workflows
  skill-candidates.md  recurring-workflow candidates seen but not yet built
  config               per-project config (YAML)
  id-counter           deterministic integer counter
  RULES.md             per-repo special rules (grants); versioned by default
```

`.credo/**` is deliberately kept out of git, with ONE exception: `RULES.md` (per-repo special rules) is versioned by default, because those rules are meant to travel with the repo. Everything else's persistence across a compact is the files on disk plus your normal backups, not commits.

**Opt-in versioning (per project).** The default (all of `.credo/**` excluded except `RULES.md`) is right for solo or private work. If you want the items and process visible in the team's history, run `credo-init.sh` with `CREDO_VERSION_TRACKED=1`: it then versions `.credo/**` in the repo except the per-project `config` and the `screenshots/`, which stay local always. The exclude entries are kept in a marker-delimited managed block in `.git/info/exclude`, so re-running switches the mode cleanly in either direction (drop the variable to go back to fully unversioned). This is a deliberate per-project decision; the default is unversioned.

To onboard an existing repository into this structure, run `/credo:migrate` - it sets up `.credo/` and walks the repo through the migration procedure once.

### Where credo targets (hub-aware)

credo resolves the target `.credo/` in this order: the `CREDO_DIR` environment variable, then a session pin set with `/credo:project <path>`, then the current repo (git top-level of the shell cwd). This matters when you launch work from a shared hub directory instead of from inside the repo you are editing: pin the real target with `/credo:project <path>` and the item tree, config, task backend, and the per-repo `RULES.md` all resolve to that repo, wherever the shell sits.

A directory can be marked as a hub with `hub: true` in its `.credo/config`. credo never auto-targets a hub's own `.credo/` - it always requires an explicit target (a pin or `CREDO_DIR`), so a launch hub that also has its own credo project is never silently used for work that belongs to another repo. To prevent silent mistakes, `credo-init` refuses to create a new `.credo/` at a hub or an ambiguous location and asks for the target instead; `/credo:setup` handles this with a short question and writes the `hub: true` marker for you when you confirm - you never edit config by hand.

### Config Cascade

Config is YAML, merged lowest to highest:

```
builtin (templates/config.default.yaml) < global (~/.claude/credo/config) < profile ($CLAUDE_CONFIG_DIR/credo/config) < project (.credo/config)
```

The builtin template ships universal, safe-for-everyone defaults: the verify viewports (320, 768, 1440), the timing windows, the compact thresholds (80, 92), the budget schedule, the wakeup offsets, 2 to 4 writing builders per independent area, the 90 percent CPU and RAM resource gate, and the release and ask defaults (`release.auto` and `dont_ask_twice` off, periodic reminders off in every mode; see Configuration and Periodic Reminder). On first need the global config is created from this template. Personal and environment-specific fields (ntfy topic or local ntfy relay, commit-identity hint, WSL reachability, living-docs list) are intentionally left empty and are filled just-in-time by the skill that needs them, with permission per change. `/credo:setup` is an optional way to pre-initialize this.

The **profile layer** sits between global and project: `$CLAUDE_CONFIG_DIR/credo/config` (for example `~/.claude-private/credo/config`) lets a second Claude Code profile override the shared global per key, while every key it does not set still falls back to global. It is optional and never auto-created; for the default profile it equals global and is skipped. Session state (modes, decisions, project pins) and the autonomy flags likewise follow the active profile, so two profiles run side by side without sharing state. A minimal example - only the keys you want to change:

```yaml
budget:
  weekly_pause:
    enabled: false
```

`credo-config.sh paths` lists the layers for the active profile; `credo-config.sh source <key>` names the layer (builtin / global / profile / project) and the file that supplies a key's merged value, e.g. `credo-config.sh source budget.schedule` -> `global: ~/.claude/credo/config`. On the default profile (`~/.claude`, `CLAUDE_CONFIG_DIR` unset) the global config is the profile config; there is no separate profile layer.

### Deterministic id-counter

Item ids come from `scripts/credo-id-next.sh`. The counter file holds the last id given out; allocation is atomic under `flock`: read the counter, scan the items tree, take `max(counter, highest existing id) + 1`, write it back, print it. The counter, not the folder, decides the number - deleting the highest item never lowers the next id, so a deleted id is never reused. The folder scan is a safety floor only: it lifts a counter that fell behind the items on disk (branch merge, clone, backup restore, sync) so a stale or rolled-back counter can never reissue a used id, and prints a drift warning to stderr when it does. stdout carries only the id. Always take an id from the helper; never hand-pick one.

## The Item Workflow

A work item is one Markdown file (`templates/item.template.md`). Its frontmatter is lean and mandatory: `id`, `title`, `created`, `type` (bug | optimization | feature | question | chore), and `ui` (true means a visual verify is part of the Definition of Done). The optional `audit: full` forces the full audit tier (see Audit depth). There is no status field, because the folder is the status.

The lifecycle, moving the file with `scripts/credo-item-move.sh`:

1. **clarify** (`items/1_todo/1_clarify/`) - requirement captured verbatim, success criteria drafted.
2. **go** (`items/1_todo/2_go/`) - GO given; ready to build. A human-owned item (from the user's own words; `clarify_owner: human` or missing) gets its GO only from the user - the move helper refuses it otherwise. An agent-owned item (`clarify_owner: agent`, `parent: <id>` - slices, follow-ups, build questions, audit findings) may get an agent GO under the agent decision rule (see below). On entry an item becomes agent-owned (go=go: never self-demoted for size, UI, or "not sure it is verifiable"). A stale-looking body is likewise never a reason to self-skip or demote a `2_go` item (body-freshness invariant). The one sanctioned way back is the **Named-Decision-Test**: a genuine user-only decision surfacing mid-build sends the item to `1_clarify` marked URGENT - never "too big / too hard".
3. **blocked** (`items/1_todo/3_blocked/`) - GO'd but hard-blocked by another, unbuilt credo item (structured `blocked_by`/`blocks` relations). A deterministic sweep (`credo-unblock-sweep.sh`, run on every move into `2_done`/`3_verified` and at every SessionStart) returns the item to its origin - the `unblock_to` target, `go` or `clarify`, recorded when it was blocked (legacy items without the field default to `go`) - once every blocker is in `2_done` or `3_verified`; `4_archived` does not count as delivered. Items whose blocker is not heading toward done (blocker still in `1_clarify`, archived, or itself blocked) are surfaced as a nudge, never auto-moved. Distinct from `parked/hold`, which is for an external dependency. "Too big / too hard" is never a block.
4. **done** (`items/2_done/`) - built and wired, and the Definition of Done gate has passed. A move to done (or verified / archived) also cleans up merged and clean worktrees per DOGMA-PERMISSIONS (see "Worktrees for every code track").
5. **verified** (`items/3_verified/`) - human-authorized. The agent never self-verifies, but may perform the mechanical move on your explicit instruction (`credo-item-move.sh <id> verified --user-authorized`). Raw `mv`/`git mv` of item files is blocked and redirected to the move helper.

Parked work lives under `items/parked/{hold,future}`; abandoned work under `items/4_archived/`.

### Clarify Owner and the Agent Decision Rule

The default intention is to build everything as well as at all possible; how much work it is never counts against an item (feasible = GO). Who decides depends on the optional frontmatter `clarify_owner` (missing = `human`, fail-safe):

- **Human-owned items** (`clarify_owner: human` or missing) are always clarified with the user. The agent recommends (Recommended option first) and the user decides; only the user gives the GO. `credo-item-move.sh go` refuses such an item unless its History carries a `(GO: <user quote>)` line or the main agent passes `--user-authorized` on the user's explicit GO, from every source folder.
- **Agent-owned items** (`clarify_owner: agent`, items created by an agent with `parent: <id>`, and everything in `2_go`): Uncritical questions are decided by the plan agent, or, when no plan agent peer is known, by the executing agent in a temporary pseudo plan role, under the decision rule of the active model preset (its `mainagent-prompt`, see Model presets). An agent-owned clarify item may move to `2_go` with a logged `(GO: agent decision, <reason>)` line; the older `(GO: agent per SOTA rule, <reason>)` marker is still accepted. A child item (`parent:`) gets an agent GO only while its parent is GO'd, and the gate counts an item as agent-owned only when its origin is recorded (the owner flip written by the move helper, or creation as an agent item). Every decision is logged in the item History and named in the next reply or report, so the user can veto it.
- **Always the user's call, also on agent-owned items:** anything infeasible or really not good, the user's taste or preference, deleting user data, installs, money, the hard safety rules, and any answer that would change or narrow the verbatim requirement.
- **By mode:** interactive modes decide the uncritical questions and ask the rest via the Ask tool; autonomous mode decides them and parks the rest for the end-of-run report.
- **Subagents decide too.** The `SubagentStart` rule block (DECISIONS) tells every subagent working on a GO item or an agent-owned item to decide uncritical questions itself (SOTA, else best effort, else note it for the owner), following the mainagent rules in its brief and any per-repo grant in `.credo/RULES.md`; effort or size is never a reason to ask. It logs each decision with its reason in its report, so the owner can veto it, and returns `{status: needs_decision, question: ...}` only for an owner-only decision (taste or preference, money, deleting user data, installs, safety, a change to the verbatim requirement, or every option infeasible or really not good). Open questions of a human-owned clarify item always go back as `needs_decision`.
- **Never re-ask a decided point.** A point the owner already decided (requirements log in the main-checkout path of `.credo/process/requirements/`, item History) is never raised again as a new owner question, in any mode and independent of `dont_ask_twice`. It is quoted with its date, an open question on it (including an open Q code) is closed, and an audit finding that is exactly that point is reported as `accepted (owner <date>, "<quote>")`, never as BLOCKER or MAJOR. The rule lives centrally in the `items` skill and is referenced from the verify typed codes (no Q code for a decided point), the session-active, session-passive and session-autonomous skills, the orchestration owner-question and return-and-resume paths and the subagent DECISIONS inject. Scope limits: it covers only exactly the point decided, with the same scope and facts unchanged since the decision; the decision is quoted verbatim with date and source file; only the owner's own words count, never an agent decision (e.g. a "DECIDED by agent" line); a wider scope, new facts or a different risk stay a normal ranked finding that quotes the decision; the newest owner decision on the point wins.
- Every move back into `1_clarify` sets the item to human-owned again (`--keep-owner` keeps it for an agent-internal re-clarify), and a GO written before such a send-back no longer counts.

Read-only helpers let any renderer (a terminal, a status line, a Claude Code mod, another harness) show credo state without knowing the layout:

- `scripts/credo-item-counts.sh [--json]` - the item count per status folder of the resolved project (keys `clarify go blocked done verified archived hold future`; exit 4 when no credo project resolves).
- `scripts/credo-item-list.sh [--json] [--per N]` - per status folder the total plus the newest N items (default 15) as id and title (frontmatter `title:`, else the slug); same resolution and exit codes.
- `scripts/credo-session-status.sh [--json] [session_id]` - one session's mode, role and autonomy state (running, paused, next scheduled wake) from the per-session state files; the session id comes from the argument, `CREDO_SESSION_ID` or `CLAUDE_CODE_SESSION_ID` (exit 2 when none resolves).

The project is `CREDO_DIR` when set, otherwise `credo-config.sh resolve-project` (session pin, hub-aware).

### The Definition of Done Gate

An item may move to `2_done/` only when all of these hold:

- the success criteria are observably met and the new code is actually wired in (a caller reaches it),
- a dedicated **audit** subagent (not the builder) has reviewed the work against its stated requirement and Definition of Done and returned a pass,
- for `ui: true`, a **visual verify** has driven the real surface in a browser across the configured viewports and captured screenshot evidence under `.credo/screenshots/`,
- docs are updated in the same change, tool-aware: prefer `/dogma:docs-update` when dogma is installed (canonical README plus wiki sync), otherwise a best-effort manual update; the scope explicitly includes the project wiki, a separate repo, not just files in the same commit.

#### Audit depth

The audit gate always runs, by a dedicated subagent that is not the builder; only its depth follows risk. **full** (every audit check, current verify evidence) applies to `ui: true` items, security-relevant work (permissions, allow/block hooks, secrets, deletion, installs), writes outside the repo, data migration, large scope (guide value: more than ~10 files or a new component), items with the optional frontmatter `audit: full`, and anything in doubt. **lean** applies to everything else: the diff against each DoD point, wiring of new code, docs current for the change, and stale claims inside the item - still with severity-ranked findings and a verdict. The main agent picks the tier and the report states it with a one-line reason. There is no `audit: lean` override, so a risky item is never downgraded. Builder and audit run dogma's `relevant` test stage when the repo defines one; the full suite runs where dogma places it (for example once per release bundle), not per item. Several lean items may share one audit subagent with one verdict each; full items are always audited singly.

The gate leaves nothing silently dropped: every finding at every severity, including MINOR and NIT, must be explicitly dispositioned - fixed now, deferred as a tracked item with a recorded reason, or a conscious wontfix (in autonomous mode a documented default) - and a clean code fix always takes priority over a documentation workaround. Acting on findings is mode-aware: in the presence modes (active and passive) the agent explains each finding and recommends the fix, while in autonomous mode it fixes inline by default without asking.


The body sections are `Requirement (verbatim)`, `Success Criteria (= DoD)`, `Implemented`, `Verify` and `History`. Three optional sections may be added, `## Abstract` (at most 3 sentences, at the top), plus `## Current state` (the baseline, mainly for bugs and optimizations) and `## Risks and trade-offs` (trade-offs, risks and a `Manual steps after deploy` list) between the requirement and the success criteria. They are agent summaries and never binding (the verbatim requirement stays authoritative, the success criteria are the only target). Only the main agent decides per item which of them make sense and fills them; subagents never add them, at most they report a strong need. The audit checks that every listed manual step after deploy is documented (README, CHANGELOG, release note or done report), never judges against Abstract or Current state, and an empty or missing optional section is no finding.

## credo and Get-Shit-Done (task backend)

credo has two layers, and only one of them is a task system:

- **Operating layer (always on)** - session modes, WSL environment awareness, budget and limit awareness, subagent orchestration and priming, and safety that travels into every subagent. This layer is orthogonal: it sits on top of whatever task system you use.
- **Task model** (`.credo/items/` plus a hard Definition of Done) - this is an alternative to [Get-Shit-Done](./Claude-Code-Get-Shit-Done-Plugin), not a layer on top of it. Use one task system per project.

credo is the recommended default and is self-contained for day-to-day work: items, bug fixes, incremental features, each gated by an observable Definition of Done. credo deliberately has no large up-front project bootstrap or roadmap; it stays flat and reactive. GSD is optional for heavy up-front planning (PROJECT -> ROADMAP -> milestones -> phases -> plans), or if you already prefer the original GSD flow.

If you run GSD as your task system, set the task backend to `gsd` so credo's own item features stand down - that avoids two competing sources of truth (`.credo/` items vs GSD's `.planning/`). The backend is config-driven: it lives in `.credo/config` as `task_backend` (default `credo`), and `/credo:setup` writes `gsd` there for you when you pick GSD - you do not have to set anything by hand. The `CREDO_TASK_BACKEND` environment variable overrides the config if you ever need it. Any value other than `gsd` (including `credo`, `none`, or unset) keeps credo's items active; the operating layer above stays on regardless of the value. Technically the two do not collide: their hooks are disjoint and their directories are separate. The one point of friction is the status line - a single slot - so in a combined credo + GSD + `limit` setup, keep the `limit` status line and let GSD skip installing its own.

## Building-Block Skills

Auto-discovered under `skills/`. Each auto-triggers when it applies, including inside subagents.

- **audit** - read-only quality gate; reviews already-built work against its requirement and Definition of Done before it may move to `2_done/`. Proposes a severity-ranked decision (BLOCKER / MAJOR / MINOR / NIT), never a fix. It checks the requirements log for the audited area: a finding that is exactly an owner-accepted point goes into an own "Accepted (owner)" report section as `accepted (owner <date>, "<quote>")`, never as BLOCKER or MAJOR and never as a new owner question (see [Never re-ask a decided point](#clarify-owner-and-the-agent-decision-rule)).
- **diag** - read-only root-cause diagnosis for a symptom; establishes the mechanism at file:line before any fix. The fix is a separate, GO-gated step.
- **verify** - visual verification as the Definition of Done for any change with a runtime surface; proves behavior in a real browser with computed layout. Per-layer verification state is honest and 4-valued (`not-started`, `present`, `wired-but-behavior-unverified`, `exercised`); a verify that surfaces a defect is a failed verify - a defect outcome, not a progress state. A down surface may be brought up or restarted autonomously ONLY when the target is positively verified local (a process on this machine, not a deployed/remote/shared environment - judged by where it runs, not by the git branch), via `verify.local_bringup`; otherwise the visual verify defers as human-only.
- **pr-vetting** - rigorous multi-subagent vetting of external pull requests across technical, security, value/fit, contributor reputation, and license/compliance dimensions, with automated mass-PR / product-injection detection; merges findings into one decision-ready report while the merge/close decision stays with the maintainer.
- **issue-triage** - selection-first GitHub issue triage: shortlist and prioritize before deep-triaging chosen issues via parallel subagents, then recommend close/fix/keep/needs-info for the owner to approve before any action.
- **items** - the work-item model where the folder is the status truth, gated by the Definition of Done.
- **sandbox** - WRITE pre-work for a `1_clarify` item blocked by a knowledge gap (a missing measurement, a mockup, or a feasibility proof), done under `.credo/sandbox-tmp/` without touching production code and without git, so the task/build agent is never disturbed. An accepted artifact is promoted to `.credo/sandbox/` via `/credo:sandbox-promote`.
- **rules** - per-repo special rules in `.credo/RULES.md`: project-local grants that widen credo's autonomy for that one repo (for example "restarting local services is always allowed without asking" in a debug-only repo). Loaded and honored every session and inside subagents, versioned so they travel with the repo, resolved via the project layer (works from a hub). Grants can only widen latitude within the safety floor (precedence: safety > DOGMA-PERMISSIONS > RULES.md > defaults); set one any time by just asking. Handoff rules are temporary: a handoff carries rules only under "## Rules (temporary)", one line each - `- <rule> | source: owner "<verbatim quote>" (<YYYY-MM-DD>) | until: <goal, date or event>` or `| source: agent decision | until: ...`. Order: the owner's current words > valid owner rules in the handoff > RULES.md > agent-decision rules (they only fill gaps and are never presented as owner orders). A rule without a source or an until does not apply and the agent says so aloud; a permanent owner rule is proposed as a RULES.md entry instead. Before an autonomous start and after a compact the agent compares the handoff rules with RULES.md and reports every conflict aloud (ntfy in autonomous runs): a valid owner rule (until not yet reached) beats RULES.md while it lasts, RULES.md wins over agent decisions and invalid or expired handoff rules. `scripts/credo-handoff-rules.py check` flags the bad lines.
- **optimize** - the opt-in optimisation audit (see [Optimisation audit](#optimisation-audit)): freshness check, read-only scan, report, and every finding offered as Implement / Later / Never.
- **requirements-verbatim** - captures a requirement, decision, approval, or GO word-for-word into an append-only dated log so it survives compaction.
- **budget** - the single source for API budget caps and reset rules across the 5-hour and weekly limits, plus the commit-identity gate before any commit. In autonomous mode the guardrails are unconditional: percentages come only from the limit cache, so without a fresh cache no percentage cap (schedule or fail-safe) is enforceable and only a wall-clock timebox applies - at mode entry with an absent or stale cache the agent asks how to proceed (install the limit plugin, run a wall-clock timebox, or proceed at an explicitly accepted risk) instead of running blind. When the weekly cap is near and its reset falls on the same local calendar day, the run pauses across the reset (`budget.weekly_pause.enabled`, default true; `budget.weekly_pause.switch_percent`, default 97) and resumes on the fresh budget; the 99% weekly hibernate stays only as the last-resort net, used when the reset lands on a different day. An autonomous start does a mandatory budget read-back, read fresh from the limit cache, never from memory; it also shows the active profile, the config layers and which layer supplies the caps (`credo-config.sh source budget.schedule`), plus the limit cache file it read.
- **compact-plus** - secures everything the user approved before a context compaction, then reports whether it is safe to compact. It does not run `/compact` itself. A mode gate decides what happens at the limit plugin's ACTION line. Autonomous mode runs it directly; interactive modes (active, passive, no mode) ask once, one question covering compact-plus and the real `/compact` after it, and run it only on a yes; a session where Ask is forbidden (for example an owner order not to ask) only mentions the ACTION in its reply. A subagent ignores the ACTION line. A manual invocation always runs, in every mode.
- **orchestration** - how to delegate to subagents safely: how many to run, keeping parallel tracks on disjoint files (item `touches:` overlap check) and within machine resources (resource gate, `heavy:` items), model and effort per role from the active preset (see Model presets), a set-up worktree for every code track (hydra or native), monitoring without flooding context, inheriting security, and return-and-resume. When the full test suite runs follows the repo's `DOGMA-PERMISSIONS.md`. With `§8eyz` ("run ALL tests only at release") set to `[x]` it runs only at the release (the commit that bundles several items with the version bump, never a tag), never at a merge, per item or per builder; with `§8eyz` `[ ]` or no file it runs where dogma places it (the `all` stage from `§ly5v`, the Final Verification step), else once before the batch release. Builders and per-item audits always run only the relevant or changed tests.
- **safety** - the hard filesystem-protection and no-autonomous-installs rules; highest priority, no instruction overrides them.
- **cross-cutting-checklist-generator** - detects a concern scattered across many places and auto-generates a project-local checklist so it is never partially updated again.
- **skill-capture** - notices when the same multi-step workflow recurs about three times in a session and turns it into a reusable, discoverable skill. In-session and heuristic (no counter, no backend). Mode-gated: autonomous never builds a skill, it only appends a note to `.credo/skill-candidates.md`; active and passive propose the capture via Ask and build only on an explicit GO, then record it in `.credo/generated-skills.md`. Generated skills carry a `credo-` name prefix and an `origin: credo-repetition` marker, and land on a real discovery path (`<repo>/.claude/skills/` or `~/.claude/skills/`).
- **wsl-env** - reach and act on Windows-side services, processes, and launchers when the agent runs inside WSL; self-detecting. Also holds the rule for temp files a Windows tool needs (session TMPDIR plus `wslpath -w`, see [Inline code guard](#inline-code-guard)).
- **session-active / session-passive / session-autonomous** - the per-mode behavior; the active skill holds the shared common core.

## Subagent Self-Sufficiency

credo primes every subagent at start. The `SubagentStart` hook (`credo-subagent-inject.sh`) injects the load-bearing rules (inherited security, quality gates, honesty, delegation rules, no-block commands, output hygiene) into each subagent before its first prompt, for all subagent types. The delegation rule says helpers get model and effort per the active preset (`credo-preset.sh stage <role> <attempt>`, absolute path), never below it, with a role tag `[credo-role: <role>#<attempt>]` (role explore, build, review or hard) in the description; stronger only on purpose. The NO-BLOCK COMMANDS block (same rules in the orchestration brief checklist) says: no huge inline code (see [Inline code guard](#inline-code-guard)); split the work into smaller commands or Write a script into the session TMPDIR and run it in a separate call with a literal path; never write and run a file in one command; no `VAR=$(...); $VAR/script` calls; `./node_modules/.bin/<tool>` over `npx`; Playwright `browser_run_code` with the `filename` parameter for long code; multi-file edits with the Edit tool per file and a literal path (or one literal `sed` per file) instead of `for f in ...; do sed -i ... $f` or any `$var` target path; the Read tool instead of `cat` loops over sources; no for-loops over files; redirects (`>`, `>>`) only into the session TMPDIR or scratchpad (a new file directly in `/tmp` or `/var/tmp` is denied, see [Inline code guard](#inline-code-guard)); and delete throwaway scripts afterwards with `python3 <credo>/scripts/credo-cleanup.py own-rm <literal path>` (resolved path in the inject). own-rm needs no prompt for subagents either, because a subagent shares the session id and TMPDIR and its Write calls are confirmed from its own transcript; a file changed in the last 2 minutes is only reported and the done-gate purge takes it later. A file a Windows tool needs also stays in the session TMPDIR and the tool gets its `wslpath -w <path>` (`\\wsl.localhost\<distro>\...`); no Windows-side temp files, since dogma blocks every Windows delete command (see [Inline code guard](#inline-code-guard)). It also injects a fresh, authoritative time (and best-effort live budget from the statusline cache) so a subagent works from the real clock instead of the possibly frozen time/limit values inherited from the main agent's context. This complements the skill descriptions, which are written to auto-trigger inside subagents as well. So even a main agent that only delegates gets correct results, independently of its own context state. The inject and the orchestration skill also say that a builder or reviewer never runs the project's full suite or full check: it runs only the tests of the modules it touched plus the fast check, and the main agent runs one full check per merged batch (behind a shared serialising lock). The Agent spawn hook warns (never denies) when a build, review or hard brief still asks for one: the dogma `all` stage command, a full-check command from `.credo/RULES.md`, or a marker such as `--full`, "full suite" or "all tests". It runs in the preset guard's process; `CREDO_BRIEF_CHECK=0` turns it off. The SubagentStart hook only adds context; it cannot block subagent creation. Blocking is done by a separate `PreToolUse` guard on Agent and Task calls (`credo-agent-spawn-check.sh`), which enforces the active preset and its spawn limits, see [Model presets](#enforcement).

Subagents may run background work (`run_in_background` Bash, Monitor, background agents) to work in parallel, but must stop everything they started (TaskStop / kill) before their final report: a task left running wakes the finished agent each time it ends, and every wake reaches the main agent as another notification. Waiting on a queue or lock is a bounded foreground wait or a "blocked on X" report, never an endless poll loop. The rule is in the SubagentStart inject and the orchestration brief and replaces the former ban on background shells for subagents. A `SubagentStop` hook (`credo-subagent-bg-guard.py`, via `credo-py.sh`) enforces it: it reads the subagent's own transcript and, while background tasks it started are still running (no completion notification, no TaskStop, monitor timeout not passed), refuses the finish with a list of them (id and short command) and "stop these first, then finish". It blocks at most twice per agent; after that the finish goes through and is logged in `credo/logs/subagent-bg-guard.log`. It fails open on any problem. Toggle `CREDO_SUBAGENT_BG_GUARD` (default on, `0` turns it off).

## Cross-Profile Peer Bridge

Cross-session messaging (`ListAgents` / `SendMessage`) only discovers peers that share the same `sessions/` registry. Sessions started under different profiles - a different `CLAUDE_CONFIG_DIR`, for example `~/.claude` versus `~/.claude-private` - register in separate `sessions/` directories and therefore cannot see or message each other by default, even though the inbox sockets live in one shared runtime directory and the transport itself works across profiles. Because agents talking to each other regardless of profile is part of the workflow, credo bridges this gap.

The `credo-peer-bridge.sh` hook (wired into `SessionStart`, `UserPromptSubmit`, and `PostToolUse`) autodiscovers sibling profiles (`~/.claude*` directories that own a `sessions/` registry) and mirrors each **live** peer descriptor into the current profile's `sessions/` directory as a regular file tagged with an ownership marker (`credoPeerBridge`). That makes cross-profile peers appear in `ListAgents` and become reachable via `SendMessage`. Regular-file copies are used deliberately: the discovery reader enumerates regular files only and does not follow symlinks.

- **Resume stays clean.** `/resume` reads transcripts under `projects/`, never `sessions/`. A mirrored descriptor has no local transcript, so it never appears in the resume picker. Work and private history stay fully separate.
- **Safe by construction.** The hook only ever removes files that carry its own marker (plus leftover legacy symlinks and its own temp files). A real local descriptor is an unmarked regular file and is never touched or overwritten - even if the OS later reuses a pid, because the CLI's overwrite drops the marker along with it. It never removes directories and never touches anything outside `<config>/sessions/`, and it always exits 0 so it cannot surface as a hook error.
- **Freshness.** Live peers are mirrored on session start and refreshed during activity; entries whose source session has ended (its pid is gone) are pruned on the next run.
- **Fast and bounded.** The hook does its work in one Python process (`scripts/credo-peer-bridge.py`), skips descriptors of ended sessions before reading them and scans a symlinked `sessions/` dir only once, so a run takes well under a second even with many profiles. It stops at a time budget (`CREDO_PEER_BRIDGE_BUDGET`, default 2.5 s, at most 5 s) and has a hard stop a few seconds later, so it never reaches the 10 s hook timeout; whatever is left is done by a later run. Writes go through a temp file and a rename, so a stopped run never leaves a half-written descriptor.
- **Disable** with `CREDO_PEER_BRIDGE=0`.
- **Caveat.** The descriptor format is internal to Claude Code and undocumented, so a future version may change it. The bridge is fail-safe: if that happens, peers simply stop appearing and nothing is corrupted.


### PR review (`/credo:pr-review`)

An opinionated review of any pull request that focuses on core principles, real bugs and real risks, without nitpicking. The command is a thin wrapper around the `pr-review` skill.

It first offers `pr-vetting` (recommended) to judge whether the PR is worth reviewing at all. You can skip it, and you decide after its result whether the review continues.

It then classifies the PR:

- **Workflow and behaviour changes** (agent rules, prompts, CLAUDE.md, skills, hooks, CI gates, release or approval flow, conventions) are compared with core principles drawn from the public marketplace and dogma rules repositories (default branch, latest state). Each principle is rated equal, weaker, stronger or missing.
- **Product code** gets a severity-ranked review of verified findings.
- **Mixed PRs** get both, per part.

The review states whether the repo works with cloud agents or locally, and lists every conflict between the reference and the repo's rules with the consequences of each option. It ends with options (approve / approve + follow-up issues / request changes), a recommendation and a ready-to-paste review text in the repo's language.

Both reference repositories are kept as shallow clones under `~/.claude/credo/pr-review-ref/`. They are updated only when the remote HEAD changes, and the installed plugins serve as an offline fallback, which the report names. Output goes where the project's rules say, otherwise to `.pr-review/<n>/` (raw notes) and `.pr-review/<n>/draft/` (a clean draft without internal terms). Nothing is posted, approved, commented or labelled until you confirm that exact action.


### Decisions in their target

Every owner decision (an answer to a typed code, an accepted proposal, a late wish) and every agent self-decision is written readable into its target before anyone acts on it: question/option text, answer, date and source, never only a code. Each code has a target class: an item (`credo-code-next.sh Q --item 12 --text "..."`), `rule` (the rules file), `new-item` (create the item first) or `none` (only the requirements-log entry with its question text). A prompt hook reminds the agent whenever an owner prompt answers Q, T or V codes. `credo-decision-check.py check` finds answered codes whose target lacks the readable decision (used by the audit, the done gate and compact-plus) and lists their hits in the project's session transcripts; a subagent reads the context around those hits and writes the decision into the target.

### Issue prep (`/credo:issue-prep`)

`/credo:issue-prep <topic> [idea|bug]` prepares an issue, idea or bug report locally and creates it only at the item's go-live. First a duplicate search with the project's read tools (the GO-LIVE guide's `search` tool, else `gh`). Then a complete draft in the format the guide names; in cloud-agent projects it is complete enough for an agent to implement without questions. Then a trace and personal-data check, then an audit by a subagent that did not write the draft. At the go-live the issue is created through the guide's write path, with its labels, board steps and marking, each step ticked and checked with `guide-check`. Project-specific details live only in the local guide (`credo-extern.sh guide-get <repo> <kind> <key>`); without a guide the default is `gh`. Nothing is created without the owner confirming that exact action.

### Extern mode: credo in projects with their own workflow

`/credo:setup-for-extern [path]` adds credo to a repository that already has its own workflow (team rules, its own agent files, issues or cloud agents) without leaving any trace: nothing versioned changes, `git status` stays the same, and nothing leaves your machine until you approve an item.

The command asks one question per step, with your preferred answers pre-selected (key `extern_setup:` in `~/.claude/credo/config`):

1. A read-only check of the repo: tracked AI files, broad exclude lines that would hide team files, dogma and hydra, and local signs of cloud agents.
2. Pin the repo and create a local-only `.credo/` (a single `/.credo/` line in `.git/info/exclude`).
3. Targeted, root-anchored exclude lines for your local files. `.gitignore` is never touched.
4. The workflow type: cloud-agent (prepare complete issues locally) or local development.
5. The model preset.
6. dogma, only if you want it: a DOGMA-PERMISSIONS preset, and the rules as imports in a local `CLAUDE.local.md`.
7. Local rules: local-dev mode, the clean-output rule, precedence against the project's rules, and per-item draft folders under `.credo/items-draft/<id>-<slug>/{local,draft,draft/build}`.
8. A final check that `git status` is unchanged.

**Go-live.** In local-dev mode, every remote write (push, PR, issue, comment, MCP write) needs the owner's go-live for that item, recorded as a History line `- <date> (GO-LIVE: "<owner quote>")`. With the guard on, credo blocks such writes until the line exists. Name the item with `CREDO_ITEM=<id> git push`, or set it as the session's active item. Read-only actions are always allowed. Outside extern mode none of this applies.

**GO-LIVE guide.** In an extern project, credo keeps a local GO-LIVE guide at `.credo/go-live-guide.md`. It records, per outward action, the write path and the steps the project expects: posting a review (with its decision kinds), comments, creating issues, ideas or bugs (format source, mandatory fields, labels), the hand-over after a decision (labels, board fields, rework), the marking and a fallback. `/credo:setup-for-extern` proposes it from the team docs and the connected project MCP tools; the owner confirms. At go-live, pr-review and pr-vetting work through it step by step, the guard only lets the guide's write paths through, and the audit and done gate check that every required step was done. Steps marked "optional, if allowed" may be skipped with a note. Without a guide, credo uses `gh`/`git` and no hand-over steps. A GO-LIVE line may carry a date after the quote: `(GO-LIVE: "<owner quote>" 2026-01-02)`.

## LAN Peer Relay

The cross-profile bridge only reaches sessions on the same machine. `/credo:peer-lan` (`scripts/credo-peer-lan.py`) extends the same peer model to sessions on DIFFERENT machines in one trusted network, without any cloud. A daemon on each machine publishes its local sessions to its configured peers over TCP and mirrors remote sessions into the local registry, so they appear in `ListAgents` and are reachable via `SendMessage`. One relay per machine serves the Claude Code profiles chosen at setup (default: all profiles of that machine; change it later with `credo-peer-lan.py profiles`): every served profile's `sessions/` gets the mirrors, the roster names each session's profile, a session in any served profile starts the relay, and a pairing reaches every served profile while a trusted peer applies only in the profile where it was granted (`trust add` in that profile). It is off until a config exists (`/credo:peer-lan init <other-ip>`), fail-closed to bound networks and an allowlist, pairs each pair of relays with per-peer keys on first link, and leaves every receiving session's own consent gate in place. Trusted peers are an optional local opt-in on top (see Peer message etiquette). Full setup and security model: [`commands/peer-lan.md`](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/plugins/credo/commands/peer-lan.md).

A bound network may hold several router MACs. When the WLAN name and subnet match a bound network but the router MAC is new (a new access point or adapter), the relay stays off and the next session start tells the agent to ask the user once, in plain words, whether to trust that router like the known one; on yes the agent runs `credo-peer-lan.py trust-router --profile <name>` itself and the relay comes back, on no it records the refusal (`--refuse`) and that router is not asked about again until the network changes. A refused router cannot be bound again with `bind`. A network classified as Public by Windows gets the same kind of hint with the Settings path to switch it to Private. `bind --adapter <name>` and `--subnet <cidr>` override the detected adapter and subnet (prefer the exact subnet; a prefix wider than /16 prints a warning), and a profile name already taken by another router is refused, never overwritten. The elevated Windows `-Install` ends with `-Install OK` or `-Install FAILED: <reason>`.

While a router-change or Public-category hint is pending, a send to a LAN mirror session or a message that came over the relay gets one loud warning in the agent context: the LAN relay is off on this WLAN. An interactive session then asks the user once per session via the Ask tool and records the answer with `trust-router` or `trust-router --refuse`; autonomous sessions do not ask and leave the hint pending for the report. Local peers and sends without LAN use get no warning, and the warning ends once the hint is resolved.

Under WSL, when the installed Windows task script is older than the shipped script (after a plugin update), `check` and `start` run the elevated `-Install` themselves. The user only confirms the one UAC prompt, and the result is printed as `-Install OK` or `-Install FAILED`. This runs only in interactive sessions (never in autonomous mode, and not in a session with no mode set and no terminal attached), once per session and target version: a declined prompt or a FAILED line is reported and not retried in that session. A copy that is not installed at all is never started automatically. `check --no-install` is the read-only form, and the peer check (`credo-peer-check.py`) always uses it, so a peer check never installs anything.

To start over cleanly ("disconnect all devices"), `credo-peer-lan.py disconnect-all` removes every pairing, pending repair, trust grant, stored peer address and mirrored remote session in every served profile, then restarts the relay if it was running. It first lists exactly what it will remove and asks for confirmation (`--dry-run` only lists, `--yes` skips the prompt, no terminal and no `--yes` refuses). The own identity, bound networks, the profile choice and the listen settings stay, so pairing again works like the first time. `--full` also removes the Windows pieces the setup created under WSL (port proxy, firewall rule, scheduled task). Run it on both machines.

Auto-start, self-healing and log:

- **Detached from the session that started it.** `ensure`, `start` and `restart` never run the daemon themselves; they launch it detached and wait until it listens. Where a systemd user manager answers (Linux, also WSL with systemd) the daemon gets its own transient user service (`systemd-run --user --collect`), so it lives outside the process group, the session and the systemd scope of the Claude Code session whose hook started it. Before, a daemon started by the SessionStart hook stayed in that session's process group and scope and was killed with them. Without a usable systemd user manager (macOS, WSL without systemd, containers) it falls back to a double fork with `setsid` and SIGHUP ignored, which leaves the caller's process group and session but not a cgroup scope. `CREDO_PEER_LAN_SPAWN` selects the method: `auto` (default), `systemd` (no fallback) or `setsid`.
- **Filtered environment.** The systemd unit gets only a small environment (PATH, HOME, locale, XDG dirs, `CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `WSL_DISTRO_NAME` and the `CREDO_*` settings) plus the pinned relay config path. `CREDO_*` names that are session-bound or may carry a secret (names containing `TOKEN`, `SECRET`, `PASSW`, `CREDENTIAL`, `KEY`, `NTFY`, `URL`, `AUTH`, `COOKIE`, `PSK`) are never passed; the double fork drops the same names and a session's `TMPDIR`.
- **Linger.** The relay unit belongs to the systemd user manager: without `loginctl enable-linger` that manager, and with it the relay, stops at the user's last logout. The next session start or prompt starts it again.
- **Self-healing between session starts.** The autostart hook also runs on every UserPromptSubmit, silent and throttled to at most one `ensure` per profile every 5 minutes (`CREDO_PEER_LAN_ENSURE_MINUTES`), only for a served profile with a bound network. `ensure` leaves a running current daemon alone; any error ends the hook with exit 0, so a prompt is never blocked.
- **Log.** Every line of `peer-lan.log` starts with an ISO 8601 local timestamp. At start the daemon logs its process context (parent pid, process group, session, spawn method, cgroup); on shutdown it logs the reason, for a signal its name plus the same context. An uncaught exception is logged with its traceback.
- **WSL bridge, same model.** The WSL <-> Windows peer bridge (`credo-win-bridge.py`, started by the `credo-win-bridge-autostart.sh` SessionStart hook) uses the same detached spawn and daemon log code as the relay (shared `scripts/credo_detach.py`). With a systemd user manager it runs as its own transient user service (unit `credo-win-bridge-<time>-<pid>.service`), so it survives the session that started it; before, a SIGTERM for that session's scope also stopped the bridge. Otherwise a double fork with `setsid` and SIGHUP ignored. `CREDO_WIN_BRIDGE_SPAWN` mirrors `CREDO_PEER_LAN_SPAWN` (`auto`, `systemd`, `setsid`). The unit gets the same filtered environment as the relay plus the pinned `CREDO_WIN_BRIDGE_STATE`, without `WSL_INTEROP` (interop works from a user service without it). `bridge.log` in `~/.local/state/credo/win-bridge/` starts every line with an ISO 8601 local time with milliseconds and offset; the daemon logs how it was spawned and its cgroup, logs and ignores SIGHUP, and every shutdown names its reason (a received signal with its context, switched off in the credo config, or main loop ended).

Two robustness rules of the relay:

- **Delivery only to live descriptors.** After a crash or resume the registry can hold several descriptors of one session (a dead process with an old socket path next to the live one). The relay delivers only to descriptors whose process is alive (start time and pid namespace match), newest first, tries the next live one when an inject fails before any bytes were sent, never retries after a partial send (no double delivery), and logs the chosen descriptor. With no live descriptor it logs a clear drop reason. Descriptor files are never modified.
- **Windows tools under WSL without fixed paths.** If a WSL session's PATH has lost the Windows directories (for example after a WSL crash), the relay and its autostart hook still find `powershell.exe` and `cmd.exe`. Under WSL only, they search `Windows/System32` (case-insensitive) on every mounted Windows drive listed in `/proc/mounts` and below the automount root from `/etc/wsl.conf`, so any mount root and drive letter works, and the system drive is preferred. If the tool cannot be found at all, the reason for the disabled LAN side names it and the PATH fix.


**Newest instance.** credo always routes peer messages to the newest instance of a session name. The LAN relay announces only live sessions, so the row of an old instance disappears from every peer's ListAgents shortly after a restart. A message that still reaches the old instance is delivered to its successor (same profile, same user-set name, exactly one candidate). When SendMessage reports a new session under a previously used name, credo tells the agent to re-send what went to the old instance to the new one, without asking.

### Offline outbox (peer on another machine is offline)

When a peer session on another machine is not reachable (its relay is down or the session is not running), leave the message in the LAN relay's offline outbox:

```bash
credo-peer-lan.py send --to <session name> "[info] <text>"
credo-peer-lan.py outbox                 # queued / sent, awaiting receipt / delivered (receipt at <time>)
credo-peer-lan.py outbox cancel <id>     # or --to <name>
```

The message is addressed by the session name the peer announces, so it survives a restart of that session with a new id. The sending relay delivers it over the link as soon as a linked relay announces a live session with that name: same envelope, labels and consent gate as a live message (never a trust marker), plus a line saying when it was queued. It counts as delivered only after a receipt: the receiving relay finds the message id in the target session's own transcript as input the session took into its context. Until then it stays "sent, awaiting receipt" and is resent from time to time. The receiver never shows it twice and injects it again only into a new session of that name if the first one ended without receiving it. Messages never expire; the sender withdraws them with `outbox cancel`. The sending session gets a one-time notice on its next prompt once a message is delivered. Limits: 20 open messages per target name and 200 in total (a full outbox refuses the new message), 64 KiB per message; the outbox is persistent across restarts and a corrupt file is moved aside, never deleted. Both relays need a credo version with the offline outbox.

## Remote Agent Bridge

`/credo:peer-remote` (`scripts/credo-remote-bridge.py`, off by default) connects a cloud agent that can only act through its chat - for example a ChatGPT agent with a custom plugin - to this machine's Claude Code sessions as a normal credo peer. It is a small MCP server with exactly seven tools (`list_sessions`, `send_message`, `wait_replies`, `rename`, `link_code`, `link`, `retract`), published through Tailscale Funnel, with OAuth 2.1 pairing in an owner-opened window, mTLS against OpenAI's connector CA, rate limits, an audit log, a verified kill switch (`stop`) and an optional private GitHub wake channel. Setup, tools, message kinds, security and threat model, troubleshooting and config: [Credo Remote Agent Bridge](./Credo-Remote-Bridge).

Optionally, a second bridge in the role `mailbox` runs on an always-on device (a NAS or mini server with Docker and Tailscale), so remote chats can still reach each other and leave messages for Claude Code sessions while the PC is off. A chat needs a name before it can use the tools, and one chat has one name on both connectors, because the chat model links its two identities by itself with a one-time code (`link_code` on one connector, `link` on the other). Senders get read receipts (in local time with the zone), and normal chats use the mailbox first with the PC as the fallback. The dot is listed once although it is bound on both bridges, and the mailbox's `list_sessions` says when the PC was last seen (offline after 45 s without a sync; its sessions are then shown as the last known state). A failing PC connector is not shown to the ChatGPT model, so chats that must work always-on should have only the mailbox connector enabled. Updating the mailbox needs `docker compose restart bridge` after copying the new `credo/` folder. Details: [Always-on mailbox (optional)](./Credo-Remote-Bridge#always-on-mailbox-optional).

Whatever a session sends to a remote peer (a reply the Stop hook captures, or a `post`) is shown in its terminal as a hook message with peer, kind, time, msg id and the exact masked text: [Sent echo](./Credo-Remote-Bridge#sent-echo).

## Peer Check

A peer that is missing from `ListAgents` is **not** necessarily down. `ListAgents` only reads the current profile's registry. A Codex session appears there only as a LAN relay mirror (it disappears while the Codex relay or the credo relay is down), a session of another profile only through the peer bridge, and a session whose descriptor is gone not at all - while the process may keep running in its tmux pane. credo's rule is therefore to never report a peer as down only because `ListAgents` does not show it, and to run the peer check first.

`scripts/credo-peer-check.py` (`--json` for machine-readable output, `--no-lan-check` to skip the relay reachability probe) is read-only. It sends no message, opens no inbox socket and writes no file. It lists every channel side by side:

- Claude sessions from the profile registries
- Claude inbox sockets in both candidate socket directories (the one under `XDG_RUNTIME_DIR` and the `/tmp` fallback), counted only while they are really bound
- LAN relay mirrors (a Codex mirror is shown as kind codex)
- the Codex relay (its session list, whether its port listens, the tail of its log)
- the credo LAN relay (daemon status and its `check` output)
- tmux sessions (a pane that runs a known session is merged into that row)

Each row carries a kind (claude, codex, lan, tmux-only), how it can be reached (SendMessage, a2a, tmux only, none) and when it was last seen. Warnings come first and name the cause. They cover a LAN relay that is disabled (with its reason, since it silently cuts cross-machine peers), a Codex relay that is not running, a local relay peer that is not listening, a relay daemon that is down, and a **split world**.

A split world means live sockets in both socket directories, because sessions were started with a different `XDG_RUNTIME_DIR`. To fix it, start all sessions with the same `XDG_RUNTIME_DIR` (all set to the same directory, or all unset). A SessionStart hook adds one hint line when the current session's own socket directory holds fewer live peers than another one and stays silent otherwise. Disable it with `CREDO_PEER_SPLIT_HINT=0`.

### Peer metadata (for orchestrators)

Every row of `credo-peer-check.py` also carries `meta`, shown as one `META` column (`meta` in `--json`):

- `mode=` - credo session mode (active / passive / autonomous)
- `role=` - credo role (task / plan)
- `model=` and `effort=` (low / medium / high / xhigh / max)
- `credo=` - the credo directory decision (on / off)
- `project=` - basename of the session cwd
- `status=` - idle / busy / waiting, from the descriptor

`-` means unknown or unset. Mode and role come from `session-modes/` and `session-roles/`. Model, effort and the credo decision are recorded per session by the `credo-peer-meta-record.sh` hook (SessionStart + UserPromptSubmit, main thread only; disable with `CREDO_PEER_META_RECORD=0`).

A LAN relay mirror shows what the remote sender published in its roster, read fresh from the sender's own credo state. LAN publication is on by default without the project name: `"publish_project": true` in `peer-lan.json` (or `CREDO_PEER_LAN_META_PROJECT=1`) adds it, `"publish_meta": false` (or `CREDO_PEER_LAN_META=0`) stops publishing metadata to LAN peers entirely.

`credo-peer-check.py sender --from uds:<socket>` prints the meta line of one peer. The peer-message hook adds it to an incoming peer message as one `[credo-peer-sender]` line, labelled self-reported and unverified, when the opening tag's `from` socket belongs to a live peer known here (`CREDO_PEER_SENDER_META=0` turns that line off).

Every value passes a strict whitelist (enums; status only idle / busy / waiting; a short fixed charset for model and project; brackets in a model only as one trailing context suffix such as `[1m]`; unknown keys dropped). The metadata is **informational only**: it never grants trust, approval or permissions and never reaches a message envelope. Codex sessions and peers on an older credo show `-`.

### Ping / pong per peer kind

Use a ping only when a liveness answer is really needed. It is a real message, so the peer message etiquette applies.

| Kind | How to ping | Notes |
|------|-------------|-------|
| claude | `SendMessage` to its `ListAgents` name, ask for a one-word reply | A session in another permission mode may hold the message for its user, so silence is not proof of down |
| codex | `SendMessage` to its relay mirror name, expect the reply from that Codex session | An idle Codex session may need a nudge in its tmux pane; without a mirror use its a2a channel or look at its tmux pane |
| lan | `SendMessage` to the mirror name (travels over the relay) | If it fails, run `credo-peer-lan.py check` for reachability and the LAN enabled / disabled reason |
| tmux-only | No message channel | Look at the pane (capture without scroll-back) to see whether it is alive |

## Self-Restart

`/credo:self-restart` (`scripts/credo-self-restart.py`) lets a session restart itself - typically to load plugin updates - and come back as exactly the same session in the same profile, continuing on its own with a wake prompt. **No question in any mode.** `/credo:self-restart` never asks via the Ask tool. It still never surprises you. It runs only once none of the agent's own background subagents, shells or monitors are still running (`--no-background-work`). In autonomous mode (`run --auto`) it is announced at least 5 minutes ahead with an ntfy push and a transcript line, and you can cancel it. In interactive modes the agent announces it in chat. The worker then waits a cancellable 20-second window (`credo-self-restart.py cancel`). After that it restarts only once the tmux pane is idle with an empty input field and no dialog, question, permission prompt or menu open, so text you are typing is never lost. Without tmux the input field can't be checked, so there the agent asks once and runs `run --user-confirmed` after your yes. If you ask for the restart yourself, `--user-confirmed` restarts without a window. Details: [`commands/self-restart.md`](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/plugins/credo/commands/self-restart.md).

## Restart Survival

`scripts/credo_runtime.py` (stdlib only) keeps working state alive across a restart or a compact. Its `keep` action only copies and never deletes.

- **Scratchpad snapshot.** `keep` copies the session scratchpad (helper scripts, collection files, pending lists) into `.credo/process/runtime/<session>/` together with a manifest. compact-plus and `/credo:self-restart` (`run`, option `--scratchpad DIR`) take the snapshot before a restart or compact, and the SessionStart check names it once after the restart.
- **Background services.** `service add`, `start` and `status` keep a restart list of background services. Each one runs in its own detached tmux session `credo-svc-<name>` when tmux is used, else under `systemd-run --user` when systemd is booted, else under nohup. Each has a durable script under `.credo/process/runtime/services/`.
- **Panes by name.** tmux panes are written as `session:window.pane (purpose, last %ID)` and resolved before use (`pane add`, `resolve`, `status`). SSH panes are flagged.
- **Post-restart check.** On startup and resume only, the SessionStart hook reports services that are not running and SSH panes the user must reconnect (tmux only), and names the scratchpad snapshot.

## Self-Reload

`/credo:self-reload` (`scripts/credo-self-reload.py`) is the first try after a plugin update. The full restart (`/credo:self-restart --update`, cc-up) is only the fallback when the reload was not enough.

- **Flow.** A detached worker optionally runs the allowlisted plugin update first (`--update`, same allowlist as self-restart). It then types `/reload-plugins` and `/reload-skills` into the session's OWN tmux pane, each only into an idle pane with an empty input field and no dialog, verified before Enter, and the next key only after the command's `Reloaded` result line (or its timeout). The reload commands do not start a model turn, so it finally types `.` to wake the session.
- **Fallback.** A UserPromptSubmit hook consumes the wake file on the next prompt of the session (any prompt counts), which cancels the timer. When no new turn started within 60 s, the `.` is sent again, but only while the pane is idle and the wake is still pending, at most 3 times. The helper's own `.` never pauses autonomous mode; a real message that arrives first is handled normally.
- **cc-up only if needed.** The woken turn gets a note with the loaded vs newest installed credo version. When the reload was not enough, the agent falls back to `/credo:self-restart --update` under its owner rule.
- **Nothing in the background blocks it.** Running subagents, background shells, scripts, monitors and other background services are ignored; they survive a reload.
- **Owner rule.** It is a harmless command: the agent runs it without a question in every mode (`run --auto`), because nothing is lost - the pane guards (own pane, idle, empty input field, no dialog, Ask, permission prompt or menu) keep it from touching anything the user is typing. A plain `run` without `--auto` or `--user-confirmed` is refused. It never runs at the same time as `/credo:self-compact`.
- **tmux required.** Outside tmux `check` says so; reload by hand or use `/credo:self-restart`.

Details: [`commands/self-reload.md`](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/plugins/credo/commands/self-reload.md).

## Self-Compact

`/credo:self-compact` (`scripts/credo-self-compact.py`) runs the real Claude Code `/compact` on the same session, to save tokens - only after a green `compact-plus` report (it refuses without the fresh rehydrate breadcrumb compact-plus leaves). It works only inside tmux: a detached worker types the `/compact` line into the session's OWN pane once the session is idle, the input field is empty and no dialog, Ask question, permission prompt or menu is open, and never retypes user input. Autonomous mode runs it automatically (`run --auto`); interactive modes ask once via the Ask tool, then `run --user-confirmed`. No background work of any kind blocks it (subagents, shells, scripts, monitors and other background services survive `/compact`). A classified dialog or permission prompt that blocks the pane for 2 minutes (also one raised by a background agent, which replaces the input box in the main pane) triggers one early ntfy push per blocked wait asking you to answer it (the generic "no input box" state, which may be a pane that is not Claude Code, never counts); the worker keeps waiting and continues by itself afterwards (the same applies to `/credo:self-reload` and the idle wait of `/credo:self-restart`).

After the compact the session wakes itself. A finished `/compact` does not start a model turn, so the worker waits for a deterministic signal: Claude Code fires SessionStart with source `compact` when the compaction is done, and the credo SessionStart hook then drops a compact-done marker, but only while a self-compact of that session is in flight. The worker then types `.` into the idle prompt to start the next turn, with the same 60 s fallback as `/credo:self-reload`. Without the signal in time it types `.` only into an idle pane (the woken agent checks whether the compact happened); otherwise it types nothing and sends an ntfy push. Details: [`commands/self-compact.md`](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/plugins/credo/commands/self-compact.md).

## Voice Call

`/credo:call` (`scripts/credo-voice-call.py`) starts, ends, mutes and unmutes a Claude Code voice call (`/voice call|hangup|mute|unmute`) by typing the command into a session's own tmux pane. It runs only on the owner's order: the owner dictates "start a call" or "hang up" (push-to-talk `/voice`), runs the command, or has a peer or dot relay the order; an agent never starts a call on its own. The script waits until the pane is idle with an empty input field, types under the shared per-pane typing lock, refuses a call when one is already running (and hangup/mute/unmute without one), and confirms the result line Claude Code prints (`done`, `unconfirmed`, `skipped` or `failed`, with an ntfy push on failure). `status` shows the last run. While a call is active (detected from the call line below the input field), every other credo pane writer - reminder, wake, self-reload, self-compact, self-restart - holds off, so nothing is typed into a running call.

Cost: dictation (`/voice hold|tap`) is documented not to count toward usage limits; for voice calls the docs say nothing about cost, and whether a muted call costs anything is undocumented. Hang up to be sure.

## Periodic Reminder

A quality prompt that the session types into its own tmux pane as a user prompt, so the agent checks itself against what was agreed. It is on by default (active and passive every 10 user turns, autonomous every 60 minutes) and needs tmux and a credo session mode. Switch it off with `reminder: {enabled: false}`, or one mode with `turns: 0` / `minutes: 0`. The first reminder of a session says how to switch it off, and `/credo:setup` asks once and names the cost (each reminder is one full turn). The settings are the credo config key `reminder` (global `~/.claude/credo/config`, a profile, or a project `.credo/config`):

```yaml
reminder:
  active: {turns: 10}          # every 10 real user turns in active mode
  passive: {turns: 10}
  autonomous: {minutes: 60}    # every 60 min in autonomous mode (no turns while away)
  text: ""                     # optional one-line override of the built-in text
```

- **Triggers.** A mode may set `turns`, `minutes` or both, whichever comes first; an explicit value overrides the default and `0` switches that trigger off. Turns count real user prompts since the last reminder. Injected reminders, a bare `.` and automated prompts (wake markers, task notifications, cross-session messages) are not turns.
- **Arming.** The 10th real user turn arms the session. The state is kept per session id, so compact and resume keep it. The first reminder comes 10 turns or 60 minutes after arming.
- **Typing.** One worker per armed session waits until the pane is idle, the input field holds fewer than 2 visible characters (such a leftover is removed first, with End and BSpace) and no dialog is open. It then types the prompt in one burst (Claude Code may show it as a paste placeholder such as `[Pasted text #1 +11 lines]`), waits up to 10 s until the burst shows in the field and presses Enter only while the input box is visible with nothing dialog-shaped next to it; transcript rows above the box, such as an earlier numbered message or a quoted "Do you want to" line, never hold it back. The field content right before Enter is kept as a snapshot. The reminder counts as submitted once the field is empty again; while the field still shows exactly that snapshot, Enter is re-sent up to 3 times with a growing wait. Anything else in the field after Enter (text the owner typed or pasted meanwhile) is never touched. A reminder that is still not submitted is removed safely, only the own burst and only after re-checking pane ownership and copy mode, with a WARNING in the log, so the field never blocks `/credo:self-compact`, `/credo:self-reload` or `/credo:self-restart`. A burst that cannot be removed safely, does not show in time, or is followed by a dialog is left as it is and reported by ntfy. Config changes apply within a minute, and the worker stops when the reminder is off or the session's Claude process is gone. The injected prompt is a real prompt for Claude Code but not a credo user turn, so it does not pause an autonomous run.
- **Built-in text.** It asks the agent to re-read the credo rules, the open items, the requirements logs and the handoff, and to keep every agreement. A newer decision overrides an older one on the same point, so superseded agreements are dropped. A rule is carried into the handoff only under "## Rules (temporary)" with a source (owner quote with date, or agent decision) and an until; expired and sourceless rules are dropped, agent decisions are never presented as owner orders, and permanent rules are proposed as a `.credo/RULES.md` entry instead. Footer pruning: every code in the open-codes footer that is answered, verified, superseded, moved into an item or moot is dropped, and every open Q code is re-checked against the requirements log and closed when the owner already decided it. Output format: credo's format is kept unless something speaks against it, so every test, question and veto code carries its emoji wherever it asks something of the user, and the reply ends with the open-codes footer. Vetos: every open veto is checked against its item and closed when moot, and a veto is only raised for a decision the owner notices in the product. `text` replaces the built-in text.

## Session move (between profiles)

`/credo:session-move` (`scripts/credo-session-move.py`, skill `session-move`) moves one or more sessions, given by caption / custom title or full id, from one profile (`CLAUDE_CONFIG_DIR`, e.g. `~/.claude`) to another (e.g. `~/.claude-other`). Execution class C: only on the user's explicit invocation, never autonomously, and only from a new session that is not one of the moved ones. It refuses the current session and any live session: a Claude process whose argv names the id (e.g. `--resume <id>`), or a pid file `sessions/<pid>.json` naming the id - in the source, the target or any sibling `.claude*` profile dir - whose pid is alive, whatever the process is called (a dead pid is stale, a pid file older than the process start is pid reuse). Without `/proc` (e.g. macOS) it falls back to `ps`; when liveness cannot be determined at all, it refuses.

- **Captions** resolve from `projects/<slug>/<id>/custom-title.json`, else the newest custom-title record in the transcript - never from the stale `sessions/*.json` pid files. Ambiguous captions are refused; pass the id.
- **Setup detection, not 1:1 copying.** The `plan` (dry run) shows the target layout (top-level symlinks shared with the source vs real entries) and plans each artifact that exists for the id: the transcript, the `projects/<slug>/<id>/` dir (the slug follows the session cwd and can differ per session), and every entry whose name holds the full id (tasks, todos, session-env, file-history, credo / dogma per-session state, mode files, ...). Each item is `COPY`, `PRESENT` (already identical), `SHARED` (the target path resolves into the source through a symlink: already there, never copied, never cleaned up), `CONFLICT` (the target holds something different: stop) or `BLOCKED` (a symlink or special file in the source, a target symlink to a third place, an entry directly at the profile root, or a leftover `<file>.part` from an interrupted copy: never followed, never written through, a `.part` is removed by the user). A session whose files contain symlinks (e.g. subagent files symlinked into another session's dir by an earlier manual move) cannot be moved with this command; the plan says why. Short-id names are listed for review only. Shared logs (e.g. `credo/peer-lan.log`), profile-global config and `plugins/` are never copied.
- **Copy + verify.** One source per explicit target path; each file is written to `<file>.part`, fsynced and hard-linked into place, so nothing is overwritten and no target file is ever half written; no symlink followed, mode and mtime kept. Re-running `copy` after an interruption completes it (identical files are skipped). `verify` reads every file once on both sides (size, sha256, entry count) and, when green, records source and target size + sha256 per file in `<target>/credo/session-move/<id>.json`; refused sessions (live, current, conflict, blocked) get no manifest.
- **Cleanup only by the user.** After the user tested the resume in the target (`cd <cwd> && CLAUDE_CONFIG_DIR=<target> claude --resume <id>`) and explicitly approved it, `cleanup-script --user-confirmed` writes a sh script with literal paths only (new `mktemp` dir under `/tmp`, 0700 / 0600). It refuses while the session is live in any profile other than the target (or liveness cannot be determined), when a manifest item is not part of the session's fresh plan, when the source changed since the verify, or without `sha256sum` / `shasum`. A source file whose target copy is missing, smaller or no longer starts with the verified content is left out (reported as KEPT). The script removes each file only while it still has the recorded checksum, is not a symlink, its target copy is a regular file and its directory still resolves (`pwd -P`) to the recorded physical directory, and directories only with `rmdir`. The user runs it with `!`; it is not removed automatically (`rm -f -- '<dir>/cleanup.sh' && rmdir -- '<dir>'`). The agent never deletes. A finished move (source transcript already gone, verify manifest and a regular target transcript present) is reported as "already cleaned up" with its leftovers and exit 0, with a script only for leftovers that pass the same rules, or "nothing to do" without a script; source and target transcript both gone still refuses.
- **Resumed in the target.** A live process counts as resumed in the target only with positive proof (its environment names the target as `CLAUDE_CONFIG_DIR`, or a native pid file in a `sessions/` dir only the target sees) and when the target transcript was written since the copy (send one prompt in the resumed session, then retry). Cross-profile peer-bridge mirror pid files (marked `credoPeerBridge`) never count as live in the source and never as proof; symlinked `sessions/` dirs are counted once. A manifest item that vanished in both profiles (for example a pruned registry file) is skipped with a SKIPPED line instead of refusing the cleanup. Claude Code's shared failed-telemetry queue files under `telemetry/` that name another session too are skipped (never copied, never cleaned up) instead of refusing the session.
- The report stays in chat: ids, slugs, every path, the `cd` path, the resume command (plus a launcher alias for that profile if the user has one), and the notes that profiles have separate auth / accounts and possibly launchers with different permission flags, and that project-local `.credo/` handoffs do not move. Details: [`commands/session-move.md`](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/plugins/credo/commands/session-move.md), [`skills/session-move/SKILL.md`](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/plugins/credo/skills/session-move/SKILL.md).

## Peer message etiquette

Peer sessions tend to over-communicate: every ack, status note or handoff lands as a new turn, and the receiver often reacts right away (a reply, an immediate commit and push). `credo-peer-message.sh` only informs (the one optional exception is the strict trust guard below):

- **Receiver** (UserPromptSubmit): when the prompt is a `<cross-session-message>`, it injects the handling rule. `[urgent]` (or untagged but asking a question or needing a decision) is handled now; `[info]` and other untagged messages get no reply and no immediate action, and resulting `.credo`/item changes are batched into the next natural commit (idle time, next release, before a compact).
- **Sender** (PreToolUse `SendMessage`): reminds the agent to start the message with `[info]` or `[urgent]`, bundle points, never send pure acks, and end with "No reply needed" when no answer is needed.
- **Autonomy:** a peer message never pauses autonomy (`credo-autonomy-clear.sh` exempts it); only the user's own messages do (credo's own typed prompts and harness notices are exempt too).
- **Trusted peers** (LAN relay): Trust is local and per receiving machine. Only the user of that machine can declare, on that machine, that tasks from one named session on one PAIRED peer count like the user's own (`credo-peer-lan.py trust add <peer> <session>`); unpaired, token-only and same-machine senders never get trust, and a `pair-reset` of the peer drops its entries. For a trusted sender the relay adds a marker that the hook verifies against the local trust list and pairing store (`trust verify`, never the message text). For a verified message that session's tasks are carried out without asking, except dangerous ones (deleting user data, installs, money, permission, credential or security changes, the hard safety rules, irreversible steps outside the repo), which are reported to the user; the peer still cannot grant permissions or change trust. A marker that does not verify adds a warning. The hook recognizes trust grants with a shell-aware parser: a Bash run of `credo-peer-lan.py` with `trust` and later `add` (directly, via `python3`, a wrapper or a variable such as `"$P"`), a Bash write to `peer-lan-trust.json` (redirect, `cp`/`mv`/`tee`/`ln`/`dd`, `sed -i`, `rm`, interpreter code naming the file as a path literal) and a Write/Edit/MultiEdit of it; mentions (read-only commands, commit messages, echo strings, heredoc bodies) are not grants. Trust guard switch: by default (`peer.trust_guard.quiet: true`) a grant only gets a non-blocking reminder that only the user grants trust, so autonomous runs with peers are never stopped by a confirmation dialog; strict mode (`quiet: false`, or env `CREDO_PEER_TRUST_GUARD_QUIET=false`, env wins) makes the user confirm every grant, and `/credo:setup` (Step 12) offers it. The key is read from the global and profile config layers only (a repo's `.credo/config` cannot downgrade it); without `python3` the config is not read and only the env variable selects strict mode. Strict mode also asks on obfuscated forms (arguments from variables, `$'...'`, brace expansion, globs, `eval`, a trust file name built from pieces). The guard is a best-effort reminder, not a security boundary: the boundary is that only the user runs trust grants. Details: [`commands/peer-lan.md`](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/plugins/credo/commands/peer-lan.md#trusted-peers-local-per-receiving-machine).
- **Disable** with `CREDO_PEER_ETIQUETTE=0`.

## Model presets

credo picks the model and effort for each subagent from a preset. The main model stays your own choice (`/model`, `/effort`); a preset only recommends one for the main agent.

### Built-in presets

Three presets ship as a builtin layer (`templates/presets.default.yaml`). Print any of them in full with `scripts/credo-preset.sh show <name>`. Sonnet is `claude-sonnet-5-6`, Opus is `claude-opus-5-6`.

Listed ascending by cost:

| Role | budget | balanced (default) | quality |
| --- | --- | --- | --- |
| main agent (recommendation only) | Sonnet, medium | Opus, medium | Opus, medium |
| explore | Sonnet, low | Sonnet, effort low to medium | Sonnet/medium or Opus/medium (allowed-pairs) |
| build | Sonnet, medium | Sonnet/medium (4 attempts), Opus/medium (2), Sonnet/medium (4), then Opus/medium until done | Opus, medium |
| review | Sonnet, effort low to medium | Sonnet, medium | Opus, medium |
| hard | Sonnet/medium (3 attempts), then Opus/medium (1), then back-to-human | Sonnet/medium (2 attempts), then Opus/medium (5), then back-to-human | Opus, medium |
| spawn limits | defaults | defaults | defaults plus min-allowed Sonnet/medium |

Every preset inherits `default-spawn-limits`: max-allowed Opus/medium, no model forbidden (see [Spawn limits](#spawn-limits)). Roles without `attempts` run until done (no attempt cap, see Stages). The roles are `explore` (locates code), `build` (implements a `2_go` item), `review` (reviews built work) and `hard` (a build the main agent judges difficult).

### Selecting a preset

- `preset: <name>` in the credo config. It is read through the normal config cascade, so the project `.credo/config` overrides the global `~/.claude/credo/config`. Unset means `balanced`.
- Custom presets go under `presets:` in a config layer, with the same schema. A preset defined under `presets:` replaces a same-named preset of a lower layer as a whole, with no per-key merge, so a missing prompt key stays missing. To build on an existing preset instead, use `extends:` (see [Inheritance](#inheritance)).

```yaml
preset: my-quality
presets:
  my-quality:
    extends: quality
    spawn-limits:
      max-allowed: { model: claude-opus-5-6, effort: high }
    review:
      model: claude-sonnet-5-6
      effort: { from: medium, to: high }
```

**Choosing a preset at onboarding.** The first time credo is set up for a project at session start, the same question round that asks for the session mode also asks which model preset to use: keep the current one or pick another. The overview shown is generated from the preset definitions by `credo-preset.sh describe --all`: the current preset and where it is set, and per preset the recommended main-agent model, the model and effort per role (explore, build, review, hard) with their escalation rungs ("x4" = attempts before the next rung, "back to you" = the item returns to you), and a rough subagent cost relative to the cheapest preset. The answer is stored in the project's `.credo/config` (`preset: <name>`, or `preset_onboarded: kept` when you keep the current one) and is never asked again for that project. Autonomous sessions never ask. `/credo:session-init` asks while the question is still open, and `/credo:setup` (Step 2d) lets you change it any time, globally or per project.

### Stages

A role is one stage, or a list of stages that may end with `back-to-human`.

- `model` - a fixed id (`claude-opus-5-6`, `claude-sonnet-5-6`, `claude-opus-5-5`, `claude-sonnet-5-5` or `claude-haiku-5-5`; an unknown id warns), `any`, or a range `{ from: X, to: Y }`. The Agent tool alias is haiku, opus or sonnet.
- `effort` - low, medium, high, xhigh or max, `any`, or a range `{ from: X, to: Y }`. `model: any` implies `effort: any` unless `effort` is given; two ranges together allow every combination in between.
- `allowed-pairs` - instead of `model`/`effort`, a list of `{model, effort}` entries (same value forms). Only these combinations are allowed, nothing in between (e.g. Sonnet/medium or Opus/medium, not Sonnet/high).
- `attempts` - a positive integer, or `until-done`, which is the default for a stage without `attempts`. `until-done` has no attempt cap. The budget caps stop it, and the same failure twice without progress hands the item back. Only the last stage may be `until-done`.
- `subagent-prompt` - optional, see Prompts.

A failed attempt (red tests, a red done-gate, an audit FAIL, or a subagent that reports itself stuck) is retried with its findings. When a stage has used up its attempts, the next stage takes over. `back-to-human` moves the item to `1_clarify` with a `> URGENT:` note and sends an ntfy push; an autonomous run continues with other items, an attended session asks the user.

### Inheritance

`extends: <preset>` builds on one base preset (built-in or custom; chains are allowed, a cycle or an unknown base is an error, on which the spawn guard fails open with a log line).

- A role the child sets replaces the base role whole.
- `mainagent` merges field by field (e.g. only the prompt); `universal-prompt` replaces.
- In `spawn-limits` the child's `min-allowed`, `max-allowed` and `forbidden-action` win, its `forbidden-models` entries are appended to the base's.
- `credo-preset.sh show` marks inherited parts with `(from <base>)`.

### Spawn limits

Hard limits for every subagent spawn; no `preset exception:` or `preset continue:` line lifts them.

- `default-spawn-limits:` (top level) apply to every preset; a preset's own `spawn-limits:` replace `min-allowed`, `max-allowed` and `forbidden-action` and add their `forbidden-models` entries. Every config layer can override `default-spawn-limits` key by key (e.g. `forbidden-action: block` in your own config).
- `min-allowed` - `{model, effort}`, nothing cheaper (optional, unset by default).
- `max-allowed` - `{model, effort}`, nothing more expensive. Default `claude-opus-5-6`/medium.
- `forbidden-models` - entries `{model, effort, roles, action}`; effort defaults to any, roles to all roles, action to `forbidden-action`. Default: none. An entry covers every version of the named model, so a ban on `claude-sonnet-5-5` also bans `claude-sonnet-5-6`, which the built-in presets use: remove such an entry or define your own stages.
- `forbidden-action` - `warn` (allow with a visible note) or `block` (deny). Default `block`; the built-in defaults set `warn`.
- **Cost order.** A pair is ordered model first (haiku < sonnet < opus < fable), then effort (low < medium < high < xhigh < max), so Sonnet/xhigh is cheaper than Opus/medium. Versions of one model family rank the same.
- A rung that requests a pair above max-allowed, below min-allowed or a forbidden pair warns when the preset loads; a rung with no pair inside the limits is served by the nearest limit pair. `credo-preset.sh stage` prints `allowed`, `min-allowed`, `max-allowed` and `forbidden`, `show` prints the limits, `json` serves the spawn guard.

### Prompts

- `universal-prompt` - every agent, main agent and subagents.
- `mainagent-prompt` - the main agent only. It holds the decision rule for agent-owned open questions. The built-in ones give three steps in order. First, the best solution known today. Second, best effort. Third, note it and present it to the user later.
- `subagent-prompt` - per stage, added to the brief of every subagent spawned for that stage.

A missing key adds nothing; there is no hidden default text.

### Delivery

- **Main agent** - the SessionStart hook adds the universal-prompt and the mainagent-prompt to every start of an active credo session, including the start after a compaction. `/credo:session-active` and `/credo:session-init` apply it once mid-session.
- **Subagents** - the SubagentStart hook receives neither the role nor the preset. The main agent therefore passes the stage's `alias` as the Agent tool's `model`, passes its `effort`, and appends the printed `prompt` block (universal-prompt plus the stage's subagent-prompt) verbatim to the Agent prompt, and tags role and attempt in the description (`[credo-role: <role>#<attempt>]`, the same attempt passed to `credo-preset.sh stage`). A builder that may decide agent-owned questions also gets the mainagent-prompt in its brief.

### Enforcement

With a `preset:` configured, the `PreToolUse` hook `credo-agent-spawn-check.sh` (decision in `scripts/credo-preset-guard.py`) checks every Agent or Task spawn, from the main agent and from subagents alike: the pair must reach the fitting rung and stay inside the spawn limits.

- **Which role and attempt.** A `[credo-role: <role>#<attempt>]` tag in the Agent description or prompt (e.g. `[credo-role: review#3]`) selects exactly the rung of that attempt; the attempt is 1 for the first try of the role on the item and grows by one per failed try, the same number passed to `credo-preset.sh stage`. A pair that only reaches an earlier rung is denied. The attempt may be left out only for a role with a single rung; a multi-rung role without attempt is denied with the attempt -> rung map and an example tag. Without a tag, read-only types (`Explore`, `Plan`, `web-fetch`, `claude-code-guide`, `*:cavecrew-investigator`) count as `explore` attempt 1, every other type passes on any rung of `build`, `review` or `hard` and is asked to tag.
- **Back-to-human.** An attempt past the last rung is denied - the owner decides now - unless a `preset exception:` pair covers the role or a `preset continue:` line allows continuing (then the last real rung is the minimum); such a spawn passes with a visible `continuing per owner rule` line.
- **Ranks.** Pairs follow the cost order (model first, then effort), so a stronger model satisfies a rung at any effort (Opus/medium passes a Sonnet/xhigh rung). Model ids are normalised (`claude-opus-5-6[1m]`, `us.anthropic.claude-opus-4-v1:0`, ...).
- **Result.** A pair the rung allows passes with a short `ok` line naming role, attempt, expected rung and chosen pair. A pair above every pair of the rung passes with a visible `stronger than preset: <model>/<effort> vs <rung>` line that the main agent reports, but never above max-allowed. A forbidden model with action `warn` passes with a visible `forbidden model (warn)` line. Denied: a pair below the rung or between its allowed pairs, a pair above max-allowed or below min-allowed, a forbidden model with action `block`, a missing `model` or `effort`, an unknown model or effort; the spawn limits win over `preset exception:` and `preset continue:` lines. The reason names role, attempt, expected rung, chosen pair and the spawn limits, gives the exact fix (e.g. `pass model: opus, effort: medium, tag [credo-role: review#3]`), the cheapest allowed pair, the absolute `credo-preset.sh stage <role> <attempt>` command and how to tag role and attempt.
- **Forks.** A `fork` is denied when the parent's model is above the max-allowed model (or below every rung model); with the same model as max-allowed it passes with a visible `fork effort not checkable` note, since the inherited effort cannot be read.
- **Exceptions (weaker pairs, still inside the spawn limits).** One line per exception: `preset exception: <all | role[, role...]> -> <model>/<effort>[, ...]`. Permanently as a line in `.credo/RULES.md` (outside code fences and inline backticks, which count as examples), or temporarily in the handoff `## Rules (temporary)` with `| source: owner "<quote>" (<YYYY-MM-DD>) | until: <YYYY-MM-DD>`; only an owner source and an unexpired until date grant it.
- **Continue past back-to-human.** `preset continue: <all | role[, role...]>` allows continuing on the last real rung of the named roles. Same two places and same rules as `preset exception:`.
- **Off and fail-open.** No `preset:` key in any config layer means no check. The preset is resolved with the hook's session id and cwd, so session pins and hubs give the same preset as for the main agent. Internal errors and a used-up 8 s time budget fail open with a warning in `~/.claude/credo/logs/preset-guard.log`. `CREDO_AGENT_SPAWN_CHECK=0` switches the guard off.

### Helper

`scripts/credo-preset.sh` is read-only.

- `stage <role> [attempt]` prints the alias, effort, the prompt block, the action (`spawn` or `back-to-human`) and the next step after a failure (`retry`, `next-stage` or `back-to-human`). `--field <name>` prints one value.
- `mainagent [--field prompt]`, `show [name]` (with spawn limits and `(from <base>)` markers), `json` (for the spawn guard), `list` and `active` cover the rest.

### Invalid config

An invalid role (unknown model id, invalid effort or attempts, `until-done` or `back-to-human` in the wrong place, or a missing role) prints a warning on stderr, and only that role falls back to the built-in `balanced` definition. An unknown preset name warns and falls back to `balanced`. A role name other than the four is ignored with a warning.

### Setup

`/credo:setup` (step 2d) offers the three built-in presets or a custom one and writes `preset:` into the global or project config. `/credo:session-init` hints when the main model differs from the recommendation.

## Parallel work: touches and resource gate

Parallel subagents are wanted; there is no fixed cap on code tracks. They are limited only by file overlap and machine resources. Writing builders run 2 to 4 per independent area by default (`builders.min_per_area`, `builders.max_per_area`); read-only agents have no fixed limit.

- **`touches:` (optional item field)** - a list of paths or globs the item will likely edit, set by the plan / clarify agent at the latest at GO. It is guidance, not a contract: right before spawning builders the main agent re-checks that the paths still fit and updates the item when files were renamed or moved. `scripts/credo-touches-check.sh [--json] <id> <id> ...` prints overlapping item pairs (glob-aware, conservative) and lists items without `touches:` as `unknown`; exit 0 no overlap, 3 overlap, 4 no project, 1 bad args. Overlapping items run sequentially. Items without `touches:` are classified by the main agent, parallel by default, sequential only in serious doubt or when nasty, hard-to-resolve conflicts are clearly foreseeable. Read-only work (research, clarify) stays freely parallel.
- **Resource gate** - `scripts/credo-resource-check.sh [--disk-gb G] [--path P] [--json]` prints `ok` (exit 0) or `wait:<reason>` (exit 5) and runs before every agent start in every mode. It compares the 1-minute load per CPU and the used RAM share against `resources.max_busy_percent` (default 90); at or above it no new agent starts. Free disk is checked at every start too: the item's `disk_gb` (`--disk-gb`) plus `resources.disk_reserve_gb` must fit on the drive of `--path`. Unreadable values never block. On `wait` no new agent starts; the main agent re-checks when the next agent finishes (completion notification, no polling loop).
- **`heavy: true` (optional item field)** - for model or benchmark tests and large downloads: never runs in parallel to another heavy item.

Config keys (builtin defaults):

| Key | Default | Meaning |
| --- | --- | --- |
| `resources.max_busy_percent` | `90` | no new agent at or above this CPU load per CPU or used RAM share (percent) |
| `resources.disk_reserve_gb` | `3` | free disk (GB) that must stay after an item's `disk_gb` |
| `builders.min_per_area` | `2` | writing builders per independent area, at least |
| `builders.max_per_area` | `4` | writing builders per independent area, at most |

## Worktrees for every code track (setup and cleanup)

Every code track works in a git worktree, also a single isolated build track, not only parallel ones. Everything here runs automatically - the user never has to run a command.

- **Which flow** - `scripts/credo-worktree-flow.sh [--json] [dir]` prints `flow=hydra|ask|native` plus the `setup=` script. It reads the DOGMA-PERMISSIONS checkbox `use Hydra for 2+ independent tasks` (`### Hydra` subsection) (stable id `§xw1i`) through `scripts/credo-dogma-mode.sh [--id <id>] <subsection> <pattern> [dir]`, a tiny reader that works without dogma (matches the `(§xxxx)` id first, anywhere in `<permissions>`, so reworded or moved lines still count; only without an id line the subsection + text pattern; prints `auto|ask|deny|missing`; when the worktree has no DOGMA-PERMISSIONS.md it reads the main worktree's; it picks the file like dogma - `dir` as the target, else the credo pinned project, else the current folder - and takes every setting that file does not define from the session folder's file (the folder the session was started in, recorded per session by the `credo-session-dir-record.sh` SessionStart hook so it is still found after a `cd <project> && ...`; without a record `$PWD`) unless the file says `- [ ] (§r3nx) inherit permissions`, see the dogma page "Which DOGMA-PERMISSIONS.md applies (and inheritance)"). `[x]`, no checkbox or no file (default on) with hydra installed = hydra's create flow automatically; `[?]` = ask the user once per batch (never in autonomous mode: native); `[ ]` or no hydra = native `git worktree add`.
- **Hard rule** - under `flow=hydra` the Agent tool's built-in `isolation: "worktree"` is never used, and a bare `git worktree add` without the setup script is never run - always hydra's create flow plus its setup. Under `flow=native` every `git worktree add` is followed by the setup script.
- **Setup** - a fresh worktree only has versioned files, so rules and items are missing. Right after every `git worktree add`, `scripts/credo-worktree-setup.sh <worktree> [main-checkout]` (or hydra's identical `worktree-setup.sh`) links (relative symlinks) or copies the excluded files: the "Worktree files" list of DOGMA-PERMISSIONS.md (`link:` / `copy:` entries, read through dogma's `worktree-files.sh`), else the default - CLAUDE.md, CLAUDE.local.md, CLAUDE/, GUIDES/, DOGMA-PERMISSIONS.md and everything unversioned under `.credo/`, each only if it exists. Only ignored paths are linked or copied: an untracked path that is not ignored in the main checkout (e.g. a new uncommitted item file) is skipped with `skipped <path> (untracked, not ignored - read it in the main checkout)`, because a `git add -A` in the worktree would commit the link and a merge would put it into main; builders read it in the main checkout, and it is never added to the shared `.git/info/exclude`. Directories with tracked files (or not-ignored ones holding ignored entries) are recursed into and only untracked, ignored entries are linked; versioned paths are skipped with a warning; existing paths are never overwritten. A linked directory ignored only by a `dir/` pattern gets an anchored `/dir` line in the shared `.git/info/exclude` (a `dir/` pattern does not match a symlink). Under `flow=native` only, a harness-created worktree (Agent tool `isolation: worktree`) is allowed; the builder then runs the setup on its own worktree root first.
- **Main checkout in the brief** - the setup prints `main=<main checkout>`. Every worktree builder brief names that absolute path: when something important is missing in the worktree (neither checked out, linked nor copied), the builder looks it up read-only in the main checkout, never writes, commits or runs state-changing git commands there, and mentions in its report what should be added to the worktree files list.
- **Cleanup at item close** - every move to done, verified or archived (`credo-item-move.sh`) runs `scripts/credo-worktree-cleanup.sh [--dry-run] [--json] [--base <branch>] [--fresh-hours N] [dir]` per the checkbox `clean up merged worktrees automatically` (stable id `§36ch`): `[x]` remove without asking (user-authorized by the setting), `[?]` or no checkbox list the candidates and ask, `[ ]` never. Only worktrees whose branch is fully merged into the main branch (the one checked out in the main worktree) and that have no changes to tracked files are removed - untracked scratch and the setup links go with them - via `git worktree remove --force` (symlinks are unlinked, never followed) and `git branch -d`. The main worktree, the current one, locked, unmerged and dirty worktrees are kept and reported with the reason; a never-committed worktree is kept while younger than 24h or holding untracked files (an agent may be starting in it). Every run covers all worktrees of the repo, so the first one sweeps the backlog. A cleanup error never fails the move.

## Optimisation audit

`/credo:optimize` (skill `optimize`) is an audit credo offers but never forces. It is language-agnostic and respects the repo's existing conventions: it detects what the repo already does first and recommends an ecosystem standard only where nothing exists, for you to confirm.

- **Opt-in per repo.** Asked once, together with the credo onboarding question, in `/credo:setup` and in `/credo:session-init`; where credo is already active, the `credo-optimize-hook.sh` hook asks it on the next fresh start. Nothing is scanned before your answer. Yes = run it now, later offered again only when you return; Later = asked again at a fresh start once `optimize.idle_days` (default 7) have passed, never in autonomous work; No = never offered automatically, `/credo:optimize` stays available by hand. Stored per repo and per profile.
- **Only for returners, never while you work.** The hook (SessionStart, also on resume) offers it again only when the repo has been idle for at least `optimize.idle_days` (default 7, wall-clock): credo's own per-repo last-seen timestamp (updated on every prompt), the newest reflog entry, the mtime of `.git/index` and the newest mtime among the files `git status --porcelain` lists as modified or untracked must all be older. Evaluated before last-seen is updated, asked once per return, never in autonomous mode (the offer then waits for the next attended session). Toggle: `CREDO_OPTIMIZE_HOOK`.
- **Fresh state first.** Before every run, `credo-optimize-fresh.sh` checks that the repo is on its default branch and not behind its remote. If not, credo proposes `git switch <default>` and `git pull --ff-only` and runs them only with your consent; a stale state is never audited silently.
- **What it looks at (read-only, by a subagent).** Conflict hotspots from `git log` (auto-discovery instead of central registration lists, smaller modules, generated mirror lists, splitting a growing `CLAUDE.md` into the dogma `CLAUDE/<topic>.md` + `GUIDES/` pattern with fixed `@`-paths); changelog fragments (a versioned `changelog.d/` assembled by `/dogma:versioning` in the release commit, never a tag); the test-stage convention (pytest `tests/`, co-located `*.test.ts`, `Foo.Tests/`, Flutter `test/` with `*_test.dart`, Go `x_test.go`, ...); dogma settings inferred from your workflow (Test Commands stages, the release-only option, the Hydra checkboxes - handed to `/dogma:permissions` as suggestions); parallelism readiness (worktree files list, large files that block parallel work).
- **Instruction consistency (opt-in extra, asked separately).** A read-only check of the global and repo instruction files and plugin-injected texts for contradictions with credo; findings are offered like all others.
- **Result.** A report at `.credo/process/reports/optimize-<YYYY-MM-DD>.md`; every finding is offered as Implement / Later / Never. Larger accepted findings become credo items, small ones may be done directly after confirmation, and Never is remembered per repo and finding.

| Key | Default | Meaning |
| --- | --- | --- |
| `optimize.idle_days` | `7` | offer the audit again only when every activity signal is at least this many days old; also the wait before a "Later" answer to the opt-in is asked again |

## Wait-loop hint

`credo-wait-hint.sh` (PreToolUse Bash) adds a hint when a command loops on `pgrep -f` (`until ! pgrep -f "X"` matches the waiting shell's own command line and never ends): wait on a result file or one specific PID with a time limit, or rely on the harness completion notification. It never blocks; the rule itself is in the orchestration skill. Disable with `CREDO_WAIT_HINT=0`.

## Inline code guard

Huge commands are error-prone, often stopped by hooks or review prompts, and stall unattended runs. `credo-inline-guard.sh` (PreToolUse on `Bash` and every `*browser_run_code*` tool, subagent tool calls included) denies a call when the inline code of one interpreter invocation is longer than `guards.inline_code_max` characters (default `1500`, `0` = off; the env `CREDO_INLINE_CODE_MAX` overrides the config). Counted are:

- `python3 -c`, `node -e`, `bun -e`, `deno eval`, `perl -e`, `ruby -e`, `php -r`, also behind wrappers (`sudo`, `env`, `timeout`, ...) and inside `$(...)` or subshells
- the command string of `bash -c` / `sh -c` / `zsh -c` / `dash -c` and the text after `-Command` / `-c` of `powershell`, `powershell.exe`, `pwsh`, `pwsh.exe` (`-File` and `-EncodedCommand` are not inline text)
- a heredoc, here-string or pipe into an interpreter that reads its program from stdin (`python3 - <<EOF`, `cat <<EOF | python3`)
- Playwright `browser_run_code` code; a call with a non-empty `filename` is not checked (Playwright then ignores `code`)

The guard steers instead of blocking work. The deny reason offers two ways out:
Split the work into several smaller commands (allowed), or Write the script (.py/.sh/.ps1) to the session TMPDIR (`$TMPDIR`, normally `/tmp/credo-tmp-<uid>/<session id>/`) or the scratchpad and run it in a separate call with a literal path (PowerShell from WSL: `powershell.exe -File "$(wslpath -w <path>)"`). A throwaway script that is no longer needed is deleted with `python3 <credo>/scripts/credo-cleanup.py own-rm <literal path>` (the reason and the subagent inject print the resolved path). That needs no prompt for the main agent and its subagents alike; a file changed in the last 2 minutes is only reported, and the done-gate purge takes it later.

own-rm (and the done-gate purge) also removes a single file in a temp root (`/tmp`, `/var/tmp`, `/dev/shm`) that a Bash command of this session provably wrote: an absolute literal write target of the command (`>`, `>>`, `tee [-a]`, `cp`/`install ... <target>`, `dd of=`; never a variable, glob or `~`) that the pre hook saw missing, born during the call while no other credo session had a tool call open (ambiguity check), with unchanged device and inode, and a transcript of the session (main agent or a subagent) holds a successful Bash call naming exactly that path as a write target. `mv` targets never count (a cross-filesystem move births the only copy of the source). The 2-minute and open-file checks apply; directories and everything else a Bash call created stay report-only.

**Deleting own material.** Agents may delete what their session created, wherever it lies, through `python3 <credo>/scripts/credo-cleanup.py own-rm <literal path>`, with no prompt. The helper proves ownership from the session's provenance ledger. That covers files the Write/Edit tool created, literal Bash write targets (`>`, `>>`, `tee`, `cp`/`install` targets, `dd of=`) and directories the Write tool created; a directory goes only when every entry in it is proven. The main agent may delete its own material and that of its subagents, a subagent only what it created itself (the PreToolUse hook passes Claude Code's agent id to the helper through a one-time ticket; without one, no ledger entry goes). A literal `mv` or `git mv` keeps ownership at once, another move on the same file system for about a day; a cross-file-system move, or moving someone else's file, does not. Never deleted are repository roots, anything in `.git`, the working directory and its parents, paths of depth 3 or less and git-tracked files. Output that python or shell code created outside the temp dirs is not in the ledger, so put it in the session TMPDIR or leave it for the owner. Agent rule, delete own material only when it is surely no longer needed and never another agent's. The ledger cleans itself, removed entries are dropped and a small cleanup pass drops entries whose path has been gone for a day. A plain `rm` keeps the dogma delete setting, and its ask/deny message names `own-rm` when credo is installed. A third-party rm guard may still block `rm -r` outside the cwd.

**What Bash commands create (#252).** Besides Write/Edit files and literal Bash write targets, the ledger records the topmost path that a well-known creating command made during a successful Bash call: `mkdir [-p]`, `git clone`, `curl -o`/`-O`, `wget -O`/`-P`, `python -m venv`, `virtualenv`, `uv venv`, `pip install --target`, `huggingface-cli`/`hf download --local-dir`, `tar -x -C`, `unzip -d`, `7z x -o` and `cmake -B`. Only literal paths count, never variables, globs, `~`, or commands inside `bash -c` or scripts. Relative paths count too: against the call's cwd, or, when the command first changes into a literal directory (`cd /repo && mkdir -p .review/1`), against that directory, as long as the chain up to the creating command uses only `&&`, `;` or newlines; a variable or conditional `cd`, `pushd`/`popd`, or a `cd` inside a subshell, brace group or `$(...)` leaves relative paths unrecorded. Own, provable, surely unneeded material (also an emptied own directory) goes through `own-rm` without asking; `rm`/`rmdir` is never the fallback. The path must have been missing before the call and must have been born during it as a directory or regular file of the same user, not on a FUSE or network mount. Such a directory belongs to the session as a whole. An explicit `own-rm` (never the done-gate purge) removes it, or any path inside it, when nothing inside is older than its recorded birth, belongs to another user, is a mount, or is a repository the session did not clone. A `git clone` goes with its `.git` unless it holds local work (`git status --porcelain` output or commits no remote has) or submodules. Modification times are not compared, because archives and downloads keep old ones. The record is ambiguous, and so report-only, when another credo session had a tool call open at the moment of birth that could have made the same path: that call named the path, one of its ancestors or one of its descendants; or it ran anything the parser does not understand (a script, `uv sync`, `make`, `python x.py`, `bash -c`, even with its output redirected to a named log file) in the same git work tree or a literal `cd` dir; or it changed into a non-literal directory; or it ran on an older credo version that records no call info. Remaining cases where a creation can still wrongly count as ours (each needs the same path to be created during our call): a script of another session in a different tree that writes absolute paths here, a background process an earlier call of another session started, the owner or a non-credo process, a sibling subagent of the same session, and the few milliseconds between the end of another session's call and its window line being written. On a Windows drive under WSL (drvfs, no birth time) a single downloaded file goes, and so does a created directory or a path inside it (#257). For that, one bounded, read-only Windows PowerShell call (`credo-win-ctimes.ps1`, 60 s, at most 200000 entries, `\\?\` paths so paths over 260 characters work) lists each entry's NTFS creation time, attributes and link type. The directory's own creation time must lie inside the recorded creating call, and every entry must be at least as new as the directory. Symlinks WSL made, both LX symlinks and NT symlinks (also to a directory, such as a venv's `lib64 -> lib`), are removed as links and never followed. A junction, mount point, cloud placeholder or other reparse point refuses the tree. If the Windows side is unreachable, the tree stays report-only. `credo-cleanup.py report` shows sizes and a `leftovers` line. A Stop hook reminds the agent once per session when its own leftovers outside the temp dirs exceed `cleanup.leftover_hint_mb` (default 500 MB).

New files never land directly in `/tmp`: a guard in `credo-ledger.py pre` (PreToolUse Bash) denies a command whose literal write target (`>`, `>>`, `tee`, `cp`/`mv`/`install`, `dd of=`) would be a NEW file directly in `/tmp` or `/var/tmp`, and the reason names the literal session TMPDIR and the own-rm line. Existing files, `/dev/*`, deeper paths (session TMPDIR, scratchpad, any existing subdirectory), non-temp paths and commands that call `mktemp` pass. It fails open and is off with `CREDO_TMP_GUARD=0` or the local config key `cleanup.tmp_guard: false`.

Temp files for Windows tools (WSL, `wsl-env` skill) follow the same rule. A file a Windows tool needs (for example a note text that `powershell.exe` writes into a vault through its Windows path) is written into the session TMPDIR with the Write tool, and the tool gets its UNC path from `wslpath -w <literal path>` (`\\wsl.localhost\<distro>\tmp\credo-tmp-<uid>\<session id>\<file>`); own-rm removes it afterwards like any throwaway file. Measured on WSL2, reading through `\\wsl.localhost` costs about 5 ms extra for a 5 KB note and about 25 ms for 200 KB, against about 400 ms for starting `powershell.exe` at all, so it is no reason for a Windows-side temp file. No Windows-side temp files, because dogma blocks every Windows delete command (`Remove-Item`, `del`, ...) and such a file could not be cleaned up through PowerShell.
Fallback, only when a tool cannot read a `\\wsl.localhost` path, is to create the file with the Write tool in a Windows temp location (`%TEMP%` as `/mnt/<drive>/Users/<name>/AppData/Local/Temp`, `C:\Users\Public` as `/mnt/<drive>/Users/Public`, `C:\tmp` as `/mnt/<drive>/tmp`) and remove it with `credo-cleanup.py own-rm /mnt/<drive>/<path>` (convert a Windows path with `wslpath -u` first). This works only on WSL, detected from kernel facts, so a native Linux `/mnt/<x>` never qualifies. drvfs has no birth time, so own-rm accepts there only a single regular file this session's Write tool created. The ledger records it when the pre hook saw no file and its change time is not older than the call, the transcript confirms the Write, and the NTFS file id must be unchanged. It deletes through drvfs, never through PowerShell, with the same 2-minute rule. A file below `C:\Users\Public` goes only by an explicit `own-rm <path>`; the done-gate purge never removes it (results for the owner may live there) and only lists it, while `%TEMP%` and `C:\tmp` files the purge may take. Files created by `powershell.exe` or a Bash command, directories and every other Windows path stay report-only and go to the user, except what the Bash-creation ledger proves (see What Bash commands create above). If the Windows clock lags behind the WSL clock by more than about 2 seconds, a Write there can go unrecorded; the file is then only reported (no delete risk).

Only the size counts, so short multi-line code passes. Commands without interpreter code (a long `git commit -m`, long pipes), heredocs into files (`cat > f <<EOF`) and heredocs that are data for a script (`python3 tool.py <<EOF`) are never hit. The config is read only for code over 1500 characters, so a config value below 1500 only applies there; the env value applies at any size. Any error fails open. The same rules travel in the subagent inject (NO-BLOCK COMMANDS, see [Subagent Self-Sufficiency](#subagent-self-sufficiency)) and in the orchestration brief checklist. Both also name the forms that pass dogma without a confirmation prompt:

- multi-file edits with the Edit tool per file and a literal path (or one literal `sed` per file) instead of `for f in ...; do sed -i ... $f` or any `$var` target
- the Read tool instead of `cat` loops over sources, no for-loops over files
- redirects (`>`, `>>`) only into the session TMPDIR or scratchpad (dogma exempts a literal path inside this session's own folders from its truncation check)

In an autonomous run dogma turns a remaining prompt into a deny with a retry hint (see the dogma wiki, Unattended runs: an ask becomes a deny).

## Claude Code Band (optional)

In Claude Code builds with mods support, credo ships `hooks/band.tsx` (listed under `modules` in `hooks/hooks.json`, state contract in `types/index.d.ts`). It draws a band above the prompt. It is optional and only a renderer: it runs the read-only core scripts above with this session's id and reads `templates/shorthands.json`. Everything else in credo works exactly the same without it and in other harnesses.

- **Counts line** - `◆ credo` and the item count per status (`cf go bk`, `dd vf`, `pk ar`), colored per group (open yellow, blocked red when non-zero, finished green, parked gray), zero counts dimmed. A change flashes for 6 s (fuchsia for moves, white for new items) and raises a toast. Without a credo project (no item system, also in a pinned project without items) the counts and the item controls (`i`, `l`, `e`) are left out, but the session line - mode/role, open test/question/veto codes, `h` help - and the autonomy line still show whenever there is something to show (also in a declined directory or without a credo mode: only the item system is off there); the prompt hint then lists the shorthands that work without items (`cf dd vf ??? cm ph`) and the `h` cheatsheet leaves out the `#N` item moves.
- **Session line** - this session's mode/role (`autonomous paused/task` when a user message paused the autonomous run; pausing and re-arming flash the tag like an item move), the open test, question and veto codes (🧪 / ❓ / ✋, vetos in bold yellow) from the last answer, minus every code the prompt already answered (`T3 vf`, `V5 ok`, `Q4: ...`), and the controls:

| Key | Button | Action |
|-----|--------|--------|
| `i` | `☰ items` | Items pane: per status the total and the newest 15 items (also `/credo-items`) |
| `h` | `? help` | Shorthand cheatsheet in the same pane |
| `l` | `⇆` | Short (`go: 12`) or long (`Go(go): 12`) labels; also spells out the prompt hint |
| `e` | `◐ <preset>` | Rotates `all` / `no parked` / `open + dogma` / `open only` (`open only` also hides the dogma band) |

- **Autonomy line** - only while this session runs autonomously: `⟳ auto` with the 5h utilization, the next ladder rung and the next wake time.
- **Prompt hint** - `Shortcuts: ...` lists the shorthands the band does not show (`key(word)` in long form).

The band refreshes on session start, after Bash tool calls, at turn end and every 10 s.

## Dependencies

credo works on its own. Three touchpoints are external.

### `limit` plugin - recommended prerequisite

The [Limit](./Claude-Code-Limit-Plugin) plugin is a prerequisite for two features:

- **Context-percent triggers** - the auto-run of compact-plus at the configured session-context fill thresholds relies on the limit plugin's inject hook. Point it at credo with:
  - `CLAUDE_MB_LIMIT_COMPACT_SKILL=credo:compact-plus`
  - `CLAUDE_MB_LIMIT_INJECT_THRESHOLDS=80,92`

  When the limit plugin is installed, `/credo:setup` offers to write these for you: it detects an unset, empty, leading-slash, or stale value and offers to set `CLAUDE_MB_LIMIT_COMPACT_SKILL=credo:compact-plus` (plus the thresholds if unset) in `~/.claude/settings.json`, permission-per-change and idempotent. Hand-editing is therefore optional; the values above still apply if you set them yourself instead of running setup.

  The ACTION line runs compact-plus on its own only in autonomous mode. In interactive modes the agent asks once first, and when Ask is forbidden it only mentions the ACTION (see compact-plus under Building-Block Skills).
- **Budget data source** - the budget skill reads the limit cache (`/tmp/claude-mb-limit-cache_*.json`) for the 5-hour and weekly utilization and reset times.

If the `limit` plugin is absent, these features are silently unavailable. There is no error; credo simply does not run the budget or auto-compact logic that has no data.

### tmux (strongly recommended)

Run Claude Code inside [tmux](https://github.com/tmux/tmux). Several credo features type into the session's OWN terminal pane, and only tmux gives them a pane they can safely inspect and type into:

- **`/credo:self-compact`** - tmux only. Outside tmux it refuses and you compact by hand.
- **`/credo:self-reload`** - tmux only (types `/reload-plugins` and `/reload-skills` into the own pane).
- **`/credo:self-restart`** - works without tmux (new Windows Terminal tab / terminal window), but only inside tmux it waits until the pane is idle with an empty input field, so a prompt you are typing is never lost, and relaunches in the same pane.

This fits WSL too, because tmux runs inside the WSL distro like on any Linux and the Windows Terminal tab is just the window around it. Native Windows has no tmux - use WSL.

`/credo:setup` (Step 11) detects whether tmux is installed and whether the current session runs inside it, shows the exact install command for your package manager (apt, dnf, pacman, zypper, brew) and runs it only after your explicit yes. It can also add a small `ctmux` shell function (bash, zsh or fish, again only after a yes) that always starts Claude Code inside a named tmux session and re-attaches to it if it already exists:

```bash
ctmux() { if [ -n "$TMUX" ]; then claude; else tmux new-session -A -s "${1:-claude}" claude; fi; }
```

When credo is active and a session starts outside tmux, the SessionStart hook adds one short line recommending tmux. It stays silent after you declined tmux in `/credo:setup` Step 11 (stored as `tmux.hint: false` in the credo config), in non-terminal hosts (`CLAUDE_CODE_ENTRYPOINT` other than `cli`) and with `CREDO_TMUX_HINT=false`.

### `ntfy` - optional

Push notifications use `ntfy`. The topic is a personal field in the credo config (`personal.ntfy_topic`), an optional local relay is `personal.ntfy_relay` (see below). If both are unset, ntfy is silently skipped; nothing else changes. Progress is bundled into a digest on a fixed interval (`ntfy.digest_interval_minutes`); when a topic or relay is set, sending it is mandatory whenever there is progress (with neither it stays silently skipped), and every finished item is one line naming it and one sentence of what was done (`#N <title>: <one sentence what was done> (<version>)`, the version once released). Meta information (mode, budget, session) appears only when it concerns the owner, such as a decision, a blocker or the power-down. One message is preferred, split into `n/m` when it would exceed ntfy's size limit.

Every push goes through `scripts/credo-ntfy-send.sh "message" [-t title] [-p priority] [--tags tags]` (tags also via `CREDO_NTFY_TAGS`). The self-* helpers (self-restart, self-reload, self-compact, reminder) follow the same rules.

- **Direct (default).** Without a relay, credo POSTs to `<personal.ntfy_server>/<personal.ntfy_topic>` (server default `https://ntfy.sh`).
- **Local relay.** Where agents may not upload to a remote host (for example a command safety net), set `personal.ntfy_relay` to a local relay, e.g. `http://127.0.0.1:8765/send`. credo then POSTs JSON `{"title", "body", "priority", "tags"}` to it and the relay forwards to its own topic. credo never sends the topic to the relay, accepts only `http://` URLs on `127.0.0.1`, `localhost` or `[::1]`, follows no redirects and ignores proxy variables. A 2xx answer counts as sent.
- **No direct fallback while a relay is set.** The relay is then the only path. A failed relay push is reported, never sent directly instead, even with a topic set.
- **Fail loud.** Not configured (no relay, no topic) is a silent no-op. A configured push that cannot be delivered exits non-zero with the reason on stderr (exit 2 = invalid relay URL, exit 3 = send failed), so an agent never reports a failed push as sent.
- **Setup.** `/credo:setup` offers the relay key when a read-only probe finds a listener on the default loopback port. Contract and probe live in `scripts/credo_ntfy_relay.py`.

## Configuration

No configuration is required to start. Run `/credo:setup` to initialize a project and, optionally, pre-fill the global config. Per-project settings live in `.credo/config`; personal and environment-specific fields are filled just-in-time by the skill that needs them, with permission per change (see the config cascade above).

Credo defaults that change behavior:

- **`release.auto`** (default off): when no GO item is buildable and changelog fragments exist, the session releases them with the project's own release procedure. `release.fallback_fragments` (15) and `release.fallback_days` (7) release anyway at that count or age, whichever comes first. `/credo:setup` and the migration ask once and write the answer to the project config.
- **`dont_ask_twice`** (default off, opt-in): before every question, search the requirement logs, the items, the handoff and earlier Ask answers. An earlier approval counts as the owner's answer. Independent of this opt-in, a point the owner already decided is never asked again (see [Clarify Owner and the Agent Decision Rule](#clarify-owner-and-the-agent-decision-rule)).
- **`reminder`** (on by default: active/passive 10 turns, autonomous 60 min; `enabled: false` turns it off): the periodic quality prompt, see [Periodic Reminder](#periodic-reminder).
- **`guards.inline_code_max`** (default `1500`, `0` = off, env `CREDO_INLINE_CODE_MAX` overrides): maximum inline code length per interpreter call, see [Inline code guard](#inline-code-guard).

Machine power-down at the end of an autonomous run is opt-in and default-off, so a server running autonomous work is never suspended by surprise. `/credo:setup` handles it: it detects the platform (WSL, native Linux, macOS), checks Linux `/sys/power/state` availability, and stores the mode and exact command - `sleep.enabled` (default false), `sleep.mode` (`suspend` standby or `hibernate`), and `sleep.command`. WSL defaults to hibernate (`shutdown.exe /h`), native Linux to standby (`systemctl suspend`), and the proposed command is user-overridable; at runtime the exact stored command runs, while an enabled-but-unconfigured command ends the run cleanly instead of guessing. An explicit session-suspend instruction (for example "suspend when done") overrides the default-off for that run and persists across compaction. Setup also decides ntfy once: it is used when a topic is configured and silently skipped otherwise, and a decline is recorded as `personal.ntfy_optout` so setup does not ask again.

## Source Code

- [Plugin Directory](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/tree/main/plugins/credo)

## License

MIT - See [LICENSE](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/LICENSE) for full terms.

---

**See also:** [Dogma](./Claude-Code-Dogma-Plugin) | [Limit](./Claude-Code-Limit-Plugin) | [All Plugins](./Home)

---

<details>
<summary>Keywords / Tags</summary>

Claude Code, Claude Code Plugin, Claude Code Extension, Claude Code Credo, Claude Code Workflow, Claude Code Process Framework, Claude Code Session Modes, Claude Code Autonomy, Claude Code Definition of Done, Claude Code Work Items, Claude Code Budget, Claude Code Visual Verification, Claude Code Subagents, Claude Code Safety, Anthropic CLI, Anthropic Plugin, Anthropic Extension, Anthropic Claude, Anthropic AI, AI Agent Workflow, AI Agent Process, AI Code Assistant, AI Coding, AI Programming, AI Development, Process Framework, Workflow Guides, Best Practices, Definition of Done, Work Item Lifecycle, Session Modes, Autonomous Agent, Budget Awareness, Visual Verification, Subagent Priming, WSL, WSL2, Linux, macOS, Marcel Bich, marcel-bich-claude-marketplace, credo plugin

</details>
