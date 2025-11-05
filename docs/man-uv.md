# uv

An extremely fast Python package manager and project tool.

## Common Use Cases

- **Initialize a new Python project** with `uv init`
- **Add dependencies** to your project with `uv add`
- **Manage Python versions** with `uv python`
- **Run scripts and commands** with `uv run`
- **Manage virtual environments** with `uv venv`

## Essential Commands

- `uv run` - Run a command or script
- `uv init` - Create a new project
- `uv add <PACKAGES>` - Add dependencies to the project
- `uv remove <PACKAGES>` - Remove dependencies from the project
- `uv sync` - Update the project's environment
- `uv lock` - Update the project's lockfile
- `uv tree` - Display the project's dependency tree
- `uv python` - Manage Python versions and installations
- `uv venv` - Create a virtual environment
- `uv build` - Build Python packages into distributions and wheels

## Essential Flags

- `-q, --quiet` - Use quiet output
- `-v, --verbose` - Use verbose output
- `--color <COLOR_CHOICE>` - Control color in output (auto, always, never)
- `--offline` - Disable network access
- `--no-cache` - Avoid using cache, use temporary directory instead
- `--python <PYTHON>` - Specify Python interpreter for resolving and syncing
- `--project <PROJECT>` - Run command within the given project directory
- `--no-progress` - Hide all progress outputs
- `--version` - Display the uv version
- `--help` - Display help for a command

## Add Command Flags

- `--dev` - Add requirements to development dependency group
- `--editable` - Add requirements as editable
- `--optional <OPTIONAL>` - Add to optional dependencies for the specified extra
- `--group <GROUP>` - Add to the specified dependency group
- `-r, --requirements <REQUIREMENTS>` - Add all packages from a requirements.txt file
- `-U, --upgrade` - Allow package upgrades, ignoring pinned versions
- `--no-sync` - Avoid syncing the virtual environment after adding
- `--workspace` - Add the dependency as a workspace member

## Practical Examples

```bash
# Create a new Python project
uv init my_project

# Add a specific package version
uv add "ruff==0.5.0"

# Add a development dependency
uv add pytest --dev

# Add multiple packages
uv add requests numpy pandas

# Remove a package
uv remove requests

# Create a virtual environment
uv venv

# Run a Python script
uv run script.py

# Run a command with uv
uv run python --version

# Display dependency tree
uv tree

# Sync project environment
uv sync

# Update lockfile
uv lock
```

## Important Notes

- `uv` caches package data by default; use `--no-cache` to disable caching
- Configuration is discovered from `pyproject.toml` or `uv.toml`; use `--no-config` to disable
- The `--managed-python` flag requires use of uv-managed Python versions
- Network access can be disabled with `--offline` for offline operations
- Use `uv help <COMMAND>` for detailed information on any subcommand
- Python version management requires the `python` subcommand (separate from global options)
