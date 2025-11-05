# pipx

Install and execute apps from Python packages in isolated Virtual Environments.

## Common Use Cases

- Install Python CLI tools globally without dependency conflicts
- Run temporary CLI tools without permanent installation
- Manage multiple versions of Python applications
- Inject additional packages into existing pipx environments
- Upgrade installed applications and shared libraries

## Essential Flags

| Flag | Description |
|------|-------------|
| `--global` | Perform action globally for all users |
| `--quiet, -q` | Reduce output verbosity (can be used multiple times up to 2x) |
| `--verbose, -v` | Increase output verbosity (can be used multiple times up to 3x) |
| `--version` | Print version and exit |
| `-h, --help` | Show help message |

## Key Subcommands

- `install [PACKAGE]` - Install a package
- `uninstall [PACKAGE]` - Uninstall a package
- `list` - List installed packages
- `upgrade [PACKAGE]` - Upgrade a specific package
- `upgrade-all` - Upgrade all installed packages
- `run [PACKAGE]` - Download and run a package in temporary virtual environment
- `inject [PACKAGE] [REQUIREMENTS]` - Install packages into existing Virtual Environment
- `pin [PACKAGE]` - Pin package to prevent upgrades
- `unpin [PACKAGE]` - Unpin package to allow upgrades
- `ensurepath` - Add pipx directories to PATH

## Practical Examples

```bash
# Install a Python application globally
pipx install black

# List all installed packages
pipx list

# Upgrade a specific package
pipx upgrade black

# Upgrade all packages at once
pipx upgrade-all

# Run a package without installing (temporary)
pipx run black --version

# Uninstall a package
pipx uninstall black

# Inject additional package into existing environment
pipx inject black flake8
```

## Environment Variables

- `PIPX_HOME` - Override default pipx location (default: ~/.local/pipx)
- `PIPX_BIN_DIR` - Override app installation directory (default: ~/.local/bin)
- `PIPX_MAN_DIR` - Override manual page directory (default: ~/.local/share/man)
- `PIPX_DEFAULT_PYTHON` - Override default Python interpreter
- `PIPX_USE_EMOJI` - Control emoji output

## Important Notes

- Virtual Environments are isolated by default to prevent dependency conflicts
- Apps are symlinked to `~/.local/bin` (ensure this is in your PATH)
- Use `pipx ensurepath` to automatically add necessary directories to PATH
- The `--global` option requires appropriate permissions for system-wide installations
