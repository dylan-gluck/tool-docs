# tlrc - Terminal Live Reload for C

**tlrc** is a file watcher and auto-compiler for C projects that automatically recompiles your code when source files change, enabling rapid development iteration.

## Common Use Cases

- Auto-compile C programs during development without manual `gcc` invocations
- Watch multiple source files and recompile on any changes
- Run tests or executables automatically after successful compilation
- Develop with instant feedback on compile errors
- Monitor header files and trigger rebuilds when dependencies change

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-c, --command` | Specify the compile command to execute (e.g., `gcc main.c -o program`) |
| `-w, --watch` | Watch specific files or directories for changes |
| `-r, --run` | Execute a command after successful compilation |
| `-d, --delay` | Set delay in milliseconds before recompiling (debounce) |
| `-i, --ignore` | Ignore files matching the pattern from watching |
| `-v, --verbose` | Enable verbose output showing file changes and commands |
| `--help` | Display help message with all available options |

## Practical Examples

**Basic compilation watch**:
```bash
tlrc -c "gcc main.c -o program"
```
Watches current directory and recompiles with the specified command on changes.

**Watch specific files and run program**:
```bash
tlrc -c "gcc main.c -o program" -r "./program"
```
Compiles when files change, then runs the compiled executable.

**Watch multiple directories**:
```bash
tlrc -c "make" -w "src/" -w "include/"
```
Monitors both src and include directories, runs `make` on changes.

**Ignore build artifacts and watch with verbose output**:
```bash
tlrc -c "gcc *.c -o app" -i "*.o" -i "app" -v
```
Watches all C files, ignores object files and executable, shows detailed output.

**Add debounce to prevent rapid recompiles**:
```bash
tlrc -c "gcc main.c -o program" -d 500
```
Waits 500ms after last file change before recompiling (prevents multiple rapid builds).

## Important Notes

- The compile command must be quoted if it contains spaces or pipes
- File watching is recursive by default in watched directories
- Use `-i` flags multiple times to ignore multiple patterns
- The tool exits on compilation errors; fix them to continue watching
- Ensure your compile command produces the expected executable before using `-r`
- Works best with projects using `make` or simple `gcc`/`clang` commands
