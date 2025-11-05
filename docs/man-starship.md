# starship

The cross-shell prompt for astronauts. A minimal, fast, and customizable prompt engine that works with any shell.

## Common Use Cases

- Initialize starship in your shell configuration to replace your default prompt
- Configure and customize the prompt appearance and modules
- Debug prompt performance by checking module timing
- Generate shell completions for bash, zsh, fish, or powershell
- Explain which modules are currently displayed in your prompt
- View and manage preset configurations

## Essential Commands

- `starship init [SHELL]` - Print the shell function to execute starship (add to shell config)
- `starship config` - Edit the starship configuration interactively
- `starship prompt` - Print the full starship prompt
- `starship module [MODULE]` - Print output of a specific prompt module
- `starship timings` - Show performance timing for all active modules
- `starship explain` - Display information about currently active modules
- `starship preset [PRESET]` - View a preset configuration
- `starship print-config` - Print the computed starship configuration
- `starship completions [SHELL]` - Generate shell completions
- `starship toggle [MODULE]` - Enable or disable a specific module

## Setup & Configuration

**Installation**: Install via package manager (brew, cargo, etc.) then initialize in shell:

```bash
# Add to ~/.bashrc, ~/.zshrc, or equivalent
eval "$(starship init bash)"
eval "$(starship init zsh)"
```

**Edit config** (creates `~/.config/starship.toml` if it doesn't exist):

```bash
starship config
```

**View computed configuration**:

```bash
starship print-config
```

## Troubleshooting & Diagnostics

**Check which modules are active** and what they display:

```bash
starship explain
```

**Identify slow modules** causing prompt latency:

```bash
starship timings
```

**View help for a specific command**:

```bash
starship [COMMAND] --help
```

## Important Notes

- Starship requires your shell configuration to execute `starship init [shell]` to function
- Configuration is stored in `~/.config/starship.toml` (TOML format)
- Module timings help identify performance bottlenecks in your prompt
- Works with bash, zsh, fish, powershell, and other POSIX shells
- Use `starship bug-report` to generate diagnostic information for GitHub issues
