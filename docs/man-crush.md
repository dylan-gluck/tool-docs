# Crush - Terminal-Based AI Assistant

A powerful terminal-based AI assistant for software development that provides interactive chat interface with AI capabilities, code analysis, and LSP integration to assist developers directly from the terminal.

## Common Use Cases

- Interactive chat with an AI assistant for development tasks
- Analyze and debug code with LSP integration
- Run single non-interactive prompts for quick answers
- View application logs and debug information
- Configure custom data directories and working directories

## Essential Flags

| Flag | Description |
|------|-------------|
| `-c, --cwd [path]` | Set current working directory |
| `-D, --data-dir [path]` | Custom crush data directory location |
| `-d, --debug` | Enable debug logging output |
| `-v, --version` | Print version information |
| `-y, --yolo` | Dangerous mode - automatically accept all permissions |
| `-h, --help` | Display help information |

## Commands

| Command | Purpose |
|---------|---------|
| `completion [shell]` | Generate shell autocompletion script |
| `dirs` | Print directories used by Crush |
| `logs [flags]` | View crush application logs |
| `run [prompt]` | Execute a single non-interactive prompt |
| `update-providers [path-or-url]` | Update providers |

## Practical Examples

```bash
# Launch interactive mode
crush

# Run with debug logging
crush -d

# Run with debug logging in a specific directory
crush -d -c /path/to/project

# Use custom data directory
crush -D /path/to/custom/.crush

# Check version
crush -v

# Run a single non-interactive prompt
crush run "Explain the use of context in Go"

# Dangerous mode - auto-accept all permissions
crush -y
```

## Important Notes

- **Dangerous Mode**: The `-y` flag automatically accepts all permissions - use with caution
- **Default Behavior**: Running `crush` without arguments starts the interactive chat interface
- **Permissions**: By default, Crush will prompt for permission before executing sensitive operations (unless `-y` is used)
- **Data Directory**: Crush stores configuration and data in a `.crush` directory; customize with `-D` if needed
