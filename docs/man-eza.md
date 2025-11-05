# eza

A modern replacement for `ls` with a friendlier interface and additional features for displaying file information.

## Common Use Cases

- **List files in enhanced grid format**: Default display with better colors and icons
- **View detailed file information**: Extended metadata in table format with permissions, sizes, and timestamps
- **Recursively explore directory trees**: Navigate nested directories with visual hierarchy
- **Filter and organize files**: Show/hide hidden files, sort by various criteria, group directories
- **Monitor Git status**: Display tracking and ignore status alongside file listings

## Essential Flags

| Flag | Description |
|------|-------------|
| `-l, --long` | Display extended file metadata as a table |
| `-T, --tree` | Recurse into directories as a tree |
| `-R, --recurse` | Recurse into directories |
| `-a, --all` | Show hidden and 'dot' files (use twice for `.` and `..`) |
| `-d, --treat-dirs-as-files` | List directories as files; don't list their contents |
| `-D, --only-dirs` | List only directories |
| `-f, --only-files` | List only files |
| `-s, --sort FIELD` | Sort by field (name, size, type, modified, accessed, created, inode) |
| `-r, --reverse` | Reverse the sort order |
| `-h, --header` | Add a header row to each column |
| `--git` | List each file's Git status (tracked or ignored) |
| `--icons=WHEN` | Display icons (always, auto, never) |

## Practical Examples

```bash
# List files with extended details
eza -l

# Show directory tree with depth limit
eza -T -L 3

# List all files including hidden ones
eza -la

# Show only directories, sorted by name
eza -D -s name

# Display with Git status information
eza -l --git

# List files sorted by size in reverse order
eza -l -s size -r

# Tree view with file details
eza -l -T
```

## Important Notes

- Sort fields: `name`, `Name` (case-sensitive), `extension`, `Extension`, `size`, `type`, `created`, `modified`, `accessed`, `changed`, `inode`, `none` (date/time/old/new all refer to modified)
- Use `-I, --ignore-glob GLOBS` to exclude files matching pipe-separated patterns
- `--git-ignore` option respects `.gitignore` rules
- `--color=WHEN` controls terminal colors (always, auto, never)
- `--no-symlinks` excludes symbolic links from display
- Some options are platform-specific (e.g., `-M, --mounts` for Linux and Mac only)
