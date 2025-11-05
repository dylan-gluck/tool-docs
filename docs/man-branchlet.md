# branchlet - Git Worktree Manager

A command-line tool for managing Git worktrees with an interactive menu interface. Simplifies creating, listing, and deleting worktrees without complex git commands.

## Common Use Cases

- Create new Git worktrees for parallel branch development
- View all active worktrees in your repository
- Delete worktrees when work is complete
- Manage worktree configuration settings
- Access interactive menu for guided worktree operations

## Essential Flags

| Flag | Description |
|------|-------------|
| `-h, --help` | Show help message |
| `-v, --version` | Show version number |
| `-m, --mode` | Set initial mode |

## Commands

| Command | Purpose |
|---------|---------|
| `create` | Create a new worktree |
| `list` | List all worktrees |
| `delete` | Delete a worktree |
| `settings` | Manage configuration |
| (no command) | Start interactive menu |

## Practical Examples

```bash
# Start interactive menu for guided operations
branchlet

# Create a new worktree directly
branchlet create

# List all active worktrees
branchlet list

# Delete a worktree
branchlet delete

# Open settings menu
branchlet settings

# Show version information
branchlet --version
```

## Configuration

Branchlet looks for configuration files in the following order:
1. `.branchlet.json` in current directory
2. `~/.branchlet/settings.json` (global configuration)

Use the `settings` command to manage configuration through the interactive interface.

## Important Notes

- The tool provides an interactive menu when called without arguments
- Configuration can be stored locally (`.branchlet.json`) or globally (`~/.branchlet/settings.json`)
- Local configuration takes precedence over global settings
- All worktree operations are performed through straightforward commands

For more information: https://github.com/raghavpillai/git-worktree-manager