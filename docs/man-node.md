# Node.js - JavaScript Runtime

Execute JavaScript code outside the browser. Node.js is a JavaScript runtime built on Chrome's V8 engine, enabling server-side development, CLI tools, and backend applications.

## Common Use Cases

- Execute JavaScript files and scripts
- Run development servers and web applications
- Build command-line interface (CLI) tools
- Install and manage packages with npm
- Debug and profile Node.js applications

## Essential Flags

| Flag | Purpose |
|------|---------|
| `--version` | Display Node.js version |
| `--help` | Show help information |
| `--check` | Syntax check without executing the file |
| `--eval, -e` | Execute JavaScript code from command line |
| `--input-type=module` | Treat input as ES module syntax |
| `--require, -r` | Preload modules before execution |
| `--inspect` | Enable V8 inspector for debugging |
| `--max-old-space-size` | Set heap memory limit (in MB) |
| `--watch` | Auto-restart on file changes |
| `--no-warnings` | Suppress warning messages |

## Practical Examples

**Execute a script file**
```bash
node script.js
```

**Pass arguments to a script**
```bash
node script.js arg1 arg2
# Access via process.argv array
```

**Evaluate inline JavaScript**
```bash
node -e "console.log('Hello, World!')"
```

**Run with increased memory limit**
```bash
node --max-old-space-size=4096 heavy-app.js
```

**Check syntax without executing**
```bash
node --check script.js
```

**Debug with V8 inspector**
```bash
node --inspect app.js
# Connect with Chrome DevTools at chrome://inspect
```

**Run with file watching**
```bash
node --watch app.js
```

## Important Notes

- **Access arguments**: Use `process.argv` array (first two elements are node path and script path)
- **Environment variables**: Access via `process.env` object
- **Exit codes**: Use `process.exit(code)` to set exit code
- **Memory limits**: Default heap is system-dependent; adjust with `--max-old-space-size` for large data processing
- **Module system**: Node.js uses CommonJS by default; use `.mjs` extension or `"type": "module"` in package.json for ES modules
- **Security**: Never run untrusted code; inspect dependencies regularly
