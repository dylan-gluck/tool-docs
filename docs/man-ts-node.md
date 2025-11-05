# ts-node

Execute TypeScript directly in Node.js without pre-compiling. Provides a TypeScript REPL and file execution environment with automatic transpilation.

## Common Use Cases

- Run TypeScript scripts directly without explicit compilation
- Execute TypeScript files in production environments
- Interactive TypeScript REPL for testing code snippets
- Automated testing and development workflows
- Running TypeScript build tools and utilities

## Essential Flags

- `--transpile-only` - Skip type checking for faster execution (trades safety for speed)
- `--require <module>` - Preload a module before executing the script
- `--eval <code>` - Evaluate and execute TypeScript code as a string
- `--skip-project` - Ignore the tsconfig.json file
- `--skip-ignore` - Do not respect .gitignore when resolving files
- `--esm` - Enable ES modules support
- `--cwd <directory>` - Set the working directory for execution
- `--compiler-options <json>` - Override tsconfig.json compiler options inline
- `--files` - Load files from tsconfig.json files array

## Practical Examples

```bash
# Execute a TypeScript file
ts-node script.ts

# Run with arguments passed to the script
ts-node script.ts arg1 arg2

# Skip type checking for faster execution
ts-node --transpile-only script.ts

# Execute inline TypeScript code
ts-node --eval "console.log('Hello from TypeScript')"

# Start an interactive TypeScript REPL
ts-node

# Run with custom compiler options
ts-node --compiler-options '{"module":"commonjs"}' script.ts

# Require a module before executing
ts-node --require dotenv/config script.ts
```

## Important Notes

- **Type Checking**: By default, ts-node performs type checking. Use `--transpile-only` to disable this for faster execution in development or CI/CD pipelines.
- **tsconfig.json**: ts-node respects your project's tsconfig.json. Use `--skip-project` to ignore it if needed.
- **Node Versions**: Ensure your Node.js version is compatible with ts-node (typically Node 14+).
- **Module System**: Default is CommonJS; use `--esm` flag for ES module support.
- **Performance**: Type checking adds overhead; consider `--transpile-only` in production builds.
