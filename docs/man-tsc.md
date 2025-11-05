# tsc - TypeScript Compiler

The TypeScript compiler that converts TypeScript `.ts` and `.tsx` files into JavaScript. It performs type checking, removes type annotations, and outputs executable JavaScript files.

## Common Use Cases

- Compile a single TypeScript file to JavaScript
- Watch files for changes and automatically recompile during development
- Compile an entire project using `tsconfig.json` configuration
- Generate declaration files (`.d.ts`) for type definitions
- Enforce strict type checking before deployment

## Essential Flags

| Flag | Purpose |
|------|---------|
| `--watch` or `-w` | Watch input files for changes and recompile automatically |
| `--outDir <dir>` | Redirect output structure to specified directory |
| `--declaration` or `-d` | Generate corresponding `.d.ts` declaration files |
| `--sourceMap` | Generate source map files for debugging |
| `--strict` | Enable all strict type checking options |
| `--skipLibCheck` | Skip type checking of declaration files |
| `--esModuleInterop` | Emit helper code for ES module interoperability |
| `--resolveJsonModule` | Allow importing JSON files as modules |
| `--noEmit` | Check types without emitting output files |
| `--target <version>` | Set ECMAScript target version (es5, es6, esnext, etc.) |

## Practical Examples

**Compile a single file**:
```bash
tsc app.ts
```
Outputs `app.js` in the same directory.

**Compile with output directory**:
```bash
tsc src/index.ts --outDir dist/
```
Outputs JavaScript to the `dist/` directory.

**Watch mode for development**:
```bash
tsc --watch --outDir dist/
```
Automatically recompiles when TypeScript files change.

**Compile entire project with config**:
```bash
tsc
```
Reads `tsconfig.json` from current directory and compiles all files specified in the configuration.

**Type check without emitting**:
```bash
tsc --noEmit
```
Useful for CI/CD pipelines to verify types without generating output.

**Generate declaration files**:
```bash
tsc --declaration --outDir dist/
```
Creates `.d.ts` files alongside JavaScript output for library distribution.

**Strict mode compilation**:
```bash
tsc --strict --noEmit
```
Enforces all strict type checking rules before deployment.

## Important Notes

- **Configuration file**: Place `tsconfig.json` in your project root to configure default behavior
- **No arguments**: Running `tsc` without arguments uses `tsconfig.json` in the current directory
- **Output naming**: By default, output files have the same name as source files with `.js` extension
- **Declaration files**: Only generated when `--declaration` flag is used
- **Performance**: Use `--skipLibCheck` to speed up compilation by skipping type checking of libraries
- **Watch mode exits**: Ctrl+C terminates watch mode; requires explicit restart after configuration changes
