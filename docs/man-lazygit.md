# lazygit - Simple Git Management in the Terminal

A fast and user-friendly Git client with a beautiful terminal UI. Lazygit provides an intuitive interface for viewing branches, commits, diffs, and managing staged changes without memorizing complex Git commands.

## Common Use Cases

- View git status and navigate branches visually
- Stage and unstage files interactively with visual feedback
- Create, switch, and delete branches from a list
- Browse commit history with detailed diffs
- Rebase, amend, and squash commits interactively
- Resolve merge conflicts with a visual interface
- Stash and pop changes without typing commands

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-p, --path` | Open lazygit in a specific repository directory |
| `-f, --filter` | Filter commits by text (useful for search) |
| `-c, --config` | Specify a custom configuration file |
| `--no-pager` | Disable pager for output |
| `--version` | Display lazygit version |
| `--debug` | Enable debug logging to lazygit.log |
| `--logs` | Show lazygit log location and settings |

## Practical Examples

```bash
# Launch lazygit in the current repository
lazygit

# Open lazygit in a specific directory
lazygit -p /path/to/repo

# Run with debug logging enabled
lazygit --debug

# Filter commits by search term
lazygit -f "bugfix"

# Show version and configuration info
lazygit --version
```

## Navigation and Key Bindings

Once inside lazygit, use arrow keys or vim bindings to navigate:

- **Tab**: Switch between panels (Status, Files, Branches, Commits)
- **Enter**: Confirm selection or open diff
- **Space**: Stage/unstage files
- **c**: Commit changes
- **P**: Push changes
- **l**: Pull changes
- **b**: Manage branches
- **z**: Stash changes
- **R**: Rebase interactively
- **q**: Quit lazygit

## Important Notes

- Lazygit is purely a UI wrapper around Git—all operations are standard Git commands
- To undo changes, use the Git history view or return to command line
- Configuration is stored in `~/.config/lazygit/config.yml`
- Mouse support is available in most terminals for clicking buttons and panels
- Conflicts during rebase/merge are displayed visually with options to resolve
