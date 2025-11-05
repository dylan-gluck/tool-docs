# opencode

**opencode** is an AI-powered code editor and development environment that provides a TUI (terminal user interface) for interactive development with agent support.

## Common Use Cases

- Start an interactive opencode session in the current or specified project directory
- Run opencode with a specific AI message or prompt for automated tasks
- Attach to a running opencode server for remote collaboration
- Manage AI agents and model selection for development tasks
- Continue previous sessions without losing context
- Export session data for review or integration

## Essential Flags

- `-m, --model` - Specify the AI model in format `provider/model` (e.g., `anthropic/claude-opus`)
- `-c, --continue` - Resume the last active session automatically
- `-s, --session` - Continue a specific session by ID
- `-p, --prompt` - Execute a prompt or instruction without launching TUI
- `--agent` - Select a specific agent for the task
- `--port` - Port number to listen on (default: 0, auto-assigned)
- `--hostname` - Hostname to listen on (default: 127.0.0.1)
- `--log-level` - Set logging verbosity (DEBUG, INFO, WARN, ERROR)
- `--print-logs` - Output logs to stderr for debugging

## Core Commands

- `opencode [project]` - Start TUI in specified project directory
- `opencode run [message..]` - Execute opencode with a message or prompt
- `opencode serve` - Start headless server for remote connections
- `opencode attach <url>` - Connect to a running opencode server
- `opencode acp` - Start Agent Client Protocol server
- `opencode auth` - Manage API credentials
- `opencode models` - Display available AI models
- `opencode stats` - Show token usage and cost metrics
- `opencode export [sessionID]` - Export session as JSON

## Practical Examples

```bash
# Start opencode in current directory
opencode

# Start opencode in a specific project
opencode /path/to/project

# Run with a specific model
opencode --model anthropic/claude-3-sonnet

# Execute a single prompt without TUI
opencode run "refactor this function"

# Continue previous session
opencode --continue

# Continue a specific session
opencode --session abc123def456

# Start headless server on specific port
opencode serve --port 8080 --hostname 0.0.0.0

# Attach to running server
opencode attach http://localhost:8080
```

## Important Notes

- The `--port` default of 0 means auto-assignment; specify explicitly for fixed ports
- Sessions are preserved and can be resumed with `--continue` or `--session`
- Model format requires `provider/model` syntax (consult `opencode models` for available options)
- The default hostname `127.0.0.1` restricts access to localhost; change for remote access
