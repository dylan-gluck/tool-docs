# gopls - Go Language Server

A Language Server Protocol (LSP) implementation for Go, typically used with editors to provide code intelligence features. When no command is specified, gopls defaults to the `serve` command.

## Common Use Cases

- **Run a language server** for Go code to power editor features (diagnostics, completions, refactoring)
- **Analyze code** to show diagnostics, symbols, references, and definitions
- **Apply code actions** and refactorings (formatting, imports, renaming)
- **Debug gopls** using debug information and profiling
- **Run gopls daemon** for remote connections across editor sessions

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-listen=string` | Address for remote connections (TCP by default; prefix with `unix;` for Unix domain socket) |
| `-debug=string` | Serve debug information on specified address |
| `-logfile=string` | Log output to file (`"auto"` uses default output file) |
| `-remote=string` | Forward commands to remote LSP (use `auto` to auto-resolve based on environment) |
| `-port=int` | Port for gopls debugging |
| `-v, -verbose` | Enable verbose output |
| `-vv, -veryverbose` | Enable very verbose output |
| `-profile.cpu=string` | Write CPU profile to file |
| `-profile.mem=string` | Write memory profile to file |
| `-listen.timeout=duration` | Shutdown server after duration with no connected clients |

## Practical Examples

```bash
# Run gopls language server (default behavior)
gopls serve

# Run server on specific TCP address for remote connections
gopls -listen=localhost:9000 serve

# Run server on Unix domain socket
gopls -listen='unix;/tmp/gopls.sock' serve

# Enable logging and verbose output
gopls -logfile=gopls.log -verbose serve

# Auto-connect to existing gopls daemon
gopls -remote=auto definition /path/to/file.go:10:5

# Show diagnostics for a specific file
gopls check /path/to/file.go

# Format a Go file
gopls format /path/to/file.go

# List symbols in a file
gopls symbols /path/to/file.go

# Find all references to identifier
gopls references /path/to/file.go:10:5
```

## Important Notes

- **Default Command**: When invoked without a command, gopls starts the `serve` subcommand
- **Editor Integration**: Primarily designed for use with editors via LSP protocol
- **Remote Connections**: Use `-remote=auto` to automatically resolve daemon connection in standard environments
- **Daemon Mode**: Can run as persistent daemon for multiple editor sessions
- **MCP Support**: Experimental MCP (Model Context Protocol) server available via `mcp` command with `-mcp.listen` flag
- **Documentation**: Full feature documentation available at https://github.com/golang/tools/blob/master/gopls/doc/features

## Available Commands

**Main**: `serve`, `version`, `bug`, `help`, `api-json`, `licenses`
**Features**: `call_hierarchy`, `check`, `codeaction`, `codelens`, `definition`, `execute`, `format`, `highlight`, `implementation`, `imports`, `links`, `prepare_rename`, `references`, `rename`, `semtok`, `signature`, `stats`, `symbols`, `workspace_symbol`
