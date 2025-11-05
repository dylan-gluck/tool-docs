# htmx-lsp

HTMX Language Server Protocol implementation providing IDE/editor support for HTMX attributes and syntax.

## Common Use Cases

- Add intelligent HTMX autocompletion to your editor
- Get real-time syntax validation for HTMX attributes
- Enable hover documentation for HTMX features
- Navigate HTMX endpoints and handlers
- Integrate HTMX support into VS Code, Vim, Neovim, or other LSP-compatible editors

## Essential Flags & Options

`--version` - Display version information
`--help` - Show help message and usage information
`--debug` - Enable debug logging for troubleshooting
`--config <path>` - Specify custom configuration file path
`--port <number>` - Set the port for LSP server (default: stdio)
`--log-level <level>` - Set logging verbosity (debug, info, warn, error)

## Practical Examples

**Start the LSP server (stdio mode - standard for editors)**:
```bash
htmx-lsp
```

**Start with debug logging**:
```bash
htmx-lsp --debug
```

**Run on specific port**:
```bash
htmx-lsp --port 9000
```

**Check version**:
```bash
htmx-lsp --version
```

## Important Notes

- Most editors auto-start htmx-lsp through LSP configuration - manual execution rarely needed
- Requires Node.js or appropriate runtime depending on implementation
- Configure in your editor's LSP settings (e.g., `.vscode/settings.json` for VS Code)
- Server communicates via stdin/stdout by default - don't run interactively in terminal
- Works best with HTML and template files containing HTMX attributes
