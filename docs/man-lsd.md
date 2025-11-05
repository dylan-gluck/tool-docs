# lsd - LSDeluxe: A Modern List Command with Colors and Icons

`lsd` is a faster, more feature-rich replacement for the traditional `ls` command, displaying file and directory listings with colors, icons, and better formatting.

## Common Use Cases

- Display files and directories with visual hierarchy and syntax highlighting
- Show detailed file information with human-readable sizes
- Recursively list directory contents with tree structure
- Filter and sort files by name, size, date, or version
- Display hidden files and symbolic link information
- Generate tree-like directory structures for documentation

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-l` | Long format with detailed file information (permissions, owner, size, date) |
| `-a` | Show hidden files and directories (those starting with `.`) |
| `-R` | Recursively list subdirectories and their contents |
| `-h` | Human-readable file sizes (KB, MB, GB instead of bytes) |
| `-t` | Sort files by modification time (newest first) |
| `-S` | Sort files by size (largest first) |
| `--tree` | Display directory structure as a tree with depth control |
| `--depth N` | Limit recursion depth when using `--tree` |
| `--group-dirs` | Group directories before files in listing |
| `--icon` | Show icons next to files (enabled by default) |

## Practical Examples

```bash
# Basic listing with colors and icons
lsd

# Long format with all details
lsd -l

# Show hidden files and directories
lsd -la

# Recursive listing of all subdirectories
lsd -R

# Human-readable file sizes, long format
lsd -lh

# Sort by modification time
lsd -lt

# Sort by file size
lsd -lS

# Display as tree with limited depth
lsd --tree --depth 2

# List with directories grouped first
lsd -l --group-dirs

# Combine multiple options
lsd -lah --tree --depth 3 --group-dirs
```

## Important Notes

- `lsd` requires icons font support; use `--no-icon` if icons display incorrectly
- Configuration file: `~/.config/lsd/config.yaml` for customization
- Faster than traditional `ls` for large directories
- Colors and icons are enabled by default but can be disabled with `--no-color` and `--no-icon`
- Use `lsd --help` for complete option list
