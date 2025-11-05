# lua-language-server

A fast, strict language server for Lua written in Lua, providing intelligent code completion, diagnostics, and other IDE features.

## Common Use Cases

- Provide real-time code completion and suggestions while developing Lua scripts
- Detect syntax errors and style violations during development
- Navigate and refactor Lua codebases with rename and goto definition features
- Enable IDE-like development experience for Lua in VS Code, Neovim, and other LSP-compatible editors
- Validate Lua code against specific library versions and configurations

## Essential Flags

| Flag | Purpose |
|------|---------|
| `--version` | Display the language server version |
| `--check` | Run in check mode to validate files without starting server |
| `--logpath [path]` | Specify custom log file location for debugging |
| `--loglevel [level]` | Set logging verbosity (trace, debug, info, warn, error) |
| `--metapath [path]` | Define path to Lua library definitions and metadata |

## Practical Examples

**Start the language server on default port**:
```bash
lua-language-server
```

**Check Lua files for errors without starting the server**:
```bash
lua-language-server --check ./src
```

**Run with verbose logging for debugging**:
```bash
lua-language-server --loglevel debug --logpath ./ls-debug.log
```

**Specify custom library definitions path**:
```bash
lua-language-server --metapath ~/.config/lua-language-server/meta
```

## Important Notes

- Typically runs as a background service managed by your editor's LSP client
- Configuration is usually handled via LSP initialization parameters rather than CLI flags
- Create `.luarc.json` in your project root for workspace-specific settings
- The server listens on stdio by default when invoked without arguments
- Requires Lua 5.1+ or LuaJIT installed on the system
