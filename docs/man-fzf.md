# fzf - Interactive Fuzzy Finder

An interactive filter program for any kind of list using fuzzy matching. Quickly type patterns with omitted characters to find results.

## Common Use Cases

- **Filter command output** - Pipe data to fzf for interactive selection
- **Multi-select from lists** - Select multiple items with Tab/Shift+Tab
- **File and directory browsing** - Walk filesystem and filter results
- **Preview content** - Show previews of items while filtering
- **Shell integration** - Use in scripts for interactive workflows

## Essential Flags

| Flag | Description |
|------|-------------|
| `-e, --exact` | Enable exact-match instead of fuzzy matching |
| `-i, --ignore-case` | Case-insensitive matching |
| `--smart-case` | Case-sensitive only if pattern contains uppercase (default) |
| `-m, --multi[=MAX]` | Enable multi-select with Tab/Shift+Tab |
| `-q, --query=STR` | Start with initial query string |
| `--preview=COMMAND` | Run command to preview highlighted line (use `{}` for current item) |
| `--layout=LAYOUT` | Choose layout: default, reverse, or reverse-list |
| `--height=HEIGHT` | Display in fixed height window instead of fullscreen |
| `-1, --select-1` | Auto-select if only one match |
| `-0, --exit-0` | Exit with no output if no matches |

## Practical Examples

```bash
# Basic filtering of directory contents
ls | fzf

# Open file in editor with fuzzy search
vim $(fzf)

# Multi-select files and pass to command
find . -type f | fzf -m | xargs tar -czf archive.tar.gz

# Preview file contents while filtering
fzf --preview 'cat {}'

# Kill process with fuzzy matching
ps aux | fzf | awk '{print $2}' | xargs kill

# Search with initial query
fzf -q "pattern"

# Search with reverse layout and fixed height
fzf --layout=reverse --height 50%
```

## Important Notes

- **Fuzzy matching** is enabled by default; use `-e` for exact matching
- **Multi-select** uses Tab and Shift+Tab to toggle selections
- **Preview command** uses `{}` as placeholder for the current line
- **Default ANSI color processing** is disabled; use `--ansi` to enable
- **FZF_DEFAULT_COMMAND** environment variable overrides default input method
- **FZF_DEFAULT_OPTS** can set persistent default options
