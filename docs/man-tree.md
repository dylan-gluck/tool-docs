# tree - List directory contents in a tree format

Display directory structure as a tree diagram showing files and subdirectories with visual connections.

## Common Use Cases

- Visualize project directory structure
- Generate ASCII tree diagrams for documentation
- Explore nested folder hierarchies quickly
- Filter files by type or pattern
- Show only specific directory depths

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-L [depth]` | Limit display to N levels deep (e.g., `-L 2` shows 2 levels) |
| `-d` | Display only directories, hide files |
| `-I [pattern]` | Exclude files/dirs matching pattern (e.g., `-I 'node_modules'`) |
| `-a` | Show all files including hidden files (starting with `.`) |
| `-h` | Print file sizes in human-readable format |
| `-s` | Print file sizes in bytes |
| `-F` | Append indicator (/, =, *, etc.) based on file type |
| `-C` | Enable colorized output |
| `-P [pattern]` | Show only files/dirs matching pattern |
| `--du` | Display cumulative size of each directory |

## Practical Examples

```bash
# Basic tree of current directory
tree

# Show only 2 levels deep
tree -L 2

# Display directories only
tree -d

# Exclude node_modules and .git directories
tree -I 'node_modules|.git'

# Show all files including hidden, with sizes
tree -a -h

# Display with file type indicators and colors
tree -F -C

# Show only JavaScript files
tree -P '*.js'

# Show directory sizes with tree structure
tree --du -h
```

## Important Notes

- Use `-L` to prevent overwhelming output from deeply nested structures
- The `-I` flag uses patterns; use `|` to exclude multiple items
- Colors require terminal support; use `-C` to force color output
- For large directories, combine `-L` and `-d` to preview structure
- Hidden files are hidden by default; use `-a` to include them
- Output is always sorted alphabetically by default

## Installation

If `tree` is not installed, install via:
- macOS: `brew install tree`
- Linux: `apt install tree` (Ubuntu/Debian) or `yum install tree` (Red Hat/CentOS)
