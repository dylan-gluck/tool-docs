# htmx-lsp

HTMX Language Server Protocol implementation for editor integration with HTMX attributes and syntax.

## Common Use Cases

- Start the HTMX LSP server for editor integration
- Configure logging output to a file for debugging
- Adjust log verbosity for development or production use
- Enable IDE features like autocompletion and diagnostics for HTMX attributes

## Essential Flags

| Flag | Description |
|------|-------------|
| `-f, --file <FILE>` | Pipe logs to a specified file instead of stdout |
| `-l, --level <LEVEL>` | Set log verbosity level (TRACE, DEBUG, INFO, WARN, ERROR); defaults to INFO |
| `-h, --help` | Display help information |

## Practical Examples

Start the HTMX LSP server with default settings:
```bash
htmx-lsp
```

Enable debug logging to monitor server activity:
```bash
htmx-lsp --level DEBUG
```

Log output to a file for persistent debugging:
```bash
htmx-lsp --file /tmp/htmx-lsp.log
```

Combine file logging with increased verbosity:
```bash
htmx-lsp --level DEBUG --file /tmp/htmx-lsp.log
```

Run with trace-level logging for detailed diagnostics:
```bash
htmx-lsp --level TRACE
```

## Important Notes

- The server defaults to INFO log level if none is specified
- Valid log levels are: TRACE, DEBUG, INFO, WARN, ERROR
- This tool operates as a Language Server Protocol server, typically invoked by your editor or IDE
- Configuration is primarily done via command-line flags rather than configuration files
