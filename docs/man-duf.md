# duf - Disk Usage in Files

A modern disk usage tool that displays disk usage of files and directories in a more user-friendly way than traditional `du`.

## Common Use Cases

- Display disk usage of the current directory and its subdirectories with a clean, color-coded output
- Compare sizes of multiple directories to identify space hogs
- View filesystem usage across multiple mounted volumes
- Get quick disk usage summaries without complex command-line options

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-a, --all` | Include hidden files and directories in the calculation |
| `-r, --recursive` | Recursively calculate size for all subdirectories |
| `-o, --only-dir` | Show only directories, not files |
| `-t, --threshold <SIZE>` | Show only items larger than the specified threshold (e.g., 10M, 1G) |
| `-c, --color <WHEN>` | Control coloring: auto, on, off |
| `-i, --ignore <PATTERN>` | Ignore files and directories matching the pattern |

## Practical Examples

**Show disk usage of current directory:**
```bash
duf
```

**Display disk usage recursively with all files:**
```bash
duf -r -a
```

**Show only directories larger than 100MB:**
```bash
duf -o -t 100M
```

**Get disk usage for specific directory:**
```bash
duf /path/to/directory
```

**Display multiple locations:**
```bash
duf /home /var /tmp
```

**Show only directories, sorted by size:**
```bash
duf -o -r .
```

## Important Notes

- `duf` displays results in a color-coded, human-readable format by default (similar to `df` but for directories)
- Colors indicate relative sizes and make it easy to spot large items at a glance
- The tool respects your filesystem's symlinks and won't follow them by default
- Use `-a` flag carefully on large directories as it may take time to scan all hidden files
- Results are typically sorted by size in descending order for easier analysis

