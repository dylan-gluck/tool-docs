# ruff

An extremely fast Python linter and code formatter.

## Common Use Cases

- **Lint Python files** - Check for code style violations and potential errors
- **Auto-fix violations** - Automatically resolve lint violations in your code
- **Format code** - Apply consistent formatting across Python files
- **View rule explanations** - Understand specific linting rules and their purpose
- **Watch mode** - Re-run linting automatically when files change

## Essential Commands & Flags

### Check (Linting)

**`ruff check [FILES]`** - Run linter on files or directories (default: current directory)

- `--fix` - Automatically fix violations
- `--unsafe-fixes` - Include fixes that may not retain original code intent
- `--show-fixes` - Display all fixed violations
- `--diff` - Show diff of changes without writing files
- `--watch` / `-w` - Re-run on file changes
- `--select <RULES>` - Enable specific rule codes
- `--ignore <RULES>` - Disable specific rule codes
- `--statistics` - Show counts for every rule with violations
- `--add-noqa` - Automatically add `# noqa` directives to failing lines

### Format (Code Formatting)

**`ruff format [FILES]`** - Format Python files (default: current directory)

- `--check` - Exit with non-zero if files would change (don't modify files)
- `--diff` - Show formatting changes without writing files
- `--line-length <NUM>` - Set maximum line length
- `--range <START>:<END>` - Format specific line ranges

### Other Commands

- `ruff rule <RULE>` / `ruff rule --all` - Explain specific rules or all rules
- `ruff config` - List available configuration options
- `ruff clean` - Clear caches in current directory

### Global Options

- `--config <PATH>` - Path to TOML configuration file (pyproject.toml or ruff.toml)
- `--isolated` - Ignore all configuration files
- `-v, --verbose` - Enable verbose logging
- `-q, --quiet` - Print diagnostics only
- `-s, --silent` - Disable all logging

## Practical Examples

```bash
# Check current directory for violations
ruff check

# Check and fix violations automatically
ruff check --fix

# Check with unsafe fixes included
ruff check --fix --unsafe-fixes

# View diff of what --fix would change
ruff check --diff

# Format all Python files
ruff format

# Check formatting without modifying files
ruff format --check

# Watch files and re-lint on changes
ruff check --watch

# Show all violations with rule statistics
ruff check --statistics

# Explain a specific rule
ruff rule E501

# Select only specific rules
ruff check --select E,F
```

## Important Notes

- By default, ruff processes the current directory (`.`)
- Configuration is read from `pyproject.toml` or `ruff.toml` unless `--isolated` is used
- The `--fix` flag applies safe fixes; use `--unsafe-fixes` for automatic fixes that may change code behavior
- Use `--show-fixes` with `--fix` to see which violations were resolved
- File exclusions can be controlled via `.gitignore` files (use `--no-respect-gitignore` to disable)
- Cache is stored in a directory that can be controlled with `--cache-dir` or disabled with `--no-cache`
