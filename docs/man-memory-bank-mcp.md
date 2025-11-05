# memory-bank-mcp

MCP Server for managing Memory Bank - a tool for tracking and managing project memory and context.

## Common Use Cases

- Run the Memory Bank server with default settings for the current project
- Execute in a specific mode (code, ask, architect, etc.) to define server behavior
- Organize memory data in custom-named folders within your project
- Track changes with GitHub profile URLs for accountability
- Debug server operations with detailed logging

## Essential Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--mode` | `-m` | Set execution mode (code, ask, architect, etc.) |
| `--path` | `-p` | Set project path (default: current directory) |
| `--folder` | `-f` | Set Memory Bank folder name (default: memory-bank) |
| `--githubProfileUrl` | `-g` | Set GitHub profile URL for tracking changes |
| `--debug` | `-d` | Enable debug mode with detailed logs |
| `--help` | `-h` | Display help information |

## Practical Examples

```bash
# Start Memory Bank MCP with default settings
memory-bank-mcp

# Run in code execution mode
memory-bank-mcp --mode code

# Specify a different project path
memory-bank-mcp --path /path/to/project

# Use a custom Memory Bank folder name
memory-bank-mcp --folder custom-memory-bank

# Track changes with GitHub profile URL
memory-bank-mcp --githubProfileUrl "https://github.com/username"

# Enable debug mode for troubleshooting
memory-bank-mcp --debug
```

## Important Notes

- Default Memory Bank folder is named `memory-bank` unless overridden
- Default project path is the current directory if not specified
- Multiple flags can be combined in a single command
- GitHub profile URL tracking requires a valid GitHub profile URL format
- Debug mode provides detailed logs useful for troubleshooting server issues

**More information**: https://github.com/movibe/memory-bank-server
