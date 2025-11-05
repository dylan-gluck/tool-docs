# lsd

An ls command with a lot of pretty colors and some other stuff.

## Common Use Cases

- List files and directories with colors and icons for visual distinction
- Display detailed file metadata in a formatted table layout
- Recursively explore directory structures as a formatted tree
- Sort files by different attributes (time, size, extension, git status)
- Filter files by glob patterns while maintaining visual formatting

## Essential Flags

| Flag | Description |
|------|-------------|
| `-l, --long` | Display extended file metadata as a table |
| `-a, --all` | Do not ignore entries starting with `.` (hidden files) |
| `-A, --almost-all` | Do not list implied `.` and `..` entries |
| `--tree` | Recurse into directories and present result as a tree |
| `-R, --recursive` | Recurse into directories |
| `-d, --directory-only` | Display directories themselves, not their contents |
| `-1, --oneline` | Display one entry per line |
| `--depth <NUM>` | Stop recursing after reaching specified depth |
| `-t, --timesort` | Sort by time modified |
| `-S, --sizesort` | Sort by size |
| `-X, --extensionsort` | Sort by file extension |
| `-G, --gitsort` | Sort by git status |
| `--sort <TYPE>` | Sort by: size, time, version, extension, git, or none |
| `-r, --reverse` | Reverse the sort order |
| `--color <MODE>` | When to use colors: always, auto, or never |
| `--icon <MODE>` | When to print icons: always, auto, or never |
| `-I, --ignore-glob <PATTERN>` | Exclude files matching glob pattern (repeatable) |
| `-g, --git` | Show git status (only with `--long`) |
| `--group-directories-first` | Place directories before files |

## Practical Examples

```bash
# List all files with colors and icons (default)
lsd

# Display detailed metadata in table format
lsd -l

# Show hidden files
lsd -la

# Recursively list as a tree, 3 levels deep
lsd --tree --depth 3

# List sorted by size, largest first
lsd -l -S

# List sorted by modification time
lsd -lt

# List only directories
lsd -d

# Exclude files matching a pattern
lsd -l -I "*.tmp"

# Show git status alongside file details
lsd -lg

# Sort by version numbers naturally
lsd -v
```

## Important Notes

- Colors are enabled by default (`--color auto`)
- Icons are enabled by default (`--icon auto`)
- The `--git` flag only displays git status when used with `--long` (`-l`)
- Use `--ignore-glob` multiple times to exclude multiple patterns
- The `--group-directories-first` flag sorts directories before files
- Configuration can be customized via `--config-file` or ignored with `--ignore-config`
