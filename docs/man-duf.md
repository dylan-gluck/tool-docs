# duf - Disk Usage Tool

A modern disk usage viewer that displays device usage information with a clean, colored output.

## Common Use Cases

- View disk usage across all mounted filesystems
- Monitor available space on specific mount points
- Filter output to show only local or network devices
- Export disk usage data in JSON format
- Track inode usage instead of block usage
- Sort disk usage by different metrics

## Essential Flags

| Flag | Description |
|------|-------------|
| `-all` | Include pseudo, duplicate, and inaccessible file systems |
| `-inodes` | List inode information instead of block usage |
| `-json` | Output all devices in JSON format |
| `-only string` | Show only specific device types: `local`, `network`, `fuse`, `special`, `loops`, `binds` |
| `-hide string` | Hide specific device types (same options as `-only`) |
| `-only-mp string` | Show only specific mount points (supports wildcards) |
| `-hide-mp string` | Hide specific mount points (supports wildcards) |
| `-only-fs string` | Show only specific filesystems |
| `-hide-fs string` | Hide specific filesystems |
| `-sort string` | Sort by: `mountpoint`, `size`, `used`, `avail`, `usage`, `inodes`, `inodes_used`, `inodes_avail`, `inodes_usage`, `type`, `filesystem` |
| `-output string` | Custom output fields (select from available fields above) |
| `-theme string` | Color theme: `dark`, `light`, `ansi` |
| `-style string` | Output style: `unicode` (default) or `ascii` |
| `-usage-threshold string` | Coloring thresholds for usage bars as floats 0-1 (default: "0.5,0.9") |
| `-avail-threshold string` | Coloring thresholds for available column (default: "10G,1G") |
| `-warnings` | Output all warnings to STDERR |
| `-version` | Display version information |

## Practical Examples

```bash
# Show all mounted filesystems
duf

# Display only local and network devices
duf -only local,network

# Hide network and fuse filesystems
duf -hide network,fuse

# View inode usage instead of block usage
duf -inodes

# Export disk usage as JSON
duf -json

# Show only the root filesystem
duf -only-mp "/"

# Sort by usage percentage
duf -sort usage

# Use ASCII output with light theme
duf -style ascii -theme light

# Show only specific mount points matching a pattern
duf -only-mp "/mnt/*"
```

## Important Notes

- Default output style is `unicode` with `dark` theme
- Default sort order is by mount point
- Coloring thresholds help identify problematic drives: yellow indicates caution, red indicates critical
- Wildcard patterns work with `-only-mp` and `-hide-mp` options
- Use `-warnings` to debug any issues with filesystem detection
