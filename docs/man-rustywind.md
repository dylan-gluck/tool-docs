# rustywind - Tail Wind CSS Class Organizer

A command-line tool that organizes and sorts Tailwind CSS classes in your project files for consistency and maintainability.

## Common Use Cases

- Sort Tailwind CSS classes alphabetically or by specification order
- Organize classes across HTML, JSX, Vue, and other template files
- Automatically format class attributes for better readability
- Integrate with your build pipeline or pre-commit hooks
- Check files for unsorted classes without modifying them

## Essential Flags

| Flag | Description |
|------|-------------|
| `-c, --check` | Check if files have sorted classes without modifying them |
| `-w, --write` | Write sorted classes back to files (modifies in place) |
| `-d, --dir <path>` | Specify a directory to process recursively |
| `-l, --line-length <num>` | Set maximum line length for class formatting |
| `-v, --verbose` | Show detailed output about processing |
| `--help` | Display help information |
| `--version` | Show version information |

## Practical Examples

**Check a single file for unsorted classes:**
```bash
rustywind --check index.html
```

**Sort classes in a file and write changes:**
```bash
rustywind --write index.html
```

**Check entire project directory:**
```bash
rustywind --check --dir ./src
```

**Sort all HTML files in a directory:**
```bash
rustywind --write --dir ./components
```

**Verbose output while processing:**
```bash
rustywind --verbose --write --dir ./pages
```

**Check with specific configuration:**
```bash
rustywind --check --dir . --line-length 80
```

## Important Notes

- Always use `--check` first to preview changes before writing
- Works with JSX, Vue, HTML, and other template files
- Classes are sorted according to Tailwind CSS specification order
- Respects .gitignore patterns when processing directories
- Consider adding to pre-commit hooks for automatic formatting
- Creates a configuration file (rustywind.toml or .rustywindrc) for project-wide settings
- Be cautious when running `--write` on entire projects without version control

