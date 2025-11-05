# nnn - The Unorthodox Terminal File Manager

A lightweight, efficient terminal file manager designed for quick navigation and file operations.

## Common Use Cases

- **Navigate directories** quickly with keyboard-driven interface
- **Browse and manage files** without leaving the terminal
- **Filter files** using regex or type-to-navigate mode
- **Preview files** and manage selections for batch operations
- **Manage bookmarks** and sessions for frequently-accessed locations

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-a` | Auto NNN_FIFO |
| `-b key` | Open bookmark by key (overrides -s/S) |
| `-c` | CLI-only opener (overrides -e) |
| `-d` | Detail mode with file information |
| `-e` | Open text files in $VISUAL/$EDITOR/vi |
| `-f` | Use readline history file |
| `-g` | Enable regex filters |
| `-H` | Show hidden files |
| `-i` | Display current file info |
| `-n` | Type-to-navigate mode |
| `-p file` | Write selection to file (use `-` for stdout) |
| `-Q` | Skip quit confirmation |
| `-s name` | Load session by name |
| `-S` | Persistent session mode |
| `-T key` | Set sort order (a/d/e/r/s/t/v) |
| `-U` | Show user and group ownership |
| `-V` | Display version |
| `-x` | Enable notifications and xterm title |
| `-0` | Use null separator in picker mode |

## Practical Examples

```bash
# Start nnn in current directory
nnn

# Start in specific directory
nnn /path/to/dir

# Show hidden files and detail mode
nnn -H -d

# Enable regex filters
nnn -g

# Type-to-navigate mode
nnn -n

# Open text files in editor
nnn -e

# Load a session
nnn -s mysession

# Persistent session
nnn -S

# Sort by modification time
nnn -T t

# Write selected files to file
nnn -p selections.txt

# Multiple flags combined
nnn -H -d -e -S
```

## Important Notes

- The tool uses a CLI-only mode by default unless configured otherwise
- Bookmarks require a key to be opened with `-b`
- Selection file uses `-` for stdout output
- Sort keys: a (default), d (date), e (extension), r (reverse), s (size), t (time), v (version)
- Key collision detection available with `-K`
- Null separator mode (`-0`) for safer picker mode with special characters

**Version**: v5.1
**License**: BSD 2-Clause
**Repository**: https://github.com/jarun/nnn
