# Biome

A toolchain for web projects. Biome is used to check the health of your project and run formatting, linting, and import sorting across files.

## Common Use Cases

- Run formatter, linter, and import sorting simultaneously on files
- Fix linting violations with automatic safe or unsafe fixes
- Lint only files staged in git or changed since a base branch
- Run checks in CI environments with appropriate reporting
- Format and lint specific file types (JavaScript, JSON, CSS, HTML, GraphQL)
- Bootstrap a new project with default configuration

## Essential Flags

- `--write` / `--fix` - Apply safe fixes, formatting, and import sorting to files
- `--unsafe` - Apply unsafe fixes (use with `--write` or `--fix`)
- `--staged` - Process only staged files (for local development)
- `--changed` - Process only files changed relative to default branch (for CI)
- `--only=<RULE|GROUP|DOMAIN>` - Run only specific rules or rule groups
- `--skip=<RULE|GROUP|DOMAIN>` - Skip specific rules or rule groups
- `--suppress` - Add comment suppressions instead of fixing violations
- `--staged` / `--changed` - Target specific files instead of all files
- `--reporter=<format>` - Change output format (json, github, junit, summary, etc.)
- `--config-path=PATH` - Specify configuration file location

## Practical Examples

```bash
# Check all files with formatter, linter, and import sorting
biome check .

# Format and fix files in place
biome check --write src/

# Lint only JavaScript files with specific rules
biome lint --only=javascript src/

# Format files already staged in git
biome format --staged

# Lint changed files and report in GitHub format
biome lint --changed --reporter=github

# Apply fixes only to lint violations, suppress instead of fixing
biome lint --suppress --reason="Legacy code" src/

# Run checks in CI with no errors on unmatched files
biome check . --no-errors-on-unmatched

# Format with custom configuration file
biome format --config-path=./config/biome.json src/
```

## Important Notes

- By default, Biome uses `biome.json` or `biome.jsonc` configuration files
- Use `--use-server` flag to connect to a running daemon server for faster operations
- The `--changed` flag requires a `defaultBranch` configuration or explicit `--since` reference
- `--error-on-warnings` makes Biome exit with error code if warnings are emitted
- `--skip-parse-errors` allows processing files with syntax errors instead of failing
- Maximum diagnostics displayed default to 20; use `--max-diagnostics=none` to show all
- Use `--stdin-file-path` to format code from stdin with proper language detection

## Available Commands

- `check` - Run formatter, linter and import sorting
- `lint` - Run linter only
- `format` - Run formatter only
- `init` - Bootstrap new project
- `ci` - Run checks optimized for CI environments
- `start` / `stop` - Manage daemon server
- `version` - Show version information
