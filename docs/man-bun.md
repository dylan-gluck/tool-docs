# bun

Bun is a fast JavaScript runtime, package manager, bundler, and test runner.

## Common Use Cases

- **Execute scripts**: Run TypeScript, JavaScript, and shell scripts directly
- **Package management**: Install, add, remove, and update dependencies
- **Testing**: Run unit tests with built-in test runner
- **Bundling**: Bundle TypeScript and JavaScript into single files
- **CLI execution**: Execute package binaries without installing globally

## Essential Flags

| Flag | Description |
|------|-------------|
| `--watch` | Automatically restart the process on file change |
| `--hot` | Enable auto reload in runtime, test runner, or bundler |
| `--no-install` | Disable auto install in the Bun runtime |
| `-i, --install=fallback` | Auto-install missing dependencies during execution |
| `-e, --eval=<val>` | Evaluate argument as a script |
| `-p, --print=<val>` | Evaluate argument as a script and print result |
| `--inspect=<val>` | Activate Bun's debugger |
| `--smol` | Use less memory but run garbage collection more often |
| `--env-file=<val>` | Load environment variables from specified file(s) |
| `--cwd=<val>` | Absolute path to resolve files and entry points from |
| `-c, --config=<val>` | Specify path to Bun config file (default: $cwd/bunfig.toml) |

## Practical Examples

```bash
# Run a TypeScript file
bun run ./my-script.ts

# Run a package.json script with auto-restart
bun run --watch lint

# Execute a package binary (like npx)
bun x nuxi

# Start interactive REPL
bun repl

# Install dependencies
bun install

# Add a dependency
bun add @shumai/shumai

# Remove a dependency
bun remove underscore

# Run unit tests
bun test

# Bundle files
bun build ./a.ts ./b.jsx

# Evaluate and print result
bun -p "2 + 2"

# Run with custom environment file
bun run script.ts --env-file=.env.local
```

## Important Notes

- Use `bun create <template>` to scaffold new projects from built-in templates
- Additional flags available for specific commands via `bun <command> --help`
- The `--if-present` flag prevents errors if an entrypoint doesn't exist
- Set `--install=force` to always auto-install, or `--install=auto` (default) to install only when node_modules missing
- Use `--shell=bun` or `--shell=system` to control which shell runs package.json scripts
- Preconnect to databases with `--redis-preconnect` or `--sql-preconnect` flags

