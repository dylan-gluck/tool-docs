# prisma-language-server

A language server for Prisma ORM that provides IDE support with features like code completion, syntax highlighting, error checking, and intelligent code navigation for `.prisma` schema files.

## Common Use Cases

- Enable intelligent autocomplete and schema validation in your editor
- Integrate Prisma schema support into IDE plugins (VS Code, Neovim, etc.)
- Diagnose syntax errors and schema conflicts before deployment
- Navigate and jump to schema definitions quickly
- Support for multi-workspace Prisma projects

## Essential Flags

| Flag | Purpose |
|------|---------|
| `--stdio` | Use stdin/stdout for JSON-RPC communication (default for most editors) |
| `--port [number]` | Listen on a TCP port instead of stdio (useful for debugging) |
| `--debug` | Enable debug logging output |
| `--help` | Display help information and usage |
| `--version` | Show version number |

## Practical Examples

Start the language server with standard input/output (most common setup):
```bash
prisma-language-server --stdio
```

Run the language server on a specific TCP port for debugging:
```bash
prisma-language-server --port 3000
```

Start with debug logging enabled:
```bash
prisma-language-server --stdio --debug
```

Check the installed version:
```bash
prisma-language-server --version
```

Display available options:
```bash
prisma-language-server --help
```

## Important Notes

- The language server is typically invoked automatically by your IDE/editor extension, not manually from the command line
- Requires a valid `schema.prisma` file in your project root or Prisma working directory
- Uses the JSON-RPC 2.0 protocol for communication with editor clients
- Listens for workspace changes to provide real-time schema validation and suggestions
- Compatible with the Language Server Protocol (LSP) specification
- Install via npm/yarn as a dev dependency: `npm install -D prisma`
