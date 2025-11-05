# zoxide - A smarter cd command

zoxide is a fast directory jumper that tracks your most-used directories and allows quick navigation using fuzzy matching.

## Common Use Cases

- Jump to frequently visited directories with just a few keystrokes
- Quickly navigate without typing full paths
- Replace the standard `cd` command with a faster, smarter alternative
- Combine with fuzzy matching to find directories you haven't visited recently
- Maintain an automatic history of directory visits across shell sessions

## Essential Flags & Commands

| Command | Purpose |
|---------|---------|
| `z <dir>` | Jump to a directory matching the pattern |
| `z -` | Jump to the previous directory |
| `zi <dir>` | Interactive search with fuzzy matching |
| `zoxide init <shell>` | Initialize zoxide for your shell (bash, zsh, fish) |
| `zoxide query <dir>` | Query the database for matching directory |
| `zoxide add <path>` | Manually add a directory to the database |
| `zoxide remove <path>` | Remove a directory from the database |
| `zoxide import --from <format>` | Import directory history from other tools |

## Practical Examples

**Jump to a frequently visited project:**
```bash
z proj
# Jumps to your most-visited directory matching "proj"
```

**Interactive directory selection:**
```bash
zi dow
# Opens fuzzy search for directories matching "dow"
```

**Return to previous directory:**
```bash
z -
# Same as `cd -` but works with zoxide
```

**Initialize zoxide in your shell:**
```bash
# Add to ~/.bashrc or ~/.zshrc
eval "$(zoxide init bash)"
eval "$(zoxide init zsh)"
```

**Import history from autojump:**
```bash
zoxide import --from autojump ~/.local/share/autojump/autojump.txt
```

## Important Notes

- zoxide requires shell integration via `eval "$(zoxide init <shell>)"` in your rc file
- The tool learns from your `cd` history automatically after initialization
- Directory scores increase with frequency of visits and recency
- Use `zi` for interactive fuzzy matching when you're unsure of the exact directory name
- For best results, keep zoxide initialized in your main shell configuration file
