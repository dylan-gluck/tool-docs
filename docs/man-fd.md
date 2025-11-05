# fd: A fast alternative to find

A user-friendly filesystem search tool that finds files and directories matching patterns. It supports regular expressions by default and offers a more intuitive interface than traditional find.

## Common Use Cases

- Search for files by name in current directory or subdirectories
- Find files by type (files, directories, symlinks, executables, empty files)
- Filter results by file extension or size
- Execute commands on search results (similar to find -exec)
- Search with smart case sensitivity and gitignore-aware filtering

## Essential Flags

`-H, --hidden` - Include hidden files and directories (starting with `.`)

`-I, --no-ignore` - Show results ignored by .gitignore, .ignore, or .fdignore files

`-u, --unrestricted` - Include both ignored and hidden files (shorthand for --no-ignore --hidden)

`-g, --glob` - Use glob patterns instead of regular expressions

`-F, --fixed-strings` - Treat pattern as literal string (substring match)

`-t, --type <filetype>` - Filter by type: f/file, d/dir, l/symlink, x/executable, e/empty

`-e, --extension <ext>` - Filter by file extension (can specify multiple)

`-d, --max-depth <depth>` - Limit directory traversal depth

`-S, --size <size>` - Filter by file size using format `<+-><NUM><UNIT>` (e.g., +1m for >1MB)

`-x, --exec <cmd>` - Execute command for each result (placeholders: {}, {/}, {.}, {//})

`-X, --exec-batch <cmd>` - Execute command once with all results as arguments

`-a, --absolute-path` - Show full paths instead of relative paths

`-L, --follow` - Follow symbolic links during traversal

`-p, --full-path` - Match pattern against full path instead of just filename

`-0, --print0` - Separate results with null character (for piping to xargs)

## Practical Examples

```bash
# Find all Python files in current directory
fd -e py

# Find all hidden files
fd -H

# Search for files matching pattern, excluding node_modules
fd --exclude node_modules pattern

# Find directories only
fd -t d pattern

# Find all files larger than 10MB
fd -S +10m

# Find all .js files and run eslint on them
fd -e js -x eslint

# Find all test files and open them in vim
fd -g 'test_*.py' -X vim

# Find files and convert to absolute paths
fd -a pattern
```

## Important Notes

- By default, fd is case-insensitive unless pattern contains uppercase characters (smart case)
- Hidden files and directories are skipped by default
- Respects .gitignore, .ignore, and .fdignore files automatically
- Use `--` before pattern if it starts with a dash (e.g., `fd -- '-foo'`)
- When using -x/--exec with paths, results are prefixed with `./` to prevent treating them as options
