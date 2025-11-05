# dust - Intuitive Disk Usage Tool

Like `du` but more intuitive—displays disk usage in an interactive tree format with file/directory sizes.

## Common Use Cases

- **Analyze disk usage**: Find which directories consume the most space
- **Identify large files**: Locate your biggest files quickly with `-F`
- **Filter by file type**: Show only specific file types with `-t`
- **Ignore patterns**: Exclude files/directories with `-v` regex filter
- **Compare sizes across filesystems**: Restrict to same filesystem with `-x`

## Essential Flags

- `-d, --depth <N>` — Show only N levels deep in the directory tree
- `-r, --reverse` — Print tree upside down (biggest at top)
- `-D, --only-dir` — Display directories only
- `-F, --only-file` — Display files only (find largest files)
- `-x, --limit-filesystem` — Only count files on same filesystem as input
- `-i, --ignore-hidden` — Hide hidden files and directories
- `-v, --invert-filter <REGEX>` — Exclude paths matching regex (e.g., `-v "\.png$"`)
- `-e, --filter <REGEX>` — Include only paths matching regex
- `-z, --min-size <SIZE>` — Skip files smaller than specified size
- `-o, --output-format <FORMAT>` — Change unit display (si, b, k, m, g, t, kb, mb, gb, tb)
- `-n, --number-of-lines <N>` — Limit output rows
- `-c, --no-colors` — Disable colors (useful with watch command)
- `-p, --full-paths` — Show full paths without shortening

## Practical Examples

```bash
# Analyze current directory
dust

# Show only 3 levels deep
dust -d 3 ~

# Find largest files
dust -F /var

# Exclude node_modules and .git
dust -v "node_modules|\.git" ~

# Show only directories bigger than 10MB
dust -D -z 10m /home

# Display in megabytes
dust -o m /var/log

# Monitor disk usage in real-time
watch -n 2 'dust -c -d 2 ~'

# Export as JSON
dust -j /home
```

## Important Notes

- Default output shows terminal height minus 10 lines
- Use `--no-progress` to disable progress indication when piping output
- Symlinks are not dereferenced by default; use `-L` to follow them
- Memory errors with large directories may need `--stack-size` adjustment
- Progress indication can be slow on network filesystems
