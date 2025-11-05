# Starship - The Minimal, Blazing Fast Prompt

Starship is a minimal, fast, and infinitely customizable shell prompt written in Rust. It works with any shell and provides context-aware information (git status, language versions, execution time) with a beautiful, modern interface.

## Common Use Cases

- Display git branch and repository status in your shell prompt
- Show programming language versions for the current project
- Monitor command execution time and exit codes
- Customize your shell prompt with modules and themes
- Create consistent prompts across multiple shells (bash, zsh, fish, powershell)

## Essential Flags & Commands

| Command | Purpose |
|---------|---------|
| `starship init <shell>` | Initialize starship for your shell (bash, zsh, fish, powershell) |
| `starship config` | Open the configuration file in your default editor |
| `starship preset` | List and apply pre-built configuration presets |
| `starship module` | Interact with individual modules and their configuration |
| `starship completions <shell>` | Generate shell completions for faster command entry |
| `--version` | Display the installed version of starship |
| `--config <path>` | Use a specific configuration file instead of the default |
| `prompt` | Generate the prompt string for display |

## Practical Examples

**Initialize starship in your shell:**
```bash
# For zsh (add to ~/.zshrc)
eval "$(starship init zsh)"

# For bash (add to ~/.bashrc)
eval "$(starship init bash)"

# For fish (add to ~/.config/fish/config.fish)
starship init fish | source
```

**Open the configuration file for editing:**
```bash
starship config
```

**Apply a preset theme:**
```bash
starship preset nerd-font-symbols
starship preset pastel-powerline
```

**Generate completions:**
```bash
starship completions zsh > ~/.zsh/completions/_starship
```

**Use a custom configuration file:**
```bash
starship init zsh --config /path/to/custom/starship.toml
```

## Important Notes

- Configuration is stored in `~/.config/starship.toml` by default
- Requires a Nerd Font for best visual results with symbols and icons
- Minimal performance impact (written in Rust) even with multiple modules enabled
- Each module can be individually enabled/disabled in the config file
- Starship detects project types (Rust, Node.js, Python, etc.) automatically and shows relevant version info
- Git information updates only when inside a git repository
