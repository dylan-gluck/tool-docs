# mcp-language-server

MCP Language Server - A language server that bridges MCP (Model Context Protocol) with LSP (Language Server Protocol).

## Common Use Cases

- Run a language server with MCP integration and pass arguments to the underlying LSP command
- Specify a workspace directory for the language server to operate within
- Connect MCP-enabled tools to standard LSP clients (VS Code, Neovim, etc.)

## Essential Flags

| Flag | Description |
|------|-------------|
| `-lsp` | LSP command to run (arguments should be passed after `--`) |
| `-workspace` | Path to workspace directory |

## Practical Examples

**Run a language server with MCP integration:**
```bash
mcp-language-server -lsp "some-lsp-command" -- arg1 arg2
```

**Specify a workspace directory:**
```bash
mcp-language-server -workspace /path/to/workspace -lsp "some-lsp-command"
```

**Run with workspace and LSP arguments:**
```bash
mcp-language-server -workspace ~/my-project -lsp "node-lsp" -- --port 9000
```

## Important Notes

- Arguments for the LSP command must be passed after `--` separator
- The tool initializes with INFO-level logging output
- Both `-lsp` and `-workspace` are optional flags
