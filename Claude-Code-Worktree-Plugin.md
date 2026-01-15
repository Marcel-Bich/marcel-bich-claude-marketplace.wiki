# Claude Code Worktree Plugin - Parallel Agent Execution

Git Worktree management for parallel agent execution - isolated working directories without Git conflicts.

**Use case:** You want multiple Claude agents working on different features simultaneously. Without isolation, agents would conflict on git operations (commits, staging, file changes). With worktrees, each agent gets its own isolated directory.

## Features

### Slash Commands

| Command | Description |
|---------|-------------|
| `/worktree:help` | Show available commands and explain the concept |
| `/worktree:create` | Create a new worktree with its own branch |
| `/worktree:list` | Show all Git worktrees of the repository |
| `/worktree:status` | Detailed status of one or all worktrees |
| `/worktree:delete` | Safely remove a worktree with confirmation |
| `/worktree:spawn` | Start an agent in a worktree |
| `/worktree:parallel` | Start multiple agents in parallel in different worktrees |
| `/worktree:merge` | Merge worktree branch back (merge or rebase) |
| `/worktree:cleanup` | Remove already merged worktrees automatically |

### Why Git Worktrees?

Git worktrees allow multiple branches to be checked out simultaneously in different directories:

- **Separate directory** - No file access conflicts
- **Separate index** - Independent staging area
- **Separate HEAD** - Parallel commits possible

This is perfect for parallel agent execution where each agent needs its own isolated environment.

## Installation

```bash
claude plugin marketplace add Marcel-Bich/marcel-bich-claude-marketplace
claude plugin install worktree@marcel-bich-claude-marketplace
```

## Typical Workflow

### Basic Usage

```bash
# 1. Create worktrees for features
/worktree:create feature-login
/worktree:create feature-logout

# 2. Start agents in parallel
/worktree:parallel feature-login:Implement login form | feature-logout:Implement logout button

# 3. Check status
/worktree:status

# 4. Merge when done
/worktree:merge feature-login
/worktree:merge feature-logout

# 5. Cleanup
/worktree:cleanup
```

### Single Agent in Worktree

```bash
# Create worktree
/worktree:create bugfix-123

# Spawn agent
/worktree:spawn bugfix-123 Fix the authentication bug in login.ts

# Check progress
/worktree:status bugfix-123

# Merge and cleanup
/worktree:merge bugfix-123
/worktree:delete bugfix-123
```

## Commands Reference

### /worktree:create

Creates a new worktree with a dedicated branch.

```bash
/worktree:create feature-name
```

- Creates branch `worktree/feature-name`
- Creates directory `../{repo}-worktrees/feature-name/`
- Branch starts from current HEAD

### /worktree:list

Shows all worktrees with their paths and branches.

```bash
/worktree:list
```

Output:
```
Git Worktrees:

  Path                              Branch              Commit
  ----------------------------------------------------------------
  /home/user/project                main                a1b2c3d
  /home/user/project-worktrees/a    worktree/feature-a  d4e5f6g
```

### /worktree:status

Shows detailed status including uncommitted changes and ahead/behind info.

```bash
/worktree:status              # All worktrees
/worktree:status feature-a    # Specific worktree
```

### /worktree:delete

Safely removes a worktree with protection against data loss.

```bash
/worktree:delete feature-name
```

- Warns about uncommitted changes
- Asks for confirmation before deletion
- Optionally deletes the branch too

### /worktree:spawn

Starts a Claude agent in an existing worktree.

```bash
/worktree:spawn feature-name Implement the new dashboard component
```

- Agent works in isolated directory
- Agent commits its changes in the worktree
- Can run in background

### /worktree:parallel

Starts multiple agents simultaneously in different worktrees.

```bash
/worktree:parallel feature-a:Task A | feature-b:Task B | feature-c:Task C
```

- Creates missing worktrees automatically
- All agents run in parallel
- Returns agent IDs for tracking

### /worktree:merge

Merges a worktree branch back into the current branch.

```bash
/worktree:merge feature-name         # Default: merge
/worktree:merge feature-name rebase  # Alternative: rebase
```

- Shows what will be merged before proceeding
- Handles conflicts with clear instructions
- Blocks if uncommitted changes in current directory

### /worktree:cleanup

Removes worktrees whose branches have been fully merged.

```bash
/worktree:cleanup            # Remove merged worktrees
/worktree:cleanup --dry-run  # Show what would be removed
```

- Only removes fully merged branches
- Asks for confirmation
- Keeps unmerged worktrees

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
3. **Check status regularly** - Use `/worktree:status` to monitor progress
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

MIT - See [LICENSE](https://github.com/Marcel-Bich/marcel-bich-claude-marketplace/blob/main/plugins/worktree/LICENSE) for full terms.

---

**Tags:** Claude Code, Git Worktree, Parallel Agents, Isolation, Branch Management, Multi-Agent, Concurrent Development

**Author:** [Marcel Bich](https://github.com/Marcel-Bich)
