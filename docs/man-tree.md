# tree

Display directory contents in a hierarchical tree format.

## Common Use Cases

- View entire directory structure with indented tree visualization
- Limit depth of traversal to avoid overwhelming output from deep directories
- Filter files by name patterns or ignore files matching patterns
- Display file metadata (size, permissions, dates) alongside tree structure
- Export directory structure in alternative formats (HTML, JSON, XML)

## Essential Flags

| Flag | Description |
|------|-------------|
| `-L level` | Descend only `level` directories deep |
| `-a` | Show all files (including hidden files starting with `.`) |
| `-d` | List directories only, no files |
| `-I pattern` | Do not list files matching the given pattern |
| `-P pattern` | List only files matching the pattern (use `-P '*.ext'` for file types) |
| `-s` | Print the size in bytes of each file |
| `-h` | Print file sizes in human-readable format (K, M, G) |
| `-C` | Enable colorization always; `-n` disables it |
| `-p` | Print file protections (permissions) for each file |
| `-D` | Print the date of last modification for each file |

## Practical Examples

```bash
# View tree structure, limited to 2 levels deep
tree -L 2

# Show all files including hidden ones, up to 3 levels
tree -L 3 -a

# Display only directories
tree -d

# Exclude node_modules and other common directories
tree -I 'node_modules|.git|__pycache__'

# Show only Python files with their sizes in human-readable format
tree -P '*.py' -h

# Display full tree with file permissions and dates
tree -p -D

# Output directory structure as JSON
tree -J > structure.json

# Export as HTML with title
tree -H ./ -T "Project Structure" > index.html
```

## Important Notes

- By default, `tree` skips hidden files (starting with `.`); use `-a` to include them
- Use `--gitignore` to automatically respect `.gitignore` files
- The `-L` flag limits depth; combine with `-R` to rerun at max depth (rarely needed)
- Use `--noreport` to suppress the file/directory count summary at the end
- Pattern matching with `-P` and `-I` can be combined for fine-grained filtering
- For large directories, use `-L` to prevent excessive output
