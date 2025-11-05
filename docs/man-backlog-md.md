# backlog-md tldr Guide

**A CLI tool for managing project backlogs in Markdown format**

## Common Use Cases

- Create and maintain project backlogs as Markdown files
- Track issues, features, and tasks in a structured format
- Convert between backlog formats and Markdown
- Generate reports from backlog data
- Organize work items with priorities and status

## Essential Flags

- `--help` - Display help information and available commands
- `--version` - Show tool version
- `--input <file>` - Specify input backlog file
- `--output <file>` - Specify output Markdown file
- `--format <type>` - Define backlog format (json, csv, etc.)
- `--sort <field>` - Sort items by specified field (priority, status, date)
- `--filter <query>` - Filter items based on criteria
- `--template <name>` - Use a predefined template for output

## Practical Examples

```bash
# Create a new backlog from JSON
backlog-md --input backlog.json --output backlog.md

# Convert CSV to Markdown backlog
backlog-md --input tasks.csv --format csv --output tasks.md

# Sort backlog by priority
backlog-md --input backlog.md --sort priority --output sorted.md

# Filter open items only
backlog-md --input backlog.md --filter "status:open" --output open-items.md

# Generate report with custom template
backlog-md --input backlog.md --template report --output report.md

# Display version info
backlog-md --version
```

## Important Notes

- Markdown format should follow standard backlog conventions (headers, lists, tables)
- Input files can be in multiple formats (JSON, CSV, YAML, Markdown)
- Sort and filter operations can be combined for advanced queries
- Generated Markdown files preserve formatting and structure
- Always backup original files before conversion operations

