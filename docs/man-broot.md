# broot - Fast Tree View and File Navigation

A smart and fast interactive file tree browser for the terminal. Broot lets you explore large directory structures quickly, search for files, and execute commands on them.

## Common Use Cases

- **Navigate directories visually**: Explore directory trees with instant loading and syntax highlighting
- **Search and filter files**: Find files by name, extension, or pattern interactively
- **Preview file contents**: View file previews directly in the interface
- **Execute commands on files**: Run custom commands on selected files
- **Replace common patterns**: Use custom verbs to extend functionality

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-c` | Display git status and file details in tree view |
| `-i` | Show hidden files (toggle with Alt+H in interactive mode) |
| `-d` | Dry run mode (show what would happen without executing) |
| `-s` | Sort files by size or other criteria |
| `--cmd` | Execute a command and exit (non-interactive mode) |
| `-t` | Show file tree without entering interactive mode |
| `--only-folders` | Show only directories, hide files |
| `--no-git-ignore` | Don't respect .gitignore rules |

## Practical Examples

```bash
# Open interactive file tree in current directory
br

# Show git status and file info with git info column
br -g

# Include hidden files in the tree
br -i

# Sort by file size
br -s

# Navigate to a specific directory and open tree
br /path/to/directory

# Search for files matching pattern (interactive)
br
# Then type the search pattern

# Use regex search with colon syntax
br
# Type `:regex_pattern` to search with regex

# Execute a verb on a file (e.g., open in editor)
br --cmd "edit /path/to/file"

# Show only directories
br --only-folders

# Non-interactive tree output
br -t /path/to/directory
```

## Interactive Mode Shortcuts

| Shortcut | Action |
|----------|--------|
| `Enter` | Open selected file or directory |
| `Alt+Enter` | Execute verb on selected item |
| `Ctrl+S` | Toggle sort order |
| `Alt+H` | Toggle hidden files display |
| `?` | Show help menu |
| `/` | Start name search |
| `:` | Start regex search |
| `Esc` | Clear search or exit tree |
| `Ctrl+C` | Exit broot |

## Important Notes

- Broot respects `.gitignore` by default; use `--no-git-ignore` to override
- Custom verbs can be configured in `~/.config/broot/launcher/verbs.hjson`
- Use `:` prefix for regex searches instead of simple wildcard matching
- The tool excels with large directory trees (10,000+ files) due to smart filtering
- File previews appear in a side panel when a single file is selected
- Configuration files are stored in `~/.config/broot/`
