# Lua - Programming Language Interpreter

Lua is a lightweight, embeddable scripting language designed for performance and simplicity. It's commonly used for game scripting, configuration, and embedded applications.

## Common Use Cases

- Execute Lua scripts from the command line
- Run interactive Lua REPL for testing and experimentation
- Execute single Lua expressions or statements
- Debug Lua code with the `-g` debugging flag
- Load and execute Lua libraries and modules

## Essential Flags

- `-e chunk`: Execute a Lua chunk (string of code) directly from the command line
- `-l name`: Require a Lua library before executing the script
- `-i`: Start an interactive prompt after executing the script (useful for debugging)
- `-v`: Print version information
- `-`: Read script from standard input instead of a file
- `-g`: Run with debugging enabled (if compiled with debug support)
- `-W`: Enable warnings (warns about unused variables, etc.)

## Practical Examples

**Run a Lua script file:**
```bash
lua script.lua
lua script.lua arg1 arg2
```

**Execute code directly:**
```bash
lua -e "print('Hello, World!')"
lua -e "local x = 5; print(x * 2)"
```

**Interactive mode after executing a script:**
```bash
lua -i script.lua
```

**Load a library and execute code:**
```bash
lua -l json -e "print(json.encode({name='test'}))"
```

**Read script from stdin:**
```bash
echo "print('from stdin')" | lua -
```

**Execute multiple code chunks:**
```bash
lua -e "x = 10" -e "print(x + 5)"
```

## Important Notes

- Arguments after the script name are passed to the script as `arg[1]`, `arg[2]`, etc.
- Lua uses 1-based indexing for arrays and tables (unlike most languages)
- The interpreter loads the standard library by default
- Use `dofile()` within a script to load other Lua files
- Exit the interactive REPL with `os.exit()` or `Ctrl+D`
- Performance is optimized; Lua typically runs fast even on modest hardware
