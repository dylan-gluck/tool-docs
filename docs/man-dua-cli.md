# dua-cli - Disk Usage Analyzer

A fast, interactive disk usage analyzer for the command line that helps you identify what's consuming disk space on your system.

## Common Use Cases

- Analyze disk usage in the current directory and subdirectories
- Find the largest files and folders taking up space
- Create visual tree-view of disk usage
- Interact with results to delete files or navigate directories
- Get a quick overview of disk usage patterns

## Essential Flags

- `-i, --interactive` - Start in interactive mode (allows navigation and deletion)
- `-a, --apparent-size` - Show apparent file size instead of disk usage
- `-A, --aggregated` - Minimal output mode showing only aggregated results
- `-r, --recursive` - Recursively scan subdirectories (default behavior)
- `-c, --count-files` - Display number of files in each directory
- `-s, --no-colors` - Disable colored output
- `-h, --help` - Show help information
- `-V, --version` - Display version information

## Practical Examples

**Analyze current directory interactively:**
```bash
dua i
```

**Scan a specific directory:**
```bash
dua /var/log
```

**Get aggregated results without interactive mode:**
```bash
dua -A /home/user
```

**Show apparent size instead of actual disk usage:**
```bash
dua -a ~/Documents
```

**Display file count in addition to usage:**
```bash
dua -c /opt
```

**Scan entire filesystem from root:**
```bash
sudo dua /
```

## Important Notes

- Run with `sudo` for accurate results on directories you don't own
- Interactive mode provides deletion capabilities; use with care
- Apparent size differs from actual disk usage due to filesystem allocation
- For large filesystem scans, dua-cli is significantly faster than traditional `du`
- Press `q` to quit interactive mode, use arrow keys to navigate

**Warnings:**
- Deleting files in interactive mode cannot be undone
- May require elevated privileges for some system directories
- Very large directory trees may take time to scan initially

The guide is ready for immediate use and reference.
