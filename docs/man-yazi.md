# yazi - Blazing Fast Terminal File Manager

A fast and modern terminal file manager written in Rust, designed for speed and ease of use. Features async I/O, smooth animations, and intuitive keyboard navigation.

## Common Use Cases

- Browse and navigate directories efficiently in the terminal
- Rename, copy, and delete files with keyboard shortcuts
- Preview files (images, text, code) before opening them
- Manage multiple directories with tabs
- Integrate with system commands for advanced workflows

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-h, --help` | Display help information and available commands |
| `--version` | Show version information |
| `-c, --cwd <PATH>` | Open yazi in a specific directory |
| `-p, --print <PATH>` | Print the file path at exit (useful for shell integration) |
| `--local-events` | Emit events for local configuration only |
| `--debug` | Enable debug logging output |

## Practical Examples

**Open yazi in current directory:**
```bash
yazi
```

**Open yazi in a specific directory:**
```bash
yazi /path/to/directory
```

**Open yazi and print selected file path:**
```bash
yazi --print ~/Downloads
```

**Open yazi with debug output:**
```bash
yazi --debug
```

**Navigate to a directory from yazi selection (shell integration):**
```bash
cd "$(yazi)"
```

**Use yazi in a script to select a file:**
```bash
selected_file=$(yazi --print /home/user/documents)
```

## Important Notes

- yazi uses keyboard navigation by default (hjkl for movement, common vi keybindings)
- Press `?` inside yazi to view available keybindings
- Supports customization through `~/.config/yazi/yazi.toml` configuration file
- Image previews require appropriate terminal support
- Exit with `q` to quit the file manager
- Use shell integration for better directory navigation experience (particularly useful with cd command piping)

## Quick Navigation Keys

- `j/k` or arrow keys - Move down/up
- `h/l` - Go to parent/open directory
- `y/d/c` - Copy/cut/paste operations
- `/` - Search files
- `:` - Command mode for advanced operations
- `q` - Quit yazi
