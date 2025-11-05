# node

Node.js JavaScript runtime - executes JavaScript code outside the browser.

## Common Use Cases

- **Execute JavaScript files**: Run `.js` scripts with `node script.js`
- **Interactive REPL**: Start an interactive shell for testing code
- **Debug applications**: Activate the inspector for debugging with `--inspect`
- **Evaluate code**: Execute inline code with `-e` or `-p` flags
- **Syntax validation**: Check script syntax without executing with `-c`
- **Module preloading**: Load CommonJS or ES modules before execution with `-r` or `--import`
- **Performance profiling**: Generate CPU and heap profiles for optimization

## Essential Flags

| Flag | Description |
|------|-------------|
| `-e, --eval=...` | Evaluate JavaScript code passed as string argument |
| `-p, --print [...]` | Evaluate script and print the result to stdout |
| `-c, --check` | Syntax check script without executing it |
| `-i, --interactive` | Always enter REPL even if stdin is not a terminal |
| `-r, --require=...` | Preload a CommonJS module before execution (repeatable) |
| `--import=...` | Preload an ES module before execution (repeatable) |
| `--inspect[=[host:]port]` | Activate inspector on host:port (default: 127.0.0.1:9229) |
| `--inspect-brk[=[host:]port]` | Activate inspector and break at start of user script |
| `--watch` | Run in watch mode, automatically restart on file changes |
| `--test` | Launch test runner on startup |

## Practical Examples

```bash
# Execute a JavaScript file
node script.js

# Evaluate code and print result
node -p "5 + 3"

# Evaluate code without printing
node -e "console.log('Hello, World!')"

# Check syntax without executing
node -c script.js

# Run with debugger attached
node --inspect script.js

# Enter interactive REPL
node -i

# Run test suite
node --test

# Watch mode - restart on file changes
node --watch app.js

# Preload CommonJS module
node -r dotenv/config app.js

# Preload ES module
node --import=./loader.js app.js

# Set max heap size
node --max-old-space-size=4096 app.js
```

## Important Notes

- **Stdin input**: Use `-` to read script from stdin
- **End of options**: Use `--` to mark the end of Node.js options before script arguments
- **Profiling**: Use `--prof` for V8 profiler output and `--prof-process` to process results
- **Heap snapshots**: Use `--heapsnapshot-signal=SIGUSR2` to generate heap snapshots on demand
- **Watch mode**: Useful for development but use `--watch-kill-signal=SIGTERM` to customize restart behavior
- **Test runner**: The `--test` flag includes coverage support with `--experimental-test-coverage`
- **TLS settings**: Control minimum/maximum TLS versions with `--tls-min-*` and `--tls-max-*` flags
- **Warnings**: Suppress specific warnings with `--disable-warning=...` or all with `--no-warnings`
