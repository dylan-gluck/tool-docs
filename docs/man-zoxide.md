# zoxide

A smarter cd command for your terminal that tracks directory history and provides intelligent navigation based on frecency (frequency + recency).

## Common Use Cases

- **Quick navigation** to frequently visited directories without typing full paths
- **Interactive directory selection** when multiple matches are found
- **Cross-shell configuration** with support for bash, zsh, fish, and others
- **Database management** to add, remove, or edit directory entries
- **Import history** from other navigation tools

## Essential Commands

| Command | Description |
|---------|-------------|
| `zoxide init <SHELL>` | Initialize zoxide for your shell (bash, zsh, fish, etc.) |
| `z <KEYWORDS>` | Jump to a directory matching keywords |
| `zi` | Interactively jump to a directory (requires fzf) |
| `zoxide query <KEYWORDS>` | Search for directories without jumping |
| `zoxide add <PATHS>` | Manually add or increment rank of a directory |
| `zoxide remove <PATHS>` | Remove a directory from the database |
| `zoxide edit` | Edit the database directly |
| `zoxide import <APP>` | Import entries from other navigation tools |

## Key Flags

- `--interactive` / `-i` - Use interactive selection in query
- `--list` / `-l` - List all matching directories
- `--all` / `-a` - Show unavailable directories in query results
- `--score` / `-s` - Print score with results or set custom rank
- `--exclude <path>` - Exclude current directory from query
- `--hook <HOOK>` - Set update frequency: `none`, `prompt`, or `pwd` (default: pwd)
- `--no-cmd` - Prevent zoxide from defining z and zi commands
- `--cmd <CMD>` - Change command prefix from 'z' to custom name

## Practical Examples

```bash
# Initialize for your shell (add to ~/.zshrc or ~/.bashrc)
eval "$(zoxide init zsh)"

# Jump to a frequently visited directory
z myproject

# Jump interactively when multiple matches exist
zi docs

# List all directories matching pattern
zoxide query --list proj

# Add a custom directory with specific rank
zoxide add --score 100 /path/to/important/dir

# Query without jumping
zoxide query keyword

# Remove a directory from database
zoxide remove /path/to/remove

# Show directory scores
zoxide query --list --score
```

## Important Notes

- Zoxide stores frecency data in `_ZO_DATA_DIR` (default: platform-specific data directory)
- Must initialize with `zoxide init` for your shell to use z/zi shortcuts
- Directories are automatically tracked based on `--hook` setting (default: pwd)
- Use `_ZO_EXCLUDE_DIRS` to exclude directory patterns from tracking
- Set `_ZO_ECHO=1` to see matched directory before navigating
- Requires fzf for interactive selection mode (`zi` command)
