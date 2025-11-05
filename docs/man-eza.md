# eza - Modern replacement for ls

A fast, user-friendly, and feature-rich alternative to the traditional `ls` command for listing directory contents with improved colors, icons, and tree views.

## Common Use Cases

- List files and directories with better formatting and colors
- View detailed file information in a human-readable format
- Display file hierarchies using tree view
- Show hidden files and symbolic link targets
- Organize output by file type or modification time

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-l` | Long format with detailed file information (permissions, size, date) |
| `-a` | Show hidden files and directories (those starting with `.`) |
| `-R` | Recursive directory listing (show subdirectories) |
| `-T` | Display directory tree structure with branches |
| `-h` | Human-readable file sizes (K, M, G, etc.) |
| `-s` | Sort by file size |
| `-t` | Sort by modification time (newest first) |
| `--git` | Show git status for files |
| `--icons` | Display file type icons next to names |
| `-G` | Colorize output (enabled by default) |

## Practical Examples

```bash
# Simple listing with colors (default)
eza

# List all files with details and human-readable sizes
eza -lah

# Show directory tree structure with 3 levels deep
eza -T -L 3

# List files sorted by size, largest first
eza -lhS

# Show git status alongside file listing
eza -la --git

# Recursive listing with tree view and icons
eza -RT --icons

# Sort by modification time, newest first
eza -lt

# List only directories
eza -D
```

## Important Notes

- `eza` is a Rust-based replacement for `ls` with better defaults and modern features
- Output is colorized by default (use `--no-color` to disable)
- Tree view (`-T`) works best with moderate directory depths to avoid overwhelming output
- Git integration requires being in a git repository
- Use `-L` to limit tree depth: `-T -L 2` shows 2 levels deep
- Hidden files are shown with `-a`; use `-A` to hide `.` and `..` entries

