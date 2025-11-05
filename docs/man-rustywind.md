# rustywind

A CLI tool to sort Tailwind CSS classes in files and directories.

## Common Use Cases

- **Dry run inspection**: Preview sorted classes without modifying files
- **In-place formatting**: Reorganize CSS classes directly in source files
- **Format checking**: Verify if files are already properly formatted
- **Stdin processing**: Sort classes from piped input content
- **Custom sort order**: Use custom configurations or CSS files to define class ordering

## Essential Flags

| Flag | Description |
|------|-------------|
| `--write` | Modify files in place with reorganized classes |
| `--dry-run` | Print sorted output to terminal without changing files |
| `--check-formatted` | Exit with code 1 if files are not formatted; useful for CI/CD |
| `--stdin` | Read from standard input instead of files/directories |
| `--allow-duplicates` | Keep duplicate CSS classes instead of removing them |
| `--config-file <FILE>` | Use a JSON config file to set custom sort order |
| `--output-css-file <FILE>` | Derive sort order from a CSS file's class appearance |
| `--ignored-files <FILES>` | Exclude specified files from processing |
| `--custom-regex <REGEX>` | Use custom regex pattern for class extraction |
| `--quiet` | Suppress log output |

## Practical Examples

```bash
# Preview changes without modifying files
rustywind . --dry-run

# Sort classes in place for entire directory
rustywind --write .

# Check if files are already formatted (for CI/CD pipelines)
rustywind --check-formatted .

# Sort classes from stdin
echo "<div class='text-red-500 bg-white'></div>" | rustywind --stdin

# Use custom sort order from config file
rustywind --config-file sort-order.json --write .

# Sort based on class order in CSS file
rustywind --output-css-file styles.css --write .

# Exclude node_modules and dist directories
rustywind --ignored-files "node_modules,dist" --write .
```

## Important Notes

- By default, duplicate CSS classes are removed; use `--allow-duplicates` to preserve them
- The `--vite-css` option is experimental and may be removed in future versions
- Use `--check-formatted` in CI/CD pipelines to enforce consistent class ordering
- Config files support JSON format with a `sortOrder` array property
- Custom regex patterns must include a single capture group for class names
