# codebase-map

Generate visual tree maps of your codebase structure, showing file sizes and relationships.

## Common Use Cases

- Visualize overall codebase structure and organization
- Identify large files and potential optimization targets
- Explore project dependencies and module relationships
- Generate documentation of project architecture
- Analyze code organization patterns across languages

## Essential Flags

- `-o, --output` - Specify output file format (svg, html, json, tree)
- `-d, --depth` - Limit visualization depth (default: unlimited)
- `-s, --size-threshold` - Exclude files below size threshold
- `-i, --ignore` - Patterns to ignore (supports gitignore syntax)
- `-l, --language` - Filter by specific programming languages
- `-c, --colors` - Enable color output for terminal display
- `--no-hidden` - Exclude hidden files and directories
- `-r, --recursive` - Include nested directories in analysis
- `--stats` - Display code statistics and metrics

## Practical Examples

```bash
# Generate basic codebase tree
codebase-map .

# Output as interactive HTML visualization
codebase-map -o html > codebase.html

# Show only JavaScript/TypeScript files
codebase-map -l javascript,typescript

# Limit depth to 3 levels
codebase-map -d 3

# Exclude node_modules and ignore patterns
codebase-map --ignore "node_modules,dist,build"

# Generate JSON output for programmatic use
codebase-map -o json > structure.json

# Display with color-coded file sizes
codebase-map -c
```

## Important Notes

- Respects `.gitignore` patterns by default
- Size measurements help identify refactoring opportunities
- HTML output is interactive and clickable
- JSON format useful for parsing and analysis
- Large codebases may take time to process
- Supports multiple language types simultaneously
