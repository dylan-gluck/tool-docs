# ts-node

Execute TypeScript code directly in Node.js without pre-compilation.

## Common Use Cases

- Run TypeScript files directly: `ts-node script.ts`
- Execute inline TypeScript code: `ts-node -e "console.log('hello')"`
- Enable ESM support for modern modules: `ts-node --esm script.ts`
- Use faster SWC transpiler: `ts-node --swc script.ts`
- Run interactive TypeScript REPL: `ts-node -i`

## Essential Flags

| Flag | Description |
|------|-------------|
| `-e, --eval [code]` | Evaluate inline TypeScript code |
| `-p, --print` | Print result of evaluated code (use with `--eval`) |
| `-r, --require [path]` | Require a Node module before execution |
| `-i, --interactive` | Open REPL even if stdin is not a terminal |
| `--esm` | Bootstrap with ESM loader for full ESM support |
| `--swc` | Use faster SWC transpiler instead of TypeScript |
| `-T, --transpileOnly` | Skip type checking for faster execution |
| `-P, --project [path]` | Path to custom `tsconfig.json` file |
| `-C, --compiler [name]` | Use custom TypeScript compiler |
| `--skipProject` | Skip reading `tsconfig.json` entirely |
| `-D, --ignoreDiagnostics [code]` | Ignore specific TypeScript diagnostic codes |
| `-O, --compilerOptions [opts]` | Merge JSON compiler options |
| `--emit` | Emit output files into `.ts-node` directory |
| `--preferTsExts` | Prefer importing TypeScript files over JavaScript |

## Practical Examples

```bash
# Run a TypeScript file
ts-node script.ts

# Evaluate and print TypeScript code
ts-node -e "console.log(2 + 2)" --print

# Use ESM support
ts-node --esm modern-script.ts

# Skip type checking for speed
ts-node --transpileOnly slow-script.ts

# Run REPL with interactive mode
ts-node -i

# Use custom tsconfig.json
ts-node --project ./tsconfig.prod.json app.ts

# Use SWC transpiler for faster execution
ts-node --swc server.ts
```

## Important Notes

- Type checking is enabled by default; use `--transpileOnly` or `--swc` for faster execution when type checking isn't needed
- Use `--showConfig` to print resolved configuration and verify settings
- The `--ignore` pattern can be overridden to control which files are compiled
- `--scope` restricts compiler to files within a specific directory
- Top-level `await` is available in REPL by default; disable with `--noExperimentalReplAwait`
