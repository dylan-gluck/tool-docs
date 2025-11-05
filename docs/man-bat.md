# bat - Cat Clone with Syntax Highlighting

A modern replacement for `cat` that adds syntax highlighting, line numbers, and Git integration to display file contents with style.

## Common Use Cases

- Display files with syntax highlighting for code readability
- Show line numbers for easy reference and navigation
- Integrate with Git to highlight changes in staged/unstaged files
- Display files with custom themes and formatting options
- View multiple files with clear visual separators

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-n, --number` | Show line numbers |
| `-A, --show-all` | Display non-printing characters (tabs, line breaks, etc.) |
| `--theme <THEME>` | Set the color theme (default: Monokai Extended) |
| `-l, --language <LANG>` | Force syntax highlighting for a specific language |
| `--style <STYLE>` | Choose output style: full, plain, changes, header |
| `-p, --plain` | Display file without syntax highlighting or line numbers |
| `--color <WHEN>` | Control coloring: auto, always, never |
| `-H, --highlight-line <N>` | Highlight a specific line number |
| `--tabs <N>` | Set tab width (default: 4 spaces) |
| `-r, --range <START:END>` | Display only a specific range of lines |

## Practical Examples

```bash
# Basic file display with syntax highlighting
bat myfile.py

# Show line numbers
bat -n script.sh

# Display with custom theme
bat --theme Dracula code.js

# Show line numbers and non-printing characters
bat -n -A config.yaml

# View specific line range (lines 10-20)
bat --range 10:20 largefile.py

# Force language highlighting when extension is unclear
bat -l python conffile

# Display file without highlighting (plain text mode)
bat -p README.md

# Highlight a specific line while showing context
bat -H 42 script.py

# Pipe command output to bat for highlighting
curl https://example.com | bat -l html
```

## Important Notes

- **Syntax detection**: bat automatically detects syntax based on file extension; use `-l` to override
- **Git integration**: When piped with Git output or in a Git repo, bat can highlight changes
- **Default theme**: Monokai Extended is the default but check your system theme compatibility
- **Color output**: bat automatically detects terminal capabilities; use `--color` to force behavior
- **Performance**: Works great for single files but consider performance with very large files
- **Installation**: Available via Homebrew (`brew install bat`), package managers, or from source

## Common Workflows

```bash
# View diff with syntax highlighting
git diff | bat

# List available themes
bat --list-themes

# List supported languages
bat --list-languages

# Combine with grep to highlight matches
grep -n "error" logfile.txt | bat -p
```

**bat** is ideal for developers who spend time reading code and want better visibility with minimal effort. It's a drop-in replacement for `cat` with sensible defaults and powerful customization options.
