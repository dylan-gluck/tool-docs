# ncdu - NCurses Disk Usage

Analyze disk usage in directories interactively with a TUI-based interface.

## Common Use Cases

- **Scan current directory**: `ncdu .` - Launch interactive disk usage analyzer
- **Scan specific path**: `ncdu /path/to/directory` - Analyze disk usage in a single location
- **Stay on same filesystem**: `ncdu -x /` - Avoid crossing filesystem boundaries when scanning root
- **Export scan results**: `ncdu -o results.json /path` - Save analysis for later review
- **Read-only mode**: `ncdu -r /path` - View disk usage without delete/shell capabilities

## Essential Flags

- `-h, --help` - Display help message
- `-x, --one-file-system` - Stay on the same filesystem, don't cross boundaries
- `--exclude PATTERN` - Skip files matching the specified pattern
- `-X, --exclude-from FILE` - Exclude files matching patterns listed in a file
- `--exclude-caches` - Skip directories containing CACHEDIR.TAG files
- `-o FILE` - Export scan results to JSON format
- `-O FILE` - Export scan results to binary format
- `-c, --compress` - Compress exported JSON with Zstandard
- `-r` - Read-only mode (disables deletion and shell spawning)
- `-q, --slow-ui-updates` - Quiet mode with 2-second refresh interval
- `-t NUM` - Use multiple threads for faster scanning
- `--si` - Use base 10 (SI) prefixes instead of binary (KiB/GiB)
- `--apparent-size` - Show apparent file size instead of disk usage
- `--sort COLUMN-(asc/desc)` - Sort by: disk-usage, name, apparent-size, itemcount, or mtime
- `--group-directories-first` - Display directories before files in sorting

## Practical Examples

```bash
# Interactive analysis of current directory
ncdu .

# Analyze /home without crossing filesystem boundaries
ncdu -x /home

# Export scan to JSON file
ncdu -o analysis.json /var

# Exclude node_modules and .git during scan
ncdu --exclude node_modules --exclude .git .

# Scan with 4 threads for faster analysis
ncdu -t 4 /large/directory

# View disk usage in SI units (base 10)
ncdu --si /

# Read-only mode - prevents accidental deletion
ncdu -r /sensitive/data

# Import previously exported scan
ncdu -f analysis.json
```

## Important Notes

- Interactive mode is the default; use `-0` for non-interactive (no UI) or `-1` for minimal UI
- File deletion is enabled by default in interactive mode; use `-r` to disable
- Symbolic links are not followed by default; use `-L` to enable
- Scanning large directories may take time; use `-t NUM` for parallel scanning
- Export format with `-o` is JSON; use `-c` flag to compress the output
