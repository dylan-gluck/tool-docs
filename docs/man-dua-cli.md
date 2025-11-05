# dua - Disk Usage Analyzer

A fast terminal tool to learn about disk usage and analyze storage consumption across files and directories.

## Common Use Cases

- **Interactive analysis**: Launch an interactive terminal UI to explore disk usage hierarchically
- **Quick disk report**: Get aggregate storage consumption for specific directories or files
- **Cross-filesystem analysis**: Scan directories while respecting mount point boundaries
- **Parallelized scanning**: Leverage multiple threads for faster analysis on large directory trees
- **Format flexibility**: View results in human-readable or raw byte formats

## Essential Flags

| Flag | Description |
|------|-------------|
| `-i, --interactive` | Launch the terminal user interface for interactive disk usage exploration |
| `-a, --aggregate` | Aggregate the consumed space of one or more directories or files |
| `-t, --threads <THREADS>` | Number of threads to use; defaults to 0 (number of logical processors); set to 1 for single-threaded mode |
| `-f, --format <FORMAT>` | Output format: `metric` (default), `binary`, `bytes`, `gb`, `gib`, `mb`, `mib` |
| `-A, --apparent-size` | Display apparent size instead of actual disk usage |
| `-l, --count-hard-links` | Count hard-linked files each time they appear |
| `-x, --stay-on-filesystem` | Do not cross filesystems or traverse mount points |
| `-i, --ignore-dirs <DIRS>` | Absolute directories to exclude from traversal |
| `--log-file <PATH>` | Write debug log file including panic information |

## Practical Examples

```bash
# Interactive mode - explore disk usage with TUI
dua interactive

# Analyze current directory
dua

# Analyze specific directory
dua /home/user

# Analyze multiple paths and aggregate results
dua /home /var /tmp

# Show apparent size instead of disk usage
dua -A /home

# Scan without crossing filesystem boundaries
dua -x /

# Use 1 thread for sequential scanning
dua -t 1 ~/large-dir

# Output in binary format (GiB instead of GB)
dua -f binary /home

# Ignore specific directories during scan
dua -i /proc -i /sys /

# Detailed analysis with log output
dua --log-file debug.log /home
```

## Important Notes

- **Input argument**: If no input paths are specified, `dua` analyzes all entries in the current working directory
- **Thread default**: The default thread count (3) is independent of logical processor count; set `-t 0` to use the number of available logical processors
- **Ignore directory behavior**: Ignored directories are only excluded when reached during traversal; explicitly passing them as input paths will force analysis
- **Hard links**: By default, hard-linked files are counted only once; use `-l` to count them separately each time they appear
- **Alias**: `interactive` can be abbreviated as `i`, and `aggregate` as `a`

