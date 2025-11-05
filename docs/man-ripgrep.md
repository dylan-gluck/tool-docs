# ripgrep (rg)

**Recursively search directories for lines matching regex patterns, respecting gitignore rules by default.**

## Common Use Cases

- Search for a pattern in files: `rg PATTERN [PATH]`
- Case-insensitive search: `rg -i PATTERN`
- Search only specific file types: `rg --type rust PATTERN`
- Count matching lines per file: `rg --count PATTERN`
- Show filenames with matches only: `rg --files-with-matches PATTERN`
- Limit matches per file: `rg --max-count=5 PATTERN`

## Essential Flags

| Flag | Description |
|------|-------------|
| `-i, --ignore-case` | Search case insensitively |
| `-s, --case-sensitive` | Force case-sensitive search (default) |
| `-S, --smart-case` | Case insensitive if pattern is all lowercase, else sensitive |
| `-F, --fixed-strings` | Treat pattern as literal string, not regex |
| `-v, --invert-match` | Show lines that don't match |
| `-w, --word-regexp` | Match only whole words (surrounded by word boundaries) |
| `-x, --line-regexp` | Match only full lines (entire line matches pattern) |
| `-l, --files-with-matches` | Show only filenames with matches |
| `-c, --count` | Show count of matches per file |
| `-m, --max-count=NUM` | Limit matches per file to NUM |
| `-A NUM, --after-context=NUM` | Show NUM lines after match |
| `-B NUM, --before-context=NUM` | Show NUM lines before match |
| `-C NUM, --context=NUM` | Show NUM lines before and after match |
| `-g, --glob=GLOB` | Include/exclude files matching glob (prefix with ! to exclude) |
| `--type=TYPE` | Search only files of given type (e.g., rust, python, js) |
| `--type-list` | List available file types |
| `-j, --threads=NUM` | Set number of threads (0 = auto) |
| `-a, --text` | Search binary files as text |
| `--no-ignore` | Don't respect .gitignore rules |
| `-P, --pcre2` | Use PCRE2 regex engine instead of default |

## Practical Examples

```bash
# Basic search
rg "pattern" /path/to/search

# Case-insensitive search
rg -i "Pattern" src/

# Search for literal string (no regex)
rg -F "some.literal[string]"

# Find files containing a pattern
rg --files-with-matches "TODO" .

# Show 2 lines of context around matches
rg -C 2 "error" logs/

# Search only Python files
rg --type python "import " .

# Count matches per file
rg -c "function" src/

# Exclude .git directory
rg -g "!.git" "secret" .

# Invert match (find lines without pattern)
rg -v "^#" config.yaml

# Multiline search
rg -U "pattern1.*pattern2" --multiline-dotall file.txt
```

## Important Notes

- By default, ripgrep skips hidden files, binary files, and respects `.gitignore` rules
- Use `--no-ignore` to ignore gitignore rules if needed
- Use `-a/--text` to search binary files; use `-./--hidden` to include hidden files
- The `-U/--multiline` flag enables searching across multiple lines but may be slower
- Multiline searches require file contents to fit in memory or be memory-mapped
- Use `--pre` with a command to preprocess files before searching (e.g., decompress)
- PCRE2 engine (`-P`) supports advanced features like lookaround and backreferences but is slower
