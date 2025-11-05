# ripgrep (rg) - Fast Recursive Grep

A fast, user-friendly alternative to grep that recursively searches directories for patterns. Written in Rust, ripgrep is significantly faster than traditional grep and includes sensible defaults like respecting .gitignore files.

## Common Use Cases

- Search for a pattern in files across a directory tree
- Find all occurrences of a term with line numbers and context
- Search with regex patterns for complex matching
- Exclude files/directories from search (respects .gitignore by default)
- Count occurrences of a pattern across multiple files

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-i, --ignore-case` | Case-insensitive search |
| `-c, --count` | Display count of matches instead of actual matches |
| `-n, --line-number` | Show line numbers (enabled by default when outputting to terminal) |
| `-B, --before-context NUM` | Show NUM lines before each match |
| `-A, --after-context NUM` | Show NUM lines after each match |
| `-C, --context NUM` | Show NUM lines before and after each match |
| `-w, --word-regexp` | Match only whole words |
| `-l, --files-with-matches` | Show only filenames with matches |
| `-F, --fixed-strings` | Treat pattern as literal string, not regex |
| `--type TYPE` | Search only specific file types (e.g., --type py for Python) |
| `-g, --glob PATTERN` | Include/exclude files by glob pattern |
| `--no-ignore` | Don't respect .gitignore files |
| `-v, --invert-match` | Show lines that don't match |

## Practical Examples

```bash
# Simple pattern search
rg "TODO" src/

# Case-insensitive search with context
rg -i -C 2 "error" app/

# Find whole word matches
rg -w "function" code/

# Search Python files only
rg --type py "import" .

# Count matches across all files
rg -c "console.log" src/

# Search with regex pattern
rg "foo\d+" data/

# Show only matching filenames
rg -l "debug" src/

# Exclude node_modules and search
rg -g "!node_modules" "require" .

# Fix-string search (literal, no regex)
rg -F "[ERROR]" logs/
```

## Important Notes

- ripgrep respects `.gitignore` and `.rgignore` files by default for intelligent filtering
- Much faster than grep due to Rust implementation and parallel searching
- Supports many file type presets via `rg --type-list` to see available types
- Lines are numbered automatically when output goes to a terminal
- Use `-u` (unbuffered) flag to disable buffering in pipes
- The `--max-count NUM` flag limits results per file
- Regex syntax follows PCRE (Perl Compatible Regular Expressions)

