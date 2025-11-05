# tsc - The TypeScript Compiler

TypeScript compiler (v5.9.3) that transpiles TypeScript code to JavaScript and performs static type checking.

## Common Use Cases

- **Compile current project**: `tsc` - compiles TypeScript in current directory using `tsconfig.json`
- **Compile specific files**: `tsc app.ts util.ts` - ignores config, uses default compiler options
- **Initialize project**: `tsc --init` - creates a `tsconfig.json` with recommended settings
- **Compile from config path**: `tsc -p ./path/to/tsconfig.json` - compiles project from specified path
- **Build composite projects**: `tsc -b` - builds project and dependencies in working directory
- **Watch mode**: `tsc --watch` - monitors input files and recompiles on changes

## Essential Flags

| Flag | Description |
|------|-------------|
| `-w, --watch` | Watch input files for changes and recompile automatically |
| `-p, --project` | Compile project from specified config file or folder with `tsconfig.json` |
| `-b, --build` | Build composite project with dependencies, only if out of date |
| `--init` | Create `tsconfig.json` with recommended settings |
| `--noEmit` | Disable emitting JavaScript files (type-checking only) |
| `-t, --target` | Set JavaScript version for output (es5, es2015, es2020, esnext, etc.) |
| `-m, --module` | Specify module format (commonjs, es2015, es2020, esnext, node16, etc.) |
| `-d, --declaration` | Generate `.d.ts` type definition files |
| `--jsx` | JSX output format (preserve, react, react-native, react-jsx) |
| `--outDir` | Output folder for all emitted files |

## Practical Examples

```bash
# Compile entire project with watch mode
tsc --watch

# Compile specific files with custom target
tsc app.ts util.ts --target es2020

# Generate declaration files only
tsc --declaration --emitDeclarationOnly

# Compile with strict type checking
tsc --strict

# Output to specific directory
tsc --outDir ./dist

# Type-check without emitting
tsc --noEmit

# Enable CommonJS interoperability
tsc --esModuleInterop
```

## Important Notes

- Default target is `es5` if not specified
- `--pretty` is enabled by default for formatted error output
- Use `tsc --help --all` to see complete list of compiler options
- When compiling specific files, `tsconfig.json` is ignored unless explicitly referenced with `-p`
- Source maps can be generated with `--sourceMap` flag for debugging

## Additional Resources

Full compiler options documentation: https://aka.ms/tsc
