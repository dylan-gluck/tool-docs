# fish - The Friendly Interactive Shell

Fish is a smart and user-friendly command-line shell with modern features like syntax highlighting, autosuggestions, and tab completion. It's designed for interactive use and focuses on simplicity and discoverability.

## Common Use Cases

- Run fish as your default interactive shell for better user experience
- Write shell scripts with cleaner, more intuitive syntax than bash or zsh
- Leverage powerful auto-completion and tab completion features
- Use fish functions and abbreviations for frequently-used commands
- Configure shell behavior with the Web-based configuration interface

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-c` | Execute the specified command string and exit |
| `-l` | Login shell - read login configuration |
| `-i` | Interactive shell - read interactive configuration |
| `-P` | Private mode - disable history and prevent history writing |
| `-n` | No configuration files - skip reading config files |
| `-p` | Profile mode - print timing information for startup |
| `--version` | Display fish version number |
| `-d` | Evaluate the specified expression |

## Practical Examples

**Start an interactive fish shell**:
```bash
fish
```

**Execute a single command in fish and exit**:
```bash
fish -c "echo 'Hello from fish'"
```

**Run fish as a login shell**:
```bash
fish -l
```

**Start fish without loading configuration**:
```bash
fish -n
```

**Run fish in private mode (no history saved)**:
```bash
fish -P
```

**Check your fish version**:
```bash
fish --version
```

**Create a fish function for repeated commands**:
```bash
function ll
    ls -lh $argv
end
```

## Important Notes

- Fish syntax differs from bash/zsh - learning resources are essential before switching
- History is stored in `~/.local/share/fish/fish_history`
- Configuration is stored in `~/.config/fish/config.fish`
- Use `funcsave` to permanently save custom functions
- The Web UI is accessible via `fish_config` command for GUI-based configuration
- Fish is POSIX-incompatible by design for better user experience
- Use `abbr` to create abbreviations that expand on space
- Auto-completion is context-aware and customizable
