# fd - Find Entries in the Filesystem

`fd` is a fast, user-friendly alternative to `find` with sensible defaults and intuitive syntax. It searches for files, directories, and other filesystem entries with powerful pattern matching and filtering options.

## Common Use Cases

- Find files by name pattern in current directory and subdirectories
- Search with type filtering (files, directories, symlinks, etc.)
- Execute commands on found entries
- Exclude paths or patterns from results
- Search with case-insensitive matching or regex patterns

## Essential Flags

| Flag | Description |
|------|-------------|
| `-t, --type` | Filter by type: `f` (file), `d` (directory), `l` (symlink), `x` (executable), `e` (empty), `s` (socket) |
| `-e, --extension` | Filter by file extension (e.g., `-e txt` matches `*.txt`) |
| `-i, --case-insensitive` | Case-insensitive matching |
| `-x, --exec` | Execute command for each result; use `{}` as placeholder for filepath |
| `-E, --exclude` | Exclude patterns from results (can be used multiple times) |
| `-H, --hidden` | Include hidden files (those starting with `.`) |
| `-I, --no-ignore` | Don't respect `.gitignore` or `.ignore` files |
| `-d, --max-depth` | Limit search depth (e.g., `-d 2` searches only 2 levels deep) |
| `--strip-cwd-prefix` | Don't prepend `./` to results in current directory |
| `-0, --print0` | Print results separated by null character (useful with `xargs -0`) |

## Practical Examples

```bash
# Find all Python files in current directory
fd -e py

# Find directories named "node_modules"
fd -t d node_modules

# Find files case-insensitively
fd -i readme

# Find files and execute a command on each (delete all .tmp files)
fd -e tmp -x rm {}

# Find files excluding certain directories
fd -e js --exclude node_modules --exclude dist

# Find hidden files
fd -H -e config

# Find empty files
fd -t e

# Find all executable files
fd -t x

# Search only 1 level deep
fd -d 1 "pattern"

# Find files with regex pattern
fd '\.test\.js$'
```

## Important Notes

- By default, `fd` respects `.gitignore` and `.ignore` files; use `-I` to ignore them
- Results are shown in sorted order automatically
- Use single quotes to avoid shell expansion of special characters
- The pattern argument is optional; omitting it lists all entries (like `fd ""`)
- For case-insensitive matching combined with filters: `fd -i -t f pattern`
- When using `-x`, remember `{}` is replaced with the found path, or use `{/}` for just the filename
- `fd` is much faster than `find` because it uses parallel directory traversal
