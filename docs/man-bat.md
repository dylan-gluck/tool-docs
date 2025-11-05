# bat - A cat(1) Clone with Syntax Highlighting and Git Integration

A cat clone that displays file contents with syntax highlighting, line numbers, Git diff markers, and terminal decorations. Perfect for reading code and structured text files with enhanced visual feedback.

## Common Use Cases

- Display files with syntax highlighting for better code readability
- View only specific line ranges within large files
- Show Git modifications with diff context
- Display non-printable characters and binary content
- Use different themes and styles for different viewing preferences

## Essential Flags

| Flag | Description |
|------|-------------|
| `-A, --show-all` | Display non-printable characters (spaces, tabs, newlines) using Unicode or caret notation |
| `-l, --language <language>` | Explicitly set syntax highlighting language (e.g., `cpp`, `md`, `python`) |
| `-n, --number` | Show line numbers only (alias for `--style=numbers`) |
| `-r, --line-range <N:M>` | Display only specified line range (e.g., `30:40`, `:40`, `40:`, `30:+10`) |
| `-H, --highlight-line <N:M>` | Highlight specified lines with different background color |
| `-d, --diff` | Show only lines added/removed/modified relative to Git index |
| `--diff-context <N>` | Include N lines of context around diff changes |
| `-S, --chop-long-lines` | Truncate lines longer than screen width |
| `--theme <theme>` | Set syntax highlighting theme (use `--list-themes` to view available) |
| `--style <components>` | Configure display elements: `numbers`, `changes`, `grid`, `header-filename`, `rule`, `snip` |
| `-p, --plain` | Show plain text without decorations; `-pp` also disables paging |
| `--list-languages` | Display all supported languages for syntax highlighting |
| `-P, --paging never` | Disable automatic paging |

## Practical Examples

```bash
# Basic file display with syntax highlighting
bat myfile.py

# Show specific lines only
bat --line-range 10:20 script.sh

# Display with line numbers and Git diff markers
bat --style=numbers,changes myfile.js

# Highlight lines 5-15 with context
bat --highlight-line 5:15 data.json

# Show non-printable characters
bat --show-all config.txt

# View Git modifications with 3-line context
bat --diff --diff-context 3 changes.py

# Set explicit language syntax highlighting
bat --language python unknown_file

# Display without paging for piping to other commands
bat -P large_file.log | grep "ERROR"
```

## Important Notes

- Default pager is `less`; control with `--paging` or set `BAT_PAGING` environment variable
- Use `--file-name` when piping from stdin to enable proper syntax detection
- Line range syntax: `N:M` (range), `:M` (1 to M), `N:` (N to end), `N:+M` (N to N+M)
- Set default theme via `BAT_THEME` environment variable or configuration file
- Use `bat cache` to customize syntaxes and themes
- Output is automatically piped without colors unless `--force-colorization` is used
