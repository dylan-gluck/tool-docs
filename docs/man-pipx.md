# pipx - Python Package in Isolated Environments

Execute and install Python packages in isolated virtual environments with a single command.

## Common Use Cases

- Install CLI tools written in Python globally without dependency conflicts
- Run Python scripts with specific dependencies in isolation
- Upgrade, list, and manage Python application environments
- Remove unused Python applications cleanly
- Inject additional packages into existing pipx-managed environments

## Essential Flags

| Flag | Purpose |
|------|---------|
| `--python PY` | Use a specific Python interpreter version |
| `--pip-args ARGS` | Pass arguments to pip during installation |
| `--include-deps` | Include all dependencies when listing packages |
| `--upgrade` | Upgrade the app to the latest version |
| `--force` | Force reinstall even if already installed |
| `--verbose` | Show detailed output during operations |
| `--index-url URL` | Specify a custom PyPI index |

## Practical Examples

```bash
# Install a Python CLI tool globally (e.g., black code formatter)
pipx install black

# Install a specific version of a package
pipx install 'black==22.3.0'

# Run a Python package without installing (one-off execution)
pipx run poetry --version

# List all installed pipx packages
pipx list

# Upgrade a specific installed application
pipx upgrade black

# Upgrade all pipx-managed applications
pipx upgrade-all

# Remove an application
pipx uninstall black

# Install from a git repository
pipx install git+https://github.com/user/repo.git

# Inject additional packages into existing environment
pipx inject black pytest

# Specify Python version for installation
pipx install --python python3.11 myapp
```

## Important Notes

- Each application runs in its own isolated virtual environment, preventing dependency conflicts
- Use `pipx run` to execute packages without persistent installation
- `pipx list --include-deps` shows all dependencies for each installed package
- Default installation location is `~/.local/pipx/` on Unix-like systems
- Requires Python 3.6+ and pip to be installed
- Use `pipx ensurepath` to add pipx-managed binaries to your PATH
- Cache location is `~/.cache/pipx` and can be cleared safely if needed

