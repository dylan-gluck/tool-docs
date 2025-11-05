# dust - Disk Usage Analysis Tool

Dust is a more intuitive version of `du` that visualizes disk usage in an easy-to-read format, showing which directories are consuming the most space.

## Common Use Cases

- Identify which directories are taking up the most disk space
- Quickly find large files or folders eating up storage
- Monitor disk usage patterns across your filesystem
- Get a visual overview of storage distribution
- Drill down into nested directories to find space hogs

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-n <number>` | Limit output to N top directories (default: 30) |
| `-d <depth>` | Set maximum recursion depth (how deep to traverse) |
| `-r` | Reverse sort order (smallest to largest) |
| `-h` | Display human-readable sizes (B, KB, MB, GB) |
| `-s` | Sort by size (default behavior) |
| `-X` | Exclude specific directories or patterns |

## Practical Examples

```bash
# Show top 10 largest directories in current location
dust -n 10

# Analyze disk usage with max depth of 3 levels
dust -d 3 /var

# Get detailed breakdown of home directory
dust -n 20 -d 4 ~/

# Show all directories sorted by size (no limit)
dust -n 0

# Display usage with human-readable format
dust -h /tmp

# Analyze system directories with reverse sort
dust -r -n 5 /

# Find large directories excluding certain paths
dust -d 2 -X /proc /sys /dev /
```

## Important Notes

- Dust requires read permissions on directories to analyze them; use `sudo` for system directories
- Output is typically sorted by size in descending order by default
- The `-n 0` flag shows all results without limiting the number of entries
- Dust is particularly useful when `du` output is overwhelming or hard to parse
- Performance may be slow on very large directory trees; use `-d` to limit recursion depth
