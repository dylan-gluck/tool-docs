# typescript-language-server

A Language Server Protocol (LSP) implementation for TypeScript, providing IDE features like autocomplete, type checking, and code navigation.

## Common Use Cases

- **IDE Integration**: Enable TypeScript language features in LSP-compatible editors (VS Code, Vim, Neovim, Emacs)
- **Type Checking**: Real-time TypeScript diagnostics and error reporting as you code
- **Code Navigation**: Jump to definitions, find references, and explore project structure
- **Auto-completion**: Intelligent TypeScript-aware code suggestions and IntelliSense
- **Refactoring**: Rename symbols, organize imports, and apply code fixes across your project

## Essential Flags

- `--version` - Display the language server version
- `--help` - Show help information and available options
- `--stdio` - Use standard input/output for communication (required for most LSP clients)
- `--node-ipc` - Use Node.js IPC for communication with parent process
- `--socket=<port>` - Listen on a TCP socket at specified port for LSP connections
- `--log-level=<level>` - Set logging verbosity (debug, info, warn, error)
- `--tsserver-path=<path>` - Specify custom TypeScript server executable location

## Practical Examples

**Start server with stdio (VS Code, most editors)**:
```bash
typescript-language-server --stdio
```

**Start server with TCP socket on port 6009**:
```bash
typescript-language-server --socket=6009
```

**Run with debug logging enabled**:
```bash
typescript-language-server --stdio --log-level=debug
```

**Use custom TypeScript version**:
```bash
typescript-language-server --tsserver-path=/usr/local/bin/tsserver --stdio
```

**Check installed version**:
```bash
typescript-language-server --version
```

## Important Notes

- This tool is primarily a backend service - not meant to run directly from terminal by end users
- It communicates via LSP protocol with compatible editors and IDEs
- Requires Node.js and TypeScript to be installed on your system
- Configuration is typically handled through your editor's LSP client settings (e.g., `coc-tsserver` for Vim, built-in for VS Code)
- For most users, the tool runs automatically when you open a TypeScript file in your editor
- Performance depends on your project size and TypeScript configuration
