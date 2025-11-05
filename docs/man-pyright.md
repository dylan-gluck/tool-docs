# pyright

Static type checker for Python that analyzes code for type errors and inconsistencies.

## Common Use Cases

- **Type checking a project**: Analyze Python files for type errors using type hints
- **Verify type completeness**: Ensure a py.typed package has complete type annotations
- **CI/CD integration**: Output results in JSON format for automated workflows
- **Version-specific analysis**: Check code compatibility with specific Python versions
- **Platform-specific checking**: Analyze code for specific platforms (Darwin, Linux, Windows)

## Essential Flags

| Flag | Description |
|------|-------------|
| `-h, --help` | Show help message |
| `--version` | Print Pyright version and exit |
| `-p, --project <FILE OR DIRECTORY>` | Use configuration file at this location |
| `-w, --watch` | Continue to run and watch for changes |
| `--outputjson` | Output results in JSON format (useful for automation) |
| `--pythonversion <VERSION>` | Analyze for specific Python version (3.3, 3.4, etc.) |
| `--pythonplatform <PLATFORM>` | Analyze for specific platform (Darwin, Linux, Windows) |
| `-v, --venvpath <DIRECTORY>` | Directory containing virtual environments |
| `-t, --typeshedpath <DIRECTORY>` | Use typeshed type stubs at this location |
| `--level <LEVEL>` | Minimum diagnostic level (error or warning) |
| `--skipunannotated` | Skip analysis of functions with no type annotations |
| `--verifytypes <PACKAGE>` | Verify type completeness of a py.typed package |
| `--warnings` | Use exit code of 1 if warnings are reported |
| `--verbose` | Emit verbose diagnostics |
| `--stats` | Print detailed performance stats |
| `--createstub <IMPORT>` | Create type stub file(s) for import |
| `--dependencies` | Emit import dependency information |
| `--ignoreexternal` | Ignore external imports for --verifytypes |
| `--threads <optional COUNT>` | Use separate threads to parallelize type checking |

## Practical Examples

```bash
# Basic type checking on current directory
pyright

# Check specific file
pyright main.py

# Use configuration from specific directory
pyright -p ./config

# Check for specific Python version
pyright --pythonversion 3.9

# Output results in JSON format
pyright --outputjson

# Watch files for changes during development
pyright --watch

# Check with verbose output
pyright --verbose

# Verify type completeness of a package
pyright --verifytypes mypackage

# Treat warnings as errors
pyright --warnings
```

## Important Notes

- Pyright reads from stdin when `-` is passed as an argument
- Configuration files control analysis behavior and are typically named `pyrightconfig.json` or `pyproject.toml`
- The `--pythonpath` flag specifies the Python interpreter path, not the PYTHONPATH environment variable
- Exit code is non-zero when errors or (with `--warnings`) warnings are found
- Type checking can be parallelized using the `--threads` flag for faster analysis on large projects
