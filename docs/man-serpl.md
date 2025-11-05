# serpl - Search and Replace Across Project Lines

**serpl** is a command-line tool for searching and replacing text across multiple files in a project, with powerful pattern matching and batch operation capabilities.

## Common Use Cases

- Search for text patterns across entire project directories
- Perform batch find-and-replace operations on multiple files
- Search with regex patterns for advanced pattern matching
- Preview changes before applying replacements
- Work with specific file types or ignore certain files

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-r, --replace TEXT` | Text to replace matches with (enables replace mode) |
| `-i, --ignore-case` | Case-insensitive search matching |
| `-t, --type TYPE` | Filter results to specific file types (e.g., js, py, md) |
| `--regex` | Treat search pattern as regular expression |
| `-l, --list-files` | Only list files containing matches, don't show content |
| `--dry-run` | Preview changes without modifying files |
| `-e, --exclude PATTERN` | Exclude files/directories matching pattern |

## Practical Examples

**Basic search across project:**
```bash
serpl "TODO" .
```
Search for all occurrences of "TODO" in current directory and subdirectories.

**Case-insensitive search:**
```bash
serpl -i "warning" src/
```
Find all instances of "warning" (case-insensitive) in the src/ directory.

**Search and replace with preview:**
```bash
serpl --dry-run -r "oldName" "newName" .
```
Preview all replacements of "oldName" with "newName" without making changes.

**Regex-based replacement:**
```bash
serpl --regex -r "function \w+\(" "const \1 =" src/
```
Use regular expressions to find and replace function declarations.

**Filter by file type:**
```bash
serpl -t js "console.log" .
```
Search only in JavaScript files for "console.log" statements.

**Exclude specific directories:**
```bash
serpl -e "node_modules" -e ".git" "import" .
```
Search for "import" statements while ignoring node_modules and .git directories.

## Important Notes

- Use `--dry-run` flag before applying actual replacements to verify changes
- Regular expressions require the `--regex` flag to be interpreted
- Patterns are case-sensitive by default; use `-i` for case-insensitive matching
- Always backup important files before running large batch replacements
- The tool respects .gitignore rules by default for excluding files
