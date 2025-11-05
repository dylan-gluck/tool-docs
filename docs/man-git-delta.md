# git-delta

A viewer for git and diff output that adds syntax highlighting, side-by-side diffs, and interactive navigation to standard git diff and patch output.

## Common Use Cases

- Enhance `git diff` output with syntax highlighting and improved visual formatting
- Display diffs in side-by-side layout for easier comparison
- Navigate between file changes using keyboard shortcuts
- Handle git blame output with customizable formatting and color coding
- Process grep output (ripgrep or classic format) with enhanced styling
- Diff two files directly using delta as a viewer

## Essential Flags

- `--dark` / `--light` - Use default colors appropriate for dark or light terminal backgrounds
- `-s, --side-by-side` - Display diffs in side-by-side layout for easier comparison
- `-n, --line-numbers` - Display line numbers next to the diff
- `--navigate` - Activate diff navigation (use 'n' to jump forwards, 'N' backwards)
- `--syntax-theme <THEME>` - Choose a syntax-highlighting theme (use `--show-syntax-themes` to see available themes)
- `--features <FEATURES>` - Activate named collections of delta options from git config
- `--tabs <N>` - Replace tab characters with this many spaces (default: 8)
- `--max-line-length <N>` - Truncate lines longer than this (default: 3000, 0 = no truncation)
- `--paging <auto|always|never>` - Whether to use a pager when displaying output
- `--keep-plus-minus-markers` - Prefix added/removed lines with +/- as git does

## Practical Examples

```bash
# Basic usage with git
git diff | delta

# Side-by-side diff with line numbers
git diff | delta --side-by-side --line-numbers

# Diff two files directly
delta file1.txt file2.txt

# Use with navigation
git log -p | delta --navigate

# Apply a theme
git show | delta --syntax-theme monokai

# Display git blame with custom formatting
git blame file.txt | delta

# Use with grep output
rg pattern | delta

# Set dark theme for terminal
delta --dark

# Show available syntax themes
delta --show-syntax-themes

# Display active configuration
delta --show-config
```

## Important Notes

- Delta is typically used as a pager for git: configure it in `.git/config` or globally in `.gitconfig`
- By default, delta removes the leading +/- markers from diff lines (use `--keep-plus-minus-markers` to restore them)
- The `--color-only` option preserves input structure while applying colors (useful when delta is used as `interactive.diffFilter`)
- Line wrapping in side-by-side mode is controlled by `--wrap-max-lines` (default: 2) and `--wrap-right-percent` (default: 37.0)
- Syntax highlighting stops after `--max-syntax-highlighting-length` characters (default: 400) to avoid slowdowns on minified or very long lines
- Use `--list-syntax-themes` to list all available syntax themes, or `--show-syntax-themes` to preview them with sample diffs
