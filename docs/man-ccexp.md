# ccexp

Interactive CLI tool for exploring Claude Code settings and slash commands.

## Common Use Cases

- Explore Claude Code settings interactively
- Discover available slash commands
- Browse configuration and command documentation
- Navigate Claude Code environment without leaving the terminal

## Essential Flags

| Flag | Description |
|------|-------------|
| `-V, --version` | Output the version number |
| `-p, --path <path>` | Specify directory to scan (default: current workspace) |
| `-h, --help` | Display help for command |

## Practical Examples

```bash
# Start interactive exploration with default settings
ccexp

# Explore a specific directory
ccexp -p /Users/username/project

# Display version information
ccexp --version

# Show help documentation
ccexp --help
```

## Important Notes

- When no path is specified, `ccexp` defaults to scanning the current Claude Code workspace directory
- Use the interactive interface to explore available settings and commands
- The tool is designed for interactive exploration rather than scripting
