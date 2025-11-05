# codebuff - Quick Reference Guide

**codebuff** is a CLI tool for working with code buffers and managing code snippets efficiently.

## Common Use Cases

- Create and manage code buffers for code snippets
- Organize and reference code segments quickly
- Integrate code buffers into development workflows
- Share and synchronize code snippets across projects
- Store reusable code patterns and templates

## Essential Commands

- `codebuff init` - Initialize a new codebuff project or configuration
- `codebuff add <file>` - Add a file or code snippet to the buffer
- `codebuff list` - Display all buffers or snippets in the current project
- `codebuff remove <name>` - Delete a buffer or snippet by name
- `codebuff export <format>` - Export buffers in specified format (json, markdown, etc.)
- `codebuff import <file>` - Import buffers from an external file
- `codebuff search <query>` - Search through buffers by name or content
- `codebuff show <name>` - Display the contents of a specific buffer

## Common Flags

- `-h, --help` - Show help information for the command
- `-v, --verbose` - Enable verbose output with detailed information
- `-q, --quiet` - Suppress non-essential output
- `--format <fmt>` - Specify output format (json, markdown, text)
- `--recursive` - Process files recursively in directories
- `--force` - Force operation without confirmation prompts

## Practical Examples

```bash
# Initialize a new codebuff project
codebuff init

# Add a code file to your buffer collection
codebuff add ./utils/helpers.js

# List all stored buffers
codebuff list

# Search for a specific buffer
codebuff search "authentication"

# Export all buffers to JSON format
codebuff export --format json > backup.json

# Import buffers from a backup file
codebuff import backup.json

# Display contents of a specific buffer
codebuff show "helpers"

# Remove a buffer you no longer need
codebuff remove "old-snippet"
```

## Important Notes

- Always initialize a project before adding buffers
- Use descriptive names for buffers to make searching easier
- Export your buffers regularly for backup purposes
- The `--force` flag will skip confirmation prompts; use with caution
- Large code files may impact performance; consider splitting into multiple buffers

## Getting Help

For detailed command documentation, use:
```bash
codebuff --help
codebuff <command> --help
```

For the latest features and updates, check the project repository or documentation site.
