# nnn - The Unorthodox Terminal File Manager

nnn (Nnn's Not Noice) is a performance-optimized, feature-packed terminal file manager with seamless desktop integration, type-to-nav mode, disk usage analysis, bookmarks, contexts, and plugin support.

## Common Use Cases

- Fast file browsing and navigation in the terminal
- Quick file searching with type-to-nav mode and regex filters
- Multi-context file management (open 4 locations simultaneously)
- Disk usage analysis with sorting by size/usage
- Visual file selection and batch operations (copy, move, delete, link, archive)
- Creating and managing bookmarks for frequently accessed locations
- Session management to save and restore workflow states

## Essential Flags

| Flag | Description |
|------|-------------|
| `-d` | Detail mode (shows more file information) |
| `-H` | Show hidden files |
| `-h` | Show help and exit |
| `-n` | Start in type-to-nav mode (search-as-you-type) |
| `-s name` | Load a session by name |
| `-S` | Persistent session (auto-save on exit) |
| `-T key` | Set sort order (a/d/e/r/s/t/v for aparent/disk/extension/reverse/size/time/version) |
| `-e` | Open text files in $VISUAL or $EDITOR |
| `-p file` | Copy selection to file (or stdout with `-`) |
| `-b key` | Open bookmark by key |

## Practical Examples

```bash
# Open nnn in current directory
nnn

# Open nnn with hidden files visible
nnn -H

# Start in type-to-nav mode (search-as-you-type)
nnn -n

# Open specific directory
nnn /path/to/directory

# Load previous session
nnn -s mywork

# Sort by disk usage
nnn -T d

# List files larger than 1MB in current directory
find -maxdepth 1 -size +1M -print0 | nnn

# Copy selected files to stdout
nnn -p -
```

## Important Notes

- Press `?` inside nnn to view the complete keybind list
- Directories are always shown first, followed by files
- Selection is shared between nnn instances (stored in `.selection` file)
- Configuration is environment-variable based (no config files needed)
- Bookmark locations: `${XDG_CONFIG_HOME:-$HOME/.config}/nnn/bookmarks`
- Session files: `${XDG_CONFIG_HOME:-$HOME/.config}/nnn/sessions`
- Use `NNN_BMS` to define bookmark shortcuts and `NNN_PLUG` to add custom plugins
- Press `-` to return to previous directory; `~` to go home

## Configuration Environment Variables

Key variables to customize behavior:

- `NNN_OPTS` - Binary options (e.g., `export NNN_OPTS="cEnrx"`)
- `NNN_BMS` - Bookmarks as key:path pairs (e.g., `d:$HOME/Docs;D:$HOME/Downloads`)
- `NNN_PLUG` - Plugin shortcuts (e.g., `f:finder;o:fzopen`)
- `NNN_COLORS` - Custom context colors
- `NNN_FCOLORS` - File-type specific colors
- `NNN_TRASH` - Trash command instead of rm (e.g., `trash` on macOS)

