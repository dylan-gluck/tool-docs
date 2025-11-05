# lua-language-server

A language server for Lua that provides diagnostics, completion, and documentation generation capabilities.

## Common Use Cases

- Run language server diagnostics on a Lua workspace to identify errors and issues
- Generate documentation from Lua source code
- Configure the server with custom settings via configuration files
- Enable development mode for plugin development
- Output diagnostic results in JSON or human-readable format
- Communicate with IDE clients over TCP sockets

## Essential Flags

- `--check=<path>` - Perform a diagnosis report on a workspace, writing results to logpath
- `--check_format=<format>` - Set output format for check results: `json` or `pretty` (default: `pretty`)
- `--checklevel=<level>` - Minimum diagnostic level to log: Error, Warning, Information, Hint (default: Warning)
- `--doc=<path>` - Generate documentation from a workspace
- `--doc_out_path=<path>` - Output path for generated documentation (default: current directory)
- `--configpath=<path>` - Load a specific configuration file instead of defaults
- `--logpath=<path>` - Where to write log output (default: `./log`)
- `--loglevel=<level>` - Minimum logging level: error, warn, info, debug, trace
- `--socket=<port>` - Communicate via TCP port instead of stdio
- `--locale=<language>` - Language for output (e.g., `zh-cn`, default: `en-us`)
- `--version` - Print version and exit
- `--develop` - Enable development mode for plugin writing
- `--metapath=<path>` - Path for standard Lua library definitions (default: `./meta`)
- `--force-accept-workspace` - Allow root/home directory as workspace

## Practical Examples

```bash
# Check a workspace for diagnostics
lua-language-server --check=/path/to/workspace

# Output check results in JSON format
lua-language-server --check=/path/to/workspace --check_format=json

# Generate documentation from a project
lua-language-server --doc=/path/to/project --doc_out_path=/output/docs

# Set custom log level for debugging
lua-language-server --logpath=/var/log/lua-ls --loglevel=debug

# Run server on TCP port for IDE integration
lua-language-server --socket=5050

# Use custom configuration file
lua-language-server --configpath=./myconfig.lua

# Get server version
lua-language-server --version
```

## Important Notes

- When `--configpath` is provided, default config files from other sources (e.g., VS Code) are no longer loaded
- Use `--checklevel` with `--check` to filter diagnostic output by severity
- The `--metapath` option affects where Lua standard library definitions are generated
- Development mode (`--develop`) is required to allow plugins to write to logpath
- Use `--force-accept-workspace` carefully, as it overrides safety checks for sensitive directories
