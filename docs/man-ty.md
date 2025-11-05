# ty - An Extremely Fast Python Type Checker

`ty` is a high-performance Python type checker that validates your code for type errors quickly and efficiently.

## Common Use Cases

- Check a project or specific files for type errors with `ty check`
- Start a language server for IDE integration with `ty server`
- Override configuration settings on the command line with `-c`
- Watch files for changes and recheck automatically with `-W`
- Configure Python version and environment for type resolution

## Essential Flags

- `--project <PATH>` - Run within a specific project directory (discovers `pyproject.toml` and `.venv`)
- `--python <PATH>` - Point to a Python environment or interpreter for resolving imports
- `--python-version <VERSION>` - Specify Python version (3.7-3.14) for type resolution
- `--config-file <PATH>` - Use a custom `ty.toml` configuration file
- `-W, --watch` - Watch files for changes and recheck related files automatically
- `--output-format <FORMAT>` - Choose output format: `full`, `concise`, `gitlab`, or `github`
- `--error <RULE>`, `--warn <RULE>`, `--ignore <RULE>` - Control rule severity
- `--exclude <GLOB>` - Exclude files/directories using gitignore-style patterns
- `-v, --verbose` - Increase verbosity (`-vv`, `-vvv` for more detail)
- `--respect-ignore-files` - Honor `.gitignore` and standard ignore files during checking

## Practical Examples

```bash
# Check the entire project for type errors
ty check

# Check specific files or directories
ty check src/main.py tests/

# Watch mode: automatically recheck when files change
ty check -W

# Specify a custom Python environment
ty check --python /path/to/venv/bin/python

# Set Python version and get concise output
ty check --python-version 3.11 --output-format concise

# Check with custom configuration
ty check --config-file ty.toml

# Exclude test files from type checking
ty check --exclude "tests/**"

# Start the language server for IDE integration
ty server
```

## Important Notes

- If no project directory is specified, `ty` walks up the directory tree to find `pyproject.toml`
- The tool automatically discovers virtual environments (`.venv`) unless `--python` is set
- Python version detection follows this order: `pyproject.toml` → activated environment → latest stable version
- Configuration can be set in `pyproject.toml` or `ty.toml`, overridden by `-c` flags
- Exit code is 0 on success; use `--error-on-warning` to treat warnings as failures
