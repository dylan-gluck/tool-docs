# cssmodules-language-server

A Language Server Protocol (LSP) implementation for CSS Modules, providing IntelliSense, autocomplete, and validation for CSS module imports in JavaScript/TypeScript projects.

## Common Use Cases

- Enable IDE autocomplete for CSS module class names in JavaScript/TypeScript
- Validate CSS module imports and detect broken references
- Navigate to CSS module definitions directly from import statements
- Get type hints and documentation for CSS classes
- Detect unused or misspelled class name references

## Essential Flags & Options

| Flag | Purpose |
|------|---------|
| `--stdio` | Communicate via stdin/stdout (default for editor integration) |
| `--node-ipc` | Use Node IPC for communication with parent process |
| `--socket [port]` | Listen on specified socket port for connections |
| `--help` | Display help information and available options |
| `--version` | Show version number |

## Practical Examples

**Start language server via stdio (for editor integration)**
```bash
cssmodules-language-server --stdio
```

**Start server on specific port**
```bash
cssmodules-language-server --socket 9999
```

**Check installed version**
```bash
cssmodules-language-server --version
```

**Display help and available options**
```bash
cssmodules-language-server --help
```

## Important Notes

- This tool is primarily designed for IDE/editor integration via LSP, not for direct CLI usage
- Requires Node.js to be installed on your system
- Configure through your editor's LSP settings (VS Code, Neovim, etc.)
- Works with standard CSS Modules syntax (`.module.css`, `.module.scss`, etc.)
- Automatically detects and validates CSS module files in your project
- Best paired with a compatible CSS Modules configuration in your project

## Configuration

Most editors automatically launch this server when detected. For manual setup:

1. Install: `npm install cssmodules-language-server --save-dev`
2. Configure your editor's LSP client to use this executable
3. Point it to your project root for proper module resolution

