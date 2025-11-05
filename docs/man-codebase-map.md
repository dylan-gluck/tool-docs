# codebase-map

A lightweight code indexer that generates comprehensive project maps for LLMs.

## Common Use Cases

- **Scan entire projects** for analysis and indexing without manual configuration
- **Generate LLM-ready formats** (JSON, DSL, Markdown, tree views) for AI tool integration
- **Update specific files** incrementally after code changes
- **Analyze dependencies** to identify critical files and entry points
- **Filter codebases** by including/excluding file patterns to focus on relevant code

## Essential Commands

| Command | Purpose |
|---------|---------|
| `scan` | Scan the entire project and generate index |
| `format` | Format the index for LLMs (outputs to stdout) |
| `update` | Update the index for a specific file |
| `list` | List files in the index and analyze dependencies |

## Key Flags

**Scan Options:**
- `-r, --root <path>` — Root directory to scan
- `-o, --output <path>` — Output file path (default: `.codebasemap`)
- `-v, --verbose` — Show detailed progress
- `--include <patterns...>` — Include file patterns (glob syntax)
- `--exclude <patterns...>` — Exclude file patterns (glob syntax)

**Format Options:**
- `-f, --format <type>` — Output format: `auto|json|dsl|graph|markdown|tree` (default: auto)
- `-s, --stats` — Show statistics to stderr

**List Options:**
- `-d, --deps` — Show files with most dependencies
- `-e, --entries` — Show entry point files
- `-l, --leaves` — Show leaf files (no dependencies)

## Practical Examples

```bash
# Scan current project and generate index
codebase-map scan

# Scan with custom output location
codebase-map scan -o ./project-index.map

# Scan with verbose output
codebase-map scan -v

# Scan excluding tests and documentation
codebase-map scan --exclude "**/*.test.ts" "docs/**"

# Format index as JSON for LLM consumption
codebase-map format -f json

# Format with statistics
codebase-map format -f markdown -s

# Update a single file after changes
codebase-map update src/index.ts

# List entry point files
codebase-map list -e

# Show files with most dependencies
codebase-map list -d
```

## Important Notes

- Default index file is `.codebasemap` in the current directory
- The `format` command outputs to stdout; redirect or capture as needed
- Use glob patterns with `--include` and `--exclude` (examples: `src/**`, `lib/**/*.ts`, `**/*.test.ts`)
- Statistics output from `--stats` goes to stderr to avoid corrupting stdout
- The `auto` format attempts intelligent detection of the best output format
