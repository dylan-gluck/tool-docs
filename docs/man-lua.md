# Lua - Lightweight Scripting Language Interpreter

Lua is a powerful, efficient, lightweight, embeddable scripting language (version 5.4.8 as of this guide). It executes Lua scripts or provides an interactive environment for command execution.

## Common Use Cases

- Execute Lua scripts from the command line
- Run single-line Lua code without creating a script file
- Load and use Lua modules in scripts
- Interactive Lua shell for testing and exploration
- Scripting for embedded systems and applications

## Essential Flags

| Flag | Description |
|------|-------------|
| `-e stat` | Execute a Lua statement directly from the command line |
| `-i` | Enter interactive mode after executing a script |
| `-l mod` | Require a library module into global variable `mod` |
| `-l g=mod` | Require library module `mod` into global variable `g` |
| `-v` | Show version information |
| `-E` | Ignore environment variables |
| `-W` | Turn warnings on |
| `--` | Stop handling options (remaining arguments are treated as script arguments) |
| `-` | Read and execute Lua code from stdin |

## Practical Examples

```bash
# Execute a Lua script file
lua script.lua arg1 arg2

# Run a single Lua statement
lua -e "print('Hello from Lua')"

# Execute a script and enter interactive mode
lua -i script.lua

# Load a module and run interactively
lua -l socket -i

# Execute code from stdin
echo "print(2+3)" | lua -

# Show Lua version
lua -v

# Execute code with environment variables ignored
lua -E script.lua

# Execute multiple statements
lua -e "x = 10" -e "print(x * 2)"
```

## Important Notes

- The `--` flag stops option processing; everything after it is treated as the script name and arguments
- Use `-` to read from standard input without requiring a script file
- Multiple `-e` flags can be combined to execute several statements in sequence
- The `-i` flag is useful for debugging scripts by allowing interactive exploration after execution
- Environment variables affect Lua behavior unless explicitly ignored with `-E`
