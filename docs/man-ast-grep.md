# ast-grep tldr

**Search and rewrite code at large scale using AST pattern matching.**

ast-grep is a fast, language-aware code search and refactoring tool that uses Abstract Syntax Tree (AST) pattern matching to find and replace code across entire projects. It supports multiple programming languages and can be used interactively or in batch mode.

## Common Use Cases

- Search for code patterns using AST matching across your project
- Perform large-scale code refactoring with pattern-based rewrites
- Validate code rules through test configurations
- Set up language server for IDE integration
- Extract specific AST node types from your codebase

## Essential Flags

| Flag | Description |
|------|-------------|
| `-p, --pattern <PATTERN>` | AST pattern to match (required for search) |
| `-r, --rewrite <FIX>` | String to replace matched AST nodes |
| `-l, --lang <LANG>` | Language of the pattern (e.g., javascript, python, rust) |
| `--selector <KIND>` | AST kind to extract sub-part of pattern to match |
| `-i, --interactive` | Start interactive edit session to confirm changes before applying |
| `-U, --update-all` | Apply all rewrites without confirmation |
| `--json[=<STYLE>]` | Output matches in JSON format (pretty, stream, or compact) |
| `--debug-query[=<format>]` | Print query pattern's tree-sitter AST for debugging |
| `-C, --context <NUM>` | Show NUM lines before and after each match |
| `--globs <GLOBS>` | Include or exclude file paths using glob patterns |

## Practical Examples

```bash
# Basic pattern search in JavaScript files
ast-grep run -p '$A = $B' -l javascript

# Search in specific directory
ast-grep run -p 'var $X' src/

# Perform a rewrite with pattern
ast-grep run -p 'var $X = $Y' -r 'const $X = $Y' -l javascript

# Interactive mode to review changes before applying
ast-grep run -p 'if ($A == $B)' -r 'if ($A === $B)' -i -l javascript

# Search from stdin
cat code.js | ast-grep run -p '$A' -l javascript --stdin

# Output matches as JSON for processing
ast-grep run -p 'TODO' -l javascript --json=stream

# Search with context lines around matches
ast-grep run -p 'function $F' -C 2 -l javascript

# Exclude node_modules and tests from search
ast-grep run -p 'console.log' --globs '!node_modules' --globs '!test/**'
```

## Important Notes

- Language must be explicitly set with `-l/--lang` for most operations
- Strictness levels control matching behavior: `cst`, `smart` (default), `ast`, `relaxed`, `signature`, `template`
- Use `-i/--interactive` to review changes before applying to avoid unintended modifications
- Follow symbolic links with `--follow` flag if needed
- Default path is current directory (`.`) if no paths specified
- For large codebases, use `-j/--threads` to control parallelism
- Configuration file defaults to `sgconfig.yml` if not specified with `-c`
