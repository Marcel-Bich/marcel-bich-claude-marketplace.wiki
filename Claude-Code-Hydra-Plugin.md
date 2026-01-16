# Claude Code Hydra Plugin - Parallel Agent Execution

Git Worktree management for parallel agent execution - isolated working directories without Git conflicts.

**Use case:** You want multiple Claude agents working on different features simultaneously. Without isolation, agents would conflict on git operations (commits, staging, file changes). With worktrees, each agent gets its own isolated directory.

## Features

### Slash Commands

| Command | Description |
|---------|-------------|
| `/hydra:help` | Show available commands and explain the concept |
| `/hydra:create` | Create a new worktree with its own branch |
| `/hydra:list` | Show all Git worktrees of the repository |
| `/hydra:status` | Detailed status of one or all worktrees |
| `/hydra:delete` | Safely remove a worktree with confirmation |
| `/hydra:spawn` | Start an agent in a worktree |
| `/hydra:parallel` | Start multiple agents in parallel in different worktrees |
| `/hydra:merge` | Merge worktree branch back (merge or rebase) |
| `/hydra:cleanup` | Remove already merged worktrees automatically |
| `/hydra:watch` | Live monitoring of background agents with status table |

### Why Git Worktrees?

Git worktrees allow multiple branches to be checked out simultaneously in different directories:

- **Separate directory** - No file access conflicts
- **Separate index** - Independent staging area
- **Separate HEAD** - Parallel commits possible

This is perfect for parallel agent execution where each agent needs its own isolated environment.

## Installation

```bash
claude plugin marketplace add Marcel-Bich/marcel-bich-claude-marketplace
claude plugin install hydra@marcel-bich-claude-marketplace
```

## Typical Workflow

### Basic Usage

```bash
# 1. Create worktrees for features
/hydra:create feature-login
/hydra:create feature-logout

# 2. Start agents in parallel
/hydra:parallel feature-login:Implement login form | feature-logout:Implement logout button

# 3. Check status
/hydra:status

# 4. Merge when done
/hydra:merge feature-login
/hydra:merge feature-logout

# 5. Monitor progress
/hydra:watch

# 6. Cleanup
/hydra:cleanup
```

### Single Agent in Worktree

```bash
# Create worktree
/hydra:create bugfix-123

# Spawn agent
/hydra:spawn bugfix-123 Fix the authentication bug in login.ts

# Check progress
/hydra:status bugfix-123

# Merge and cleanup
/hydra:merge bugfix-123
/hydra:delete bugfix-123
```

## Commands Reference

### /hydra:create

Creates a new worktree with a dedicated branch.

```bash
/hydra:create feature-name
```

- Creates branch `hydra/feature-name`
- Creates directory `../{repo}-worktrees/feature-name/`
- Branch starts from current HEAD

### /hydra:list

Shows all worktrees with their paths and branches.

```bash
/hydra:list
```

Output:
```
Git Worktrees:

  Path                              Branch              Commit
  ----------------------------------------------------------------
  /home/user/project                main                a1b2c3d
  /home/user/project-worktrees/a    hydra/feature-a     d4e5f6g
```

### /hydra:status

Shows detailed status including uncommitted changes and ahead/behind info.

```bash
/hydra:status              # All worktrees
/hydra:status feature-a    # Specific worktree
```

### /hydra:delete

Safely removes a worktree with protection against data loss.

```bash
/hydra:delete feature-name
```

- Warns about uncommitted changes
- Asks for confirmation before deletion
- Optionally deletes the branch too

### /hydra:spawn

Starts a Claude agent in an existing worktree.

```bash
/hydra:spawn feature-name Implement the new dashboard component
```

- Agent works in isolated directory
- Agent commits its changes in the worktree
- Can run in background

### /hydra:parallel

Starts multiple agents simultaneously in different worktrees.

```bash
/hydra:parallel feature-a:Task A | feature-b:Task B | feature-c:Task C
```

- Creates missing worktrees automatically
- All agents run in parallel
- Returns agent IDs for tracking

### /hydra:merge

Merges a worktree branch back into the current branch.

```bash
/hydra:merge feature-name         # Default: merge
/hydra:merge feature-name rebase  # Alternative: rebase
```

- Shows what will be merged before proceeding
- Handles conflicts with clear instructions
- Blocks if uncommitted changes in current directory

### /hydra:cleanup

Removes worktrees whose branches have been fully merged.

```bash
/hydra:cleanup            # Remove merged worktrees
/hydra:cleanup --dry-run  # Show what would be removed
```

- Only removes fully merged branches
- Asks for confirmation
- Keeps unmerged worktrees

### /hydra:watch

Live monitoring of all background agents with auto-refresh.

```bash
/hydra:watch              # Monitor all running agents
/hydra:watch 5            # Refresh every 5 seconds (default: 3)
```

**Features:**
- Auto-refreshing status table
- Detects blocked agents (permission requests, errors)
- Shows agent ID, worktree, status, and last activity
- Prompts user when agents need attention

**Status indicators:**
- `RUNNING` - Agent is actively working
- `BLOCKED` - Agent waiting for permission/user input
- `COMPLETED` - Agent finished successfully
- `FAILED` - Agent encountered an error

**Exit conditions:**
- All agents completed
- User presses Ctrl+C
- Blocked agent requires intervention

## Worktree Structure

Worktrees are created in a sibling directory to avoid cluttering the main repo:

```
/home/user/
  my-project/                    # Main repository
    .git/
    src/
    ...
  my-project-worktrees/          # Worktree container
    feature-a/                   # Worktree 1
      src/
      ...
    feature-b/                   # Worktree 2
      src/
      ...
```

Each worktree has:
- Its own working directory
- Its own staging area (index)
- Its own HEAD (current commit)
- Shared `.git` data with main repo (saves space)

## Best Practices

1. **One feature per worktree** - Keep worktrees focused
2. **Commit before merging** - Ensure agent commits its work
3. **Check status regularly** - Use `/hydra:status` to monitor progress
4. **Cleanup after merging** - Remove merged worktrees to keep things tidy
5. **Use descriptive names** - `feature-login` is better than `wt1`

## Limitations

- Worktrees share the same remotes and refs
- Cannot have same branch checked out in multiple worktrees
- Large repos may be slow to create worktrees (hard links help)

## Troubleshooting

### Worktree locked

If a worktree is locked:
```bash
git worktree unlock <path>
```

### Branch already exists

If the branch already exists:
```bash
# Use existing branch
git worktree add <path> <existing-branch>
```

### Worktree path already exists

Remove the directory first or use a different name.

## License

MIT - See [LICENSE](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/plugins/hydra/LICENSE) for full terms.

---

**Tags:** Claude Code, Git Worktree, Parallel Agents, Isolation, Branch Management, Multi-Agent, Concurrent Development, Hydra

**Author:** [Marcel Bich](https://github.com/Marcel-Bich)
