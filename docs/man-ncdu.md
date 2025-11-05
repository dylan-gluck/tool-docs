# ncdu - NCurses Disk Usage

Interactive curses-based disk usage analyzer - a fast, visual way to see which directories consume your disk space.

## Common Use Cases

- Browse disk usage interactively with a visual interface
- Identify large directories and files consuming space
- Export directory scans for later analysis
- Scan filesystems on remote systems and browse locally
- Monitor disk usage across filesystem boundaries

## Essential Flags

| Flag | Description |
|------|-------------|
| `-x` | Stay on the same filesystem; don't cross boundaries |
| `-o <file>` | Export directory tree to JSON format |
| `-O <file>` | Export to binary format (better for large trees) |
| `-f <file>` | Import and browse a previously exported file |
| `-e` | Extended mode: include permissions, ownership, and mtime |
| `-t <num>` | Use multiple threads for faster scanning |
| `-c` | Compress JSON export with Zstandard |
| `--exclude <pattern>` | Exclude files matching pattern from statistics |
| `-r` | Read-only mode (disable deletion and shell spawning) |
| `--si` | Use base-10 units (kB, MB) instead of base-2 (KiB, MiB) |

## Practical Examples

```bash
# Scan and browse current directory
ncdu

# Scan entire filesystem without crossing mount points
ncdu -x /

# Export directory tree for later browsing
ncdu -O export.ncdu /path/to/scan
ncdu -f export.ncdu

# Scan remote system and browse locally (no network latency)
ssh user@remote ncdu -co- / | ./ncdu -f-

# Scan with multiple threads and export compressed JSON
ncdu -t 4 -co export.json.zst /large/directory

# Read-only mode to prevent accidental deletion
ncdu -r /

# Exclude specific patterns during scan
ncdu --exclude '.git' --exclude 'node_modules' /
```

## Interactive Keys

| Key | Action |
|-----|--------|
| `arrow keys` or `j/k` | Navigate items |
| `Enter` or `l` | Open directory |
| `h` | Go to parent directory |
| `d` | Delete selected file/directory |
| `s` | Sort by size |
| `n` | Sort by name |
| `a` | Toggle between disk usage and apparent size |
| `e` | Show/hide hidden and excluded files |
| `b` | Spawn shell in current directory |
| `q` | Quit |
| `?` | Show help |

## Important Notes

- The `-d` delete key requires confirmation by default; use `--no-confirm-delete` to skip
- Extended mode (`-e`) increases memory usage by ~30% and enables sorting by modification time
- Binary format (`-O`) is recommended for large directory trees with millions of files
- Read-only mode (`-r`) is useful for shared systems where accidental deletion is a concern
- Use `-0` for cron jobs to suppress all output except fatal errors
- Configuration can be placed in `/etc/ncdu.conf` or `~/.config/ncdu/config`
