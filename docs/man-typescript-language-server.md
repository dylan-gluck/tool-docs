# typescript-language-server

TypeScript Language Server implementation that provides IDE features for TypeScript development.

## Common Use Cases

- Run a language server over stdio for IDE integration
- Configure logging verbosity for debugging
- Check the installed version

## Essential Flags

| Flag | Description |
|------|-------------|
| `--stdio` | Use stdio for communication (enables IDE integration) |
| `--log-level <logLevel>` | Set logging verbosity: 4=log, 3=info, 2=warn (default), 1=error |
| `-V, --version` | Display the version number |
| `-h, --help` | Show help information |

## Practical Examples

```bash
# Start the server using stdio (typical IDE setup)
typescript-language-server --stdio

# Start with verbose logging for debugging
typescript-language-server --stdio --log-level 4

# Start with error-only logging for production
typescript-language-server --stdio --log-level 1

# Check the installed version
typescript-language-server --version

# Display help
typescript-language-server --help
```

## Important Notes

- This tool is a Language Server Protocol (LSP) implementation designed for integration with editors and IDEs
- The `--stdio` flag is typically required for IDE communication
- Log levels range from 1 (error) to 4 (debug)
- Default log level is 2 (warn)
