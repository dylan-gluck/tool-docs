# biome - Toolchain of the Web

Biome is a fast toolchain for web development, providing linting, formatting, and code organization capabilities for JavaScript, TypeScript, JSX, and JSON files.

## Common Use Cases

- **Format code** - Auto-format JavaScript, TypeScript, JSX, and JSON files consistently
- **Lint code** - Detect and report code quality issues and style violations
- **Check code** - Run both linting and formatting checks without modifying files
- **Organize imports** - Automatically sort and organize import statements
- **Initialize projects** - Set up a `biome.json` configuration file for your project

## Essential Flags

| Flag | Purpose |
|------|---------|
| `--write` | Write changes directly to files (format/fix mode) |
| `--check` | Check if files are formatted/linted without modifying them |
| `--fix` | Apply automatic fixes to detected issues |
| `--config-path` | Specify a custom path to `biome.json` configuration file |
| `--include` | Include specific file patterns (glob patterns supported) |
| `--exclude` | Exclude specific file patterns from processing |
| `--verbose` | Display detailed diagnostic information |
| `--no-error-on-warning` | Exit with code 0 even if warnings are found |
| `--json` | Output results in JSON format for programmatic use |

## Practical Examples

```bash
# Format all JavaScript files in the current directory
biome format --write .

# Check if files conform to formatting rules (no changes)
biome check .

# Run linter on specific file
biome lint src/index.js

# Format with custom config location
biome format --config-path ./config/biome.json --write .

# Check and fix issues automatically
biome check --fix .

# Format TypeScript files only
biome format --include="**/*.ts" --write .

# Output lint results as JSON
biome lint --json src/
```

## Important Notes

- Biome is designed as a Rust-based alternative to Prettier + ESLint, providing faster performance
- Configuration is managed through a `biome.json` file in your project root
- Use `biome init` to generate a default configuration file
- The `--write` flag modifies files in place; use `--check` first to preview changes
- Biome supports JavaScript, TypeScript, JSX, and JSON out of the box
- Default exclude patterns include `node_modules/` and `.git/` directories
