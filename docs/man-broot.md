# broot - Interactive Tree View File Explorer

Explore file hierarchies with an interactive tree-like view, manipulate and preview files, launch actions, and define custom shortcuts.

## Common Use Cases

- Navigate and explore directory structures interactively with instant filtering
- Find large files or directories consuming disk space using whale-spotting mode
- View file metadata (dates, sizes, permissions, git status) while browsing
- Execute custom actions on selected files or directories
- Change directory to selected folders using the `br` shell function

## Essential Flags

| Flag | Description |
|------|-------------|
| `-d, --dates` | Show the last modified date of files and directories |
| `-s, --sizes` | Show the size of files and directories |
| `-p, --permissions` | Show file permissions in Unix format |
| `-h, --hidden` | Display hidden files (default: hidden) |
| `-i, --git-ignored` | Show git-ignored files |
| `-g, --show-git-info` | Display git status on files and repository stats |
| `-f, --only-folders` | Display only folders, not files |
| `-w, --whale-spotting` | Sort by size and show ignored and hidden files (disk usage analysis) |
| `-t, --trim-root` | Trim the root directory from display without scrollbar |
| `--max-depth <N>` | Limit tree depth to N levels |
| `--sort-by-size` | Sort items by file size (flat view) |
| `--sort-by-date` | Sort items by modification date (flat view) |
| `-c, --cmd <cmd>` | Execute semicolon-separated commands on launch |
| `--conf <paths>` | Use custom config files (semicolon-separated paths) |

## Practical Examples

```bash
# Browse current directory with tree view
broot

# Explore specific directory with sizes displayed
broot --sizes ~/Documents

# Find large files and directories (whale spotting)
broot --whale-spotting

# Show only folders with their git status
broot --only-folders --show-git-info

# Display hidden files and git-ignored files with sizes
broot --hidden --git-ignored --sizes

# Limit tree depth to 2 levels with dates
broot --max-depth 2 --dates /var/log

# Use broot with custom shell function for directory navigation
br
```

## Important Notes

- Best used through the `br` shell function for directory changing capability; install with `broot --install`
- Each flag has a counter-flag to override config file settings at the command line
- Configuration can be stored in a file (use `--write-default-conf <path>` to generate template)
- Sorting options (`--sort-by-*`) display only a single tree level
- Use `--tree` or `--no-tree` to override sorting mode's tree display behavior
- Complete documentation available at https://dystroy.org/broot
