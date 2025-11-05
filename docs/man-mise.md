# mise - Polyglot Runtime Manager

A fast, flexible tool for managing multiple programming language runtimes, Node versions, Python versions, and other development tools. mise replaces tools like nvm, pyenv, and rbenv with a single unified interface.

## Common Use Cases

- Install and switch between multiple versions of programming languages
- Manage per-project runtime versions with `.mise.toml` configuration
- Run tasks defined in your project configuration
- Set global default versions for any tool
- Automatically activate correct tool versions when entering directories
- Replace nvm, pyenv, rbenv, and other version managers with one tool

## Essential Flags

| Flag | Purpose |
|------|---------|
| `install` | Install a new version of a tool |
| `use` | Set which version of a tool to use (current directory or globally) |
| `list` / `ls` | Show installed versions of a tool |
| `uninstall` | Remove an installed version |
| `global` | Set global default version (use with `--` flag) |
| `local` | Set local version for current directory |
| `activate` | Print shell activation command for mise |
| `exec` | Execute a command with specific tool versions active |
| `run` / `r` | Run tasks defined in `.mise.toml` |

## Practical Examples

### Install and List Versions
```bash
# Install Node.js v18.0.0
mise install node@18.0.0

# List all installed Node versions
mise list node

# Install the latest stable version
mise install node@latest
```

### Set Active Versions
```bash
# Use Node v18 in current directory (creates .mise.toml)
mise use node@18

# Set global default Node version
mise use --global node@20

# Use multiple tools in a project
mise use node@18 python@3.11 ruby@3.2
```

### Run Tasks and Commands
```bash
# Run a task defined in .mise.toml
mise run build

# Execute a command with specific versions active
mise exec node@18 -- node app.js

# List all available tasks
mise tasks
```

### Shell Integration
```bash
# Add mise to your shell (add to ~/.bashrc or ~/.zshrc)
eval "$(mise activate bash)"

# Now versions automatically activate based on .mise.toml
cd my-project  # Automatically uses versions from .mise.toml
```

## Important Notes

- mise is a drop-in replacement for nvm, pyenv, rbenv, and similar tools
- Configuration is stored in `.mise.toml` files in your project (and home directory for global settings)
- Always run `eval "$(mise activate)"` in your shell for automatic version switching
- Use `mise --version` to check installed version
- Run `mise doctor` to diagnose configuration issues
- The `use` command without flags sets local versions; add `--global` for system-wide defaults
